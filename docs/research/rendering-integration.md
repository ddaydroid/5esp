# Rendering Integration After DXVK Observation

## Decision

Use a **separately opt-in active Vulkan layer mode** for the first rendering
spike. It owns a tiny graphics renderer, observes the selected swapchain, and
intercepts `vkQueuePresentKHR` to submit its draw before forwarding present.
It is deliberately not an extension of the passive-observer mode: it changes
GPU synchronization and therefore must be independently enabled and able to
fall back to observation only.

The first spike supports only a swapchain whose images include
`VK_IMAGE_USAGE_COLOR_ATTACHMENT_BIT` and a queue that supports both graphics
and presentation. It renders one fixed, alpha-blended quad. Any unsupported
swapchain, present batch, queue topology, resize state, failed resource
creation, or device-loss state is forwarded unchanged with no rendering.

This is the smallest useful path because it tests the integration boundary
without requiring a second window, modifying DXVK, changing the application's
device feature set, or implementing marker layout.

## Evidence

- The [Vulkan loader layer interface](https://github.com/KhronosGroup/Vulkan-Loader/blob/main/docs/LoaderLayerInterface.md)
  specifies that a layer can intercept a subset of device commands and insert
  additional device calls, provided that it maintains the next-layer dispatch
  chain. It also specifies the loader/layer negotiation and dispatch-table
  initialization required for an explicit layer.
- [DXVK](https://github.com/doitsujin/dxvk) is a Vulkan implementation of
  D3D 8/9/10/11 for Wine. Its
  [DXGI swapchain implementation](https://github.com/doitsujin/dxvk/blob/master/src/dxgi/dxgi_swapchain.cpp)
  forwards `Present` to a presenter, and its
  [HUD renderer](https://github.com/doitsujin/dxvk/blob/master/src/dxvk/hud/dxvk_hud_renderer.cpp)
  demonstrates that DXVK itself draws format-aware, alpha-blended HUD text
  into a destination image. That HUD is internal DXVK implementation, not a
  stable external plug-in interface.
- [`VkPresentInfoKHR`](https://registry.khronos.org/vulkan/specs/latest/man/html/VkPresentInfoKHR.html)
  requires the presented image to be in a present layout and defines the
  present wait semaphores. [`vkQueuePresentKHR`](https://registry.khronos.org/vulkan/specs/latest/man/html/vkQueuePresentKHR.html)
  requires a presentation-capable queue, consumes those waits, and makes
  writes visible to the presentation engine after the semaphore wait.
- [`VkSwapchainCreateInfoKHR`](https://registry.khronos.org/vulkan/specs/latest/man/html/VkSwapchainCreateInfoKHR.html)
  records the image usage and can retire an old swapchain while its acquired
  images are still presentable. [`vkDestroySwapchainKHR`](https://registry.khronos.org/vulkan/specs/latest/man/html/vkDestroySwapchainKHR.html)
  requires all acquired-image operations to have completed before destruction.
- [`vkQueueSubmit2`](https://registry.khronos.org/vulkan/specs/latest/man/html/vkQueueSubmit2.html)
  requires the `synchronization2` feature and requires a command buffer to
  come from the submitted queue family. The spike therefore uses the core
  `vkQueueSubmit` form instead of silently adding a device feature.
- [Synchronization validation](https://github.com/KhronosGroup/Vulkan-ValidationLayers/blob/main/docs/syncval_usage.md)
  diagnoses queue-submit and semaphore hazards and documents
  `VK_VALIDATION_VALIDATE_SYNC=1` as the Linux opt-in.

## Architectures Considered

| Architecture | Viability | Cost and constraint | Decision |
| --- | --- | --- | --- |
| Keep the existing layer passive | Cannot render | Observing calls creates no GPU work and cannot add pixels. | Retain as the baseline and fallback only. |
| Active present-intercepting layer | Viable | Must own rendering resources, layout transitions, queue serialization, and a replacement present semaphore. | Choose for the spike, restricted to one graphics-and-present queue and color-attachment images. |
| Carry a local DXVK patch/fork | Technically viable | DXVK has an internal HUD renderer, but no documented stable external HUD API. A fork couples the project to DXVK's private renderer, presentation, and release cadence. | Do not use for the first spike. Reconsider only if the active-layer path cannot meet lifecycle requirements. |
| Standalone composited overlay window | Not viable for this map | It does not render into the observed swapchain and conflicts with the map's explicit no-standalone-window constraint on Wayland sessions. | Exclude. |

## Active-Layer Design

### Layer and device state

The explicit layer implements the loader negotiation entry point and the
instance/device dispatch chains. It intercepts only the commands needed to
maintain a per-device registry:

- `vkCreateDevice` and `vkDestroyDevice` to construct and retire device state.
- `vkGetDeviceQueue`/`vkGetDeviceQueue2` to associate queue handles with their
  known family.
- `vkQueueSubmit`, `vkQueueSubmit2`/`vkQueueSubmit2KHR`, `vkQueueBindSparse`,
  `vkQueueWaitIdle`, and `vkQueuePresentKHR` to serialize lower-layer queue
  calls per queue; only the last of these injects work.
- `vkCreateSwapchainKHR`, `vkGetSwapchainImagesKHR`, and
  `vkDestroySwapchainKHR` to maintain per-swapchain images, views, render pass,
  framebuffers, command resources, and an inert/active eligibility state.
- `vkAcquireNextImageKHR` and `vkAcquireNextImage2KHR` to learn when an image
  is safely available for the layer to reset and re-record its per-image
  command buffer.

Do not wrap public Vulkan handles or add device extensions/features. Preserve
the application-provided create and present `pNext` chains. The layer's private
maps are keyed by the real handles and protected at host-call boundaries.

### Present handoff

For one eligible swapchain/image in a present call:

1. Record the image's command buffer after it was reacquired: transition
   `PRESENT_SRC_KHR` to `COLOR_ATTACHMENT_OPTIMAL`, draw the quad, then
   transition it back to `PRESENT_SRC_KHR`. Create its image view, render pass,
   and framebuffer for the exact swapchain format and extent.
2. Submit that command buffer to the same graphics-and-present queue. The
   submission waits on the original `pWaitSemaphores` and signals one
   layer-owned binary semaphore.
3. Copy the stack-local `VkPresentInfoKHR`, preserve its other fields and
   `pNext`, and replace only `waitSemaphoreCount` and `pWaitSemaphores` with
   the layer semaphore while forwarding `vkQueuePresentKHR`.

The original semaphore is now waited exactly once, by the injected submission,
and present waits exactly once on its replacement. This retains the required
submission-before-wait ordering and establishes that the quad's writes happen
before presentation. The layer must not submit when the original present has
multiple swapchains or lacks a same-queue graphics path; it forwards unchanged
instead.

The per-queue lock is required because both `vkQueuePresentKHR` and queue
submission require externally synchronized host access. It covers the layer's
intercepted lower-layer calls so an injected submission cannot race another
intercepted queue operation.

### Eligibility and lifecycle

- Require `VK_IMAGE_USAGE_COLOR_ATTACHMENT_BIT` in the observed effective
  swapchain usage. Do not widen `imageUsage`; the Vulkan specification requires
  it to be supported by the surface, and changing it changes the app's request.
- Require a known created queue in a family with `VK_QUEUE_GRAPHICS_BIT` that
  is also the presentation queue. This avoids queue-family ownership transfer
  in the spike. A future multi-queue design needs matching release/acquire
  ownership transfers and semaphore ordering.
- Cache images only after successful `vkGetSwapchainImagesKHR`. Allocate
  one view/framebuffer and one reusable command-buffer/semaphore/fence slot per
  image. Reset/re-record a slot only after the matching image is successfully
  reacquired and the layer fence confirms its prior submission completed.
- Treat `VK_ERROR_OUT_OF_DATE_KHR`, `VK_SUBOPTIMAL_KHR`, a retired old
  swapchain, zero extent, and device loss as normal transitions to inert or
  teardown state. Do not draw on the old chain after a new one is created
  unless its acquired image and layer resources are still valid.
- On `vkDestroySwapchainKHR`, wait only for the layer's own tracked submissions
  before destroying its views, framebuffers, command buffers, semaphores, and
  fences, then forward destruction. Do not use `vkDeviceWaitIdle` in the normal
  path: it waits every device queue and requires host synchronization of them.
- On `vkDestroyDevice`, retire all layer-owned resources before forwarding.

## Validation Gate

The spike is accepted only when all of the following pass:

1. Run the controlled Vulkan fixture with
   `VK_LAYER_KHRONOS_validation` and `VK_VALIDATION_VALIDATE_SYNC=1`. There
   are no validation errors or synchronization hazards during rendering,
   resize/recreation, minimization/zero extent, and teardown.
2. Enable the active mode and confirm the fixed quad appears; disable it and
   confirm byte-for-byte identical layer forwarding behaviour apart from
   observer logging.
3. Exercise at least two frames in flight, repeated acquire/present cycles,
   resize/recreate while an old image is acquired, and a forced inert path
   (missing color-attachment usage or split graphics/present queues). The
   latter must present normally without a layer submission.
4. Run the same fixture through the intended Proton/DXVK environment after the
   native validation run. Record Vulkan loader, DXVK, driver, and validation
   versions with the result; this is compatibility evidence, not a replacement
   for the controlled fixture.

## Smallest Spike Scope

Implement no marker catalog, projection, process access, font atlas, or input
handling. The spike contains only the explicit-layer manifest and dispatch
plumbing, the swapchain registry, a precompiled fixed-color quad pipeline, the
same-queue present handoff, the inert fallback, and an automated fixture that
asserts the validation gate. Promote it to marker UI only after the gate passes.

# Vulkan-Layer Observation of a DXVK Swapchain Under Proton

## Decision

Use an opt-in, Linux **explicit Vulkan layer** as the first technical spike. It
should observe and forward Vulkan calls unchanged; it must not add rendering,
change synchronization, replace swapchain images, or proxy DXGI interfaces.

This is the documented interception boundary below DXVK's D3D-to-Vulkan
translation. DXVK identifies itself as a Vulkan-based translation layer for
Direct3D applications running on Linux with Wine, and its source exposes the
DXGI `Present`/`Present1` methods, confirming that the DXGI presentation path
eventually has a Vulkan WSI boundary to observe.[^dxvk-readme][^dxvk-swapchain]

## Compatibility Matrix

| Option | Documented activation/interception boundary | Lifecycle and compatibility assessment | Recommendation |
| --- | --- | --- | --- |
| Explicit Vulkan layer | The loader discovers Linux manifests and can enable an explicit layer with `VK_LAYER_PATH` plus `VK_INSTANCE_LAYERS`; layers participate in both instance and device call chains through the loader interface.[^loader-app][^loader-layer] | The layer owns its dispatch tables and forwards each intercepted call to the next entity. It is opt-in and can be removed from the launch environment, so it does not silently affect unrelated Vulkan programs. Layer ordering remains material. | **Use for the passive observation spike.** |
| Implicit Vulkan layer | The loader documents implicit layers as automatically enabled, with manifest-defined disable controls.[^loader-app] | It has the same technical interception ability, but its automatic activation expands the compatibility surface and makes troubleshooting harder. | Do not use for this project. |
| Vulkan validation layer alongside the explicit layer | Khronos documents `VK_LAYER_KHRONOS_validation` activation through `VK_INSTANCE_LAYERS`; the loader documents ordering and shows that validation can validate an overlay layer when placed below it.[^validation][^loader-app] | Suitable only for development: it adds validation overhead and can reveal invalid forwarding/synchronization. It is not an observation mechanism by itself. | Enable only in the spike's validation run. |
| DXVK fork or DXGI proxy/hotpatch | DXVK's source exposes `IDXGISwapChain::Present`, `Present1`, and resize methods.[^dxvk-swapchain] | This observes a higher-level interface but is coupled to DXVK/Wine ABI and DXVK implementation changes. It is not the Vulkan Loader's documented layer interface, and changes to DXVK's presentation behavior become an integration responsibility. | Reject for the initial spike. |

## Required Passive Lifecycle Model

The layer must implement the Loader's documented negotiation and call-chain
model. In particular, it must intercept `vkGetInstanceProcAddr` and
`vkCreateInstance`; intercepting device commands also requires
`vkGetDeviceProcAddr` and `vkCreateDevice`. Each intercepted command needs the
next-layer function pointer in its instance or device dispatch table, and calls
normally forward down that chain.[^loader-layer]

Track state by the real, unwrapped Vulkan handles:

| Event | Layer action | Safety rule |
| --- | --- | --- |
| `vkCreateDevice` succeeds | Create a device record containing only the next-device dispatch table. | Do not retain application `pNext` pointers. |
| `vkCreateSwapchainKHR` succeeds | Record device, surface, format, extent, image count (after `vkGetSwapchainImagesKHR`), and a generation. | Insert the record only after the downstream call succeeds. The swapchain is a child of the device and must be destroyed before it.[^create-swapchain] |
| `vkAcquireNextImageKHR` succeeds or is `VK_SUBOPTIMAL_KHR` | Record the acquired image index. | Do not reuse or submit with the application's semaphore or fence. The API requires external host synchronization for the swapchain, semaphore, and fence.[^acquire] |
| `vkQueuePresentKHR` | Log queue, swapchain(s), image index/indices, and result after forwarding. | Do not modify `VkPresentInfoKHR`, its semaphores, or image ownership. Present releases acquisition; an image cannot be used again until reacquired, and queue host access needs external synchronization.[^present] |
| `vkQueuePresentKHR` or acquire returns `VK_ERROR_OUT_OF_DATE_KHR`, `VK_ERROR_SURFACE_LOST_KHR`, or `VK_ERROR_DEVICE_LOST` | Mark the affected record unusable; on device loss, invalidate every record for that device. | Never issue recovery calls on the application's behalf. These results are explicitly possible from acquire/present.[^acquire][^present] |
| `vkDestroySwapchainKHR` | Remove/mark dead before forwarding, then release layer-owned metadata only. | The application must already have completed outstanding uses; associated images may remain in presentation-engine use after destruction.[^destroy-swapchain] |
| `vkDestroyDevice` / `vkDestroyInstance` | Drop child records and dispatch tables after forwarding returns. | Do not call `vkDeviceWaitIdle` in a passive observer. It waits for every queue on the device and changes application timing.[^device-idle] |

The layer's own maps need a mutex. That mutex does **not** satisfy Vulkan's
external synchronization rules for the application's queue or swapchain: it
only protects layer metadata. The layer must not retain pointers into caller
structures past the intercepted call.

## Smallest Technical Spike

1. Build a 64-bit Linux explicit-layer shared object and JSON manifest named
   `VK_LAYER_5ESP_swapchain_observer`; use `VK_LAYER_PATH` to locate the
   manifest and `VK_INSTANCE_LAYERS` to enable it for a single Proton launch.
   These are the documented loader controls; they are ignored for elevated
   processes, which is a deliberate fail-closed limitation.[^loader-app][^loader-layer]
2. Implement correct loader negotiation and forwarding, then intercept only
   `vkCreateInstance`, `vkCreateDevice`, `vkCreateSwapchainKHR`,
   `vkGetSwapchainImagesKHR`, `vkAcquireNextImageKHR`, `vkQueuePresentKHR`,
   `vkDestroySwapchainKHR`, `vkDestroyDevice`, and `vkDestroyInstance`.
3. Emit structured, bounded logs containing handles, swapchain generation,
   extent/format, acquire/present result, and a monotonically increasing event
   number. Do not emit image data or install any GPU resources.
4. Run a controlled Proton title through: initial launch, resize or display
   mode change, minimize/restore, repeated swapchain recreation, and clean
   exit. Repeat with `VK_LAYER_KHRONOS_validation` enabled below the observer.
5. Pass only if the title remains stable, validation reports no error from the
   layer, every successful create has one destroy/invalidation record, and
   events after `OUT_OF_DATE`, surface loss, or device loss never reference a
   live record. Compare the application's frame pacing with and without the
   passive layer; no intentional synchronization calls are permitted.

## Scope Boundary

This note covers documented graphics API interception and lifecycle safety for
local compatibility testing. It does not address anti-cheat avoidance,
multiplayer, evasion, memory modification, or rendering an overlay into the
application's swapchain.

## Sources

[^dxvk-readme]: [DXVK README](https://github.com/doitsujin/dxvk/blob/master/README.md), DXVK project, accessed 2026-08-30.
[^dxvk-swapchain]: [DXVK `dxgi_swapchain.cpp`](https://github.com/doitsujin/dxvk/blob/master/src/dxgi/dxgi_swapchain.cpp) and [`dxgi_swapchain.h`](https://github.com/doitsujin/dxvk/blob/master/src/dxgi/dxgi_swapchain.h), DXVK project, accessed 2026-08-30.
[^loader-app]: [Vulkan Loader: Application Interface](https://github.com/KhronosGroup/Vulkan-Loader/blob/main/docs/LoaderApplicationInterface.md), Khronos Group, accessed 2026-08-30.
[^loader-layer]: [Vulkan Loader: Layer Interface](https://github.com/KhronosGroup/Vulkan-Loader/blob/main/docs/LoaderLayerInterface.md), Khronos Group, accessed 2026-08-30.
[^validation]: [Vulkan Validation Layers README](https://github.com/KhronosGroup/Vulkan-ValidationLayers/blob/main/README.md), Khronos Group, accessed 2026-08-30.
[^create-swapchain]: [Vulkan Reference: `vkCreateSwapchainKHR`](https://docs.vulkan.org/refpages/latest/refpages/source/vkCreateSwapchainKHR.html), Khronos Group, accessed 2026-08-30.
[^acquire]: [Vulkan Reference: `vkAcquireNextImageKHR`](https://docs.vulkan.org/refpages/latest/refpages/source/vkAcquireNextImageKHR.html), Khronos Group, accessed 2026-08-30.
[^present]: [Vulkan Reference: `vkQueuePresentKHR`](https://docs.vulkan.org/refpages/latest/refpages/source/vkQueuePresentKHR.html), Khronos Group, accessed 2026-08-30.
[^destroy-swapchain]: [Vulkan Reference: `vkDestroySwapchainKHR`](https://docs.vulkan.org/refpages/latest/refpages/source/vkDestroySwapchainKHR.html), Khronos Group, accessed 2026-08-30.
[^device-idle]: [Vulkan Reference: `vkDeviceWaitIdle`](https://docs.vulkan.org/refpages/latest/refpages/source/vkDeviceWaitIdle.html), Khronos Group, accessed 2026-08-30.

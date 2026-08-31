This specification outlines the architecture for a Linux-native ESP overlay designed for GTA V running via Proton/Wine. The system is split into two primary components: a Kernel-Level Memory Reader (utilizing process_vm_readv) and an X11/Vulkan Overlay (utilizing DXVK hooking).

---

### 1. System Architecture
The tool will operate as an external process to minimize the risk of detection and crash-loops within the WINE environment.

* Memory Provider: A C++ daemon that attaches to the GTA5.exe PID.
* Overlay Engine: A Vulkan-based renderer that intercepts the swapchain via d3d11.dll to DXVK translation.
* Communication: Shared memory (POSIX shm_open) between the Memory Provider and the Overlay Engine for low-latency frame synchronization.

---

### 2. Specification Sheet

| Component | Technology | Role |
| :--- | :--- | :--- |
| Language | C++20 | Performance, memory management, and system API access. |
| Memory Access | process_vm_readv | Linux syscall for cross-process memory reading. |
| Graphics API | Vulkan (via custom layer) | Rendering boxes/text over the game viewport. |
| GUI Framework | Dear ImGui | High-performance UI/ESP element rendering. |
| Injection | LD_PRELOAD / d3d11.dll | Hooking the Vulkan/DXVK swapchain. |

---

### 3. Functional Modules

#### A. Memory Scanner Module
* Task: Locate the World Pointer and View Matrix dynamically.
* Logic:
1. Parse /proc/[pid]/maps to locate the GTA5.exe base address.
2. Perform AOB (Array of Bytes) Scanning on the .text segment.
3. Maintain a "Pointer Cache" to prevent constant re-scanning.
* Efficiency: Use std::vector<uint8_t> for the scan buffer and mmap for fast file access.

#### B. World-to-Screen (W2S) Engine
* Input: 3D coordinates $(x, y, z)$ from the memory module.
* Transformation:
* Retrieve the 16-float View Matrix from memory.
* Perform Matrix-Vector multiplication.
* Normalize by the $w$ coordinate.
* Map to pixel space $(x, y)$ using the current window resolution.

#### C. The Overlay Renderer
* Hooking: Provide a custom d3d11.dll (which wraps the original DXVK implementation).
* Render Loop:
1. Intercept Present() call.
2. Begin ImGui Frame.
3. Iterate through the EntityList (Peds, Vehicles, Pickups).
4. Draw bounding boxes using ImGui::GetBackgroundDrawList().
5. End Frame and execute original Present().

---

### 4. Implementation Steps

#### Step 1: The Memory Daemon
Create a MemoryReader class that wraps process_vm_readv. This class must handle the iovec structures required by the Linux kernel.

class MemoryReader {
    pid_t pid;
public:
    MemoryReader(pid_t p) : pid(p) {}
    
    template<typename T>
    T Read(uintptr_t addr) {
        T data;
        struct iovec local = {&data, sizeof(T)};
        struct iovec remote = {(void*)addr, sizeof(T)};
        process_vm_readv(pid, &local, 1, &remote, 1, 0);
        return data;
    }
};



#### Step 2: Hooking the Swapchain
You must create a library that exports the same functions as d3d11.dll. When d3d11.dll is loaded by the game, your code will intercept the IDXGISwapChain::Present function.

1. Proxy DLL: Create d3d11.cpp with extern "C" exports.
2. MinHook: Use the MinHook library to trampoline the Present function address.
3. Vulkan Context: Since Proton uses DXVK, ensure the overlay is created in the same Vulkan instance as the game to avoid device loss.

#### Step 3: Entity Traversal
1. World Pointer: [Base + 0x26684D8]
2. Ped List: [WorldPointer + 0x8] (Local Player) -> [WorldPointer + 0x10] (Replay Interface) -> PedList.
3. Entity Struct: Iterate the array. For each entity, read:
* 0x0020: Position (Vector3)
* 0x0280: Health (Float)
* 0x0284: Max Health (Float)
* 0x0030: Navigation/Matrix

---

### 5. Deployment Considerations
* Permissions: The tool requires CAP_SYS_PTRACE or sudo to read memory from a foreign process.
* Anti-Cheat Compatibility: While single-player lacks aggressive server-side checks, avoid writing to memory (WriteProcessMemory) while the Social Club or Epic Games launcher is monitoring integrity.
* Proton Prefix: Ensure the DLL is placed in the drive_c/windows/system32/ directory of the specific WINE prefix used by the game (e.g., ~/.steam/steam/steamapps/compatdata/271590/pfx/).

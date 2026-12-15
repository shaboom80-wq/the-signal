<!-- Deposited from Google Drive root 2026-12-15. Original title: Tinyboard deep spec sheet | modified 2026-10-25 | stratum: current Signal -->

Tiny Board (ROG Ally X) Deep Spec Sheet & Hardware Profile
System Identification & Core Architecture
Device Model: ASUS ROG Ally X ("Tiny Board")
Operating System: Bazzite (Linux / rpm-ostree stable deployment Version 44)
Processor / APU: AMD Ryzen Z1 Extreme (Phoenix1 architecture, PCI ID 1002:15bf, rev 04)
Graphics Controller: AMD Radeon Graphics (RDNA 3 iGPU)
Kernel Driver: amdgpu
Memory & VRAM Allocation
System RAM: 24 GB LPDDR5X-7500 unified memory (~120 GB/s bandwidth)
OS / Host RAM Available: ~16 GB (MemTotal: 16046496 kB)
VRAM (UMA Buffer): 8 GB dedicated (mem_info_vram_total: 8589934592 bytes / 8 GB)
GTT (Graphics Translation Table): ~7.65 GB dynamic pool (mem_info_gtt_total: 8215805952 bytes)
Total Usable GPU Memory Pool: Up to ~15.6 GB VRAM + GTT combined for local LLM inference under Linux Vulkan/ROCm without PCIe bottlenecks.
Display & Hardware Paths
DRM / DRI Devices: /dev/dri/card1, /dev/dri/renderD128
Local Binaries Available: distrobox, podman, ollama, vulkaninfo

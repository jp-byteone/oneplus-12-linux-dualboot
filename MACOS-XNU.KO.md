# Dual-Boot OnePlus 12 Travel Workstation: Debian ARM64, IntelliJ IDEA & macOS Tahoe (`xnu.ko`)

## Overview & Hardware Profile
* **Device:** OnePlus 12 (Qualcomm Snapdragon 8 Gen 3 / SM8650, Adreno 750 GPU)
* **Memory:** 16 GB LPDDR5X RAM
* **Internal Storage:** 512 GB UFS 4.0 (partitioned for dual-booting Android and Debian ARM64 Linux, with 256 GB dedicated to shared Linux/macOS apps and images)
* **External Storage:** USB 3 Flash Drive (relegated to cold storage/backups rather than active SDKs or IDE caches)
* **Goal:** Build a portable, high-performance ARM64 Linux workstation capable of running IntelliJ IDEA, Android testing tools, and native EL1 macOS Tahoe via `xnulinux` (`xnu.ko`).

---

## 1. IntelliJ IDEA on ARM64 Debian & Storage Bottlenecks
* **Native Support:** IntelliJ IDEA officially supports `arm64` (`aarch64`) Linux distributions with `glibc` 2.28+ and bundles JetBrains Runtime (JBR 21). Standalone ARM64 JDKs are still required for project compilation.
* **Storage Architecture:**
  * **Avoid USB 3 Flash Drives for Active Workloads:** Standard USB thumb drives have poor random 4K read/write speeds, bottlenecking IDE indexing, Gradle cache lookups, and virtual disk I/O.
  * **Use Internal UFS 4.0 Storage:** Keep IntelliJ caches (`idea.system.path`), active SDKs, and virtual disk images on the internal UFS 4.0 partition (~4,000 MB/s sequential read).
  * **Filesystem Choice:** Format Linux development partitions as `ext4` or `XFS` (not `exFAT`/`FAT32`) to support symlinks, Unix permissions, and `inotify` file watchers.
  * **Power Delivery:** Use a USB-C hub with Power Delivery (PD) passthrough when driving an external monitor and USB peripherals.

---

## 2. Running Android Apps & Virtualization Limits on Snapdragon 8 Gen 3
* **Why Official Android Emulator Fails:**
  1. Google does not distribute official Linux ARM64 emulator binaries.
  2. Commercial Qualcomm bootloaders (`XBL`/`ABL`) drop privilege to ARM Exception Level 1 (**EL1**) and lock **EL2** behind signed firmware (`hyp.mbn`), preventing standard `/dev/kvm` hardware virtualization.
* **Gunyah Hypervisor & Pseudo-KVM:**
  * Qualcomm's Type-1 hypervisor (**Gunyah**) occupies EL2 and exposes `/dev/gunyah` to EL1 Linux.
  * While Linaro engineers developed experimental RFC patches (`gunyah-kvm`) exposing an EL1 `/dev/kvm` interface backed by Gunyah, using it requires heavy kernel/Device Tree patching and a custom QEMU/AOSP emulator build.
* **Practical Solution — Waydroid:**
  * **Waydroid** runs a full Android environment inside an LXC container sharing the host Debian kernel (requiring `binder` and `psi` kernel support). It provides near-native performance with zero hypervisor overhead and connects directly to IntelliJ via `adb connect`.

---

## 3. Running macOS Tahoe at EL1 via `xnulinux` (`xnu.ko`)
* **How It Bypasses EL2 Lockouts:** Unlike traditional hypervisors, `xnulinux` (`xnu.ko` + `fki.ko`) compiles Apple's XNU kernel as a loadable Linux kernel module that runs directly in **EL1**, pinning macOS CPUs to Linux kernel threads.
* **CPU Compatibility:** Snapdragon 8 Gen 3 satisfies the core requirements: 4 KB memory pages (`CONFIG_ARM64_4K_PAGES=y`) and ARM Pointer Authentication (`CONFIG_ARM64_PTR_AUTH=y`).
* **Build Requirement:** Generating the macOS disk image (`macOS-disk.img`) and linking proprietary Apple kernel extensions (`kexts`) still requires access to an Apple Silicon Mac running macOS Tahoe and Xcode.

---

## 4. Memory Partitioning & Dual-DTB Boot Architecture
Because XNU and Linux share physical memory without a hypervisor, macOS requires a contiguous block of physical RAM reserved at boot rather than dynamically claimed at `modprobe` time.

### Dual-Boot Entry Strategy
Configure two Device Tree Blob (DTB) entries in the bootloader:
1. **Linux Workstation Mode (Full 16 GB RAM):**
   * Standard memory map (~14–14.5 GB available to Debian after modem/DSP/TrustZone firmware reservations).
   * Ideal for heavy IntelliJ IDEA, Gradle builds, and Waydroid sessions.
2. **macOS Tahoe Mode (12 GB Reserved + Minimal Linux):**
   * Add a `no-map` `reserved-memory` node in the SM8650 Device Tree carving out a 12 GB contiguous block (aligned to a 2 MB or 1 GB boundary) for `fki.ko`/`xnu.ko`.
   * Leaves ~2–2.5 GB of physical RAM for a minimal Linux host (lightweight Wayland compositor such as Sway or Weston), backed by `zram` and an 8 GB swapfile on fast internal UFS 4.0 storage.

### Shared Storage Layout (256 GB UFS 4.0 Partition)
* Store `macOS-disk.img` as a sparse raw image on the internal `ext4`/`XFS` partition for near-native APFS I/O and swap performance.
* Share files cleanly between Debian and macOS using `xnulinux`'s `virtio-fs` or local network bridge (`10.0.2.x`).

---

## 5. Bridging Metal to the Adreno 750 GPU
* **Current Limitation:** `xnulinux`'s Metal-to-Vulkan daemon (`xnudrmd`) targets `virtio-gpu` Venus DRM devices. Without adaptation, bare-metal Snapdragon setups must boot with `GPU=off` (CPU software rendering for `WindowServer`).
* **Adreno 750 Hardware Acceleration Path:**
  1. Adapt `xnudrmd` to open the native Adreno DRM render node (`/dev/dri/renderD128`) backed by Mesa's open-source **Turnip** Vulkan driver.
  2. Map DMA-BUF / shared memory buffers between XNU's carved-out physical RAM and Turnip while aligning cache attributes for the Adreno SMMU.
  3. Spoof Apple Silicon GPU family feature flags (e.g., `MTLGPUFamilyApple7` / `Apple8`) in the user-space Metal shim so macOS Tahoe's `WindowServer` and `Accelerate` frameworks initialize hardware compositing.

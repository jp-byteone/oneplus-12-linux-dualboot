# Android + FIDO2 LUKS(LVM) Linux Travel Workstation & Backup Phone: Research & Architecture Notes

### NOTE: I don't yet have the hardware for this project, but when I do, I will update it with my progress. If anyone would like to help towards the cost of buying a used OnePlus 12 for this experiment, please consider my ["Buy Me a Coffee" link](https://buymeacoffee.com/jmp_0x0000) 

## 1. Concept & Storage Architecture

### Target Goal
Build a pocketable **travel workstation + backup phone** by partitioning a flagship Android phone's internal UFS flash storage into a 50/50 dual-boot split:
* **Slot A / Partition 1:** Stock or rooted Android (retaining cellular, camera, banking/2FA, and emergency backup phone duties).
* **Slot B / Partition 2:** Encrypted ARM64 (`aarch64`) Linux workstation inside **`LUKS2(LVM(ROOTFS + SWAP))`**, unlocked at early boot using a hardware **FIDO2 security key** (e.g., YubiKey 5C).

### UFS Partitioning Strategy (`sgdisk`)
On modern Android devices (256GB or 512GB UFS 3.1 / 4.0):
* System partitions (`super`, `boot_a/b`, `init_boot_a/b`, `vendor_boot_a/b`, `modem`, `persist`, etc.) occupy roughly 25–30GB on LUN0 (`/dev/block/sda`).
* Shrink `userdata` via `sgdisk` / `parted` from recovery or a booted RAM rootfs (leaving ~100GB–225GB for Android).
* Allocate the remaining free space at the end of `sda` as a new GPT partition (`linux_luks`).
* Format with `cryptsetup luksFormat`, enroll a FIDO2 token (`systemd-cryptenroll --fido2-device=auto --fido2-with-client-pin=no --fido2-with-user-presence=yes`), and layer LVM (`pvcreate` -> `vgcreate` -> `lv_swap` + `lv_root`) inside the mapped container.
* **Safety Rule:** Always back up `modemst1`, `modemst2`, `fsg`, and `persist` via `dd` before editing GPT tables, and avoid `fastboot -w` or stock factory resets afterward.

### Alternative Non-Destructive Option
Keep `userdata` at full size and create a 128GB–256GB sparse image file (`fallocate`) on `/data`, attaching it via `losetup` inside `initramfs` before unlocking `LUKS(LVM)`.

---

## 2. Kernel, Boot Chain & FIDO2 `initramfs` Architecture

### Why Modify the Vendor Android Kernel Instead of Mainline
Out-of-tree drivers for display panels (DSI), USB-C DisplayPort Alt-Mode, UFS storage, Wi-Fi/Bluetooth, and modem IPC (`qrtr` / `ipa`) are already integrated into the vendor's GKI Android kernel tree.

### Required Kernel `defconfig` Flags
1. **Device Mapper, LUKS & LVM:**
   * `CONFIG_BLK_DEV_DM=y`
   * `CONFIG_DM_CRYPT=y`
   * `CONFIG_DM_SNAPSHOT=y`
   * `CONFIG_DM_MIRROR=y`
   * `CONFIG_CRYPTO_XTS=y`, `CONFIG_CRYPTO_AES=y`, `CONFIG_CRYPTO_SHA256=y`, `CONFIG_CRYPTO_USER_API_SKCIPHER=y`
2. **FIDO2 Hardware Token (`libfido2` / `hidraw`) & USB Host:**
   * `CONFIG_HIDRAW=y`
   * `CONFIG_USB_HID=y`
   * `CONFIG_USB_HIDDEV=y`
   * `CONFIG_USB_DWC3=y`, `CONFIG_TYPEC=y`, `CONFIG_TYPEC_TCPM=y`, `CONFIG_USB_HUB=y`
3. **Filesystems, Memory & Framebuffer:**
   * `CONFIG_EXT4_FS=y` (or `CONFIG_BTRFS_FS=y`), `CONFIG_SWAP=y`, `CONFIG_ZRAM=y`
   * `CONFIG_VT=y`, `CONFIG_VT_CONSOLE=y`, `CONFIG_FRAMEBUFFER_CONSOLE=y`
4. **Optional Peripherals (USB Wi-Fi Injection, Bluetooth UART, IR):**
   * `CONFIG_MT76x2U=m`, `CONFIG_MT7921U=m` (for external `mac80211` monitor/injection USB adapters)
   * `CONFIG_BT=y`, `CONFIG_BT_HCIUART=y`, `CONFIG_BT_HCIUART_QCA=y`, `CONFIG_BT_QCA=y`
   * `CONFIG_RC_CORE=y` (for `/dev/lirc0` IR blaster)

### Boot Slot & FIDO2 Unlock Workflow
* Keep stock/rooted Android boot images on **Slot A (`_a`)** and flash the custom Linux kernel (`boot_b`) + custom `initramfs` (`init_boot_b`) to **Slot B (`_b`)**, or boot on demand via `fastboot boot`.
* Remove `skip_initramfs` and `androidboot.force_normal_boot=1` from the Linux boot image `cmdline`.
* Bundle `systemd-cryptsetup`, `libfido2`, `libudev` (to populate `/dev/hidraw*`), and `lvm2` into `init_boot`.
* Enroll a traditional passphrase in **LUKS Keyslot 0** as an emergency fallback alongside the FIDO2 key in **Keyslot 1**.

---

## 3. Hardware Selection & Comparisons

### Core Hardware Requirements
1. **USB 3.2 + DisplayPort Alt-Mode** (essential for single-cable external monitor output; rules out USB 2.0 phones like OnePlus 11, 12R, 13R, and Poco F-series).
2. **Easy Bootloader Unlocking (`fastboot`)** (rules out US Snapdragon Samsungs, ASUS, and HyperOS Xiaomi models).
3. **12GB–16GB RAM & >=256GB UFS Flash** (crucial since GPU drivers fall back to CPU `llvmpipe` unless bridged via `libhybris`).
4. **Qualcomm Snapdragon SoC** (strongly preferred over Google Tensor / Samsung Shannon if native Linux cellular modem access is desired).

### Device Comparison Matrix

| Device | RAM / Storage | SoC & Modem | USB-C Video Out | Bootloader & Linux Modem | Typical UK Used / Damaged Price |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **OnePlus 12 (`CPH2581`)** | **16 GB / 512 GB** | Snapdragon 8 Gen 3 (`SM8650`, Qualcomm X75) | **Yes (USB 3.2 Gen 1)** | Instant `fastboot`; QMI/QRTR + `rmtfs` + `ModemManager` | ~£320–£380 clean; ~£180–£220 cracked screen |
| **Google Pixel 8 Pro (`husky`)** | **12 GB / 256 GB** | Tensor G3 (Samsung Shannon 5300) | **Yes (USB 3.2)** | Instant `fastboot`; proprietary Samsung modem (hard on Linux) | ~£250–£285 clean; ~£138–£165 Grade C/cracked |
| **Google Pixel 9 Pro** | **16 GB / 256 GB+** | Tensor G4 (Samsung Shannon 5400) | **Yes (USB 3.2)** | Instant `fastboot`; proprietary Samsung modem | ~£150–£180 (faulty screen units) |
| **Motorola Edge 40 Pro (`rtwo`)** | **12 GB / 256 GB** | Snapdragon 8 Gen 2 (Qualcomm X70) | **Yes (USB 3.2)** | Official unlock portal; Qualcomm QMI modem | ~£200–£240 used |
| **Motorola Edge 20 Pro / 30 Ultra** | **12 GB / 256 GB** | Snapdragon 870 / 8+ Gen 1 | **Yes (USB 3.1/3.2)** | Official unlock portal; mature `rmtfs`/`qrtr` support | ~£100–£165 used |
| **OnePlus 11 (`PHB110` / Global)** | **16 GB / 256 GB** | Snapdragon 8 Gen 2 | **No (USB 2.0)** | Instant `fastboot`; headless/VNC only | ~£215–£260 clean; ~£80 faulty touchscreen |
| **OnePlus 13R** | **12 GB / 256 GB** (UK) | Snapdragon 8 Gen 3 | **No (USB 2.0)** | Instant `fastboot`; headless/VNC only | ~£340–£365 used |
| **Samsung Galaxy S21 / S23 Ultra** | 12–16 GB / 256–512 GB | Exynos 2100 / SD 8 Gen 2 | **Yes (USB 3.2 DeX)** | No `fastboot` (Odin); permanent Knox eFuse trip breaks banking | ~£160–£320 used |

### Performance Benchmark Context (vs. Intel Core i5-8500T)
* **Single-Core (Geekbench 6):** Tensor G3 (~1,650) and Snapdragon 8 Gen 3 (~2,200) are **30% to 80% faster** than an Intel Core i5-8500T (~1,200), feeling noticeably snappier in interactive shells, browsers, and scripts.
* **Multi-Core (Geekbench 6):** Tensor G3 (~4,300) matches the 35W i5-8500T (~4,150), while Snapdragon 8 Gen 3 (~6,700) surpasses it by ~60%.
* **Real-World Caveats:** Passive cooling causes 20–30% throttling after 5–10 minutes of sustained 100% load, and missing Linux Mesa GPU drivers force Wayland/X11 onto CPU rendering (`llvmpipe`) unless `libhybris` is used.

---

## 4. Linux Subsystem Compatibility on the OnePlus 12 (`SM8650`)

| Subsystem | Status on Linux | Implementation Notes |
| :--- | :--- | :--- |
| **5G/4G Mobile Data & SMS** | **Feasible** | Run `qrtr-ns`, `tqftpserv`, `pd-mapper`, and `rmtfs` (serving `modemst1/2` & `fsg` EFS partitions), then manage via `ModemManager` (`mmcli`) and `libqmi` (`qmicli`). |
| **Voice Calls** | **Via VoIP** | Native VoLTE requires proprietary Android IMS blobs; instead, run SIP/WebRTC clients (Linphone, BareSIP) over the `rmnet_data0` 5G data interface while receiving standard 2FA SMS natively via `ModemManager`. |
| **GPS / GNSS** | **Works** | Exposed over QMI (`LOC`/`PDS`) via `ModemManager` + `gpsd` (`cgps` / `FoxtrotGPS`). |
| **Wi-Fi 7 (`WCN7850`)** | **Works (Normal Use)** | Uses `qcacld-3.0` + `/vendor/firmware_mnt` blobs. Packet injection is unreliable/broken on internal `qcacld-3.0`; use a compact USB `MT7612U` / `MT7921AU` adapter (`mt76`) for monitor mode and injection. |
| **Bluetooth 5.4 (`WCN7850`)** | **Works** | Initialize UART (`btattach -B /dev/ttyHS1 -P qca -S 3000000`) with `crbtfw`/`crnv` firmware blobs; exposes standard `hci0` for BlueZ, audio, `btmon`, `bleak`, and Scapy. |
| **Phone Screen as Trackpad/KB** | **Easy** | Map touch input on `DSI-1` to a Python `evdev` -> `uinput` relative touchpad script paired with `wvkbd` / `squeekboard` when docked to an external monitor. |
| **Hardware Buttons & Haptics** | **Works** | Volume, Power, and the 3-way Alert Slider expose standard `evdev` events; linear motor exposes standard force-feedback (`/dev/input/eventX`) for tactile trackpad clicks. |
| **Internal Speakers & Mic** | **Moderate–Hard** | Use USB-C/Bluetooth headsets initially; for internal audio, either configure Qualcomm AudioReach (`agm` + `pal` + `alsa-ucm-conf`) or bridge Android's audio HAL via a minimal read-only `/vendor` LXC container (`libhybris`). |
| **Internal Cameras** | **Hard** | Qualcomm Spectra `CamX` ISP lacks mainline `libcamera` support on `SM8650`. Use a USB UVC webcam on the hub, reboot to Slot A Android for photography, or bridge via `droidcamsrc` + `v4l2loopback` in LXC. |
| **Motion Sensors & Fingerprint** | **Android-Only** | Accelerometer/gyro sit behind Qualcomm's closed `SLPI` DSP, and the optical fingerprint reader is locked to `QSEE` TrustZone (use FIDO2 key for Linux PAM/`sudo`). |

---

## 5. Portable Monitor Selection, Weight & Durability

### Recommended >1080p Portable Monitors (15.6" – 16")

| Model | Resolution & Aspect | Weight | UK Price (Approx.) | Notes |
| :--- | :--- | :--- | :--- | :--- |
| **ARZOPA Z1RC (16")** | 2560×1600 (16:10) | ~730 g | ~£100–£140 new (~£92 CeX) | Best value; extra vertical height for terminals/code, 400–500 nits, built-in kickstand. |
| **UPERFECT 16" 2.5K** | 2560×1600 (16:10) | ~725 g | ~£115–£140 new (~£80 open-box) | High refresh variants available, 400 nits, 2× USB-C + Mini HDMI. |
| **InnoView 15.6" 2K QHD** | 2560×1440 (16:9) | ~750 g | ~£120–£145 | Built-in metal kickstand, full-size HDMI + 2× USB-C. |
| **UPERFECT 15.6" 4K UHD** | 3840×2160 (16:9) | ~820 g | ~£280 new (~£130 open-box) | Highest pixel density, higher power draw. |

*Power Tip:* 2.5K/4K monitors draw ~10–15W at high brightness. Feed USB-C Power Delivery into the monitor's secondary USB-C port so it powers the panel and reverse-charges the phone over a single video cable.

### Travel Weight vs. 13" & 15" MacBook Air

| Configuration | Total Carry Weight (Excl. Charger) | Comparison |
| :--- | :--- | :--- |
| **Ultralight Phone Kit** (OnePlus 12 [220g] + 16" 2.5K kickstand monitor [730g] + hub/FIDO2 [85g], using phone screen as trackpad/KB) | **~1,035 g** | **~205 g lighter** than a 13" MacBook Air (1,240g); **~475 g lighter** than a 15" MacBook Air (1,510g); **~675 g lighter** than 15" Air + separate backup phone. |
| **Full Phone Kit** (Adds ~180g folding Bluetooth keyboard) | **~1,215 g** | Matches a 13" MacBook Air while providing a **16" 2560×1600 screen**, native 5G, and a built-in backup phone. |

### Fragility & Protection Best Practices
Portable monitors (4–7 mm thin) are prone to **backpack torsion/pressure cracks**, **USB-C port solder tear-off**, and **kickstand tip-overs**:
1. Carry the monitor inside a **rigid EVA / hard-shell 16" laptop sleeve** (~£15, ~200g) rather than relying solely on a thin magnetic folio cover.
2. Use **90-degree right-angle USB-C adapters/cables** (~£6) to prevent side-port leverage damage.
3. Pack flat against the padded back panel of your backpack, away from rigid chargers or bottles.

---

## 6. Estimated Whole-System Budget (UK Used / Value Build)
* **OnePlus 12 (16GB / 512GB, cracked glass / Grade C):** ~£190–£220 (or ~£320–£380 clean)
* **16" 2560×1600 Portable Monitor (ARZOPA Z1RC / UPERFECT):** ~£90–£110
* **USB-C PD Hub + 90° Cable + FIDO2 Key + Folding Keyboard + EVA Sleeve:** ~£75
* **Total Estimated Cost:** **~£355 – £405** for a complete 16GB RAM, 512GB UFS 4.0, 5G-enabled FIDO2-encrypted Linux workstation and Android backup phone.

### The bottom line where portability is concerned: When traveling, one could take just their daily driver phone, the modified OnePlus 12, a dock with HDMI and a lightweight keyboard and mouse, making sure that the rooms booked come with a TV, or buying a cheap portable monitor upon arrival. A second phone easily fits inside a hotel safe (or could even be left with reception) whilst a LUKS2 encrypted Linux filesystem keeps data safe even if the phone were to be stolen or confiscated.

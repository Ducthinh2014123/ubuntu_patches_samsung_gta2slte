# Ubuntu 24.04 Kernel & Driver Patch Releases — Samsung SM-T385 (`gta2slte`)

Welcome! This repository hosts **lightweight kernel & driver patch packages (`.zip`)** distributed via **GitHub Releases** for **Ubuntu 24.04 (Noble) ARM64 Desktop** on the **Samsung Galaxy Tab A 8.0 (2017) LTE (`SM-T385` / `gta2slte`, Qualcomm MSM8917)**.

Instead of re-downloading the full 6 GB microSD image every time a kernel fix or driver tweak lands, you can grab a small `.zip` from the **Releases** page and apply it directly.

Related repositories (`ubuntu-24.04-server` branch for headless server, `ubuntu-24.04` for desktop):
- Kernel & DTS: [`ubuntu_kernel_samsung_msm8937`](https://github.com/Ducthinh2014123/ubuntu_kernel_samsung_msm8937) (`ubuntu-24.04-server`)
- Device configs & triple-boot scripts: [`ubuntu_device_samsung_gta2slte`](https://github.com/Ducthinh2014123/ubuntu_device_samsung_gta2slte) (`ubuntu-24.04-server`)
- Firmware extractor & switcher app: [`ubuntu_vendor_samsung_gta2slte`](https://github.com/Ducthinh2014123/ubuntu_vendor_samsung_gta2slte) (`ubuntu-24.04-server`)

### Option 3 — Triple-Boot on a Single microSD Card *(LineageOS + Desktop + Server)*

Tested on a 32 GB microSD card (`~29.1 GiB`):
- `p1` (`ubuntu-boot`, 256 MB) — shared boot files backup
- `p2` (`ubuntu-root`, ~20 GB) — **Ubuntu 24.04 Desktop**
- `p3` (`server-root`, ~8.4 GB) — **Ubuntu 24.04 Server** (`gta2slte-server`, ~179 MB RAM idle, ~569 MB disk, Wi-Fi `wcn36xx` + USB SSH `10.15.19.82`)
- Internal eMMC `boot` (`mmcblk0p23`) — **LineageOS 24.0**

Keep both `extlinux.conf.desktop` and `extlinux.conf.server` (`root=LABEL=server-root`) on internal `cache/extlinux/`, and switch with:
- `sudo to-server` (Desktop → Server)
- `sudo to-desktop` (Server → Desktop)
- `sudo to-android` (Ubuntu → LineageOS)

---

## Release Tag Conventions

Each release cycle is published in up to **three** variants (example using `v0.1.0-beta.1`):

| Tag | Variant | Purpose |
|---|---|---|
| `vX.Y.Z-beta.N` | **Full (Standard)** | Recommended release with all currently stable fixes enabled (display, touch, GPU, Wi-Fi/BT, loudspeaker, sensors, etc.). |
| `vX.Y.Z-beta.N.bug` | **Reduced / Debug** | Test or workaround build with one or more problematic features temporarily disabled. Disabled features and reasons are always listed in the release notes. |
| `vX.Y.Z-beta.N.1` | **Extended** | Optional build containing extra modules, experimental tweaks, or advanced options on top of the standard `beta.N` release. |

Verify downloads against the included `SHA256SUMS.txt` before flashing.

---

## Installation Guide (Choose One)

> **Warning:** Back up your important data before modifying partitions. All flashing is at your own risk.

### Option 1 — Dual-Boot on microSD Card *(Recommended, keeps Android / LineageOS untouched)*

Best if you want to keep **LineageOS 24.0** on internal eMMC and run **Ubuntu 24.04 Desktop** from a microSD card (16 GB+ recommended, A1/U1 or faster).

1. **Build or download the Ubuntu microSD image** (`ubuntu-t385-sdcard.img`, using `scripts/build_ubuntu_sdcard.sh` from [`ubuntu_device_samsung_gta2slte`](https://github.com/Ducthinh2014123/ubuntu_device_samsung_gta2slte)).
2. **Write the image to your microSD card** *(replace `/dev/sdX` carefully after checking `lsblk`!)*:
   ```bash
   sudo umount /dev/sdX1 /dev/sdX2 2>/dev/null || true
   sudo dd if=ubuntu-t385-sdcard.img of=/dev/sdX bs=4M status=progress conv=fsync
   ```
3. **Expand the root partition (`sdX2`) to fill the card:**
   ```bash
   sudo parted /dev/sdX resizepart 2 100%
   sudo e2fsck -f /dev/sdX2
   sudo resize2fs /dev/sdX2
   ```
4. **Flash `lk2nd` to `recovery`** *(keeps LineageOS `boot` untouched)* in Download Mode (`Volume Down + Home + Power`):
   ```bash
   heimdall flash --RECOVERY lk2nd-gta2slte.img
   ```
5. **Install the boot files onto internal `cache` (300 MB)** *(because `lk2nd` scans eMMC, not the microSD slot)*:
   - First boot Ubuntu once via `fastboot boot ubuntu-boot.img` from `lk2nd`.
   - Format `/dev/disk/by-partlabel/cache` as `ext2` and copy `Image.gz`, `initrd.img`, `dtbs/qcom/msm8917-samsung-gta2slte.dtb`, and lowercase `extlinux/extlinux.conf` (`linux`, `initrd`, `devicetree`, `append` with `root=UUID=<ROOT_UUID>`).
6. **Switch between OSes anytime (no PC needed):**
   - `param` byte `0x00` = **`0x01`** → **Android / LineageOS 24.0** (use the `Ve Android` desktop shortcut in Ubuntu)
   - `param` byte `0x00` = **`0x02`** → **Ubuntu 24.04** (use the **`Vào Ubuntu`** Android app from `ubuntu_vendor_samsung_gta2slte`, or hold `Volume Up + Power`)

### Option 2 — Single-Boot on Internal eMMC *(Replaces Android)*

Best if you want maximum storage speed and do **not** need Android on the device.

1. **Enter Download Mode** (`Volume Down + Home + Power`) and flash **`lk2nd`** to **`boot`**:
   ```bash
   heimdall flash --BOOT lk2nd-gta2slte.img
   ```
2. **Enter `lk2nd` Fastboot mode** (hold `Volume Down` or `Volume Up` during boot) and flash your Ubuntu `ext4` rootfs image to **`userdata`** (~10.9 GB):
   ```bash
   fastboot flash userdata ubuntu-rootfs.img
   ```
3. **Install the boot partition (`Image.gz`, `initrd.img`, `dtbs/qcom/msm8917-samsung-gta2slte.dtb`, `extlinux/extlinux.conf`)** onto internal `cache` (`ext2`, 300 MB), using **`root=PARTLABEL=userdata`** (or `root=UUID=<USERDATA_UUID>`) in `append`:
   ```text
   timeout 1
   default ubuntu
   label ubuntu
       linux /Image.gz
       initrd /initrd.img
       devicetree /dtbs/qcom/msm8917-samsung-gta2slte.dtb
       append clk_ignore_unused pd_ignore_unused rw root=PARTLABEL=userdata rootwait console=tty0
   ```
4. **Reboot** — the tablet now boots straight into **Ubuntu 24.04 Desktop** on every power-on, no microSD card required.

---

## How to Flash Patch Releases (`.zip`)

> **Note:** Always back up your current working `boot` / `dtb` before flashing a new patch release.

### Option A — Recovery / `adb sideload` (TWRP / OrangeFox)
1. Download the desired `.zip` from **Releases**.
2. Reboot into custom recovery (`TWRP` / `OrangeFox`).
3. On your tablet, tap **Advanced → ADB Sideload** and swipe to start.
4. On your computer, run:
   ```bash
   adb sideload gta2slte-ubuntu-v0.1.0-beta.1.zip
   ```
   *(Or copy the `.zip` to storage and flash it via **Install**.)*
5. Reboot back into Ubuntu.

### Option B — Direct Update on Ubuntu (`lk2nd` + `cache` dual-boot)
If `lk2nd` is installed on `recovery` and boots Ubuntu via `/extlinux/extlinux.conf` on the internal `cache` partition:
1. Extract `boot/Image.gz` and `boot/msm8917-samsung-gta2slte.dtb` from the `.zip`.
2. Mount `cache` and copy them in place:
   ```bash
   sudo mkdir -p /mnt/lk2nd_boot
   sudo mount /dev/disk/by-partlabel/cache /mnt/lk2nd_boot
   sudo cp Image.gz /mnt/lk2nd_boot/Image.gz
   sudo cp msm8917-samsung-gta2slte.dtb /mnt/lk2nd_boot/dtbs/qcom/msm8917-samsung-gta2slte.dtb
   sudo sync && sudo umount /mnt/lk2nd_boot
   ```
3. If the archive also includes `modules/`, extract them into `/lib/modules/` and reboot.

---

## Feature Status (Ubuntu 24.04 ARM64 / Linux `7.1.3-msm89x7+`)

| Feature | Status | Notes |
|---|---|---|
| Boot (`lk2nd` → `extlinux`) | ✅ Working | Dual-boot with LineageOS 24.0 via 1-byte `param[0]` switch (`0x01` Android / `0x02` Ubuntu) |
| Display (`BOE TV080WXM`) | ✅ Working | 800×1280 @ 60 Hz |
| Touchscreen (`stmfts`) | ✅ Working | Reliable with `t385-touch-kick.service` |
| GPU (`Adreno 306` / `freedreno`) | ✅ Working | OpenGL 3.1 / GLES 3.0 / Mesa 25.2.8 (`FD306A`) |
| Bottom Loudspeaker (`TFA9890`) | ✅ Working | Fixed with `qcom,sd-lines = <0>;` (`0017` patch), no `Tfa9890.cnt` required |
| Earpiece (`EAR_S` / `PRI_MI2S_RX`) | ✅ Working | Clean playback via ALSA/PipeWire |
| Wi-Fi (`wcn36xx` 2.4 / 5 GHz) | ✅ Working | Requires device-specific NV calibration extracted from your own tablet |
| Bluetooth (`bluez` / `blueman`) | ✅ Working | Tested with HID keyboards and A2DP audio |
| Auto-rotate (`lis2hh12`) | ✅ Working | Synced with `xrandr`, `xinput`, and `onboard` |
| Battery & Charging (`sm5703`) | ✅ Working | Capacity & charge state reporting works |
| LTE Modem (`wwan0` / `bam-dmux`) | 🟡 WIP | `wwan0` interface enumerates; full QMI/ModemManager data setup untested |
| Cameras (`s5k5e3` / `s5k4h5`) | 🟡 WIP | V4L2 camera subsystem nodes appear; `libcamera` tuning WIP |
| Video Decode (`venus`) | 🟡 WIP | Firmware symlinked; hardware decode testing pending |
| USB-C OTG Host (`s2mm005`) | ❌ Broken | `ci_hdrc` EHCI works with `dr_mode = "host"`, but `s2mm005` PD/CC (`4-0033`) has no mainline driver yet |

---

## Packaging Release `.zip` Files

To build all three release variants (`.N`, `.N.bug`, `.N.1`) plus `SHA256SUMS.txt` from a kernel build directory:

```bash
./scripts/build_release_zips.sh \
  --version v0.1.0-beta.1 \
  --kernel /path/to/out/boot/Image.gz \
  --dtb /path/to/out/boot/msm8917-samsung-gta2slte.dtb \
  --out ./dist
```

Optional flags:
- `--boot-img /path/to/boot.img` — include an Android `boot.img` (flashed to `by-name/boot` in Recovery mode)
- `--modules /path/to/lib/modules/<kver>` — bundle kernel modules
- `--hifi /path/to/HiFi.conf` — bundle PipeWire/ALSA UCM config
- `--bug-note "Disabled feature X for testing"` — embedded in the `.bug` package's `RELEASE_INFO.txt`
- `--ext-note "Extra modules/tweaks included"` — embedded in the `.1` package's `RELEASE_INFO.txt`

---

## Repository Structure

- `kernel/` — mainline Linux `7.1.3-msm89x7+` patch series (`0001`–`0017`, incl. `0017-gta2slte-fix-tfa9890-sd-lines.patch`)
- `lk2nd/` — `lk2nd` patches (`0001`–`0002`)
- `userspace/` — Ubuntu 24.04 userspace fixes (`onboard` Python 3.12 patch notes)
- `scripts/apply_patches.sh` — applies all kernel patches (`0001`–`0017`) to a `linux` (`v7.1.3-r1`) source tree in one command
- `scripts/build_release_zips.sh` — automated packager for `.N`, `.N.bug`, and `.N.1` flashable `.zip` releases

### Applying Patches

```bash
git clone --depth 1 --branch v7.1.3-r1 https://github.com/msm89x7-mainline/linux
bash scripts/apply_patches.sh ./linux
```

---

## Support & EOL Notice

This is a community, hobbyist port provided **as-is** with no warranty. Please check the **Releases** and **Issues** tabs for current maintenance status.

- **Status:** Actively maintained (experimental / beta)
- **EOL:** Not planned — any end-of-life announcement will be posted here in advance.

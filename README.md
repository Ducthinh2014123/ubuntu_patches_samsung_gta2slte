# Ubuntu 24.04 Patches — Samsung SM-T385 (`gta2slte`)

All kernel, bootloader (`lk2nd`), and userspace patches for running **Ubuntu 24.04 ARM64 Desktop** on **Samsung Galaxy Tab A 8.0 (2017) LTE (`SM-T385` / `gta2slte`, MSM8917)**.

Related repositories:
- Kernel & DTS: [`ubuntu_kernel_samsung_msm8937`](https://github.com/Ducthinh2014123/ubuntu_kernel_samsung_msm8937) (`ubuntu-24.04`)
- Device config & scripts: [`ubuntu_device_samsung_gta2slte`](https://github.com/Ducthinh2014123/ubuntu_device_samsung_gta2slte) (`ubuntu-24.04`)
- Firmware extractor & app: [`ubuntu_vendor_samsung_gta2slte`](https://github.com/Ducthinh2014123/ubuntu_vendor_samsung_gta2slte) (`ubuntu-24.04`)

## Contents

- `kernel/`
  - `0001`–`0016`: mainline Linux `7.1.3-msm89x7+` patches from [`akprof2000/samsung-t385-postmarketos`](https://github.com/akprof2000/samsung-t385-postmarketos)
  - **`0017-gta2slte-fix-tfa9890-sd-lines.patch`**: changes `qcom,sd-lines = <1>;` → `<0>;` on `QUATERNARY_MI2S_RX`, fixing the silent `NXP TFA9890` bottom loudspeaker using stock mainline `snd_soc_tfa989x` (no `Tfa9890.cnt` blob needed!)
- `lk2nd/`
  - `0001-samsung-xpu-smc-stub.patch` — Samsung SBOOT XPU workaround for `smc`
  - `0002-add-gta2slte-dtb.patch` — `gta2slte` DTB addition for `lk2nd`
- `userspace/`
  - `onboard-python312-fix.md` — fix for `onboard` Python 3.12 keypress crash & `gir1.2-atspi-2.0` segfault on Ubuntu 24.04 ARM64

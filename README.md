# SM-S901E-KernelSu-Next-SUSFS
Custom 5.10.226 KernelSU-Next v3.4.2 + SUSFS v2.4.0 kernel patch and prebuilt boot.img for Samsung Galaxy S22 SM-S901E on One UI 7 / Android 15


# Samsung Galaxy S22 (SM-S901E) Kernel — KernelSU-Next v3.4.2 + SUSFS v2.4.0

Custom GKI `5.10.226` kernel for the **Samsung Galaxy S22 (`SM-S901E`, Snapdragon 8 Gen 1 / `r0q` / `waipio`)** running **One UI 7.0 (Android 15)**, tested on **`S901EXXSCFYE3` (Bootloader Bit / SW REV C)**.

## Features
- **KernelSU-Next (`v3.4.2` / `33760`, UAPI `7`)** — Upstream `pershoot/KernelSU-Next` (`dev-susfs` branch, commit `1751afea`).
- **SUSFS `v2.4.0`** — Upstream `simonpunk/susfs4ksu` (`gki-android12-5.10`, commit `b171b24`) with `SUS_PATH`, `SUS_MOUNT`, `SUS_KSTAT`, `SPOOF_UNAME`, `SPOOF_CMDLINE_OR_BOOTCONFIG`, `OPEN_REDIRECT`, `SUS_MAP`, and `HIDE_KSU_SUSFS_SYMBOLS` enabled.
- **One UI 7.0 Seccomp Bypass (`kernel/seccomp.c`)** — Allows KernelSU's `0xDEADBEEF` / `0xCAFEBABE` driver FD handshake through `__NR_reboot` so the KernelSU-Next Manager app works natively without triggering `untrusted_app` seccomp blocks.
- **Samsung Hypervisor Disabled (`# CONFIG_UH is not set`)** — Disables EL2 RKP/KDP interference for clean root operation.

## Compatibility Warning
- **ONLY** for **`SM-S901E`** (`r0q`, Snapdragon) on **Android 15 / One UI 7.0** with **Bootloader Bit C** (such as `S901EXXSCFYE3`).
- Do **NOT** flash on Exynos models (`SM-S901B`) or mismatched bootloader binary revisions.

## Installation (Odin)
1. Boot your phone into **Download Mode**.
2. Open **Odin** on your PC, load **`ksunext_susfs_boot.tar`** into the **`AP`** slot (leave `BL`, `CP`, and `CSC` empty), and click **Start**.
3. Once booted, install **KernelSU-Next Manager (`v3.4.2` / UAPI `7`)**.
4. Flash the matching **`ksu_module_susfs` (`v2.4.0`)** module inside the Manager and reboot.
5. *(Optional)* To revert to stock at any time, flash **`stock_boot.tar`** in Odin's **`AP`** slot.

## GPLv2 Source & Build Info
- **Base Kernel Source:** Samsung Open Source `SM-S901E_15_Opensource.zip` (`5.10.226-android12-9-gki-30958166-abS901EXXSCFYE3`).
- **Kernel Modifications:** Included in `s901e_ksunext_susfs.patch` and `s901e_defconfig` in this repository.
- **KernelSU-Next Source:** `pershoot/KernelSU-Next` (`dev-susfs`, commit `1751afea`), integrated at `common/KernelSU-Next`.
- **Toolchain:** Clang `12.0.5` (`clang-r416183b`) with ThinLTO (`CONFIG_LTO_CLANG_THIN=y`).

## Credits
- **pershoot** & **rifsxd** for KernelSU-Next
- **simonpunk** for SUSFS (`susfs4ksu`)
- **Samsung Open Source** for the `SM-S901E` kernel source
Notes: The Tar file has a disabled vbmeta and the ksunext boot.img and the kernelsu next app manager for UAPI7

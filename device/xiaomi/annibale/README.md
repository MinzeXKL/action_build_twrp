# Redmi K90 (annibale) TWRP device tree

Self-maintained TWRP device tree for the Redmi K90 standard edition
(`2510DRK44C`, SM8750, codename `annibale`).

## Build layout

- Source manifest: `TWRP-Test/platform_manifest_twrp_aosp`, branch `twrp-16.0`
- Product: `twrp_annibale`
- Target: `recoveryimage`
- Output: `recovery.img`
- Recovery partition: `recovery_a` / `recovery_b`, 100 MiB each

The stock recovery image has no kernel. The bootloader loads the kernel from
`boot.img`; this device tree therefore sets
`BOARD_EXCLUDE_KERNEL_FROM_RECOVERY_IMAGE := true`. The image is a recovery
ramdisk only. The build-time prebuilt kernel is taken from the phone's
`boot_a`; it is not embedded in the output image.

## Root coexistence

The current kernel-level root is KernelSU LKM: `kernelsu.ko` lives in
`init_boot`'s ramdisk. Flashing this recovery does not touch `boot` or
`init_boot`, so the existing root should survive.

## Touch

`goodix_core.ko` and `xiaomi_touch.ko` are in `vendor_dlkm` on this device.
`TW_LOAD_VENDOR_MODULES` loads them after TWRP mounts `vendor_dlkm`. The two
Goodix firmware files are included in the recovery ramdisk at `/lib/firmware`
so they are available during module probe.

## Known limitations

- FBE/keymaster decryption is not enabled yet in this first build. The kernel
  supports it (`CONFIG_FS_ENCRYPTION`, inline crypt, dm-verity, F2FS, EROFS);
  the missing part is the matching vendor KeyMint/keymaster userspace stack
  and TWRP integration.
- MTP/fastbootd and Wi-Fi are not configured in the first build.

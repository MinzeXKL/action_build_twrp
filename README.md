# Redmi K90 (annibale) TWRP — GitHub Actions

This fork is configured to build a self-maintained TWRP recovery for the Redmi
K90 standard edition (`2510DRK44C`, SM8750, codename `annibale`).

The device tree is in [`device/xiaomi/annibale`](device/xiaomi/annibale) and
is maintained here from the phone's own stock images. It is not a copy of a
third-party device tree, and no prebuilt TWRP image is downloaded.

## Build

The workflow is [`.github/workflows/build.yml`](.github/workflows/build.yml).
It can be started from **Actions → Build TWRP for Redmi K90 (annibale) → Run
workflow**, or automatically by pushing to `master`.

The first build downloads and compiles the TWRP source, then uploads an
artifact containing:

- `recovery.img`
- `recovery.img.sha256`
- `recovery-header.txt`

Source base: `TWRP-Test/platform_manifest_twrp_aosp`, branch `twrp-16.0`.
Build target: `recoveryimage`.

## Device layout

- `boot_a`: kernel only, no ramdisk
- `init_boot_a`: generic ramdisk; contains the current KernelSU LKM
- `recovery_a`: 100 MiB dedicated recovery partition, ramdisk only
- `vendor_boot_a`: DTB, vendor ramdisk and vendor modules
- `super`: 13,421,772,800 bytes, Virtual A/B, group `qti_dynamic_partitions`

The generated image is deliberately kernel-less and is intended for the
`recovery` partition. It does not replace the boot kernel or `init_boot`.

## First-build scope

The first build targets a bootable recovery with display, touch, ADB and
partition access. FBE/keymaster decryption, MTP, fastbootd and Wi-Fi are left
for later iterations. See
[`device/xiaomi/annibale/README.md`](device/xiaomi/annibale/README.md).

## Legacy

The original Omni/TWRP 8.1 `action_build_twrp` workflow was replaced because it
requires an Ubuntu 18.04 runner and does not support this platform.

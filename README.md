# Xiaomi 17 (pudding) — local manifests

Start here to build **Android 17 (LineageOS 24.0 or Neoteric-OS 5.0)** for the
**Xiaomi 17**, codename **`pudding`** (Qualcomm SM8850 / Snapdragon 8 Elite Gen 5).

> **Status:** LineageOS 24.0 and Neoteric-OS 5.0 run with SELinux enforcing; see their sections for
> what has been tested on the device. Manifests and build instructions are added here as each stage
> starts working.

## Repositories

On GitHub in [`xiaomi17-pudding-dev`](https://github.com/xiaomi17-pudding-dev), unless noted:

| Repository | Contents |
|---|---|
| `local_manifests_pudding` | This repo: `repo` manifests and build instructions |
| `device_xiaomi_sm8850-common` | Common device tree for the Xiaomi 17 series (SM8850; branch `cnb`: build switches for Neoteric-OS) |
| `device_xiaomi_pudding` | Device tree for the Xiaomi 17 (branch `lineage-24.0`; `seventeen` adds the PixelOS product, `cnb` adds the Neoteric-OS product) |
| `device_xiaomi_pudding-optional` | Optional feature pack (XiaomiParts and charging, display, touch, haptics extras); `lineage-24.0` generic, `seventeen` PixelOS additions, `cnb` Neoteric-OS adjustments; inherited by the device tree when present |
| `device_xiaomi_miuicamera-pudding` | MIUI camera app of the stock firmware, inherited by the device tree |
| [`vendor_xiaomi_sm8850-common`](https://gitlab.com/xiaomi17-pudding-dev/vendor_xiaomi_sm8850-common) (GitLab) | Proprietary files from the stock vendor partition |
| [`vendor_xiaomi_pudding`](https://gitlab.com/xiaomi17-pudding-dev/vendor_xiaomi_pudding) (GitLab) | Proprietary files from the stock odm partition (the GitHub repo of the same name only points here) |
| [`vendor_xiaomi_miuicamera-pudding`](https://gitlab.com/xiaomi17-pudding-dev/vendor_xiaomi_miuicamera-pudding) (GitLab) | Proprietary files of the MIUI camera app |
| `device_xiaomi_pudding-kernel` | Kernel platform data: DTBs, DTBO, stock vendor modules, kernel UAPI headers and saved GKI artifacts, one branch per kernel variant (see [Kernel](#kernel)) |
| `android_kernel_common` | Android Common Kernel; branch `pudding/android17-6.18` = ACK `android17-6.18-2026-09_r16` plus pudding fixes |
| `android_kernel_qcom_sm8850` | Fork of the LineageOS SM8850 kernel; branch `pudding/android17-6.18-xiaomi`: ported to android17-6.18, with the Xiaomi drivers of pudding |
| `android_kernel_qcom_sm8850-modules` | Fork of the LineageOS SM8850 kernel modules (techpack); branch `pudding/android17-6.18-xiaomi`: ported to android17-6.18, with the Xiaomi drivers of pudding |
| `android_hardware_lineage_interfaces_touch` | LineageOS `vendor.lineage.touch` AIDL interface, unchanged, for trees without `hardware/lineage/interfaces` |
| `android_device_qcom_sepolicy_vndr` | Fork of LineageOS `device/qcom/sepolicy_vndr`; branch `pudding/neoteric-powercap` leaves the powercap sysfs labels to the Neoteric-OS platform policy |
| `android_hardware_xiaomi` | Fork of LineageOS `hardware/xiaomi`; branch `pudding/fingerprint-modules` adds the ultrasonic fingerprint modules |
| `hardware_hellodolby` | Hello Dolby, a Dolby Atmos controller app (by marcmyworld), inherited by the device tree |
| `android_kernel_xiaomi_sm8850` | Xiaomi kernel source (branch `popsicle-w-oss`, unmodified) |
| `android_kernel_xiaomi_sm8850-devicetrees` | Xiaomi kernel devicetrees (branch `popsicle-w-oss`, unmodified) |

Each repo carries its own README with the stock firmware version it is based on. The
proprietary files are hosted on GitLab because of their size (Git LFS).

### Optional feature pack

`lineage.xml` includes `device_xiaomi_pudding-optional`. The device tree inherits it with
`inherit-product-if-exists`, so builds with the project synced get XiaomiParts and the optional
charging, battery, display, touch and haptics features. To make a clean build without them, remove
the `device/xiaomi/pudding-optional` project from your local manifest (or delete the directory
after syncing) and build normally; the rest of the device tree is unchanged.

The optional repository uses the same branch layout as the device trees:

- `lineage-24.0` — generic optional features shared by LineageOS 24.0, PixelOS 17 and
  Neoteric-OS 5.0 (append-only; selected by `lineage.xml`).
- `seventeen` — PixelOS 17 additions rebased on `lineage-24.0` (Now Playing and music
  recognition, including the `frameworks/base` and `vendor/custom` patches);
  `pixelos.xml` extends the optional project to this branch.
- `cnb` — Neoteric-OS 5.0 adjustments rebased on `lineage-24.0` (omits the Lineage
  Health/PowerShare providers that Neoteric-OS does not ship); `neoteric.xml` extends the
  optional project to this branch.

Optional-specific changes to other projects (device vibrator tuner/gain curves, common
VINTF/SELinux rules, the Now Playing framework shim and the PixelOS `vendor/custom` overlay
patch) are carried as patches inside the optional repository and applied by its `vendorsetup.sh`
when the optional pack is present. The clean device trees carry no optional feature patches.

## Stages

| Stage | Status | Manifest |
|---|---|---|
| LineageOS 24.0 (`lineage_pudding`, branch `lineage-24.0`) | runs, in testing | [`lineage.xml`](lineage.xml) |
| Neoteric-OS 5.0 (`pudding`, branch `cnb` of the device trees) | runs, in testing | [`neoteric.xml`](neoteric.xml) |
| Linux 6.18 kernel (built from source) | paused; the ROM builds use the GKI 6.12 kernel inline | [`kernel-6.18.xml`](kernel-6.18.xml) |
| Other AOSP-based ROMs | not started | _coming_ |

## Building (once a stage is available)

```bash
# 1. Source: the base manifest named in the stage's section below
repo init -u <base manifest> -b <branch> --git-lfs
# 2. Add this repo's manifest
mkdir -p .repo/local_manifests
curl -o .repo/local_manifests/pudding.xml \
  https://raw.githubusercontent.com/xiaomi17-pudding-dev/local_manifests_pudding/<branch>/<stage>.xml
# 3. Sync and build
repo sync -c --no-tags -j$(nproc)
export TARGET_PREBUILT_KERNEL_HEADERS="$PWD/device/xiaomi/pudding-kernel/kernel-headers.tar.gz"
source build/envsetup.sh
# lunch / build target per stage
```

### LineageOS 24.0

```bash
repo init -u https://github.com/LineageOS/android.git -b lineage-24.0 --git-lfs
mkdir -p .repo/local_manifests
curl -o .repo/local_manifests/pudding.xml \
  https://raw.githubusercontent.com/xiaomi17-pudding-dev/local_manifests_pudding/lineage-24.0/lineage.xml
repo sync -c --no-tags -j$(nproc)
export TARGET_PREBUILT_KERNEL_HEADERS="$PWD/device/xiaomi/pudding-kernel/kernel-headers.tar.gz"
source build/envsetup.sh
lunch lineage_pudding-cp2a-userdebug
m bacon
```

The OTA package is `out/target/product/pudding/lineage-24.0-<date>-UNOFFICIAL-pudding.zip`,
the recovery image `out/target/product/pudding/recovery.img`. The phone must run the stock
firmware the blobs come from (HyperOS OS4.0.4.0.XPCEUXM, see the device tree READMEs).

First installation: flash the recovery image to the active slot's recovery partition
(`fastboot getvar current-slot`, then `fastboot flash recovery_<slot> recovery.img`), boot
into recovery, Format data, then Apply update → ADB sideload the OTA package.

Tested on the device (release build, SELinux enforcing):

| Feature | Status |
|---|---|
| Boot, lock screen PIN | works |
| Fingerprint (under-display, screen on) | works |
| Face unlock | works |
| Camera (MIUI camera: photo and video) | works |
| Widevine DRM | works, L1 |
| Wi-Fi | works |
| Bluetooth | works |
| Audio | works |
| Charging | works |

Not tested yet: calls and mobile data, GPS, NFC and the sensors. Known limitations: no fingerprint unlock with the screen off yet, and only
units with the Qualcomm ultrasonic fingerprint sensor are supported. The build has no Google
apps; banking apps that require Play Integrity device integrity will not work on an unlocked
bootloader.

### Neoteric-OS 5.0

Neoteric-OS is based on CodeLinaro (Qualcomm) sources and ships Google apps. Its manifest and
several of its repositories are private: building it needs access to the Neoteric-OS organization.
The device trees and the vendor repositories use their `cnb` branches (LineageOS trees plus the
Neoteric-OS product and the build switches its Qualcomm common layer needs). `neoteric.xml` holds
only the changes to `lineage.xml`; `repo` reads the local manifests in name order, so it is saved
under a name that sorts after `pudding.xml`.

```bash
repo init -u git@github.com:Neoteric-OS/android_manifest.git -b cnb --git-lfs
mkdir -p .repo/local_manifests
curl -o .repo/local_manifests/pudding.xml \
  https://raw.githubusercontent.com/xiaomi17-pudding-dev/local_manifests_pudding/lineage-24.0/lineage.xml
curl -o .repo/local_manifests/pudding_neoteric.xml \
  https://raw.githubusercontent.com/xiaomi17-pudding-dev/local_manifests_pudding/cnb/neoteric.xml
repo sync -c --no-tags -j$(nproc)
export TARGET_PREBUILT_KERNEL_HEADERS="$PWD/device/xiaomi/pudding-kernel/kernel-headers.tar.gz"
source build/envsetup.sh
lunch pudding-cp2a-userdebug
m bacon
```

The OTA package is `out/target/product/pudding/Neoteric-OS_pudding-5.0-<date>.zip`, the recovery
image `out/target/product/pudding/recovery.img`. Its security patch level can be older than the
ROM installed before; a recovery refuses such a package, so flash the Neoteric-OS recovery image
to the active slot's recovery partition first (as described for LineageOS), boot into it,
Apply update → ADB sideload the OTA package, then Format data.

Tested on the device (userdebug build, SELinux enforcing):

| Feature | Status |
|---|---|
| Boot, setup wizard, lock screen PIN | works (the language menu of the setup wizard does not open; Settings works) |
| Touch, double tap to wake, always-on display, adaptive brightness | works |
| Fingerprint (under-display, also with the screen off), face unlock | works |
| Camera, Wi-Fi, Bluetooth audio, audio, vibration | works |
| Mobile data, SMS, calls | works |
| GPS, NFC (enabled), charging | works |

### Kernel

All three ROM builds compile the GKI 6.12 kernel and its `system_dlkm` modules inline from
Google's Android Common Kernel through the LineageOS Kleaf platform. `lineage.xml` (saved as
`pudding.xml`) embeds the `kernel/platform/kernel-6.12` projects and pins `kernel/common` to
ACK tag `android16-6.12-2026-09_r21`, so the same manifest works on the LineageOS, PixelOS and
Neoteric-OS base manifests (each provides the `aosp` remote).

`device_xiaomi_pudding-kernel` (branch `pudding/android16-6.12`) supplies the stock DTBs,
DTBO, vendor ramdisk and vendor DLKM modules, and the combined Qualcomm UAPI headers
(`kernel-headers.tar.gz`). The build needs that header archive in the environment so Soong
selects the Qualcomm headers instead of only the generic ACK ones:
```bash
export TARGET_PREBUILT_KERNEL_HEADERS="$PWD/device/xiaomi/pudding-kernel/kernel-headers.tar.gz"
```
The saved `kernel` and `system_dlkm/*.ko` files on that branch are the earlier prebuilt
snapshot; the inline builds do not use them. The DTBs, DTBO and vendor modules must come from
one firmware version. The 6.18 kernel branches and `kernel-6.18.xml` remain for the separate
6.18 kernel work, which is paused.

#### Building the 6.18 kernel from source

Only needed to rebuild the prebuilts of `pudding/android17-6.18`. Add `kernel-6.18.xml` next to the
device manifest (`pudding.xml`) and sync:

```bash
curl -o .repo/local_manifests/kernel-6.18.xml \
  https://raw.githubusercontent.com/xiaomi17-pudding-dev/local_manifests_pudding/lineage-24.0/kernel-6.18.xml
repo sync -c --no-tags -j$(nproc)
```

The build and the update of the prebuilts are described in the README of
[`device_xiaomi_pudding-kernel`](https://github.com/xiaomi17-pudding-dev/device_xiaomi_pudding-kernel/tree/pudding/android17-6.18)
(branch `pudding/android17-6.18`); the 6.12 GKI build is described on its branch `pudding/android16-6.12`.

## Principles

- Stay as close to upstream (LineageOS, AOSP, Xiaomi, Qualcomm) as possible; every carried change
  is a separate, documented commit.
- Blobs and prebuilts come from one stated stock firmware version.
- Upstream code is never squashed; Xiaomi's kernel branches are kept unmodified.

## Warnings

Unlocking the bootloader and flashing custom software can brick your device and void your
warranty. Back up `persist`, `modemst1`, `modemst2` and `fsg` before flashing anything, and
never relock the bootloader on modified software. You do this at your own risk.

## Credits

Thanks to the Xiaomi 17 / SM8850 community for prior work on device trees and kernels;
specific credits are kept in the commits and READMEs where their work is used.

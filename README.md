# Xiaomi 17 (pudding) — local manifests

Start here to build **Android 17 (LineageOS 24.0 or PixelOS 17)** for the
**Xiaomi 17**, codename **`pudding`** (Qualcomm SM8850 / Snapdragon 8 Elite Gen 5).

> **Status:** LineageOS 24.0 and PixelOS 17 run with SELinux enforcing; see their sections for
> what has been tested on the device. Manifests and build instructions are added here as each stage
> starts working.

## Repositories

On GitHub in [`xiaomi17-pudding-dev`](https://github.com/xiaomi17-pudding-dev), unless noted:

| Repository | Contents |
|---|---|
| `local_manifests_pudding` | This repo: `repo` manifests and build instructions |
| `device_xiaomi_sm8850-common` | Common device tree for the Xiaomi 17 series (SM8850) |
| `device_xiaomi_pudding` | Device tree for the Xiaomi 17 (branch `lineage-24.0`; `seventeen` adds the PixelOS product) |
| `device_xiaomi_miuicamera-pudding` | MIUI camera app of the stock firmware, inherited by the device tree |
| [`vendor_xiaomi_sm8850-common`](https://gitlab.com/xiaomi17-pudding-dev/vendor_xiaomi_sm8850-common) (GitLab) | Proprietary files from the stock vendor partition |
| [`vendor_xiaomi_pudding`](https://gitlab.com/xiaomi17-pudding-dev/vendor_xiaomi_pudding) (GitLab) | Proprietary files from the stock odm partition (the GitHub repo of the same name only points here) |
| [`vendor_xiaomi_miuicamera-pudding`](https://gitlab.com/xiaomi17-pudding-dev/vendor_xiaomi_miuicamera-pudding) (GitLab) | Proprietary files of the MIUI camera app |
| `device_xiaomi_pudding-kernel` | Kernel, DTBs, kernel modules and kernel UAPI headers the ROM build packs, one branch per kernel variant (see [Kernel](#kernel)) |
| `android_kernel_common` | Android Common Kernel; branch `pudding/android17-6.18` = ACK `android17-6.18-2026-09_r16` plus pudding fixes |
| `android_kernel_qcom_sm8850` | Fork of the LineageOS SM8850 kernel; branch `pudding/android17-6.18-xiaomi`: ported to android17-6.18, with the Xiaomi drivers of pudding |
| `android_kernel_qcom_sm8850-modules` | Fork of the LineageOS SM8850 kernel modules (techpack); branch `pudding/android17-6.18-xiaomi`: ported to android17-6.18, with the Xiaomi drivers of pudding |
| `android_hardware_xiaomi` | Fork of LineageOS `hardware/xiaomi`; branch `pudding/fingerprint-modules` adds the ultrasonic fingerprint modules |
| `hardware_hellodolby` | Hello Dolby, a Dolby Atmos controller app (by marcmyworld), inherited by the device tree |
| `android_kernel_xiaomi_sm8850` | Xiaomi kernel source (branch `popsicle-w-oss`, unmodified) |
| `android_kernel_xiaomi_sm8850-devicetrees` | Xiaomi kernel devicetrees (branch `popsicle-w-oss`, unmodified) |

Each repo carries its own README with the stock firmware version it is based on. The
proprietary files are hosted on GitLab because of their size (Git LFS).

## Stages

| Stage | Status | Manifest |
|---|---|---|
| LineageOS 24.0 (`lineage_pudding`, branch `lineage-24.0`) | runs, in testing | [`lineage.xml`](lineage.xml) |
| PixelOS 17 (`custom_pudding`, branch `seventeen` of the device tree) | runs, in testing | [`pixelos.xml`](pixelos.xml) |
| Linux 6.18 kernel (built from source) | in testing; the ROM builds use the GKI 6.12 kernel | [`kernel-6.18.xml`](kernel-6.18.xml) |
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
source build/envsetup.sh
lunch lineage_pudding-cp2a-userdebug
m bacon
```

The OTA package is `out/target/product/pudding/lineage-24.0-<date>-UNOFFICIAL-pudding.zip`,
the recovery image `out/target/product/pudding/recovery.img`. The phone must run the stock
firmware the blobs come from (HyperOS OS3.0.335.0.XPCEUXM, see the device tree READMEs).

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

Not tested yet on this build: calls and mobile data, GPS, NFC and the sensors (they work on PixelOS with the
same trees). Known limitations of this build: no fingerprint unlock with the screen off, and only
units with the Qualcomm ultrasonic fingerprint sensor are supported. The build has no Google
apps; banking apps that require Play Integrity device integrity will not work on an unlocked
bootloader.

### PixelOS 17

PixelOS is based on AOSP with the LineageOS hardware support, and ships Google apps. All trees
are the same as for LineageOS; only the device tree's `seventeen` branch adds the PixelOS
product (`custom_pudding`). `pixelos.xml` holds only that change to `lineage.xml`; `repo` reads
the local manifests in name order, so it is saved under a name that sorts after `pudding.xml`.

```bash
repo init -u https://github.com/PixelOS-AOSP/android_manifest.git -b seventeen --git-lfs
mkdir -p .repo/local_manifests
curl -o .repo/local_manifests/pudding.xml \
  https://raw.githubusercontent.com/xiaomi17-pudding-dev/local_manifests_pudding/lineage-24.0/lineage.xml
curl -o .repo/local_manifests/pudding_pixelos.xml \
  https://raw.githubusercontent.com/xiaomi17-pudding-dev/local_manifests_pudding/seventeen/pixelos.xml
repo sync -c --no-tags -j$(nproc)
source build/envsetup.sh
lunch custom_pudding-cp2a-userdebug
m pixelos
```

The OTA package is `out/target/product/pudding/PixelOS_pudding-17.0-<date>.zip`, the recovery
image `out/target/product/pudding/recovery.img`; install it as described for LineageOS. Coming
from another ROM, Format data is required.

Tested on the device (release build, SELinux enforcing):

| Feature | Status |
|---|---|
| Boot, setup wizard, Google sign-in, Play Store | works |
| Fingerprint (under-display, also with the screen off), face unlock | works |
| Double tap and single tap to wake, lift to check phone, always-on display, adaptive brightness | works |
| Camera (MIUI camera), Widevine DRM (L1) | works |
| Wi-Fi, audio, charging, GPS, auto-rotate | works |
| Vibration (stock Xiaomi haptics) | works |
| Mobile data (LTE), SMS, calls | works |
| VoLTE (IMS registered over LTE) | works |
| Wi-Fi calling | available, not tested with a call yet |
| eSIM, next to a physical SIM (Google's eSIM manager; Network & internet → eSIM switches SIM slot 2 between the eSIM and the tray) | works |
| Standby | about 0.5 %/h |

### Kernel

The ROM build packs the kernel, the DTBs and the kernel modules of `device_xiaomi_pudding-kernel`;
it does not compile a kernel. That repository has one branch per kernel variant, and `lineage.xml`
(saved as `pudding.xml`) selects one:

| Branch | Kernel | Modules |
|---|---|---|
| `pudding/android16-6.12` (selected) | GKI android16-6.12, built from source (ACK) | GKI modules built from source, vendor modules from the stock firmware |
| `pudding/android16-6.12-stock` | Stock HyperOS kernel, unmodified | All from the stock firmware |
| `pudding/android17-6.18` | Linux 6.18 (android17-6.18), built from source | All built from source in the same build |

To use another variant, edit `.repo/local_manifests/pudding.xml` before `repo sync`: keep exactly
one of the three `device/xiaomi/pudding-kernel` entries (the other two are commented out). After a
change of variant, run `m installclean` and remove
`out/soong/.intermediates/vendor/lineage/build/soong/generated_kernel_includes` once, so the kernel
headers are regenerated. The DTBs and the DTBO are the stock ones in all variants.

The 6.18 variant still has a rare hang in idle: the phone does not wake up from the
processor-wide power collapse and the watchdog resets it. Until that is fixed, the ROM builds use
the GKI 6.12 kernel.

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

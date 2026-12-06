# talkman — LineageOS 23.2 (Android 16) manifest

Local manifest for the Lumia 950 (talkman). It is the talkman fork of the
cityman (Lumia 950 XL) Android 16 port: the cityman build completed (`m bacon`
produces the flashable zip) but no Android 16 build has booted yet, and the
talkman build is not booted either.
The kernel branch was boot-tested on Android 13 (eBPF: 24/24 programs load).
Do not flash anything from these branches expecting a working phone.

## Build

```
repo init -u https://github.com/LineageOS/android.git -b lineage-23.2 --git-lfs --depth=1 -g default,-darwin,-mips
mkdir -p .repo/local_manifests
cp talkman_a16_manifest.xml .repo/local_manifests/
repo sync -c -j8 --no-clone-bundle --no-tags
/path/to/this/dir/apply-patches.sh "$PWD"
source build/envsetup.sh
export WITH_ADB_INSECURE=true   # adb and logcat on the first boots
lunch lineage_talkman-bp4a-userdebug
m bacon
```

`soong_build` needs about 17-20 GB of memory on this tree. On smaller hosts,
`patches/build/soong/0001` lets you bound its Go heap: export
`SOONG_GOMEMLIMIT=9GiB SOONG_GOGC=50` before `m`.

## Why these projects

LineageOS-UL stops at 21.0 (Android 14), so Android 16 is built on plain
LineageOS 23.2 plus (all through the `pw` remote, `https://github.com/`):

| Project | Why |
|---|---|
| PrzemekWolw/android_device_msft_talkman, android_kernel_mmo_msm8994, android_vendor_msft_talkman (`lineage-23.2-talkman`) | the device, kernel and vendor trees |
| PrzemekWolw/android_packages_apps_TalkmanParts, talkman-iris (`lineage-23.2-talkman`) | performance profiles and camera button settings; iris recognition engine and face HAL |
| PrzemekWolw/legacy_support_patches (`lineage-23.2`, fork of Ultra-Legacy-Hippeastrum) | framework/native/system patches for legacy kernels and GPUs (GLES RenderEngine, cgroup v1, backpressure, ...) |
| PrzemekWolw/android_device_qcom_sepolicy (`lineage-23.2-legacy`) | legacy QCOM sepolicy |
| PrzemekWolw/hardware_qcom_{display,audio,media} (`lineage-23.0-caf-msm8994`, from davigamer987) | msm8994 CAF HALs ported to Android 16 for the OnePlus 2 |
| PrzemekWolw/android_hardware_qcom_audio (`lineage-21.0`, fork of LineageOS-UL) | generic `audio.primary.msm8992` |
| PrzemekWolw/android_hardware_qcom_gps (`lineage-21.0`, fork of LineageOS-UL) | last tree with the msm8994 GPS HAL |
| krazey/ims (pinned commit) | VoLTE: phh's userspace IMS stack (SIP, USIM AKA, IPsec, AMR over RTP) as the MmTel service; its git submodules (rnnoise, webrtc-aec3) are initialised by `apply-patches.sh` |
| LineageOS/android_hardware_sony_timekeep | `timekeep` |

## Our patches (`patches/`)

| Patch | Why |
|---|---|
| build/soong/0001 | `SOONG_GOMEMLIMIT`/`SOONG_GOGC` reach `soong_build` (memory-bounded analysis) |
| build/soong/0002 | `rustc_wrapper.sh` strips the build root only at the start of a path; with the tree at `/src` it also cut `/src/` inside paths and every build rebuilt aconfig and its outputs |
| hardware/qcom-caf/msm8994/display/0001 | define `PAGE_SIZE` when bionic does not (`__BIONIC_NO_PAGE_SIZE_MACRO`) |
| hardware/qcom-caf/msm8994/display/0003 | libhdmi: `readConfigs()` stops at the modes it allocated, after a page that adds nothing or after 64 pages, and `requestNewPage()` writes only the page number; on HDMI hotplug the composer wrote thousands of entries past `mDisplayConfigs` and crashed in a loop |
| hardware/qcom/audio/0001 | dual SIM: when the radio HAL writes 2 to `vendor.radio.talkman.voice_slot` the call starts the second voice session (`voice2-call`, VSID 0x10DC1000); without the multi-session extension calls on SIM 2 had no audio |
| hardware/qcom/audio/0002 | dual SIM: an outgoing call can switch the audio mode a few ms before the dial reaches the radio HAL, which publishes the voice session on dial; wait up to 500 ms for it instead of starting session 1 |
| hardware/qcom/gps/0001 | the msm8994 GPS HAL (`gps.<platform>`, `libloc_eng`, `libloc_core`, `libgps.utils`) is built for vendor: the GNSS service runs on vendor and cannot load them from /system on Android 16 |
| hardware/interfaces/0001 | with `ro.vendor.wifi.fw_path_any_mode` the AIDL Wi-Fi HAL writes the firmware path for every chip mode, not only V1: the built-in qcacld driver unloads itself when Wi-Fi goes down and only a firmware path write loads it again |
| hardware/interfaces/0002 | hwc2on1adapter: on an HWC1 hotplug disconnect drop the external display contents and look displays up without inserting; the composer called `set()` on a display unplugged between prepare and set and crashed at every HDMI disconnect |
| hardware/interfaces/0003 | hwc2on1adapter with an external display: prepare every display at each validate and set only the display being presented (the msm8994 HWC1 holds a lock from prepare to set, so a deferred set deadlocked `setPowerMode`), external layers composed on the GPU; round state outside the class because the composer service allocates it. Without this mirroring froze the phone |
| frameworks/hardware/interfaces/0001 | libsensorndkbridge: one ALooper per thread and broadcast wakeups; with a single shared looper the camera daemon hung when a session closed (sensor thread never woke, `pthread_join` blocked) and the camera could not be reopened |
| hardware/qcom-caf/bt/0001 | libbt-vendor with `USE_OLD_WCNSS_FILTER` (the msm8994 `wcnss_filter` blob uses unprefixed `wc_transport.*`) and without BT NV address support, as on Android 13 |
| packages/modules/Bluetooth/0001 | `bluetooth.hfp.wbs.supported` (default true) lets a device turn off wideband speech; talkman sets it to false because mSBC over the PCM path gave no call audio |
| art/0001 | `CacheOperationsMaySegFault()` stops refusing the zygote JIT code cache when `ro.dalvik.vm.cache_maintenance_safe` is true. ART refuses it on every arm64 kernel older than 3.12, so on 3.10 no process had a JIT and no app profile was saved. The talkman kernel has the fix the check guards against (EL0 cache maintenance treated as a write) |
| frameworks/base/0001 | app compaction off by default: the 3.10 kernel has no `process_madvise` |
| frameworks/base/0002 | cached processes can be killed right after boot (3 GB device) |
| packages/apps/PhhIms/0001 | feed the uplink AMR encoder one 20 ms frame at a time: this ROM picks `OMX.google.amrnb.encoder`, whose input buffer holds one frame, and a 40 ms microphone read overflowed it and killed phh as soon as a call was answered |

## Credits

LineageOS; Ultra-Legacy-Hippeastrum (acroreiser / Yaroslav Zviezda,
Lost-Entrepreneur439, and the authors of the patches they carry: phh,
Adithya R, Roman Stratiienko, davigamer987); davigamer987 for the
msm8994 HALs and the OnePlus 2 Android 16 tree used as reference;
GuaiYiHu / xiaomi-classic-dev for the leo/libra kernel backports;
LineageOS-UL; Android4Lumia950 (djokcho, EpicLPer, j0sh1x and the
community) for the Lumia 950/950 XL port this work builds on.
VoLTE: Pierre-Hugues Husson (phhusson) for the IMS stack
(github.com/phhusson/ims), krazey for the LineageOS 23 fork
(github.com/krazey/ims), amikhasenko (rnnoise android-build) and ewan-xu
(AEC3) for its audio submodules.

# Honor 9 / hi3660 bpfless patches

Updated for the current LineageOS 24.0 / Android 17 checkout on 2026-11-14.
The separate Connectivity patch is
`0004-Connectivity-Support-bpfless-legacy-kernels.patch`.

The changes are already applied in
`/run/media/friendlycatt/friendlycatdev/lineage-huawei`.
The commands below are for a clean checkout at the recorded revisions.
Patches 0004–0039 are repository-relative diffs for `git apply`.

Normal Android boot is now confirmed after 0031. Patch 0032 is a source-only
NFC/Bluetooth startup mitigation; the installed build was produced from source
containing it, but its preload instruction sequences and NFC function remain
unverified. Bluetooth address display and pairing are now confirmed below.
Patch 0033 restores Looper's pthread-key thread-local storage after
static analysis established a camera startup loader-lock cycle in the newer
`thread_local` implementation; that rebuild is the installed build and the
camera provider now enumerates two devices on `device@3.4/legacy/0` and streams
both sensors, but capture is still rejected. Patch 0034 binds
`libcamera_metadata`'s internal section-table loads locally so the vendor
`CameraDaemon`'s stale `camera_metadata_section_bounds` can no longer preempt
them during request validation. The earlier camera evidence is retained below;
camera investigation remains paused.
Patch 0035 publishes `libnetutils` as an LLNDK library so the vendor linker
namespace can load the RIL blobs' `libnetutils.so` dependency; the rebuild
confirmed it (`libnetutils.so` in `llndk.libraries.txt` and the vendor
namespace, `init.svc.vendor.ril-daemon=running`, all three `libbalong-ril*.so`
loaded, HIDL `IRadio@1.0/1.1` registered). Two framework-side gaps remained:
no `android.hardware.telephony` feature, so `PhoneGlobals` skips
`PhoneFactory.makeDefaultPhones()` and no `phone`/`isub` services appear; and
RILJ only accepts HIDL `IRadio` 1.4+ while rild serves 1.0/1.1. Patch 0036
copies `android.hardware.telephony.gsm.xml`, installs Lineage's
`android.hardware.radio@1.4-service.legacy` wrapper and bumps the device
manifest's `android.hardware.radio` version from `1.1` to `1.4`. The user's
0036 rebuild confirms the telephony features, registered `phone`/`isub`
services, both HIDL 1.4 slots and active `RILJ` proxies. SIM/baseband still
did not work in that build: rild crashed on a failed signal-strength response,
and its kernel had the Balong modem stack disabled. Patch 0037 guards failed,
null and short signal responses; patch 0038 merges the existing `modem.config`
after the qtaguid-capable base. The user's ROM/kernel rebuild now confirms
working LTE/baseband and a loaded SIM. Patch 0039 enables Codec2 software audio
after a silent ringtone was traced to the disabled audio decoders; audible
recovery awaits the user's rebuild/install and playback test.
No ROM, kernel or image was built or flashed by the agent for 0037–0039.
Working bpfless networking and the completed HealthLoop revert are unchanged.

## Apply in order

Run from the Android source root:

```sh
P=/home/friendlycatt/bpfless
git -C system/bpf apply "$P/0001-loader-Support-no-bpf-usecase.patch"
git -C system/bpf apply "$P/0002-bpfloader-Don-t-panic-on-load_libbpf_progs.patch"
git -C system/bpf apply "$P/0003-bpfloader-Don-t-panic-on-creating-bpf-directory.patch"
git -C packages/modules/Connectivity apply "$P/0004-Connectivity-Support-bpfless-legacy-kernels.patch"
git -C system/netd apply "$P/0005-netd-Use-xt_qtaguid-on-legacy-kernels.patch"
git -C system/sepolicy apply "$P/0006-sepolicy-Allow-legacy-qtaguid-accounting.patch"
git -C kernel/huawei/hi3660 apply "$P/0007-hi3660-Enable-xt_qtaguid.patch"
git -C device/huawei/hi3660-common apply "$P/0008-hi3660-common-Use-hisi3660-defconfig.patch"
git -C prebuilts/vndk/v28 apply "$P/0009-VNDK28-Update-Soong-metadata.patch"
git -C prebuilts/vndk/v29 apply "$P/0010-VNDK29-Update-Soong-metadata.patch"
git -C hardware/huawei apply "$P/0011-hardware-huawei-Reuse-Lineage-protobuf.patch"
git -C hardware/interfaces apply "$P/0012-hardware-interfaces-Restore-vibrator-1.0-ABI.patch"
git -C hardware/hisi apply "$P/0013-hardware-hisi-Port-HALs-to-Android-17.patch"
git -C device/hisi/sepolicy apply "$P/0014-hisi-sepolicy-Update-Android-17-HAL-policy.patch"
git -C kernel/huawei/hi3660 apply "$P/0015-hi3660-Fix-LLVM-build.patch"
git -C device/huawei/hi3660-common apply "$P/0016-hi3660-common-Update-Android-17-configuration.patch"
git -C device/huawei/stanford apply "$P/0017-stanford-Update-build-description-override.patch"
git -C vendor/huawei/hi3660-common apply "$P/0018-vendor-hi3660-common-Fix-Android-17-init-scripts.patch"
git -C hardware/interfaces apply "$P/0019-hardware-interfaces-Revert-HealthLoop-BPF-filter.patch"
git -C build/make apply "$P/0020-build-make-Remove-HealthLoop-BPF-filter-package.patch"
git -C kernel/huawei/hi3660 apply "$P/0021-hi3660-Backport-MADV_WIPEONFORK.patch"
git -C device/huawei/hi3660-common apply "$P/0022-hi3660-common-Enable-boot-diagnostics.patch"
git -C system/core apply "$P/0023-system-core-Support-legacy-cpuset-mounts.patch"
git -C device/huawei/hi3660-common apply "$P/0024-hi3660-common-Use-supported-audio-HAL.patch"
git -C device/huawei/hi3660-common apply "$P/0025-hi3660-common-Fix-Mali-driver-loading.patch"
git -C device/huawei/hi3660-common apply "$P/0026-hi3660-common-Export-power-HAL-namespace.patch"
git -C system/libhidl apply "$P/0027-libhidl-Restore-legacy-constructor-maps.patch"
git -C hardware/huawei apply "$P/0028-hardware-huawei-Fix-legacy-graphics-dependencies.patch"
git -C device/huawei/hi3660-common apply "$P/0029-hi3660-common-Package-legacy-HAL-dependencies.patch"
git -C device/huawei/hi3660-common apply "$P/0030-hi3660-common-Enable-legacy-gralloc-mapper.patch"
git -C system/memory/libmeminfo apply "$P/0031-libmeminfo-Handle-unavailable-GPU-BPF-maps.patch"
git -C frameworks/base apply "$P/0032-frameworks-base-Preserve-x18-around-zygote-preloads.patch"
git -C system/core apply "$P/0033-system-core-Restore-Looper-pthread-TLS.patch"
git -C system/media apply "$P/0034-system-media-Prevent-camera-metadata-table-interposition.patch"
git -C system/core apply "$P/0035-system-core-Make-libnetutils-an-LLNDK.patch"
git -C device/huawei/hi3660-common apply "$P/0036-hi3660-common-Enable-telephony-and-bridge-radio-to-1.4.patch"
git -C hardware/hisi apply "$P/0037-hardware-hisi-Guard-failed-and-short-signal-responses.patch"
git -C device/huawei/hi3660-common apply "$P/0038-hi3660-common-Merge-Balong-modem-config.patch"
git -C device/huawei/hi3660-common apply "$P/0039-hi3660-common-Enable-Codec2-software-audio.patch"
git -C hardware/huawei apply "$P/0040-hardware-huawei-Include-kernel-in-recovery-image.patch"
git -C device/huawei/hi3660-common apply "$P/0041-hi3660-common-Use-static-system-vendor-images.patch"
```

`PATCHES.sha256` contains checksums for all 41 patch files. Verify with
`sha256sum -c PATCHES.sha256` from this export directory. The next unused patch
number is 0042.

For temporary development-build boot diagnostics and the correct previous-boot
capture commands, see [BOOT-LOGGING.md](BOOT-LOGGING.md).

The netd and SELinux companions provide the accounting rules and access needed
by Connectivity's legacy backend. The two hi3660 companions enable that backend
in the selected kernel configuration and select `hisi3660_defconfig`.
Patch 0038 keeps that base and adds the in-tree modem fragment; it does not
replace the bpfless configuration.

### Base revisions

| Repository | Base commit |
| --- | --- |
| `system/bpf` | `1787201ef62581ee5532fdb1e5b0cbc3fb137dab` |
| `packages/modules/Connectivity` | `7c04d866538e6f689823b769fb5c1e614ca0e295` |
| `system/netd` | `fb7e47052620fd1139522e2b3d1343c8680f7c0f` |
| `system/sepolicy` | `d61fd80832f558d52de026097d30d695634e8b0f` |
| `system/core` | `65d661b1a536701e8b118be4e9728d7b5ca727c9` |
| `system/libhidl` | `061055fc4dad78e5d25a77d9217001794656f16b` |
| `system/memory/libmeminfo` | `d59c960b1fb93377bf68664918031ea5fe709f89` |
| `system/media` | `f150131cfd6d8dacecf86a3e0cded02d249296a4` |
| `frameworks/base` | `0a8b4cbd43ff0b0bde5585dfa85b72af640cf1e3` |
| `kernel/huawei/hi3660` | `8808b20fc04ee993d83e3162284c59ac756cce98` |
| `device/huawei/hi3660-common` | `25263e3f16c8de55ae3b5734c0f157b6af7120c1` |
| `device/huawei/stanford` | `560f95d0d1e9cdfbdecb736b6a5c9f8804153091` |
| `vendor/huawei/hi3660-common` | `1690c44fa2cd0bd2630c885e091f549efb7315c3` |
| `prebuilts/vndk/v28` | `d3db7391d4464cf07cafae89028cbaaa6341d8d6` |
| `prebuilts/vndk/v29` | `598b4c9d8d2b773cbff807a0b09f43fc29294563` |
| `hardware/huawei` | `5e0bbdbfe86c97054946808481c920c6054cf3b9` |
| `hardware/interfaces` | `13fc23dae0dcd24fc2411d74f54a407999eaf555` |
| `build/make` | `90d006387398ae6899145e6531a304500cfa0f70` |
| `hardware/hisi` | `59d67fdbc3d8ea8ebf63e7aaa204e49a4a956922` |
| `device/hisi/sepolicy` | `edcc5c4bff3b99ca604d9bc9d937d16cd3678ec9` |

Kernel source: `Huawei-Dev/android_kernel_huawei_hi3660`, branch `android@14`
(Linux 4.9.337). Device source baseline: `lineage-20`.
The local manifest is `.repo/local_manifests/stanford.xml`.
VNDK 28/29 snapshots are pinned to `refs/tags/android-13.0.0_r1`.

### Android 17 integration

- VNDK snapshot notices are attached through license metadata instead of the
  removed per-module `notice` property. Protobuf compatibility modules are
  supplied by `hardware/lineage/compat`.
- Huawei's vibrator extension keeps the frozen HIDL 1.0 ABI, including its
  original hashes. The runtime vibrator service uses the legacy-backed AIDL
  service; Wi-Fi uses the current AIDL service.
- HiSilicon LiveDisplay uses the frozen AIDL V1 interface, with matching init,
  VINTF and SELinux definitions.
- Memtrack uses an AIDL V1 adapter for Huawei's proprietary C HAL. Per-process
  GPU/ION accounting uses that backend; global GPU allocation is read from
  `/proc/gpu_memory`. GPU device IDs are unsupported on this pre-5.4 kernel.
- Patch 0031 makes separate, optional libmeminfo GPU BPF-map reads nonfatal when
  the map cannot be opened. It does not replace or change the Mali memtrack backend.
- Patch 0032 preserves ARM64 `x18` inline around both zygote preload JNI calls
  (`GraphicBufferMapper::preloadHal()` and `zygote_preload_graphics()`). Other
  architectures are unchanged; SCS/CFI are not disabled. This protects the two
  preload returns, not arbitrary vendor calls, and functional recovery is pending.
- Patch 0033 restores the pre-`d41c0f4a9` pthread-key storage in
  `system/core/libutils/Looper.cpp`, including `pthread_once` key creation and a
  thread-exit destructor that releases the strong reference. Public Looper
  signatures, non-ARM64 behavior and the unrelated 0023 `system/core` change are
  unchanged; it addresses the statically established camera startup wait cycle
  described below, with runtime recovery still pending the user's rebuild.
- Patch 0034 adds `ldflags: ["-Wl,-Bsymbolic"]` to `libcamera_metadata` in
  `system/media/camera/Android.bp`. The vendor `CameraDaemon` executable exports
  its own Android-8.1-era `camera_metadata_section_bounds` (224 bytes, 28
  sections, `ANDROID_CONTROL` ending at `0x1002b`) and
  `camera_metadata_section_names`. As the main executable it wins global symbol
  lookup, and the validator inside `libcamera_metadata.so` reads the bounds
  table through a preemptible `R_AARCH64_GLOB_DAT` GOT entry at `0xD360`, so it
  saw the stale table and reported `ANDROID_CONTROL_AUTOFRAMING` (`0x10037`) as
  tag type `-1`, rejecting every capture request. `-Bsymbolic` binds this
  library's internal loads to its own current 288-byte/36-section table while
  leaving the symbols exported for external consumers. No framework request
  construction, vendor-tag, SCS/CFI or bpfless networking behavior changes.
  The rejected-tag workaround considered instead — skipping the unconditional
  `ANDROID_CONTROL_AUTOFRAMING` injection in `SessionConfigurationUtils::overrideDefaultRequestKeys`
  unless the static characteristics advertise `ANDROID_CONTROL_AUTOFRAMING_AVAILABLE` —
  was not used, because validation stops at the first out-of-range entry and
  entries after index 22 were never observable; `-Bsymbolic` fixes the whole
  interposition class for every tag and section. Keep that framework gate as
  the fallback if capture is still rejected after 0034.
- Power uses `android.hardware.power-service.lineage-libperfmgr` and the existing
  device power hints. The removed Trust HAL package is no longer requested.
- `libstdc++_vendor` supplies the vendor C++ compatibility runtime, with 32/64-bit
  `libstdc++.so` symlinks preserving blob dependencies without duplicating the
  platform's linkerconfig provider.
- Huawei's proprietary `rild` and wrapped `libril` replace the platform reference
  radio implementation. The platform RIL headers and utilities remain required.
  The deliberately excluded inherited `libreference-ril` package is allow-listed
  after product expansion in `BoardConfigCommon.mk`.
- Patch 0035 makes `libnetutils` an LLNDK library by adding
  `llndk: { symbol_file: "libnetutils.map.txt", unversioned: true }` and
  `double_loadable: true` to `system/core/libnetutils/Android.bp`, plus the new
  `libnetutils.map.txt`. The vendor RIL blobs (`libbalong-ril.so`,
  `libcommril.so`, `libril-hisi.so`) carry `DT_NEEDED libnetutils.so`, but rild
  runs in the `[vendor]` linker namespace whose search paths are `/odm/lib64`
  and `/vendor/lib64{,/hw,/egl}` only: strace shows the loader never trying
  `/system/lib64` before exiting 255 with `rild_main: e: open rilLibPath file
  failed`, so `init.svc.vendor.ril-daemon` loops in `restarting`, no
  `/dev/socket/rild` exists and `gsm.sim.state` stays empty. LLNDK membership is
  what appends `libnetutils.so` to `/system/etc/llndk.libraries.txt`, which
  linkerconfig turns into `namespace.default.link.system.shared_libs` for the
  vendor namespace, making the real `/system/lib64/libnetutils.so` reachable.
  `unversioned: true` matches that shipped library, which has no version
  definitions, so no symbol-version requirement is introduced for vendor
  consumers; the map file lists all 47 real exports except `__cfi_check`, with
  `last_good_info` tagged `# var` because it is an `OBJECT`, not a function.
  `libnetutils` is the only missing library in the RIL NEEDED closure, the
  blob requires no `libnetutils` symbol version, `libcutils` is already
  `double_loadable` and `liblog` is already LLNDK, so the LLNDK double-loadable
  check passes without further changes. No RIL, SELinux or networking logic is
  touched.
- Patch 0036 restores the framework side of telephony. The device tree never
  shipped an `android.hardware.telephony` declaration, so `PhoneGlobals`
  logs `onCreate()... but not defined FEATURE_TELEPHONY` and skips
  `PhoneFactory.makeDefaultPhones()`: `com.android.phone` runs but registers no
  `phone` or `isub` service and `RILJ` never starts. A Binder service named
  `ril` is not a useful bring-up requirement on this build.
  `frameworks/native/data/etc/android.hardware.telephony.gsm.xml` declares the
  base feature plus gsm/calling/data/messaging/subscription and is copied to
  `/vendor/etc/permissions` alongside the tree's other feature XMLs. On the
  radio side, `RIL.java getRadioProxy()` looks up HIDL `IRadio` 1.6/1.5/1.4
  only (`"IRadio <1.4 is no longer supported."`), while Huawei's rild
  registers `@1.0/1.1` alone; the in-tree Lineage
  `android.hardware.radio@1.4-service.legacy` wrapper fetches each real
  `V1_0::IRadio` slot and re-registers it as `@1.4::IRadio/slot1,slot2`, and
  the device manifest's `android.hardware.radio` version moves `1.1` → `1.4`
  so hwservicemanager's `minorAtLeast` transport lookup still admits rild's
  original `@1.0/@1.1` registrations as well as the wrapper. The sub-service
  proxies (SIM/DATA/NETWORK/…) fall back to the HIDL monolith through
  `RadioServiceProxy.setHidl()`, so HIDL 1.4 alone is sufficient. The host
  `checkvintf --check-compat` with the build's exact dirmaps reports
  `COMPATIBLE` for the bumped manifest: no framework matrix below the
  device's `target-level="3"` exists in this tree, so the deprecation scan
  has no old matrix to flag it with.
- Patch 0037 fixes the confirmed `libril` wrapper crash on request 19
  (`SIGNAL_STRENGTH`) with `RIL_E_RADIO_NOT_AVAILABLE`, a null response and
  zero length. Failed solicited callbacks retain their original error, pointer
  and length. Remapping requires success and at least the complete 56-byte
  `RIL_SignalStrength_v10`; unsolicited signal callbacks use the same length
  guard. Valid remapping and the existing full/oversized-payload normalization
  to 56 bytes are unchanged.
- Patch 0038 changes `TARGET_KERNEL_CONFIG` to
  `hisi3660_defconfig modem.config`. Lineage's kernel helper supports a base
  followed by `.config` fragments and merges this existing fragment before
  `olddefconfig`. It enables the modem's parent Kbuild gate and its IPC/ICC,
  reset, on/off, image-load, NV, UDI and other stock support. Full mode also
  builds OAM/PS/TAF/IMS, including TAF's APPVCOM AT transport. Do not add
  `OBB_SEPARATE=true`: it excludes those directories, and the image-loader's
  phone startup calls `VOS_ModuleInit()` from that full stack. The kernel's
  existing product/platform defaults already select `hi3660`; no extra
  product flags or isolated modem-driver toggles were introduced.
- Patch 0039 changes only the media block in `vendor.prop`, setting
  `debug.stagefright.ccodec=1` instead of `0`. This makes `c2.android.` software
  audio decoders/encoders available and preferred, with XML rank overrides still
  respected. Android software video codecs become available at their normal
  ranks, retaining Huawei OMX video priority. The audio HAL, mixer/policy,
  legacy video XML, kernel and working radio/networking configuration are unchanged.
- The selected kernel builds with Clang `r416183b`, `LLVM=1` and `LLVM_IAS=1`.
  Patch 0015 follows 0007; patch 0016 follows 0008.
- Kernel Clang target selection honors `CLANG_TRIPLE` even when GNU
  `CROSS_COMPILE` is absent, as in the ROM build. GNU toolchain discovery remains
  conditional on an explicit cross prefix.
- Host flags come from Lineage's defaults, preserving the matching bundled libc
  sysroot. The device does not override `HOST_EXTRACFLAGS`, so Kbuild can append
  per-tool include paths.
- The recovery pixel format is an unquoted Make value for JSON/property export.
  The stock build description uses Android 17's `BuildDesc` override key.
- Widevine's init registration includes its HIDL 1.0 parent interfaces. Aptouch
  no longer requests the undefined OEM `dsm` group: `/dev/dsm` is `system:system`,
  and the daemon retains its `system` group. Patch 0016 preserves both fixes on
  blob extraction; patch 0018 applies them to the current vendor files.
- Patch 0014 classifies TEE secure storage as data: `teecd_data_file` has
  `data_file_type` and `core_data_file_type`, while `vendor_teecd_data_file` has
  `data_file_type` without `core_data_file_type` or `vendor_file_type`.
- Patch 0016 copies the native-package blobs from `.bin` to their runtime `.xml`
  paths instead of moving them. Both system and vendor image inputs remain
  available, with the original blob bytes and runtime filenames unchanged.
- Patch 0016 explicitly selects recovery-based, single-slot OTAs with
  `AB_OTA_UPDATER := false` and `BOARD_USES_FULL_RECOVERY_IMAGE := true`.
  `TARGET_OTA_ALLOW_NON_AB` is derived by the platform; no `AB_OTA_PARTITIONS`
  are invented and `PRODUCT_OTA_FORCE_NON_AB_PACKAGE` is not used.
- Device-side recovery-install generation uses the existing `MAKE_RECOVERY_PATCH`
  tool with separate prebuilt-image inputs. The vendor recovery image and install
  script share one Kati edge through `.KATI_IMPLICIT_OUTPUTS`, with direct boot,
  recovery, metadata, fstab and tool prerequisites, not target-files or vendor.img.
  The full recovery resources satisfy `HasRecoveryPatch`; that check is preserved.
- Patch 0016 preserves the device manifest's `target-level="3"` and installs a
  device-scoped `/system/etc/vintf/compatibility_matrix.3.xml`. It retains the seven
  historical required HAL declarations and adds optional vibrator HIDL 1.0 for
  the restored ABI, without requiring a HIDL vibrator runtime service.
- The level-unspecified device framework extension declares 19 legacy blob HAL
  packages / 24 instances, matching the manifest's exact versions and names.
  These optional declarations include configstore 1.1 and Huawei/NXP interfaces;
  blob-only interfaces do not belong in the level-3 matrix's source-definition
  checks. The extension merges into `compatibility_matrix.device.xml` with the
  platform's SELinux metadata. No global FCM or libvintf checks are changed.
- The device-scoped `kernel_config_hi3660_4.9` module uses the canonical Android P
  4.9 metadata unchanged, including minimum `4.9.84` and its original
  qtaguid-or-owner/BPF conditions. The existing `4.9.337` kernel configuration
  satisfies these requirements without further kernel-source changes.

Legacy HAL declarations come from `hardware/interfaces` commit
`227fecd3ed5038d5bf2ac051380eb8eb8427a1ce`,
`compatibility_matrices/compatibility_matrix.3.xml`. The four kernel metadata files
are byte-identical to `kernel/configs` commit
`9f52312263bf8f14c256df317755478d08a09989`, `p/android-4.9/`.

### HealthLoop revert and MADV_WIPEONFORK

- Patch 0019 resolves the revert of
  `5c604b9a737453a93572a8f459b56bf62122f9cd` against the current HealthLoop.
  It removes the BPF filter modules, filter-specific test, program-loading wait,
  and socket attachment. The current userspace event draining, exact
  `SUBSYSTEM=power_supply` matching, and `ENOBUFS` handling are retained.
  `uevent_open_socket(64 * 1024, true)` creates and binds the credential-checked
  socket before nonblocking epoll registration.
- Patch 0020 is the required build companion: it removes the unconditional
  `filterPowerSupplyEvents.o` package from `base_vendor.mk`.
- Patch 0021 is the complete kernel backport, including both manually applied
  `kernel/fork.c` hunks. It supersedes the edited download
  `27a0c2827e4f6ce9a5495a17790bcf90d7a4d910.patch` for clean checkouts.
  Private anonymous mappings accept `MADV_WIPEONFORK` / `MADV_KEEPONFORK`;
  fork skips page-table copying for wiped mappings. The child leaves `anon_vma`
  unset until a page fault, incorporating the upstream parent-VMA reuse fix.
  The export also includes the MPX high-bit prerequisite and corrected mask,
  architecture-specific UAPI constants, smaps reporting, and the upstream
  `wipeonfork` trace label.

Kernel provenance (Linux upstream):

- [`d2cd9ede6e19`](https://github.com/torvalds/linux/commit/d2cd9ede6e193dd7d88b6d27399e96229a551b19): introduce MADV_WIPEONFORK.
- [`df3735c5b40f`](https://github.com/torvalds/linux/commit/df3735c5b40fad8d0d28eb8ab065fe955b3347ee): move MPX to a 64-bit-only VMA flag.
- [`fa87b91c94a8`](https://github.com/torvalds/linux/commit/fa87b91c94a8fd2c8502b6761be2d08a8e9bcf55): use the MPX flag mask, rather than its bit number.
- [`93949bb21b52`](https://github.com/torvalds/linux/commit/93949bb21b52aae924fd26f9775c8655dd9e885e): defer wiped child mappings' anon-VMA preparation until fault.

In the current checkout, the HealthLoop revert is complete as commit
`3bea6480187d836819be727cd53e4bf2cb146ed9` in `hardware/interfaces`.

The kernel's original staged `kernel/fork.c` edits are preserved. The follow-up
correction is a working-tree change; patch 0021 exports the complete final source.
Backups, syntax-only commands/logs, flag audits, and patch/tree verification are
under `out/stanford-diagnostics-user-health-wipeonfork/`.

### Captured early-boot cgroup failure

Mounting pstore in TWRP recovered the actual failed normal-boot log on 2026-11-02.
The manually repacked cmdline is active on kernel `4.9.337`; TWRP/eRecovery itself
runs a separate `4.9.148` kernel. The capture and diagnosis are saved under
[`logs/2026-11-02-stanford/`](logs/2026-11-02-stanford/README.md).

Patch 0023 retries the cpuset-v1 mount without `cpuset_v2_mode` when the kernel
rejects that option with `ENOENT` or `EINVAL`. Huawei's parser returns `ENOENT`
for this unsupported token, aborting cgroup setup before the `system` and `apps`
subdirectories are created. This prevents `ueventd` and `apexd-bootstrap` from
starting and triggers `reboot,bootloader,bootstrap-apexd-failed`.
The retry retains `noprefix` and the mount flags, and a failed required-controller
mount still fails setup. The subsequent user-supplied tombstones reach
audioserver, SurfaceFlinger and zygote64 on kernel `4.9.337`.

### Audio and EGL startup failures

The November 2 tombstones identify two repeatable startup failures.
`tombstone_17` is audioserver dereferencing a null audio factory in
`AudioFlinger::onFirstRef()`. Its BuildId matches the local symbols, resolving
the crash to `AudioFlinger.cpp:351`. The framework supports HIDL 6.0, 7.0 and
7.1 plus AIDL, while the device was installing and declaring HIDL 4.0.

Patch 0024 selects the existing HIDL 6.0 core/effects implementations and updates
both device-manifest and device-scoped FCM 3 requirements. The generic audio
service loads these bridges over `audio.primary.hisi_wrapper`; the wrapper's
legacy C API and primary audio policy remain version 3.0.

`tombstone_22` is zygote64's EGL-loading abort; SurfaceFlinger has the same abort.
Patch 0025 sets `ro.hardware.egl=mali` so the exact-name loader selects the shipped
`libGLES_mali.so` drivers. It also installs `libutilscallstack.vendor` for both
architectures: Mali requires this library, but it was present only in system
and unavailable through the SP-HAL namespace's LLNDK links.

Evidence, validation results and next-boot capture commands are in
[`logs/2026-11-02-stanford-audio-egl/`](logs/2026-11-02-stanford-audio-egl/README.md).
The later normal-boot ADB capture confirms that both HIDL 6.0 audio factories
register and both Mali callstack dependencies are installed. Primary audio and
graphics still encounter the additional linker failures described below.

### Charger-mode capture and power-HAL packaging

The next TWRP capture contains kernel `4.9.337` with `androidboot.mode=charger`
and `normal_reset_type=BR_POWEROFF_CHARGE`. APEX bootstrap exits successfully.
The charger process requests a reboot two seconds after a power-key press;
the kernel restarts at timestamp 39.646 seconds. No kernel panic is recorded.
This capture cannot establish the reported normal boot's progress or wait time.

Pmsg records four power-service loader failures because `libperfmgr.so` is
missing. The library exists as a compiled vendor intermediate, but its module
is absent from exported Make metadata and its file is absent from product and
staged vendor outputs. The Lineage power service starts during both normal and
charger boots; the error's relationship to the normal-boot stall remains unproven.

Patch 0026 adds `hardware/google/pixel/power-libperfmgr` to
`PRODUCT_SOONG_NAMESPACES`. Exporting its parent namespace is not recursive;
the exact namespace makes the existing `libperfmgr.vendor` shared dependency
visible to Make packaging. The source fix and export are verified. Subsequent
read-only inspection confirms the library is installed on the flashed vendor
partition, and normal-boot ADB confirms `android.hardware.power.IPower/default`
is registered.

Captured logs, dependency checks and next-boot instructions are in
[`logs/stanford-after-0025-20261102-221442/`](logs/stanford-after-0025-20261102-221442/README.md).

### Ext4 restored, ART complete, ADB and disk logcat confirmed

The next inspection found F2FS userdata against ext4 ROM/recovery fstabs. After
the user changed the filesystem, the ext4 superblock and a `ro,noload` mount
were verified. See
[`logs/stanford-instant-reboot-20261102-231506/`](logs/stanford-instant-reboot-20261102-231506/README.md).

The longer post-ext4 attempt has no retained pstore or crash reports, but ART
reports successful compilation (`80`) and signing (`STATUS_ALL_OK`). The earlier
unfinished Wi-Fi compilation is superseded by completed artifacts.

The flashed `userdebug` system has `ro.debuggable=0`, inherited from Lineage's
`PRODUCT_NOT_DEBUGGABLE_IN_USERDEBUG` setting. Fresh userdata had no saved USB ADB
configuration or authorized key. USB ADB and rotated all-buffer disk logcat are
now configured in the existing persistent-properties protobuf, preserving all
13 original records, and this computer's public key is installed. Device readback,
protobuf encoding and file metadata were verified. The subsequent normal boot
confirms authenticated shell ADB, running `logcatd`, and populated rotated logs.

The verified configuration backups are in
[`logs/stanford-long-boot-20261102-234657/`](logs/stanford-long-boot-20261102-234657/README.md).

### Normal-boot ADB: graphics linker restart loop

The November 3 ADB capture identifies normal Android on kernel `4.9.337`.
Composer and allocator repeatedly exit with loader failures. Composer's init
`onrestart` restarts SurfaceFlinger, whose `onrestart` restarts zygote. This
explains the recurring framework/media restarts; successful boot is not recorded.

- Patch 0027 restores real `DoNotDestruct` constructor-map globals in
  `libhidlbase` and the Binder/passthrough fallback lookups removed by upstream
  `e29b2ad2157639fd466644154cde7673b052fa8d`. Modern lazy getters remain preferred.
  Huawei display, radio and GNSS libraries require this legacy ABI.
- Patch 0028 adds both architectures of the VNDK 28 configstore 1.0, 1.1 and utils
  client libraries, with their original installed names and complete shared
  dependencies. `libui-v28` pulls them into vendor packaging. The perfgenius shim
  uses `uint64_t` handles to match both ARM and ARM64 composer imports and
  initializes its no-op request handle to zero.
- Patch 0029 selects real legacy ION with
  `$(call soong_config_set_bool,libion,legacy_impl,true)`. The Boolean type is
  required by the current `select()` expressions. It also packages both vendor
  architectures of `libion`, `libexpat`, `libmemtrack` and `libhardware_legacy`.
  These cover the demonstrated graphics, primary-audio and CameraDaemon gaps.

The audio factories and AIDL power, memtrack, vibrator, Wi-Fi and LiveDisplay
services appear in live service listings. Functional HAL operation and completed
boot require the next user-built image. Evidence, source checks and capture
commands are in
[`logs/stanford-adb-boot-20261103-001530/`](logs/stanford-adb-boot-20261103-001530/README.md).

### Previous tombstones: composer skips the legacy mapper

The preceding supplied crashes identify `24.0-20261103-UNOFFICIAL-stanford` on
kernel `4.9.337`. All 44 nonempty text tombstones contain the same composer abort,
`gralloc-mapper is missing`; the other six text files and their protobuf companions
are empty. `tombstone_30` matches the installed vendor `libui` BuildId and resolves
to `frameworks/native/libs/ui/GraphicBufferMapper.cpp:97:5`.

Both mapper 2.0 implementations are already installed, and the manifest declares
32/64-bit passthrough mapper 2.0. The built `libui` skips mapper 2/3 when its
API-36+ gate is active. This build is SDK 37; `android_get_device_api_level()` reads
`ro.build.version.sdk`, so shipping API 24 does not avoid that gate.

Patch 0030 selects the existing device-scoped switch:

```make
$(call soong_config_set_bool,libui,legacy_gralloc,true)
```

This adds `-DLEGACY_GRALLOC` to system/vendor `libui`, restoring legacy mapper
preloading and fallback while keeping mapper preference 5 → 4 → 3 → 2. It does not
replace Huawei's HAL, force mapper 2 when a newer mapper works, or falsify API levels.
The prior typed-Boolean legacy ION selection is retained.

The earlier composer dump maps Huawei gralloc, legacy ION, the configstore clients
and the restored `libhidlbase`, demonstrating progress beyond its preceding loader
failures. This does not establish functional graphics or other HALs. At that stage,
the user-controlled boot did not return ADB within 180 seconds, so no new
normal-boot logcat was obtained. Recovery's logd directory contained only an empty
`event-log-tags`; persistent disk logging on this installation is now uncertain.

Patch application/reversal, four system/vendor ARM/ARM64 syntax-only checks and
typed-Boolean product selection passed. The user subsequently reports that the
mapper issue is gone; the new supplied tombstones contain no composer dump.
This is not comprehensive graphics/HAL validation. The original evidence and
checks are in
[`logs/stanford-mapper-20261103-081205/`](logs/stanford-mapper-20261103-081205/README.md).

### Previous tombstones: optional GPU map aborts system_server

The earlier November 3 set of 46 text/protobuf pairs contains seven `system_server` aborts, 20 NFC
crashes, nine Bluetooth crashes, one Wi-Fi cleanup crash and nine empty pairs.
The seven framework aborts are in `tombstone_17`, `21`, `24`, `27`, `30`, `33`
and `36`, roughly eleven seconds apart. These names refer to the new archived
set, not the previous mapper dumps.

All seven match the current installed and symbol `libmeminfo.so` BuildId
`ab10c047127b17e3311112fcfa6993e5`. PC `0x14d04` resolves to the pathname
`BpfMapRO` constructor at `BpfMap.h:134` / `sysmeminfo.cpp:473`; PC `0x18aac`
is its invalid-map-FD abort branch. The caller is `Debug.getGpuTotalUsageKb()`
through `MemInfoReader` / `AppProfiler`'s cached-app memory snapshot.

Both GPU readers open `/sys/fs/bpf/map_gpuMem_gpu_mem_total_map`. Their old
pathname constructors abort before the subsequent `isValid()` check can handle
an unavailable map. Patch 0031 uses default construction and checked `init()`
in `ReadPerProcessGpuMem()` and `ReadProcessGpuUsageKb()`. Open failure returns
`false` without changing the output; JNI already translates failure to `-1`,
which the framework treats as unavailable GPU statistics.

Successful key lookup, iteration, per-GPU KiB conversion and PID aggregation
are unchanged. Accessible maps retain the existing flag/key/value validation;
the global BPF wrapper, networking, kernel and Mali memtrack implementation are
untouched. Host/vendor/APEX fallback behavior is unchanged. A device regression
test exercises all three GPU APIs when the pinned map is absent, without the
older positive test's API/kernel skip gates.

Fourteen syntax/AST checks, 33 controlled host regression checks, exact patch
reproduction and full reversal pass. The host fixtures use the real BPF wrapper
with synthetic syscall results; these are not on-device execution. No build,
flash or reboot was run by the agent for that source fix. The later post-0031
capture now confirms completed boot and no GPU-map abort in its live window.
Original evidence and source validation are in
[`logs/stanford-system-server-20261103-170709/`](logs/stanford-system-server-20261103-170709/README.md).

### Post-0031 boot, NFC/Bluetooth and camera

[`logs/after-0031-20261103-180616/analysis-stability.json`](logs/after-0031-20261103-180616/analysis-stability.json)
records kernel `4.9.337`, SDK 37, `sys.boot_completed=1`, and unchanged process
identities for system_server, SurfaceFlinger, composer, allocator and audio over
480.19 seconds. Its 240-second live log has no fatal signal or GPU-map abort.
This is sampled boot stability, not comprehensive functional HAL coverage.

The November 7 host capture still describes device time November 3 and ROM
`24.0-20261103-UNOFFICIAL-stanford`. All 50 supplied NFC text tombstones have
`x18=0` at `_GLOBAL__sub_I_HciEventManager.cpp+4`; Bluetooth DropBox crashes also
show `x18=0` through `__init_cpu_features+44` into `__system_property_get+4`.
Host-only Mali v11 emulation completes 257 constructors with final `x18=0`.
It supports the legacy-preload corruption hypothesis but does not trace the
actual inherited device corruption. Patch 0032 is the bounded source mitigation;
its installed ARM64 instructions and NFC/Bluetooth behavior remain unverified.

Camera reported zero devices and no registered provider despite a running
`CameraDaemon hi3660 STF`. Huawei's daemon loads its own provider; the standard
`camera.hi3660.so` C module required by a generic bridge is absent. No generic
provider or sensor workaround has been added. After the user's 0033 rebuild
that changed: `dumpsys media.camera` now reports two devices on provider
`device@3.4/legacy/0`, `CameraService::connect` API2 for camera 0 succeeds and
the `OV12A10HYBIRD` sensor powers up and streams, with sub-camera camId 2
acquired. Capture still fails; see patch 0034.

Static analysis now establishes a concrete startup wait cycle before sensor-plugin
loading. The imaging library's `.init_array[2]` factory iteration constructs a
sensor-controller worker and waits for its Looper, while the daemon's imaging
`dlopen` holds the linker's `g_dl_mutex` (`0x1acb90`). The worker's first
`Looper::prepare` registers a C++ `thread_local` destructor through
`__cxa_thread_atexit` → `__loader_add_thread_local_dtor`, which locks the same
mutex before readiness can be published. Patch 0033 removes that registration
from the worker's path by restoring pthread-key storage. The saved worker thread
`OV12A10HYBIRD` used 80,729 ns of CPU and slept near boot, consistent with a
thread that never completed readiness; actual wait-site and functional recovery
still require a privileged runtime capture. The bounded ELF evidence, 26
excerpts and 67 checked instructions are in
[`logs/camera-looper-offline-20261108/loader-lock-static/`](logs/camera-looper-offline-20261108/loader-lock-static/analysis.json).

Retained/live all-buffer logcat, original tombstone copies, source checks, the
camera correction history and next-test instructions are documented in
[`logs/nfc-bluetooth-camera-20261107-213758/README.md`](logs/nfc-bluetooth-camera-20261107-213758/README.md).
Reconnected logs include backlog: old NFC crashes and Aperture's zero-camera
exception must not be treated as new reconnect-window failures. Baseband remains
separate: `libbalong-ril.so` needs vendor-visible `libnetutils.so` for
`ifc_clear_addresses`; patch 0032 does not address that loader failure and
patch 0035 is the LLNDK fix for it. Patch 0036 then fixes the framework side:
the telephony feature declaration and the IRadio 1.4 bridge.

### Baseband after the user's 0036 rebuild

The 0036 build reported `ro.build.date=Fri Nov 13 23:47:51 EET 2026`.
The telephony features, `phone`/`isub` services, both
`android.hardware.radio@1.4::IRadio` slots and RILJ's HIDL 1.4 fallback are
confirmed. `service check ril` is not the verdict: check `phone` and `isub`
separately, then inspect actual radio/SIM state.

The retained crash has `RIL_onRequestComplete+76`, PC `0x1094`, in
`/vendor/lib64/libril.so`, BuildId `368f9660062ef6754d1a372aa3c952cb`.
The matching pulled ELF executes `ldr w8, [x19, #0x20]` with
`x19=response=NULL`, `w20=error=1`, `x21=responselen=0`; this is the shim's
unchecked LTE `rsrp` read. The RIL callback contract expressly permits null
responses on failure. The radio bridge's subsequent abort/restart follows
rild's death, rather than proving that the bridge itself is broken. Patch
0037 fixes the shim, not the vendor error or modem availability.

Separately, that running kernel disabled `CONFIG_HISI_BALONG_MODEM`,
`CONFIG_HISI_BALONG_MODEM_HI3650`, `CONFIG_BALONG_MODEM_RESET` and
`CONFIG_BALONG_MODEM_ONOFF`. Radio logs show missing `/dev/modem0_reset`,
SIM netlink `Protocol not supported`, failed `/dev/appvcom18` and
`/dev/appvcom34` opens, and repeated `Wait AT port timeout, reset!!!`.
The parent's disabled Kbuild gate excludes even the already-enabled
`CONFIG_HISI_SIM_HOTPLUG` driver. Patch 0038 restores the full in-tree
modem stack, but does not establish that all blob interfaces match this
kernel: no `/dev/modem0_reset` creator or RIL SIM-netlink handler was
identified in these modem sources. The implemented reset/power interface
includes `/sys/devices/platform/balong_power/state`; do not invent device
nodes or weaken permissions to conceal a missing interface.

Evidence and host/configuration-only checks are retained under
[`logs/baseband-0036-20261114-HZBu4J/`](logs/baseband-0036-20261114-HZBu4J/README.md).
These captures span different boots: the initial all-buffer crash has rild
PID 1225, while the later radio capture has PID 1219 then 2009. Do not mix
their timestamps/PIDs. Camera and audio were paused during those captures;
audio investigation resumed after the user's 0038 rebuild, while camera remains paused.

That diagnosis required the user's rebuilt ROM **and updated boot/kernel**, not
only a replacement vendor image. The successful follow-up is recorded below.
For future read-only radio checks, collect:

```sh
adb -s 7BK0217B10003066 shell 'pm list features | grep telephony'
adb -s 7BK0217B10003066 shell 'service check phone'
adb -s 7BK0217B10003066 shell 'service check isub'
adb -s 7BK0217B10003066 shell 'lshal | grep android.hardware.radio@1.4'
adb -s 7BK0217B10003066 shell 'zcat /proc/config.gz | grep -E "HISI_BALONG_MODEM|BALONG_MODEM_(RESET|ONOFF)|NETFILTER_XT_MATCH_(QTAGUID|OWNER)"'
adb -s 7BK0217B10003066 shell 'ls -l /dev/appvcom* /dev/modem0_reset /sys/devices/platform/balong_power/state /sys/devices/platform/his_modem/modem_sysboot_start'
adb -s 7BK0217B10003066 shell 'getprop gsm.sim.state'
adb -s 7BK0217B10003066 shell 'getprop gsm.version.baseband'
adb -s 7BK0217B10003066 logcat -d -b radio -b crash -v threadtime
```

Look for enabled modem config, APPVCOM/boot interfaces, absence of the
signal-response crash, successful AT commands and real SIM/baseband state.
`ro.baseband=unknown` alone is not a failure criterion; it defaults from an
absent `ro.boot.baseband` and is not fixed by changing that property. No
service restart, flash, reboot or camera capture was performed for 0037/0038.

### Post-0038 LTE and Bluetooth results

The installed build now reports `ro.build.date=Sat Nov 14 11:03:00 EET 2026`.
The user confirms LTE/baseband work. Read-only identity capture reports
`gsm.version.baseband=21C30B323S006C000,21C30B323S006C000` and
`gsm.sim.state=LOADED,ABSENT`; the earlier SIM-recovery status is superseded.
Use actual radio/SIM state and `phone`/`isub`, not `service check ril` or
`ro.baseband=unknown`, as bring-up criteria.

Bluetooth is ON, has a valid adapter/factory address ending `88:7E`, and reports
zero crashes. Galaxy S24 pairing and encryption succeeded and the device remains
bonded. A persistent active profile connection is not required for the user's
pairing-only test. Reopening About phone resolved the reported address-display
concern; the user then confirmed Bluetooth is fine. No Bluetooth patch is justified.
This does not establish NFC operation, the installed preload instruction sequences,
or Bluetooth audio playback.

Evidence is in
[`logs/bluetooth-0038-20261114-133729-hf3b73hz/`](logs/bluetooth-0038-20261114-133729-hf3b73hz/),
including `identity.txt`, `bluetooth-manager.txt` and the Settings follow-up.
These captures and the audio captures below share boot ID
`68cc0cc0-32a2-4a22-9ca9-f5e5380e2128`; older baseband captures span different boots.

### Silent audio: disabled Codec2 registration (0039)

Read-only captures during the user's ringtone test show
`Failed to create audio/vorbis decoder`, followed by
`MediaPlayer: Error (1,-2147483648)`. The HAL and HI6403 codec card are present,
the speaker route is selected, and master/media volume are not muted, but
AudioFlinger has no tracks or written frames and all PCM substreams are closed.
The player fails before audio reaches the HAL; this is not evidence of a broken mixer.

The installed `debug.stagefright.ccodec=0` skips every Codec2 component in
`Codec2InfoBuilder::buildMediaCodecList()`. `dumpsys media.player` lists only nine
Huawei video codecs and no audio codecs, despite the registered/running software
Codec2 service and installed APEX Vorbis XML/library. Patch 0039 changes the
property to `1`, enabling Android software audio while preserving OMX video priority
and normal-rank software video fallback. No device property, volume, mixer,
service, kernel or camera setting was changed during the investigation.

The source fix is already applied and exported. The user must rebuild/install
normally, then test ringtone and local media playback. Verify
`getprop debug.stagefright.ccodec` returns `1`, `dumpsys media.player` lists
`c2.android.vorbis.decoder` and other audio codecs, and AudioFlinger writes frames
during playback. Audible recovery remains untested; investigate downstream
speaker/HAL routing only if silence remains after decoder recovery.

Evidence, source checks and retest commands are in
[`logs/audio-0038-20261114-135937-y90g9cii/README.md`](logs/audio-0038-20261114-135937-y90g9cii/README.md).
Camera remains paused; LTE, bpfless networking and the HealthLoop revert are untouched.

## Implementation and dependencies

- Kernels below 5.10 select the legacy path through the shared native
  `isLegacyBpfKernel()` / Java `BpfMap.isLegacyKernel()` gate. The existing
  `ro.bpf.kver_override` handling also applies to this gate.
- `netbpfload` skips the loader chain and sets `bpf.progs_loaded=1`, allowing
  init to start netd. Netd skips its cgroup-v2 startup dependency.
- Socket tagging, foreground/background counter sets, UID cleanup and detailed
  traffic statistics use the kernel's direct `xt_qtaguid` interfaces.
  Cross-UID socket tagging is limited to root/system/DNS app IDs.
- Interface totals use `/proc/net/xt_qtaguid/iface_stat_fmt`, with
  `/proc/net/dev` as a fallback when that file is absent. Detailed UID
  accounting requires `/proc/net/xt_qtaguid/stats`.
- Cumulative snapshots are converted to increments before tag filtering and
  VPN/464xlat adjustments. CLAT socket attribution and interface filtering
  prevent duplicate translated traffic accounting.
- Tethering skips BPF initialization, polling and diagnostics. Network-statistics
  diagnostics handle absent BPF maps.

The kernel must provide `CONFIG_NETFILTER_XT_MATCH_QTAGUID=y` with
`CONFIG_NETFILTER_XT_MATCH_OWNER` disabled: qtaguid supplies the owner match.
It must also untag sockets on final socket release. The selected Huawei kernel
already calls `qtaguid_untag(sock, true)` from `net/ipv4/af_inet.c`; patch 0007
enables the existing implementation.

Netd initializes these nodes with system ownership:

| Node | Mode |
| --- | --- |
| `/proc/net/xt_qtaguid/ctrl` | `0660` |
| `/proc/net/xt_qtaguid/stats` | `0440` |
| `/dev/xt_qtaguid` | `0440` |

### Legacy-path limitations

BPF firewall and permission enforcement, bind-port blocking, ingress-discard
rules, local-network/loopback restrictions and metrics, L4S, network packet
tracing, and BPF tethering/CLAT offload are disabled. BPF-only DSCP policies and
ingress policing also lack their required programs. Software forwarding and
userspace CLAT remain the available paths; hardware behavior needs device testing.

## Validation

Passed:

- Clean-base application of every exported patch using temporary Git indexes;
  resulting trees exactly match the source changes, including all five new
  Connectivity files. Reverse-application checks also passed for 0004–0008,
  0014–0016 and 0018. The refreshed 0014/0016/0018 checks left the real indexes
  unchanged.
- Patch 0036 was regenerated from a clean worktree carrying 0008, 0016, 0022,
  0024, 0025, 0026, 0029 and 0030: forward and reverse application both pass
  and the applied result is byte-identical to the working tree. The host
  `checkvintf --check-compat` with the build's exact dirmaps reports
  `COMPATIBLE` for a device manifest declaring
  `android.hardware.radio@1.4::IRadio/slot1,slot2`.
- The user's 0036 rebuild confirms telephony features, `phone`/`isub`, both
  HIDL 1.4 radio slots and active RILJ fallback. The later 0037/0038 ROM/kernel
  rebuild confirms working LTE/baseband and `gsm.sim.state=LOADED,ABSENT`.
- Patch 0037 passes forward/reverse checks and reproduces exactly
  `hardware/hisi/libril/ril.cpp`, with no other file in its export. Its host
  regression harness passes 145 callback cases under AddressSanitizer and
  UndefinedBehaviorSanitizer; the unpatched source reproduces the null-error
  read at address `0x20`. Failed/null/short forwarding, unrelated callbacks,
  successful remapping and oversized normalization are covered. These are
  host tests, not a device library or ROM build.
- Patch 0038 changes only `BoardConfigCommon.mk` relative to HEAD plus the
  nine earlier device exports; forward/reverse application and exact-file
  checks pass without changing either repository's real index or HEAD.
  Recipe-free Make evaluation of the real BoardConfig and the kernel helper's
  selection expressions confirms the base and fragment paths. Merge-only
  evaluation with the kernel's
  `merge_config.sh -m`, followed by the already-built host `conf --olddefconfig`,
  accepts all 27 modem-fragment settings and changes no effective settings
  outside that fragment. Qtaguid stays enabled, the owner match stays disabled
  and SIM hotplug stays enabled. The fragment is unmodified; its malformed
  ICC test-disable line is ignored and the test's default remains disabled
  in the resolved config. No kernel compilation ran or `out/` output changed.
- Patch 0039 passes forward/reverse application after all ten earlier device
  exports, exactly reproduces `vendor.prop` and changes no other file. The full
  eleven-export device sequence reverses to the recorded clean base; working-tree
  reverse and whitespace checks also pass. All seven recorded real HEADs/indexes,
  staged diffs and unrelated changes, all 38 earlier exports and six `out/`
  artifact fingerprints are preserved. All 39 patch checksums pass. These are
  source/export checks, not rebuilt-device or audible-playback validation; see
  `logs/audio-0038-20261114-135937-y90g9cii/verification-0039.json`.
- Application of supplied patches 0001–0003 reproduces the current `system/bpf`
  changes exactly.
- Git whitespace checks, new native-file formatting against the surrounding
  four-space/100-column C++ style, and `bpfmt` for the changed `Android.bp` files.
- Eight native legacy-statistics parser tests, compiled with C++20,
  `-Wall -Wextra -Werror` and Soong's existing warning suppressions.
- Full standalone kernel build, including linking `vmlinux` and generating
  `Image.gz`, using Clang `r416183b`, `LLVM=1` and `LLVM_IAS=1`.
  All 27 video-codec assembly files match their tested candidates (426 operand
  corrections). Assembly was compared with GNU baselines: identical output or
  equivalent UXTW/MOV encodings.
- The saved `out/stanford-kernel/Image.gz` is 12,499,348 bytes. Its gzip stream,
  ARM64 header, qtaguid configuration, and control/match/init/socket-untag symbols
  were checked. `.config` and `System.map` are saved alongside it.
- The integrated ROM kernel build now succeeds, producing
  `out/target/product/stanford/obj/KERNEL_OBJ/arch/arm64/boot/Image.gz`
  (12,502,793 bytes). Its gzip CRC, ARM64 image magic, and qtaguid/owner
  configuration were checked.
- `lunch lineage_stanford-cp2a-userdebug`.
- Full-ROM attempt 06 passed Soong analysis in 12m20.69s. The VNDK metadata,
  protobuf duplicates and RIL module conflict are resolved.
- The subsequent manual ROM build passed product configuration and reached 62%
  (`134522/216043`) after about five hours. Its single failure was an undeclared
  `chmod` in `BpfHandler.cpp`; adding `<sys/stat.h>` fixes it. The exact failing
  ARM64/APEX31/CFI compiler command now succeeds. Diagnostics and the successful
  retry are saved under `out/stanford-diagnostics-user-62pct/`.
- The next manual incremental build completed another 11,416 steps before
  `netbpfload` rejected an unsigned comparison against the APEX minimum kernel
  version of zero. `isAtLeastKernelVersion()` now directly compares the runtime
  kernel version with the requested version, preserving legacy-kernel handling.
  The exact failing ARM64/APEX31 command now succeeds. Diagnostics and the retry
  are saved under `out/stanford-diagnostics-user-14pct/`.
- A corrected in-memory copy of the latest captured product JSON parses, and the
  current property generator accepts `BuildDesc` with the full stock description.
  The obsolete `PRIVATE_BUILD_DESC` key was confirmed to be rejected. These were
  data-validation checks; the next ROM build is user-run.
- The latest user build successfully linked `modpost`; read-only ELF inspection
  confirms it imports `strtoul@GLIBC_2.2.5`, not `__isoc23_strtoul`.
- Static analysis of all four captured kernel make invocations confirms that
  removing the extra-flags override preserves matching libc sysroots and LLD
  selection. Both SELinux tool Makefiles can append their include path, which
  resolves `classmap.h` and all their other quoted headers. The subsequent user
  build confirms both `genheaders` and `mdp` compiled successfully with that path.
- Static conditional-scope and target-selection checks confirm that the latest
  Makefile fix passes the ARM64 target to kernel C and assembly in all four
  captured ROM invocations, while preserving the successful standalone command's
  target selection. The subsequent user-run integrated kernel build confirms it.
- All 13 Huawei vendor init files pass `host_init_verifier` with the exact passwd
  and property-context arguments from the failed ROM commands. The Widevine and
  aptouch extraction fixups exactly reproduce the edited files and are
  idempotent; Bash syntax validation also passed. Only the verifier and temporary
  fixup tests were run, not a ROM build or the extraction workflow.
- The existing compiled policy reproduces the TEE storage attribute failures.
  A preview of the corrected source attribute memberships passes the two failing
  path-type checks and the vendor-file check against the exact failed-build file
  contexts. This is not a rebuilt-policy result; no policy compiler or build ran.
  Both isolated-compute tests independently pass on the existing policy (exit 0),
  despite 125 diagnostics for the unused `isolated_compute_allowed_property_type`.
  Those messages are nonfatal; no test or security check was disabled.
- The next user-run build regenerated the policy and passed `sepolicy_test`,
  confirming the TEE storage attribute correction. Read-only checks on the
  rebuilt binary policy also pass without an attribute-membership preview.
- Native-package fixups were tested on temporary blob copies with the actual
  `CopyInputDirectory` helper: both old moves reproduce the missing-input error,
  while the corrected copies preserve both files, are idempotent, and pass the
  native-package filter entries. No image or ROM build ran during validation,
  and installed outputs were left unchanged.
- The next user-run build successfully packaged the images and staged target
  files, confirming the native-package copy correction.
- Isolated Make dry runs of the actual board and platform defaults reproduce the
  old A/B mode. The corrected configuration derives non-A/B support, adds the
  updater dependency, exports `AbOtaUpdater=false`, and selects full recovery.
- Isolated Kati analysis of the actual recovery-install rule confirms one explicit
  vendor image output and one implicit script output, with all five prerequisites
  even when late `INSTALLED_*` variables start unset. The earlier verifier counted
  Ninja's `|` separator as an output; correcting that parser resolves the assertion
  without changing the source rule. The input and generated graph are retained.
- Read-only OTA helper checks confirm modern recovery-fstab loading, Huawei's
  partition mappings and required RADIO hook, non-A/B dispatch, byte-identical
  full recovery resources and their install-script hash, `HasRecoveryPatch`, and
  unsuffixed super groups/partitions. Metadata previews and recovery outputs stayed
  in memory; no image builder, OTA writer, or build recipe ran during these checks.
- The final VINTF source passes existing `kconfig_xml_fixup`, `assemble_vintf`, and
  compatibility-matrix schema validation. The extension was assembled with the
  current Soong environment and its empty check manifest, preserving the platform
  SELinux metadata. Static module/package/namespace wiring and `bpfmt` checks pass.
- System-only and vendor-only `checkvintf --check-one` checks pass. Combined
  compatibility passes both without runtime information and with the actual
  `4.9.337` / `obj/KERNEL_OBJ/.config`. These checks used temporary system VINTF
  directories and the existing other partitions/APEX metadata, not rebuilt images.
  System-only warnings about unmapped `/vendor/manifest.xml` are expected.
- Seven negative VINTF regressions reject missing FCM 3, vibrator, or device
  extension declarations; configstore 1.1 incorrectly placed in the leveled
  matrix; a kernel below `4.9.84`; missing Binder IPC; and both qtaguid/owner
  disabled. Original HAL contracts, optional blob instances, canonical kernel
  metadata and unchanged real source/installed files were also verified.
- The new export sequences `0012 + 0019`, `0020`, and `0007 + 0015 + 0021`
  apply from their recorded bases, exactly reproduce the corresponding working
  trees, and reverse to the base trees. Export verification preserves the real
  indexes, including the user's staged kernel changes. Results and tree hashes
  are in `out/stanford-diagnostics-user-health-wipeonfork/export-verification.json`.
- Vendor and recovery HealthLoop pass Clang syntax-only checks using captured
  Soong flags with the removed BPF include paths excluded. `kernel/fork.c`,
  `mm/madvise.c`, and `fs/proc/task_mmu.c` pass syntax-only checks with the actual
  ARM64 kernel flags and generated headers. Existing build outputs are untouched.
- Six ARM/ARM64/x86 VMA-flag configurations pass syntax-only collision checks,
  including MPX with and without protection keys. HealthLoop event draining and
  overflow handling exactly match current HEAD; module-reference, Git whitespace,
  and `bpfmt` checks pass.
- The completed user-built OTA passes ZIP CRC and SHA-256 verification, with
  matching metadata, updater, boot/recovery images, and regenerated full-recovery
  resources. Details are recorded in the latest build status below.
- Patch 0023 applies from its recorded `system/core` base, exactly matches the
  source, and reverses to the full base tree. ARM64, ARM and recovery ARM64
  syntax-only checks pass with the captured Soong flags. Installed-config and
  kernel-parser audits confirm the cpuset option mismatch. Existing build outputs
  and all three checked Git indexes were unchanged. The later tombstones show
  userspace reaching the audio/EGL failures described above. Results are in
  `logs/2026-11-02-stanford/fix-verification.json`.
- Patches 0024–0025 apply after 0008 + 0016 + 0022, reproduce the complete device
  source tree, and reverse with that sequence to the recorded base. Whitespace
  checks pass. All seven inspected Git indexes and staged diffs are preserved,
  including the user's kernel changes; thirteen recorded build artifacts retain
  their sizes, timestamps and available hashes.
- The edited audio manifest and FCM 3 matrix pass `assemble_vintf`, system-only,
  vendor-only and combined `checkvintf`, including the actual `4.9.337` kernel
  configuration. Semantic comparison confirms only the audio versions change.
- Both Mali blobs passed the earlier ELF symbol checks against the installed
  dependencies, using system `libutilscallstack.so` as a symbol-ABI reference.
  Existing module metadata confirms both vendor callstack variants and the HIDL
  6.0 implementation modules. Both vendor libraries are now confirmed installed;
  graphics/audio initialization is still
  blocked by the later captured linker failures.
- Patch 0026 applies after 0008 + 0016 + 0022 + 0024 + 0025, reproduces the full
  device source tree, and reverses with that sequence to the recorded base.
  Whitespace checks pass; all 25 earlier exports retain their recorded hashes.
  Four real indexes/staged diffs, the other repositories' working diffs, seven
  recorded build artifacts and the compiled library are preserved.
- The existing power service passes the ELF symbol checker when supplied with
  the already-compiled vendor `libperfmgr.so`; the library itself passes using
  installed dependencies. Eleven declarations in the newly exported namespace
  have no detected collisions with existing Make-module names. These checks
  validated the source correction and ABI. Later flashed-vendor inspection and
  normal-boot service listings confirm installation and power registration.
- Patches 0027–0029 apply after their respective earlier patches, reproduce the
  complete working trees, and reverse with those sequences to the recorded bases.
  All 26 previous exports, eight real Git indexes/staged diffs, five other working
  diffs and 16 recorded build artifacts are preserved.
- Nineteen syntax-only checks pass: all three edited HIDL translation units in
  system/vendor ARM and ARM64 plus recovery ARM64, both perfgenius architectures,
  and the selected legacy ION source for ARM/ARM64. Compiler ASTs confirm the
  constructor-map names and exact perfgenius signatures required by the blobs.
- Both architectures of all four VNDK wrappers have complete `DT_NEEDED` metadata;
  the three new wrappers retain default ELF checking. Recipe-free Make evaluation
  of the real product file confirms `legacy_impl=true` with Boolean type. Three
  ION structs, seven ioctl/magic definitions and the handle typedef match the
  selected kernel UAPI.
- Eight targeted dependency closures have no remaining missing libraries or
  unexplained imports in the source projection. This uses existing system
  binaries as ABI references for missing vendor libraries and compiler ASTs for
  pending HIDL/perfgenius symbols; it is not rebuilt-image or runtime validation.
  The corrected audit follows Bionic's unversioned-global matching rule, resolving
  the earlier five false-positive `sync_*@LIBSYNC` findings.
- Patch 0030 applies after the seven earlier device exports, reproduces the full
  device source tree and reverses with that sequence to the recorded base.
  All 29 earlier exports, nine real indexes/staged diffs, unrelated working diffs
  and 17 recorded build-artifact fingerprints are preserved.
- Four new system/vendor ARM/ARM64 syntax-only checks pass; each compiler AST
  proves `requireMapper4()` returns `false`. Recipe-free Make evaluation of the
  actual product confirms both `libui.legacy_gralloc` and `libion.legacy_impl`
  are Boolean `true`. These are source/flag projections, not rebuilt binaries.
- Both installed mapper 2.0 implementations export `HIDL_FETCH_IMapper`, have
  matching SONAMEs/architectures, satisfy 4-KiB alignment and have all 12 direct
  dependencies. The stock ELF checker reports only `sync_wait@LIBSYNC` in each;
  the Bionic-aware supplement verifies the real global `sync_wait` definition and
  absent provider version, leaving no unexplained direct imports. The original
  checker results are retained; no check or source was disabled or changed.
- Patch 0031 applies from the recorded clean libmeminfo base, reproduces the
  complete working tree and reverses to the complete base tree. Whitespace checks
  pass. All 22 recorded real indexes/HEADs/staged diffs, unrelated working changes,
  33 refreshed artifact fingerprints, 30 earlier exports and 92 tombstone files
  are preserved.
- Fourteen new Clang syntax/AST checks pass: twelve actual Soong commands cover
  platform/fuzzer, vendor, vendor/APEX, x86/x86_64 host and ARM/ARM64 device-test
  variants; two additional platform-APEX flag projections verify that exclusion.
  Both platform GPU readers use default construction and checked `init()`, while
  host/vendor/APEX GPU bodies remain BPF-free. Public headers/build metadata and
  all accounting code outside the two map-open blocks are byte-identical.
- Thirty-three controlled host checks reproduce the original missing-map abort
  in all three GPU APIs, then verify nonfatal `ENOENT`, `EACCES`, `EPERM`, `ENOSYS`,
  `EINVAL` and `EOPNOTSUPP` failures on simulated 4.9/5.10 kernels. Successful
  multi-GPU accounting, empty maps, absent keys, read errors, output preservation,
  FD closure and later map availability pass. Accessible-map metadata failures
  remain fatal, and host/vendor/APEX fallbacks retain their existing behavior.
- Patch 0032 applies from the recorded clean frameworks/base commit, reproduces
  the exact file and complete source tree, and reverses to the complete base tree.
  Working-tree reverse application and whitespace checks pass without changing
  the real index. The export SHA-256 is
  `b9d4aa7bc8de33cebec7f1922c34f34f44efecbbc2dc4a2c9c377dfff9a2f120`.
- Ten source-only syntax/AST checks pass for 0032: four actual ARM/ARM64 Soong
  flag sets and one explicit SCS/CFI projection, each on original and edited
  source. JNI signatures/registration remain unchanged, both ARM64 saves and
  restores are inline in the same function, and no security-disable attribute
  was added. These checks do not generate or validate installed instructions.
- The post-zygote-edit preservation baseline covers 23 repository states/indexes,
  54 artifact fingerprints, 31 previous exports and 100 original tombstone files.
  `logs/nfc-bluetooth-camera-20261107-213758/workspace-verification-0032.json`
  records the final comparison; the baseline covers validation/export/docs after
  the zygote edit, not the preceding editing interval.
- Camera v3 reproduces the expanded relocated-table inspection and checks 62
  instructions across 34 bounded excerpts of four ARM64 ELFs. The 16 original
  and 33 v2 archived diagnostic files and retained outputs still match their
  manifests. These are static checks, not camera execution or a wait-site proof.
- Patch 0033 applies from the recorded clean `system/core` commit, reproduces the
  exact `libutils/Looper.cpp` and complete source tree, and reverses to the
  complete base tree. The export contains only `libutils/Looper.cpp`; the
  unrelated `libprocessgroup/setup/cgroup_map_write.cpp` 0023 change is
  byte-identical to its published export and untouched by 0033. Working-tree
  reverse application and whitespace checks pass without changing the real index.
  The export SHA-256 is
  `20b59e6e4aae9f5679996526fbcdd1dc48ef00b874fe3a8ae2595d46965a126c`.
- Fourteen source-only syntax/AST checks pass for 0033: seven actual Soong
  variant flag sets (platform/vendor ARM64+ARM, recovery ARM64, host x86_64+x86)
  on original and edited source. Each original AST confirms a dynamic
  `gThreadLocalLooper`; each edited AST has no Looper TLS, keeps
  `getForThread`/`setForThread`/`prepare` mangled names and types unchanged, and
  keeps both pthread callbacks at internal linkage. No object code or image was
  generated; no build tool ran.
- The camera loader-lock archive checks six existing ARM64 ELFs, 26 bounded
  disassembly excerpts, 67 instruction/PLT assertions and seven relocated
  pointers, including `dlopen_ext` (`0x5ec5c`) and
  `__loader_add_thread_local_dtor` (`0x7c24c`) both locking `g_dl_mutex`
  (`0x1acb90`). This is supporting static evidence; the vendor `libutils.so`
  identity is not independently matched to the saved device, and no device
  stack was observed.
- Patch 0034 applies from the recorded clean `system/media` commit
  `f150131cfd6d8dacecf86a3e0cded02d249296a4`, reproduces the exact
  `camera/Android.bp` and complete source tree, and reverses to the complete
  base tree. The export contains only `camera/Android.bp`; `frameworks/av`
  stays clean and `system/core` still holds exactly the 0023 and 0033 working
  changes, with the 0023 diff byte-identical to its published export.
  Working-tree reverse application, whitespace and `bpfmt` formatting checks
  pass without changing the real index. Eighteen source-only checks pass,
  including `bpfmt -d` on both the edited and untouched file (no build tool
  produced object code). The export SHA-256 is
  `23020c01fa4070058e1bba9438d5f776aca5d162eaf8b848f07837ee7dfc20c6`.
- The fresh pre-edit preservation baseline covers 23 repository states/indexes,
  32 exports, 92 build artifacts and 806 prior capture files
  (`logs/camera-looper-offline-20261108/before-edit/manifest.json`); the 0033
  comparison in that directory's `workspace-verification-0033.json` passed
  completely. The comparison after 0034 is in the same directory's
  `workspace-verification.json`: all 23 repository states/indexes, all 32
  previously published exports and all 806 prior capture files still match, and
  `logs/camera-metadata-interposition-20261108/workspace-preservation-0034.json`
  records that the only 41 mismatches are `out/` build outputs rewritten by the
  user's own 0033 rebuild (`Looper.o` variants, `.ninja_log`, combined ninja,
  `boot.img`, `lineage_stanford-ota.zip`, `Image.gz`, `system.img`, `vendor.img`,
  `libutils.so` and other linked libraries). No snapshot was re-run. All 34
  published patches pass `sha256sum -c`.

Kernel `checkpatch.pl` reports zero errors and three warnings: one upstream-style
over-80-column flag definition and two diagnostics for consecutive `MADV_*` case
labels sharing a `return true`. These were reviewed; the complete log is retained.

Five NetworkStatsFactory regressions and one Tethering regression are included.
Full-ROM and recovery/OTA packaging succeeded in the later user build. Normal-boot
ADB confirms power/audio-factory registration, and post-0031 completed boot and
sampled graphics/framework stability are now recorded. The earlier 0032/0033 build
(`ro.build.date=Sun Nov 8 19:40:00 EET 2026`) was installed and verified: the
pulled vendor `libutils.so` matches the pthread-key build, camera enumerates
two devices, and that capture motivated patch 0034. Current LTE/baseband and
Bluetooth pairing are confirmed above. Audible audio recovery after 0039,
NFC, Bluetooth audio, camera capture, Java regression execution and full device
validation remain unverified; camera work is paused.
Attempt 06 then stopped at Kati's product-package check for the old memtrack,
power, vendor C++ runtime, Trust and reference-RIL packages. Their device
configuration changes and the memtrack adapter are now applied and exported.
Attempts 07–09 lost their background runners; attempt 10's foreground tool call
was interrupted. The preceding user-run incremental build reached 22%
(`15862/69482`) after about an hour, then stopped while merging `product_config.json`
because `RecoveryPixelFormat` was double-quoted. Patch 0016 fixes the source value;
patch 0017 also migrates the rejected build-description override. The failed
command and original input JSON files are saved under
`out/stanford-diagnostics-user-22pct/`.

An earlier user-run build completed another 21,701 steps before kernel host-tool
linking failed with undefined `__isoc23_strtoul` in `modpost`. The device's
`HOSTCFLAGS` override removed the compile sysroot, so host headers from
`/usr/include` were used with the older bundled link-time libc. Patch 0016 removes
that override. The failed command, error output, and recorded `modpost` compilation
dependencies are saved under `out/stanford-diagnostics-user-kernel-host/`.

The following user-run build completed another 644 steps and successfully linked
`modpost`, then failed to find `classmap.h` in both `genheaders` and `mdp`. The
intermediate `HOST_EXTRACFLAGS` command-line setting blocked the SELinux Makefiles'
own include-path additions. Patch 0016 now removes the device's extra host flags
entirely, preserving both Lineage's sysroot and Kbuild's per-tool includes. Actual
compilation of that correction was confirmed by the next user build. Diagnostics
are saved under `out/stanford-diagnostics-user-kernel-classmap/`.

A subsequent user-run build completed another 477 steps, passed the SELinux
host-tool builds, then failed at ARM64 `asm-offsets.s` with invalid `sp` and
immediate-constraint errors. The recorded kernel flags lacked `--target`:
`CLANG_TRIPLE=aarch64-linux-gnu-` was supplied, but this kernel only honored it
inside a nonempty `CROSS_COMPILE` gate. Patch 0015 decouples explicit target
selection from GNU toolchain discovery. Compilation was confirmed by the
successful integrated kernel build below; diagnostics are saved under
`out/stanford-diagnostics-user-kernel-target/`.

The previous user-run build completed another 14,965 steps and successfully built
the integrated kernel, then stopped at two vendor init checks: missing Widevine
HIDL parent registrations and an undefined aptouch `dsm` group. Both are fixed
and pass the verifier. Error output, the successful kernel log, original init
files, and validation logs are saved under `out/stanford-diagnostics-user-init/`.
The next user-run incremental build stopped at `sepolicy_test`: TEE labels under
`/data` lacked `data_file_type`, and the legacy paths also lacked
`core_data_file_type`. Patch 0014 corrects both type declarations without moving
the blob-dependent paths or granting new explicit access rules. The repeated
isolated-compute messages are harmless missing-unused-attribute lookups.
Diagnostics and standalone test/preview logs are saved under
`out/stanford-diagnostics-user-sepolicy/`. The next user build passed the
rebuilt-policy test.

An earlier user-run build completed another 3,625 steps, then failed while
packaging `system.img`: `native_packages.bin` was a declared image input, but
the device's `.xml` fixup had moved it away. Vendor packaging has the same
problem. Patch 0016 now copies instead, preserving both declared files and
the original binary contents. Error output, file lists, the passing policy-test
log, original fixups, and temporary-copy validation are saved under
`out/stanford-diagnostics-user-native-packages/`. Image packaging and target-files
staging succeeded in the next user-run build.

### Latest ROM build status

The user's 0037/0038 ROM/kernel rebuild is installed, reporting
`ro.build.date=Sat Nov 14 11:03:00 EET 2026` and completed boot. LTE/baseband
and the loaded SIM are confirmed; Bluetooth address display and Galaxy S24
pairing are resolved without a new Bluetooth patch. Audio playback is silent
because the current codec list has no audio decoders. Patch 0039 is source-only
and awaits the user's next rebuild/install and ringtone/media test.

Keep `out/` and run `m -j$(nproc) bacon` yourself from the existing
`lineage_stanford-cp2a-userdebug` source shell when ready, then install normally.
Use the read-only audio checks above after user-started playback. No ROM,
kernel, image or OTA build, flash, reboot, service restart, playback/recording,
volume/property change or camera capture was performed by the agent for 0039.
The newest OTA package has not been independently revalidated; working radio
and bpfless networking are unchanged. Camera remains paused.

### Earlier 0033 ROM build status

Read-only captures now confirm normal Android `4.9.337`, SDK 37, ROM
`24.0-20261103-UNOFFICIAL-stanford`, and completed boot. The post-0031 stability
record is described above. Later NFC/Bluetooth startup failures motivated 0032;
the established loader-lock cycle motivated 0033, whose rebuild was then the
installed build (`ro.build.date=Sun Nov 8 19:40:00 EET 2026`,
`sys.boot_completed=1`).

That build is verified from read-only captures: the pulled 64-bit vendor
`libutils.so` is SHA-256
`7ef6e512e7e09428245c21d040809e87c803af01359beeceb2cda6039d843b89`,
BuildId `425f427e19114c379afec293d773e5ee`, resolves `pthread_once@LIBC` and
has zero `cxa_thread_atexit` references, and `CameraDaemon` now enumerates two
devices. Capture still fails: `checkRequest: metadata error!` follows
`validate_camera_metadata_structure: Entry index 22 (0x10037) had tag type -1,
but the type was 0` (16199 occurrences, the only distinct validation error),
then `illegal capture request!` and `Unable to submit capture request 1 to HAL
device: Invalid argument (-22)` with `Error: code: 3, type: RECOVERABLE`.
Patch 0034 addresses exactly that path and was not yet built or installed in
that capture. Camera work is now paused; no new capture was attempted for 0039.
The 64-bit preload JNI sequences at `0x268d68` / `0x268d6c` were measured on
the earlier build and have not been re-measured on this one.

Do not claim camera recovery from provider enumeration alone. When the user
explicitly resumes camera work, follow the agreed bounded capture limits and
obtain permission before shooting. NFC and the installed preload instructions
still need independent verification; current Bluetooth pairing is covered above.

No ROM, kernel, image or OTA build, flash, reboot, or phone configuration change
was performed during this NFC/Bluetooth/camera investigation. USB logcat is
captured again; current disk-log persistence is not inferred from USB capture.
The newest OTA package has not been independently revalidated. Radio loader and
Wi-Fi cleanup faults remain separate from 0032/0033/0034 and working bpfless networking.

The earlier supplied tombstones identify `24.0-20261102-UNOFFICIAL-stanford`,
kernel `4.9.337`, and ART files under `/data`. That build reaches the audio and
graphics startup failures addressed by patches 0024–0025. Its OTA has not been
revalidated here.

The earlier package verified on 2026-11-01 was
`out/target/product/stanford/lineage_stanford-ota.zip` (1,193,655,899 bytes).
All 27 ZIP entries passed CRC verification, and its SHA-256 matched the published
`lineage-24.0-20261101-UNOFFICIAL-stanford.zip.sha256sum`:

```text
4d5af9e42b0befde73a6e9481369196b7093cb584b998915ca1715feb3814ec4
```

Text and protobuf OTA metadata matched that build's outputs; the package
identified a `BLOCK` update for `stanford`. Packaged boot, recovery,
recovery-vendor, and updater bytes matched the build outputs. Both product and
staged target-files metadata selected non-A/B/full-recovery mode and unsuffixed
dynamic partitions. Installed/staged recovery images and install scripts
matched, including the script's recovery size and SHA-1. The OTA writes
`boot.img` to `kernel` and the Huawei hook writes `recovery_vendor.img` to
`recovery_vendor`.

Artifact checks are in
`out/stanford-diagnostics-user-health-wipeonfork/ota-verification.json`.
An initial assertion incorrectly expected the OTA script to flash `recovery.img`
directly; the corrected check follows the actual Huawei write targets and verifies
the vendor full-recovery resources separately. The initial report is retained.

That verified November 1 package predates patches 0019–0032.

### Resolved VINTF and OTA packaging failures

An earlier user-run build stopped after 1m58.47s: 37 steps done, one failure, and
3,548 remaining. The failing `check_vintf_system.log` rejected the restored
`android.hardware.vibrator@1.0` package because no framework matrix declared it.
The same build's combined check also reported missing FCM version 3 and
undeclared Huawei/NXP instances. The Rust `tagged-globals` warning is nonfatal.

Patch 0016 now supplies the device-scoped level-3 HAL/kernel matrix and optional
framework extension described above, without raising the device target level or
disabling VINTF checks. The final source passes all four standalone VINTF checks
and all seven negative regressions. The subsequent user build completed ROM
packaging, confirmed by the artifact checks above.

The earlier failures, original source/exports, canonical metadata/provenance,
validation runner, final XML outputs and logs are under
`out/stanford-diagnostics-user-vintf/`; the passing results are in
`final-source-validation/`. The refreshed 0008 + 0016 exports apply cleanly,
match source tree `b9ead34b1f690e93863e4b05a0c7166f32fc8f65`, and reverse to the
recorded base without changing the real Git index.

The preceding user-run build completed 5,343 steps in 13m49.22s, with one failure
and 3,565 remaining. OTA generation stopped with:

```text
AssertionError: META/ab_partitions.txt is required for ab_update.
```

Android 17 defaults an unset `AB_OTA_UPDATER` to `true`, but Stanford's physical
and logical partitions are single-slot. Inheriting `non_ab_device.mk` only adds
`applypatch`; it does not disable A/B or generate the vendor recovery resources.
Patch 0016 now explicitly selects non-A/B/full-recovery mode and restores
recovery-install generation without bypassing the OTA checks.

The failure, original metadata/configuration, packaged fstab, image inventory,
successful isolated validations, export check, and retained Kati graph are under
`out/stanford-diagnostics-user-ota-mode/`.

The completed user build regenerated both product and staged target-files metadata
and recovery resources. Artifact checks confirm:

- Non-A/B metadata with `allow_non_ab=true`, `full_recovery_image=true`, and no
  `ab_update=true`.
- `OTA/bin/updater`, `VENDOR/etc/recovery.img`,
  `VENDOR/bin/install-recovery.sh`, and `RADIO/recovery_vendor.img` are present.
- Unsuffixed super groups and logical partitions.

No ROM, kernel, image, or OTA build ran during the OTA/VINTF or HealthLoop/kernel
backport fixes. Further builds are run by the user with `m -j$(nproc) bacon`
(last recorded CPU count: 12).

Kernel diagnostics: `out/stanford-kernel-05.log`.
ROM diagnostics: `out/stanford-bacon-06.log` and subsequent numbered attempts.
Completed device boot and sampled key-process stability are confirmed. Functional
HAL coverage, detailed accounting, VPN, CLAT and tethering validation remain
pending; existing working bpfless networking has not been changed.
The kernel command line still sets `androidboot.selinux=permissive`; enforcing-mode
device validation is also pending.

### Reproduce the standalone kernel build

From the Android source root:

```sh
export PATH="$PWD/prebuilts/clang/kernel/linux-x86/clang-r416183b/bin:$PATH"
KOUT=/tmp/opencode/stanford-qtaguid-build
make -C kernel/huawei/hi3660 O="$KOUT" ARCH=arm64 LLVM=1 LLVM_IAS=1 \
  CLANG_TRIPLE=aarch64-linux-gnu- CROSS_COMPILE=aarch64-linux-gnu- hisi3660_defconfig
make -C kernel/huawei/hi3660 O="$KOUT" ARCH=arm64 LLVM=1 LLVM_IAS=1 \
  CLANG_TRIPLE=aarch64-linux-gnu- CROSS_COMPILE=aarch64-linux-gnu- -j4 Image.gz
```

### Reproduce the native tests

From the Android source root:

```sh
clang++ -std=c++20 -Wall -Wextra -Werror \
  -Wno-missing-field-initializers -Wno-deprecated-copy -pthread \
  -I packages/modules/Connectivity/service-t/native/libs/libnetworkstats/include \
  -I external/googletest/googletest/include \
  -I external/googletest/googletest \
  packages/modules/Connectivity/service-t/native/libs/libnetworkstats/LegacyNetworkStats.cpp \
  packages/modules/Connectivity/service-t/native/libs/libnetworkstats/LegacyNetworkStatsTest.cpp \
  external/googletest/googletest/src/gtest-all.cc \
  external/googletest/googletest/src/gtest_main.cc \
  -o /tmp/opencode/legacy_networkstats_test
/tmp/opencode/legacy_networkstats_test
```

The relevant Android validation targets include
`legacy_networkstats_test`, `libnetworkstats`, `libnetd_updatable`, `libdns_helper`,
`libservice-connectivity`, `service-connectivity`, `netd`, `netbpfload`,
`selinux_policy`, `ConnectivityUnitTests`, `TetheringTests`, `libmeminfo` and
`libmeminfo_test`.

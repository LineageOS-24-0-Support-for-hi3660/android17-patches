# Stanford boot and HAL logging

Updated 2026-11-07: normal Android boot is confirmed after patch 0031. The
[NFC/Bluetooth/camera capture](logs/nfc-bluetooth-camera-20261107-213758/README.md)
contains the new logs and source-only patch 0032 mitigation. Its rebuild and
device tests are still user-controlled; camera needs a privileged backtrace.
The failed-boot/recovery instructions below remain a fallback, not the current
boot diagnosis.

Patch `0022-hi3660-common-Enable-boot-diagnostics.patch` changes
`device/huawei/hi3660-common/BoardConfigCommon.mk`. Huawei's boot-image recipe
passes `BOARD_KERNEL_CMDLINE` to the normal kernel image (`boot.img`, installed
on the `kernel` partition). `CONFIG_CMDLINE_EXTEND=y` already preserves these
image arguments alongside the kernel's built-in device-discovery arguments.
Do not enable `CONFIG_CMDLINE_FORCE`: it would discard needed bootloader data.

Apply after patches 0008 and 0016 on a clean device checkout:

```sh
git -C device/huawei/hi3660-common apply /home/friendlycatt/bpfless/0022-hi3660-common-Enable-boot-diagnostics.patch
```

The changes are already applied in the current checkout. For a cmdline-only
change, you can unpack the existing `boot.img`, update its cmdline, and repack it
using the same compiled kernel. Preserve the existing boot arguments, image
format, ramdisk and AVB handling, then install the edited image on `kernel`.
The user's manual repack was confirmed in both the flashed image header and the
normal-boot pstore log on 2026-11-02; recompiling the kernel is unnecessary for
these logging arguments. A later build will include them through patch 0022.

Updating `recovery.img` alone does not update this cmdline. TWRP running from
eRecovery can use the separate `erecovery_kernel` partition; its own
`/proc/cmdline` then describes that recovery kernel, not the edited normal kernel.

## Diagnostic arguments

Only `eng` and `userdebug` builds receive:

```text
loglevel=8 ignore_loglevel log_buf_len=16M printk.devkmsg=on
androidboot.init_fatal_panic=true panic=10
```

- `loglevel=8` and `ignore_loglevel` allow all kernel message levels on consoles,
  including the persistent console, even if init later lowers the console level.
- `log_buf_len=16M` enlarges the volatile kernel ring buffer. It does **not** enlarge
  Huawei's reserved persistent RAM area.
- `printk.devkmsg=on` removes kernel-side rate limiting of userspace writes to
  `/dev/kmsg`, including init's kernel logging. It does not redirect logcat there.
- `androidboot.init_fatal_panic=true` requests a kernel panic after a fatal init
  error/backtrace instead of an ordinary recovery reboot, so panic logging can
  record the failure. Explicit service `reboot_on_failure` requests still use
  their configured reboot target, as in the captured APEX bootstrap failure.
- `panic=10` requests a reboot ten seconds after a kernel panic. Huawei's own
  blackbox/watchdog handling may reset the device sooner; retention is not
  guaranteed, particularly after power loss or repeated boots.

The existing recovery target remains the fallback if init cannot trigger a
panic. `initcall_debug=n` stays disabled to avoid burying the relevant init
failure in driver timing output. `user` builds retain `loglevel=4` and do not
receive the diagnostic panic or verbosity arguments. No kernel configuration,
SELinux mode, bootloader recovery-selection flags, or RAM reservations are changed.

## Capture the failed boot

1. In recovery, choose **Reboot → System** to attempt one normal Android boot
   with the updated kernel boot image.
2. If ADB works while Android is stuck, capture the actual normal-boot logcat:

   ```sh
   adb logcat -b all -v threadtime > failed-boot-logcat.txt
   ```

   Stop the command with Ctrl+C after capturing the failure. Cmdline options do
   not make ADB available before its daemon starts.

3. After the failure, enter recovery directly, without another normal Android
   boot, charger-mode boot, factory reset, or power-off. Check whether pstore is
   mounted:

   ```sh
   adb shell grep pstore /proc/mounts
   ```

   If there is no pstore mount, mount it before pulling. The connected TWRP
   `3.2.1-0` required this step; Lineage recovery mounts it automatically:

   ```sh
   adb shell mount -t pstore pstore /sys/fs/pstore
   ```

   Pull the previous-boot records immediately:

   ```sh
   adb shell ls -l /sys/fs/pstore
   adb pull /sys/fs/pstore ./failed-boot-pstore
   adb shell uname -a > recovery-uname.txt
   adb shell cat /proc/cmdline > recovery-cmdline.txt
   adb shell dmesg > recovery-current-dmesg.txt
   ```

   Keep the complete directory, especially `console-ramoops*`, `dmesg-ramoops*`,
   and `pmsg-ramoops*`. Confirm the failed normal boot's kernel version and
   logging arguments from the persistent console itself:

   ```sh
   grep -E 'Linux version|Kernel command line|log_buf_len:' failed-boot-pstore/console-ramoops*
   ```

   The three `recovery-*` files describe the current recovery boot. In the
   captured case, recovery reports `4.9.148` without the diagnostic arguments,
   while pstore correctly contains normal Android `4.9.337` with all six arguments
   and a 16 MiB log buffer.

   If records are absent, report that alongside the cmdline and recovery dmesg;
   do not assume an empty directory means Android booted successfully.

   Check the retained command line's boot mode as well as its kernel version.
   `androidboot.mode=charger` with `BR_POWEROFF_CHARGE` identifies an off-mode
   charging run. Such a record cannot establish the preceding normal Android
   boot's progress or wait time. An intervening charger boot can replace the
   normal-boot console in pstore.

**Do not use `/cache/recovery/last_kmsg*` as the failed Android boot capture.**
Recovery's `save_kernel_log()` reads its current kernel ring buffer, which is
why the supplied files contain recovery only and some numbered files are identical.

## ADB and disk logcat on the current installation

The flashed `userdebug` system was inspected on 2026-11-03 and has
`ro.debuggable=0`. Lineage sets `PRODUCT_NOT_DEBUGGABLE_IN_USERDEBUG := true`
in its authenticated-ADB configuration. With freshly formatted userdata and no
saved USB configuration, init therefore defaults to USB ADB disabled.

The existing argument `androidboot.apex.early_adbd=true` makes apexd include
`com.android.adbd` in the bootstrap APEX set. It does not select USB functions,
start the daemon, or authorize a computer. A standalone `androidboot.adb=1`
argument has no matching enable handler in this device's USB init scripts.

Recovery-side configuration was previously installed and verified in normal Android:

```text
persist.sys.usb.config=adb
persist.logd.logpersistd=logcatd
persist.logd.logpersistd.buffer=all
persist.logd.logpersistd.rotate_kbytes=1024
persist.logd.logpersistd.size=64
```

The modern `/data/property/persistent_properties` protobuf was backed up and
updated while preserving its 13 existing records. This computer's public key
was installed at `/data/misc/adb/adb_keys`. Both files' bytes, ownership,
permissions and SELinux labels were verified. The logger script and its init
file were also verified on the flashed system.

Earlier normal-boot ADB was independently confirmed on kernel `4.9.337`, with
UID 2000 shell access. `logcatd` was running, and `/data/misc/logd/logcat` plus
rotated files contained logs. The
[normal-boot capture](logs/stanford-adb-boot-20261103-001530/README.md) records these
checks.

During the earlier November 3 mapper investigation, TWRP's logd directory contained
only an empty `event-log-tags`. ADB then did not return within 180 seconds of the
user's System boot attempt. Later post-0031 and November 7 captures now confirm
normal Android ADB and `sys.boot_completed=1`; that old timeout no longer
describes the current boot status. Current disk persistence still needs its own
`logcatd`/file check: a successful USB logcat stream does not prove disk logging
is enabled. No logging/property configuration was changed during this investigation.

For a later failure where USB is unavailable, return directly to recovery and collect:

```sh
adb -s 7BK0217B10003066 pull /data/misc/logd ./normal-boot-logd
```

The logger retains 64 rotated 1,024-KiB files plus the active file. TWRP's ordinary
`setprop` and individual legacy `persist.*` files do not replace the normal ROM's
modern persistent-property store. See the
[configuration and verification record](logs/stanford-long-boot-20261102-234657/next-boot-configuration/README.md).

## Confirmed capture and next boot

The first normal-boot capture is saved at
`/home/friendlycatt/bpfless/logs/2026-11-02-stanford/pstore/console-ramoops-0`
(392,415 bytes). See the [diagnosis](logs/2026-11-02-stanford/README.md).

Patch `0023-system-core-Support-legacy-cpuset-mounts.patch` addresses the observed
cpuset mount failure in `libprocessgroup_setup`. Later normal-boot tombstones
reach audioserver, SurfaceFlinger and zygote64; patches 0024–0025 address their
audio/EGL startup failures.

The [post-0025 capture](logs/stanford-after-0025-20261102-221442/README.md)
contains a charger-mode run with successful APEX bootstrap and a power-key-triggered
reboot. It also exposes a missing `libperfmgr.so` dependency; patch 0026 exports
its build namespace for vendor packaging. Subsequent read-only inspection confirms
the dependency is installed on the flashed vendor partition; normal-boot ADB also
confirms `android.hardware.power.IPower/default` is registered.

The [earlier longer boot](logs/stanford-long-boot-20261102-234657/README.md) reaches
successful ART compilation and signing after ext4 was restored. Pstore and crash
reports were empty. The subsequent live ADB capture identifies graphics loader
failures causing SurfaceFlinger/zygote restarts; patches 0027–0029 address their
dependencies and legacy ABI in source.

The [preceding mapper tombstones](logs/stanford-mapper-20261103-081205/README.md)
show 44 identical composer aborts after its former missing libraries load. Patch
0030 enables the existing typed-Boolean `libui.legacy_gralloc` switch so Android
17's `libui` can preload and fall back to passthrough mapper 2.0. Both 32/64-bit
implementations are already installed. The user subsequently reports that the
mapper issue is gone; the new supplied set contains no composer dump. This does
not establish comprehensive graphics/HAL stability.

The [previous tombstones](logs/stanford-system-server-20261103-170709/README.md)
identify seven `system_server` aborts in optional GPU BPF-map accounting. Patch
0031 makes missing/inaccessible-map reads return failure instead of aborting;
JNI already reports those statistics as unavailable. Source/export checks pass.
The [post-0031 stability record](logs/after-0031-20261103-180616/analysis-stability.json)
now confirms completed boot, unchanged key-process identities for 480.19 seconds,
and no fatal signal or GPU-map abort in a 240-second live stream.

The new supplied set contains 50 NFC crashes with `x18=0`; Bluetooth DropBox
also shows a null `x18` during native initialization. Patch 0032 saves/restores
ARM64 `x18` inline at both zygote preload JNI boundaries without disabling
SCS/CFI. The installed build was produced from source containing it, but the
installed preload sequences have not been re-measured and NFC/Bluetooth
function is still unvalidated.

Camera's zero-device/provider state was traced statically to a loader-lock
wait cycle: Huawei's constructor waits for the sensor worker's Looper while the
imaging `dlopen` holds `g_dl_mutex`, and the worker's modern C++
`thread_local` destructor registration takes that same mutex before readiness
can be published. Patch 0033 restores pthread-key Looper storage so
`Looper::prepare` no longer registers a C++ TLS destructor. That rebuild is the
currently installed build (`ro.build.date=Sun Nov 8 19:40:00 EET 2026`), and
it restored enumeration: `dumpsys media.camera` reports two devices on provider
`device@3.4/legacy/0` and the `OV12A10HYBIRD` sensor streams.

Capture is still rejected, and patch 0034 is the fix awaiting the next rebuild.
Root cause: the vendor `CameraDaemon` executable exports its own older
`camera_metadata_section_bounds` (224 bytes, 28 sections,
`ANDROID_CONTROL = {0x10000, 0x1002b}`), and as the main executable it wins
global symbol lookup over `/system/lib64/libcamera_metadata.so` (288 bytes, 36
sections, `ANDROID_CONTROL` ending `0x1003f`). The validator reads the table
through a preemptible `R_AARCH64_GLOB_DAT` GOT entry at `0xD360`, so
`ANDROID_CONTROL_AUTOFRAMING` (`0x10037`) returns tag type `-1` and every
request fails. `0034-system-media-Prevent-camera-metadata-table-interposition.patch`
adds `ldflags: ["-Wl,-Bsymbolic"]` to `libcamera_metadata` so its internal
loads bind to its own current table. The saved device's wait site was never
observed with a privileged backtrace.

## After the user's 0032/0033/0034 rebuild/install

The user controls all builds, boots and recovery actions. Keep the existing
`out/`; do not clean it. Confirm the rebuilt and pulled 64-bit
`libandroid_runtime.so` agree, and inspect both `nativePreload*` JNI functions:
each must save `x18` before its preload call and restore it inline afterward,
rather than retaining the old four-byte tail branch.

For patch 0033, compare the rebuilt/pulled vendor `libutils.so` with the saved
pre-rebuild copy (`965548212b46e88cebe2031f0c49c6388fde5192ef6c147e627325b4dc813cc4`).
In the rebuilt binary, `android::Looper::prepare` / `getForThread` should reach
`pthread_once` / `pthread_getspecific` instead of the TLS initializer that ends
in `__cxa_thread_atexit@plt`. Record the new SHA-256 and BuildId; do not treat
the old artifact as containing this fix.

For patch 0034, pull `/system/lib64/libcamera_metadata.so` and record its new
SHA-256 and BuildId; the pre-0034 copy is SHA-256
`1887c98cef769e299420f34ca5fe1f1614f2a47a44d75c0872cd986fb11524f6` with
BuildId `99dd564d16b999876cc0435648441df6`. The rebuilt library must still
export `camera_metadata_section_bounds@@LIBCAMERA_METADATA`; only its internal
binding changes. On the host, `llvm-readobj --relocations` on the rebuilt
library must no longer list `R_AARCH64_GLOB_DAT camera_metadata_section_bounds`
(that slot was at `0xD360`). In a fresh log window the decisive runtime
evidence is `validate_camera_metadata_structure: Entry index 22 (0x10037)`
being absent and preview plus rear/front capture actually producing frames.

Use this optional capture from the host after normal Android starts:

```sh
S=7BK0217B10003066
D="$HOME/bpfless/logs/after-0032-$(date +%Y%m%d-%H%M%S)"
mkdir -p "$D"
timeout 180s adb -s "$S" wait-for-device
adb -s "$S" shell uname -a > "$D/kernel.txt"
adb -s "$S" shell getprop ro.twrp.version > "$D/recovery-version.txt"
```

If the wait times out, report it instead of treating the absence of ADB as a
successful boot. Continue only when the kernel is normal Android `4.9.337` and
`recovery-version.txt` is empty; TWRP's `4.9.148` ADB is not normal-boot evidence.

```sh
adb -s "$S" shell getprop > "$D/properties-start.txt"
adb -s "$S" shell date -u > "$D/device-time-start.txt"
adb -s "$S" shell cat /proc/uptime > "$D/uptime-start.txt"
adb -s "$S" shell cat /proc/sys/kernel/random/boot_id > "$D/boot-id-start.txt"
adb -s "$S" shell ps -A > "$D/processes-start.txt"
adb -s "$S" shell pidof system_server > "$D/system-server-pid-start.txt"
timeout 30s adb -s "$S" shell lshal > "$D/hidl-services.txt"
timeout 30s adb -s "$S" shell service list > "$D/binder-services.txt"
adb -s "$S" logcat -b all -d -v threadtime,year,uid,UTC > "$D/logcat-retained.txt" 2> "$D/logcat-retained.stderr.txt"
adb -s "$S" logcat -b all -v threadtime,year,uid,UTC -T 1 > "$D/logcat-live.txt" 2> "$D/logcat-live.stderr.txt"
```

`-T 1` starts with one retained record and then streams; that first record is not
necessarily a new failure. Keep the full retained dump separately and correlate
fresh events with device time, boot ID and PIDs, not the host clock. Do not clear
the buffers. Test NFC tag reading, Bluetooth discovery/pairing/audio, and camera
rear/front preview and capture while streaming. Watch whether `CameraDaemon`
finishes imaging initialization (provider `legacy/0` registered) instead of
holding `dlopen` with its sensor worker sleeping; camera success still requires
actual preview/capture, not just a registered provider. After several minutes or a
repeated failure, stop logcat with Ctrl+C and save the final state in the same shell:

```sh
adb -s "$S" shell getprop > "$D/properties-end.txt"
adb -s "$S" shell date -u > "$D/device-time-end.txt"
adb -s "$S" shell cat /proc/uptime > "$D/uptime-end.txt"
adb -s "$S" shell cat /proc/sys/kernel/random/boot_id > "$D/boot-id-end.txt"
adb -s "$S" shell ps -A > "$D/processes-end.txt"
adb -s "$S" shell pidof system_server > "$D/system-server-pid-end.txt"
adb -s "$S" shell getprop sys.boot_completed > "$D/boot-completed.txt"
adb -s "$S" shell dumpsys nfc > "$D/dumpsys-nfc.txt" 2> "$D/dumpsys-nfc.stderr.txt"
adb -s "$S" shell dumpsys bluetooth_manager > "$D/dumpsys-bluetooth.txt" 2> "$D/dumpsys-bluetooth.stderr.txt"
adb -s "$S" shell dumpsys media.camera > "$D/dumpsys-camera.txt" 2> "$D/dumpsys-camera.stderr.txt"
```

Retain the already demonstrated boot criteria: `sys.boot_completed=1`, the same
nonempty `system_server` PID over several minutes, no GPU-map abort, and stable
composer/allocator/SurfaceFlinger without the preceding mapper/linker failures.
An error log about unavailable GPU statistics is expected on this bpfless kernel
and is no longer fatal. New success additionally requires no repeat NFC/Bluetooth
native startup crashes and actual functional tests; service registration alone
is insufficient. Camera should register Huawei's `legacy/0` provider and expose
devices before preview/capture can pass. Keep radio and Wi-Fi cleanup faults separate.

If camera stops enumerating again, or capture still fails after 0034, collect
`debuggerd -b "$(pidof CameraDaemon)"` and `/proc/<PID>/maps` from an already
authorized root shell in that same running Android boot. Current UID 2000
access with `ro.debuggable=0` is denied; permissive
SELinux does not grant ptrace/root access. Report the denial if root is unavailable,
without changing phone properties, launching a second camera daemon, or installing
a generic camera provider. Recovery cannot backtrace the previous Android process.

## Remove after diagnosis

Revert this temporary diagnostic patch in the source:

```sh
git -C device/huawei/hi3660-common apply --reverse /home/friendlycatt/bpfless/0022-hi3660-common-Enable-boot-diagnostics.patch
```

Install an image repacked without the six diagnostic arguments, or one generated
from the reverted source. Check for later edits before reversing the patch.

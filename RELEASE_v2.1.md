# onikernel v2.1

Kernel **5.4.302** for the Redmi Note 11 Pro 5G (`veux`, SM6375 / Blair), Android 13-16.
Built with **Clang 23.1.3 + LLD 23.1.3**, full LTO, **`-O2` + PGO** from a 22,818-function
device profile, and `-march=armv8.2-a+dotprod`.

Both variants come from the single unified branch `main` (kernel commit `__COMMIT__`),
toggled at build time:

- **`VARIANT=susfs`** -> `onikernel-susfs`: BakaSU main (UAPI 6, version code 35300) +
  SUSFS 2.4.0 inline hooks (`CONFIG_KSU_SUSFS=y`).
- **`VARIANT=nonsusfs`** -> `onikernel`: BakaSU main + manual-hook KernelSU
  (`CONFIG_KSU_SUSFS=n`, `CONFIG_KSU_MANUAL_HOOK=y` + LSM auto hooks), zero SUSFS code.

Verified release images:

- `onikernel-susfs`: `5.4.302-onikernel-susfs/__COMMIT__`, `image_size=__SUSFS_IMAGE_SIZE__`
  bytes (`Image` `__SUSFS_IMAGE_FILE__` bytes)
- `onikernel`: `5.4.302-onikernel/__COMMIT__`, `image_size=__NONSUSFS_IMAGE_SIZE__`
  bytes (`Image` `__NONSUSFS_IMAGE_FILE__` bytes)

> SUSFS is **2.4.0** in this tree. There is no "SUSFS v20"; v20 is the PGO profile
> generation, not a SUSFS version.

## Downloads (v2.1)

| Variant | Recovery ZIP | Fastboot boot image |
|---|---|---|
| `onikernel-susfs` | [onikernel-susfs-veux-v21.zip](https://github.com/hxehex/onikernel-veux/releases/download/v2.1/onikernel-susfs-veux-v21.zip) | [onikernel-susfs-veux-v21-boot.img](https://github.com/hxehex/onikernel-veux/releases/download/v2.1/onikernel-susfs-veux-v21-boot.img) |
| `onikernel` | [onikernel-veux-v21.zip](https://github.com/hxehex/onikernel-veux/releases/download/v2.1/onikernel-veux-v21.zip) | [onikernel-veux-v21-boot.img](https://github.com/hxehex/onikernel-veux/releases/download/v2.1/onikernel-veux-v21-boot.img) |

To verify your download, compare its SHA-256 digest with the value beside the file
under **Assets** on the v2.1 release page.

## Installation

1. **Recovery (recommended)** - boot a custom recovery with USB sideload support
   (OrangeFox/TWRP) and run:

   ```bash
   adb sideload onikernel-susfs-veux-v21.zip   # or onikernel-veux-v21.zip
   ```

   The zip can also be flashed directly from internal storage.

2. **Fastboot** - flash the boot image for the chosen variant:

   ```bash
   fastboot flash boot onikernel-susfs-veux-v21-boot.img   # or onikernel-veux-v21-boot.img
   fastboot reboot
   ```

Only `boot.img` is replaced; `dtbo` and `vendor_boot` stay stock. A/B slots are
supported. Keep a stock `boot.img` backup for rollback. Target range is Android 13-16.

## What's New in v2.1

### Compiler & PGO

- **Clang 23.1.3 + LLD 23.1.3**, full LTO, `-O2 -march=armv8.2-a+dotprod`.
- **PGO profile refreshed on Clang 23**: 22,818 functions, from the 12 base chunks
  plus filtered input/touch/sensors and display (SDE/DSI) profiles. Camera functions
  are excluded from the merged profile.
- `kernel/pgo` was updated for LLVM raw profile version 11 (`UniformCounterPtr`,
  `OffloadDeviceWaveSize`, uniform-counter header fields) and value profiling is
  gated until the runtime is initialized. This fixes early-boot hangs on instrumented
  builds.

### Full source audit — 44 fixes

A full read-only source audit of the v2.1 tree found 14 CRITICAL and 32 MEDIUM defects.
**44 fixes are included in this build** (two intentional scheduler behaviours are
kept: `sched_child_runs_first=1` and the CASS-preserving `sched_setaffinity` stub).

- **SPF / VM**: serialized VMA flag updates in `mprotect`/`madvise`/`mlock`/`mremap`
  with the per-VMA seqcount (closing a speculative-fault permission race), protected
  the `copy_vma()` merge path and balanced `mremap` seqcount, serialized OOM reap, and
  fixed the pagewalk PUD lock and zram/VM edge cases.
- **ZRAM**: fixed a `block_device` UAF in `reset_store()`, the `nr_pages`/`init_lock`
  race in sysfs attributes, compressor publication ordering, the `recomp_algorithm`
  show race, and kept the static-compressor panic fix.
- **Block**: fixed ADIOS mempool sizing/NULL handling and request-loss paths; fixed SSG
  blkcg UAF/RCU lifetime, sysfs parsing and `rq_info` bounds.
- **SUSFS 2.4.0 / VFS**: fixed the RCU-walk SUS_PATH `d_lookup_done()`/inode lifetime
  bug, the uncached `lookup_open()`/`atomic_open()` hiding bypass, pathname NUL
  validation, all-hidden readdir error, namespace refcount/mount-ID cleanup, stale
  open-redirect and UID-filter worker races, and SUS_MAP boundary/pagemap handling.
- **KernelSU**: moved the sucompat post-exec hook to the successful `exec_binprm()`
  path, clear `TIF_PROC_IN_KSU_EXECVE` after use, fixed the compat `Makefile` check,
  handled `do_execve_file()` with a NULL filename, aligned the `ksu_handle_sys_read()`
  ABI, and locked baseband-guard's device hash and throne-tracker allocation.
- **PGO runtime**: serialized value-profiler node traversal/linking, protected
  `/proc/pgo/reset`, and made `pgo_ready` acquire/release-published.
- **Scheduler**: CASS now returns a valid fallback CPU when its only allowed CPU is
  temporarily reserved by SPRD rotation; fixed the SPRD rotation lost-wakeup/reservation
  leak; kept `sched_child_runs_first=1` as the kernel default.
- **Power / charging (67 W PPS charge pump)**: fixed uninitialized `bat_temp` in the PPS
  thermal gate and `vbat_volt` division by zero in `pd_policy_manager`, corrected its
  bool/IIO/remove error paths, re-enabled the SC8551 ADC after deep suspend, fixed
  WT_CHG/BQ27Z561/BQ2589X/LN8000 initialization and error paths, and fixed the
  `xm_adapter_class` sysfs stack/heap overflow plus `xm_pd_adapter` OOM/uninitialized
  UVDM and `tcpci` notifier state.
- **Display**: guarded `sde_encoder_kickoff()` `cur_master`/connector dereferences,
  fixed DSI panel doze/backlight error propagation and `cur_mode` locking, and added
  ESD IRQ fallback handling.

### SUSFS 2.4.0 live verification

- `SUS_PATH`: hidden file, directory and child paths; readdir hides entries; verified
  both cached lookup and uncached `lookup_open()` lookup after dentry-cache drop
  (`echo 3 > /proc/sys/vm/drop_caches`, inode pinned with inotify).
- `SUS_MOUNT`: with `hide_sus_mnts_for_non_su_procs=1`, non-KSU `/proc/mounts` and
  `/proc/self/mountinfo` showed 133 lines vs 135 in the KSU domain (the 2 SUS mounts
  hidden).
- `SUS_KSTAT`: an app process saw the spoofed original inode (`658472`, dev `64809`)
  while the kernel file had the new inode (`658616`).
- `SUS_MAP`: mapped file hidden from `/proc/self/maps` and `smaps` (`maps_has_mapfile=0`)
  while the control file remained visible (`maps_has_visible=1`).
- `/proc/modules`: present, empty (0 bytes), readable by root/shell for HybridMount's
  built-in NoMount detection (protocol 23).
- After the tests: test app removed, SUSFS runtime config reset (persisted config
  empty), rebooted; dmesg showed **0** BUG/Oops/panic/AVC-denied entries.

### Driver, audio, network & arm64 improvements

- WT_CHG suspend/voltage/`USB_TYPE`/CP-temperature error handling and freezable
  workqueue, probe/work-init cleanup and IIO NULL/shutdown guards.
- SC8551 ADC first-read error/negative-channel fix; BQ27Z561 redundant register-dump
  gate; BQ2589X lifecycle/error propagation, VINDPM/IINLIM clamping and
  stop-monitoring-when-unplugged; aw882xx AFE topology check.
- RPM sleep-request preservation; DSI panel reset/power-off timing; arm64 optimized
  `do_csum`/`csum_ipv6_magic`.
- Small data-path fixes: IPA3 TX accounting leak and TX NAPI barriers, threaded NAPI
  wakeup race, xt_quota2 timestamp, IPv4 devinet refcount, GSI event chid bounds.

### Modules / VFS

- `CONFIG_MODULES=y` and `CONFIG_MODULE_UNLOAD=y`. No modules are bundled.
- Real `/proc/modules` lets VFS providers such as HybridMount detect the built-in
  NoMount provider (protocol 23) instead of failing closed.
- Both release images stay below the veux bootloader ceiling: `onikernel-susfs`
  `image_size=__SUSFS_IMAGE_SIZE__` bytes and `onikernel` `image_size=__NONSUSFS_IMAGE_SIZE__`
  bytes; the margin is small, so every new feature is checked against `image_size`.

### Scheduler

- `sched_child_runs_first=1` as the kernel default. ROM `init.rc` may overwrite it;
  an optional `service.d` script can re-apply it after boot.

## Benchmarks

Final build (Clang 23.1.3 + `combined-b23-input-display.profdata`), quick
locked-screen-safe run on device:

| metric | value |
|---|---:|
| memcpy | 10,778.64 MiB/s |
| int | 1,837.48 Mops/s |
| pointer chase | 9.05 ns |
| gfxinfo (SystemUI) | 36 frames, 0 janky (0.00%), p50 6 ms, p90 10 ms, p99 10 ms |
| missed vsync | 0 |

## Security Trade-Off Note

Runtime hardening overhead is intentionally removed: `INIT_STACK_NONE`,
`HARDENED_USERCOPY` off, `SLAB_FREELIST_HARDENED`/`SLAB_FREELIST_RANDOM` off,
`SHUFFLE_PAGE_ALLOCATOR` off. These were real exploit mitigations, not dead code.
The speed was measured; the reduced security posture is a deliberate choice for
this device.

## Known Issues

- **67 W PPS charging:** the dual-charge-pump (67 W) path requires the Xiaomi 6 A cable
  and works normally with it; third-party or non-6 A cables limit the negotiated power
  and are not a kernel issue. The charging-driver defects found by the audit are fixed
  in v2.1.

# onikernel

Performance- and efficiency-engineered Linux 5.4.302 kernel for the Redmi Note 11 Pro 5G
(`veux`, SM6375 / Blair), Android 13-16.

`onikernel` is a continuously benchmarked kernel project. Every change is measured on the
device with fresh-boot alternating A/B runs; optimizations ship only when the numbers hold,
and experiments that lose stay documented instead of being quietly kept. The result is a
compact, modernized 5.4 tree tuned for sustained responsiveness, memory pressure, storage
latency, and idle efficiency.

See the [latest release](https://github.com/hxehex/onikernel-veux/releases/latest) for
downloads and installation instructions. GitHub shows the SHA-256 digest beside each
file under **Assets**.

## Variants — one branch, one config toggle

Both releases are built from the single `main` branch. There are no parallel variant
branches and no divergent feature stacks.

| variant | root | KernelSU hook path | config toggle |
|---|---|---|---|
| `onikernel-susfs` | BakaSU main (UAPI 6, version code 35300) + SUSFS 2.4.0 | SUSFS inline hooks | `CONFIG_KSU_SUSFS=y` (`VARIANT=susfs`) |
| `onikernel` | BakaSU main (UAPI 6, version code 35300) | KernelSU manual hooks + LSM auto hooks | `CONFIG_KSU_SUSFS=n`, `CONFIG_KSU_MANUAL_HOOK=y` (`VARIANT=nonsusfs`) |

`CONFIG_LOCALVERSION` selects the release suffix (`-onikernel-susfs` or `-onikernel`);
the kernel release string also carries the short git commit of the built tree.

## Architecture & build pipeline

- **Toolchain**: Clang 23.1.3 with LLD 23.1.3 and LLVM binutils, `LLVM=1 LLVM_IAS=1`,
  `aarch64-linux-gnu-` / `arm-linux-gnueabi-` cross prefixes, full LTO.
- **Compiler flags**: `-O2 -march=armv8.2-a+dotprod` with **PGO** from a device-collected
  profile covering **22,818 functions**: the 12 base chunks (mm, block/sched/locking,
  VFS/fs, f2fs/ext4, kernel core/RCU/IRQ, crypto/lib/arm64, net, TCP, kgsl, drivers) plus
  filtered input/touch/sensors and display (SDE/DSI) data. Camera functions are
  explicitly excluded from the display/input profiles. PGO is used at `-O2`.
- **Loadable module support**: `CONFIG_MODULES=y` and `CONFIG_MODULE_UNLOAD=y`.
  No modules are bundled; the goal is a real `/proc/modules` so VFS providers such as
  HybridMount can classify the built-in NoMount provider correctly. The extra kernel
  code costs roughly 1.9 MiB of arm64 `image_size`, which is why the release boot image
  sits close to the veux bootloader ceiling.
- **Bootloader size ceiling**: the arm64 `image_size` header field must stay below the
  veux bootloader limit. A working v2.0 image was 46,972,928 B; the audited v2.1 build
  is **47,415,296 B** (`Image` 36,061,192 B), about 184 KB below the 47.6 MB ceiling,
  and boots on this unit. Anything above ~48 MiB falls back to fastboot.
- **Source audit (v2.1)**: a full read-only audit of the kernel tree found 14 CRITICAL
  and 32 MEDIUM defects; **44 fixes** are included in the audited v2.1 build (the two
  intentional scheduler behaviours `sched_child_runs_first=1` and the CASS-preserving
  `sched_setaffinity` stub are kept). The fixes cover SPF VMA permission serialization
  and `mremap` races, zram lifetime/sysfs races, ADIOS/SSG block scheduler error paths,
  SUSFS path/open-redirect/UID-filter and KernelSU sucompat post-exec hooks, PGO
  profiling locks, CASS/SPRD scheduler races, and the 67 W PPS charging and DSI/ESD
  driver paths. Additional driver, audio, network and arm64 improvements include
  WT_CHG/SC8551/BQ2589X/BQ27Z561 suspend/ADC/VINDPM/probe fixes, aw882xx topology
  guard, DSI reset/power timing, RPM sleep handling, optimized arm64 checksums, and
  IPA3/NAPI/data-path fixes.
- **Config hygiene**: release builds always start from a fresh `veux_defconfig`, apply
  explicit `scripts/config` toggles (`RCU_LAZY`, `LRU_GEN`, `LRU_GEN_ENABLED`,
  `ZRAM_MULTI_COMP`, KernelSU hook method, `LOCALVERSION`) through `olddefconfig`, and
  hard-assert the resolved options before compiling. A stale `out/.config` cannot slip
  into a release.
- **Single source tree**: both kernel variants share the same source, syscall table,
  memory-management stack, and driver fixes. The non-SUSFS build is audited to contain
  zero SUSFS objects, symbols, or strings.

### Reproducible build

```bash
# Submodules (KernelSU, NoMount, Baseband-guard) are pinned in the tree
git clone --recursive https://github.com/hxehex/onikernel-veux.git
cd onikernel-veux
git submodule update --init --recursive

export PATH=/path/to/clang-23.1.3/bin:$PATH

MAKE_ARGS="O=out ARCH=arm64 LLVM=1 LLVM_IAS=1 CC=clang LD=ld.lld AR=llvm-ar \
NM=llvm-nm OBJCOPY=llvm-objcopy OBJDUMP=llvm-objdump STRIP=llvm-strip \
HOSTCC=clang HOSTCXX=clang++ CLANG_TRIPLE=aarch64-linux-gnu- \
CROSS_COMPILE=aarch64-linux-gnu- CROSS_COMPILE_ARM32=arm-linux-gnueabi-"

# 1) Fresh defconfig + common feature toggles
make $MAKE_ARGS veux_defconfig
scripts/config --file out/.config -e KSU -e RCU_LAZY -d RCU_LAZY_DEFAULT_OFF \
  -e LRU_GEN -e LRU_GEN_ENABLED -d LRU_GEN_STATS -e ZRAM_MULTI_COMP

# 2) Pick the variant
# VARIANT=susfs
scripts/config --file out/.config -e KSU_SUSFS -d KSU_MANUAL_HOOK \
  --set-str LOCALVERSION "-onikernel-susfs"
# VARIANT=nonsusfs
# scripts/config --file out/.config -d KSU_SUSFS -e KSU_MANUAL_HOOK \
#   -e KSU_MANUAL_HOOK_AUTO_SETUID_HOOK -e KSU_MANUAL_HOOK_AUTO_INITRC_HOOK \
#   -e KSU_MANUAL_HOOK_AUTO_INPUT_HOOK --set-str LOCALVERSION "-onikernel"

# 3) Resolve, verify, build
make $MAKE_ARGS olddefconfig
KCFLAGS="-O2 -march=armv8.2-a+dotprod \
  -fprofile-use=/path/to/combined-b23-input-display.profdata \
  -Wno-profile-instr-unprofiled -Wno-profile-instr-out-of-date" \
  make $MAKE_ARGS -j"$(nproc)" Image
```

Without a PGO profile, omit `-fprofile-use=...` (or use a plain `-O2`/`-O3` `KCFLAGS`);
the profile is only an optimization input and does not change feature behavior.

## Core subsystems & engineering

### Memory management & virtual memory

- **Speculative page faults (SPF)** — page faults without holding the mmap lock. The 5.4
  vendor port required resolving a `FAULT_FLAG_SPECULATIVE` bit collision with vendor
  `FAULT_FLAG_INTERRUPTIBLE` (`0x200` -> `0x800`), initializing `vm_sequence` in
  `vma_init()` for every VMA allocation path, and re-enabling the sysctl. Soaked with tens
  of millions of speculative faults under `vma_hammer` and swap pressure. VMA
  `vm_flags`/`vm_page_prot` updates in `mprotect`/`madvise`/`mlock`/`mremap` are now
  serialized by the per-VMA sequence counter, the `copy_vma()` merge path is protected,
  and OOM-reap/pagewalk locking is completed.
- **Multi-Gen LRU (MGLRU)** — ported from the working 5.4 QCOM backport, with three
  integration defects fixed: missing mm registration hooks (fork/exec/exit/sched/rmap),
  SPF's speculative fast path bypassing `lru_gen_enter_fault`/`exit_fault`, and
  `lruvec_init()` never calling `lru_gen_init_lruvec()`. The runtime switch
  `/sys/kernel/mm/lru_gen/enabled` is enabled at boot (`0x0003`).
- **ZRAM multi-compression** — fast `lzo-rle` primary stream with background `zstd`
  recompression of idle pages; `zstd` remains selectable as a secondary stream for ratio.
  Streaming recompress frees the old slot correctly and keeps every `zcomp_stream_get()`
  paired. Static compressor name strings (`default_compressor`, `recomp_compressor`) are
  never freed, fixing a kernel panic when changing the algorithm from a manager such as
  FKM. Measured `-11.2%` compressed footprint after recompress at negligible swap-out
  cost; audit fixes also close the `reset_store()` bdev lifetime race, the `nr_pages`
  TOCTOU in `idle`/`recompress` sysfs paths, `comp_algorithm` publication ordering and
  the `recomp_algorithm` show race.
- **Swap/memory policy** — `vm.swappiness=130`, F2FS and ext4 support, MGLRU-compatible
  memcg accounting, `process_mrelease`-aware `exit_mmap`.

### CPU, RCU & power efficiency

- **Lazy RCU (`CONFIG_RCU_LAZY`)** — ported from AOSP `android14-6.1` to the 5.4 RCU
  layout: `call_rcu()` callbacks batch in the no-CB bypass list and flush on a 10 s timer,
  on memory pressure (lazy RCU shrinker), or on list growth, so idle systems start fewer
  grace periods. `call_rcu_hurry()` and suspend/resume PM notifiers bypass laziness.
  Paired with `rcu_nocbs=0-7` (all CPUs offloaded). Stress-verified with 240 s concurrent
  `vma_hammer` + `memstress 3072` + `futex_waitv`/`process_mrelease` loops and a forced
  deep suspend/resume cycle: 0 RCU stalls, 0 BUG/WARN.
- **Timers & idle** — `HZ=300` with the `TEO` cpuidle governor (was `HZ=250` + menu),
  deep suspend by default (`mem_sleep_default = PM_SUSPEND_MEM`), 300 MHz minimum idle
  frequency on the little cluster.
- **Scheduler** — `sched_child_runs_first=1` in the kernel default (deliberately kept).
  Some ROMs (PixelOS) overwrite it from `init.rc`; an optional `service.d` script can
  restore it at boot. CASS now falls back to a valid allowed CPU when its only CPU is
  temporarily reserved by SPRD rotation, and the rotation worker lost-wakeup race is
  fixed.
- **Charging / 67 W PPS charge pump** — audited the SC8551/LN8000/BQ2589X/BQ27Z561/WT_CHG
  and PD policy-manager path. Fixes include re-enabling the SC8551 ADC after deep
  suspend, initializing battery temperature before PPS gating, guarding `vbat_volt`
  division by zero, correcting PPS/IIO error handling, removing devm/IRQ double frees
  and uninitialized USB-PD/UVDM state, moving WT_CHG suspend/voltage/`USB_TYPE`/
  CP-temperature handling to a freezable workqueue, probe/work cleanup and IIO
  NULL/shutdown guards, BQ2589X lifecycle/error propagation, VINDPM/IINLIM clamping
  and stop-monitoring-when-unplugged, BQ27Z561 redundant register-dump gating and
  SC8551 ADC error/bounds checks. The 67 W dual-charge-pump path requires the Xiaomi
  6 A cable and works normally with it.
- **Display** — guarded SDE encoder kickoff dereferences, fixed DSI panel doze/backlight
  error propagation and `cur_mode` lifetime, made ESD IRQ setup fall back to polling
  when IRQ setup fails, and adopted panel reset/power-off timing fixes.
- **Audio & RPM** — aw882xx checks the active AFE topology before sending Awinic APR
  packets; RPM preserves unsent sleep requests instead of dropping them.
- **Stock-vendor_boot CPU parity** — `qcom-cpufreq-hw` ignores blair's DT
  `qcom,cpufreq-table-*` whitelists so the full EPSS LUT (including the 300 MHz silver
  OPP) is exposed from `boot.img` alone; `arch_topology` normalizes blair to its single
  DSU cluster (all eight cores share one LLC) even when stock vendor_boot's `cpu-map`
  carries the old 6+2 split. `CONFIG_MEMORY_HOTPLUG=n` keeps the stock DTB
  `mem-offline`/PASR node inert.
- **Networking** — BBR default TCP congestion control (BBRv3 also available), `fq_codel`
  default qdisc with CAKE available, `tcp_fastopen=3`, `tcp_slow_start_after_idle=0`,
  `AF_ALG` enabled. Data-path hardening includes the IPA3 TX accounting leak fix, IPA3
  TX NAPI barriers, threaded-NAPI wakeup race fix, xt_quota2 timestamp fix, IPv4
  devinet refcount fix and GSI event chid bounds check.
- **GPU** — KGSL I/O coherency on by default (`CONFIG_QCOM_KGSL_IOCOHERENCY_DEFAULT`).
- **UFS** — 20 ms auto-hibern8 window (was 5 ms) and the UFS IRQ pinned to a Gold core
  with `IRQ_NO_BALANCING`, so userspace IRQ balancing cannot rewrite the mask.

### Storage, I/O & touch latency

- **UFS IRQ affinity** — runtime-proven on 4k random reads; the kernel-owned Gold affinity
  keeps the gain with `vendor.msm_irqbalance` running. KGSL/touch IRQs are deliberately
  left unpinned (pinning them to Gold measured worse frame times).
- **F2FS** — `lookup_mode=hash|linear` mount option (`hash` default), background GC runs
  at `SCHED_IDLE` / `IOPRIO_CLASS_IDLE`, linear lookup remains available for experimentation.
- **Touch** — Goodix touch IRQ thread runs at RT priority 70 with a touch-only PM-QoS
  latency hold while a finger is down.
- **Block layer** — `mq-deadline` default; Kyber is available, and ADIOS 3.3.0 / SSG are
  built as optional schedulers (tested, stable, no default win).
- **Arm64 routines** — `memcpy`/`memmove` backported from upstream v6.6 Arm
  optimized-routines; optimized `do_csum`/`csum_ipv6_magic` checksum routines added;
  `memset`, `clear_page`, `copy_page` were already modern.

### Modern syscall backports

- **`process_mrelease` (448)** — lets lmkd free a dying process's address space without
  waiting for it to run. Includes the reaper/`exit_mmap` race fixes (`exit_mmap` nils
  `mm->mmap` and sets `MMF_OOM_SKIP`; reaper rechecks `MMF_OOM_SKIP` under `mmap_sem`).
  Stress-tested with 8-thread reap races over 64/256 MiB children: 239/240 and 79/80
  successful reaps, only expected `ESRCH`, 0 BUG/WARN.
- **`futex_waitv` (449)** — ARM64 vector futex wait with key-ref and timer leak fixes;
  Wines and game emulation benefit. Verified multi-wait wake at the expected index.
- **`faccessat2` (439)** — `do_faccessat()` gains flags (`AT_EACCESS`,
  `AT_SYMLINK_NOFOLLOW`, `AT_EMPTY_PATH`); legacy `faccessat`/`access` pass 0 and are
  unchanged. Verified dangling-symlink follow/nofollow, empty-path fd, and bad-flags
  `EINVAL`.

### Filesystems, SUSFS & KernelSU

- **SUSFS 2.4.0**: BakaSU main (UAPI 6, version code 35300) + SUSFS 2.4.0 inline hooks.
  Runtime-verified on v2.1: `SUS_PATH` (including uncached `lookup_open()` lookup after
  dentry-cache drop), `SUS_MOUNT` `/proc/mounts`/`mountinfo` hiding for non-KSU
  processes, `SUS_KSTAT`, `SUS_MAP` (`maps`/`smaps`) and real empty `/proc/modules`.
- **KernelSU/SUSFS audit fixes**: SUS_PATH RCU validation and uncached lookup/open
  hiding, path-name NUL validation, readdir error handling, namespace refcount and
  mount-ID cleanup, stale open-redirect/UID-filter fixes, and sucompat post-exec hook
  running on the successful `exec_binprm()` path with `TIF_PROC_IN_KSU_EXECVE` cleared.

### Containers, root & compatibility

- **BakaSU main** (UAPI 6) with SUSFS inline hooks in `onikernel-susfs` and manual-hook
  KernelSU in `onikernel`.
- Containers and namespace support: `USER_NS`, `PID_NS`, `MEMCG` (with the
  `shrink_slab` NULL-memcg guard), `CGROUP_PIDS`, `BINFMT_MISC`, `MACVLAN`, `IPVLAN`.
- **NoMount** 2.3.1, **Baseband-guard**, `TMPFS_XATTR` / `TMPFS_POSIX_ACL` (meta-overlayfs
  and Mountify compatible), `PREEMPT`.
- Recovery-safe installation: only `boot.img` is replaced; `dtbo` and `vendor_boot` stay
  stock. A/B slots supported.

### Security trade-off note

Several runtime hardening features are intentionally disabled to remove measurable
per-allocation and syscall overhead: `INIT_STACK_NONE` (instead of
`INIT_STACK_ALL_ZERO`), `HARDENED_USERCOPY` off, `SLAB_FREELIST_HARDENED` and
`SLAB_FREELIST_RANDOM` off, and `SHUFFLE_PAGE_ALLOCATOR` off. These are real exploit
mitigations, not dead code. The combined measured gain included memcpy/memory bandwidth
+5.1%, string bandwidth +6.9%, open ENOENT -10.7%, open /dev/null -4.8%, getpid -5.5%,
AES-CBC +6.2%, SHA-256 +4.2%, and idle fault cost -29%. That speed is real, and so is the
more permissive security posture — it is a deliberate choice for this device, not an
accident of the build.

## Verification

- Final v2.1 live smoke tests: `boot_completed=1`, working `su`, `memcpy` 10,778.64 MiB/s,
  `int` 1,837.48 Mops/s, pointer chase 9.05 ns, SystemUI `gfxinfo` 36 frames / 0 janky
  (0.00%) / p50 6 ms / p90 10 ms / p99 10 ms / **missed vsync 0**, dmesg 0
  BUG/Oops/panic/AVC-denied.

## Benchmarks

All numbers below were measured on the target `veux` unit with the same benchmark harness.
Sessions use fresh boots, alternate the two images, and verify the running kernel release
string each round. Values are medians unless noted.

### Stacked feature build vs plain `-O2` baseline

`n=5` alternating fresh boots. Baseline is the same tree and defconfig compiled at plain
`-O2` without the feature stack; the stacked build adds PGO, SPF, MGLRU, ZRAM
multi-compression, UFS/touch/F2FS tuning, and the config wins above.

| metric | plain `-O2` baseline | stacked feature build | delta |
|---|---:|---:|---:|
| 4k random read IOPS | 7215.6 | **9917.9** | **+37.4%** |
| memstress touch MiB/s | 1034.0 | **2286.2** | **+121%** |
| press fault cost µs | 6.27 | **1.80** | **-71.3%** |
| press max jitter ms | 6.72 | **3.61** | **-46.3%** |
| Settings cold launch ms | 354 | **315** | **-11.0%** |
| open ENOENT ns | 1040.4 | **918.5** | **-11.7%** |
| open /dev/null ns | 1660.1 | **1464.8** | **-11.8%** |
| seq read MiB/s | 409.4 | **460.3** | **+12.5%** |
| AES-CBC MiB/s | 2895.6 | **2988.2** | **+3.2%** |
| SHA-256 MiB/s | 1240.4 | **1259.1** | **+1.5%** |
| memcpy bandwidth MiB/s | 10474.1 | **10652.0** | **+1.7%** |
| idle max jitter ms | 0.606 | **0.349** | **-42%** |
| getpid ns | 173.6 | **170.6** | **-1.7%** |
| int 1T/4T/8T Mops/s | 2195 / 6774 / 11487 | **2205 / 6795 / 11483** | wash |
| string bandwidth MiB/s | 38075 | **38093** | wash |
| seq write MiB/s | 142.35 | **142.15** | wash |

Honest notes:

- The table was measured on the stacked feature build before lazy RCU was added. A
  post-lazy spot pass reproduces the key numbers within device noise: open ENOENT 919 ns,
  4k random read 9680 IOPS, seq read 471 MiB/s, AES-CBC 2948 MiB/s, SHA-256 1261 MiB/s.
- `lat_ns` (pointer chase) and `idle_us_per_fault` swing ±20% between runs on this device;
  they are noise-dominated and not claimed as wins.
- `seq write` is dominated by F2FS GC state and is the noisiest number in the suite.
- The comparison isolates the feature stack against the same tree at plain `-O2`; it is
  not a stock-ROM comparison.

### Subsystem attribution highlights

**MGLRU working-set retention** — runtime toggle via
`/sys/kernel/mm/lru_gen/enabled` (`0x0003` vs `0x0000`), `n=6` per configuration. A
foreground workload touches a 700 MiB hot set every 250 ms while a background streamer
churns 3 GiB (anon cycle + 512 MiB file rewrite), forcing ZRAM reclaim.

| metric (median) | MGLRU off | MGLRU on | delta |
|---|---:|---:|---:|
| pass latency p50 ms | 80.7 | 85.8 | +6.3% |
| pass latency p95 ms | 113.9 | 121.1 | +6.3% |
| worst-case pass latency ms | 955.9 | **147.2** | **-84.6% (6.5x lower)** |
| major faults | 121,214 | **12** | **-99.99%** |

MGLRU keeps the hot working set resident under sustained background churn: roughly four
orders of magnitude fewer major faults and 6.5x lower worst-case tail latency for a ~5%
median-latency cost. `min_ttl_ms=1000` measured nothing over `0` and is not baked in.

**ZRAM multi-compression** — heavy 3 GiB swap tests across two samples:

| measurement | result |
|---|---|
| primary `lzo-rle` compression ratio | 3.25-3.28 |
| `lz4` compression ratio | 3.12-3.39 |
| heavy swap-out, `lzo-rle` | 1198 / 1384 ms (fastest in both samples) |
| heavy swap-out, `lz4` | 1516 / 1973 ms |
| background `zstd` recompression | **-11.2% compressed footprint** after recompress |
| `zstd` ratio (secondary stream) | ~5.0 (highest ratio, slowest) |

**PGO at `-O2` (standalone, vs plain `-O2`)** — `n=3` round-robin runs, same tree and
defconfig, widened 11,797-function profile, no other feature stack.

| metric | plain `-O2` | `-O2` + PGO | delta |
|---|---:|---:|---:|
| open /dev/null ns | 1633.2 | **1426.3** | **-12.7%** |
| open ENOENT ns | 1050.1 | **929.5** | **-11.5%** |
| AES-CBC MiB/s | 2762.5 | **2914.9** | **+5.5%** |
| SHA-256 MiB/s | 1206.9 | **1255.3** | **+4.0%** |
| memcpy bandwidth MiB/s | 10928.6 | **11327.2** | **+3.6%** |
| pointer chase `lat_ns` | 10.13 | **9.86** | **-2.7%** |
| Settings cold launch ms | 329 | **315** | **-4.3%** |
| 4k random read IOPS | 6949.2 | 6999.5 | +0.7% |
| press fault cost µs | 4.947 | 4.919 | -0.6% |

Noisy metrics (`string` bandwidth, 8-thread integer throughput) swing 20-30% within a
single configuration and are not claimed as wins or losses.

### Tested & rejected

Every item below was built and measured; none of the losing changes are in the shipped
default path.

| experiment | result | verdict |
|---|---|---|
| Maple Tree VMA replacement (wholesale 6.1 port) | Booted with SPF re-integrated and 0 mirror mismatches across ~100M VMA mutations, but lost the `n=5` A/B: string -17.6%, open /dev/null +14.5% slower, 4k random read -7.2%, vma ops -8%, memstress touch -34%, press max jitter +30% | Rejected; vendor rbtree + cached gap pointers kept |
| THP `madvise` | Stable over 2x2000 `MADV_PAGEOUT` rounds; 512 MiB probe 2x faster fault-in, 170x fewer faults, but general bench within noise and the historical `isolate_lru_page` crash under THP was never root-caused | Not merged; THP stays off |
| schedutil rate-limit sweep (Gold) | rate 0/500/2000 µs and iowait-boost off: launches 305 / 301 / 309 / 292 ms, jitter cost 1.37 / 1.87 / 1.78 / 1.96 µs | All within noise; stock kept |
| F2FS `lookup_mode=linear` | Alternative to hash default; no measurable difference with process-level timing tools | Hash default kept; linear remains a mount option |
| LZ4 fast decode loop (upstream v1.9.2 backport) | Initially misattributed to the THP crash; reapplied, stable, no measurable gain in forced-swap test | Kept as upstream-clean code; no gain claimed |
| Kyber I/O scheduler | Tunables swept; latency-percentile benchmark neutral vs `mq-deadline` | Option kept, default unchanged |
| BORE scheduler | Boots; `sched_bore` A/B under 8 CPU hogs: 325 ms vs 318 ms launch median | No gain; reverted |
| `sched_energy_aware` on/off | 335 ms vs 341 ms median launch | No difference |
| ADIOS 3.3.0 (ported 6.12 -> 5.4) | First runtime switch panicked (NULL deref on flush completion); fixed with an `RQF_ELVPRIV` guard; stable, no measurable gain | Option only; not default |
| SSG scheduler | Builds and runs clean; fixed a port defect that made it the silent default; no measurable gain | Option only; not default |
| mq-deadline tunables + read-ahead/depth sweep | Every deviation neutral-to-worse | Defaults kept |
| BOLT | No device `perf`; cross-built perf fails against available sysroots; LTO + BOLT is also a poor fit | Blocked; not attempted in-tree |
| FUSE passthrough | Already built into this tree (`passthrough.c` is unconditional in `fuse-y`) | Nothing to port |

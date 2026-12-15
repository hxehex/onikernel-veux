# onikernel v2.0

Kernel **5.4.302** for the Redmi Note 11 Pro 5G (`veux`, SM6375 / Blair), Android 13-16.
Built with AOSP clang 19.0.1 (r536225), full LTO, **`-O2` + PGO** (widened 11,797-function
profile, refreshed with an `mm`-chunk collection), and `-march=armv8.2-a+dotprod`.

Both variants come from the **single unified branch `main`** (kernel commit `b152d068`),
toggled at build time:

- **`VARIANT=susfs`** → `onikernel-susfs`: BakaSU main (UAPI 6, version code 35300) +
  SUSFS 2.4.0 inline hooks (`CONFIG_KSU_SUSFS=y`).
- **`VARIANT=nonsusfs`** → `onikernel`: BakaSU main + manual-hook KernelSU
  (`CONFIG_KSU_SUSFS=n`, `CONFIG_KSU_MANUAL_HOOK=y` + LSM auto hooks), zero SUSFS code.

Verified release images:

- `onikernel-susfs`: `5.4.302-onikernel-susfs/b152d068`, 44.80 MiB
- `onikernel`: `5.4.302-onikernel/b152d068`, 42.47 MiB

## Downloads (v2.0)

| Variant | Recovery ZIP | Fastboot boot image |
|---|---|---|
| `onikernel-susfs` | [onikernel-susfs-veux-v20.zip](https://github.com/hxehex/onikernel-veux/releases/download/v2.0/onikernel-susfs-veux-v20.zip) | [onikernel-susfs-veux-boot.img](https://github.com/hxehex/onikernel-veux/releases/download/v2.0/onikernel-susfs-veux-boot.img) |
| `onikernel` | [onikernel-veux-v20.zip](https://github.com/hxehex/onikernel-veux/releases/download/v2.0/onikernel-veux-v20.zip) | [onikernel-veux-boot.img](https://github.com/hxehex/onikernel-veux/releases/download/v2.0/onikernel-veux-boot.img) |

To verify your download, compare its SHA-256 digest with the value beside the file
under **Assets** on the [v2.0 release page](https://github.com/hxehex/onikernel-veux/releases/tag/v2.0).

## Installation

1. **Recovery (recommended)** — boot a custom recovery with USB sideload support
   (OrangeFox/TWRP) and run:

   ```bash
   adb sideload onikernel-susfs-veux-v20.zip   # or onikernel-veux-v20.zip
   ```

   The zip can also be flashed directly from internal storage.

2. **Fastboot** — flash the boot image for the chosen variant:

   ```bash
   fastboot flash boot onikernel-susfs-veux-boot.img   # or onikernel-veux-boot.img
   fastboot reboot
   ```

Only `boot.img` is replaced; `dtbo` and `vendor_boot` stay stock. A/B slots are supported.
Keep a stock `boot.img` backup for rollback. Tested on PixelOS 16.2; target range is
Android 13-16.

## What's New in v2.0

### Compiler & PGO

- **PGO is the build**: `-O2` + profile-guided optimization from a widened,
  device-collected profile covering **11,797 functions** (mm, VFS/fs, block/sched/locking,
  f2fs/ext4, kernel core/RCU/IRQ, crypto/lib/arm64), refreshed on the final stack with a
  fresh `mm`-chunk collection. Full LTO throughout.
- Standalone PGO at `-O2` vs plain `-O2` (`n=3` round-robin, no other feature stack):
  open `/dev/null` **-12.7%**, open ENOENT **-11.5%**, AES-CBC **+5.5%**, SHA-256 **+4.0%**,
  memory bandwidth **+3.6%**, pointer-chase latency **-2.7%**, Settings cold launch
  **-4.3%**.
- PGO is used at `-O2`, the level it was designed around; `-O3` was tested and is not
  used. The build pipeline always regenerates `out/.config` from `veux_defconfig` with
  explicit toggles and hard-asserts `RCU_LAZY`, `LRU_GEN`, `LRU_GEN_ENABLED`,
  `ZRAM_MULTI_COMP`, KernelSU hook method, and `LOCALVERSION`.

### Memory Management & ZRAM

- **Speculative page faults (SPF)** ported to this vendor 5.4 tree: page faults without the
  mmap lock. Fixed the `FAULT_FLAG_SPECULATIVE` collision with vendor
  `FAULT_FLAG_INTERRUPTIBLE` (`0x200` -> `0x800`), initialized `vm_sequence` in
  `vma_init()`, and re-enabled the sysctl. Soaked with tens of millions of speculative
  faults under `vma_hammer` + swap pressure, no panics.
- **MGLRU (multi-gen LRU)** ported from the working 5.4 QCOM backport with three
  integration defects fixed: missing mm registration hooks (fork/exec/exit/sched/rmap),
  SPF's speculative fast path bypassing `lru_gen_enter_fault`/`exit_fault`, and
  `lruvec_init()` never calling `lru_gen_init_lruvec()`. Under background streaming it
  keeps the hot working set resident: **121,214 → 12 major faults** and **6.5x lower
  worst-case tail latency** (955.9 → 147.2 ms) for ~5% median-latency cost.
- **ZRAM multi-compression**: fast `lzo-rle` primary stream with background `zstd`
  recompression of idle pages (**-11.2% compressed footprint** after recompress);
  `zstd` is also selectable as a secondary stream. Heavy 3 GiB swap-out: `lzo-rle`
  1198 / 1384 ms vs `lz4` 1516 / 1973 ms; ratio 3.25-3.28 (lz4 3.12-3.39), zstd ~5.0.
  Default compression switched from `lz4` to `lzo-rle`.
- `vm.swappiness=130`, `process_mrelease`-aware `exit_mmap`, and the `shrink_slab`
  NULL-memcg guard for container memory pressure.

### CPU / RCU / Power Efficiency

- **Lazy RCU (`CONFIG_RCU_LAZY`)**, ported from AOSP `android14-6.1` to the 5.4 RCU
  layout: `call_rcu()` callbacks batch in the no-CB bypass list and flush on a 10 s timer,
  on memory pressure (lazy RCU shrinker), or on list growth, so the kernel starts fewer
  grace periods when idle. `call_rcu_hurry()` and suspend/resume PM notifiers bypass it.
  Pairs with **`rcu_nocbs=0-7`** (all CPUs offloaded). Stress-verified with 240 s of
  concurrent `vma_hammer` + `memstress 3072` + `futex_waitv`/`process_mrelease` loops and
  a forced deep suspend/resume cycle: 0 RCU stalls, 0 BUG/WARN.
- **`HZ=300` + `TEO`** cpuidle governor (was `HZ=250` + menu).
- **Deep suspend by default** (`mem_sleep_default = PM_SUSPEND_MEM`) instead of s2idle.
- **300 MHz** minimum idle frequency on the little cluster, with the full EPSS LUT
  enforced in `qcom-cpufreq-hw` (the blair DT `qcom,cpufreq-table-*` whitelists are
  ignored) and blair CPU topology normalized in `arch_topology` to the single DSU
  cluster — stock `vendor_boot` DTBs work unchanged, no vendor_boot/dtbo flash needed.
  `CONFIG_MEMORY_HOTPLUG=n` keeps the stock DTB `mem-offline`/PASR node inert.
- BBR default TCP congestion control (BBRv3 also available); `fq_codel` default qdisc
  with CAKE available; `tcp_fastopen=3`, `tcp_slow_start_after_idle=0`; **AF_ALG** enabled.
- **KGSL I/O coherency** on by default (`CONFIG_QCOM_KGSL_IOCOHERENCY_DEFAULT`).

### Storage / I/O & Touch Latency

- **UFS**: 20 ms auto-hibern8 (was 5 ms) and the UFS IRQ pinned to a Gold core with
  **`IRQ_NO_BALANCING`** so userspace IRQ balancing cannot rewrite the mask. Runtime A/B:
  Gold vs silver IRQ +31.6% 4k random read; in the stacked release table below 4k random
  read is **+37.4%** overall. KGSL/touch IRQs stay put — pinning them to Gold measured
  worse frame times (p95 20 → 27 ms, jank 36 → 45%).
- **F2FS**: `lookup_mode=hash|linear` mount option (`hash` is default and matches
  VectorKernel's "perf" mode); background GC runs at `SCHED_IDLE` /
  `IOPRIO_CLASS_IDLE`.
- **Touch**: Goodix touch IRQ thread at **RT priority 70**, with a touch-only PM-QoS
  latency hold while a finger is down.
- **Arm64 routines**: `memcpy`/`memmove` backported from upstream v6.6 Arm
  optimized-routines (measured neutral, kept as upstream-clean); `memset`, `clear_page`,
  `copy_page` were already modern.
- `mq-deadline` default block scheduler; Kyber is available, and ADIOS 3.3.0 / SSG are
  built as optional schedulers (stable, no measurable default win).

### Modern Syscall Backports

- **`process_mrelease` (syscall 448)** — backported from VectorKernel with its reaper /
  `exit_mmap` race fix and a mainline `MMF_OOM_SKIP` recheck under `mmap_sem`: lmkd can
  free a dying process's address space without waiting for it to run. Stress-tested:
  8-thread reap race over 64/256 MiB children, 239/240 and 79/80 successful reaps, only
  expected `ESRCH` misses, 0 BUG/WARN.
- **`futex_waitv` (syscall 449)** — ARM64 vector futex wait with key-ref and timer leak
  fixes; a wait wakes on the first ready futex. Verified on device (woken at expected
  index, 0 BUG/WARN).
- **`faccessat2` (syscall 439)** — `do_faccessat()` gains the flags argument
  (`AT_EACCESS`, `AT_SYMLINK_NOFOLLOW`, `AT_EMPTY_PATH`); legacy `faccessat`/`access`
  pass 0 and are unchanged. Verified dangling-symlink follow vs nofollow, empty-path fd,
  bad flags → `EINVAL`.
- Both released images boot-verified: `enable_rcu_lazy=Y`, MGLRU `0x0003`,
  `speculative_page_fault=1`, syscalls 448/449/439 wired and functional, 0 BUG/Oops/RCU
  stalls, memory stress clean.
- Stock-vendor_boot OOB check on both images: with the unmodified stock `vendor_boot_b`
  DTB (`7ac862b5...`), `policy0` exposes `300000-1804800` (min `300000`), gold
  `691200-2208000`, and blair topology reports package `0` / core `6` / siblings `0-7`;
  lazy RCU, MGLRU, SPF, syscalls and memory stress all pass with no vendor_boot change.

### Base, Containers & Compatibility

- **BakaSU main** (UAPI 6, version code 35300); SUSFS 2.4.0 on `onikernel-susfs`.
- Containers: `USER_NS`, `PID_NS`, `MEMCG` (with `shrink_slab` NULL-memcg guard),
  `CGROUP_PIDS`, `BINFMT_MISC`, `MACVLAN`, `IPVLAN`.
- **NoMount** 2.3.1, **Baseband-guard**, `TMPFS_XATTR` / `TMPFS_POSIX_ACL`
  (meta-overlayfs and Mountify work), `PREEMPT`.
- Single maintenance branch `main`; `CONFIG_KSU_SUSFS` toggles SUSFS vs manual-hook
  KernelSU with equal feature parity (shared config verified with 0 differences).

### Security Trade-Off Note

Runtime hardening overhead was intentionally removed: `INIT_STACK_NONE` (instead of
`INIT_STACK_ALL_ZERO`), `HARDENED_USERCOPY` off, `SLAB_FREELIST_HARDENED` and
`SLAB_FREELIST_RANDOM` off, `SHUFFLE_PAGE_ALLOCATOR` off. These were real exploit
mitigations, not dead code. The combined gain was mem +5.1%, string +6.9%, open ENOENT
-10.7%, open `/dev/null` -4.8%, getpid -5.5%, AES +6.2%, SHA-256 +4.2%, idle fault cost
-29%. The speed was measured; the reduced security posture is a deliberate choice for
this device.

## Benchmarks

### v2.0 vs o2-base (`n=5` alternating fresh boots)

Same device, same harness, fresh boots alternating between images, kernel release checked
each round. `o2-base` is the same tree and defconfig at plain `-O2` with no feature stack;
`v2.0` is the stacked SUSFS release build.

| metric | o2-base | **v2.0** | delta |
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

- The table was measured on the v2.0 stack before lazy RCU was added. A post-lazy pass
  reproduces the key numbers within device noise: open ENOENT 919 ns, 4k random read
  9680 IOPS, seq read 471 MiB/s, AES-CBC 2948 MiB/s, SHA-256 1261 MiB/s.
- `lat_ns` (pointer chase) and `idle_us_per_fault` swing ±20% between runs on this device;
  they are noise-dominated and not claimed as wins.
- `seq write` is dominated by F2FS GC state and is the noisiest number in the suite.
- The stock-ROM comparison from earlier drafts was not re-run for this table; this table
  isolates the v2.0 feature stack against the same tree at plain `-O2`.

### Subsystem attribution highlights

- **MGLRU working-set retention** (runtime toggle, `n=6` per config): hot 700 MiB set
  under 3 GiB background churn — major faults **121,214 → 12**, worst-case pass latency
  **955.9 → 147.2 ms (6.5x lower)**, median 80.7 → 85.8 ms (+6.3%).
- **ZRAM multi-compression**: `lzo-rle` primary is fastest on heavy swap-out (1198 / 1384
  ms vs `lz4` 1516 / 1973 ms); background `zstd` recompression cuts compressed footprint
  by **-11.2%**.
- **PGO at `-O2` standalone** (`n=3`): open `/dev/null` -12.7%, open ENOENT -11.5%,
  AES-CBC +5.5%, SHA-256 +4.0%, memcpy bandwidth +3.6%, pointer chase -2.7%, Settings
  cold launch -4.3%.

### Tested & rejected

| idea | result |
|---|---|
| Maple Tree VMA replacement (wholesale 6.1 port from VectorKernel) | Booted with SPF re-integrated and 0 mirror mismatches across ~100M VMA mutations, but lost the `n=5` A/B: string -17.6%, open /dev/null +14.5% slower, 4k random read -7.2%, vma ops -8%, memstress touch -34%, press max jitter +30%. Not merged |
| THP `madvise` | Stable over 2x2000 `MADV_PAGEOUT` rounds; 2x faster fault-in in a 512 MiB probe, but general bench within noise and the historical `isolate_lru_page` crash was never root-caused. Not merged; THP stays off |
| schedutil rate-limit sweep (Gold) | rate 0/500/2000 µs + iowait-boost off: launches 305 / 301 / 309 / 292 ms, jitter cost 1.37 / 1.87 / 1.78 / 1.96 µs — all within noise, stock kept |
| F2FS `lookup_mode=linear` | Only alternative to hash default; not resolvable with process-level timing tools. No change |
| LZ4 fast decode loop (upstream v1.9.2 backport) | Initially misattributed to the THP crash; reapplied, stable, no measurable gain in forced-swap test. Kept as upstream-clean code |
| Kyber I/O scheduler | Tunables swept; neutral vs `mq-deadline`. Option kept, default unchanged |
| BORE scheduler (5.4 port) | Boots; 325 ms vs 318 ms launch median under 8 CPU hogs. No gain, reverted |
| `sched_energy_aware` on/off | 335 vs 341 ms median launch; no difference |
| ADIOS 3.3.0 (ported 6.12 → 5.4) | First runtime switch panicked (NULL deref on flush completion); fixed with an `RQF_ELVPRIV` guard; stable, no gain. Option only |
| SSG (Samsung, via OnePlus sm8650 tree) | Builds and runs clean; fixed a port defect that made it the silent default; no gain. Option only |
| mq-deadline tunables + read-ahead/depth sweep | Defaults are optimal; every deviation neutral-to-worse |
| BOLT | Blocked: no device `perf` available, cross-built perf broken against available sysroots, LTO is also a poor fit |
| FUSE passthrough | Already built into this tree (`passthrough.c` unconditional in `fuse-y`); nothing to port |

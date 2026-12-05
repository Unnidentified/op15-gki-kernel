# Kernel Configuration & Verification (`OP15-COS17`)

Every kernel toggle is driven by [`configs/a16/OP15-COS17.json`](../configs/a16/OP15-COS17.json) and applied in [`.github/actions/build-kernel/action.yml`](../.github/actions/build-kernel/action.yml).

- **Target hardware**: OnePlus 15 (`CPH2747` / `OP611FL1`, SoC `SM8850`)
- **Tested OS / ROM**: **Android 17** (SDK `37`, security patch `2026-11-01`), **ColorOS 17.0** (`V17.0.0`, build `CPH2747_17.0.0.102(EX01)`, OTA `CPH2747_11_C.75`)
- **Kernel base**: `android16-6.12.69` GKI ([`manifests/a16/oneplus_15_6.12.69_gki_w.xml`](../manifests/a16/oneplus_15_6.12.69_gki_w.xml))

## Root Variants & SUSFS

| Variant / Feature | Setting | Purpose |
|---|---|---|
| `SUKISU` (`_SukiSU.zip`) | `builtin` (`SukiSU-Ultra/SukiSU-Ultra`) | In-tree SukiSU-Ultra with LSM hook registration (`sukisu-lsm-count-6.12.patch`, `sukisu-builtin-lsm-id.patch`) |
| `KSUN` (`_KSUN.zip`) | `KernelSU-Next/KernelSU-Next` | In-tree KernelSU-Next with inline SUSFS hooks (`Inline (SuSFS)`) |
| `susfs` | `true` (`c6788e2a21dc717beb7dd3a36b729b58bc909927`) | SUSFS `v2.3.0` (`SUS_PATH`, `SUS_MOUNT`, `SUS_KSTAT`, `SUS_MAP`, uname/cmdline spoof, open redirect); auto-enables `hide_sus_mnts_for_non_su_procs` at `boot_completed` (`susfs-auto-hide-mnts-boot-completed.patch`) unless userspace sets it explicitly |

> [!WARNING]
> **Do not install any external SUSFS userspace module** (such as `susfs4ksu` or `.BRENE - SUSFS`). The kernel already compiles SUSFS `v2.3.0` in-tree and handles hiding/spoofing natively; external modules can override `uname` or system properties and break Play Integrity.

## Compiler & Optimization

| Toggle | Setting | Purpose |
|---|---|---|
| `autofdo` | `true` | Applies AOSP AutoFDO profile (`CONFIG_AUTOFDO_CLANG=y`), with optional `autofdo_profile_url` / `autofdo_profile_sha256` override |
| `mlgo` | `true` | Enables Clang ML-guided register allocation (`-mllvm -regalloc-enable-advisor=release`) |
| `lto` | `none` | Kept at `none` so AutoFDO builds cleanly on `android16-6.12` |
| `optimize_level` | `O2` (default) | `-O2` with `-mcpu=oryon-1 -mno-outline` (supports `-O3` via workflow input) |

## Scheduler, I/O, Memory, Power & Networking

| Toggle | Setting | Purpose |
|---|---|---|
| `bore` | `true` | Burst-Oriented Response Enhancer (`sched_bore=1`) with sub-tick 2 ms `base_slice_ns` for 120 Hz compositor latency |
| `adios` | `true` | Adaptive Deadline I/O Scheduler (`[adios]` default) |
| `damon` | `true` | Kernel Data Access Monitor (`CONFIG_DAMON*`) for proactive memory reclamation |
| `opt` | `true` | Curated 6.12.69 patches: `dma-buf` sysfs stats kobject bypass, BORE 2 ms sub-tick base slice, MGLRU 1000 ms `min_ttl_ms`, `watermark_boost_factor=0`, `alarmtimer` min wakeup timeout, `pm_system_wakeup()` single `s2idle_wake()` transition, PCI `PME_TIMEOUT=4000`, `sched_schedstats` boot-time `init` write suppression, and non-ABI debug/rust trim (`PM_ADVANCED_DEBUG=n`, `KUNIT_DEBUGFS=n`, `PTDUMP_STAGE2_DEBUGFS=n`, `RUST_OVERFLOW_CHECKS=n`) |
| `kasan` | `true` | Keeps `CONFIG_KASAN_HW_TAGS=y` so `kasan_flag_enabled` resolves for stock ColorOS 17 vendor modules while bootloader sets `kasan=off` |
| `ntsync` | `true` | Windows NT synchronization driver (`CONFIG_NTSYNC=y`, `/dev/ntsync`) for Wine/Proton |
| `ds` | `false` | Kept off so `CONFIG_DEVTMPFS` and `CONFIG_POSIX_MQUEUE` stay disabled (preserves Play Integrity `DEVICE`/`STRONG`) |
| `bbr` / `bbr3` | `true` / `true` | TCP BBRv3 (`CONFIG_TCP_CONG_BBR3=y`) + boot defaults `bbr3` (`CONFIG_DEFAULT_BBR3=y`) and `fq` (`CONFIG_DEFAULT_FQ=y`) |
| `ttl` | `true` | Netfilter `TTL` / `HL` mangling targets |
| `ip_set` | `true` | `IP_SET` + IPv6 NAT netfilter support |
| `unicode` | `true` | Upstream case-insensitive / Unicode path handling fixes |
| `bbg` | `false` | Baseband Guard kept off for EFISP bootloader-spoof chainloading |
| Hardening | always on | `CONFIG_LIST_HARDENED=y` plus `CVE-2026-99103`, `99136`, `99138`, `99139`, `99167` backports |

## Verification Gates

1. **Resolved `.config` audit**: Asserts `CONFIG_SCHED_BORE=y`, `CONFIG_MQ_IOSCHED_ADIOS=y`, `CONFIG_DAMON=y`, `CONFIG_AUTOFDO_CLANG=y`, `CONFIG_NTSYNC=y`, `CONFIG_LIST_HARDENED=y`, and `CONFIG_KASAN_HW_TAGS=y`, plus negative guards keeping `CONFIG_DEVTMPFS`, `CONFIG_POSIX_MQUEUE`, and `CONFIG_USER_NS` off when `ds: false` and debugfs/overflow trims off when `opt: true`.
2. **Binary `Image` checks**: Asserts `kasan_flag_enabled`, variant-specific builtin root hooks (`LSM hooks initialized.` for SukiSU-Ultra; `welcome to KernelSU version` + `Inline (SuSFS)` for KernelSU-Next), and `susfs is initialized!`.
3. **KMI / ABI check**: `Image modules` emits `out/Module.symvers`, audited against `gki/aarch64/abi.stg` via `scripts/kmi-check.py` (`10,198` ABI symbols, `0` missing, `8` intentional `tcp_*` CRC shifts from `bbr3: true`: `tcp_done`, `tcp_poll`, `tcp_read_done`, `tcp_read_sock`, `tcp_recv_skb`, `tcp_sendmsg_locked`, `tcp_sock_set_cork`, `tcp_sock_set_nodelay`).

## Evaluated & Rejected

- **`ds: true` on `OP15-COS17` (`v2.3.0-r2`–`v2.3.0-r4`)**: Hardware-bisected on `CPH2747` to drop Play Integrity from `MEETS_STRONG_INTEGRITY` to `MEETS_BASIC_INTEGRITY` only (`CONFIG_DEVTMPFS=y` and `CONFIG_POSIX_MQUEUE=y` expose `nodev devtmpfs` and `nodev mqueue` in `/proc/filesystems`, whereas `SYSVIPC`, `PID_NS`, `NETFILTER_XT_MATCH_RECENT`, `NTSYNC`, `opt`, `BBRv3+FQ`, and `schedstats=0` pass `MEETS_STRONG_INTEGRITY`).
- **`kasan: false`**: Breaks `kasan_flag_enabled` symbol resolution required by stock ColorOS 17 `vendor_boot` / `vendor_dlkm` modules.
- **`bbg: true`**: Breaks EFISP bootloader-spoof chainloading on OnePlus 15.
- **ThinLTO + AutoFDO on GKI 6.12**: `lto: none` remains in `OP15-COS17.json` due to AutoFDO conflicts on this tree.
- **Dropped upstream `opt` fillers** (`increase_sk_mem_packets`, `mem_opt_prefetch`, `reduce_cache_pressure`, `reduce_gc_thread_sleep_time`, `f2fs_reduce_congestion`, `f2fs_enlarge_min_fsync_blocks`, `adjust_cpu_scan_order`): Removed due to 6.12.69 `SK_WMEM_DEFAULT` removal, Oryon prefetcher conflicts, or userspace sysctl duplication.

## Open Roadmap

- [ ] Collect a device-specific CoreSight ETM AutoFDO profile on ColorOS 17.0 (`android16-6.12.69`) via `enable_etm: true` and benchmark against the bundled AOSP profile.

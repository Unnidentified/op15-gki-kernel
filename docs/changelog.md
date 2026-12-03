# Changelog

Updates made across the OnePlus 15 (`CPH2747`) kernel tree and CI workflows, tested on **Android 17** (SDK `37`, security patch `2026-11-01`), **ColorOS 17.0** (`V17.0.0`, `CPH2747_17.0.0.102(EX01)` / `CPH2747_11_C.75`), `android16-6.12.69` GKI.

## Latest Release (`v2.3.0-r5`)

- **Play Integrity Fix (`ds: false`)**: Isolated the **`v2.3.0-r2`, `v2.3.0-r3`, and `v2.3.0-r4`** Play Integrity regression (`MEETS_DEVICE_INTEGRITY` / `MEETS_STRONG_INTEGRITY` -> `MEETS_BASIC_INTEGRITY` only on both `_SukiSU` and `_KSUN`) via live hardware bisect on `CPH2747` (`ColorOS 17.0 CPH2747_17.0.0.102(EX01)`, Android 17 / SDK 37) to `ds: true` (`CONFIG_DEVTMPFS=y` alone and `CONFIG_POSIX_MQUEUE=y`, which expose `nodev devtmpfs` and `nodev mqueue` in `/proc/filesystems`, while `SYSVIPC`, `PID_NS`, `NETFILTER_XT_MATCH_RECENT`, `NTSYNC`, `opt`, `BBRv3`, and `schedstats` all pass `MEETS_STRONG_INTEGRITY`). Disabled `"ds": false` in `configs/a16/OP15-COS17.json`, added a resolved `.config` Play Integrity guard in `build-kernel/action.yml`, and published `v2.3.0-r5` (`v2.3.0-r1` was unaffected; upgrade from `v2.3.0-r2`..`r4` to restore Play Integrity).
- **Default `bbr3` + `fq` Network Stack**: Fixed WildKernels' `DEFAULT_BBR3` Kconfig condition typo in `net/ipv4/Kconfig`, set `CONFIG_DEFAULT_BBR3=y` + `CONFIG_DEFAULT_FQ=y` so `bbr3` and `fq` pacing activate at boot instead of `cubic` + `pfifo_fast`, and added resolved `.config` assertions.
- **Boot `sched_schedstats` Suppression**: Added `opt-sched-disable-boot-schedstats-6.12.patch` so PID 1 `init` (`/system/etc/init/atrace.rc`) leaves the `sched_schedstats` static key disabled (`0`) at boot instead of running scheduler stats accounting across all cores, while keeping `CONFIG_SCHEDSTATS=y` for KMI parity and allowing explicit non-init writes.
- **Non-ABI Debugfs & Rust Overflow Trim**: Disabled `CONFIG_PM_ADVANCED_DEBUG`, `CONFIG_KUNIT_DEBUGFS`, `CONFIG_PTDUMP_STAGE2_DEBUGFS`, and `CONFIG_RUST_OVERFLOW_CHECKS` (`-Coverflow-checks=n` in `rust_binder`) under `opt: true`, verified with `gki/aarch64/abi.stg` and asserted in the resolved `.config` audit.
- **Prerelease & ETM Capture Workflow Inputs**: Added `prerelease` (marks GitHub releases as pre-release) and `enable_etm` (unblacklists `coresight_uetm` for CoreSight ETM AutoFDO tracing alongside `debug: true`) to `build-kernel-release.yml`.
- **Live SM8850 Hardware Audit Confirmed**: Kept `qcom-cpu-lpm` CPUIdle (`5.10s` vs `2.13s` under `teo` in `large-cluster1-` deep sleep over 5 s), `# CONFIG_BLK_WBT_MQ is not set` alongside `ADIOS` (`226 MB/s` sequential, `136 MB/s` 4K sync write), and ColorOS `oplus_bsp_zram_opt` `hybridswap`.

## Latest Updates (`v2.3.0-r3`)

- **Compositing, Memory, BORE Sub-Tick & Oryon Compiler Optimisations**:
  - Added `opt-dmabuf-bypass-sysfs-stats-6.12.patch` to eliminate per-buffer `/sys/kernel/dmabuf/buffers/<ino>` kobject allocations, workqueue schedules, and `kernfs_mutex` contention in the hot graphics/camera buffer path while keeping `__tracepoint_android_rvh_dma_buf_stats_teardown` KMI-exported.
  - Added `opt-sched-bore-subtick-base-slice-6.12.patch` so BORE honours its 2 ms `CONFIG_MIN_BASE_SLICE_NS` directly instead of rounding up to the 4 ms 250 Hz tick.
  - Added `opt-mm-mglru-default-min-ttl-6.12.patch` (`lru_gen_min_ttl = HZ` / 1000 ms working-set protection) and `opt-mm-disable-watermark-boost-6.12.patch` (`watermark_boost_factor = 0`).
  - Added `-mno-outline` alongside `-mcpu=oryon-1` for Snapdragon 8 Elite (`wild/sm8850`) to prevent synthetic outliner call hops in hot kernel paths.

## Previous Release (`v2.3.0-r2`)

- **Dual Root Variant Support (SukiSU-Ultra & KernelSU-Next)**:
  - Refactored `build-kernel-release.yml`, `build-kernel/action.yml`, and `scripts/build-info.py` so both `SukiSU-Ultra` (`SUKISU` -> `_SukiSU.zip`) and `KernelSU-Next` (`KSUN` -> `_KSUN.zip`) build in a single matrix run and publish distinct flashable zips and `*_build-info.json` files to the same release.
  - Added local SUSFS `v2.3.0` compatibility patches (`ksun-susfs-v2.3.0-fix-selinux_hide.patch` and `ksun-susfs-v2.3.0-fix-rules.patch`) so `KernelSU-Next` (`dev`) builds cleanly with inline SUSFS hooks on `android16-6.12.69`.
- **NTSync, Droidspaces & Curated `opt` Patches**:
  - Enabled `"ntsync": true`, `"ds": true`, and `"opt": true` in `configs/a16/OP15-COS17.json`.
  - Replaced the upstream `WildKernels` `opt` patch bundle with 3 local patches generated cleanly against `242e1a07f8782987c579929a20a74c0b26e88608` (`opt-alarmtimer-minimize-wakeup-time-6.12.patch`, `opt-pm-wakeup-avoid-extra-s2idle-6.12.patch`, `opt-pci-pme-timeout-4000-6.12.patch`), dropping obsolete/counterproductive upstream patches.
  - Extended `scripts/check-patches.sh` to sparse-checkout and dry-run the local `opt` patches plus `OP_DS` and `OP_NTSYNC` patches, and added `CONFIG_NTSYNC=y`, `CONFIG_SYSVIPC=y`, `CONFIG_PID_NS=y`, `CONFIG_USER_NS=y`, and `CONFIG_POSIX_MQUEUE=y` assertions to the resolved `.config` audit.
- **KMI Symbol Audit & AutoFDO Override**:
  - Updated non-debug builds in `build-kernel/action.yml` to build `Image modules` so `out/Module.symvers` is always produced and `scripts/kmi-check.py` runs against `gki/aarch64/abi.stg`.
  - Added optional `autofdo_profile_url` and `autofdo_profile_sha256` inputs (and config properties) to override the default pinned AOSP AutoFDO profile.

## Earlier Baseline (`v2.3.0-r1`)

- **Hardware-Verified Baseline**: Recorded verified ColorOS 17 (`CPH2747`) boot on `android16-6.12.69` with SukiSU-Ultra `34692` builtin, SUSFS `v2.3.0`, BORE, ADIOS, DAMON, BBRv3, and `KASAN_HW_TAGS` vendor KMI symbol parity.
- **Calm Release Naming & Provenance v2**: Restored `v<susfs>-r<n>` tags, concise release notes, and `build-info.json` provenance metadata (`SCHEMA_VERSION = 2`).

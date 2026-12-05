# Changelog

Updates across the OnePlus 15 (`CPH2747`) kernel tree and CI workflows, tested on **Android 17** (SDK `37`, security patch `2026-11-01`), **ColorOS 17.0** (`V17.0.0`, `CPH2747_17.0.0.102(EX01)` / `CPH2747_11_C.75`), `android16-6.12.69` GKI.

## `v2.3.0-r6` (Latest)

- **SUSFS Auto-Hide Mounts at `boot_completed`**: Added `susfs-auto-hide-mnts-boot-completed.patch`, `ksun-susfs-v2.3.0-auto-hide-mnts.patch`, and `sukisu-susfs-auto-hide-mnts.patch` so `hide_sus_mnts_for_non_su_procs` stays off during early boot for Zygisk mount discovery and enables automatically on `on_boot_completed()` unless explicitly set by userspace. Hardware-verified on `CPH2747` (`KernelSU-Next 33646`) with `ReZygisk`, `Vector`, `hybrid_mount`, `ViPER4Android-RE-AIDL` (`umount_modules: false` default), `Revolut`, and Google Play Integrity (`MEETS_BASIC_INTEGRITY`, `MEETS_DEVICE_INTEGRITY`, `MEETS_STRONG_INTEGRITY`) passing without external SUSFS modules; `SukiSU-Ultra 34692` compiled cleanly with the same hook.
- **Documentation Naming**: Renamed `docs/` files to lowercase (`configuration.md`, `conventions.md`, `changelog.md`) and updated repository links.

## `v2.3.0-r5`

- **Play Integrity Fix (`ds: false`)**: Hardware-bisected the `v2.3.0-r2`–`v2.3.0-r4` Play Integrity drop (`MEETS_STRONG_INTEGRITY` -> `MEETS_BASIC_INTEGRITY` only on both `_SukiSU` and `_KSUN`) to `ds: true` (`CONFIG_DEVTMPFS=y` and `CONFIG_POSIX_MQUEUE=y`, which expose `nodev devtmpfs` and `nodev mqueue` in `/proc/filesystems`). Disabled `ds: false` in `OP15-COS17.json`, added a resolved `.config` Play Integrity guard in `build-kernel/action.yml`, and enforced `ds=false` in `ci-checks.yml`. Verified `MEETS_BASIC_INTEGRITY`, `MEETS_DEVICE_INTEGRITY`, and `MEETS_STRONG_INTEGRITY` passing on both `_SukiSU` and `_KSUN`.
- **Direct Boot Images & Release Conventions**: Published AVB-repacked `-boot.img` images alongside both `.zip` variants, standardized release titles (`OnePlus 15 COS17 Kernel <tag>`), documented `docs/conventions.md`, and added warnings against installing external SUSFS userspace modules.

## `v2.3.0-r4` (Prerelease — Play Integrity affected by `ds: true`)

- **Default `bbr3` + `fq` Network Stack**: Fixed `DEFAULT_BBR3` Kconfig condition typo in `net/ipv4/Kconfig` and enabled `CONFIG_DEFAULT_BBR3=y` + `CONFIG_DEFAULT_FQ=y` at boot.
- **Boot `sched_schedstats` Suppression**: Added `opt-sched-disable-boot-schedstats-6.12.patch` so PID 1 `init` leaves `sched_schedstats` disabled (`0`) at boot while keeping `CONFIG_SCHEDSTATS=y` for KMI parity.
- **Non-ABI Debugfs & Rust Overflow Trim**: Disabled `PM_ADVANCED_DEBUG`, `KUNIT_DEBUGFS`, `PTDUMP_STAGE2_DEBUGFS`, and `RUST_OVERFLOW_CHECKS` under `opt: true`.
- **Prerelease & ETM Inputs**: Added `prerelease` and `enable_etm` inputs to `build-kernel-release.yml`.

## `v2.3.0-r3` (Play Integrity affected by `ds: true`)

- **Compositing, Memory, BORE Sub-Tick & Oryon Compiler Optimisations**:
  - `opt-dmabuf-bypass-sysfs-stats-6.12.patch` (KMI-safe per-buffer sysfs stats bypass).
  - `opt-sched-bore-subtick-base-slice-6.12.patch` (2 ms `CONFIG_MIN_BASE_SLICE_NS` honoured directly).
  - `opt-mm-mglru-default-min-ttl-6.12.patch` (`lru_gen_min_ttl = HZ` / 1000 ms) and `opt-mm-disable-watermark-boost-6.12.patch` (`watermark_boost_factor = 0`).
  - `-mno-outline` alongside `-mcpu=oryon-1`.

## `v2.3.0-r2` (Play Integrity affected by `ds: true`)

- **Dual Root Variants**: Built and published both `SukiSU-Ultra` (`_SukiSU.zip`) and `KernelSU-Next` (`_KSUN.zip`) with per-variant `build-info.json` and SUSFS `v2.3.0` KSUN fix patches.
- **NTSync, Droidspaces & Curated `opt` Patches**: Enabled `ntsync: true`, `ds: true` (later disabled in `v2.3.0-r5`), and `opt: true` (`alarmtimer`, `pm_system_wakeup`, PCI `PME_TIMEOUT=4000`).
- **KMI Symbol Audit & AutoFDO Override**: Enforced `Image modules` + `scripts/kmi-check.py` against `gki/aarch64/abi.stg` and added custom AutoFDO URL/SHA-256 inputs.

## `v2.3.0-r1`

- **Hardware-Verified Baseline**: Verified ColorOS 17.0 (`CPH2747`) boot on `android16-6.12.69` with SukiSU-Ultra `34692` builtin, SUSFS `v2.3.0`, BORE, ADIOS, DAMON, BBRv3, `KASAN_HW_TAGS` vendor KMI parity, and full Play Integrity passing.
- **Calm Release Naming & Provenance v2**: Restored `v<susfs>-r<n>` tags and `build-info.json` schema v2.

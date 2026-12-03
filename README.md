# OnePlus 15 (ColorOS 17) Kernel

Custom `android16-6.12.69` kernel for the OnePlus 15 (`CPH2747` / `SM8850`) built with SukiSU-Ultra and KernelSU-Next variants, SUSFS `v2.3.0`, BORE, ADIOS, DAMON, NTSync, and BBRv3.

- **Tested device & OS**: OnePlus 15 (`CPH2747` / `OP611FL1`), **Android 17** (SDK `37`, security patch `2026-11-01`), **ColorOS 17.0** (`V17.0.0`, build `CPH2747_17.0.0.102(EX01)`, OTA `CPH2747_11_C.75`), running the `android16-6.12.69` GKI kernel.

## Included

- [SukiSU-Ultra](https://github.com/SukiSU-Ultra/SukiSU-Ultra) (`_SukiSU.zip`) and [KernelSU-Next](https://github.com/KernelSU-Next/KernelSU-Next) (`_KSUN.zip`) compiled in-tree (`builtin`, with `lkm` available via workflow dispatch)
- [SUSFS](https://gitlab.com/simonpunk/susfs4ksu) (`v2.3.0`, pinned at `c6788e2a21dc717beb7dd3a36b729b58bc909927`)
- BORE CPU scheduler (2 ms sub-tick base slice), ADIOS I/O scheduler, MGLRU (1000 ms working-set `min_ttl_ms`), and DAMON memory reclaim
- Curated power, memory, and compositing patches (`opt`: `dma-buf` sysfs stats kobject bypass, `watermark_boost_factor=0`, `alarmtimer` min wakeup timeout, `s2idle` redundant wake suppression, PCI `PME_TIMEOUT=4000`)
- NTSync (`CONFIG_NTSYNC=y`); Droidspaces kept off (`ds: false`) because `CONFIG_DEVTMPFS=y` and `CONFIG_POSIX_MQUEUE=y` drop Play Integrity (`MEETS_DEVICE_INTEGRITY`/`MEETS_STRONG_INTEGRITY`) to `MEETS_BASIC_INTEGRITY` only
- Clang `-O2 -mcpu=oryon-1 -mno-outline` with AutoFDO (supports custom `kernel.afdo` URL/SHA-256 override) and MLGO (`lto: none`)
- BBRv3, TTL/HL target, `IP_SET`, IPv6 NAT, and Unicode filename fixes
- `CONFIG_LIST_HARDENED=y` and 6.12 security backports
- Baseband Guard kept off (`bbg: false`) for EFISP compatibility

Tested and booted on OnePlus 15 (`CPH2747`), **Android 17** (SDK `37`), **ColorOS 17.0** (`CPH2747_17.0.0.102(EX01)` / `CPH2747_11_C.75`). See [docs](docs/README.md) for configuration notes and the patch list.

## Releases

Each release is tagged by SUSFS version and revision (for example `v2.3.0-r5`) and ships both root variants, their provenance records, and AVB-repacked `.img` boot images:

- `OP15-COS17_android16-6.12.69-SuSFS_v2.3.0-r5_SukiSU.zip` / `_SukiSU-boot.img` + `OP15-COS17_A16_SukiSU_build-info.json`
- `OP15-COS17_android16-6.12.69-SuSFS_v2.3.0-r5_KSUN.zip` / `_KSUN-boot.img` + `OP15-COS17_A16_KSUN_build-info.json`

> [!WARNING]
> **Play Integrity note for older releases (`v2.3.0-r2` – `v2.3.0-r4`)**: Releases `v2.3.0-r2`, `v2.3.0-r3`, and `v2.3.0-r4` enabled Droidspaces (`ds: true`: `CONFIG_DEVTMPFS=y`, `CONFIG_POSIX_MQUEUE=y`, `CONFIG_USER_NS=y`), which causes Google Play Integrity to drop from `MEETS_STRONG_INTEGRITY` to `MEETS_BASIC_INTEGRITY` only. `v2.3.0-r1` was unaffected, and **`v2.3.0-r5`+ restores full `MEETS_BASIC_INTEGRITY` / `MEETS_DEVICE_INTEGRITY` / `MEETS_STRONG_INTEGRITY`** (`ds: false`).

## Flashing

Back up stock `boot` and `init_boot` before flashing. If you are moving from an LKM-patched `init_boot` to a `builtin` build, restore stock `init_boot` first so LKM and in-tree hooks do not conflict.

1. Check the zip against the published SHA-256 (`sha256sum <file>.zip`).
2. Flash either the `_SukiSU.zip` or `_KSUN.zip` build with Kernel Flasher or Horizon Kernel Flasher.
3. Install the matching manager APK:
   - SukiSU-Ultra (`_SukiSU.zip`): [`SukiSU_Nova_v3.0.0_35000-arm64-v8a-release.apk`](https://github.com/SukiSU-Nova/SukiSU-Nova/releases/download/v3.0.0/SukiSU_Nova_v3.0.0_35000-arm64-v8a-release.apk) ([all releases](https://github.com/SukiSU-Nova/SukiSU-Nova/releases))
   - KernelSU-Next (`_KSUN.zip`): `dev` UAPI v6 builds (such as `33646-6` in `v2.3.0-r3`) need the matching UAPI v6 manager APK from [KernelSU-Next Build Manager CI](https://github.com/KernelSU-Next/KernelSU-Next/actions/workflows/build-manager-ci.yml) (for `v2.3.0-r3`: [`manager` artifact in run `45046724918`](https://github.com/KernelSU-Next/KernelSU-Next/actions/runs/45046724918/artifacts/14763468590)). UAPI v5 builds use [`KernelSU_Next_v3.4.2_33355-release.apk`](https://github.com/KernelSU-Next/KernelSU-Next/releases/download/v3.4.2/KernelSU_Next_v3.4.2_33355-release.apk).
4. **Do not install any external SUSFS module** (such as `susfs4ksu` or `.BRENE - SUSFS`): SUSFS `v2.3.0` is already built into the kernel and performs hiding/spoofing natively; adding userspace SUSFS modules is unnecessary and can override `uname`/properties and break Play Integrity.

## Repository

- [`configs/a16/OP15-COS17.json`](configs/a16/OP15-COS17.json): device profile and feature toggles
- [`manifests/a16/oneplus_15_6.12.69_gki_w.xml`](manifests/a16/oneplus_15_6.12.69_gki_w.xml): pinned GKI 6.12.69 manifest
- [`.github/workflows/`](.github/workflows/build-kernel-release.yml): build, release, cache, and CI check workflows
- [`docs/`](docs/README.md): improvement notes, [conventions](docs/conventions.md), changelog, and roadmap

Local checks:

```sh
python3 scripts/validate-configs.py
./scripts/check-patches.sh configs/a16/OP15-COS17.json
python3 -m py_compile scripts/*.py
```

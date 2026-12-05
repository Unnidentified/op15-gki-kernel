# Conventions (`OP15-COS17`)

Naming and formatting conventions used across releases, artifacts, and documentation for the OnePlus 15 (`CPH2747`) kernel.

## Target & OS Naming

- **Device profile**: `OP15-COS17` (`configs/a16/OP15-COS17.json`, SoC `SM8850` / `canoe`, board `OP611FL1`).
- **Kernel tree / KMI directory**: `A16` (`android16-6.12.69` GKI manifest).
- **Tested userspace OS / ROM**: **Android 17** (`A17`, SDK `37`, security patch `2026-11-01`), **ColorOS 17.0** (`V17.0.0`, build `CPH2747_17.0.0.102(EX01)`, OTA `CPH2747_11_C.75`).

## GitHub Release Naming

- **Tag**: `v<susfs_version>-r<revision>` (for example, `v2.3.0-r5`).
- **Title (stable)**: `OnePlus 15 COS17 Kernel <tag>` (for example, `OnePlus 15 COS17 Kernel v2.3.0-r5`).
- **Title (prerelease)**: `OnePlus 15 COS17 Kernel <tag> (prerelease)` (for example, `OnePlus 15 COS17 Kernel v2.3.0-r4 (prerelease)`).

## Release Asset Naming

| Asset | Format |
|---|---|
| Flashable zip | `OP15-COS17_android16-6.12.69-SuSFS_<tag>_<Variant>.zip` |
| Direct boot image | `OP15-COS17_android16-6.12.69-SuSFS_<tag>_<Variant>-boot.img` |
| Provenance metadata | `OP15-COS17_A16_<Variant>_build-info.json` |

Where `<Variant>` is `SukiSU` (SukiSU-Ultra) or `KSUN` (KernelSU-Next).

## Release Body Structure

1. **Header line**: `Built: <YYYY-MM-DD HH:MM UTC> | Run: `<run_id>` | <variants> | SUSFS <version> | Tested on Android 17 (SDK 37) / ColorOS 17.0 (`CPH2747_17.0.0.102(EX01)`)`
2. **`## Changelog / Kernel contents`**: Commit log block (`text`), warning not to install external SUSFS modules, root variants, manager APK links, SUSFS/scheduler/network summary, and Baseband Guard note.
3. **`## Already tested and booted!`**: Hardware verification table (`| Profile | OS | What was verified |`).
4. **`## Flashing`**: `build-info.json` checksum verification links, backup reminder (`boot` + `init_boot`), and recovery / `fastboot flash boot` instructions.

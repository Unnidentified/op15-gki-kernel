# Contributing

Contributions to `op15-gki-kernel` are welcome. Keep changes scoped to OnePlus 15 (`OP15-COS17` · `android16-6.12.69`) and make sure every local gate passes before opening a pull request.

## Local Checks

Run these checks from the repository root before pushing:

```sh
python3 scripts/validate-configs.py
./scripts/check-patches.sh configs/a16/OP15-COS17.json
python3 -m py_compile scripts/*.py
```

If you edit GitHub Actions workflows or composite actions, also validate YAML syntax and keep run blocks containing `${{ ... }}` under GitHub's 21,000-character expression limit.

## Policy Invariants (`OP15-COS17`)

[`.github/workflows/ci-checks.yml`](.github/workflows/ci-checks.yml) enforces the following invariants on [`configs/a16/OP15-COS17.json`](configs/a16/OP15-COS17.json):

- `kasan: true`: keeps `kasan_flag_enabled` exported for stock ColorOS 17 vendor modules.
- `bbg: false`: keeps Baseband Guard disabled for EFISP chainloader compatibility.
- `ds: false`: keeps `CONFIG_DEVTMPFS`, `CONFIG_POSIX_MQUEUE`, and `CONFIG_USER_NS` off so Google Play Integrity (`MEETS_DEVICE_INTEGRITY` / `MEETS_STRONG_INTEGRITY`) passes.
- `opt: true`, `ntsync: true`, `autofdo: true`, `lto: "none"`: preserves verified performance/gaming toggles and AutoFDO compatibility.
- `susfs_hash`: must remain a pinned 40-character commit SHA.

## Patches & KMI Stability

- Place new kernel patches under `.github/actions/build-kernel/patches/` with valid unified diff headers (`--- ` / `+++ ` or `diff --git `).
- Any change affecting exported symbols must be checked with `scripts/kmi-check.py` against `gki/aarch64/abi.stg` so stock ColorOS 17 vendor modules continue to load.
- Follow the naming and release structure in [`docs/conventions.md`](docs/conventions.md).

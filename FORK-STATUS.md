# ePhone-Enhanced fork status

Last updated: 2026-12-31 (QEMU diagnostic patch merged)

## Upstream source

- Upstream repository: https://github.com/ePhone-ios/ePhone
- Imported upstream `main` commit: `13e447b4e48271100792db2fd0159d00999c2cce`
- Upstream commit date: 2026-12-30
- Upstream app version in `project.yml`: 2.2.10 (build 77)
- Import commit in this repository: `23abb828f9e2fbda3bd88cf3b5f960e86ba0d788`
- The import commit has two parents: the initial destination commit and the rewritten upstream history. Upstream source history was retained, while the original `.github/workflows/` history was filtered to work around GitHub Actions' restricted token permissions.
- The original `LICENSE`, source notices and component license files were imported unchanged.

## Build workflows

Restored from the upstream commit above:

- `.github/workflows/build-core.yml`
- `.github/workflows/build-ipa.yml`

The upstream `build-quantumos.yml`, `pages.yml` and `screenshots.yml` workflows have not yet been restored. The one-time import workflow was removed from `main` after the import completed.

## Preserved baseline

- Branch: `baseline/upstream-import-2026-12-31`
- Baseline commit: `6a040feaed1f73c1959721b1767b5601810c9200`

Do not rewrite this branch. Use it to compare future changes against the imported source.

## Current QEMU diagnostic work

Merged PR: https://github.com/Intlsolve/ePhone-Enhanced/pull/1
Merge commit: `eb0605e00da2c4f74ddab958617894766a6dcd6f`
Diagnostic source commit: `62db7c41f1d5f1e9dfcea09dfa88ff90c139022b`

Change under test:

- `ePhone/Services/QEMUBridge.m` now captures the tail of QEMU process stderr while QEMU runs.
- When QEMU exits non-zero, the bridge includes captured stderr in `ephone_qemu_last_error()`, which the existing boot log already displays.
- The capture is capped at 1,700 bytes and drained on a reader thread so verbose QEMU output cannot fill the pipe and block startup.
- This is a diagnostic improvement, not yet a proven fix for the QEMU exit. The actual QEMU error must be observed before changing machine arguments, firmware handling or JIT behavior.

The diagnostics branch includes `.github/workflows/app-check.yml`, which runs native engine/archive tests and builds the app for the iOS Simulator.

## CI status

- Baseline QEMU core workflow: run [52904565314](https://github.com/Intlsolve/ePhone-Enhanced/actions/runs/52904565314) passed; QEMU core compiled and artifact uploaded.
- Baseline IPA workflow: run [52904565302](https://github.com/Intlsolve/ePhone-Enhanced/actions/runs/52904565302) passed; core embedding, ad-hoc signing, IPA packaging and payload verification all succeeded.
- Diagnostics branch app validation: run [52905807553](https://github.com/Intlsolve/ePhone-Enhanced/actions/runs/52905807553) passed. ASan/UBSan engine tests, tar.gz tests, ZIP CRC test on macOS, XcodeGen generation, Swift package resolution and iOS Simulator app build all succeeded.
- Post-merge diagnostic IPA build: run [52910270586](https://github.com/Intlsolve/ePhone-Enhanced/actions/runs/52910270586) is running on `main` at merge commit `eb0605e00da2c4f74ddab958617894766a6dcd6f`.

No modified IPA has been declared ready for installation. Simulator/build validation and on-device emulator validation are separate gates. The diagnostic source has passed simulator compilation; the merged diagnostic IPA must finish packaging verification and then be tested on a physical iPhone. The underlying QEMU startup fault remains undiagnosed until its captured stderr is examined.


### Post-merge diagnostic IPA

- Workflow: [52910270586](https://github.com/Intlsolve/ePhone-Enhanced/actions/runs/52910270586), commit `eb0605e00da2c4f74ddab958617894766a6dcd6f`.
- Linux ASan/UBSan engine tests and tar.gz tests passed.
- macOS project generation, Swift package resolution, ZIP CRC tests, QEMU core download/embedding, app archive, ad-hoc signing with `get-task-allow`, IPA packaging, payload verification and artifact upload passed.
- Artifact: `ePhone-adhoc-ipa`, SHA-256 `0187f723038eb0b3e03b3ecbd3ad81bb023db0ddce4215ddb0ac4c639c18f889`.
- The build is ready for device diagnostic testing. No on-device QEMU boot has yet confirmed the underlying failure or a fix.

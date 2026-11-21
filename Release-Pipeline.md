# Release pipeline

## Targets

* `x86_64-unknown-linux-gnu` — native Ubuntu build, `.tar.gz`
* `x86_64-pc-windows-msvc` — native Windows MSVC build, `.zip`

Other platforms/architectures are not part of the initial release matrix.

## Build and validation

A tag push or manual dispatch builds both targets, runs release-binary smoke tests, packages, computes SHA-256, and uploads artifacts. The validation job then re-downloads the artifacts and verifies:

* exact archive/checksum names;
* SHA-256 values;
* Linux archive contains `neolint`;
* Windows archive contains `neolint.exe`;
* for tag refs, tag equals `v` + `cargo metadata` package version.

## Publication gate

Tag pushes do **not** publish. A maintainer must dispatch `Release artifacts` on the version tag with `publish=true`. The publish job:

1. runs only after build and validation succeed;
2. requires a `refs/tags/v*` ref;
3. requires the tag/version match;
4. re-checks required assets;
5. refuses an existing release rather than overwriting assets;
6. creates the GitHub Release with the workflow token.

There is no configured GitHub Environment/required reviewer; do not claim one exists. Explicit dispatch plus tag/version/asset checks are the current approval gate.

## Artifact naming

```text
neolint-v<version>-x86_64-unknown-linux-gnu.tar.gz
neolint-v<version>-x86_64-unknown-linux-gnu.tar.gz.sha256
neolint-v<version>-x86_64-pc-windows-msvc.zip
neolint-v<version>-x86_64-pc-windows-msvc.zip.sha256
```

Checksums are generated after packaging from the exact uploaded archive. v1.0.0 is published at <https://github.com/mindwork64/neolint/releases/tag/v1.0.0>.

## Before a future release

* owner authorization is explicit;
* Cargo version and tag match;
* CI and native matrix pass on the exact commit;
* artifacts/checksums/contents validate;
* README/Wiki and release notes describe the same supported behavior;
* no release blocker remains.

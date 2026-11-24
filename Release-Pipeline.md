# Release pipeline

The authoritative release automation is .github/workflows/release.yml.

## Flow

1. Build release binaries for the supported targets.
2. Run the release validation/smoke checks.
3. Package target-specific archives.
4. Generate SHA-256 checksum files.
5. Validate archive contents and naming.
6. Publish a GitHub Release only when the workflow is explicitly dispatched with publishing enabled for a valid version tag.

Tag builds and publication are separate actions. A tag alone does not automatically publish a release.

## Current targets

- x86_64-unknown-linux-gnu
- x86_64-pc-windows-msvc

## Current version

v1.1.0 is the current stable release in this Wiki snapshot. Do not reuse or move an existing stable tag. Update release notes, version metadata and assets together.

See [CI and GitHub Actions](CI-and-GitHub-Actions), [Release and installation](Release-and-installation) and the [workflow source](https://github.com/mindwork64/neolint/blob/main/.github/workflows/release.yml).

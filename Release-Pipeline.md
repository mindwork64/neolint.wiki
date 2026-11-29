# Release pipeline

The authoritative automation is [.github/workflows/release.yml](https://github.com/mindwork64/neolint/blob/main/.github/workflows/release.yml). Release preparation, tagged builds and publication are distinct steps.

## Current baseline

The current stable release is [NeoLint v1.3.0](https://github.com/mindwork64/neolint/releases/tag/v1.3.0), published 2026-11-29 from tag commit 39aba1088475a2bddb669cf32474e1e9c0759c61.

## Flow for future releases

1. Prepare version metadata, changelog, README and installation docs in a dedicated PR.
2. Run CI and obtain Codex review; merge only after approval.
3. Create and push a new version tag from the reviewed main commit.
4. The tag workflow builds Linux and Windows CLI/LSP archives, packages the VSIX, generates SHA-256 sidecars, and validates contents and smoke tests.
5. Publish only by explicitly dispatching the release workflow with publish=true for the validated tag.

A tag-triggered build alone does not publish a GitHub Release. Existing stable tags and release assets must not be moved or overwritten; a correction should use a new version.

## Targets and packages

- x86_64-unknown-linux-gnu — CLI + LSP archive
- x86_64-pc-windows-msvc — CLI + LSP archive
- VS Code extension — VSIX, versioned independently from the Rust package

See [CI and GitHub Actions](CI-and-GitHub-Actions) and the [workflow source](https://github.com/mindwork64/neolint/blob/main/.github/workflows/release.yml).

# Release and installation

## Current stable release: v1.3.0

NeoLint **v1.3.0** was published on 2026-11-29.

- [Release notes and all six assets](https://github.com/mindwork64/neolint/releases/tag/v1.3.0)
- [Getting started and installation guide](https://github.com/mindwork64/neolint/blob/main/docs/getting-started.md)

| Package | Asset |
| --- | --- |
| Linux x86_64 CLI + LSP | neolint-v1.3.0-x86_64-unknown-linux-gnu.tar.gz |
| Windows x86_64 CLI + LSP | neolint-v1.3.0-x86_64-pc-windows-msvc.zip |
| VS Code extension | neolint-vscode-0.2.0.vsix |

Each package has an adjacent SHA-256 sidecar. Verify the archive or VSIX against that sidecar before installation. Platform archives contain both neolint and neolint-lsp; the VSIX contains the production vscode-languageclient dependency. Node.js is not required on the machine where the extension is installed.

## Supported platforms and scope

Prebuilt binaries are provided for Linux x86_64 (glibc) and Windows x86_64 (MSVC). macOS, ARM, 32-bit and other targets are not part of the v1.3.0 release matrix. The VS Code extension is distributed from GitHub Releases; Marketplace publication is not configured.

## Release integrity

The v1.3.0 tag points to 39aba1088475a2bddb669cf32474e1e9c0759c61. The tagged Actions build validated Linux and Windows archives, CLI/LSP smoke tests, VSIX contents and SHA-256 checksums. The public release assets are the release source of truth; do not substitute a later local or verification rebuild for a published asset.

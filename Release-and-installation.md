# Release and installation

## Current stable release

The latest stable release covered by this Wiki snapshot is **v1.1.0**.

- [Release notes and assets](https://github.com/mindwork64/neolint/releases/tag/v1.1.0)
- [All releases](https://github.com/mindwork64/neolint/releases)

## Supported prebuilt targets

| Target | Archive |
| --- | --- |
| Linux x86_64 | neolint-v1.1.0-x86_64-unknown-linux-gnu.tar.gz |
| Windows x86_64 | neolint-v1.1.0-x86_64-pc-windows-msvc.zip |

Each archive has an adjacent SHA-256 checksum file. The repository getting-started guide documents verification and installation.

## Release contents

v1.1.0 promotes the independent typed-AST engine to the default. Legacy remains available explicitly, and Compare remains a differential maintenance mode. The release includes the preprocessing/source-map pipeline, Firestorm profile, diagnostic JSON v1 additions and AST-only SEM024–SEM026 checks.

## Scope

Prebuilt macOS, ARM and 32-bit binaries are not part of this release. The release is a CLI tool; no graphical shell or runtime is bundled.

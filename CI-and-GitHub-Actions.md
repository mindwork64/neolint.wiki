# CI and GitHub Actions

The authoritative stable workflows live in [.github/workflows/](https://github.com/mindwork64/neolint/tree/main/.github/workflows).

## Workflows

- **Rust CI** (ci.yml) — push to main, pull requests to main, and manual dispatch. Validates Rust code, metadata scripts, documentation contracts, VS Code extension, Astro site build, debug/release tests, Clippy, Rustdoc and Rust 1.75 MSRV.
- **Release artifacts** (release.yml) — tagged release builds and validation for Linux x86_64, Windows x86_64 and VS Code VSIX. Publishing is a separate explicit dispatch with publish=true.
- **Deploy GitHub Pages** (pages-deploy.yml) — builds the Astro/Starlight site and deploys after pushes to main, or by manual dispatch.
- **Experimental Preprocessor AST CI** (experimental-ci.yml) — restricted to long-lived experimental preprocessor AST branches; it is not the stable main CI gate.
- **Build Windows release artifact (self-hosted)** (windows-release-build.yml) — optional Windows-only release build on an explicitly configured self-hosted Windows runner. It is manual and separate from the public multi-platform release workflow.

## Current release verification

The v1.3.0 tag workflow [run 46217656078](https://github.com/mindwork64/neolint/actions/runs/46217656078) completed successfully for Linux and Windows archives, VSIX packaging, archive/checksum validation and release smoke tests. The public release was then published separately.

## Policy

Do not start a self-hosted runner or dispatch its workflow without authorization. Preserve the successful tagged release run as release evidence. See [Release pipeline](Release-Pipeline).

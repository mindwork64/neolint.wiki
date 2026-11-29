# NeoLint Wiki

NeoLint is a deterministic, offline-by-default Rust linter and static analyzer for Linden Scripting Language (LSL). **The current stable release is [v1.3.0](https://github.com/mindwork64/neolint/releases/tag/v1.3.0)**, published on 2026-11-29. It includes the CLI, language server, and VS Code extension package.

This Wiki is the maintainer-oriented technical reference. Canonical user documentation is maintained in the repository docs/ directory and mirrored to the [project site](https://mindwork64.github.io/neolint/).

## Repository links

- [Source code](https://github.com/mindwork64/neolint)
- [Issues](https://github.com/mindwork64/neolint/issues)
- [Pull requests](https://github.com/mindwork64/neolint/pulls)
- [v1.3.0 release and assets](https://github.com/mindwork64/neolint/releases/tag/v1.3.0)
- [Project site and documentation](https://mindwork64.github.io/neolint/)
- [Diagnostic catalogue](https://mindwork64.github.io/neolint/diagnostics/)

## Current snapshot

| Item | State |
| --- | --- |
| Stable version | **v1.3.0** |
| Release tag commit | 39aba1088475a2bddb669cf32474e1e9c0759c61 |
| Main HEAD (2026-11-29) | [9bad04b8216d38527bd875b0fa64af3fa517f2ae](https://github.com/mindwork64/neolint/commit/9bad04b8216d38527bd875b0fa64af3fa517f2ae) |
| Default engine | AST |
| Compatibility engine | Legacy, selected explicitly |
| Differential tool | Compare |
| Release binaries | Linux x86_64 and Windows x86_64; CLI + LSP |
| Editor integration | VS Code extension 0.2.0 (VSIX) |
| Minimum supported Rust | 1.75 |
| Website | [GitHub Pages](https://mindwork64.github.io/neolint/) |

## Navigation

| Subject | Pages |
| --- | --- |
| Current architecture | [Overview](Overview) · [Architecture](Architecture) · [Execution pipeline](Execution-Pipeline) |
| Engines | [Engine selection and Compare](Engine-Selection-and-Compare) · [AST parser](AST-Parser) · [AST semantic analyzer](AST-Semantic-Analyzer) |
| Language server | [LSP and VS Code](Language-Server-and-VS-Code) |
| Multi-script projects | [Project model](Project-Model) |
| Source preparation | [Preprocessor and source mapping](Preprocessor-and-Source-Mapping) · [Firestorm profile](Firestorm-preprocessor) |
| Diagnostics | [Diagnostic model](Diagnostic-Model) · [Complete diagnostic reference](Diagnostic-Reference) |
| Development | [Repository structure](Repository-Structure) · [Testing](Testing-Strategy) · [CI and Actions](CI-and-GitHub-Actions) |
| Delivery | [Release and installation](Release-and-installation) · [Release pipeline](Release-Pipeline) |

## Sources of truth

- Shipped behavior: current main, tagged releases and merged pull requests.
- Diagnostic definitions: repository docs/diagnostics.md; the Wiki reference is synchronized from it.
- CLI, configuration, LSP and project contracts: canonical files in the repository docs/ directory.
- User-facing documentation and diagnostic catalogue: [GitHub Pages](https://mindwork64.github.io/neolint/).
- Planned work: GitHub Issues and open PRs. Historical phase plans are not the current roadmap.

Update technical Wiki pages when implementation behavior changes. The Wiki must not override source, tests, tagged releases or canonical repository docs.

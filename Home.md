# Neolint Wiki

Neolint is a deterministic, offline-by-default Rust linter and static analyzer for Linden Scripting Language (LSL). The stable release is **v1.1.0**. Its independent typed-AST engine is the default; the original token-based Legacy engine remains available for compatibility.

This Wiki is the maintainer-oriented technical reference: architecture, modules, source preparation, analysis engines, diagnostics, algorithms, testing and releases. For user installation and everyday CLI usage, start with the [repository README](https://github.com/mindwork64/neolint#readme) and the [user documentation](https://github.com/mindwork64/neolint/tree/main/docs).

## Repository links

- [Source code](https://github.com/mindwork64/neolint)
- [Issues](https://github.com/mindwork64/neolint/issues)
- [Pull requests](https://github.com/mindwork64/neolint/pulls)
- [Releases](https://github.com/mindwork64/neolint/releases)
- [v1.1.0 release](https://github.com/mindwork64/neolint/releases/tag/v1.1.0)

## Navigation

| Subject | Pages |
| --- | --- |
| Current architecture | [Overview](Overview) · [Architecture](Architecture) · [Execution pipeline](Execution-Pipeline) |
| Engines | [Engine selection and Compare](Engine-Selection-and-Compare) · [AST parser](AST-Parser) · [AST semantic analyzer](AST-Semantic-Analyzer) |
| Historical implementation | [Legacy parser](Parser) · [Legacy semantic analyzer](Semantic-Analyzer) |
| Preprocessor | [Preprocessor and source mapping](Preprocessor-and-Source-Mapping) · [Firestorm profile](Firestorm-preprocessor) |
| Diagnostics | [Diagnostic model](Diagnostic-Model) · [Diagnostic reference](Diagnostic-Reference) |
| Public API | [Library API](Library-API) |
| Development | [Repository structure](Repository-Structure) · [Testing](Testing-Strategy) · [CI](CI-and-GitHub-Actions) |
| Delivery | [Release and installation](Release-and-installation) · [Release pipeline](Release-Pipeline) |
| User documentation | [Getting started](Getting-started) · [CLI reference](Getting-started-and-CLI-reference) · [Configuration](Configuration) · [LSL support](Language-Support) · [Diagnostic reference](Diagnostic-Reference) |

## Current snapshot

| Item | State |
| --- | --- |
| Stable version | **v1.1.0** |
| Stable branch | main |
| Main HEAD at this Wiki refresh | [e8c12398c2a357679886f86974410ae65feb4b63](https://github.com/mindwork64/neolint/commit/e8c12398c2a357679886f86974410ae65feb4b63) |
| Default engine | AST |
| Compatibility engine | Legacy, selected explicitly |
| Differential tool | Compare |
| Release binaries | Linux x86_64 and Windows x86_64 |
| Minimum supported Rust | 1.75 |
| Locally enumerated tests | 960 Rust test cases and 20 Python tests |

The stable AST promotion is complete and included in v1.1.0. Follow-up issues #108–#111 are closed. Legacy retirement has not been part of this release.

## Sources of truth

- Shipped behavior: current main, tagged releases and merged pull requests.
- Diagnostic codes: [docs/diagnostics.md](https://github.com/mindwork64/neolint/blob/main/docs/diagnostics.md).
- CLI and configuration contracts: [docs/cli-reference.md](https://github.com/mindwork64/neolint/blob/main/docs/cli-reference.md) and [docs/configuration.md](https://github.com/mindwork64/neolint/blob/main/docs/configuration.md).
- User-facing docs: [repository docs/](https://github.com/mindwork64/neolint/tree/main/docs).
- Planned work: GitHub Issues and open PRs. Historical phase plans are not the current roadmap.

Update the relevant Wiki page whenever implementation behavior changes. This Wiki explains the implementation; it must not override tests or shipped source.

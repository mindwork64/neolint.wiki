# Neolint Wiki

Neolint is a deterministic, offline-by-default, CLI-only Rust linter for Linden Scripting Language (LSL). This Wiki is the technical documentation for maintainers: architecture, module internals, algorithms, diagnostics, testing, and CI/CD. User installation and usage documentation lives in the repository `README.md` and `docs/`.

## Repository

* Source: <https://github.com/mindwork64/neolint>
* Issues: <https://github.com/mindwork64/neolint/issues>
* Releases: <https://github.com/mindwork64/neolint/releases>

## Navigation

### Orientation

* [Overview](Overview)
* [Architecture](Architecture)
* [Repository structure](Repository-Structure)
* [Execution pipeline](Execution-Pipeline)

### Module reference

* [Main and CLI](Main-and-CLI)
* [Library API](Library-API)
* [Lexer](Lexer)
* [Parser](Parser)
* [Parser error recovery](Parser-Error-Recovery)
* [Semantic analyzer](Semantic-Analyzer)
* [Scope and type system](Scope-and-Type-System)
* [Control flow and SEM011](Control-Flow-SEM011)

### Diagnostics

* [Diagnostic reference](Diagnostic-Reference)
* [State and event rules](State-and-Event-Rules)
* [Diagnostic model](Diagnostic-Model)

### Metadata and engineering

* [Built-in metadata](Built-in-Metadata)
* [Testing strategy](Testing-Strategy)
* [Design decisions and limitations](Design-Decisions-and-Limitations)
* [Performance characteristics](Performance-Characteristics)
* [CI and GitHub Actions](CI-and-GitHub-Actions)
* [Release pipeline](Release-Pipeline)
* [Maintenance scripts](Maintenance-Scripts)

### User-facing references

* [Getting started and CLI](Getting-started-and-CLI-reference)
* [LSL support and diagnostics](LSL-support-and-diagnostics)
* [Release and installation](Release-and-installation)

## Sources of truth

* Shipped behavior: `main` and merged pull requests.
* Diagnostic behavior: `src/`, tests, and [Diagnostic reference](Diagnostic-Reference).
* Planned work: GitHub Issues only.
* User documentation: repository `README.md` and `docs/`.

## Current snapshot

* Repository main: `5fb262b2c936e9b2a70f17f26aa43fd3bf244e8a`
* Latest published release: `v1.0.0`
* [PR #75](https://github.com/mindwork64/neolint/pull/75) merged the Rust internals documentation, technical Wiki and hardened CI/release workflow.
* [PR #77](https://github.com/mindwork64/neolint/pull/77) merged SEM023 discarded-comparison lint support at `5fb262b2c936e9b2a70f17f26aa43fd3bf244e8a`; post-merge [CI run #326](https://github.com/mindwork64/neolint/actions/runs/44943936746) passed.
* Main validation: 350 Rust tests and 9 Python tests pass.

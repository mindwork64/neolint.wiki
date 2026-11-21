# Neolint Wiki

> This is the navigation page for the Neolint Wiki. Page content is also maintained in the separate Git repository `mindwork64/neolint.wiki`.

## Project

Neolint is a deterministic, offline-by-default, CLI-only Rust linter for Linden Scripting Language (LSL). It checks source syntax and applies conservative semantic and lint rules. It is not an official LSL compiler and does not claim that a clean lint result guarantees simulator/compiler acceptance.

Repository: [https://github.com/mindwork64/neolint](https://github.com/mindwork64/neolint)

Task tracker: [GitHub Issues](https://github.com/mindwork64/neolint/issues)

## Product boundaries

* Command-line utility and Rust library core.
* No GUI, TUI, web frontend, hosted service, IDE UI or LSP in v1.0.
* No autofix requirement in v1.0.
* No full AST requirement; current analysis is token/scope/CFG based.
* Normal linting uses vendored metadata and does not require network access.
* Unknown simulator/environment extensions must be handled conservatively.

## Wiki pages

* [Architecture & design](Architecture-and-design) — lexer, parser, semantic pipeline, metadata provenance and design constraints.
* [Getting started & CLI reference](Getting-started-and-CLI-reference) — commands, inputs, output, configuration and exit codes.
* [LSL support & diagnostics](LSL-support-and-diagnostics) — supported language profile, limitations and SEM001–SEM022.
* [Release and installation](Release-and-installation) — supported targets, archives, checksums, download status and build-from-source.
* [Development & release workflow](Development-and-release-workflow) — required checks, PR rules, DeepSeek token efficiency and post-merge Wiki/GitHub synchronization.

## Current implementation snapshot — 2026-11-20

* main: `df76690a8d44f958cbf487ea501829c698682ddc`.
* PR #33 grammar inventory: merged.
* PR #34 SEM011 constant-integer evaluation: merged.
* PR #35 hexadecimal integer literals: merged at `8eb7fec0d4e98685290f02f9851d95d853aad213` on 2026-11-20 at 19:27:52 UTC; post-merge [CI run #267](https://github.com/mindwork64/neolint/actions/runs/44802362335) successful.
* [PR #36](https://github.com/mindwork64/neolint/pull/36) repository PR template and contribution guide: merged at `d343992ac3fdcf1891b7d5d6a3545163bc325f60`; post-merge [CI run #269](https://github.com/mindwork64/neolint/actions/runs/44809261301) successful.
* [PR #37](https://github.com/mindwork64/neolint/pull/37) symbol-resolution and expression-type coverage: merged at `2d4bb339e5919a0c6768e6fbcef960c86ec554f8`; post-merge [CI run #272](https://github.com/mindwork64/neolint/actions/runs/44816600704) successful.
* [PR #38](https://github.com/mindwork64/neolint/pull/38) SEM011 CFG hardening: merged at `6b007c01c2a27dc6d09f01e549f718dcd6049727`; post-merge [CI run #275](https://github.com/mindwork64/neolint/actions/runs/44821192996) successful.
* [PR #61](https://github.com/mindwork64/neolint/pull/61) licensed LSL regression corpus: merged at `12d34bbe47c6f2d17896203556561cf4a0285f76`; post-merge [CI run #282](https://github.com/mindwork64/neolint/actions/runs/44830379352) successful. See the [corpus report](https://github.com/mindwork64/neolint/blob/main/docs/corpus.md).
* [PR #63](https://github.com/mindwork64/neolint/pull/63) SEM020–SEM022 state/event topology rules: merged at `5d3f37b4b73e5b2c2466775d740c4b22e8e90ef2`; post-merge [CI run #288](https://github.com/mindwork64/neolint/actions/runs/44835799865) successful.
* [PR #64](https://github.com/mindwork64/neolint/pull/64) grammar edge-case verification and parser recovery: merged at `61b48c0033ad0c37521739f4d39b1621f4368958`; post-merge [CI run #293](https://github.com/mindwork64/neolint/actions/runs/44839015870) successful.
* [PR #65](https://github.com/mindwork64/neolint/pull/65) cross-platform release artifacts and complete user documentation: merged at `c339f7ae51c4000adcdca2aabd98affeee48381c`; post-merge [CI run #296](https://github.com/mindwork64/neolint/actions/runs/44855428057) successful.
* [PR #66](https://github.com/mindwork64/neolint/pull/66) Windows release-smoke exit-code hotfix: merged at `aa0b51648d8d210a9abef12b243219f83a63fe8c`; post-merge [CI run #298](https://github.com/mindwork64/neolint/actions/runs/44855866547) successful.
* [PR #68](https://github.com/mindwork64/neolint/pull/68) GitHub Actions Node 24 migration: merged at `fd750349f4116a17b799f2fb09959d8014fecf38`; post-merge [CI run #302](https://github.com/mindwork64/neolint/actions/runs/44859238429) successful. Actions now use checkout v7, upload-artifact v7 and download-artifact v8.
* [PR #71](https://github.com/mindwork64/neolint/pull/71) MIT OR Apache-2.0 dual licensing: merged at `1b508de5601b5f3d90897dfc82daae24b2d7ffa8`; post-merge [CI run #306](https://github.com/mindwork64/neolint/actions/runs/44861524917) successful.
* [PR #72](https://github.com/mindwork64/neolint/pull/72) v1.0.0 release preparation: merged at `e6901f9a934836e4210adb53c8207e88e309555e`; post-merge [CI run #309](https://github.com/mindwork64/neolint/actions/runs/44863789098) successful.
* [PR #73](https://github.com/mindwork64/neolint/pull/73) post-release v1.0.0 documentation: merged at `df76690a8d44f958cbf487ea501829c698682ddc`; post-merge [CI run #311](https://github.com/mindwork64/neolint/actions/runs/44864665052) successful.
* Implemented semantic rules on main: SEM001–SEM022.
* 334 Rust tests and 9 Python metadata/docs tests pass on main.
* CLI, JSON output, stdin, directory traversal, rule configuration and CI are implemented.
* **neolint v1.0.0 is published:** [GitHub Release](https://github.com/mindwork64/neolint/releases/tag/v1.0.0). Linux and Windows archives and SHA-256 checksum files are attached.
* Tag-triggered release workflow [run #13](https://github.com/mindwork64/neolint/actions/runs/44864402084) passed Linux, Windows, artifact validation and publishing on tag `v1.0.0` at `e6901f9a934836e4210adb53c8207e88e309555e`.
* Project source is dual-licensed under MIT OR Apache-2.0; see [LICENSE-MIT](https://github.com/mindwork64/neolint/blob/main/LICENSE-MIT) and [LICENSE-APACHE](https://github.com/mindwork64/neolint/blob/main/LICENSE-APACHE). Vendored Linden Research data retains its separate upstream MIT notice.

## Roadmap

1. Grammar edge cases and malformed-input recovery: completed in [PR #64](https://github.com/mindwork64/neolint/pull/64); Issues [#47](https://github.com/mindwork64/neolint/issues/47) and [#48](https://github.com/mindwork64/neolint/issues/48) are closed.
2. Semantic analysis and SEM001–SEM022: completed; parent [#43](https://github.com/mindwork64/neolint/issues/43) is closed.
3. Regression corpus: complete in PR #61.
4. MIT OR Apache-2.0 project license: completed in PR #71; [#54](https://github.com/mindwork64/neolint/issues/54) is closed.
5. Linux/Windows release artifacts: completed in PR #65/#66; [#55](https://github.com/mindwork64/neolint/issues/55) is closed.
6. User documentation and diagnostic catalog: completed in PR #65; [#56](https://github.com/mindwork64/neolint/issues/56) is closed.
7. Enforce PR acceptance and post-merge GitHub synchronization as part of the development workflow.
8. Final acceptance [#58](https://github.com/mindwork64/neolint/issues/58) is closed; neolint v1.0.0 was published with [#59](https://github.com/mindwork64/neolint/issues/59) closed.

## Sources of truth

* Shipped behavior: main branch and merged PRs.
* Planned work and blockers: GitHub Issues and milestones.
* Human-facing technical reference: GitHub Wiki and repository docs.
* A PR branch is not shipped behavior. Update documentation only after merge and successful CI.

## External references

* LSL Portal: [https://wiki.secondlife.com/wiki/LSL_Portal](https://wiki.secondlife.com/wiki/LSL_Portal)
* Official LSL Reference: [https://create.secondlife.com/script/lsl-reference/](https://create.secondlife.com/script/lsl-reference/)
* Canonical definitions: [https://github.com/secondlife/lsl-definitions](https://github.com/secondlife/lsl-definitions)

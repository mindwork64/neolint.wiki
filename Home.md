# Neolint Wiki

> This is the navigation page for the Neolint Wiki. Page content is also maintained in the separate Git repository `mindwork64/neolint.wiki`.

## Project

Neolint is a deterministic, offline-by-default, CLI-only Rust linter for Linden Scripting Language (LSL). It checks source syntax and applies conservative semantic and lint rules. It is not an official LSL compiler and does not claim that a clean lint result guarantees simulator/compiler acceptance.

Repository: [https://github.com/mindwork64/neolint](https://github.com/mindwork64/neolint)

Linear project: [https://linear.app/eqstream/project/lsl-linter-7d484d2e9c50](https://linear.app/eqstream/project/lsl-linter-7d484d2e9c50)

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
* [LSL support & diagnostics](LSL-support-and-diagnostics) — supported language profile, limitations and SEM001–SEM019.
* [Development & release workflow](Development-and-release-workflow) — required checks, PR rules, DeepSeek token efficiency and post-merge Wiki/Linear synchronization.

## Current implementation snapshot — 2026-11-20

* main: `12d34bbe47c6f2d17896203556561cf4a0285f76`.
* PR #33 grammar inventory: merged.
* PR #34 SEM011 constant-integer evaluation: merged.
* PR #35 hexadecimal integer literals: merged at `8eb7fec0d4e98685290f02f9851d95d853aad213` on 2026-11-20 at 19:27:52 UTC; post-merge [CI run #267](https://github.com/mindwork64/neolint/actions/runs/44802362335) successful.
* [PR #36](https://github.com/mindwork64/neolint/pull/36) repository PR template and contribution guide: merged at `d343992ac3fdcf1891b7d5d6a3545163bc325f60`; post-merge [CI run #269](https://github.com/mindwork64/neolint/actions/runs/44809261301) successful.
* [PR #37](https://github.com/mindwork64/neolint/pull/37) symbol-resolution and expression-type coverage: merged at `2d4bb339e5919a0c6768e6fbcef960c86ec554f8`; post-merge [CI run #272](https://github.com/mindwork64/neolint/actions/runs/44816600704) successful.
* [PR #38](https://github.com/mindwork64/neolint/pull/38) SEM011 CFG hardening: merged at `6b007c01c2a27dc6d09f01e549f718dcd6049727`; post-merge [CI run #275](https://github.com/mindwork64/neolint/actions/runs/44821192996) successful.
* [PR #61](https://github.com/mindwork64/neolint/pull/61) licensed LSL regression corpus: merged at `12d34bbe47c6f2d17896203556561cf4a0285f76`; post-merge [CI run #282](https://github.com/mindwork64/neolint/actions/runs/44830379352) successful. See the [corpus report](https://github.com/mindwork64/neolint/blob/main/docs/corpus.md).
* Implemented semantic rules on main: SEM001–SEM019.
* 283 Rust tests and 3 Python metadata tests pass on main.
* CLI, JSON output, stdin, directory traversal, rule configuration and CI are implemented.
* No GitHub Release or stable v1.0.0 has been published.
* Project source license selection is still pending.

## Roadmap

1. Complete remaining grammar edge-case and parser-recovery subtasks ([EQT-25](https://linear.app/eqstream/issue/EQT-25/document-lsl-grammar-and-language-inventory), subtasks [EQT-33](https://linear.app/eqstream/issue/EQT-33/verify-remaining-lsl-grammar-edge-cases-against-authoritative-sources)/[EQT-34](https://linear.app/eqstream/issue/EQT-34/expand-parser-negative-fixtures-and-malformed-input-recovery-coverage)).
2. Finish symbol/type/CFG semantic coverage and evidence-backed rules ([EQT-29](https://linear.app/eqstream/issue/EQT-29/add-semantic-analysis-and-initial-lint-rules), subtasks [EQT-35](https://linear.app/eqstream/issue/EQT-35/complete-symbol-resolution-coverage-and-extension-safe-boundaries)/[EQT-36](https://linear.app/eqstream/issue/EQT-36/complete-lsl-operator-and-expression-type-inference-matrix)/[EQT-37](https://linear.app/eqstream/issue/EQT-37/improve-sem011-cfg-coverage-and-expression-condition-analysis)/[EQT-39](https://linear.app/eqstream/issue/EQT-39/derive-and-implement-additional-high-value-lint-rules-from-corpus)).
3. Build a licensed real-world LSL regression corpus ([EQT-38](https://linear.app/eqstream/issue/EQT-38/build-a-licensed-real-world-lsl-regression-corpus)).
4. Select and apply the project's own license ([EQT-40](https://linear.app/eqstream/issue/EQT-40/choose-and-apply-the-neolint-project-license)).
5. Build Linux/Windows release artifacts ([EQT-41](https://linear.app/eqstream/issue/EQT-41/add-cross-platform-release-builds-and-downloadable-artifacts)).
6. Complete user docs and diagnostic catalog ([EQT-42](https://linear.app/eqstream/issue/EQT-42/complete-user-documentation-and-stable-diagnostic-reference)).
7. Enforce PR and post-merge documentation synchronization ([EQT-43](https://linear.app/eqstream/issue/EQT-43/establish-pr-acceptance-and-post-merge-wikilinear-synchronization)).
8. Perform final acceptance ([EQT-44](https://linear.app/eqstream/issue/EQT-44/run-final-product-acceptance-and-release-readiness-validation)), then publish v1.0.0 ([EQT-45](https://linear.app/eqstream/issue/EQT-45/publish-neolint-v100-github-release)).

## Sources of truth

* Shipped behavior: main branch and merged PRs.
* Planned work and blockers: Linear issues and project milestones.
* Human-facing technical reference: GitHub Wiki and repository docs.
* A PR branch is not shipped behavior. Update documentation only after merge and successful CI.

## External references

* LSL Portal: [https://wiki.secondlife.com/wiki/LSL_Portal](https://wiki.secondlife.com/wiki/LSL_Portal)
* Official LSL Reference: [https://create.secondlife.com/script/lsl-reference/](https://create.secondlife.com/script/lsl-reference/)
* Canonical definitions: [https://github.com/secondlife/lsl-definitions](https://github.com/secondlife/lsl-definitions)

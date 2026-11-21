# Testing strategy

## Layers

| Layer | Location | Purpose |
| --- | --- | --- |
| Unit | `src/*.rs::tests` | Lexer/parser/semantic/config/diagnostic invariants. |
| CLI integration | `tests/cli.rs` | Flags, exit codes, human/JSON, stdin, files, directories, config precedence. |
| Grammar inventory | `tests/grammar_inventory.rs` | Supported constructs and malformed/recovery cases. |
| Corpus | `corpus/`, `tests/corpus.rs` | Project-authored scripts + exact manifest diagnostics. |
| State/vector contexts | `tests/state_change_contexts.rs`, `tests/vector_literal_contexts.rs` | Focused ambiguous syntax. |
| Python metadata/docs | `scripts/test_*.py` | Metadata extraction and documentation consistency. |
| Release smoke | `scripts/release-smoke.*`, release workflow | Actual packaged binaries on native OS. |

## Commands

```sh
python3 -m unittest discover --start-directory scripts --pattern 'test_*.py'
cargo fmt --all -- --check
cargo clippy --all-targets --all-features -- -D warnings
cargo test --all-targets --all-features
RUSTDOCFLAGS="-D warnings" cargo doc --no-deps
git diff --check
```

## Corpus rules

Fixtures are original/project-authored. The manifest records category, provenance, license, syntax validity, expected diagnostics/exit, limitations, and purpose. Add a fixture only when it provides durable coverage beyond a focused unit test. Never add third-party scripts without provenance/license review.

## Release checks

Native Linux/Windows builds run release-binary smoke tests and artifact validation. Checksums and archive members are verified before publication.

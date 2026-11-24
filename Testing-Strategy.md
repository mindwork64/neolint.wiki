# Testing strategy

Neolint uses unit, integration, fixture, boundary, metadata and documentation tests.

## Test layers

- **Unit tests** cover lexer, parser, AST, semantic rules, source management and preprocessing behavior.
- **Integration tests** exercise the public pipeline and real CLI binary, including JSON and exit-code contracts.
- **Fixture tests** cover valid, invalid and simulator-specific source examples.
- **Boundary tests** validate limits at N and N+1 and verify bounded failure behavior.
- **Differential tests** compare AST and Legacy behavior for the common SEM001–SEM023 contract.
- **Metadata tests** validate built-in and deprecated-function data.
- **Documentation tests** check diagnostic-code coverage and repository documentation contracts.

## Stable CI

CI runs formatting, Clippy, debug/release tests, Rustdoc, the Python maintenance tests, documentation contracts and Rust 1.75 MSRV tests. See [CI workflow](CI-and-GitHub-Actions).

## Important test invariants

- AST and Legacy must remain independent implementations.
- Compare uses the same prepared token stream for both engines.
- Prepared spans must resolve through their matching source map.
- Preprocessor diagnostics must retain original source coordinates.
- Resource caps must be tested at boundaries.
- Uncertain semantic facts must not create speculative diagnostics.

Test counts can change as tests are added. Avoid hard-coding a count as a permanent release contract; CI results and the current test tree are the authority.

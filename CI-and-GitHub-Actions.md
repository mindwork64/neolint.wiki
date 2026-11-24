# CI and GitHub Actions

The current stable CI definition is .github/workflows/ci.yml.

## Triggers

- Push to main.
- Pull requests targeting main.
- Manual workflow dispatch.

## Quality job

The job runs on ubuntu-latest and performs:

1. Python maintenance-script tests.
2. Documentation contract checks.
3. cargo fmt --all -- --check.
4. cargo clippy --all-targets --all-features -- -D warnings.
5. Debug all-target/all-feature tests.
6. Release all-target/all-feature tests.
7. Rustdoc with warnings denied.
8. Tests on the Rust 1.75.0 MSRV.
9. Pull-request whitespace validation.

The current workflow has a single quality job called “Format, lint and test”. Exact steps are defined in the [workflow source](https://github.com/mindwork64/neolint/blob/main/.github/workflows/ci.yml).

## Policy

The CI workflow validates the stable main branch and PRs targeting it. Do not assume a successful local test replaces the required GitHub checks. Release automation is separate; see [Release pipeline](Release-Pipeline).

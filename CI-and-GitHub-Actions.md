# CI and GitHub Actions

GitHub Actions is the only CI/CD platform. There are exactly two workflows.

## Daily CI — `.github/workflows/ci.yml`

Triggers:

* `push` to `main`
* `pull_request`
* `workflow_dispatch`

Concurrency: `ci-${workflow}-${ref}` with `cancel-in-progress: true`; new commits cancel stale runs for the same branch/PR.

Permissions: `contents: read` at workflow level.

Single job `Format, lint and test` on `ubuntu-latest` runs, in order:

1. Python tests (`scripts/test_*.py`).
2. `cargo fmt --all -- --check`.
3. `cargo clippy --all-targets --all-features -- -D warnings`.
4. `cargo test --all-targets --all-features`.
5. `RUSTDOCFLAGS="-D warnings" cargo doc --no-deps`.
6. PR-only whitespace check against the fetched base branch (`git diff --check origin/$base...HEAD`).

The job name is the required status check in the active main ruleset **Protect main — require CI**. Do not rename it without updating branch protection.

## Release artifacts — `.github/workflows/release.yml`

Triggers:

* `push` of tags matching `v*` — builds and validates only, never publishes.
* `workflow_dispatch` with boolean input `publish` (default `false`) — builds/validates; publishing is allowed only when explicitly `true`.

Concurrency: `release-${ref}`, `cancel-in-progress: false`; an in-flight release is never cancelled by a newer run.

Jobs:

* `build` (matrix: Linux x86_64 on Ubuntu, Windows x86_64 MSVC on Windows): release build, native smoke, package archive, SHA-256, upload artifacts. `contents: read`.
* `validate-artifacts` (Ubuntu): runs after `build` on every trigger; downloads both artifacts with `download-artifact@v8`, checks tag/version for tag refs, verifies both `.sha256` files, archive members (`neolint`, `neolint.exe`), and required names. `contents: read`.
* `publish` (Ubuntu): only for `workflow_dispatch` with `publish=true`; `needs: [build, validate-artifacts]`, `contents: write`. It rejects non-tag refs, validates tag == `v` + Cargo version, re-checks assets, refuses to overwrite an existing GitHub Release, then calls `gh release create` with `GITHUB_TOKEN`.

Publication therefore cannot skip validation. No GitHub Environment with required reviewers is configured; the explicit boolean input and tag/version checks are the actual gate.

## Branch protection

The active ruleset **Protect main — require CI** enforces pull requests, strict required status checks (`Format, lint and test`), no deletion, no non-fast-forward updates. There is no required approving-review count configured. CI job names must remain stable.

## Manual operations

```sh
# Build/validate both native targets; never publishes
gh workflow run release.yml --ref main

# Publish only after an authorized release tag exists
gh workflow run release.yml --ref v1.0.0 -f publish=true
```

No personal tokens are stored in the workflow; the publish job uses the repository-scoped `GITHUB_TOKEN` with `contents: write`. Build/validate jobs remain read-only.

## Troubleshooting

* Required check missing: verify the CI job name still matches the ruleset.
* Artifact validation failure: inspect the job's archive list and checksum output; do not publish by bypassing it.
* Publish refused: confirm the ref is a `v*` tag, the tag matches `Cargo.toml`, and no release already exists.
* Manual run on a branch with `publish=true` must fail at the tag check and must not create a release.

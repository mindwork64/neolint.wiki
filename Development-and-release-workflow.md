# Development and release workflow

The repository-side workflow is now in `main`: [.github/PULL_REQUEST_TEMPLATE.md](https://github.com/mindwork64/neolint/blob/main/.github/PULL_REQUEST_TEMPLATE.md) and [docs/contributing.md](https://github.com/mindwork64/neolint/blob/main/docs/contributing.md).

## Branch and PR rules

The default branch is main. Active ruleset "Protect main — require CI" enforces:

* Pull request before merge.
* Required status check: Format, lint and test.
* Strict required status checks.
* No branch deletion or non-fast-forward updates.
* No bypass actors.

Do not merge PRs without explicit project-owner approval.

## Required validation

Run from the repository root:

```sh
python3 -m unittest discover --start-directory scripts --pattern 'test_*.py'
cargo fmt --all -- --check
cargo clippy --all-targets --all-features -- -D warnings
cargo test --all-targets --all-features
git diff --check
```

The current GitHub Actions workflow runs the first four commands. `git diff --check` is a manual local/PR check unless CI is changed to include it.

## PR acceptance checklist

Before accepting a PR:

* Verify the diff, not just the author's summary.
* Check that tests cover positive and negative behavior.
* Verify authoritative language evidence for any grammar/type claim.
* Check compatibility with pinned metadata and offline operation.
* Check that documentation describes behavior accurately.
* Confirm CI status on the PR HEAD.
* Do not treat a branch-only change as shipped before merge.

## Post-merge synchronization procedure

This procedure is also documented in [docs/contributing.md](https://github.com/mindwork64/neolint/blob/main/docs/contributing.md).

1. Record the PR number, merge commit SHA and successful CI run.
2. Update the relevant GitHub Wiki pages to reflect the merged behavior only.
3. Update the affected GitHub Issue: state, acceptance criteria, PR/commit links and remaining work.
4. Update parent issues only after all required subtasks are complete.
5. Update project milestones/progress if the delivered scope changes.
6. If the PR changes architecture, constraints, diagnostics, CLI or release behavior, update the relevant Wiki page as well.
7. Never claim unrun tests or manual checks.

## DeepSeek prompt requirements

Every implementation prompt must contain a token-efficiency section. At minimum:

* Inspect only the relevant files and line ranges.
* Do not dump complete large files, especially src/semantic.rs.
* Reuse existing helpers, fixtures and tests.
* Avoid unrelated refactoring, duplicate analysis passes and unnecessary dependencies.
* Work in coherent, bounded changes.
* Run focused tests first; run the required full CI once after the change is stable.
* Do not paste complete logs; report command, pass/fail summary, and link to the run.
* Do not repeat repository background already stated in the prompt.
* Report exact changed files, test names/results, commit/PR link, and unresolved limitations.

## Release gates

The v1.0.0 release requires:

* Grammar and semantic-analysis parent tasks complete.
* Licensed real-world regression corpus in CI.
* [x] Project license selected and applied: MIT OR Apache-2.0.
* Supported platform release builds with smoke tests and SHA-256 checksums.
* User docs and complete diagnostic reference.
* Final acceptance report on an exact candidate commit.
* Product owner approval.

## v1.0 non-goals

No GUI/TUI/web UI, LSP/IDE, autofix, full AST, [crates.io](http://crates.io) publication or complete simulator-extension catalog is required unless separately approved.

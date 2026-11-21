# Design decisions and limitations

## Offline and deterministic

All language metadata is vendored. Normal analysis performs no network I/O. Path traversal is sorted and deduplicated. No timestamps or environment-dependent data affect diagnostics.

## Token-based, no full AST

The parser validates syntax and recovery directly on tokens. Semantic passes reconstruct scopes, type facts, state topology, and a bounded CFG where needed. This keeps the analyzer small and resilient but limits whole-program reasoning.

## Conservative semantics

The analyzer intentionally reports only provable issues. Unknown extension functions, unknown extension event bodies, unresolved types, and uncertain values are skipped. SEM012 is a warning because environments may provide symbols. Type inference is partial, not a full LSL type checker.

## Parser recovery

Recovery preserves later independent constructs when delimiter structure permits. It is heuristic for unbalanced outer braces and does not reconstruct missing syntax. Resource/progress guarantees prevent infinite loops; tests cover bounded stress and EOF.

## Language-boundary limits

* State changes inside user functions are not diagnosed.
* God-only built-ins are excluded from namespace collision checks.
* Comma-separated declarations and some historical initializer restrictions remain documented uncertainties.
* Parser/analyzer behavior is not a guarantee of modern simulator compatibility.

## Non-goals

No GUI, TUI, web UI, IDE/LSP, autofix, or full compiler implementation. A clean lint result does not guarantee official compiler acceptance.

## Release model

Release artifacts are built natively on Linux and Windows; publication is explicitly gated and validated. See [Release pipeline](Release-Pipeline).

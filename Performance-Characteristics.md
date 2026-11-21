# Performance characteristics

The linter is designed for small-to-medium scripts and deterministic corpus runs. It is not a high-throughput compiler service.

## Complexity

* Lexer: linear in source bytes.
* Parser: recursive descent, generally linear in tokens for well-formed input; bounded recovery prevent loops.
* Scope construction: linear token scan plus scope-map updates.
* Semantic passes: repeated linear scans, with bounded local expression inference.
* SEM011: bounded CFG (16,384 body tokens, 4,096 nodes, 8,192 edges, 128 depth) per function.
* Constant evaluation: 128 tokens / 64 nested levels.

## Practical smoke

On the release Linux binary, large corpus fixtures complete in ≈0.00s at ~3 MB RSS; the full 29-file corpus completes in ≈0.00s at ~3.5 MB RSS in the local validation environment. These are smoke observations, not benchmark guarantees.

## Constraints

Malformed or very large functions may skip SEM011 rather than exhaust resources. No cache is shared between files; directory runs process each file independently, which keeps behavior deterministic and simple.

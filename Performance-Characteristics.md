# Performance characteristics

Performance numbers are observations from reproducible workloads, not universal guarantees.

## IDE-like save-and-lint experiment

A 1,234-line Firestorm script was edited, atomically saved, then linted with a fresh CLI process. Ten measured runs per engine followed warm-up runs. Median end-to-end save plus lint time on the Ryzen 5 2600X Linux host:

| Engine | Median |
| --- | ---: |
| Legacy | 9.328 ms |
| AST | 9.916 ms |
| Compare | 10.944 ms |

AST was about 6.3% slower than Legacy in this particular single-file cycle. This is a fresh-process CLI measurement, not incremental parsing or a long-running editor session.

## Corpus result

A smaller corpus batch showed a larger difference between engines. Batch startup, per-file preparation and analyzer work make that result unsuitable as a direct proxy for a developer editing one file.

## Interpretation

- AST is the architectural default; the measured single-file difference was small on the tested host.
- Compare intentionally performs more work because it runs both engines.
- Timing is not a CI gate.
- These results do not establish performance on other operating systems, hardware or project sizes.

The benchmark method and synthetic workloads are described in [AST stabilization evidence](https://github.com/mindwork64/neolint/blob/main/docs/architecture/ast-stabilization.md).

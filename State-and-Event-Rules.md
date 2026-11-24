# State and event rules

State and event checks exist in both engines, but implementation ownership differs.

## Shared diagnostic contract

The canonical rule catalog is [Diagnostic reference](Diagnostic-Reference). Important rules include duplicate canonical event handlers (SEM020), state namespace collisions (SEM021), and undefined state-change targets (SEM022).

## Engine implementation

- Legacy performs the historical token-based checks in its semantic pipeline.
- AST performs independent checks over typed state and event nodes.
- Compare checks common semantic findings SEM001–SEM023 and reports unmatched fingerprints; it does not merge the two implementations.

Unknown extension event names and APIs are treated conservatively. Canonical event metadata comes from the built-in/event metadata tables.

See [AST semantic analyzer](AST-Semantic-Analyzer), [Legacy semantic analyzer](Semantic-Analyzer) and [Built-in metadata](Built-in-Metadata).

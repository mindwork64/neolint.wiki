# Control flow and SEM011

`SEM011` reports value-returning functions that may reach the end without an explicit return. It uses a token-derived CFG, not an AST.

## Representation

`ControlFlowGraph` stores node successor lists, labels, pending jumps, and edge count. `FlowFragment` returns entry/exit node sets for a parsed statement. Forward/backward jumps are connected after labels are known.

## Modeling

The builder handles sequential blocks, `if/else`, `for`, `while`, `do-while`, terminal `return`, and labels/jumps. Unknown or malformed control-flow forms cause the function to be skipped rather than partially analyzed.

Condition evaluation returns `(can_be_true, can_be_false)`. Integer constants, canonical constants, arithmetic/comparison/logical operators, and 32-bit wrapping are supported. Calls, unresolved names, division/remainder by zero, invalid shifts, and over-limit expressions keep both outcomes.

## Limits

* body tokens: 16,384
* nodes: 4,096
* edges: 8,192
* CFG depth: 128
* constant expression: 128 tokens, 64 nested levels

Invalid jump diagnostics (`SEM009`/`SEM010`) suppress SEM011 for that function. SEM011 does not report general unreachable statements; its diagnostic is specifically missing return reachability.

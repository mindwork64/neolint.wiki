# LSL support and diagnostics

## Supported language model

The implementation recognizes the seven LSL value types:
integer, float, string, key, list, vector and rotation.

Supported top-level and runtime structures include:

* Global variable declarations and user-defined functions.
* default and named states.
* Event handlers.
* Blocks, empty statements, if/else, for, while, do-while, jump, return and state changes.
* Expressions, function calls, assignments, casts and supported literal forms.
* Lists, vectors and rotations.

The default state is mandatory and must be first and unique. Global declarations and user-defined functions must precede state declarations. Functions without a return value omit the return type; do not write void. A no-parameter function uses () rather than (void).

Detailed grammar, evidence categories and test matrix live in the [grammar document](https://github.com/mindwork64/neolint/blob/main/docs/lsl-grammar.md).

## Parser recovery

Malformed input produces deterministic syntax diagnostics without a full AST. Recovery tracks delimiter nesting at top level and inside states. A malformed event header/body is skipped through its balanced braces and resumes at the next event-like declaration or the containing state's closing brace; a malformed function body does not consume the following state. Nested parenthesized, list, vector/rotation and argument-expression failures propagate to the containing expression. Conditions, returns, and `for` initializer/increment lists synchronize at their clause or statement boundaries. A missing call close does not consume a following independent statement. EOF errors are reported once, avoiding closing-brace cascades.

Detailed recovery rules and tests are in the [grammar document](https://github.com/mindwork64/neolint/blob/main/docs/lsl-grammar.md#h1-parser-recovery-contract).

## Current semantic rules

| Rule | Meaning |
| -- | -- |
| SEM001 | Duplicate top-level variable/function declarations |
| SEM002 | Wrong argument count for a known built-in function |
| SEM003 | Incorrect parameter count/type for a known event handler |
| SEM004 | Provable argument type mismatch for a known built-in function |
| SEM005 | Wrong argument count for a known user-defined function |
| SEM006 | Provable argument type mismatch for a known user-defined function |
| SEM007 | Duplicate local declaration in the same lexical scope |
| SEM008 | Return-value presence and provable return-expression type compatibility |
| SEM009 | Duplicate jump labels within one function/event handler |
| SEM010 | Undefined or inaccessible jump targets |
| SEM011 | Value-returning functions that may reach the end without returning |
| SEM012 | Warning for unresolved variable references in ordinary contexts |
| SEM013 | Warning for calls to canonical deprecated LSL functions |
| SEM014 | Unsupported explicit cast when source/target types are known |
| SEM015 | Incompatible global/local initializer type |
| SEM016 | Incompatible plain assignment to a declared variable |
| SEM017 | Invalid arithmetic compound-assignment operand/result types |
| SEM018 | Invalid vector/rotation component writes |
| SEM019 | Invalid vector/rotation component reads |
| SEM020 | Duplicate canonical event handler within one state |
| SEM021 | Duplicate named state or confirmed state/global/function/built-in namespace collision |
| SEM022 | Undefined state-change target in a known event handler |

## Expression type inference

The binary-expression matrix is intentionally partial and conservative. Confirmed combinations include numeric promotion, string/list concatenation, vector dot/cross products, rotation composition, direction-sensitive vector/rotation operations, and scalar-vector multiplication in both operand orders. Unary minus is recognized for numeric, vector and rotation operands.

`rotation * vector` remains unresolved because the pinned compiler expression matrix does not define that combination. Unknown combinations stay unknown and are not assigned guessed types.

Sources: [LSL Vector](https://wiki.secondlife.com/wiki/Vector), [LSL Operators](https://wiki.secondlife.com/wiki/LSL_Operators), and the pinned [lscript_typecheck.cpp](https://github.com/Sei-Lisa/LSL-compiler/blob/62a75b11f084be6aa94cab4a5a57b39909c4dfa9/lscript_typecheck.cpp).

## SEM011 CFG limits

SEM011 uses an iterative token-derived CFG and evaluates only provable constant integer conditions. Both `&&` and `||` operands are evaluated; no short-circuit simplification is applied. An identifier that resolves to a parameter, local, global, or nested variable is not treated as a canonical constant.

Per-function budgets are:

* 16,384 body tokens;
* 4,096 CFG nodes;
* 8,192 CFG edges;
* 128 recursive CFG levels.

Constant expressions are capped at 128 tokens and 64 nested levels. Exceeding any budget or encountering malformed control flow skips SEM011 for that function without analyzing a partial graph or emitting cascading diagnostics. Later functions continue to be analyzed.

## Conservative behavior

The analyzer reports only what it can prove using the current model.

* Unknown extension function calls and their arguments are excluded from SEM012 undefined-name warnings.
* Bodies of unknown extension event handlers are skipped by SEM012.
* Unresolved expression types are not guessed.
* Unknown SEM011 conditions allow both control-flow outcomes.
* Unsupported/malformed CFG constructs may cause SEM011 to skip that function.
* Deprecated function replacement hints are not presented unless an LSL-specific source verifies them.

## Known limitations

* The parser does not build a full AST.
* Identifier support is currently ASCII-only; non-ASCII outside comments/strings produces a lexical diagnostic.
* Semantic inference covers a verified subset of LSL type/operator combinations.
* Simulator-specific extensions are not a complete built-in catalog.
* SEM011 is bounded and conservative, not a general-purpose interpreter.
* A clean result is not equivalent to official compiler acceptance.

## Reporting a language gap

When a valid LSL example is rejected or a real error is missed:

1. Preserve the smallest reproducible source example.
2. Identify whether the issue is lexical, syntactic, symbol resolution, type inference or CFG.
3. Check behavior against official references; classify historical compiler evidence separately.
4. Add a focused positive/negative regression test.
5. Update language-support documentation and the relevant GitHub Issue.

## Hexadecimal integer literals — added in merged PR #35

Integer literals may be decimal or `0x`/`0X` hexadecimal. Values in `0..=0xFFFFFFFF` are interpreted as signed two's-complement (`0xFFFFFFFF` is `-1`, `0x80000000` is `i32::MIN`); leading zeros are allowed and `e`/`E` are hexadecimal digits. A bare `0x` without a following hex digit is not a hex literal. Values above `0xFFFFFFFF` remain syntactically valid integer tokens, but SEM011 treats them as unknown.

Merged at `8eb7fec0d4e98685290f02f9851d95d853aad213` (PR #35); post-merge CI run #267 passed.

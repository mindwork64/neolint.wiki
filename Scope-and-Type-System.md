# Scope and type system

Neolint currently has two independent semantic implementations.

## AST scope model

The AST engine builds its ScopeTree from typed declarations and lexical nesting. Scope lookup accounts for source position, declaration order and shadowing. A per-scope name index accelerates lookup while preserving the reference linear-resolution semantics, covered by equivalence tests.

The AST type/fact layer collects user function signatures and expression information used by call checks, initializer/assignment rules, component access, unresolved names and other semantic passes.

## Legacy scope model

The Legacy engine retains its historical token-based scope representation. It is not a wrapper around AST and does not consume AST scopes.

## Shared policy

Both implementations are conservative:
- Unknown extension APIs are not assigned guessed signatures.
- Unresolved expressions are skipped when a rule cannot prove a type.
- Lexical shadowing and declaration ordering are respected.
- Resource limits bound analysis.

For AST internals, see src/ast_semantic/scopes.rs and src/ast_semantic/types.rs. For the Legacy implementation, see src/semantic.rs and its helper modules.

See [AST semantic analyzer](AST-Semantic-Analyzer), [Legacy semantic analyzer](Semantic-Analyzer) and [Diagnostic reference](Diagnostic-Reference).

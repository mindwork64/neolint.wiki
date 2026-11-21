# Scope and type system

## Scope model

`ScopeModel` assigns every token an innermost lexical scope. Scopes have parent links and variable maps from name to declaration bindings. Function/event parameters, globals, locals, and nested blocks are registered during construction. Shadowing is legal in nested scopes; duplicate names in one scope produce `SEM007` (or `SEM001` at top level).

`scope_at[index]` supports resolution and jump-target accessibility. A jump target is valid only in the same function/event and an enclosing lexical scope; jumping into a child block is rejected by `SEM010`.

## Type inference

`infer_expression_type` returns `Option<&str>`; `None` means "not provable". It handles:

* literals and canonical built-in constants;
* explicit casts and known function returns;
* declared variables and component reads;
* selected binary expressions using the verified operator/type matrix.

Implicit conversions are intentionally limited to `integer -> float` and `string -> key`. Unknown or unsupported combinations stay unresolved and suppress dependent type diagnostics.

## Component types

Vector `.x/.y/.z` and rotation `.x/.y/.z/.s` reads are `float`. Invalid/unknown component access is handled by SEM018/SEM019; writes and reads are distinct responsibilities.

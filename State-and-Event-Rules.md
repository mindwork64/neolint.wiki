# State and event rules

`SEM020`–`SEM022` are implemented by a bounded state topology pass in `src/semantic.rs`.

## SEM020 — duplicate event handler

A canonical event name from `definitions().events` may appear only once in a state body. Unknown extension event names are ignored. SEM003 remains independent for signature errors.

Tests: `reports_duplicate_known_event_handlers_in_a_state`, timer/duplicate and unknown-extension cases in `src/semantic.rs::tests`.

## SEM021 — state namespace

Reports duplicate named states and collisions with global variables, user functions, and canonical built-ins. Pinned compiler evidence shows states/globals/functions share the global scope. God-only built-ins (`llGodLikeRezObject`, `llSetInventoryPermMask`, `llSetObjectPermMask`) are excluded because availability is restricted. Duplicate `default` remains `PAR014`.

Tests: duplicate named state, global/function/built-in collision, god-only exclusion, `state_namespace.lsl`.

## SEM022 — undefined state target

Only known canonical event-handler bodies are scanned. `state default` and declared named states are valid. User-function state changes, unknown extension event bodies, malformed syntax, and unrelated identifiers are skipped. This avoids turning the documented function-state-change ambiguity into a false diagnostic.

Tests: missing/declared/default targets, later/earlier declarations, current-state target, malformed syntax, function/unknown-event exclusions, corpus `undefined_state.lsl`.

## Known limitation

No rule validates state changes inside user-defined functions. The historical `if` workaround and modern compiler behavior are not established enough for a safe diagnostic.

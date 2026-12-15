# T077: Produce bounded model-checking artifacts

| Field | Value |
|---|---|
| Milestone | `M07` |
| Priority | `P1` |
| Depends on | T075, T076 |
| Blocks | none |
| Owner | `wolio-assurance` model-checking service |
| Acceptance families | `ASSURANCE` |
| Bounded areas | finite state/actor/transaction model extraction and replay |
| Report | `.execution/reports/T077.md` |

## Objective and boundaries

Generate finite bounded models from CheckedWolioIr for state transitions, actor
messages, and transaction outcomes. Emit replayable traces with explicit bounds,
fairness assumptions, environment model, and explored state set. A bounded result
is `model_checked` only within those declarations and is never universal proof.

## Acceptance and evidence

Fixtures cover counterexample discovery, complete finite exploration, bound
exhaustion, actor restart, transaction ambiguity, and unsupported external models.
Evidence binds model, bounds, solver, IR snapshot, and oracle. Missing or
incomplete exploration is `unknown`/`not_run`, never pass.

## Prerequisites and verification

T075/T076, pinned solver, finite model semantics, and independent oracle are
required. Runtime/database guarantees remain outside this task.

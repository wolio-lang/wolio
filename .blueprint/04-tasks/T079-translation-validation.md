# T079: Validate each lowering artifact against CheckedWolioIr

| Field | Value |
|---|---|
| Milestone | `M07` |
| Priority | `P1` |
| Depends on | T050, T053, T076 |
| Blocks | none |
| Owner | `wolio-assurance` with `wolio-codegen` |
| Acceptance families | `ASSURANCE`, `NATIVE` |
| Bounded areas | source/IR-to-target relation and independent validator |
| Report | `.execution/reports/T079.md` |

## Objective and boundaries

Validate the exact relation between a CheckedWolioIr snapshot and each target
lowering artifact. The relation must account for values, errors, effects,
capabilities, observable order, resource/transaction boundaries, and target
assumptions. Unsupported operations are rejected; no meaning-changing fallback is
allowed. This is per-artifact validation, not a verified-compiler claim.

## Acceptance and evidence

Fixtures detect changed arithmetic, dropped errors/effects, reordered observables,
weakened capability checks, stale IR, and target mismatch. Evidence binds source,
IR, target artifact, validator, target capability declaration, and toolchain.
Missing assumptions or validator failure yields `unknown`/`failed`.

## Prerequisites and verification

T050/T053 outputs, T076 verifier boundary, pinned target/toolchain, and explicit
backend semantics are required. Runtime and external adapter behavior remain
separate evidence scopes.

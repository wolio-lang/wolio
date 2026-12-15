# T075: Admit canonical checked IR and assurance artifacts

| Field | Value |
|---|---|
| Milestone | `M07` |
| Priority | `P1` |
| Depends on | T023, T036, T050 |
| Blocks | T076, T077, T078 |
| Owner | `wolio-assurance` with `wolio-semantic` and `wolio-diagnostics` |
| Acceptance families | `ASSURANCE` |
| Bounded areas | checked IR, obligation graph, canonical artifact codec |
| Report | `.execution/reports/T075.md` |

## Objective and boundaries

Produce deterministic `CheckedWolioIr` from the typed semantic and obligation
graphs, preserving observable values, errors, effects, capabilities, resources,
transactions, actors, and external-boundary references. Admit only versioned
assurance envelopes bound to exact source/semantic/IR/policy/oracle snapshots.
T075 validates structure and bindings; it does not verify proofs, choose policy,
self-certify, lower unsupported targets, or replace runtime/adapter enforcers.

## Diagnostics, evidence, and acceptance

Reject missing bindings, unknown methods, unresolved obligations, unsupported
operations, hash cycles, and non-canonical encodings with structured assurance
responses. Positive fixtures round-trip canonical IR and envelope digests;
negative fixtures mutate source, policy, target, adapter, schema, or solver and
must invalidate the dependent artifact. Evidence records producer, method, TCB,
inputs, status and limitations. Missing prerequisites are `not_run`/`blocked`.

## Prerequisites and verification

Accepted revision-3.0 baseline, T023/T036/T050 outputs, canonical schema version,
and deterministic codec are required. Run common Rust gates when implemented;
this contract itself does not assert implementation evidence.

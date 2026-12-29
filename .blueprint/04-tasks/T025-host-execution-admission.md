# T025: Implement host admission and isolated execution before generated run

| Field | Value |
|---|---|
| Milestone | `M02` |
| Priority | `P0` |
| Depends on | T023 |
| Blocks | T024 |
| Acceptance families | EXECUTION |
| Bounded areas | crates/wolio-runtime (host admission), crates/wolio-diagnostics (receipt data), crates/wolio-cli |
| Execution status | `.execution/task-status.md` (sole source; no status asserted here) |
| Report | `.execution/reports/T025.md` |

## Objective and lineage

Implement host admission and isolated execution before generated run. New revision-3.0 candidate work, split from unallocated PREP-0017–0022
proposals; no former ID is replaced, recycled or renumbered. Owner baseline
acceptance remains required before implementation.

## Authority

[EXECUTION_TRUST_V1](../03-implementation/EXECUTION_TRUST_V1.md); [INTERFACE_CONTRACTS](../02-specifications/INTERFACE_CONTRACTS.md); [EVIDENCE_MODEL](../02-specifications/verification/EVIDENCE_MODEL.md).
Crate boundaries: [IMPLEMENTATION_SPECIFICATION_V1](../03-implementation/IMPLEMENTATION_SPECIFICATION_V1.md).

## Self-contained scope and boundaries

Use the existing runtime dependency DAG; no verify/agent/LLVM dependency. Read operator-provisioned protected execution envelope and installed executable/config identity. Implement console-only Linux process isolation, immutable inputs, no ambient network/files/credentials, positive quotas, trusted collector channel and bounded cleanup. Export admission and invocation receipts for later T032 aggregation. Reject unsupported isolation before starting a guest. Do not expose arbitrary host commands, production effects or business adoption.

## Diagnostics and compatibility

WOLIO-FEATURE-001 for unsupported target; configuration rejection for invalid envelope; not_run for unavailable host prerequisite. T024 retains WOLIO-RUNTIME-001. New assurance diagnostics are introduced only by T035/T036.
Language 1/2/3 semantics, source snapshots, API contract_hash, Context Spine 2,
runtime ABI and persisted-data schema retain independent compatibility. New
assurance input 1, command/diagnostic 2, evidence 2 and protocol/mutation 4 must be
negotiated by the relevant consumer; no silent legacy downgrade. Later language
or external runtime features are not provided by this task.

## Acceptance and evidence

Launch console program only in the allowed envelope; reject ambient filesystem/network/credential access, swapped executable and writable trusted collector; record quota termination, timeout/cancel/crash cleanup and deny absent host controls. Guest stdout cannot publish pass. No dependency on a test result before the test starts.
Record actual commands, positive/negative fixture inputs, protected producer and
input digests, result and limitation. Missing tool/host/runtime remains blocked or
not_run, never simulated pass. Static/host fixture tests are not production
payment, backend parity or deployment evidence.

## Verification and readiness

Run common fmt/clippy/workspace-test gates from
[EXECUTION_CONTRACTS](EXECUTION_CONTRACTS.md), plus the acceptance fixtures above
under the real supported host/service. Documentation checks do not execute them.
Dependencies: T023. External prerequisite: accepted candidate baseline and the
operator-provisioned trust/host controls relevant to scope. Report unrun checks
honestly; no automatic commit or push.

## Session 11 implementation handoff

Allowed runtime dependencies are wolio-ast/wolio-semantic/wolio-diagnostics;
shared receipt DTOs remain in diagnostics, CLI composes the service. Inputs are
the provisioned envelope, installed artifact/config closure and invocation scope;
outputs are admission/invocation/cleanup receipts, not evidence aggregates.
T032 later consumes those receipts. Test launch/quota/crash/collector-isolation
fixtures before T024 using a controlled host fixture executable; no Wolio
interpreter or T309 container dependency. Unsupported host controls deny before
spawn. A10-09/A11-12 require actual isolation and cleanup, never a mock pass.

## Revision 3.0 Session 5A disposition

This contract is adopted as the live M02 host-admission owner and is recorded
as `PLANNED` in `.execution/task-status.md`; the status does not mean READY.
T025 owns admission, isolation, invocation and cleanup receipts only. T024
consumes the admission decision before interpretation; T032 consumes receipts
as provenance. T025 does not own business adoption, assurance-input validation,
evidence aggregation, proof verification, or production effects. Its acceptance
requires the provisioned host/principal controls named above; unavailable
controls produce `blocked`/`not_run`, never a simulated pass.

## Revision 3.0 Session 7 industrial runtime boundary handoff (`ADR-020` / `ADR-021`)

- **Prior boundary:** Pre-effect host admission, console-stage Linux process isolation, positive quotas, trusted collector channel, and bounded teardown receipts before `T024`.
- **New boundary:** Retains `M02` console-stage admission ownership and anchors Plane 2 (`Runtime & Host Execution Boundary`) in `INDUSTRIAL_RUNTIME_AND_EXTERNAL_BOUNDARY`: enforces opened-root directory FD confinement against `..`/symlink/hardlink/mount escapes, default-deny network namespaces (blocking loopback/metadata/DNS/redirect), scrubbed environment/FD/credential inheritance, parent-inclusive positive CPU/wall/memory/disk/FD/output quotas (including MCTS repair branches), and `finally` process-tree teardown backed by a durable run inventory and crash recovery janitor where cleanup error is strictly `fail` and ambiguous cleanup is `unknown` (never `pass`).
- **Owner:** `T025` (`crates/wolio-runtime`, `crates/wolio-diagnostics`, `crates/wolio-cli`) for host admission, isolation, quota enforcement, and teardown/janitor receipts.
- **Excluded owner:** Does not own Stage 2 container orchestration (`T309`), resource/transaction semantics (`T310`/`T311`), WASI component execution (`T318`), actor scheduling (`T320`), evidence aggregation (`T032`), or business authority (`T046`).
- **Dependency:** Depends on `T023`; blocks `T024` (unchanged).
- **Diagnostic/response:** Retains `WOLIO-FEATURE-001` for unsupported target, configuration exit `2` for invalid envelope/missing quota, `fail` on cleanup error, `unknown` on ambiguous cleanup, and `not_run`/`blocked` on unavailable host controls.
- **Evidence:** Immutable admission, quota, invocation, and teardown/janitor receipts via trusted collector DTOs (`crates/wolio-diagnostics`) consumed by `T032`.
- **Acceptance impact:** Adds `S7-09`, `S7-10`, and `S7-13` host credential-scrubbing, opened-root confinement, parent-inclusive quota, and cleanup-failure/ambiguity non-pass checks to `EXECUTION` (`A10-09`).
- **Prerequisites:** Accepted revision-3.0 baseline, `T023`, and operator-provisioned Linux namespace/cgroup/principal controls.
- **Compatibility rule:** Language 1/2/3, schema-2 evidence fields, runtime ABI, and `crates/wolio-runtime` crate DAG remain unchanged. Authority: [ADR-020](../01-architecture/decisions/ADR-020-task-amendment-and-session-reconciliation.md), [ADR-021](../01-architecture/decisions/ADR-021-industrial-runtime-financial-external-boundary.md), [INDUSTRIAL_RUNTIME_AND_EXTERNAL_BOUNDARY](../03-implementation/INDUSTRIAL_RUNTIME_AND_EXTERNAL_BOUNDARY.md).

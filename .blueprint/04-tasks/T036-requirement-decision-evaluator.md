# T036: Evaluate requirement roots decisions composition and required coverage

| Field | Value |
|---|---|
| Milestone | `M03` |
| Priority | `P0` |
| Depends on | T035 |
| Blocks | T032, T046 |
| Acceptance families | ASSURANCE |
| Bounded areas | crates/wolio-semantic (graph/contracts services), crates/wolio-diagnostics, crates/wolio-cli |
| Execution status | `.execution/task-status.md` (sole source; no status asserted here) |
| Report | `.execution/reports/T036.md` |

## Objective and lineage

Evaluate requirement roots decisions composition and required coverage. New revision-3.0 candidate work, split from unallocated PREP-0017–0022
proposals; no former ID is replaced, recycled or renumbered. Owner baseline
acceptance remains required before implementation.

## Authority

[CONTRACT_DESIGN](../02-specifications/CONTRACT_DESIGN.md); [SEMANTIC_MODEL](../02-specifications/SEMANTIC_MODEL.md); [ASSURANCE_INPUTS_V1](../02-specifications/ASSURANCE_INPUTS_V1.md); [DIAGNOSTIC_SPEC](../02-specifications/verification/DIAGNOSTIC_SPEC.md); [EVIDENCE_MODEL](../02-specifications/verification/EVIDENCE_MODEL.md).
Crate boundaries: [IMPLEMENTATION_SPECIFICATION_V1](../03-implementation/IMPLEMENTATION_SPECIFICATION_V1.md).

## Self-contained scope and boundaries

Extend the one T023 graph with requirement/decision/logical-root identity and edges owned by SEMANTIC_MODEL. Compute all policy/export/adapter/actor roots including missing expected implementations; deterministic bounded three-valued applicability and conjunction composition. Resolve authorized choices/defaults and derive required enforcer/method/stage/gates without executing arbitrary descriptors or writing evidence results. Preserve protected requirements after code/pack deletion and require explicit retirement. Produce typed assessment/required-set refs for T032 and schema-2 CLI consumers. T032 alone owns evidence aggregation; this task does not emit final business pass.

## Diagnostics and compatibility

Own WOLIO-ASSURANCE-001 incomplete assessment and WOLIO-ASSURANCE-002 proven invalid/conflict; consume T035 ASSURANCE-003. LINT-005 and warning ANALYZER-005 retain semantics. Identity hashes do not establish authority.
Language 1/2/3 semantics, source snapshots, API contract_hash, Context Spine 2,
runtime ABI and persisted-data schema retain independent compatibility. New
assurance input 1, command/diagnostic 2, evidence 2 and protocol/mutation 4 must be
negotiated by the relevant consumer; no silent legacy downgrade. Later language
or external runtime features are not provided by this task.

## Acceptance and evidence

Hello World no domain question; exported/pure library without main; owner limit survives deleted symbol/effect/attachment; unresolved/default/invalid/expired/revoked/conflicting decisions; exact diamond dedupe, load-order invariance, unknown facts and deterministic budget exhaustion. Provider role without path coverage is unknown; proven bypass fails its check. Optional clauses remain fuzz-only and no unsafe-to-default choice is fabricated.
Record actual commands, positive/negative fixture inputs, protected producer and
input digests, result and limitation. Missing tool/host/runtime remains blocked or
not_run, never simulated pass. Static/host fixture tests are not production
payment, backend parity or deployment evidence.

## Verification and readiness

Run common fmt/clippy/workspace-test gates from
[EXECUTION_CONTRACTS](EXECUTION_CONTRACTS.md), plus the acceptance fixtures above
under the real supported host/service. Documentation checks do not execute them.
Dependencies: T035. External prerequisite: accepted candidate baseline and the
operator-provisioned trust/host controls relevant to scope. Report unrun checks
honestly; no automatic commit or push.

## Session 11 implementation handoff

Use semantic's existing parser/AST/diagnostics dependencies and T023 graph storage.
Input is T035 validated closure, protected authority facts and source/target roots;
output is assessment/required-set identity with applicability/reasons, decision
validity, enforcer/method/stage/gate requirements. T032 writes actual evidence
results. Actors/adapter roots are typed extension points, not V3 execution here.
T046 is not needed: test with authentic provisioned event fixtures, then let it
consume this evaluator. A10-01/02/04/05 and A11-02–06 cover disappearance,
unknown/default/conflict, no-main roots and overblocking without future runtime.

## Revision 3.0 Session 5A disposition

This contract is adopted as the live M03 requirement/decision evaluator and is
recorded as `PLANNED`; it is not READY until T035, the accepted baseline and
protected input prerequisites are satisfied. T036 owns deterministic required
set derivation and applicability/decision reasons. T032 owns resulting evidence
aggregation; T046 owns authenticated adoption; T036 cannot self-approve either.
Every retained root must carry an identity, revision, enforcer, method, stage,
and gate requirement, including when its source implementation is deleted or
replaced. T075 may consume these semantic/obligation outputs for assurance
admission but does not change T036's evaluator semantics.

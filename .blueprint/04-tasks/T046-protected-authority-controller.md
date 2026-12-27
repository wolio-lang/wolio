# T046: Implement protected adoption delegation and review controller

| Field | Value |
|---|---|
| Milestone | `M04` |
| Priority | `P0` |
| Depends on | T041, T036 |
| Blocks | T042, T047 |
| Acceptance families | AUTHORITY |
| Bounded areas | crates/wolio-agent (controller service), crates/wolio-diagnostics (event DTO) |
| Execution status | `.execution/task-status.md` (sole source; no status asserted here) |
| Report | `.execution/reports/T046.md` |

## Objective and lineage

Implement protected adoption delegation and review controller. New revision-3.0 candidate work, split from unallocated PREP-0017–0022
proposals; no former ID is replaced, recycled or renumbered. Owner baseline
acceptance remains required before implementation.

## Authority

[APPROVAL_MATRIX_V1](../02-specifications/protocol/APPROVAL_MATRIX_V1.md); [LOCAL_PROTOCOL_V1](../02-specifications/protocol/LOCAL_PROTOCOL_V1.md); [ASSURANCE_PROTOCOL_V4](../02-specifications/protocol/ASSURANCE_PROTOCOL_V4.md); [EXECUTION_TRUST_V1](../03-implementation/EXECUTION_TRUST_V1.md).
Crate boundaries: [IMPLEMENTATION_SPECIFICATION_V1](../03-implementation/IMPLEMENTATION_SPECIFICATION_V1.md).

## Self-contained scope and boundaries

Use the existing agent dependencies on parser/semantic/verify/diagnostics; no reverse dependency from runtime or semantic. Implement separate generator-proposal and authenticated human/delegated endpoints, protected policy/root/claim/oracle/review/approval state, role/key mapping, current epoch/freshness and typed signed events. Never expose self-approval, arbitrary command or arbitrary signing. Adopt exact unambiguous business interpretation within authority; ambiguous answer stays unresolved. CAS predecessor plus workspace snapshot with write-ahead paired policy/manifest activation, recovery and no overwrite of user edits. Protect review disposition and token reservation/consumption; T042 classifies tiers and T043 publishes source using this service. Bootstrap host/principal separation remains an external readiness prerequisite, not a pretend task completion.

## Diagnostics and compatibility

WOLIO-SCOPE-001 for invalid approval/scope; STALE-001 for binding/CAS mismatch; ANALYZER-001 for proven bypass; ASSURANCE-001/002 for unresolved/proven denied business authority. Approval maximum 24h/single-use is not a universal business decision TTL.
Language 1/2/3 semantics, source snapshots, API contract_hash, Context Spine 2,
runtime ABI and persisted-data schema retain independent compatibility. New
assurance input 1, command/diagnostic 2, evidence 2 and protocol/mutation 4 must be
negotiated by the relevant consumer; no silent legacy downgrade. Later language
or external runtime features are not provided by this task.

## Acceptance and evidence

Generator cannot write protected policy/oracle/harness/disposition; valid delegation reuses exact default without re-prompt; wrong tenant/role/epoch/expired/revoked answer denied; conflicting answers need supersession; crash at each pending activation recovers old or new consistent generation; ambiguous state denies gates. Reserved approval cannot publish another plan; key/clock rollback cannot restore revoked authority. Pending/rejected business-only `POST_REVIEW` disposition blocks release; no tier (`AUTO`, `POST_REVIEW`, or `HUMAN_REQUIRED`) requires or admits human source/diff/implementation code review (`ADR-015`).
Record actual commands, positive/negative fixture inputs, protected producer and
input digests, result and limitation. Missing tool/host/runtime remains blocked or
not_run, never simulated pass. Static/host fixture tests are not production
payment, backend parity or deployment evidence.

## Verification and readiness

Run common fmt/clippy/workspace-test gates from
[EXECUTION_CONTRACTS](EXECUTION_CONTRACTS.md), plus the acceptance fixtures above
under the real supported host/service. Documentation checks do not execute them.
Dependencies: T041, T036. External prerequisite: accepted candidate baseline and the
operator-provisioned trust/host controls relevant to scope. Report unrun checks
honestly; no automatic commit or push.

## Session 11 implementation handoff

Inputs are typed proposals/authenticated answers, provisioned role/key/epoch,
predecessor and bound snapshot/digests. Outputs are protected policy/manifest
activation, signed event/receipt and approval/review reservation state. Transport
primitives are T040; evaluator T036; T042 owns tier classification; T043 later
publishes source. Test activation crash recovery and review-state refusal through
this controller service, not future T044 finalize or T074 packaging. A10-07/11,
A11-02/04/11 require real principal separation; a temporary fixture directory with
the generator's write rights cannot certify the production trust boundary.

## Session 2 trust handoff and acceptance

Enforce ADR-015 and ASSURANCE_PROTOCOL_V4 protected answer lifecycle behind
existing answer_ref/authority_event Refs: exact interpretation/value and question,
requirement revision, full project/root/tenant/claim Scope, issuer/role/delegation,
issued/valid/expiry policy, revocation, predecessor and epoch. Null tenant grants
no wildcard; indefinite business lifetime requires explicit adopted permission,
not the mutation approval's 24h TTL. Business-only POST_REVIEW keeps existing
pending/accepted/rejected gate timing and prohibits self-disposition. S2-01/03/07/
09 cover tamper, deletion, wrong scope, expiry/revocation and accepted-but-failed
gates; implement no new portable event or proof schema.

Authority: [ADR-015](../01-architecture/decisions/ADR-015-business-authority-and-machine-trust.md),
[ASSURANCE_PROTOCOL_V4](../02-specifications/protocol/ASSURANCE_PROTOCOL_V4.md),
[APPROVAL_MATRIX](../02-specifications/protocol/APPROVAL_MATRIX_V1.md),
[ACCEPTANCE_MATRIX](../05-quality/ACCEPTANCE_MATRIX.md) S2 designs, not executed checks.
No task ID, dependency, milestone or live status change.

## Revision 3.0 Session 5A disposition

This contract is adopted as the live M04 protected-authority owner and is
recorded as `PLANNED`; it is not READY until T041/T036, baseline acceptance and
provisioned principal/key/epoch controls are available. T046 alone owns
authenticated adoption, delegation, revocation, protected policy/oracle state,
and review/approval reservations. T047 may present questions and receipts but
cannot adopt; T044 may consume the resulting state but cannot rewrite it. Agent,
compiler, Critic, evidence, and release producers remain excluded from protected
authority writes. Ambiguous or stale authority state denies the affected gate.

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

## Revision 3.0 Session 8 Plane-4 human interaction firewall and delegation enforcement (`ADR-020` / `ADR-022`)

- **Prior boundary:** Principal-separated protected authority controller owning policy adoption, delegation, revocation, role/key/epoch validation, single-use `<=24h` mutation-approval signing, and business-only `POST_REVIEW` disposition ledgers.
- **New boundary:** Enforces the protected controller half of `AGENT_WORKFLOW_AND_BUSINESS_INTERACTION` §§3–5 (`S8-01`, `S8-02`): mechanically rejects all five forbidden human-interaction payloads (**reading diffs**, **inspecting source**, **choosing code patches**, **approving/waiving failing tests**, and **judging whether code looks safe**—exposing zero failing-test override or unbound technical sign-off record kind); restricts authenticated `assurance.adopt`, `wolio.mutation-approval.v4`, `POST_REVIEW`, and delegation records strictly to the seven Plane-4 categories (**`policy`**, **`business intent`**, **`jurisdiction`** with `Scope.tenant: null` strictly tenant-neutral and never cross-tenant wildcard, **`risk appetite`**, **`supported capability`**, **`approval/deployment authority`**, and **`business ambiguity resolution`**); enforces exact unexpired/unrevoked `delegation` matching for `delegated_candidate` `safe_default` activation (forbidding defaults on `explicit_required`/`unsafe_to_default`) against a trusted authority freshness clock (`S7-11`); and binds `plan_hash`/`diff_hash`/`base_snapshot`/`input_digest`/`authority_epoch` internally while recording business consequences only.
- **Owner:** `T046` (`crates/wolio-agent` protected authority controller service, `crates/wolio-diagnostics` event DTOs).
- **Excluded owner:** Does not decode raw schema-1 closures (`T035`), evaluate `req_`/`obl_` graphs (`T036`), classify risk tiers (`T042`), publish source files (`T043`), format interactive agent dialogue (`T047`), aggregate technical evidence (`T032`), or grant external operator `G5` production deployment (`RELEASE_CRITERIA`).
- **Dependency:** Depends on `T041`, `T036`; blocks `T042`, `T047` (unchanged).
- **Diagnostic/response:** `WOLIO-ASSURANCE-003` / `WOLIO-ANALYZER-001` on forbidden code/diff/patch/waiver payloads; `WOLIO-ASSURANCE-001` (`authority_missing`, `decision_unresolved`) on deferred/ambiguous answers or uncertain clock freshness; `WOLIO-ASSURANCE-002` (`choice_invalid`, `authority_denied`, `authority_revoked`) on invalid/unauthorized/revoked events; `WOLIO-SCOPE-001` / `WOLIO-STALE-001` on scope or CAS/epoch mismatch.
- **Evidence:** Signed protected adoption, delegation, revocation, single-use `wolio.mutation-approval.v4`, and `POST_REVIEW` disposition event receipts with monotonic `authority_epoch` lineage.
- **Acceptance impact:** Adds `S8-03` (answer adoption & reuse), `S8-04` (exact delegation vs forbidden/conflicting defaults), `S8-05`–`S8-07` (rejection of diff/source/patch/test-waiver/code-safety authority requests), and `S8-08` (7-category Plane-4 binding with internal cryptographic hashes) to `AUTHORITY` (`A10-07`/`11`, `S2-01`/`03`/`07`/`09`, `S7-11`).
- **Prerequisites:** Accepted revision-3.0 baseline, `T041`, `T036`, and operator-provisioned principal separation, Ed25519 keys, and trusted freshness clock.
- **Compatibility rule:** Preserves closed schema-1 policy objects, profile-4 `Ref` bindings, `<=24h` single-use mutation approvals versus policy-governed business decision lifetimes, and crate DAG boundaries. Authority: [ADR-020](../01-architecture/decisions/ADR-020-task-amendment-and-session-reconciliation.md), [ADR-021](../01-architecture/decisions/ADR-021-industrial-runtime-financial-external-boundary.md), [ADR-022](../01-architecture/decisions/ADR-022-agent-protocol-and-business-only-interaction.md), [AGENT_WORKFLOW_AND_BUSINESS_INTERACTION](../02-specifications/protocol/AGENT_WORKFLOW_AND_BUSINESS_INTERACTION.md).

## Revision 3.0 Session 9 Plane-4 envelope bindings, external anchor survival, and authoritative `POST_REVIEW` gate (`ADR-020` / `ADR-023`)

- **Prior boundary:** Principal-separated protected authority controller (`P`) owning Plane-4 policy/provider adoption, exact delegation, revocation, `authority_epoch`, Ed25519 single-use `<=24h` `wolio.mutation-approval.v4`, and business-only `POST_REVIEW` ledgers under the 5-forbidden / 7-permitted human firewall.
- **New boundary:** Supplies the protected Plane-4 authority bindings for `wolio.evidence-envelope` (`schema_version: 3`, `policy: 1` and coordinated `policy: 2`) and all five industrial gates in `EVIDENCE_AND_RELEASE_ACCEPTANCE` §§1–2, 4–7 (`S9-01`–`S9-05`): emits `decision_identity` (`authority_event_ref`, `delegation_ref`, `authority_epoch`), `input_snapshot.authority_anchor_digest`, and protected `policy_oracle_digest` anchors; serves as the **sole** authoritative `POST_REVIEW` disposition source for `G4-PACKAGE` and `G4-TOOLCHAIN` (`T074`, `T216`, `T315`, closing `C47-02` so forged `.wolio-log/` `accepted` records are rejected); keeps external `req_`/`root_`/`obl_` and oracle anchors intact when checkout manifests, symbols, tests, or dependencies are deleted (`S9-03`, `S9-04`, `S9-12`); advances `authority_epoch` on policy revision, delegation expiry, or revocation to trigger `policy_changed` / `decision_changed` / `authority_expired` / `authority_revoked` / `authority_epoch_advanced` invalidation in `T032` (`S9-05`, `S9-11`); and denies eligibility on mixed crash-recovery activation state (`S9-10`).
- **Owner:** `T046` (`crates/wolio-agent` protected authority controller service, `crates/wolio-diagnostics` event/anchor DTOs).
- **Excluded owner:** Does not normalize or aggregate technical envelopes (`T032`), evaluate `req_`/`obl_` graphs (`T036`), format dialogue (`T047`), package `G4-TOOLCHAIN` archives (`T074`/`T216`/`T315`), or substitute for external operator `G5-ADAPTER` / `G5-FINANCIAL` live environment grants.
- **Dependency:** Depends on `T041`, `T036`; blocks `T042`, `T047` (unchanged).
- **Diagnostic/response:** `WOLIO-SCOPE-001` on generator write attempts to protected policy/oracle/disposition stores (`S9-03`, `S9-12`); `WOLIO-ASSURANCE-001`/`002` and `WOLIO-STALE-001` on missing/revoked/expired/ambiguous authority or epoch mismatch (`S9-04`, `S9-05`, `S9-10`, `S9-11`).
- **Evidence:** Signed `authority_event_ref` receipts, protected `POST_REVIEW` dispositions, external policy/oracle anchor digests, and monotonic `authority_epoch` transitions consumed by `T035`, `T036`, `T032`, `T042`–`T044`, and `T074`/`T216`/`T315`.
- **Acceptance impact:** Adds `S9-03` (protected oracle store write denial), `S9-04` (external anchor survives manifest/package deletion), `S9-05` (policy/revocation/epoch change invalidates prior approvals & envelopes), `S9-10` (paired policy/manifest crash ambiguity denies gates while preserving user edits), `S9-11` (concurrent epoch revocation race), `S9-12` (agent obligation-deletion immunity), and `C47-02` (forged `.wolio-log/` `POST_REVIEW` rejection) to `AUTHORITY`.
- **Prerequisites:** Accepted revision-3.0 baseline, `T041`, `T036`, and operator-provisioned host principal separation, Ed25519 keys, and trusted freshness clock.
- **Compatibility rule:** Supports both `policy: 1` (`evidence: 2`) and coordinated `policy: 2` (`evidence: 3`) anchors without admitting any human code/diff/test-waiver override. Authority: [ADR-020](../01-architecture/decisions/ADR-020-task-amendment-and-session-reconciliation.md), [ADR-023](../01-architecture/decisions/ADR-023-evidence-envelope-release-gates-and-industrial-acceptance.md), [EVIDENCE_AND_RELEASE_ACCEPTANCE](../02-specifications/verification/EVIDENCE_AND_RELEASE_ACCEPTANCE.md), [PREP-0047-evidence-release-conflicts](../../.execution/blockers/PREP-0047-evidence-release-conflicts.md).

## Session 11 contract completeness and boundary summary (`ADR-020` / `ADR-025`)

- **Implementing owner:** `T046` (`crates/wolio-agent` principal-separated protected authority controller, `crates/wolio-diagnostics` authority event/anchor DTOs).
- **Excluded owner:** Raw input decoding (`T035`), `req_`/`obl_` evaluation (`T036`), tier classification (`T042`), source publication (`T043`), dialogue formatting (`T047`), evidence aggregation (`T032`), and external operator `G5` deployment (`RELEASE_CRITERIA`).
- **Semantic scope:** Sole protected store and authenticated Plane-4 controller for policy/provider/oracle adoption, exact delegation, revocation, monotonic `authority_epoch`, Ed25519 single-use `<=24h` `wolio.mutation-approval.v4`, external anchor survival, and business-only `POST_REVIEW` dispositions.
- **Diagnostic/response:** Emits `WOLIO-SCOPE-001` (unauthorized/generator store write), `WOLIO-STALE-001` (CAS/epoch mismatch), `WOLIO-ANALYZER-001`/`WOLIO-ASSURANCE-003` (forbidden code/diff/patch/test-waiver ask), and `WOLIO-ASSURANCE-001`/`002` (missing/denied/revoked/invalid authority).
- **Evidence:** Signed adoption, delegation, revocation, `wolio.mutation-approval.v4`, and protected `POST_REVIEW` receipts with monotonic `authority_epoch` lineage recorded in `.execution/reports/T046.md`.
- **Positive acceptance:** Authenticated Plane-4 human decisions adopt cleanly under write-ahead CAS, reuse valid delegations, preserve external anchors on checkout deletion, and serve as sole `POST_REVIEW` authority for `G4` (`C47-02`).
- **Negative acceptance:** Generator self-approval or store writes (`S9-03`, `S9-12`), wrong role/tenant (`tenant: null` non-wildcard), expired/revoked/reused approvals, uncertain clock freshness (`S7-11`), mixed crash recovery (`S9-10`), forged `.wolio-log/` `POST_REVIEW`, and any code-review/test-waiver payload (`S8-05`–`07`) are denied.
- **Limitations:** Trust boundary depends on operator-provisioned OS/CI principal separation, Ed25519 keys, and trusted freshness clock; never certifies technical correctness or grants `G5` deployment.
- **External prerequisites:** Accepted Revision 3.0 baseline, `T041`, `T036`, and operator-provisioned principal separation, Ed25519 keys, and trusted freshness clock.
- **Dependency:** Depends on: `T041`, `T036`; blocks: `T042`, `T047`.
- **Authority & live status:** Retains all normative authorities cited above plus [ADR-025](../01-architecture/decisions/ADR-025-roadmap-task-contracts-and-revision-3-migration.md). Live status remains solely in `.execution/task-status.md` (not promoted to `READY` by this contract summary).

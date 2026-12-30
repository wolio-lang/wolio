# T047: Connect assurance assessments to business questions and adoption receipts

| Field | Value |
|---|---|
| Milestone | `M04` |
| Priority | `P0` |
| Depends on | T043, T046 |
| Blocks | T044 |
| Acceptance families | DIALOGUE |
| Bounded areas | crates/wolio-agent, crates/wolio-cli, crates/wolio-diagnostics |
| Execution status | `.execution/task-status.md` (sole source; no status asserted here) |
| Report | `.execution/reports/T047.md` |

## Objective and lineage

Connect assurance assessments to business questions and adoption receipts. New revision-3.0 candidate work, split from unallocated PREP-0017–0022
proposals; no former ID is replaced, recycled or renumbered. Owner baseline
acceptance remains required before implementation.

## Authority

[ASSURANCE_PROTOCOL_V4](../02-specifications/protocol/ASSURANCE_PROTOCOL_V4.md); [APPROVAL_MATRIX_V1](../02-specifications/protocol/APPROVAL_MATRIX_V1.md); [DIAGNOSTIC_SPEC](../02-specifications/verification/DIAGNOSTIC_SPEC.md); [INTERFACE_CONTRACTS](../02-specifications/INTERFACE_CONTRACTS.md).
Crate boundaries: [IMPLEMENTATION_SPECIFICATION_V1](../03-implementation/IMPLEMENTATION_SPECIFICATION_V1.md).

## Self-contained scope and boundaries

Implement profile-4 assurance assess/propose/question/receipt transport over T040 negotiation and T046 authority. Use schema-2 diagnostic/command views, source attribution, typed actions and redaction. Group/deduplicate by decision/root/tenant/revision/authority; reuse valid answers and delegated defaults. Present interpretation, choices, consequences and limits in business terms, prohibiting human source/diff/AST/implementation review (`ADR-015`). Separate unsupported/configuration/verification/internal failure from unresolved business policy. Adoption itself belongs only to authenticated T046 channel. Replay returns historical receipt without new execution or eligibility.

## Diagnostics and compatibility

Consumes existing ASSURANCE-001/002/003; introduces no domain diagnostic or new evidence status. T040 owns transport/replay primitives; T046 adoption; T032 evidence engine; T044 finalize.
Language 1/2/3 semantics, source snapshots, API contract_hash, Context Spine 2,
runtime ABI and persisted-data schema retain independent compatibility. New
assurance input 1, command/diagnostic 2, evidence 2 and protocol/mutation 4 must be
negotiated by the relevant consumer; no silent legacy downgrade. Later language
or external runtime features are not provided by this task.

## Acceptance and evidence

Business prompt→interpretation→authentic answer→policy→required-set→repair→fresh evidence→gate transcript; no prompt for existing valid policy; ambiguity remains unresolved; unsupported runtime is not a business question. Reject old/partial/wrong-schema/tuple responses and injection in publisher remediation; never expose secrets/PII or ask for production credentials. inspect can succeed while verify/finalize is blocked; receipt replay cannot rerun effects.
Record actual commands, positive/negative fixture inputs, protected producer and
input digests, result and limitation. Missing tool/host/runtime remains blocked or
not_run, never simulated pass. Static/host fixture tests are not production
payment, backend parity or deployment evidence.

## Verification and readiness

Run common fmt/clippy/workspace-test gates from
[EXECUTION_CONTRACTS](EXECUTION_CONTRACTS.md), plus the acceptance fixtures above
under the real supported host/service. Documentation checks do not execute them.
Dependencies: T043, T046. External prerequisite: accepted candidate baseline and the
operator-provisioned trust/host controls relevant to scope. Report unrun checks
honestly; no automatic commit or push.

## Session 11 implementation handoff

Agent keeps parser/semantic/verify/diagnostics dependencies; CLI only composes it.
Implement assurance.assess/propose/question/receipt responses from schema-2 views;
assurance.adopt remains the separate authenticated T046 endpoint. Inputs are typed
assessment/event references and business proposals; outputs are redacted structured
responses/question refs/receipts, never a client-authored pass. A10-06/A11-02/03
tests use T032 verify/current gate eligibility; actual finalize/MCTS is T044's
later consumer test. Do not make T047 depend on that future task or T074 release.
Unsupported runtime is a capability response, not another owner policy question.

## Session 2 trust handoff and acceptance

ADR-015/ASSURANCE_PROTOCOL_V4 require business-authority-only-v1 for strict
trust dialogue and prohibit all human source/diff/AST/implementation review,
including public changes and technical failure fallback. Present requirement
revision/factual source, exact Scope, interpretation, feasible typed options,
consequences/risk and authority gap through existing fields/protected question
Refs. Adoption/lifetime/revocation validation belongs to T046. S2-06/08/10 require
valid-answer reuse, ambiguity unresolved, technical unavailable response without
ask_owner certification, and autonomous repair after authentic business answer.

Authority: [ADR-015](../01-architecture/decisions/ADR-015-business-authority-and-machine-trust.md),
[ASSURANCE_PROTOCOL_V4](../02-specifications/protocol/ASSURANCE_PROTOCOL_V4.md),
[APPROVAL_MATRIX](../02-specifications/protocol/APPROVAL_MATRIX_V1.md),
[ACCEPTANCE_MATRIX](../05-quality/ACCEPTANCE_MATRIX.md) S2 designs, not executed checks.
No task ID, dependency, milestone or live status change.

## Revision 3.0 Session 5A disposition

This contract is adopted as the live M04 business-dialogue owner and is recorded
as `PLANNED`; it is not READY until T043/T046, baseline acceptance and the
profile-4 transport prerequisites are available. T047 owns business-only
question presentation, typed choices, consequence explanation, redaction and
receipt transport. T046 owns adoption and authority lifecycle; T032 owns
evidence; T044 owns final gate consumption. T047 must never ask a human to
inspect source, diff, test output, or implementation, and must leave ambiguous
business meaning unresolved rather than inventing a default.

## Revision 3.0 Session 8 bounded-option firewall, 8-class `Response` router, and residual uncertainty (`ADR-020` / `ADR-022`)

- **Prior boundary:** Profile-4 `assurance.assess`/`propose`/`question`/`receipt` presentation over `T040` negotiation and `T046` authority, grouped/deduplicated business questions, answer reuse, redaction, and separation of technical failures from business policy.
- **New boundary:** Owns the presenter and deterministic routing surface of `AGENT_WORKFLOW_AND_BUSINESS_INTERACTION` §§2–4 & 7 (`S8-01`, `S8-02`, `S8-04`): maps untrusted briefs against `T036` assessments without heuristic domain guessing; enforces the deterministic eight-class `Response.class` routing table (`continue`, `ask_owner`, `safe_default`, `repair`, `verification_failure`, `unsupported`, `configuration_failure`, `internal_failure`) so `ask_owner` (`question_ref != null`) is emitted if and only if an applicable Plane-4 decision in the seven permitted categories (`policy`, `business intent`, `jurisdiction`, `risk appetite`, `supported capability`, `approval/deployment authority`, `business ambiguity resolution`) lacks valid policy and active `T046` delegation; presents finite non-empty typed `Scalar` options within `Requirement.choices` paired with domain, risk, cost/quota, compatibility, failure/uncertainty, and tenant consequences while rejecting all five forbidden human asks (diffs, source inspection, `{code: string}`/AST patch choices, failing-test waivers, code-safety sign-offs); escapes untrusted publisher prose and redacts `Secret<T>`/PII; reports mandatory residual uncertainty (`tested`/`model_checked`/conditional-`proven`/unrun-stage/6-pillar/gate-separation bounds, rejecting unqualified `"verified"` claims); and routes unavailable `M07-F`/Session-9 formal methods, unallocated vendor adapters, higher-version syntax, and unsupported targets/features explicitly to `unsupported` or `configuration_failure`.
- **Owner:** `T047` (`crates/wolio-agent` profile-4 dialogue presenter & `Response.class` router, `crates/wolio-cli`, `crates/wolio-diagnostics` schema-2 dialogue views).
- **Excluded owner:** Does not own JSONL transport/negotiation primitives (`T040`), evaluate `req_`/`obl_` graphs (`T036`), authenticate or adopt business answers (`T046`), aggregate evidence (`T032`), execute MCTS repair or `finalize` (`T044`), or admit/verify formal proofs (`T075`–`T079`).
- **Dependency:** Depends on `T043`, `T046`; blocks `T044` (unchanged).
- **Diagnostic/response:** Consumes `WOLIO-ASSURANCE-001`..`003`, `WOLIO-FEATURE-001`, and `WOLIO-ANALYZER-001` without inventing domain codes; enforces exact 8-class `Response.class` selection and `WOLIO-ASSURANCE-003` rejection on malformed/code-bearing proposal payloads.
- **Evidence:** Redacted profile-4 assessment, deduplicated question-ref, limitation, and historical receipt transcripts bound to exact `input_digest` and `authority_epoch`.
- **Acceptance impact:** Adds `S8-01` (no domain guessing), `S8-03` (bounded `Scalar` options, consequences & deduplication), `S8-05`/`S8-07` (diff/source/patch/code-safety prompt firewall), `S8-08` (7-category business consequence projection), `S8-11` (`unsupported` routing when formal verifiers/wire schemas are absent), `S8-13` (mandatory residual uncertainty & anti-overclaim wording), and `S8-14` (explicit `unsupported` capability/target rejection) to `DIALOGUE` (`A10-06`, `A11-02`/`03`, `S2-06`/`08`/`10`, `S3-14`).
- **Prerequisites:** Accepted revision-3.0 baseline, `T043`, `T046`, and negotiated `ASSURANCE_PROTOCOL_V4` (`business-authority-only-v1`).
- **Compatibility rule:** Preserves closed `ASSURANCE_PROTOCOL_V4` wire fields, diagnostic/command schema 2, and legacy profile 1–3 isolation. Authority: [ADR-020](../01-architecture/decisions/ADR-020-task-amendment-and-session-reconciliation.md), [ADR-021](../01-architecture/decisions/ADR-021-industrial-runtime-financial-external-boundary.md), [ADR-022](../01-architecture/decisions/ADR-022-agent-protocol-and-business-only-interaction.md), [AGENT_WORKFLOW_AND_BUSINESS_INTERACTION](../02-specifications/protocol/AGENT_WORKFLOW_AND_BUSINESS_INTERACTION.md).

## Session 11 contract completeness and boundary summary (`ADR-020` / `ADR-025`)

- **Implementing owner:** `T047` (`crates/wolio-agent` profile-4 business dialogue presenter & 8-class `Response.class` router, `crates/wolio-cli`, `crates/wolio-diagnostics`).
- **Excluded owner:** JSONL transport/negotiation (`T040`), `req_`/`obl_` evaluation (`T036`), authenticated policy adoption (`T046`), evidence aggregation (`T032`), MCTS/`finalize` (`T044`), and formal proof replay (`T075`–`T079`).
- **Semantic scope:** Profile-4 `assurance.assess`/`propose`/`question`/`receipt` transport, deterministic 8-class `Response.class` routing, bounded typed `Scalar` option + consequence projection for the 7 permitted Plane-4 categories, 5-forbidden human-ask firewall, deduplication, publisher-prose escaping/redaction, and mandatory residual-uncertainty reporting.
- **Diagnostic/response:** Consumes `WOLIO-ASSURANCE-001`..`003`, `WOLIO-FEATURE-001`, and `WOLIO-ANALYZER-001`; emits no new domain diagnostic code; rejects code/diff/patch/test-waiver/code-safety prompts (`WOLIO-ASSURANCE-003`/`WOLIO-ANALYZER-001`).
- **Evidence:** Redacted business-only dialogue transcripts, deduplicated question-ref receipts, residual-uncertainty outputs, and firewall rejection logs (`DIALOGUE`, `A10-06`, `S2-06`/`08`/`10`, `S8-01`/`03`/`05`/`07`/`08`/`11`/`13`/`14`) in `.execution/reports/T047.md`.
- **Positive acceptance:** Unresolved Plane-4 business choices emit deduplicated bounded `Scalar` options with consequences, reuse valid `T046` answers/delegations, disclose residual uncertainty, and route technical/unsupported gaps to `repair`/`unsupported`/`configuration_failure`.
- **Negative acceptance:** Rejects diffs, source inspection, `{code: string}`/AST patches, failing-test waivers, code-safety sign-offs (`S8-05`–`07`), publisher prompt injection, secret/PII leakage, unnegotiated downgrade (`S2-10`), and unqualified `"verified"` claims (`S3-14`).
- **Limitations:** Presentation and routing layer only; cannot adopt policy (`T046`), recompute evidence (`T032`), or resolve missing runtime/formal tools via human approval.
- **External prerequisites:** Accepted Revision 3.0 baseline, `T043`, `T046`, and negotiated `ASSURANCE_PROTOCOL_V4` (`business-authority-only-v1`).
- **Dependency:** Depends on: `T043`, `T046`; blocks: `T044`.
- **Authority & live status:** Retains all normative authorities cited above plus [ADR-025](../01-architecture/decisions/ADR-025-roadmap-task-contracts-and-revision-3-migration.md). Live status remains solely in `.execution/task-status.md` (not promoted to `READY` by this contract summary).

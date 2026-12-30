# Assurance protocol and mutation profile 4

Revision 3.0 candidate. LOCAL_PROTOCOL_V1 delegates new-profile lifecycle and
MUTATION_SCHEMA_V1 delegates its wire schema to this file. Profiles 1/2/3 retain
their existing envelopes, closed payloads and language gates. Profile 4 is
additional, not an unknown-field extension of those profiles.

## Negotiation and envelopes

JSONL transport and request-ID replay rules remain. Every profile-4 request has
exactly `protocol_version:4`, `request_id`, `method`, `params`; responses have
`protocol_version:4`, `request_id` and exactly one of `result` or `error`.
Schema/UTF-8/duplicate/unknown key rejection follows ASSURANCE_INPUTS_V1.
The first request is `negotiate`, whose params are exactly `{language_version,
claim_ref, required_features, schemas}`. Language is `"1"`, `"2"` or `"3"`;
claim_ref is a Ref or null only for language-only scope. Features are sorted
unique strings; schemas is exactly `{command:2, diagnostic:2, policy:1,
contract:1, evaluator:1, evidence:2, mutation:4, spine:2}`.

The result is exactly `{consumer:Ref, language_version, schemas,
supported_features, claim_ref, scope_ref, input_digest, required_set_digest,
authority_epoch, negotiation_id}`. Digest/scope/required-set may be null only
when no assurance assessment exists yet; null never supplies eligibility.
Required features include `bounded-applicability-v1`,
`conjunctive-composition-v1`, `protected-authority-v1`, `evidence-tuple-v2`,
`gate-separation-v1` and `assurance-dialogue-v1` for the full workflow.
Unsupported required schemas/features/language are rejected before dependent
staging/execution. No retry that removes required fields or downgrades the claim.

The trusted launcher checks the installed executable/dependency/config identity
against the protected consumer allowlist; self-reported support is insufficient.
It verifies response schema, echoed scope, tuple, complete required-set/child
coverage, authority epoch and freshness. Old exit-0/schema-1 output is never
accepted as new-claim evidence. Consumer unavailable produces not_run children.

## Methods

After negotiation every params object contains `negotiation_id` and the fields
below, with no additional keys. Ref and Scope are ASSURANCE_INPUTS_V1 types.

| Method | Additional params | Result / effect |
|---|---|---|
| `assurance.assess` | `scope:Scope`, `base_snapshot` | `{assessment_ref:Ref, input_digest, required_set_digest, gates:[Gate], response:Response}`; no execution or adoption |
| `assurance.propose` | `decision_id`, `requirement_revision`, `scope:Scope`, `predecessor`, `interpretation`, `options:[{value,consequence}]` | `{proposal_ref:Ref, response:Response}`; value is typed Scalar, prose untrusted; never approves |
| `assurance.question` | `assessment_ref:Ref`, `decision_id` | `{question_ref:Ref, response:Response}`; dedup by decision/root/tenant/revision/authority; valid answers reused |
| `assurance.receipt` | `event_ref:Ref` | `{receipt_ref:Ref, historical:true, original_snapshot, original_epoch, current_eligibility:false}`; lookup only, no effect replay |
| `assurance.adopt` | `proposal_ref:Ref`, `answer_ref:Ref`, `predecessor`, `base_snapshot` | Human/delegated controller endpoint only; `{event_ref:Ref, policy_ref:Ref, authority_epoch}` after recoverable activation; generator endpoint rejects |
| `plan` | `base_snapshot`, `mutation`, `scope:Scope` | Existing normalized typed plan/diff/tier plus assessment/input/authority refs; proposal can succeed while gate is pending |
| `apply`, `verify`, `finalize` | `plan_ref:Ref`, `base_snapshot`, `input_digest`, `authority_epoch`, `approval_ref` (Ref or null) | `{receipt_ref:Ref, snapshot, input_digest, gates:[Gate], historical:false}` only after applicable gates pass |

`Gate = {role, required_set_digest, status, eligible, reasons:[string]}` uses
EVIDENCE_MODEL statuses and the five gate roles there. `Response = {class,
reason, question_ref, next_actions:[string], limitation}`; question_ref Ref or
null. Classes: `continue`, `repair`, `ask_owner`, `safe_default`,
`unsupported`, `configuration_failure`, `verification_failure`, `internal_failure`.
These are response actions, never new evidence statuses. No business question
for unsupported syntax/runtime or missing tool; ask only for unresolved business
meaning outside valid delegation. Present interpretation, consequences and source;
ambiguous free text remains unresolved rather than silently adopted.

`error` uses existing code/message/diagnostics and includes explicit dependent
not_run references when the requested stage could not execute. Unknown enums,
truncated/partial/mismatched replies cannot be successful receipts.

## Mutation schema 4

`mutation` has exactly `schema:"wolio.mutation.v4"`, `language_version`,
`payload_schema`, `payload`, `assurance_binding`. Payload is the exact validated
existing mutation-body schema for `wolio.mutation.v1`, `v2` or `v3` selected by
language_version, without legacy envelope duplication. No arbitrary JSON body:
all typed operations/code parsing/unknown-key rejection of that schema apply.
T041 supports language 1; T211 enables 2; T313 enables 3. Earlier milestones
reject later payloads even after profile-4 negotiation. Raw textual patches and
assurance policy edits disguised as source repair remain forbidden.

`assurance_binding` is exactly `{policy_ref, contract_set_digest,
required_set_digest, input_digest, authority_epoch}`; policy_ref Ref or null
only for genuinely policy-free scope. All fields bind normalized candidate inputs
after safe auto-prune. They are checked by the server, not assertions of pass.

Profile-4 mutation approval extends existing exact plan/diff/base/capability
binding with project, scope, input digest, policy/contract refs, authority epoch,
issuer/role/key, issued_at/expires_at UTC, nonce and revocation handle. The signed
body is canonical JSON with domain `wolio.mutation-approval.v4`; signature is
Ed25519 under operator-provisioned role/key mapping. Maximum approval lifetime
is 24 hours and use is single transaction. Approval never adopts a business policy.

## Publication, authority and replay

Business adoption, mutation approval, execution grants and review receipts are
different protected record kinds. Adoption checks authentic answer/role/delegation,
exact interpretation, scope, predecessor and epoch. Candidate `approved:true`,
source/descriptor text or stdout is not an authority event. Policy adoption uses
controller write-ahead state and CAS against both protected predecessor and live
workspace snapshot. Activation remains pending until policy/manifest bindings match;
recovery completes the valid pair or preserves the old valid pair. Mixed state
denies affected gates and concurrent user edits are preserved as stale/replan.

Apply reserves a token for one transaction, rechecks snapshot/epoch/required
evidence, then publishes source/Spine/evidence/review and consumption recoverably.
No atomic rename across stores is assumed. Ambiguous recovery denies eligibility;
reserved tokens cannot be used by another plan. Replay of identical request ID
and canonical payload returns a historical receipt without apply/test/effects;
different payload with the same ID is rejected. Historical success never renews
authority, expiry or freshness. New action requires current validation.

Revocation denies new admission. A broker serializes epoch check with controlled
commit admission; bounded leases/revocable handles replace transferable credentials.
Remote effects already dispatched are not cancelled by source rollback/revocation;
unknown commit remains unknown pending authorized reconciliation.

POST_REVIEW disposition is protected controller state; checkout `.wolio-log/`
is only a mirror. Pending/rejected/missing disposition blocks toolchain release
and official baseline acceptance, while local testing/artifact/finalize can pass
their own gates. A rejected review requires a new current-snapshot repair/revert,
never silent rollback of later user changes. T046 owns the controller; T042/T043/
T044 consume it. Routine internal implementation repair needs no human code review.

## Session 2 business-only dialogue and authority lifecycle (ADR-015)

The strict trust workflow requires feature `business-authority-only-v1` in the
existing negotiation required_features and supported_features sets, in addition
to the full-workflow features above. Installed producer support is checked by the
trusted launcher. Older profile-4 consumers lacking it explicitly reject this
claim; do not retry without the feature or downgrade to profiles 1/2/3. Closed
request/response objects and schema versions are unchanged. This protocol feature
is not added to the descriptor evaluator's distinct closed feature list.

Existing propose/question/Response fields carry business interpretation, typed
choices, consequences and question references. The controller-owned question
record also retains factual source, requirement revision, exact scope, options
and reason existing authority is insufficient; assessment_ref/proposal_ref binds
it. Business explanations are required even when the approval internally binds
plan_hash/diff_hash. Source/diff/AST review or asking H to certify an implementation
cannot be a next_action or remediation. Untrusted prose is rendered as data and
cannot invoke adoption, execution or a signing endpoint.

`answer_ref` resolves a protected controller record, never arbitrary generator JSON
or a chat transcript. Its authenticated lifecycle must retain:

- exact question/proposal and requirement/revision, chosen typed value and exact
  business interpretation/consequences presented;
- full Scope (project/root/tenant/claim), with null tenant meaning only an explicitly
  authorized tenant-neutral scope, never wildcard authority over every tenant;
- issuer identity, role/key mapping and delegation Ref when used;
- issued_at and valid_from UTC, expires_at UTC or explicit non-expiring decision
  allowed by the adopted authority policy; omitted/unknown lifetime is unresolved;
- revocation handle, predecessor/supersession lineage and monotonic authority epoch.

These are protected record requirements behind existing Refs, not new wire or
policy-object keys or a defined portable event encoding. Existing signed event/
protected-channel mechanisms apply. T046 must enforce them without an arbitrary
signing endpoint. Missing authority scope/lifetime/revocation information denies
adoption. A bounded mutation approval still expires within 24 hours/single use;
a business decision does not inherit that TTL. Its own authority policy sets
lifetime; no default legal duration is chosen. Revocation/expiry invalidates new
admission/apply/finalize/release and dependent evidence; historical receipts keep
original outcome and cannot renew validity. In-flight external effects still need
reconciliation and are not undone by revocation.

H may defer or reject; ambiguity stays unresolved. Existing valid scoped answers
are reused. New conflicting answers require explicit supersession/CAS, never
last-write-wins. After valid activation, the agent continues technical repair and
machine checks without asking for code review. Unsupported checker/runtime and
failed verification use unsupported/configuration_failure/verification_failure
as appropriate, not ask_owner for technical certification. POST_REVIEW questions
concern business distribution consequences; accepted disposition and technical
pass remain separate. LOCAL_PROTOCOL and APPROVAL_MATRIX gate timing is retained.

## Session 3 formal-claim compatibility boundary

[ADR-016](../../01-architecture/decisions/ADR-016-assurance-ladder-and-formal-claims.md)
and [ASSURANCE_MODEL](../verification/ASSURANCE_MODEL.md) define logical assessment
statuses and formal admission prerequisites, not new profile-4 keys or enum values.
Gate.status still uses EVIDENCE_MODEL execution statuses. No formal method or
certificate can be carried as a fabricated static/review pass. Current consumers
cannot satisfy a required unsupported formal claim: preserve not_run/unknown,
ineligible gates and the appropriate unsupported response; do not remove the
requirement, retry a weaker claim or ask for human code review. A later coordinated
versioned schema/negotiation amendment must precede real formal-result transport.
No new negotiation feature string or version is allocated in Session 3.

## Session 8 epistemic partition, deterministic `Response.class` routing, and residual uncertainty (ADR-022)

[ADR-022](../../01-architecture/decisions/ADR-022-agent-protocol-and-business-only-interaction.md)
and [AGENT_WORKFLOW_AND_BUSINESS_INTERACTION](AGENT_WORKFLOW_AND_BUSINESS_INTERACTION.md)
bind profile-4 execution without adding closed wire keys or changing schema
versions (`command:2, diagnostic:2, policy:1, contract:1, evaluator:1, evidence:2,
mutation:4, spine:2`):

1. **Five-way epistemic discipline (`T035`/`T036`/`T046`/`T047`):** Profile-4
   assessments and proposals keep `fact` (provenance-bound `closed` descriptive
   inputs), `policy` (authenticated `H` requirements/explicit decisions),
   `assumption` (conditional `SPO`/provider premises requiring independent
   formal or `A10` discharge), `default` (`delegated_candidate` active solely
   under exact unexpired/unrevoked `T046` delegation; forbidden for
   `explicit_required`/`unsafe_to_default`), and `unresolved decision`
   (`WOLIO-ASSURANCE-001` `decision_unresolved`) strictly distinct.
2. **Firewall routing over the eight closed `Response.class` values (`T047`):**
   `ask_owner` (`question_ref != null`) is emitted if and only if an applicable
   Plane-4 business decision or capability/distribution consent lacks valid
   adopted policy and active delegation, presenting finite typed `Scalar`
   `options:[{value, consequence}]` (never `{code: string}`, diffs, patches,
   failing-test waivers, or code-safety checks). Active delegated defaults emit
   `safe_default`; repairable code/counterexample failures within MCTS budget
   emit `repair`; exhausted repair budgets, oracle refutations, `WOLIO-ASSURANCE-002`
   conflicts, or `rollback_failed`/`commit_unknown` emit `verification_failure`;
   missing host/OCI/anchor configs emit `configuration_failure`; higher-version
   syntax, unsupported targets, `X9-01`–`X9-06` gaps, unallocated vendor adapters,
   or unavailable `M07-F`/Session-9 formal methods emit `unsupported`.
3. **Mandatory residual uncertainty (`Response.limitation` & `Gate.reasons`):**
   Every passing or blocked profile-4 response reports explicit operational bounds
   (finite `tested` sampling, finite `model_checked` bounds, conditional `proven`
   TCB/premises, `not_run` stages, Session 7 six-pillar financial status, and
   `G2`/`G3` != `G4` != `G5`), rejecting unqualified `"verified"` claims (`S3-14`).

## Session 9 coordinated `evidence: 3` and `formal-assurance-v1` negotiation (ADR-023)

[ADR-023](../../01-architecture/decisions/ADR-023-evidence-envelope-release-gates-and-industrial-acceptance.md)
and [EVIDENCE_AND_RELEASE_ACCEPTANCE](../verification/EVIDENCE_AND_RELEASE_ACCEPTANCE.md)
complete the coordinated formal/industrial transport negotiation promised above
without changing `protocol_version: 4` or adding closed request/response keys:

1. **Two valid coordinated `schemas` profiles in `negotiate` (`T040`):**
   - **Core non-formal profile (retained unchanged):**
     `{command:2, diagnostic:2, policy:1, contract:1, evaluator:1, evidence:2, mutation:4, spine:2}`
     with `business-authority-only-v1`, closed 6-string `Gate.role`, and `S3-13`
     rejection of formal statuses/methods.
   - **Industrial Envelope v3 & optional `M07-F` formal profile:**
     `{command:2, diagnostic:2, policy:2, contract:2, evaluator:2, evidence:3, mutation:4, spine:2}`
     requiring `"business-authority-only-v1"` and `"evidence-envelope-v3"` (plus
     `"formal-assurance-v1"` whenever any obligation or claim names `A05`–`A09`
     formal methods), enabling the 18-field `wolio.evidence-envelope` (`schema_version: 3`),
     16-group `wolio.assurance-input.v3`, 9-role `Gate.role` taxonomy
     (`before_effect`, `source_acceptance`, `claim_verification`, `finalize`,
     `package_release`, `toolchain_release`, `production_adapter_activation`,
     `financial_deployment`, `application_deployment`), and `wolio.release-gate-receipt.v1`.
2. **Fail-closed non-downgrade:** Mixed `schemas` tuples (e.g., `policy: 2` with
   `evidence: 2`), unnegotiated `"formal-assurance-v1"`, unavailable installed
   producer support on the trusted launcher allowlist, or client retry dropping
   required features/versions is rejected before staging (`WOLIO-ASSURANCE-003`,
   `Response.class = "unsupported"`). `Gate.status` retains `EVIDENCE_MODEL`
   execution statuses (`pass | fail | not_run | unknown`) while per-obligation
   9-value formal assessments reside strictly in `wolio.evidence-envelope.v3`
   `status.assessment`.

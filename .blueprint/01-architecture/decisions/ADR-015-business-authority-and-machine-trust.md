# ADR-015 — Business authority and machine trust

Date: 2026-12-09. Status: **revision 3.0 candidate amendment; not owner baseline
acceptance, freeze or implementation**. Basis: owner Session 2 instruction and
[PREP-0028](../../../.execution/reports/PREP-0028.md), with the constitution
remaining a draft. This adopts only the trust and interaction rules below;
it does not adopt the entire draft constitution or a future formal-proof model.

## Old/new decisions and exact supersession

| Entry | Previous scope → amended candidate rule | Authority, compatibility and consumers |
|---|---|---|
| S2-01 | No routine internal code review → no human source, diff, AST or implementation review anywhere in the product acceptance workflow. Humans decide business intent, facts, policy, risk, operating limits and authorization consequences. Machines accept implementation. | APPROVAL_MATRIX owns authority; EXECUTION_TRUST owns actor/host boundaries. Supersedes weaker review wording only, including ADR-011/BASELINE product summaries. No language or mutation-tier change. |
| S2-02 | POST_REVIEW owner disposition without explicit business-only payload → owner accepts/rejects public distribution, compatibility, exposure, cost and operational consequences through the protected channel. Pending/rejected still blocks G4 and official baseline acceptance; accepted never overrides technical gates. | APPROVAL_MATRIX, LOCAL_PROTOCOL and ASSURANCE_PROTOCOL_V4. Resolves C28-03's ambiguity by explicit amendment, retaining ledger history and all three HUMAN_REQUIRED triggers. T044/T046/T047 consume; T073 “reviewed” rename means machine validation. |
| S2-03 | Implicit compiler/Critic trust → explicit thirteen-role input/decision/write/evidence/verification boundaries, independent policy/oracle and protected collector/release paths. Co-location does not remove privilege separation. | EXECUTION_TRUST actor register; EVIDENCE_MODEL owns admission, results and aggregation. Generator/Critic output is untrusted proposal data. T025/T032/T036/T046 retain existing owners; no second evidence engine. |
| S2-04 | Business answers referenced abstractly → authenticated controller event binds exact choice/interpretation, requirement revision, project/root/tenant/claim, issuer/role, validity/expiry, revocation, predecessor and epoch. No inference of adoption from chat text. | ASSURANCE_PROTOCOL_V4 lifecycle, ASSURANCE_INPUTS schema-1 authority_event Ref unchanged. Require negotiated feature business-authority-only-v1 for this workflow. No extra closed wire keys or new method. T040 negotiation, T046 authority, T047 dialogue. |
| S2-05 | Testing/static/review evidence only → preserve those method/status enums, explicitly forbid promoting them to formal proof. Checked-IR verification remains structural; proof verifier is a specified trust role with no implemented checker, artifact schema or allocated proof task. | EVIDENCE_MODEL and EXECUTION_TRUST. Formal semantics, proof obligations/artifacts/verifiers, ladder/status migration and translation validation are Session 3 design work. Required unsupported proof remains unknown/not_run, gate ineligible. |

## Human business authority versus implementation acceptance

The controller binds business consent to the exact machine-computed plan/diff/base
and assurance tuple where existing approvals require it. Humans see meaningful
business consequences, not source or diff, and do not certify technical correctness.
Technical verification failures go to autonomous repair, unsupported or blocked
outcomes; asking a person to inspect code cannot clear a gate. AUTHORITY acceptance
and evidence pass are separate facts. Legitimate policy change needs its own
business purpose, authorized scope and supersession, invalidates evidence and
never rewrites a historical failure. No generator policy/oracle self-adoption.

## Compatibility and roadmap

Protocol profiles 1/2/3, profile-4 closed payloads, language versions, policy/contract
schema 1, evidence 2, CLI/diagnostic 2, Context Spine 2, lock 2, runtime ABI,
persisted-data schemas and target boundaries retain encoding and meaning except
for the explicit trust/review clarification above. Old consumers cannot claim the
new feature; reject unsupported negotiation without dropping required features.
Protected event lifecycle requirements do not add keys to checkout policy or wire
objects. Any later event interchange format requires its own versioned schema.

T040/T044/T046/T047/T073 receive narrow handoff/acceptance amendments, no new IDs,
crates, milestones or Depends-on edges. T032 evidence and T074/T216/T315 release
consume their cited amended authorities. The thirteen trust roles are not thirteen
new runtime services. Proof support is not silently assigned to T050 or T312.
[Acceptance matrix](../../05-quality/ACCEPTANCE_MATRIX.md) S2-01–12 contains expected
fixtures only. The [migration register](../../06-project-management/REVISION-3-MIGRATION.md)
records touched sources. No current Tnnn state changes.

## Conflicts and remaining decisions

C28-03 receives the business-only resolution above; other Session-1 findings
C28-01 (transition-legality overclaim), C28-02 (reserved-word count) and D12-02
(clamp mode/diagnostic) remain unresolved. No unrelated semantics are chosen.
Deployment workload/policy/oracle/enforcer, delegation classes, business decision
lifetimes and production target remain explicit business inputs. Checker/kernel
selection and soundness/TCB evaluation are technical work, not human code review.
Host administrators and installed verifiers remain trust assumptions; colluding
privileged administrators or a compromised kernel are not defeated by signatures.

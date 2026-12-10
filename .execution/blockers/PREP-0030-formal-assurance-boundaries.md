# PREP-0030 — Formal assurance compatibility and inherited conflicts

2026-12-10. Documentation decision record only; not Tnnn status or a new
implementation-ready declaration. All findings and earlier PREP history remain.

## C30-01 — Requested formal statuses versus closed execution enums

Exact sources:

- Owner Session 3 asks for proven, disproven, tested, runtime_enforced,
  model_checked, unknown, not_run, blocked and not_applicable.
- [EVIDENCE_MODEL opening and schema-2 section](../../.blueprint/02-specifications/verification/EVIDENCE_MODEL.md)
  retain pass/fail/not_run/unknown execution statuses and five legacy methods.
- [T032 normative requirements](../../.blueprint/04-tasks/T032-test-runner-evidence-verify.md)
  embeds those same enums; ASSURANCE_INPUTS_V1 references evidence methods.
- [ASSURANCE_PROTOCOL_V4 negotiation and Gate](../../.blueprint/02-specifications/protocol/ASSURANCE_PROTOCOL_V4.md)
  uses evidence 2, closed keys and EVIDENCE_MODEL gate statuses.
- [ADR-015 S2-05](../../.blueprint/01-architecture/decisions/ADR-015-business-authority-and-machine-trust.md)
  explicitly requires method/artifact/status compatibility design before proof.

Conflict risk: inserting proven into record.status or labeling a proof as static
would silently change the consumer contract. Proposal: distinguish formal
assessment from execution result and require coordinated future encoding before
formal transport. Alternative: replace evidence/input/protocol schemas together,
with full migration and installed consumer support; that design is not supplied
by this session request and is not presumed available.

**Explicit candidate resolution:** [ADR-016 S3-02/06](../../.blueprint/01-architecture/decisions/ADR-016-assurance-ladder-and-formal-claims.md)
adopts the separate logical assessment proposal. ASSURANCE_MODEL defines all nine
statuses now; EVIDENCE_MODEL, protocol, shared rules and T032 state that no new
wire value/method is admitted. Formal encoding/migration remains a prerequisite,
so unsupported required proof is not_run/unknown and gate ineligible. This is a
resolved design compatibility tension with remaining implementation prerequisites,
not a claim of existing formal support or owner baseline acceptance.

## Inherited conflicts remain open

The exact source comparisons/proposals stay in
[PREP-0028 conflict record](PREP-0028-product-assurance-conflicts.md) and
[PREP-0027 D12-02](PREP-0027-final-audit-conflicts.md):

- C28-01: ADR-010 claims compile-time transition legality; closed variant
  membership alone supplies no old/new-state relation. Proposed narrow claim or
  separately specified relational obligation/enforcer needs coordinated amendment.
- C28-02: implementation lexer summary says 35 forward-reserved while CORE_V1
  includes 35 active plus 3 retired. Proposed explicit count/list reconciliation
  still needs the exact affected implementation/task/acceptance amendment.
- D12-02: T304 ordinary clamp invalid-range behavior uses fuzz-only CONTRACT-002;
  mode/signature/guard/diagnostic resolution remains the existing open proposal.

This session restricts new assurance claims without choosing any of those disputed
language rules. Dependent implementation decisions remain stopped. C28-03 keeps
ADR-015's business-only POST_REVIEW candidate resolution. Missing code, semantics,
checker or production oracle is a gap/prerequisite, not evidence of a runtime bug.

# ADR-017 — Semantic obligation model and traceability

Date: 2026-12-11. Status: **revision-3.0 candidate design amendment; no owner
baseline acceptance, freeze or implementation**. Basis: Session 4 request and
[ADR-016](ADR-016-assurance-ladder-and-formal-claims.md).

## Decision

Wolio treats an obligation as a protected semantic object, separate from a source
declaration, test, implementation, or evidence record. Its identity is stable
under implementation repair and is revisioned when its proposition, scope,
assumptions, policy, enforcer, or required method changes. The obligation graph
is part of the semantic snapshot and is consumed by checked IR and release
aggregation. Deleting a declaration, package, adapter, schema, or policy pointer
cannot retire an obligation; only an authorized requirement revision can do so.

The detailed category contract is owned by
[SEMANTIC_OBLIGATION_MODEL](../../02-specifications/SEMANTIC_OBLIGATION_MODEL.md),
while [SEMANTIC_MODEL](../../02-specifications/SEMANTIC_MODEL.md) remains the
semantic graph authority. Existing evidence encoding and task ownership remain
unchanged. This amendment allocates no compiler, runtime, proof, adapter, or
database implementation.

## Normative consequences

* A required obligation has one category, proposition, scope, semantic revision,
  enforcer binding, required assurance children, and evidence lineage.
* A checked IR node carries the obligation identity and the semantic relation it
  discharges. Structural IR validity never discharges a behavioral obligation.
* Static proof, runtime guards, model checking, tests, and external enforcement
  are distinct children. A stronger-looking child cannot substitute for a missing
  child or for a named production enforcer.
* Unknown, not_run, blocked, stale, missing, failed, or invalidated evidence is
  ineligible for a required gate. A business decision may resolve applicability or
  policy; it cannot rewrite a technical result.
* Every trace edge is append-only and digest-bound. Source, implementation,
  package, policy, compiler, solver, target, adapter, schema, or oracle changes
  invalidate the affected edge and its dependent evidence.

## Open decisions

Formal formula encoding, proof artifact format, model-to-program correspondence,
new transport fields, and future task allocation remain open under ADR-016. The
meaning of disputed transition/clamp behavior in D12-02 and inherited C28-01/02
is not selected here. Business policy, production oracle, isolation, retention,
and adapter choices remain owner decisions.

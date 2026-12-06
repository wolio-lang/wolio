# PREP-0026 — Benchmark contract reconciliation

Discovered 2026-12-05 during Session 11; documentation conflict only.

- T060 Scope/Normative requirements specify 10 V1 tasks, while Verification and
  evidence inventory still specify 24 tasks.
- T062 Objective/Scope specify 10 tasks × 5 seeds × 4 arms (200), while Acceptance,
  Verification and execution prerequisites specify 24 × 10 × 4 (960).
- Session-10 addenda request Wolio core versus domain-contract comparison without
  defining separate arms, fair information access or later-runtime eligibility.

The affected benchmark implementation must not choose either count. Resolve in
one Session-11 amendment across ADR-014, BENCHMARK_PLAN, delivery/baselines,
acceptance, T060–T063/T215/T315 and navigation mirrors. Independent documentation
audit may continue. No compiler or benchmark execution is authorized.

Resolution: the coordinated C11-01/02 candidate amendment described in
[PREP-0026](../reports/PREP-0026.md) replaces the conflicting current counts and
defines versioned datasets, five arms and stage-specific acceptance. Historical
PREP reports remain unchanged. This resolves the candidate documentation conflict;
owner acceptance and actual external prerequisites remain required.

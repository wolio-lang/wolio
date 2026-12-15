# ADR-016 — Assurance ladder and formal claims

Date: 2026-12-10. Status: **revision-3.0 candidate design amendment; no owner
baseline acceptance, freeze or implementation**. Basis: owner Session 3 request,
[PREP-0028](../../../.execution/reports/PREP-0028.md) audit and
[ADR-015](ADR-015-business-authority-and-machine-trust.md) S2-05 handoff.

## Explicit old/new decisions

| Decision | Previous rule / gap → new candidate rule | Authority and compatibility |
|---|---|---|
| S3-01 | Static/runtime/test/fuzz evidence without a formal ladder → ten method-specific levels A01–A10 with obligation, exclusion, method, TCB, evidence, unavailable and gate boundaries | New ASSURANCE_MODEL owns meanings; EVIDENCE_MODEL keeps encoded records and aggregation. No linear score or automatic substitution. |
| S3-02 | pass/fail/not_run/unknown describe execution only → nine formal assessment statuses, separate from execution and gate state | proven/disproven/tested/runtime_enforced/model_checked/unknown/not_run/blocked/not_applicable are logical assessment vocabulary. Schema-2 status enum stays unchanged; no wire migration is implied. |
| S3-03 | Future proof-verifier role without artifact admission → obligation/semantics/premise closure, bound proof artifact, actual trusted verifier replay and checked theorem comparison are required | ASSURANCE_MODEL §§3–4. Kernel/solver/VC-generator soundness and model adequacy are explicit conditional TCB. A solver success string is not a proof certificate. |
| S3-04 | General scoped claims → reject unqualified verified/certified/proven wording without obligation, enforcer, method, scope, TCB, input snapshot and evidence | ASSURANCE_MODEL §§1/6; retained verify/VerifiedWolioIr names have only their specified scope. No language keyword or production guard change. |
| S3-05 | Required evidence pass aggregation → require method-compatible complete child vector, assumption closure, current production enforcer and authority | Existing G1–G5 roles retained. Unsupported proof stays not_run/unknown and blocks affected claims; no human code-review fallback or deployment authority from compiler exit. |
| S3-06 | Formal support deferred broadly → explicit admission boundary and prerequisites before formal task allocation | A05–A09 support was unallocated at this ADR revision. Exact method/artifact/input/CLI/protocol schemas and negotiation still need coordinated implementation amendments; no new key, version, feature flag, solver dependency or task ID is introduced now. |

## Compatibility tension and explicit resolution

The requested formal statuses cannot be inserted into the current EVIDENCE_MODEL
or T032 execution enum without changing closed consumers. ASSURANCE_INPUTS_V1
evidence requirements use those method enums; ASSURANCE_PROTOCOL_V4 negotiates
evidence 2 and has closed keys. Replacing `pass` with `proven` or wrapping proof
as `static` would conflate execution and assurance and violate ADR-015 S2-05.

This amendment explicitly chooses separate **logical assessment** and **existing
wire execution result** dimensions. The design defines the former now; it does
not claim current wire support. New formal methods have no admitted wire encoding
until coordinated schema/consumer/task amendment. Old records cannot satisfy a
new proof requirement. Future encoding choice stays open; no automatic downgrade.
This is an explicit resolution of the design compatibility tension, not an
inference that older consumers already support formal verification.

## Consequences and soundness

Proof generation may be untrusted; checked certificates reduce reliance on a
prover only to the extent all proof output is checked. Semantic model/encoding,
VC generation, kernel and host assumptions remain named unless separately
validated. A proof of a model is conditional on correspondence with the actual
program/environment. Pure/refinement proof does not establish ledger concurrency,
production database enforcement or business intent. A03/A10 obligations remain
even when a formal proof exists. Assumption cycles, vacuous domains, stale input,
incomplete exploration or unknown coverage cannot manufacture eligibility.

## Supersession note

The broad deferral in S3-06 governed the pre-allocation state only. ADR-019 and PREP-0039 supersede that allocation outcome by assigning T075–T079 to the optional formal-assurance lane. The closed wire compatibility rules remain: these tasks do not imply a schema migration, release prerequisite, or baseline acceptance.

## Affected surfaces and roadmap

ASSURANCE_MODEL is registered under verification specifications; EVIDENCE_MODEL,
RELEASE_CRITERIA and shared EXECUTION_CONTRACTS link its claim/admission boundary.
T032/T050 receive narrow non-promotion/unsupported handoffs, no formal implementation
scope or dependencies. ACCEPTANCE_MATRIX S3-01–16 are expected designs only;
REVISION-3-MIGRATION and PREP-0030 record changes and actual checks.
Baseline versions, all Tnnn states, 73 task identities/77 immediate dependency
edges, ABI/Spine/lock/persisted-data/target axes remain unchanged.

Detailed category semantics are Session 4 work; formal encoding, prover/kernel
selection/evaluation, source-to-VC correspondence and future task allocation remain
technical design decisions for any work outside the T075–T079 optional lane. Human authority remains business policy, risk,
operating limits and adoption, never source inspection. C28-01 (transition claim),
C28-02 (reservation count) and D12-02 (clamp mode) remain open; this amendment
does not choose their disputed semantics. Dependent implementation still stops.

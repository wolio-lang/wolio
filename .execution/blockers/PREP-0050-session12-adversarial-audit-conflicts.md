# PREP-0050 — Session 12 final adversarial audit conflict and gap ledger

Recorded 2026-12-30 during Session 12 (`Adversarial audit dan owner review
package`) over the Revision 3.0 documentation candidate (`HEAD 35df81c`, post-
Session 11 `PREP-0049`). Per global rule 4, `.blueprint/DOCUMENT_AUTHORITY.md`
§3, and `.blueprint/04-tasks/EXECUTION_CONTRACTS.md` §2, this ledger records
three newly uncovered adversarial audit findings (`C50-01`, `C50-02`, `C50-03`)
alongside the two inherited open V3 semantic conflicts (`D12-02`, `C45-03`)
without silently choosing replacement semantics, mutating live `Tnnn` states,
or erasing predecessor PREP/blocker history.

---

## 1. Newly discovered Session 12 `OPEN` technical conflicts and governance gaps

### `C50-01` (`OPEN` — V3 `T312` `property` `where` unsatisfiability contradiction)

#### Exact conflicting sources

| Source | Active text |
|---|---|
| [T312-property-fuzz-shrinking-verifier.md](../../.blueprint/04-tasks/T312-property-fuzz-shrinking-verifier.md) (`Self-contained implementation context`, Phase 2, line 55) | `Bound candidate generation to 4096 attempts. If required samples cannot be obtained, report unknown and block the evidence gate; complete enumeration of a smaller finite domain is permitted and recorded. Sampling failure does not prove unsatisfiability.` |
| [T312-property-fuzz-shrinking-verifier.md](../../.blueprint/04-tasks/T312-property-fuzz-shrinking-verifier.md) (`Acceptance criteria — Rejection and failure`, line 80) | `- [ ] Unsatisfiable where preconditions (x > 10 && x < 5) fail with WOLIO-CONTRACT-001` |
| [CONTRACT_DESIGN.md §4 & §9](../../.blueprint/02-specifications/CONTRACT_DESIGN.md), [DIAGNOSTIC_SPEC.md](../../.blueprint/02-specifications/verification/DIAGNOSTIC_SPEC.md), and [EVIDENCE_MODEL.md](../../.blueprint/02-specifications/verification/EVIDENCE_MODEL.md) | `WOLIO-CONTRACT-001` covers static malformed contract predicates (`result` in `requires`, non-`Bool`, operation call in predicate, or **literal `false`** in `requires`), while `WOLIO-ANALYZER-001` (`T312` line 48) covers literal/constant `false` `where` clauses. Neither `CORE_V3` nor `IMPLEMENTATION_SPECIFICATION_V3` allocates a static interval/SMT unsatisfiability solver inside `wolio-semantic` (`T312`), and `EVIDENCE_MODEL` mandates `valid == 0 -> unknown` blocking the gate. |

#### Adversarial counterexample and impact

- **Counterexample (`A12R-03` / `A12R-06`):** An adversarial agent writes
  `property p for Op(x: Int) { where x > 10 && x < 5; Op(x) == 0 }` (a
  contradictory non-literal precondition). Under line 55, the deterministic
  SplitMix64 PRNG fuzzer exhausts 4,096 attempts with `valid == 0` and must
  emit `status: "unknown"` (explicitly stating *"Sampling failure does not
  prove unsatisfiability"*). Under line 80, the same fixture must fail at
  compile time with `WOLIO-CONTRACT-001`. An implementer of `T312` cannot
  satisfy both lines simultaneously without inventing either a static
  interval/SMT analyzer or overriding an acceptance criterion silently.
- **Blast radius:** Stops only the `where` non-literal unsatisfiability
  sub-case in V3 `M15` `T312` (`V3-FUZZ`). Does not block V1 (`M01`–`M07`),
  optional `M07-F`, V2 (`M08`–`M11`), or unrelated V3 tasks.

#### Explicit resolution proposals (for coordinated V3 amendment)

1. **Option A (Recommended — solver-free `wolio-semantic`, honest `unknown`):**
   Keep `WOLIO-CONTRACT-001` / `WOLIO-ANALYZER-001` scoped strictly to
   syntactic/constant-folded `false` `where` clauses, and amend `T312` line 80
   so non-literal unsatisfiable `where` clauses (`x > 10 && x < 5`) exhaust the
   4,096-attempt generator with `coverage.valid == 0`, producing
   `status.assessment = "unknown"` (`WOLIO-ASSURANCE-001`) and blocking the
   gate (preserving *"Sampling failure does not prove unsatisfiability"*).
   Formal unsatisfiability/vacuity detection belongs to `M07-F` `T076`/`T078`
   (`non_vacuous_domain`).
2. **Option B (Bounded decidable static interval pass in `T312`):**
   Specify a closed, deterministic static linear-inequality contradiction check
   (`x > hi && x < lo` on single variables with constant bounds) in `CORE_V3`
   and `T312` emitting `WOLIO-CONTRACT-001`, while explicitly scoping general
   multi-variable/non-linear unsatisfiable `where` clauses to `valid == 0 ->
   unknown` (`WOLIO-ASSURANCE-001`).

---

### `C50-02` (`OPEN` — Formal-receipt `non_vacuous_domain` admission predicate & closed 20-token `DIAGNOSTIC_SPEC` `reason` mapping for `S9-01` / `S9-09` / `S9-10`)

#### Exact conflicting / underspecified sources

| Source | Active text |
|---|---|
| [DIAGNOSTIC_SPEC.md (`Assurance diagnostic schema 2`)](../../.blueprint/02-specifications/verification/DIAGNOSTIC_SPEC.md) (lines 266–271) | Declares a **closed** 20-token `reason` enum across `WOLIO-ASSURANCE-001` (`9` tokens: `decision_unresolved`, `applicability_undetermined`, `authority_missing`, `enforcer_missing`, `oracle_missing`, `evidence_stale`, `stage_not_run`, `evidence_missing`, `analysis_budget_exhausted`), `WOLIO-ASSURANCE-002` (`5` tokens), and `WOLIO-ASSURANCE-003` (`6` tokens: `input_missing`, `input_malformed`, `schema_unsupported`, `feature_unsupported`, `reference_unresolved`, `configuration_limit`), stating `Versioned additions require review`. |
| [EVIDENCE_AND_RELEASE_ACCEPTANCE.md §3.4 & §7](../../.blueprint/02-specifications/verification/EVIDENCE_AND_RELEASE_ACCEPTANCE.md) (lines 364–370, 463, 471–472) | (a) `S9-01` (`false_proof`), `S9-09` (`commit_unknown`), and `S9-10` (`recovery_ambiguity`) map onto `WOLIO-ASSURANCE-001` / `WOLIO-ASSURANCE-003` without specifying which of the 20 closed `reason` tokens applies to `certificate_validation == "invalid"` / raw solver stdout rejection, unresolved `commit_unknown` / `rollback_failed`, or ambiguous `T025`/`T309` janitor teardown. (b) §3.4 defines `wolio.verifier-receipt.v1` field `"non_vacuous_domain": "verified_witness" | "not_required" | "unknown"` without explicitly stating in §3.4's normative admission bullets which `SPO` categories permit `"not_required"` versus mandating `"verified_witness"` so `"unknown"` blocks `outcome_assessment == "proven"` (`T078` line 121 requires `"non-vacuous domain checks"`). |

#### Adversarial counterexample and impact

- **Counterexample (`A12R-03`, `A12R-06`, `A12R-10`):**
  1. An agent submits a proof of a universally quantified pure-relational `SPO`
     with a non-literal contradictory premise (`∀x. (x > 10 && x < 5) => P(x)`).
     If `T076` sets `non_vacuous_domain: "not_required"` by default rather than
     requiring `"verified_witness"` for quantified conditional `SPO`s, the
     vacuous theorem could pass `certificate_validation: "valid"` and slip
     through as `"proven"`.
  2. When `T076` returns `certificate_validation: "invalid"` (`S9-01`) or
     `T311`/`T320` surfaces unresolved `commit_unknown` (`S9-09`), `T032` must
     emit a schema-2 `WOLIO-ASSURANCE-001` diagnostic with one of the 20 closed
     `reason` strings—yet none of the 20 closed strings names certificate
     invalidation or transactional uncertainty explicitly, forcing an implementer
     to guess between `evidence_missing`, `stage_not_run`, `input_malformed`,
     or inventing an unregistered 21st string (violating closed schema 2).
- **Blast radius:** Blocks exact schema-2 diagnostic `reason` serialization in
  `T032`/`T035`/`T076`/`T311` for `S9-01`/`S9-09`/`S9-10` and `non_vacuous_domain`
  strictness in `T076`/`T078` (`M07-F`). Does not block V1 core `M01`–`M02`
  frontend/executable tasks, but should be settled before `T035`/`T032` wire-DTO
  coding and before `M07-F` `T076`/`T078`.

#### Explicit resolution proposals (for coordinated Session 12 / pre-T035 amendment)

1. **For closed `reason` mapping:**
   - **Option A (Zero schema-2 diagnostic version bump):** Explicitly map
     `certificate_validation == "invalid"` / non-replayable solver trace to
     `WOLIO-ASSURANCE-003` (`input_malformed`) for the failed certificate check
     + `WOLIO-ASSURANCE-001` (`evidence_missing`) for the undischarged theorem
     obligation, and map unresolved `commit_unknown` / `rollback_failed` /
     ambiguous teardown to `WOLIO-ASSURANCE-001` (`evidence_missing`, carrying
     exact `commit_unknown` / `rollback_failed` / `cleanup_unknown` detail inside
     `wolio.evidence-envelope` v3 `adapter.financial_six_pillars.tx_outcomes` and
     `assessment.evidence.limitations`).
   - **Option B (Coordinated `diagnostic: 3` or versioned reason extension under
     `evidence: 3`):** Add explicit closed `reason` tokens (`certificate_invalid`,
     `vacuous_domain_unverified`, `outcome_uncertain`, `cleanup_uncertain`) tied
     strictly to negotiated `evidence: 3` (`"evidence-envelope-v3"`), keeping
     `diagnostic: 2` / `evidence: 2` byte-identical.
2. **For `non_vacuous_domain` in `wolio.verifier-receipt.v1`:**
   - Amend `EVIDENCE_AND_RELEASE_ACCEPTANCE` §3.4 explicitly so that
     `"not_required"` is valid **only** for quantifier-free ground propositions
     (zero universal quantifiers and zero conditional premises), while every
     quantified or premise-bearing `SPO` mandates `"verified_witness"` and
     automatically caps `outcome_assessment` at `"unknown"` whenever
     `non_vacuous_domain == "unknown"`.

---

### `C50-03` (`OPEN` — Product Constitution normative adoption & Revision 2.1 → 3.0 baseline-acceptance alignment)

#### Exact sources

| Source | Active text |
|---|---|
| [PREP-0028-product-constitution.md](../proposals/PREP-0028-product-constitution.md) & [DOCUMENT_AUTHORITY.md §16](../../.blueprint/DOCUMENT_AUTHORITY.md) | The 12-principle Wolio Product Constitution remains a non-normative draft in `.execution/proposals/PREP-0028-product-constitution.md` (`non-normatif, belum diadopsi`; `DOCUMENT_AUTHORITY` §16 states `The draft constitution is not adopted wholesale`), even though Sessions 2–11 (`ADR-015`–`ADR-025`) operationalized all 12 principles across the normative specifications. |
| [baseline-acceptance.md](../baseline-acceptance.md) & [task-status.md](../task-status.md) | `.execution/baseline-acceptance.md` still records `Revision 2.1, 2026-12-04: READY FOR OWNER REVIEW — NOT YET FROZEN` (`Design revision: 2.1`, `Decision: pending`), whereas `.blueprint/` is now the **Revision 3.0 documentation candidate** (`ADR-014`–`ADR-025`) and `T001` is `BLOCKED` on Revision 3.0 owner acceptance. |

#### Impact and required owner governance action

- Per global rules 2 and 5, preparation sessions must not silently adopt the
  Product Constitution or rewrite `.execution/baseline-acceptance.md` as
  accepted.
- During owner review of [OWNER_REVIEW_PACKAGE_REV3.md](../proposals/OWNER_REVIEW_PACKAGE_REV3.md),
  the project owner must explicitly decide:
  1. Whether to adopt the 12-principle Product Constitution normatively (e.g.,
     promoting it into `.blueprint/00-product/PRODUCT_CONSTITUTION.md` under
     `DOCUMENT_AUTHORITY.md` §2) or keep the principles embodied solely via
     `ADR-015`–`ADR-025`; and
  2. After resolving or explicitly scoping the open technical conflicts below,
     update `.execution/baseline-acceptance.md` to record an explicit
     **Revision 3.0** owner decision referencing the exact reviewed Git commit
     hash before unblocking `T001`.

---

## 2. Complete open-conflict inventory carried into Owner Review (4 technical + 1 governance)

| ID | Status | Scope / affected tasks | Original record | Blocks V1 core `M01`–`M07`? | Blocks declaring Owner Review Package complete/frozen? |
|---|---|---|---|---|---|
| `D12-02` | **`OPEN`** | V3 `M13` `T304` (`std::math::clamp` ordinary-mode fault vs fuzz-only `WOLIO-CONTRACT-002`) | [PREP-0027-final-audit-conflicts.md](PREP-0027-final-audit-conflicts.md) | No (V3 `T304` `clamp` only) | **Yes** |
| `C45-03` | **`OPEN`** | V3 `M13` `T306`/`T307` (`std::secret::to_bytes` vs `CORE_V3` §3 9-module inventory) | [PREP-0045-runtime-boundary-conflicts.md](PREP-0045-runtime-boundary-conflicts.md) | No (V3 `T306`/`T307` only) | **Yes** |
| `C50-01` | **`OPEN`** | V3 `M15` `T312` (`property` `where` `x > 10 && x < 5` line 80 `WOLIO-CONTRACT-001` vs line 55 `unknown`) | This record (`PREP-0050`) | No (V3 `T312` `where` unsatisfiability only) | **Yes** |
| `C50-02` | **`OPEN`** | `M03` `T032`/`T035`, `M07-F` `T076`/`T078`, `M14` `T311` (closed 20-token `DIAGNOSTIC_SPEC` `reason` mapping for `S9-01`/`S9-09`/`S9-10` + `non_vacuous_domain` admission rule) | This record (`PREP-0050`) | **Yes for `T035`/`T032` `evidence: 3` & `M07-F` `T076`/`T078`** (does not block `M01`–`M02`) | **Yes** |
| `C50-03` | **`OPEN` (Governance)** | Product Constitution adoption & `.execution/baseline-acceptance.md` Revision 2.1 → 3.0 owner decision | This record (`PREP-0050`) | **Yes (`T001` remains `BLOCKED`)** | **Yes** |

*(All 12+1 previously recorded conflicts — `PREP-0017`/`0020`/`0023`/`0026`,
`D12-01`, `C28-01`, `C28-02`, `C28-03`, `C30-01`, `C45-01`, `C45-02`, `C46-01`,
`C46-02`, `C47-01`, `C47-02`, `C48-01`, `C48-02`, and `C49-01` — remain
reconciled at candidate-design level with full audit history intact.)*

---

## 3. Revision 4.0 Session 1 governance addendum (`C50-03` closure & conflict schedule, `PREP-0051`, 2027-01-02)

Original Session 12 discovery records above are preserved verbatim as audit
history. Under owner-initiated Revision 4.0 Session 1
([PREP-0051.md](../reports/PREP-0051.md)):

1. **`C50-03` — CLOSED at blueprint specification level; owner baseline acceptance
   intentionally remains `PENDING`:**
   - Sub-item `C50-03(1)` (Product Constitution normative adoption) is **CLOSED**
     by promoting and upgrading the historical `PREP-0028` draft into normative
     [PRODUCT_CONSTITUTION.md](../../.blueprint/00-product/PRODUCT_CONSTITUTION.md)
     (Product Constitution v2, 14 articles) at the root of
     [DOCUMENT_AUTHORITY.md](../../.blueprint/DOCUMENT_AUTHORITY.md) §2 & §28,
     paired with master Revision 4.0 architecture
     [ADR-026](../../.blueprint/01-architecture/decisions/ADR-026-four-generation-deductive-and-baremetal-architecture.md).
   - Sub-item `C50-03(2)` (`.execution/baseline-acceptance.md` sign-off) is
     re-targeted from the superseded unfrozen Revision 3.0 candidate to the
     **Revision 4.0 candidate** (`V1 -> V2 -> V3 -> V4`). Per Global Rule 2,
     `.execution/baseline-acceptance.md` remains untouched (`pending`) and `T001`
     remains `BLOCKED` until owner review of `OWNER_REVIEW_PACKAGE_REV4.md`
     after Session 10.
2. **Remaining four technical conflicts stay explicitly `OPEN` in Session 1 for
   their scheduled technical sessions (zero silent semantic invention):**
   - **`C50-02` (`OPEN`):** Scheduled for **Session 3** (`ADR-028`,
     `wolio-kernel` non-vacuity rules & `DIAGNOSTIC_SPEC` closed `reason`
     mapping).
   - **`D12-02`, `C45-03`, and `C50-01` (`OPEN`):** Scheduled for **Session 5**
     (`ADR-030`, `CORE_V3` overhaul & witness/property alignment), followed by
     mandatory full verification at **Session 5A** before `CORE_V4` begins.

# PREP-0047 — Session 9 evidence-schema and release-gate documentation conflicts

Discovered 2026-12-29 during Session 9 (`Evidence, release, dan industrial
acceptance`). Per global rule 4, `.blueprint/DOCUMENT_AUTHORITY.md` §3, and
`.blueprint/04-tasks/EXECUTION_CONTRACTS.md` §2, these conflicts are recorded
with exact sources and explicit resolutions without silently erasing historical
prose or retroactively mutating closed Schema-1 / Schema-2 byte vectors.

---

## C47-01 — `ASSURANCE_INPUTS_V1.md` schema-1 `Requirement.gates` (3 values) and legacy 5-method limit versus `EVIDENCE_MODEL.md` `G1`–`G5` gate prose and Session 9 formal/industrial gates

### Exact conflicting sources

| Source | Active text |
|---|---|
| [ASSURANCE_INPUTS_V1.md (`Project input` & `Assurance descriptor`)](../../.blueprint/02-specifications/ASSURANCE_INPUTS_V1.md) | Line 88: `oracles: {..., method, ...}. Method is an EVIDENCE_MODEL method`. Line 90: `claims: {..., gate_roles:[string]}` (without enumerating the closed string set). Line 112: `Requirement.evidence: Sorted {method,stage,purpose}; enums from EVIDENCE_MODEL`. Line 113: `Requirement.gates: Sorted subset of before_effect, claim_verification, finalize` (3 strings only). |
| [EVIDENCE_MODEL.md (`Assurance evidence schema 2`)](../../.blueprint/02-specifications/verification/EVIDENCE_MODEL.md) and [ASSURANCE_PROTOCOL_V4.md (`Methods`)](../../.blueprint/02-specifications/protocol/ASSURANCE_PROTOCOL_V4.md) | States: `Gate roles are before_effect (G1), source_acceptance (G2), claim_verification and finalize (G3), toolchain_release (G4), application_deployment (G5). Gate = role, required_set_digest, status, eligible, reasons` and `Gate = {role, required_set_digest, status, eligible, reasons:[string]} uses EVIDENCE_MODEL statuses and the five gate roles there.` |
| [ASSURANCE_MODEL.md §2, §3, §7](../../.blueprint/02-specifications/verification/ASSURANCE_MODEL.md) and [ACCEPTANCE_MATRIX.md `S3-13`](../../.blueprint/05-quality/ACCEPTANCE_MATRIX.md) | Defines 10 assurance levels (`A01`–`A10`) and 9 logical assessment statuses (`proven`..`not_applicable`), forbids encoding `A05`–`A09` or `proven` inside closed schema-1/schema-2 legacy fields (`S3-13`), and requires a coordinated versioned input/evidence/protocol negotiation amendment before formal or extended-gate serialization. |

### Impact and explicit coordinated resolution (`ADR-023`)

- **Impact:**
  1. In `EVIDENCE_MODEL.md` schema 2, writing `"claim_verification and finalize (G3)"` while `ASSURANCE_INPUTS_V1.md` lists `"claim_verification"` and `"finalize"` as two distinct strings leaves ambiguous whether `Gate.role` in schema-2 `gates:[Gate]` has 5 or 6 string values.
  2. Closed `schema_version: 1` (`ASSURANCE_INPUTS_V1`) permits only 3 strings in `Requirement.gates` (`before_effect`, `claim_verification`, `finalize`) and only 5 legacy methods in `Requirement.evidence[].method` / `oracles[].method`, so schema-1 descriptors cannot directly name `A05`–`A09` formal methods or the five Session 9 industrial release/activation gates (`toolchain_release`, `package_release`, `production_adapter_activation`, `financial_deployment`).
- **Explicit coordinated resolution (`ADR-023` & `EVIDENCE_AND_RELEASE_ACCEPTANCE.md` §1):**
  1. **Preserve closed Schema 1 / Schema 2 untouched for backward compatibility (`A10-03`, `S3-13`):** In `policy: 1, contract: 1, evaluator: 1, evidence: 2`, `Requirement.gates` retains its exact 3-string set (`before_effect`, `claim_verification`, `finalize`), `method` retains the 5 legacy `EVIDENCE_MODEL` strings, and `claims[].gate_roles` / `Gate.role` use the exact 6-string closed set `{ "before_effect", "source_acceptance", "claim_verification", "finalize", "toolchain_release", "application_deployment" }`.
  2. **Coordinated versioned upgrade (`policy: 2, contract: 2, evaluator: 2, evidence: 3`):** Negotiated explicitly in `ASSURANCE_PROTOCOL_V4` via `"evidence-envelope-v3"` (and `"formal-assurance-v1"` when `A05`–`A09` are used), `policy: 2` / `contract: 2` extend `method` to the closed 12-kind `MethodKind` enum (`A01`–`A10`) and extend `Requirement.gates` / `claims[].gate_roles` / `Gate.role` to the closed 9-role `GateRole` set (`before_effect`, `source_acceptance`, `claim_verification`, `finalize`, `package_release`, `toolchain_release`, `production_adapter_activation`, `financial_deployment`, `application_deployment`). Mixed or unnegotiated versions fail closed (`WOLIO-ASSURANCE-003`).

---

## C47-02 — Unqualified `POST_REVIEW` wording in `T315` (and `T053` release-artifact prose) versus `ADR-014 C12-01` protected `T046` controller disposition and `M05` independence

### Exact conflicting sources

| Source | Active text |
|---|---|
| [T315-v3-industrial-benchmark-release.md](../../.blueprint/04-tasks/T315-v3-industrial-benchmark-release.md) (`Normative requirements` line 54, `Acceptance criteria` line 63) and [T053-native-build-parity.md](../../.blueprint/04-tasks/T053-native-build-parity.md) (`Normative requirements` lines 48–50) | `T315` states `zero pending or rejected POST_REVIEW records` and `unreviewed POST_REVIEW record... fails release verification` without distinguishing generator-writable `.wolio-log/` mirrors from `T046` protected controller dispositions; `T053` (`M05`, which does not depend on `M04` `T046`) states `POST_REVIEW changes that are still pending or rejected cannot produce a release artifact`. |
| [PREP-0027 D12-01](PREP-0027-final-audit-conflicts.md), [ADR-014 C12-01](../../.blueprint/01-architecture/decisions/ADR-014-assurance-workflow-and-roadmap-migration.md), [ASSURANCE_PROTOCOL_V4.md](../../.blueprint/02-specifications/protocol/ASSURANCE_PROTOCOL_V4.md), [DELIVERY_PLAN.md](../../.blueprint/06-project-management/DELIVERY_PLAN.md), and [T216-v2-release-distribution.md](../../.blueprint/04-tasks/T216-v2-release-distribution.md) | Establishes that `M05` (`T050`–`T053`) is independent of `M04` (`T040`–`T047`), that checkout `.wolio-log/` is a non-authoritative mirror writable by the workspace user/generator, and that `G4-TOOLCHAIN` release packaging (`T074`, `T216`, `T315`) validates `POST_REVIEW` `accepted` dispositions strictly from the **protected `T046` authority controller**, rejecting forged `.wolio-log/` `accepted` logs. |

### Impact and explicit resolution (`ADR-023`)

- **Impact:** `T074` and `T216` were explicitly reconciled to require `T046` protected controller `POST_REVIEW` dispositions, whereas `T315` retained the older pre-`C12-01` unqualified wording and `T053` mentioned release-artifact `POST_REVIEW` blocking inside `M05` (which runs independently of `M04`). An implementer reading `T315` or `T053` in isolation could mistakenly read `.wolio-log/` or introduce an illegal `M05 -> M04` crate dependency.
- **Explicit resolution:** Retain `T315` and `T053` historical body lines intact (Rule 5) and append explicit 10-element `ADR-020` Session 9 `Revision` sections to both `T315-v3-industrial-benchmark-release.md` and `T053-native-build-parity.md`: `M05` `T053` (`wolio build` local native compilation and differential parity) stays independent of `M04` (`wolio-agent`), while `G4-TOOLCHAIN` release artifact publication (`T074`, `T216`, `T315`) verifies `POST_REVIEW` dispositions exclusively through the protected `T046` controller, rejects forged `.wolio-log/` entries, emits `RELEASE_EVIDENCE.json` (`wolio.release-gate-receipt.v1`), and preserves open benchmark repair-ceiling alignment `C46-02` for Session 10/11.

---

## Inherited open conflicts preserved

- **[PREP-0027 D12-02](PREP-0027-final-audit-conflicts.md):** `T304` `std::math::clamp` ordinary-mode invalid-range fault vs fuzz-only `WOLIO-CONTRACT-002` remains `OPEN`.
- **[PREP-0045 C45-01, C45-02, C45-03](PREP-0045-runtime-boundary-conflicts.md):** `C45-01` (`T302` stale `bounded for loop` prose), `C45-02` (`T308` 9-effect list vs `CORE_V3` 11 effects), and `C45-03` (`T306` `std::secret::to_bytes` vs `CORE_V3` §3 module inventory) remain `OPEN`.
- **[PREP-0046 C46-01, C46-02](PREP-0046-agent-protocol-conflicts.md):** `C46-01` (`MUTATION_SCHEMA_V1` §7 illustrative `detail_path` string vs `m-<sha256>.json` rule) and `C46-02` (MCTS `max_exploration_nodes` default 16 vs `BENCHMARK_PLAN`/`T060`/`T061`/`T215`/`T315` `"maximum three repair attempts"` ceiling, next addressed in Session 10/11) remain `OPEN`.

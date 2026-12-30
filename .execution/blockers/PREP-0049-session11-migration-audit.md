# PREP-0049 — Session 11 roadmap migration and contract-completeness conflict ledger

Recorded 2026-12-29 during Session 11 (`Roadmap, task contract, dan migrasi`).
Per global rule 4, `.blueprint/DOCUMENT_AUTHORITY.md` §3, and
`.blueprint/04-tasks/EXECUTION_CONTRACTS.md` §2, this record tracks every
conflict reconciled at candidate-design level without semantic invention
(`C45-01`, `C45-02`, `C46-01`, `C49-01`) alongside the two genuine open V3
semantic conflicts (`D12-02`, `C45-03`) preserved `OPEN` for coordinated
language/standard-library amendment and Session 12 owner review.

---

## 1. Session 11 candidate-resolved non-semantic conflicts (`ADR-025` `S11-02`)

| ID | Original record | Resolution adopted (zero new language semantics) | Affected files |
|---|---|---|---|
| `C45-01` | [PREP-0045-runtime-boundary-conflicts.md](PREP-0045-runtime-boundary-conflicts.md) | `T302` stale `for (item in src with acc...)` / `bounded for loop` prose superseded in place (`ADR-020` Session 11 revision) by `CORE_V2` §2 finite `Stream::fold` (`Stream::range(0, 10000).fold(...)`), matching `ADR-014 C12-01` on `T216`. | `T302-cow-refcount-collections.md`, `PREP-0045-runtime-boundary-conflicts.md` |
| `C45-02` | [PREP-0045-runtime-boundary-conflicts.md](PREP-0045-runtime-boundary-conflicts.md) | `T308` `[capabilities].allowed_effects` validation recognizes all 11 external effects already normative in `CORE_V3` §5 (adding `"Actor::Spawn"` and `"Actor::Send"` alongside already-pre-registered `"Db::Query"`, `"Db::Tx"`, `"Wasi::Call"`), while `T320` retains actor AST/typing/runtime/supervision ownership. | `T308-capability-gated-time-fs-net.md`, `T320-actor-runtime-supervision.md`, `PREP-0045-runtime-boundary-conflicts.md` |
| `C46-01` | [PREP-0046-agent-protocol-conflicts.md](PREP-0046-agent-protocol-conflicts.md) | `MUTATION_SCHEMA_V1.md` §7 line 199 illustrative `detail_path` aligned to the sole normative `".wolio/context/modules/m-<64-lowercase-hex-sha256>.json"` formula defined in `LOCAL_PROTOCOL_V1` §3 and `MUTATION_SCHEMA_V1` §7. | `MUTATION_SCHEMA_V1.md`, `T040`, `T044`, `PREP-0046-agent-protocol-conflicts.md` |
| `C49-01` | Discovered in Session 11 full blueprint & 78-task audit | Reconciled non-normative mirror/index drift and 73 contracts missing explicit Session 11 fields (`limitations`, `external prerequisites`, `excluded owner`, `diagnostic/response`, `positive`/`negative acceptance`, `evidence`, or `semantic scope`): fixed `V2-TASKS.md` non-immediate `Blocks` mirrors on `T204`/`T205`; added structured summary blocks for `T025`/`T035`/`T036`/`T046`/`T047` and updated `T061`/`T062` 7-arm `r4` headers in `V1-TASKS.md`; updated `ACCEPTANCE_MATRIX.md` `A11-02` `"no routine code review"` → `"zero human code review"`; updated `README.md`, `MAP.md`, `blueprint.md`, `GLOSSARY.md`, and `07-ai-context/GETTING_STARTED.md` (`Revision 1.4` → `Revision 3.0 documentation candidate`, removed `"mocks"` and `"routine generated code review"`); normalized all 78 standalone contracts to explicit 12-element compliance. | All affected contracts, indexes, and overview mirrors listed in `PREP-0049.md` |

---

## 2. Genuine open V3 semantic conflicts explicitly preserved `OPEN` (`ADR-025` `S11-03`)

Per Rule 4, neither conflict below is silently resolved by Session 11 because
both require selecting public V3 language/standard-library behavior not settled
in `CORE_V3.md`:

1. **`D12-02` (`OPEN` — `T304` `std::math::clamp` invalid-range behavior vs fuzz-only `WOLIO-CONTRACT-002`):**
   - *Source:* [PREP-0027-final-audit-conflicts.md](PREP-0027-final-audit-conflicts.md).
   - *Dispute:* `T304` specifies `clamp(x: Int, lo: Int, hi: Int) -> Int` faulting with `WOLIO-CONTRACT-002` on `lo > hi`, whereas `CONTRACT_DESIGN` §4 and `DIAGNOSTIC_SPEC` restrict `WOLIO-CONTRACT-002` to fuzz-only nested preconditions (never evaluated in ordinary `run`/`test`/`build`).
   - *Required owner/contract-owner decision:* Select one coordinated V3 amendment (e.g., typed `Result<Int, MathError>` vs mandatory intrinsic `WOLIO-RUNTIME-001` trap vs refined range parameter) and synchronize `CORE_V3`, `CONTRACT_DESIGN`, `DIAGNOSTIC_SPEC`/`EVIDENCE_MODEL`, `IMPLEMENTATION_SPECIFICATION_V3`, `T304`, and `V3-STD` fixtures.
   - *Blast radius:* Blocks dependent `T304` `clamp` implementation decisions only; does not block V1 (`M01`–`M07`), optional `M07-F`, V2 (`M08`–`M11`), or unrelated V3 tasks.
2. **`C45-03` (`OPEN` — `T306` `std::secret::to_bytes` vs `CORE_V3` §3 9-module `std::*` inventory):**
   - *Source:* [PREP-0045-runtime-boundary-conflicts.md](PREP-0045-runtime-boundary-conflicts.md).
   - *Dispute:* `T306` names `std::secret::to_bytes(Secret<String>) -> Secret<Bytes>` (`effects [Secret::Use]`) needed to feed `T307` `std::crypto::hmac_sha256`, whereas `CORE_V3` §3 and `IMPLEMENTATION_SPECIFICATION_V3` §3.2 register only 9 `std::*` modules omitting `std::secret`.
   - *Required owner/contract-owner decision:* Choose between Option A (`std::env::read_secret_bytes` / `std::env::secret_to_bytes` or builtin `Secret::to_bytes` preserving the 9-module table) and Option B (registering `std::secret` as the 10th V3 builtin module in `CORE_V3` §3 and `IMPLEMENTATION_SPECIFICATION_V3` §3.2).
   - *Blast radius:* Blocks `Secret<String> -> Secret<Bytes>` module-path implementation in `T306`/`T307` only; does not block V1, optional `M07-F`, V2, or unrelated V3 tasks.

Both open conflicts must be surfaced prominently in Session 12's adversarial
audit and owner review package; Session 12 must not declare the owner review
package complete, frozen, or implementation-ready while `D12-02`, `C45-03`, or
owner baseline acceptance remain unresolved.

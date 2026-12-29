# ADR-021 — Industrial runtime boundaries, financial semantics, and external-world enforcement

- **Status:** Revision 3.0 documentation candidate; owner baseline acceptance pending
- **Date:** 2026-12-28
- **Scope:** Session 7 runtime, financial-workload, and external-world assurance architecture
- **Normative specification:** [INDUSTRIAL_RUNTIME_AND_EXTERNAL_BOUNDARY.md](../../03-implementation/INDUSTRIAL_RUNTIME_AND_EXTERNAL_BOUNDARY.md)

## Context

Sessions 1–6 (reconciled in [PREP-0044](../../../.execution/reports/PREP-0044.md))
established strict zero human code review ([ADR-015](ADR-015-business-authority-and-machine-trust.md)),
the ten-level assurance ladder ([ADR-016](ADR-016-assurance-ladder-and-formal-claims.md)),
thirteen protected semantic obligation categories ([ADR-017](ADR-017-semantic-obligation-model.md)),
compiler-derived Structured Proof Obligations ([ADR-018](ADR-018-language-assurance-surface.md)),
and the `CheckedWolioIr` / independent verifier pipeline ([ADR-019](ADR-019-checked-ir-proof-architecture.md)).

While [ADR-012](ADR-012-financial-semantics-and-failure-boundaries.md),
[ADR-013](ADR-013-systems-ai-extension-boundaries.md), and
[EXECUTION_TRUST_V1](../../03-implementation/EXECUTION_TRUST_V1.md) define core
financial, systems, and host-isolation primitives, industrial deployment without
human code review requires a single, non-overlapping boundary specification across
twenty-one runtime/external operational domains and six high-risk financial claim
areas so an AI agent, compiler, runtime, or adapter can never launder a local
check into an external durability, isolation, or business guarantee.

## Decisions

| Entry | Prior boundary / gap → Session 7 candidate rule | Sole authority & compatibility | Owning tasks (`ADR-020` in-place) |
|---|---|---|---|
| `S7-01` Four-plane partition | Distributed prose across language/runtime/adapter docs → explicit four-plane partition separating **(1) Language/Compiler** (`A01`/`A02`, plus optional `M07-F` `A05`–`A09` within formal model bounds), **(2) Runtime & Host Launcher** (`A03`, `T025`/`wolio-runtime`), **(3) Adapter / Database / External Service & Independent Oracle** (`A10`), and **(4) Human Business Authority** (`H` via `P`, `T046`/`T047`). No plane may certify claims belonging to another plane. | `INDUSTRIAL_RUNTIME_AND_EXTERNAL_BOUNDARY` §1; `ASSURANCE_MODEL`; `EXECUTION_TRUST_V1`. No new source syntax or wire version. | `T025`, `T052`, `T205`, `T302`, `T306`, `T308`–`T311`, `T318`, `T320` (consuming `T032`/`T036`/`T046`). |
| `S7-02` Twenty-one runtime & external contracts | Individual task rules for resources, transactions, actors, WASI, I/O, secrets, quotas, and cleanup → unified operational contract covering `resource ownership`, `transaction scope`, `rollback`, `rollback_failed`, `commit`, `commit_unknown`, `retry identity`, `idempotency`, `crash recovery`, `actor restart`, `message delivery`, `supervision`, `database isolation`, `schema migration`, `secrets`, `HTTP/network`, `filesystem`, `time`, `WASI/WIT`, `quotas`, and `cleanup`. Unavailable enforcers, unconfirmed rollback/commit, or ambiguous cleanup yield `fail`, `unknown`, `not_run`, or `blocked`—never `pass`. | `INDUSTRIAL_RUNTIME_AND_EXTERNAL_BOUNDARY` §2 & §4; `CORE_V3`; `EVIDENCE_MODEL`. Language/ABI/data/protocol compatibility axes remain independent. | `T025` (host/quotas/cleanup), `T052`/`T302` (ABI/refcount/CoW), `T306` (secrets/provenance), `T308` (time/fs/net), `T309` (schema/sandbox/migration), `T310`–`T311` (resource/tx), `T316`–`T319` (WASI/WIT), `T320` (actors/supervision). |
| `S7-03` Six-pillar financial anti-overclaim rule | `ADR-012` financial primitives without a single conjunctive claim checklist → universal claims are strictly forbidden for **(1) ledger balance (`saldo ledger`)**, **(2) `exactly-once`**, **(3) `payment success`**, **(4) `rollback external effect`**, **(5) `currency policy`**, and **(6) `reconciliation`**. Every admissible claim in any of these six areas must bind all six pillars to the active tuple/epoch: **`policy`**, **`adapter`**, **`durable identity`**, **`retention rule`**, **`isolation rule`**, and **`independent oracle`**. Missing, stale, or mismatched pillars leave the obligation `unknown`/`not_run`/`blocked` and close the affected gate (`G1`–`G5`). | `INDUSTRIAL_RUNTIME_AND_EXTERNAL_BOUNDARY` §3; `ADR-012`; `CONTRACT_DESIGN`; `EVIDENCE_MODEL`; `RELEASE_CRITERIA`. Closed schema-1/schema-2/profile-4 payloads remain unchanged. | `T205` (unitless `Decimal`), `T035`/`T036` (policy/provider/required-set), `T032` (evidence tuple), `T309`/`T311`/`T320` (supporting adapter/tx/actor fixtures); concrete production banking/chain adapters remain external workload prerequisites. |
| `S7-04` Conflict preservation & non-invention | Latent task-vs-spec wording mismatches in `T302`, `T306`, `T308` alongside `D12-02` (`T304`) → record exact conflicts `C45-01`, `C45-02`, and `C45-03` in `.execution/blockers/` with explicit resolution proposals without silently rewriting historical contract rules or inventing new syntax/modules. | `DOCUMENT_AUTHORITY` §3; `ADR-020`. Zero silent semantic changes. | `T302` (`C45-01`), `T308` (`C45-02`), `T306` (`C45-03`), `T304` (`D12-02` retained `OPEN`). |

## Key architectural boundaries

1. **Language & formal proof boundary (`Plane 1`):** Static checks and optional
   `M07-F` (`T075`–`T079`) proofs establish properties of closed Wolio types,
   effects, linear handles, finite streams, and explicitly bounded models only.
   Neither refinement types, pure-function deductive proofs, `VerifiedWolioIr`
   (`T050`), nor `CheckedWolioIr` (`T075`) prove database isolation, cross-record
   ledger conservation, external payment settlement, crash durability, or WASI
   component business correctness.
2. **Runtime & host isolation boundary (`Plane 2`):** `T025` and `wolio-runtime`
   enforce pre-effect OS isolation, positive quotas, dynamic refinement/decode
   guards, checked numeric traps, secret redaction/zeroization, deterministic
   lexical resource/refcount/WIT drops, sequential actor mailboxes, monotonic
   supervision windows, adapter savepoint dispatch, and `finally` teardown with
   a durable recovery janitor. Runtime isolation cannot undo an emitted external
   effect, resolve `commit_unknown` without durable adapter lookup, or provide
   cross-process database serialization.
3. **Adapter, database, and oracle boundary (`Plane 3`):** External correctness
   requires a named supporting adapter and durable store enforcing pre-commit
   constraints across every commit/retry/fallback/actor path, declared concurrent
   isolation (`Serializable` + canonical locking or same-snapshot `CAS`), unique
   durable `(tenant, operation_namespace, operation_id, payload_digest)` identity
   with session fencing, explicit schema-versioned migration/replay rules, and
   verification against an independent behavioral oracle (`O`) in Stage 2
   ephemeral integration (`T309`) and target environment checks (`G5`).
4. **Human business authority boundary (`Plane 4`):** Humans never inspect source
   code, ASTs, diffs, SQL, or patches. Humans decide business intent, currency
   and rounding policy, limits, authorization scope, deduplication retention `H`,
   PII/audit retention conflict resolution, reconciliation escalation policy,
   RPO/RTO objectives, capability/quota escalations (`HUMAN_REQUIRED`), public
   distribution disposition (`POST_REVIEW`), and `G5` deployment permission via
   `T046`/`T047`.

## Non-decisions and compatibility

- No compiler, runtime, adapter, database, WASI engine, actor scheduler, or
  benchmark is implemented or executed by this amendment.
- No `Tnnn` live status is changed and owner baseline acceptance is not asserted.
- No new keyword, universal `Money` type, built-in distributed outbox/idempotency
  daemon, automatic schema migration, native C-FFI fallback, or closed wire key
  is introduced. Formal wire-schema serialization remains deferred to Session 9.
- Workload-specific production payment, ledger database, or cryptocurrency chain
  adapters remain unallocated external prerequisites until owner workload
  selection; `T311` is not silently expanded into a vendor bank or chain daemon.

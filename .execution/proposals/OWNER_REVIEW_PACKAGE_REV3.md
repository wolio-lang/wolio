# Wolio Revision 3.0 — Draft Owner Review Package

> **REVIEW STATUS: DRAFT — INCOMPLETE / NOT FROZEN / NOT IMPLEMENTATION-READY**
>
> - **Date:** 2026-12-30 (Session 12 — `PREP-0050`)
> - **Audited candidate:** Revision 3.0 documentation candidate (`ADR-005`–`ADR-025`, 78 tasks, 88 immediate DAG edges, 14 core crates + 1 optional `M07-F` crate)
> - **Live execution status:** `T001` is `BLOCKED`; `T002`–`T320` (77 tasks) are `PLANNED`; **zero** tasks are `READY`; **zero** compiler, runtime, verifier, solver, adapter, benchmark, release, or deployment code exists or has been executed.
> - **Why this package is NOT marked complete, frozen, or implementation-ready:**
>   1. **Four technical specification conflicts remain `OPEN`:** `D12-02` (`T304` `std::math::clamp`), `C45-03` (`T306` `std::secret::to_bytes`), `C50-01` (`T312` `property` `where` unsatisfiability), and `C50-02` (`DIAGNOSTIC_SPEC` closed 20-token `reason` mapping for `S9-01`/`S9-09`/`S9-10` + `wolio.verifier-receipt.v1` `non_vacuous_domain` admission predicate).
>   2. **Governance & baseline acceptance remain `PENDING` (`C50-03`):** `.execution/baseline-acceptance.md` still records Revision 2.1 pending, and the 12-principle Product Constitution remains an un-adopted draft in `.execution/proposals/PREP-0028-product-constitution.md`.
>   3. **Owner product, budget, license, formal-tool, and workload-adapter decisions remain `OPEN`** (§11 below).
> - **Companion audit report:** [PREP-0050.md](../reports/PREP-0050.md) (14-scenario adversarial audit `A12R-01`–`A12R-14` and exit-reconciliation matrix) and [PREP-0050-session12-adversarial-audit-conflicts.md](../blockers/PREP-0050-session12-adversarial-audit-conflicts.md).

---

## Executive summary

Wolio is redesigned across Sessions 1–11 (`PREP-0028`–`PREP-0049`, `ADR-014`–`ADR-025`)
into an industrial-grade programming language, protocol, verification, and
assurance architecture for **professional vibe coding without human code review**:

> **Business Intent → Protected Policy & Requirement Graph → Autonomous Agent
> Implementation & Proof Attempts → Independent Machine Assurance (Compiler,
> Runtime, Independent Verifier, Adapters, Oracles, Evidence Engine) →
> Machine-Enforced Industrial Release & Separate Operator Deployment.**

Humans define business intent, facts, policy, risk appetite, operating limits,
jurisdiction, and authorization. Humans **never** inspect generated source code,
diffs, ASTs, or patches, never waive failing tests, and never certify technical
correctness. AI agents generate, repair, test, attempt formal proofs, and
explain residual uncertainty. Trusted, principal-separated machine components
ensure agents cannot delete obligations, weaken oracles, alter policy without
authority, launder evidence, or promote `unknown`/`not_run`/`fail` into `pass`.

---

## 1. Product Constitution

- **Source:** Draft [PREP-0028-product-constitution.md](PREP-0028-product-constitution.md) (Session 1); operationalized across [ADR-015](../../.blueprint/01-architecture/decisions/ADR-015-business-authority-and-machine-trust.md)–[ADR-025](../../.blueprint/01-architecture/decisions/ADR-025-roadmap-task-contracts-and-revision-3-migration.md).
- **Governance status (`C50-03`):** Currently **non-normative draft** awaiting explicit owner decision on normative promotion into `.blueprint/00-product/`.

The twelve non-negotiable product principles:

1. **No human code review:** The acceptance workflow never asks humans to read
   source, diffs, ASTs, or patches; technical failures trigger autonomous repair,
   explicit `unsupported`, or a blocked gate—never human code review as fallback.
2. **Human business authority only:** Humans supply business goals, facts,
   policy, risk appetite, operating limits, jurisdiction, capability/distribution
   consequences, and deployment authority—never proof predicates or technical
   sign-offs.
3. **Machine-enforced implementation acceptance:** Trusted machine mechanisms
   alone decide whether an implementation satisfies all applicable obligations.
   Business approval never converts a technical failure or `unknown` into `pass`.
4. **Requirements survive implementation:** Requirements (`req_`), expected
   logical roots (`root_`), protected obligations (`obl_`), policies, and
   independent oracles live outside generator-writable source. Deleting symbols,
   tests, dependencies, or manifest pointers never erases an obligation.
5. **Contract-first boundaries remain mandatory:** Nominal/refinement types,
   closed algebraic enums, explicit `errors`/`effects`/`dependencies`,
   `[capabilities]`, linear resources, and quotas stay mandatory; optional
   `requires`/`ensures` stay fuzz-only; unsupported targets/syntax fail closed;
   Context Spine v2 stays rebuildable technical navigation only.
6. **Business dialogue, never technical abdication:** Questions state scope,
   requirement revision, factual source, finite typed options, operational
   consequences, and why current authority is insufficient. Valid answers and
   active delegations are reused; missing tools/runtimes/solvers are reported as
   technical limitations (`unsupported` / `configuration_failure`), not code-review prompts.
7. **Explicit proof boundary:** Every assurance claim names all seven dimensions
   (obligation/revision, enforcer, method, scope, TCB, input snapshot, and
   admitted evidence) plus limitations; unqualified `"verified"` or `"certified"`
   claims are rejected.
8. **No evidence laundering:** Hashes, signatures, schema validity, seeds, Critic
   agreement, agent stdout, or prose summaries never become execution or proof
   results. Evidence comes solely from allowlisted isolated producers bound to
   complete immutable input snapshots.
9. **Unknown blocks required gates:** Missing, stale, failed, `disproven`,
   `not_run`, `blocked`, or `unknown` required children block their gate.
   Timeout is not a counterexample; zero valid fuzz samples is `unknown`;
   exclusions require closed-fact `not_applicable` derivation.
10. **External business correctness requires a production enforcer:** Cross-record
    ledger balance, concurrent database isolation, durable idempotency, and
    reconciliation require installed fail-closed `A10` production adapters,
    DDL/ACL constraints, and independent oracles covering all commit/retry/
    fallback/recovery/actor paths.
11. **Machine-enforced release gate:** Pre-effect admission (`G1`), source
    acceptance (`G2`), claim verification/`finalize` (`G3`), package/toolchain
    release (`G4-PACKAGE` / `G4-TOOLCHAIN`), and production adapter activation /
    financial deployment (`G5-ADAPTER` / `G5-FINANCIAL`) are strictly separate,
    non-substitutable gates.
12. **Bounded claims and accountable evolution:** Compiler soundness, verifier
    soundness, policy completeness, and external service truth are explicit
    TCB/assumption boundaries, never implied by brand names; failure history and
    decision lineage remain append-only.

---

## 2. Trust Model

- **Normative owners:** [ADR-015](../../.blueprint/01-architecture/decisions/ADR-015-business-authority-and-machine-trust.md), [EXECUTION_TRUST_V1.md](../../.blueprint/03-implementation/EXECUTION_TRUST_V1.md), [APPROVAL_MATRIX_V1.md](../../.blueprint/02-specifications/protocol/APPROVAL_MATRIX_V1.md), [ASSURANCE_PROTOCOL_V4.md](../../.blueprint/02-specifications/protocol/ASSURANCE_PROTOCOL_V4.md).

### 2.1 Thirteen-actor boundary matrix

| Role | Actor | Permitted scope & outputs | Hard prohibitions | Verified by / residual TCB |
|---|---|---|---|---|
| `H` | Human business authority | Business intent, facts, policy, risk, jurisdiction, capability/distribution consequences, `G5` deployment consent | Never inspects code/diffs/patches, never waives failed/`unknown`/`not_run` checks, never certifies proofs | Authenticated by `P` (`T046`); business-fact completeness remains assumption |
| `A` | AI generator agent | Candidate source, plans, candidate tests, untrusted proof attempts, business proposals | Cannot write `P`/`O`/`E`/`L` stores, adopt/weaken policy, substitute oracles, delete obligations, or self-certify evidence | Checked by `P`, `T025` launcher/collector, `K`/`I`/`V`/`R`/`D`/`O`/`E` |
| `C` | AI critic / planner | Adversarial `property`/test proposals, counterexamples, attributed findings | Cannot self-approve `A`, adopt policy, or claim universal oracle independence if sharing model/prompt | Collector/`E` checks independence lineage (`C != A`); `K`/`I`/`O`/`V` check claims |
| `P` | Policy authority controller (`T046`) | Principal-separated CAS adoption, exact delegation, revocation, monotonic `authority_epoch`, Ed25519 `<=24h` single-use approvals, protected `POST_REVIEW` ledger | Never infers choice from ambiguous text, never exposes arbitrary signing or test-waiver records, never erases history | Checked by `T035`/`T036` and all gates; OS ACLs, keys, and freshness clock are TCB |
| `K` | Compiler (`T002`–`T031`, `T051`) | Deterministic parsing, typing, refinements, sets, static checks, lowering emission | Never claims all-input business proof, changes policy, or uses meaning-changing lowering fallback | Checked by `I`, `E`, differential fixtures (`T053`), optional `T079` |
| `I` | Checked-IR verifier (`T050`, `T075`) | Structural SSA `VerifiedWolioIr` (`T050`) and canonical `CheckedWolioIr`/`SPO`/artifact admission (`T075`) | Never claims semantic preservation or database correctness; never accepts self-certified flags | Consumed by backend & `V` (`T076`); verifier implementation is TCB |
| `V` | Independent proof verifier (`T076`–`T079`) | Isolated-process replay under `T025` emitting `wolio.verifier-receipt.v1` + method-specific TCB manifest | Never accepts raw solver stdout, corrupt/unbound/stale certificates, or discharges external `A10` assumptions | Checked by collector/`E`; pinned kernel/solver & VC semantics are explicit TCB |
| `R` | Runtime (`T025`, `T024`, `T052`, `T302`, `T318`, `T320`) | Pre-effect OS isolation, quotas, dynamic guards, arithmetic traps, WASI/actor isolation, handle fencing, `finally` janitor | Never expands quotas, skips guards on fallback, or rewrites `commit_unknown` to failure | Verified by launcher/collector/`E` and bypass/teardown fixtures; OS/runtime are TCB |
| `D` | Adapter (`T309`, `T311`, `T318`, external) | Typed external boundary, installed guard dominance, 5-outcome classification, schema-versioned replay | Never expands tenant/lease, hides `rollback_failed`/`commit_unknown`, or claims distributed rollback/`exactly-once` | Checked by `X` constraints, `O`, Stage 2 collector/`E`; adapter coverage is TCB |
| `X` | Database / external service | Durable commit/reject, declared isolation (`Serializable`/`CAS`), DDL/ACL, native logs | Never supplies policy adoption, deployment authority, or whole-app proof | Reconciled by `D` and verified by independent `O` & Stage 2 harness |
| `O` | Independent oracle | Protected business expectations & reference checks adopted outside `A`'s write scope | Never derived from `A`'s implementation output; never self-declared independent | Adopted via `P`; lineage verified by `E`; oracle completeness stays explicit limit |
| `E` | Evidence aggregator (`T032`) | Sole schema-1/2/3 normalizer, 24-cause invalidation, exact-closure reuse, precedence aggregation | Never invents runs, drops failed children, averages failures, relabels fuzz/static as `proven`, or imports `wolio-assurance` | Recomputed by `L`/`finalize`; pinned collector & `T032` are TCB |
| `L` | Release controller (`T074`/`T216`/`T315`, external `G5`) | `G4-TOOLCHAIN` / `G4-PACKAGE` receipts; separate external operator `G5` activation/deployment | Never accepts pending/rejected/forged `.wolio-log/` `POST_REVIEW`, waives technical failure, or infers `G5` from `G4` | Audited via immutable `wolio.release-gate-receipt.v1`; host/admin are TCB |

### 2.2 Five absolute agent prohibitions

No AI agent (`A` or `C`) may ever:
1. Modify or adopt business policy to make candidate code pass;
2. Replace an oracle with expectations derived from its own implementation;
3. Erase a requirement by deleting a symbol, test, package, or manifest pointer;
4. Mutate `fail`, `disproven`, `unknown`, `blocked`, or `not_run` into `pass`;
5. Claim formal `proven` merely because tests, fuzzing, schemas, or IR checks pass.

---

## 3. Assurance Ladder

- **Normative owners:** [ADR-016](../../.blueprint/01-architecture/decisions/ADR-016-assurance-ladder-and-formal-claims.md), [ASSURANCE_MODEL.md](../../.blueprint/02-specifications/verification/ASSURANCE_MODEL.md), [EVIDENCE_AND_RELEASE_ACCEPTANCE.md](../../.blueprint/02-specifications/verification/EVIDENCE_AND_RELEASE_ACCEPTANCE.md) §2.2.

Assurance is a **conjunctive vector of scoped obligations**, never a single
score or maximum level: proving a pure function (`A08`) never discharges a
mandatory runtime guard (`A03`) or concurrent database constraint (`A10`).

| Level | Method | Handles | Cannot establish | Max positive `evidence: 3` status | Tool unavailable |
|---|---|---|---|---|---|
| `A01` | Parsing / well-formedness | Grammar, tokens, UTF-8, clause shapes | Type safety, behavior, transition legality | `static_check: "checked"`, `assessment: null` | `not_run` / `unknown` |
| `A02` | Static types, refinements, errors, effects, capabilities | Nominal membership, constant refinements, exhaustive sets | Dynamic runtime inputs, cross-record ledger balance | `static_check: "checked"`, `assessment: null` | `not_run` / `unknown` |
| `A03` | Mandatory runtime guard | Dynamic `R::try_from`, checked arithmetic, WIT decode, linear drop, quotas | Universal input success, external ACID, optional clauses | `assessment: "runtime_enforced"` (all-path coverage required) | `not_run` / `unknown` |
| `A04` | Property testing & adversarial fuzzing | Sampled input-output relations, shrunk counterexamples (`VERIFY-002`/`FUZZ-001`) | Universal proof, unsampled schedules, production enforcement | `assessment: "tested"` (`valid > 0`, `O != A`, `cleanup == pass`) | `not_run` / `unknown` |
| `A05` | Bounded exhaustive checking | All states/inputs within an explicit finite domain/bound | Unbounded domains, unmodeled schedules | `assessment: "tested"` or `"model_checked"` (never `"proven"`) | `not_run` / `unknown` |
| `A06` | Model checking state/actor/transaction (`T077`) | Finite reachability, invariants, temporal properties with explicit fairness | Live model-to-production correspondence, real DB isolation | `assessment: "model_checked"` (never `"proven"`) | `not_run` / `unknown` |
| `A07` | Deductive proof with proof obligations (`T078`) | Relational arithmetic, frames, termination under explicit logic/semantics | Unstated premises, business intent, unmodeled DB/service | `assessment: "proven"` (conditional; requires `T076` replay) | `not_run` / `unknown` |
| `A08` | Proof-certificate verification by trusted kernel (`T076`/`T078`) | Independent minimal-kernel replay of exact theorem & premise closure | VC-generator/spec adequacy, OS/hardware, external premises | `assessment: "proven"` (exact checked theorem only) | `not_run` / `unknown` |
| `A09` | Translation validation / verified lowering (`T079`) | Exact per-artifact `CheckedWolioIr` ↔ emitted `.ll` semantic preservation | Universally verified compiler; unchecked `clang`/linker/OS | `assessment: "proven"` (exact checked pair only) | `not_run` / `unknown` |
| `A10` | External adapter / database / oracle enforcement (`T309`/`T311`/external) | Installed ledger/DDL/ACL/isolation/idempotency constraints & live Stage 2 traces | Universal external truth without all 6 financial pillars or `G5` | `assessment: "runtime_enforced"` + `"tested"` | `not_run` / `unknown` / `blocked` |

- **Nine closed logical assessment statuses:** `proven`, `disproven`, `tested`,
  `runtime_enforced`, `model_checked`, `unknown`, `not_run`, `blocked`,
  `not_applicable`. Kept strictly distinct from legacy `evidence: 2` execution
  statuses (`pass`, `fail`, `not_run`, `unknown`).
- **Seven mandatory claim dimensions:** Every claim MUST name `(1) obligation/
  revision, (2) enforcer, (3) method, (4) scope, (5) trusted base, (6) input
  snapshot, (7) admitted evidence` + explicit limitations.

---

## 4. Semantic Obligation Model & Language Assurance Surface

- **Normative owners:** [ADR-017](../../.blueprint/01-architecture/decisions/ADR-017-semantic-obligation-model.md), [ADR-018](../../.blueprint/01-architecture/decisions/ADR-018-language-assurance-surface.md), [SEMANTIC_OBLIGATION_MODEL.md](../../.blueprint/02-specifications/SEMANTIC_OBLIGATION_MODEL.md), [LANGUAGE_ASSURANCE_MODEL.md](../../.blueprint/02-specifications/LANGUAGE_ASSURANCE_MODEL.md).

### 4.1 Thirteen protected obligation categories (`obl_`)

Every obligation receives a canonical protected identity `obl_<sha256>`
(stored by `T023`, normalized by `T036`, projected into `SPO` `wolio.spo.v1`
by `T075`) across thirteen categories:
1. `value_local`, 2. `nominal_refinement`, 3. `pure_relational`,
4. `arithmetic_numeric`, 5. `termination`, 6. `error_effect`,
7. `state_transition`, 8. `ownership_resource`, 9. `transaction`,
10. `actor_concurrency`, 11. `temporal`, 12. `external_system`,
13. `business_policy`.

### 4.2 End-to-end traceability & survival invariant

```text
business intent → requirement revision (req_) → authorized decision (dec_) →
contract clause (sym_) → semantic graph obligation (obl_) →
checked IR discharge edges (CheckedWolioIr / SPO) → implementation paths →
installed enforcer (Plane 1–3) → evidence children (evid_) →
aggregate assessment (T032) → release gate (G1–G5)
```

- **Survival:** Deleting a source declaration, test, export, package, manifest
  `[assurance]` pointer, or generated Context Spine file leaves the protected
  `req_`/`root_`/`obl_` entry intact in `required_set_digest` as unresolved
  (`WOLIO-ASSURANCE-001`), never `not_applicable`.
- **Language allocation without manual loop-invariant syntax (`ADR-018`):**
  - **V1:** Nominal/refinement types (`where`/`try_from`), checked `Int`,
    `Option`/`Result`/exhaustive `match`, `errors`/`effects`/`dependencies`,
    immutable values, optional fuzz-only `requires`/`ensures`.
  - **V2:** Pure acyclic `predicate`s, finite `Stream` combinators
    (termination-by-construction — zero manual loop invariants for general code),
    immutable collections, unitless `Decimal` + `RoundingMode`, `[architecture]`.
  - **V3:** Capability-gated `std::*`, opaque `Secret<T>` & `UntrustedOrigin`
    provenance, Stage 1/2 schema & container sandboxes, linear `resource` /
    `modifies` / `old` / `transaction`, WASI/WIT + fixed-width ints, isolated
    `actor`s & `supervise`, Critic `property` fuzzing.
  - **Deferred:** Typestate, dependent types, source-level proof/loop-invariant
    syntax, unconstrained effectful streams (`X9-01`–`X9-06`).

---

## 5. Proof Architecture & Trusted Computing Base

- **Normative owners:** [ADR-019](../../.blueprint/01-architecture/decisions/ADR-019-checked-ir-proof-architecture.md), [CHECKED_IR_PROOF_ARCHITECTURE.md](../../.blueprint/02-specifications/verification/CHECKED_IR_PROOF_ARCHITECTURE.md), [EVIDENCE_AND_RELEASE_ACCEPTANCE.md](../../.blueprint/02-specifications/verification/EVIDENCE_AND_RELEASE_ACCEPTANCE.md) §3.

### 5.1 Architecture pipeline & crate isolation

```text
Source AST (T003) → TypedSemanticGraph (T023) → ObligationGraph / obl_ (T036)
  → VerifiedWolioIr (T050, structural core M05)
  → CheckedWolioIr + SPO wolio.spo.v1 + wolio.assurance-artifact.v1 (T075, optional M07-F)
  → Independent Verifier V / wolio.verifier-receipt.v1 (T076–T079, isolated under T025)
  → Leaf DTO boundary in crates/wolio-diagnostics (T035)
  → Evidence Envelope wolio.evidence-envelope v3 (T032, crates/wolio-verify — NEVER imports wolio-assurance)
  → Release Gate Receipt wolio.release-gate-receipt.v1 (G1–G5)
```

- **Optional 15th crate (`crates/wolio-assurance`, `M07-F`, `T075`–`T079`):**
  Strictly outside the 14-crate core `M01`–`M07` build. Core `T070`→`T074`, `M05`,
  `M06`, `V2`, and `V3` have zero dependency on `M07-F`; `wolio-verify` and
  `wolio-codegen` never import `wolio-assurance`.
- **Combination artifact formats (`wolio.assurance-artifact.v1`, `untrusted_proposal: true`):**
  `proof_certificate`, `replayable_solver_trace`, `proof_term`,
  `bounded_model_trace`, and `translation_relation` — each independently typed
  and replayed by isolated `T076` role `V`.
- **Trusted Computing Base (method-specific):**
  - *Included:* Canonicalizer, obligation/IR checker, decoder, pinned verifier /
    proof kernel, declared solver (only when uncertified) / model checker,
    protected `T046` controller, `T025` host isolation, `T032` collector/aggregator,
    and host OS/keys/freshness clock.
  - *Explicitly excluded (untrusted):* Generator agent (`A`), Critic (`C`),
    source compiler (`K`), evidence aggregator (`E` as proof generator), release
    controller (`L`), and guest stdout.
  - *Unchecked downstream stages declared in `tcb_manifest` & `limitations`:*
    Pinned `clang`, system linker, C runtime ABI, OS kernel, and hardware unless
    separately validated (`T079` is strictly per-artifact, never claiming a
    universally verified compiler).

---

## 6. Agent Workflow & Business-Only Human Interaction

- **Normative owners:** [ADR-022](../../.blueprint/01-architecture/decisions/ADR-022-agent-protocol-and-business-only-interaction.md), [AGENT_WORKFLOW_AND_BUSINESS_INTERACTION.md](../../.blueprint/02-specifications/protocol/AGENT_WORKFLOW_AND_BUSINESS_INTERACTION.md), [LOCAL_PROTOCOL_V1.md](../../.blueprint/02-specifications/protocol/LOCAL_PROTOCOL_V1.md), [MUTATION_SCHEMA_V1.md](../../.blueprint/02-specifications/protocol/MUTATION_SCHEMA_V1.md), [APPROVAL_MATRIX_V1.md](../../.blueprint/02-specifications/protocol/APPROVAL_MATRIX_V1.md), [ASSURANCE_PROTOCOL_V4.md](../../.blueprint/02-specifications/protocol/ASSURANCE_PROTOCOL_V4.md).

- **Ten mandatory workflow capabilities (`T035`, `T036`, `T040`–`T047`, `T211`, `T313`):**
  (1) brief ingestion without domain guessing, (2) missing-requirement &
  deleted-symbol discovery, (3) deduplicated bounded typed-`Scalar` questions,
  (4) explicit operational consequence projection, (5) five-way epistemic
  partition (**`fact`**, **`policy`**, **`assumption`**, **`default`** [solely
  under exact active `T046` delegation; forbidden for `explicit_required`/
  `unsafe_to_default`], **`unresolved decision`**), (6) structured AST /
  server-parsed `{code: string}` plans with pre-hash Mechanical Auto-Prune
  (`WOLIO-ANALYZER-003` `info`), (7) source + independent Critic + untrusted
  proof-attempt generation, (8) counterexample- & `root_cause`-driven MCTS
  repair (`max_exploration_nodes = 16` under `T025` parent quotas with atomic
  branch rollback), (9) mandatory residual-uncertainty disclosure, and
  (10) fail-closed `unsupported` rejection.
- **Machine-enforced human interaction firewall:**
  - *5 forbidden asks (hard-rejected):* reading diffs, inspecting source,
    choosing code patches, approving/waiving failing tests, judging code safety.
  - *7 permitted Plane-4 asks:* `policy`, `business intent`, `jurisdiction`
    (`tenant: null` strictly tenant-neutral, never wildcard), `risk appetite`,
    `supported capability` (3 `HUMAN_REQUIRED` triggers: external capability
    escalation, breaking public API schema, resource quota breach — Ed25519
    single-use `<= 24h` tokens binding hashes internally while showing business
    consequences only), `approval/deployment authority` (incl. business-only
    `POST_REVIEW` for `G4` and separate `G5`), and `business ambiguity resolution`.
- **Context Spine schema 2 (`.wolio/context-spine.json` + `.wolio/context/modules/m-<sha256>.json`):**
  Atomic rebuildable technical navigation output (`WOLIO-SPINE-001` on tamper,
  `WOLIO-STALE-001` on older snapshot), never policy or evidence authority.

---

## 7. Runtime Boundary, Financial Semantics & External World

- **Normative owners:** [ADR-012](../../.blueprint/01-architecture/decisions/ADR-012-financial-semantics-and-failure-boundaries.md), [ADR-013](../../.blueprint/01-architecture/decisions/ADR-013-systems-ai-extension-boundaries.md), [ADR-021](../../.blueprint/01-architecture/decisions/ADR-021-industrial-runtime-financial-external-boundary.md), [INDUSTRIAL_RUNTIME_AND_EXTERNAL_BOUNDARY.md](../../.blueprint/03-implementation/INDUSTRIAL_RUNTIME_AND_EXTERNAL_BOUNDARY.md).

- **Four non-substitutable enforcement planes:**
  - **Plane 1 (Language/Compiler/Optional `M07-F`):** Static types, refinements,
    effects/capabilities, linear handles, `Secret<T>` sinks, finite streams,
    structural IR, scoped formal checks.
  - **Plane 2 (Runtime & Host `T025`/`wolio-runtime`):** Pre-effect Linux
    namespaces/cgroups/opened-root FD confinement/default-deny net/scrubbed env,
    parent-inclusive positive quotas, dynamic `try_from`/WIT decode guards,
    checked arithmetic traps (`WOLIO-RUNTIME-001`), handle fencing on
    `rollback_failed`, `commit_unknown` ID preservation, four-clock separation
    (wall `Clock::Read` / monotonic supervision / verification virtual /
    trusted `T046` freshness), per-actor WASI isolation, sequential bounded FIFO
    mailboxes, `finally` teardown + crash janitor (`fail` on error, `unknown` on
    ambiguity).
  - **Plane 3 (Adapter/DB/External Service/Oracle `A10`):** Durable storage
    atomicity, all-path ledger constraints & restrictive DDL/ACL, declared
    concurrent isolation (`Serializable`/row-lock or same-snapshot `CAS`),
    durable `(tenant, operation_namespace, operation_id, payload_digest)`
    idempotency with in-flight session fencing, durable `commit_unknown` lookup,
    schema-versioned persisted replay/migration, Stage 2 live container tests
    against independent oracle `O != A`.
  - **Plane 4 (Human Business Authority):** Policy parameters, limits, currency/
    scale/`RoundingMode`, retention `H` (separate from PII/audit retention),
    RPO/RTO, reconciliation SLA, capability/distribution/deployment consent.
- **Six-pillar financial anti-overclaim contract:** Universal claims on
  `saldo ledger`, `exactly-once`, `payment success`, `rollback external effect`,
  `currency policy`, and `reconciliation` are **prohibited**. Every admissible
  financial claim requires all six bound pillars—**`policy`**, **`adapter`**,
  **`durable identity`**, **`retention rule`**, **`isolation rule`**, and
  **`independent oracle`**—or remains `unknown`/`not_run`/`blocked`.

---

## 8. Evidence Model

- **Normative owners:** [ADR-023](../../.blueprint/01-architecture/decisions/ADR-023-evidence-envelope-release-gates-and-industrial-acceptance.md), [EVIDENCE_MODEL.md](../../.blueprint/02-specifications/verification/EVIDENCE_MODEL.md), [EVIDENCE_AND_RELEASE_ACCEPTANCE.md](../../.blueprint/02-specifications/verification/EVIDENCE_AND_RELEASE_ACCEPTANCE.md), [DIAGNOSTIC_SPEC.md](../../.blueprint/02-specifications/verification/DIAGNOSTIC_SPEC.md).

- **Backward-preserved multi-axis wire schemas:** Closed `evidence: 1` (legacy
  language-only) and `evidence: 2` (`policy: 1`, 13 input groups, 5 legacy
  methods, 4 statuses, 6 `Gate.role`s, `S3-13` intact) remain untouched.
- **Coordinated `wolio.evidence-envelope` (`schema_version: 3`, leaf DTOs in `crates/wolio-diagnostics`, negotiated via `evidence-envelope-v3` + optional `formal-assurance-v1`):**
  18 closed fields binding: `envelope_id`, `obligation_identity` (`obl_` + `spo_ref`),
  `requirement_identity`, `decision_identity` (`authority_epoch`), `contract_identity`,
  `enforcer` (Plane 1–4 + `path_coverage_ref` + `installed`), `method` (`A01`–`A10`
  1-to-1 status ceiling), `producer` (allowlisted isolated role `!= A/C/H` +
  `T025` receipt), `toolchain` (zero floating versions), `target`, `adapter`
  (incl. `financial_six_pillars` + 5-outcome `tx_outcomes`), `input_snapshot`
  (16-group `wolio.assurance-input.v3`), `policy_oracle_digest` (`O != A`),
  `source_ir_digest` (6 digests: `source`, `semantic_graph`, `obligation_graph`,
  `verified_ir`, `checked_ir`, `target_artifact`), closed discriminated `artifact`
  (`proof_artifact` requiring `T076` receipt / `test_artifact` requiring
  `valid > 0` & `cleanup == pass` / `guard_or_static_artifact` / `none`),
  structured `status` (`{execution, assessment, static_check}`), mandatory
  non-empty `limitations`, and 24 closed `invalidation_causes`.
- **Non-laundering aggregation (`T032`):** Strict lattice `fail / disproven >
  unknown > blocked > not_run / missing > all_required_satisfied`; immutable
  append-only history; exact-closure reuse only with trusted attestation linking
  original provenance. *(Note open `C50-02` precision gap on closed diagnostic
  `reason` tokens and `non_vacuous_domain` admission predicate.)*

---

## 9. Release Criteria & Benchmark Evaluation Gates

- **Normative owners:** [ADR-023](../../.blueprint/01-architecture/decisions/ADR-023-evidence-envelope-release-gates-and-industrial-acceptance.md), [ADR-024](../../.blueprint/01-architecture/decisions/ADR-024-professional-vibe-coding-benchmark-and-success-metrics.md), [RELEASE_CRITERIA.md](../../.blueprint/05-quality/RELEASE_CRITERIA.md), [BENCHMARK_PLAN.md](../../.blueprint/06-project-management/BENCHMARK_PLAN.md) (`r4`).

### 9.1 Five non-substitutable industrial release & activation gates (`wolio.release-gate-receipt.v1`)

1. **`toolchain_release` (`G4-TOOLCHAIN`, `T074`/`T216`/`T315`):** Rust gates,
   100% conformance + `BUG-*` regressions + upward version isolation, 100%
   interpreter ↔ native differential parity with `T025` cleanup, `--locked
   --offline` package integrity, formatter/LSP, zero pending/rejected/missing
   `POST_REVIEW` in **protected `T046` controller** (rejecting forged
   `.wolio-log/`), recorded owner license, reproducible Linux x86_64 `.tar.gz`
   + `SHA256SUMS` + `TOOLCHAIN.json` + `RELEASE_EVIDENCE.json` clean install.
2. **`package_release` (`G4-PACKAGE`, `T035`/`T036`/`T032`/`T044`/`T046` + `T070`/`T071`):**
   Valid canonical manifest (zero orphans/scripts/submodules/symlinks/tokens),
   all `pub` export roots + `WOLIO-LINT-005` + SemVer `impact` + `T046`
   `POST_REVIEW` `accepted`, closed `[assurance] contracts`, 100% exported-root
   `T032` pass, and consumer `wolio.lock` schema-2 integrity (`WOLIO-PACKAGE-INTEGRITY-001`,
   zero `wolio publish` CLI, zero auto-default adoption or capability grant).
3. **`generated_application_acceptance` (`G2` `T043` + `G3` `T044`):** Zero
   epistemic gaps, fresh `T046` authority, full surviving `req_`/`root_`/`obl_`
   required-set coverage, 100% current old+new Global Regression Gate pass
   (including Stage 1+2 + `cleanup == pass` for V3 I/O and `T076` replay where
   mandated), atomic Spine v2 CAS, and non-empty `limitations`.
4. **`production_adapter_activation` (`G5-ADAPTER`, `T025`/`T306`/`T308`–`T311`/`T316`–`T319` + external operator `G5`):**
   Digest-pinned adapter/WIT/OCI/DDL `Ref`s, `T046` + `HUMAN_REQUIRED` token,
   all-path `path_coverage_ref`, zero leaks, `Secret<T>` redaction, 5-outcome
   Stage 1+2 + persisted migration verification, and separate external operator
   `G5` grant.
5. **`financial_deployment` (`G5-FINANCIAL`, toolchain + external operator `G5`):**
   Current `G3` + `G5-ADAPTER`, all **six financial pillars**, zero unresolved
   `commit_unknown` or `rollback_failed`, verified PII/`Secret<T>` redaction &
   read-only migration replay, and separate operator `G5` sign-off.

### 9.2 Six-signal non-sufficiency firewall & `r4` evaluation claim gates

- **Six signals that NEVER open any gate alone (or together):** (1) `cargo test`
  pass, (2) compiler / `VerifiedWolioIr` pass, (3) `wolio verify --fuzz` pass,
  (4) structural schema/DDL/WIT pass, (5) AI Critic agreement, (6) plausible
  generated code / `POST_REVIEW` `accepted`.
- **Professional vibe-coding benchmark (`BENCHMARK_PLAN` `r4`):** 19 closed
  metrics (`M01`–`M19`) across **7 fair arms** (`WC`, `WD`, `GO`, `RUST`, `TS`,
  `SPARK` [`GNAT`/`GNATprove`], `OAC` [ordinary best-practice coding agent on
  strict Rust]: `M06` `350`, `M11` `1,680`, `M15` `2,100` primary runs +
  optional `formal-r4` `WF` and `OAC-TS`) at arm-equivalent
  `max_candidate_evaluations = 16` (`C46-02` resolved), `600s` active wall-clock,
  hard ban on diagnostic-count correctness (`B-RULE-01`), **Five-Artifact
  Pre-Claim Freeze Gate** (`B-RULE-02`: `corpus`, `oracle`, `held-out`,
  `budget`, `evidence provenance`), and conjunctive non-regression + `<= 2×`
  time/cost + 10,000-resample paired bootstrap threshold (`C48-02`).

---

## 10. Roadmap Migration Summary

- **Normative owners:** [ADR-025](../../.blueprint/01-architecture/decisions/ADR-025-roadmap-task-contracts-and-revision-3-migration.md), [REVISION-3-MIGRATION.md](../../.blueprint/06-project-management/REVISION-3-MIGRATION.md), [task-index.md](../../.blueprint/04-tasks/task-index.md), [DELIVERY_PLAN.md](../../.blueprint/06-project-management/DELIVERY_PLAN.md).

| Metric | Predecessor Rev 2.1 | Candidate Rev 3.0 | Notes |
|---|---|---|---|
| Registered tasks | `68` | **`78`** (`+10`) | `+5` V1 core workflow (`T025`, `T035`, `T036`, `T046`, `T047`) + `+5` optional `M07-F` (`T075`–`T079`); zero `T045`; zero invalidated/recycled IDs |
| Immediate DAG edges | `69` | **`88`** (`+19`) | `69 → 77 → 88`; `0` cycles; `0` `Depends on`/`Blocks` mismatches; core `T070`→`T074`/`M06`/`V2`/`V3` never blocked by `M07-F` |
| Workspace crates | `14` core | **`14` core + `1` optional** | Optional `crates/wolio-assurance` (`M07-F`); strict acyclic DAG (`wolio-verify` & `wolio-codegen` never import `wolio-assurance`) |
| Milestone moves | — | **`0`** | Zero existing V1/V2/V3 language features changed milestone or version; 7 legacy filenames preserved as stable keys |
| 12-element task completeness | `5/78` pre-S11 | **`78/78` (`100%`)** | Every standalone contract states all 12 mandatory elements; **zero** live `Tnnn` statuses promoted to `READY` |
| Acceptance families & fixtures | `27` families | **`32` families + `108` fixture designs + `14` S12 audit scenarios** | `+5` families (`EXECUTION`, `ASSURANCE-INPUT`, `ASSURANCE`, `AUTHORITY`, `DIALOGUE`); zero executed tests yet |
| Diagnostic registry | `44` codes | **`47` codes (`43` active + `4` retired)** | `+3` `WOLIO-ASSURANCE-001`..`003`, 8 `Response.class`es, 24 `InvalidationCause`s |
| Conflict ledger | — | **`17` candidate-resolved; `4` technical + `1` governance `OPEN`** | `D12-02`, `C45-03`, `C50-01`, `C50-02`, `C50-03` explicitly quarantined `OPEN` |

---

## 11. Unresolved Decisions & Open Conflicts

### 11.1 Open technical specification conflicts (require coordinated technical amendment — NOT silent invention)

| ID | Affected scope | Core dispute | Competing resolution options | Record |
|---|---|---|---|---|
| **`D12-02`** | V3 `M13` `T304` (`std::math::clamp`) | `T304` aborts with fuzz-only `WOLIO-CONTRACT-002` on `lo > hi` in ordinary execution, contradicting `CONTRACT_DESIGN` §4 | (A) Typed `Result<Int, MathError>`, (B) mandatory intrinsic `WOLIO-RUNTIME-001` trap, or (C) refined range type; sync `CORE_V3`, `CONTRACT_DESIGN`, `DIAGNOSTIC_SPEC`, `T304`, `V3-STD` | [PREP-0027-final-audit-conflicts.md](../blockers/PREP-0027-final-audit-conflicts.md) |
| **`C45-03`** | V3 `M13` `T306`/`T307` (`Secret<Bytes>`) | `T306` references `std::secret::to_bytes`, omitted from `CORE_V3` §3 & `IMPLEMENTATION_SPECIFICATION_V3` §3.2 9-module table | (A) Place in `std::env` (`read_secret_bytes`/`secret_to_bytes`) or builtin `Secret::to_bytes` keeping 9 modules, or (B) register `std::secret` as 10th builtin module | [PREP-0045-runtime-boundary-conflicts.md](../blockers/PREP-0045-runtime-boundary-conflicts.md) |
| **`C50-01`** | V3 `M15` `T312` (`property` `where`) | `T312` line 80 expects `WOLIO-CONTRACT-001` on `x > 10 && x < 5`, contradicting line 55 (`valid == 0 -> unknown; sampling failure does not prove unsatisfiability`) | (A) Keep `wolio-semantic` solver-free (`WOLIO-CONTRACT-001` on literal/constant `false` only; `x > 10 && x < 5` -> `valid == 0` `unknown`), or (B) specify a bounded static linear-interval contradiction check in `T312` | [PREP-0050-session12-adversarial-audit-conflicts.md](../blockers/PREP-0050-session12-adversarial-audit-conflicts.md) |
| **`C50-02`** | `T032`/`T035`, `T076`/`T078`, `T311` (`evidence: 3` & `M07-F`) | (1) Closed 20-token `DIAGNOSTIC_SPEC` `reason` enum lacks explicit mappings for `S9-01` invalid proof certificates and `S9-09`/`S9-10` `commit_unknown`/teardown uncertainty; (2) `EVIDENCE_AND_RELEASE_ACCEPTANCE` §3.4 must state explicitly when `non_vacuous_domain: "not_required"` is permitted vs mandatory `"verified_witness"` | (1A) Map explicitly onto existing closed `input_malformed`/`evidence_missing` + `evidence: 3` fields (zero schema-2 bump), or (1B) add versioned `reason` tokens tied to `evidence: 3`; (2) restrict `"not_required"` strictly to quantifier-free ground `SPO`s so `"unknown"` blocks `"proven"` on quantified obligations | [PREP-0050-session12-adversarial-audit-conflicts.md](../blockers/PREP-0050-session12-adversarial-audit-conflicts.md) |

### 11.2 Open owner business, governance, budget, and external-prerequisite decisions

| # | Decision / prerequisite | Owner | Required before |
|---|---|---|---|
| **1** | **Product Constitution adoption (`C50-03`):** Promote 12-principle constitution into `.blueprint/00-product/` normatively or keep embodied via `ADR-015`–`ADR-025` | Project owner | Revision 3.0 freeze |
| **2** | **Roadmap delivery Option B & Revision 3.0 baseline acceptance:** Accept/amend/reject Revision 3.0 (updating `.execution/baseline-acceptance.md` from Rev 2.1 pending to Rev 3.0 + commit hash) | Project owner | Unblocking `T001` (`M01`) |
| **3** | **Distribution license selection:** Record explicit open-source or commercial license in `.execution/decisions/` | Project owner | `T074` (`M07`), `T216` (`M11`), `T315` (`M15`) |
| **4** | **7-arm `r4` benchmark budget & `OAC-TS` cohort:** Approve compute/LLM API budget for `350`/`1,680`/`2,100` primary runs and decide whether `OAC-TS` stays optional sensitivity or becomes 8th primary arm (`400`/`1,920`/`2,400`), plus dual corpus reviewers & pinned `GNAT`/`GNATprove` | Project owner | `T034` (`M03`), `T060`–`T063` (`M06`), `T215` (`M11`), `T315` (`M15`) |
| **5** | **Optional `M07-F` formal tools & soundness arguments:** Select pinned proof kernel, SMT solver, finite model checker, and LLVM-relation translation validator + explicit VC correspondence & soundness arguments | Project owner + formal-methods owner | Optional `T076`–`T079` (`M07-F`) |
| **6** | **V2 & V3 milestone gate acceptances:** Explicit owner entry approval after `M07` (`T201`) and `M11` (`T301`) | Project owner | `M08` (`T201`), `M12` (`T301`) |
| **7** | **Production financial/workload policies, oracles, adapters, & `G5` environments:** Concrete currency/scale/`RoundingMode`/FX/limits/dedup `H`/PII-vs-audit retention/RPO/RTO/delegation classes, selected supporting DB/payment/custody adapters (intentionally unallocated external workload units), independent oracles, and operator `G5` infrastructure | Application owner & operator | Positive live V3 Stratum IV cells (`T315`) & any `G5-ADAPTER`/`G5-FINANCIAL` deployment |

---

## 12. Known Limitations

1. **Zero implementation or executed evidence today:** There is no Cargo
   workspace, compiler, interpreter, runtime, verifier, proof kernel, sandbox,
   adapter, corpus, or benchmark measurement in this repository. All 108
   fixture designs and all 14 Session 12 audit simulations are **documentation
   design verifications**, not executed software evidence.
2. **Explicit Trusted Computing Base (TCB) boundaries:** Host Linux kernel and
   privileged host administrator (`root`), `T046` controller OS isolation/keys/
   freshness clock, `T025` isolation primitives, `T032` collector/aggregator,
   compiler/IR/runtime implementations, pinned `clang`/linker/libc (unless
   downstream-validated), and pinned formal kernels/VC generators remain explicit
   trust assumptions—not recursively proven infallible by Wolio.
3. **Unspoken business intent cannot be inferred mechanically:** Wolio prevents
   silent agent guessing on declared/attached requirements and mandates
   independent oracles (`O != A`), but completeness and truth of the human's
   stated business facts, requirements, and oracle definitions remain explicit
   human/organization assumptions (`EXECUTION_TRUST_V1`, `ASSURANCE_MODEL` §4).
4. **Method-intrinsic bounds:** Static checks (`A01`/`A02`) do not prove runtime
   behavior; finite tests/fuzzing (`A04`) cannot prove all inputs; bounded model
   checking (`A05`/`A06`) applies strictly to its declared finite model, bounds,
   and fairness; deductive proof (`A07`/`A08`) is conditional on premise closure
   and VC/kernel soundness; per-artifact translation validation (`A09`) does not
   prove compiler-wide soundness.
5. **Runtime, financial, and platform limits:** V1–V3 target Linux x86_64
   userspace only; refcount/CoW provides zero hard-real-time latency bounds;
   V3 actors are single-node isolated with zero rollback/cancellation/`exactly-once`
   claims across external effects; `Secret<T>` opacity does not prove hardware
   side-channel noninterference or HSM custody; no universal money type,
   built-in outbox daemon, or automatic persisted-data migration exists.
6. **Deferred post-V3 scope (`EXTENSION_BOUNDARIES` & `POST_V1_PLAN`):**
   Data-sized effectful batches (`X9-01`), data-driven retry engines (`X9-02`),
   user generics/interfaces (`X9-03`), long-lived daemon/pool lifetimes (`X9-04`),
   `>scale 6` crypto/chain custody (`X9-05`), AI local numeric/tensor/GPU
   compilation (`X9-06`), native OS/bare-metal/driver/kernel targets,
   distributed actors (`E04`), and multi-tenant remote servers (`E09`) remain
   explicitly unsupported and fail closed (`WOLIO-FEATURE-001` / `unsupported`).
7. **Benchmark methodological limits:** LLM pretraining familiarity favors
   TypeScript, Go, and Rust over Wolio and Ada/SPARK (partially mitigated by
   frozen idiom packets and reported honestly); `WC`/`WD` score `0 / N_formal`
   (`not_run`) on `M07` in core `M06` before optional `M07-F` (`WF`).

---

## 13. Baseline Acceptance Checklist (Pre-Freeze Gate)

**Do NOT mark `.execution/baseline-acceptance.md` accepted or promote `T001` to
`READY` until the owner completes and dispositions every item below:**

- [ ] **1. Technical conflict disposition (`4` open):** Decide whether to
      (a) resolve `C50-02` (`DIAGNOSTIC_SPEC` closed `reason` mapping +
      `non_vacuous_domain` strictness) before V1 freeze (recommended — impacts
      `T035`/`T032`/`T076`/`T078`), and (b) resolve or explicitly record V3
      pre-M13/pre-M15 exceptions for `D12-02` (`T304` `clamp`), `C45-03`
      (`T306` `Secret<Bytes>`), and `C50-01` (`T312` `where` unsatisfiability).
- [ ] **2. Product Constitution disposition (`C50-03`):** Explicitly accept the
      12-principle Product Constitution (choosing either normative promotion
      into `.blueprint/00-product/` or retention via `ADR-015`–`ADR-025`).
- [ ] **3. Architecture & roadmap sign-off:** Review and approve `ADR-014`–`ADR-025`,
      78-task / 88-edge DAG (`task-index.md`), 14-core + 1-optional crate layout
      (`IMPLEMENTATION_SPECIFICATION_V1`–`V3`), and Option B delivery sequence.
- [ ] **4. Non-negotiable product boundaries acknowledged:** Confirm strict
      zero human code review, five-gate separation (`G4` != `G5`), six-pillar
      financial boundary, external vendor-adapter separation, and known TCB
      limitations (§12).
- [ ] **5. Benchmark & evaluation commitment:** Approve or amend `BENCHMARK_PLAN`
      `r4` 7-arm compute/API budget (`350`/`1,680`/`2,100`), `OAC-TS` cohort
      status, pinned `GNAT`/`GNATprove` provisioning, and `B-RULE-01`/`B-RULE-02`.
- [ ] **6. External readiness prerequisites acknowledged:** Confirm provisioning
      plan for pinned Rust, Linux x86_64 namespace/cgroup/Ed25519 controls
      (`T025`/`T046`), pinned LLVM/`clang` (`M05`), owner distribution license
      (`T074`), optional `M07-F` formal kernels (`T076`–`T079`), and local OCI/
      WASI runtimes (`M14`).
- [ ] **7. Formal owner baseline acceptance record:** Commit the exact reviewed
      documentation tree first, then update `.execution/baseline-acceptance.md`
      from `Design revision: 2.1 (pending)` to `Design revision: 3.0`, recording
      `Decision: accepted` (or `accepted with listed exceptions`), `Owner/date`,
      exact `Reviewed documentation commit/hash`, and explicit `Exceptions/amendments`.
- [ ] **8. Controlled `T001` activation:** Only *after* Step 7 is recorded by
      the owner may `.execution/task-status.md` transition `T001` from `BLOCKED`
      to `READY`. All downstream tasks (`T002`–`T320`) remain `PLANNED` until
      their immediate `Depends on` tasks are `DONE` and their external
      prerequisites are provisioned.

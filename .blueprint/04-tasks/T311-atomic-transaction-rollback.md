`.blueprint/04-tasks/T311-atomic-transaction-rollback.md`
# T311: Implement `transaction (handle) { ... }` atomic rollback and postcondition verification

| Field | Value |
|---|---|
| Milestone | `M14` |
| Priority | `P0` |
| Depends on | T310 |
| Blocks | T316 |
| Acceptance families | V3-TX (`transaction` rollback) |
| Bounded areas | `crates/wolio-ast`, `crates/wolio-parser`, `crates/wolio-semantic` (submodules `types`, `effects`), `crates/wolio-runtime`, `crates/wolio-verify` |
| Execution status | `.execution/task-status.md` (sole source) |
| Report | `.execution/reports/T311.md` |

## Objective
Implement `transaction (handle) { ... }` blocks with automatic pre-transaction
state checkpointing, atomic rollback on `Result::Err` return or runtime fault,
and error-branch `ensures` postcondition verification (Taxonomy `W10`).

The transaction boundary is the resource adapter's declared checkpoint/commit/
rollback scope. It does not provide universal rollback for network, filesystem,
clock, WASI, or actor-send effects.

## Authority
- Normative: [CORE_V3.md](../02-specifications/language/CORE_V3.md) (Section 5: Stateful resource handles and `transaction` blocks), [AI_BUG_TAXONOMY.md](../06-project-management/AI_BUG_TAXONOMY.md) (`W10`)
- Implementation layout: [IMPLEMENTATION_SPECIFICATION_V3.md](../03-implementation/IMPLEMENTATION_SPECIFICATION_V3.md) (Section 3.5: Atomic `transaction` blocks)
- Acceptance: [ACCEPTANCE_MATRIX.md](../05-quality/ACCEPTANCE_MATRIX.md) `V3-TX`, M14 row of [DELIVERY_PLAN.md](../06-project-management/DELIVERY_PLAN.md), [DEFINITION_OF_DONE.md](../05-quality/DEFINITION_OF_DONE.md)

## Self-contained implementation context
- **Grammar and AST (`crates/wolio-ast`, `crates/wolio-parser`):**
  ```text
  transaction_expr = "transaction", "(", ident, ")", "{", { let_stmt }, expr, "}" ;
  ```
  ```rust
  pub struct TransactionExpr {
      pub span: Span,
      pub handle: Spanned<String>,
      pub lets: Vec<LetStmt>,
      pub body: Box<Expr>,
  }
  ```
- **Static typing & frame rules (`crates/wolio-semantic::types`, `crates/wolio-semantic::effects`):**
  - `handle` must resolve to an in-scope `resource <Type>` parameter declared in the enclosing operation's `modifies [handle]` list (`WOLIO-RESOURCE-001` otherwise).
  - The enclosing operation must declare `effects [Db::Tx]` (or the resource's transactional effect; `WOLIO-EFFECT-001` otherwise).
  - The trailing `body` expression of `transaction (handle) { ... }` must have type `Result<T, E>` (`WOLIO-TYPE-001` otherwise), which is also the type of the `transaction` expression itself.
- **Runtime checkpoint, commit, and rollback (`crates/wolio-runtime`):**
  1. On entering `transaction (handle) { ... }`, the runtime pushes a deep copy/Copy-on-Write snapshot of `handle`'s resource state onto the handle's savepoint stack (`tx_begin(handle)`). Nested `transaction (handle)` blocks create nested savepoints on the same stack.
  2. The runtime evaluates `lets` and `body`:
     - If `body` evaluates to `Result::Ok(val)`: the runtime pops and commits the savepoint (`tx_commit(handle)`) and yields `Result::Ok(val)`.
     - If `body` evaluates to `Result::Err(err)`: the runtime atomically restores `handle`'s state to the entry savepoint (`tx_rollback(handle)`) and yields `Result::Err(err)`.
     - If `body` aborts with a runtime arithmetic fault (`WOLIO-RUNTIME-001`) or callee contract fault (`WOLIO-CONTRACT-002`..`004` in fuzz mode), the runtime restores `handle`'s state to the entry savepoint (`tx_rollback(handle)`) before propagating the fault.
  3. Because rollback occurs inside the `transaction` expression before the enclosing operation returns `Result::Err(err)`, the enclosing operation's `ensures` postcondition (e.g., `Result::Err(_) => AccountBalance(db, from) == old(AccountBalance(db, from))`) observes the rolled-back resource state and verifies that zero partial mutations escaped.

## Scope
In scope:
- Parsing and type-checking `transaction (handle) { ... }` expressions.
- Savepoint stack (`tx_begin`, `tx_commit`, `tx_rollback`) on transactional resource adapters in `wolio-runtime`.
- Fault-injected rollback verification tests (including multi-step debit-then-failing-credit and mid-transaction arithmetic/contract faults) in `wolio-verify`.

Out of scope (owner):
- Contract property fuzzing (`property`, `wolio verify --fuzz`, T312); native LLVM lowering of `transaction` blocks (T314).

## Normative requirements
- `transaction (handle) { ... }` requires `handle` to be a `resource` parameter in `modifies [handle]` and its body to return `Result<T, E>` (CORE_V3, IMPLEMENTATION_SPECIFICATION_V3).
- Direct `Net::Http`, `Fs::*`, `Clock::Read`, `Wasi::Call`, or `Actor::Send`
  effects inside the transaction are rejected unless the resource adapter has an
  explicit deferred/compensating contract; a normal resource savepoint does not
  roll them back.
- Whenever a `transaction` block returns `Result::Err(...)` or faults after partially mutating `handle`, the runtime must roll `handle` back to its pre-transaction snapshot before evaluating outer `ensures` postconditions (CORE_V3, V3-TASKS, AI_BUG_TAXONOMY `W10`).
- If an AI agent mutates `handle` across multiple steps *without* wrapping them in `transaction (handle) { ... }` and an later step returns `Result::Err(...)`, the error-branch `ensures` postcondition (`Balance(db, x) == old(Balance(db, x))`) fails during adversarial fuzzing with `WOLIO-CONTRACT-003` (CORE_V3, AI_BUG_TAXONOMY `W10`).

## Acceptance criteria
Positive and boundary:
- [ ] A two-step `Transfer(db, from, to, amount)` inside `transaction (db) { ... }` commits both `Debit` and `Credit` on `Result::Ok` and satisfies `ensures`
- [ ] When `Debit` mutates `db` and `Credit` subsequently returns `Result::Err(TxError::AccountFrozen)` inside `transaction (db) { ... }`, `db` is rolled back to its entry snapshot and the error-branch `ensures` (`AccountBalance(db, from) == old(AccountBalance(db, from))`) passes
- [ ] Nested `transaction (db)` blocks roll back inner savepoints on inner `Err` without losing outer committed mutations

Rejection and failure:
- [ ] Multi-step mutation omitting `transaction (db)` where step 1 mutates `db` and step 2 returns `Result::Err` fails the operation's rollback `ensures` clause with `WOLIO-CONTRACT-003`
- [ ] Fault injection (arithmetic overflow or contract violation) mid-transaction rolls back `db` to its entry snapshot before aborting
- [ ] A lost response after a commit attempt preserves a `commit_unknown` outcome
  until reconciliation; it is not converted to payment failure. A rollback failure
  is surfaced separately and cannot pass the transaction gate.
- [ ] `transaction (x)` where `x` is not a `resource` in `modifies [x]` fails with `WOLIO-RESOURCE-001`, and a non-`Result` body fails with `WOLIO-TYPE-001`

Completion:
- [ ] Transaction rollback fixtures pass in the interpreter and supporting resource
      adapter runtime; native LLVM parity for `transaction` regions is deferred to
      T314's V3-RELEASE/NATIVE gate, which owns CORE_V3 lowering and differential
      parity after M15 dependencies are complete
- [ ] Common gates in EXECUTION_CONTRACTS pass; no unrelated changes
- [ ] Report written in `.execution/reports/T311.md`

## Verification
```bash
cargo fmt --all -- --check
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace
```
Evidence: `.execution/reports/T311.md` with `V3-TX` fault-injected transaction rollback fixtures.

## Dependencies and open items
- Depends on: T310; blocks: T316.
- Open: none.

Financial boundary (ADR-012): T311 does not define currency identity, ledger
balancing, retry identity/retention, or persisted schema migration. Those are
application or adapter policy inputs and must be named in evidence.



Optional ensures checks and old snapshots in this task run only in adversarial
fuzz mode. Production rollback on Err/fault does not depend on those clauses.

## Revision 3.0 candidate integration

Require named adapter guard/constraint coverage on every commit/retry/fallback/recovery path, same-state authorization/limit/balance/isolation checks and durable unique operation identity. Acceptance includes concurrent debits 80/30 from 100, wrong account/tenant, duplicate ID/different payload, timeout-after-commit, rollback_failed, crash/replay and policy cutover. Supporting adapter must supply real pinned schema/ACL/constraint/isolation/oracle and integration evidence; absent provider is unknown/not_run. Do not implement a universal bank adapter, outbox, retry/reconciliation service or distributed rollback. T314 retains full native parity ownership.

Authority: [ADR-014](../01-architecture/decisions/ADR-014-assurance-workflow-and-roadmap-migration.md),
[CONTRACT_DESIGN](../02-specifications/CONTRACT_DESIGN.md),
[EVIDENCE_MODEL](../02-specifications/verification/EVIDENCE_MODEL.md),
[ASSURANCE_PROTOCOL_V4](../02-specifications/protocol/ASSURANCE_PROTOCOL_V4.md).
These are required fixture designs, not executed evidence; status remains solely
in `.execution/task-status.md`.

## Revision 3.0 Session 7 transaction outcomes, isolation, fencing, and six-pillar financial boundary (`ADR-020` / `ADR-021`)

- **Prior boundary:** Resource-local `transaction(handle) { ... }` checkpoint/commit/rollback (`tx_begin`, `tx_commit`, `tx_rollback`), rejection of direct external effects inside transactions, five financial outcome classifications (`ADR-012`), and supporting-adapter concurrency/dedup acceptance (`A10-13`) in interpreter/adapter scope (`T314` owning native parity).
- **New boundary:** Consolidates `Domains 2–9, 13, 14` and the `S7-03` six-pillar financial anti-overclaim contract from `INDUSTRIAL_RUNTIME_AND_EXTERNAL_BOUNDARY`:
  1. **Closed five-outcome & handle-fencing discipline:** Distinguishes `rejected_before_commit`, `rolled_back`, `rollback_failed`, `committed` (scoped strictly to the adapter's durable store, never external bank/chain finality), and `commit_unknown` (post-commit timeout/disconnect/crash). On `rollback_failed`, `wolio-runtime` **poisons/fences `handle`** against any further writes in scope and records `fail`/`unknown` (never `pass`). On `commit_unknown`, runtime retains the exact `operation_id`, forbids payment-failure rewrites, and forbids generating a fresh random retry UUID.
  2. **Retry identity, idempotency fencing, and epoch cutover:** Supporting adapters bind caller-supplied `(tenant, operation_namespace, operation_id, canonical_payload_digest)`, serialize commit admission against the active `T046` authority epoch, enforce deduplication within business retention `H` (strictly separate from PII/audit retention), **fence or await still-running in-flight sessions** (never treating unfenced row absence as proof of rollback), reject same-ID payload mismatches, and enforce explicit post-`H` expiry rules.
  3. **Six-pillar financial claim conjunction:** Prohibits universal claims on `saldo ledger`, `exactly-once`, `payment success`, `rollback external effect`, `currency policy`, and `reconciliation`; any claim in those areas requires bound `policy`, `adapter` (dominating all commit/retry/fallback/actor paths with restrictive DDL/ACL), `durable identity`, `retention rule`, `isolation rule` (declared `Serializable`/canonical row locks or same-snapshot `CAS` preventing concurrent `80 + 30 > 100` overdraft), and `independent oracle`, or remains `unknown`/`not_run`/`blocked`.
- **Owner:** `T311` (`crates/wolio-ast`, `crates/wolio-parser`, `crates/wolio-semantic`, `crates/wolio-runtime`, `crates/wolio-verify`) for `transaction(handle)` static/runtime mechanics and supporting transactional adapter conformance harness (`M14` interpreter/adapter scope).
- **Excluded owner:** Does not own `T314` native LLVM `TransactionRegion` lowering/parity (`M15`), `T077` optional bounded formal transaction model checking (`M07-F`), `T046` business policy adoption, or hardcoded vendor banking, distributed outbox, or blockchain adapters (which remain external workload prerequisites).
- **Dependency:** Depends on `T310`; blocks `T316` (unchanged).
- **Diagnostic/response:** Retains `WOLIO-RESOURCE-001`, `WOLIO-EFFECT-001`, `WOLIO-TYPE-001`, fuzz `WOLIO-CONTRACT-003`, and `WOLIO-ASSURANCE-001` (`T036`/`T032`) when any required financial pillar is missing/unknown.
- **Evidence:** Five-outcome receipts, handle-fencing logs, concurrent Stage 2 isolation traces, in-flight/post-expiry dedup traces, epoch-cutover/read-only replay receipts, and six-pillar `financial` schema-2 bindings (`T032`).
- **Acceptance impact:** Embeds `S7-02`, `S7-03`, `S7-04`, `S7-05`, `S7-06`, `S7-08`, and `S7-14` into `V3-TX` (`A10-13`, `A11-07`).
- **Prerequisites:** Accepted revision-3.0 baseline, `T310`, `T309` Stage 2 sandbox harness, pinned supporting database container/DDL/ACL/isolation config, and independent financial oracle.
- **Compatibility rule:** No new keyword, wire key, or universal money/outbox daemon; `T311` (`M14`) vs `T314` (`M15`) native parity gate ordering (`PREP-0015`) is preserved unchanged. Authority: [ADR-012](../01-architecture/decisions/ADR-012-financial-semantics-and-failure-boundaries.md), [ADR-020](../01-architecture/decisions/ADR-020-task-amendment-and-session-reconciliation.md), [ADR-021](../01-architecture/decisions/ADR-021-industrial-runtime-financial-external-boundary.md), [INDUSTRIAL_RUNTIME_AND_EXTERNAL_BOUNDARY](../03-implementation/INDUSTRIAL_RUNTIME_AND_EXTERNAL_BOUNDARY.md).

## Revision 3.0 Session 9 `financial_six_pillars` envelope v3 bindings, `G5-ADAPTER`/`G5-FINANCIAL` criteria, and `S9-09`–`S9-11` (`ADR-020` / `ADR-023`)

- **Prior boundary:** `transaction(handle)` static/runtime mechanics, five-outcome classification (`rollback_failed` handle fencing, `commit_unknown` ID preservation), in-flight idempotency session fencing, concurrent Stage 2 isolation verification (`80 + 30 > 100`), and six-pillar schema-2 financial bindings (`M14` interpreter/adapter scope; `T314` owning V3 native parity).
- **New boundary:** Populates `enforcer.path_coverage_ref` (all-path guard dominance across commit/retry/fallback/recovery/actor paths) and `adapter` (`ddl_acl_isolation_ref`, `ownership_drop_quota_ref`, `financial_six_pillars` with closed 5-outcome `tx_outcomes` counts) in `wolio.evidence-envelope` (`schema_version: 3`, `EVIDENCE_AND_RELEASE_ACCEPTANCE` §§2, 5–7, `S9-02`–`S9-04`): provides the mandatory transactional adapter and six-pillar verification checks required before **`G5-ADAPTER` (`production_adapter_activation`)** and **`G5-FINANCIAL` (`financial_deployment`)** can be considered eligible; invalidates immediately on `adapter_or_guard_changed` or `isolation_or_ddl_changed` (`S9-06`); keeps any unresolved `commit_unknown` (`S9-09`) or poisoned `rollback_failed` handle (`S9-10`) gate-blocking (`unknown`/`fail`); and catches concurrent overdraft or unfenced in-flight duplicate-retry races in Stage 2 (`S9-11`).
- **Owner:** `T311` (`crates/wolio-ast`, `crates/wolio-parser`, `crates/wolio-semantic`, `crates/wolio-runtime`, `crates/wolio-verify`) for `transaction(handle)` semantics and supporting transactional adapter conformance (`M14`).
- **Excluded owner:** Does not own `T032` envelope normalization/aggregation, `T314` native LLVM `TransactionRegion` parity (`M15`), `T077` bounded formal transaction model checking (`M07-F`), `T046` business policy adoption, concrete vendor banking/chain adapters, or external operator `G5` production cutover.
- **Dependency:** Depends on `T310`; blocks `T316` (unchanged).
- **Diagnostic/response:** Retains `WOLIO-RESOURCE-001`, `WOLIO-EFFECT-001`, `WOLIO-TYPE-001`, fuzz `WOLIO-CONTRACT-003`, and feeds `WOLIO-ASSURANCE-001` (`enforcer_missing`, `oracle_missing`, `evidence_stale`, unresolved `unknown` financial outcome) to `T036`/`T032`.
- **Evidence:** Populated `adapter.financial_six_pillars` (`tx_outcomes`, `durable_identity_spec`, `retention_rule_ref`, `isolation_rule_ref`, `independent_oracle_ref`), `path_coverage_ref`, handle-fencing logs, and concurrent Stage 2 overdraft/dedup traces (`trace_refs`) for `wolio.evidence-envelope` v3.
- **Acceptance impact:** Directly anchors `S9-06` (DDL/ACL/isolation/adapter change invalidates envelopes), `S9-09` (`commit_unknown` preserves exact operation ID, rejects `PaymentFailed` rewrite/fresh random UUID, blocks `G3`/`G5-ADAPTER`/`G5-FINANCIAL`), `S9-10` (`rollback_failed` poisons handle and blocks gates), and `S9-11` (concurrent `80` & `30` from `100` overdraft and unfenced in-flight retry caught) in `V3-TX` (`A10-13`, `S7-02`–`06`).
- **Prerequisites:** Accepted revision-3.0 baseline, `T310`, `T309` Stage 2 sandbox harness, pinned supporting transactional database container/DDL/ACL/isolation config, and independent financial oracle (`O != A`).
- **Compatibility rule:** Preserves `evidence: 2` and `evidence: 3` support, zero new source syntax, and `T311` (`M14`) vs `T314` (`M15`) native parity gate ordering. Authority: [ADR-012](../01-architecture/decisions/ADR-012-financial-semantics-and-failure-boundaries.md), [ADR-020](../01-architecture/decisions/ADR-020-task-amendment-and-session-reconciliation.md), [ADR-021](../01-architecture/decisions/ADR-021-industrial-runtime-financial-external-boundary.md), [ADR-023](../01-architecture/decisions/ADR-023-evidence-envelope-release-gates-and-industrial-acceptance.md), [EVIDENCE_AND_RELEASE_ACCEPTANCE](../02-specifications/verification/EVIDENCE_AND_RELEASE_ACCEPTANCE.md).

## Session 11 contract completeness and boundary summary (`ADR-020` / `ADR-025`)

- **Implementing owner:** `T311` (`crates/wolio-ast`, `crates/wolio-parser`, `crates/wolio-semantic::{types,effects}`, `crates/wolio-runtime`, `crates/wolio-verify`).
- **Excluded owner:** Linear handle typing (`T310`), Critic `property` fuzzing (`T312`), full V3 native LLVM transaction parity (`T314`), actor supervision (`T320`), and concrete production bank/chain vendor adapters (`G5`).
- **Semantic scope:** Resource-local `transaction (handle) { ... }` checkpoint/commit/rollback dispatch, static rejection of direct `Net`/`Fs`/`Clock`/`Wasi`/`Actor::Send` effects inside transactions by default, exact 5-outcome classification (`rejected_before_commit`, `rolled_back`, `rollback_failed` with handle fencing, `committed`, `commit_unknown` preserving durable identity), concurrent isolation & in-flight idempotency fencing fixtures, and six-pillar financial evidence bindings.
- **Diagnostic/response:** Emits `WOLIO-EFFECT-001` (direct external effect inside `transaction`), `WOLIO-RESOURCE-001`, `WOLIO-RUNTIME-001`, fuzz-only `WOLIO-CONTRACT-002`/`003`, and `WOLIO-ASSURANCE-001` on missing financial pillars or unresolved `commit_unknown`/`rollback_failed`.
- **Evidence:** 5-outcome transaction receipts, `rollback_failed` handle-fencing checks, `commit_unknown` durable-identity traces, concurrent `80+30 > 100` isolation tests, and 6-pillar envelopes (`V3-TX`, `A10-13`, `S7-02`–`06`/`08`/`14`, `S9-06`/`09`–`11`) in `.execution/reports/T311.md`.
- **Positive acceptance:** `Result::Ok` commits cleanly; `Result::Err`/fault rolls back cleanly within adapter scope; declared `Serializable`/row-lock or same-snapshot `CAS` prevents concurrent `80+30 > 100` overdraft; duplicate `(tenant, namespace, operation_id, payload_digest)` retries deduplicate within `H`.
- **Negative acceptance:** Direct `Net`/`Fs`/`Clock`/`Wasi`/`Actor::Send` inside `transaction`, writing a fenced `rollback_failed` handle (`S7-03`), rewriting `commit_unknown` to payment failure or random retry UUID (`S7-04`, `S9-09`), same-ID payload mismatch (`S7-05`), or missing any of the 6 financial pillars (`S7-14`) fails or blocks.
- **Limitations:** M14 scope covers interpreter + supporting resource-adapter evidence only (`T314` owns full native LLVM parity); rollback never undoes emitted external effects, never provides universal `exactly-once` or built-in outbox daemons, and concrete vendor banking adapters remain external workload prerequisites.
- **External prerequisites:** Accepted Revision 3.0 baseline, `T310`, local Stage 2 supporting durable DB sandbox (`T309`), and explicit business policy/retention/isolation/oracle inputs for financial claims.
- **Dependency:** Depends on: `T310`; blocks: `T316`.
- **Authority & live status:** Retains all normative authorities cited above plus [ADR-025](../01-architecture/decisions/ADR-025-roadmap-task-contracts-and-revision-3-migration.md). Live status remains solely in `.execution/task-status.md` (not promoted to `READY` by this contract summary).

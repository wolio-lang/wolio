# Wolio V3 — WASI Components, Actors, Standard Library and Industrial Verification

**Status:** revision `3.0` documentation candidate, 2026-12-05; owner acceptance pending.
**Entry:** Complete V2 plus the V2 defect/performance gate M12.

V1 establishes nominal refinements and optional adversarial contracts; V2 adds
finite functional streams. V3 adds sandboxed WIT interop and isolated actor
services without source-level raw pointers, shared mutable memory or async/await
syntax. WIT isolation is a bounded adapter property, not a universal correctness
or resource-safety guarantee.
All V3 assurance and release claims inherit the scoped-obligation, protected
policy/oracle, trusted-component, evidence-invalidation, and separate deployment
authority rules of the earlier baselines.

## Delivery profiles

| Milestone | Work units | Scope | Required evidence |
|---|---|---|---|
| M12 | T301–T303 | V2 defect regressions, CoW collections, language isolation and LSP performance | Zero open P0/P1, memory/CoW and regression results |
| M13 | T304–T307 | Pure std modules, Secret redaction, refinement validation provenance, crypto | Standard-library conformance and secret/provenance rejection |
| M14 | T308–T311, T316–T320 | Capability I/O; schema unit tests and ephemeral integration; linear resources and atomic transactions; pinned WASI Component Model/WIT; fixed-width integers; actors and supervision | V3-IO/TX/FFI/DATA/ACTOR fixtures, trap/quota/error isolation, ownership, restart, and task-local runtime/adapter evidence; full CORE_V3 native parity is gated by T314 in M15 |
| M15 | T312–T315 | Independent Critic properties and deterministic shrinking; protocol v3; formatter/LSP/backend parity; industrial benchmark/release | Fuzz counterexamples, all V3 families and reproducible release evidence |

## Language and boundary rules

- Grammar version 3 activates the constructs in CORE_V3; versions 1 and 2 retain
  their revised behavior. The CORE_V1 reservation tables protect all builtin names.
- `wit` imports exact component/WIT digests under `[capabilities.wasi]`. All host
  imports default to deny. Traps/fuel/memory/decode failures return typed WitError;
  refined decoded values are checked in every mode. No host C-glue FFI exists.
- UInt8/UInt16/UInt32/Int8/Int16/Int32 use checked arithmetic and explicit conversions.
- Actors own isolated state and sequential bounded mailboxes. Typed send/ask/reply,
  supervised spawn, restart strategies, scope cleanup and quotas follow CORE_V3.
  Message cycles are allowed; user call recursion remains forbidden.
- `Secret<T>` stays opaque. Untrusted data requires checked refinement construction;
  an optional ensures clause cannot confer trusted provenance.
- `modifies` and linear ownership are static obligations. Transaction rollback on
  Err/fault is unconditional within the supporting resource adapter scope; direct
  network/filesystem/clock/WASI/actor-send effects are rejected inside a transaction
  by default. Optional ensures/old snapshots run only in fuzz mode. Commit-unknown,
  rollback-failure, retry identity, and persisted-schema rules follow ADR-012.
- Tests use `with schema(...)` or `with sandbox(...)`; handwritten with_mock is
  rejected. Live integration is allowed only inside configured ephemeral sandboxes.
- Only external capability escalation, breaking external public schema changes,
  or quota increases require HUMAN_REQUIRED; internal changes stay AUTO. Runtime/ABI
  and WIT adapters must declare ownership, lifetime, release/drop, error mapping,
  target capabilities, and quotas. CoW/refcounting is an implementation strategy,
  not a hard-real-time guarantee; native OS and GPU integration needs a separate
  target/adapter decision.

## Authority

V3 remains within the product and assurance boundary in
[BASELINE-V1.md](BASELINE-V1.md): fintech is the immediate priority, userspace
systems services are a future direction, kernel/driver/bare-metal support is not
claimed, and AI application integration is distinct from tensor/GPU compilation.

- [ADR-010](01-architecture/decisions/ADR-010-vibe-native-zero-inspection-architecture.md)
- [CORE_V3.md](02-specifications/language/CORE_V3.md)
- [IMPLEMENTATION_SPECIFICATION_V3.md](03-implementation/IMPLEMENTATION_SPECIFICATION_V3.md)
- [task-index.md](04-tasks/task-index.md), [V3-TASKS.md](04-tasks/V3-TASKS.md)

T320 completes M14 and blocks T312. Existing T316–T319 filenames remain stable;
their contracts now implement WASI instead of the superseded C-glue design.

## Session 5 reconciliation

Context Spine schema version 2 and its atomic root/detail publication contract are inherited from the V1 baseline and `LOCAL_PROTOCOL_V1`/`MUTATION_SCHEMA_V1`; the previous one-file/2,000-token shape is superseded. Compatibility of language, JSONL protocol, spine schema, runtime ABI, and persisted data remains independent.

The active diagnostic/evidence rules are
[DIAGNOSTIC_SPEC](02-specifications/verification/DIAGNOSTIC_SPEC.md) and
[EVIDENCE_MODEL](02-specifications/verification/EVIDENCE_MODEL.md). V1 T020 owns
MODULE-002 orphan logic; T044 owns SPINE-001 integrity, root-cause analyzer hints,
safe informational auto-prune and global regression integration. V2 inherits
these rules. V3 T309 owns authoritative schema adapters and real local sandbox
lifecycle; T312 adds full property fuzzing. Missing required evidence blocks the
gate. T309 owns schema-derived hermetic tests and ephemeral live sandboxes;
T316–T319 own the WASI/WIT component path; T320 owns actor runtime and
supervision. No owner acceptance or implementation execution is asserted.

The semantic/backend boundary in [ADR-013](01-architecture/decisions/ADR-013-systems-ai-extension-boundaries.md)
applies to V3: `VerifiedWolioIr` shape checks, backend equivalence evidence, and
semantic-preservation evidence are distinct; tensor/GPU semantics are not implied
by scalar or WIT IR.

Financial transaction and recovery boundaries are defined by
[ADR-012](01-architecture/decisions/ADR-012-financial-semantics-and-failure-boundaries.md),
`CONTRACT_DESIGN`, and the T310/T311/T320 contracts. This does not add a universal
money type, outbox, idempotency service, or automatic persisted-data migration.

## Revision 3.0 candidate workflow scope

[ADR-014](01-architecture/decisions/ADR-014-assurance-workflow-and-roadmap-migration.md)
and [migration register](06-project-management/REVISION-3-MIGRATION.md) integrate
the requirement/decision/contract workflow without changing CORE_V3 semantics.
V1 adds T025 host admission before run, T035/T036 local policy/contract normalization
and required-set derivation before evidence, and T046/T047 authority/dialogue before
M04 finalize. M03 remains a provisioned local workflow; interactive dialogue is
M04, Decimal remains V2 and real transaction/adapter work remains V3. No workflow
claim implies live banking, chain consensus, generic effectful stream/retry/server
support, tensor/GPU or bare-metal support. Deferred scope has explicit reopen
triggers in EXTENSION_BOUNDARIES and is not a hidden gate on unrelated programs.

Required policy/default/enforcer/contract authority and evidence remain scoped;
missing/unknown/not_run blocks only the affected gate. Candidate schema axes are
policy/contract/evaluator 1, CLI/diagnostic 2, evidence 2, lock 2 and additional
protocol/mutation 4; source snapshot/API hash/Context Spine 2 meanings are retained.
All registered task identities persist. Owner review of roadmap option B and
production workload/policy/delegation/target remains open; no acceptance, status,
implementation evidence or deployment authority is recorded here.

The Session 5 language-assurance handoff assigns V3 resource ownership,
transactions, capability/WASI boundaries, actor protocols, property fuzzing, and
validation provenance to structured obligations whose discharge combines static
checks with runtime or adapter evidence. Commit-unknown, rollback-failure,
restart, external-system, and business-policy claims remain outside language-only
proof and require their named enforcer. No new V3 syntax or implementation task
is allocated by this handoff.

## Session 7 industrial runtime, financial, and external-world boundary

[ADR-021](01-architecture/decisions/ADR-021-industrial-runtime-financial-external-boundary.md)
and [INDUSTRIAL_RUNTIME_AND_EXTERNAL_BOUNDARY](03-implementation/INDUSTRIAL_RUNTIME_AND_EXTERNAL_BOUNDARY.md)
govern V3's twenty-one operational domains (`T302`, `T306`–`T311`, `T316`–`T320`)
across four strict planes (Compiler/Language, Runtime/Host, Adapter/Database/Oracle,
and Human Business Policy):
- `transaction(handle)` (`T311`) is resource-local, statically rejects direct
  `Net`/`Fs`/`Clock`/`Wasi`/`Actor::Send` effects by default, fences handles on
  `rollback_failed`, and preserves `commit_unknown` on post-commit timeout/crash
  for durable-identity reconciliation.
- Actor supervision (`T320`) resets private state from its initial checkpoint on
  restart, drops queued messages, invalidates pending `Reply<R>`, uses a monotonic
  runtime clock for restart windows (virtual clock in verification), and makes zero
  claim of external-effect rollback, cancellation, or `exactly-once`.
- Universal claims on `saldo ledger`, `exactly-once`, `payment success`,
  `rollback external effect`, `currency policy`, and `reconciliation` are
  prohibited; every claim in those six areas requires all six bound pillars
  (`policy`, `adapter`, `durable identity`, `retention rule`, `isolation rule`,
  and `independent oracle`) or remains `unknown`/`not_run`/`blocked`.
- Newly recorded documentation conflicts `C45-01` (`T302`), `C45-02` (`T308`), and
  `C45-03` (`T306`), alongside `D12-02` (`T304`), remain explicitly open for
  coordinated resolution without silent semantic invention.

## Session 8 agent protocol v3 and business-only interaction handoff

Under [ADR-022](01-architecture/decisions/ADR-022-agent-protocol-and-business-only-interaction.md)
and [AGENT_WORKFLOW_AND_BUSINESS_INTERACTION](02-specifications/protocol/AGENT_WORKFLOW_AND_BUSINESS_INTERACTION.md),
V3's `M15` property-fuzzing counterexample shrinker (`T312`) and `protocol_version: 3`
/ profile-4 language-3 mutation surface (`T313`: `resource`, `modifies`/`old`/
`transaction`, `wit`, `actor`/`supervise`, `property` with `schema`/`sandbox`
`TestEnv`) operate strictly inside the Session 8 zero-code-review loop:
- Shrunk `WOLIO-FUZZ-001` counterexamples (with `Secret<T>` redacted as
  `"<REDACTED:Secret>"`), Stage 1/Stage 2 integration failures (`T309`), and
  transaction/actor outcomes (`T311`/`T320`) drive autonomous MCTS branch repair
  (`T044`) without human source/diff/patch review or failing-test waivers.
- Capability/WASI/quota escalations (`HUMAN_REQUIRED`) and additive public module/
  operation dispositions (`POST_REVIEW`) project business consequences only (`T047`/
  `T046`), while unallocated vendor banking/chain adapters, unavailable Docker/WASI
  engines, and unsupported targets (`GPU`/tensor/bare-metal/native-C-FFI/`X9-*`)
  fail closed as `unsupported` / `configuration_failure` with explicit residual
  uncertainty. Open conflict `C46-02` (MCTS `max_exploration_nodes` vs `T315`
  3-repair wording) is tracked alongside `D12-02` and `C45-01`–`C45-03`.

## Session 9 V3 industrial acceptance, adapter-activation, and financial deployment gates

Under [ADR-023](01-architecture/decisions/ADR-023-evidence-envelope-release-gates-and-industrial-acceptance.md)
and [EVIDENCE_AND_RELEASE_ACCEPTANCE](02-specifications/verification/EVIDENCE_AND_RELEASE_ACCEPTANCE.md):
- V3's two-stage schema/container tests (`T309`), linear transactions (`T310`/`T311`),
  WASI/WIT sandboxes (`T316`–`T319`), process-isolated actors (`T320`), property
  fuzzer (`T312`), and V3 native parity (`T314`) bind into the 18-field
  `wolio.evidence-envelope` (`schema_version: 3`) with 24-trigger invalidation
  and adversarial acceptance coverage `S9-01`–`S9-12`.
- V3 `G4-TOOLCHAIN` (`T315`) checks `POST_REVIEW` dispositions strictly from the
  **protected `T046` controller** (rejecting forged `.wolio-log/` entries; see
  `C47-02` in `.execution/blockers/PREP-0047-evidence-release-conflicts.md`),
  emits `RELEASE_EVIDENCE.json` (`wolio.release-gate-receipt.v1`), and never
  grants `G5-ADAPTER` (`production_adapter_activation`) or `G5-FINANCIAL`
  (`financial_deployment`), both of which require all applicable Stage 1/2,
  all-path dominance, six-pillar financial bindings, zero `commit_unknown`/
  `rollback_failed`, and separate external operator `G5` authorization.

## Session 10 V3 industrial benchmark redesign (`industrial-v3-r4`)

Under [ADR-024](01-architecture/decisions/ADR-024-professional-vibe-coding-benchmark-and-success-metrics.md)
and [BENCHMARK_PLAN](06-project-management/BENCHMARK_PLAN.md) (`r4`), `T315`
supersedes 5-arm `industrial-v3-r3` (`1,500` runs) with 7-arm `industrial-v3-r4`
(`30 × 10 × 7 = 2,100` primary runs across `WC`, `WD`, `GO`, `RUST`, `TS`,
`SPARK` [`SPARK_Mode => On` core + Ada runtime/Stage-2 adapter boundary], and
`OAC` [strict Rust], plus optional `formal-r4` and `OAC-TS` strata), resolves
`C46-02` via equal `max_candidate_evaluations = 16` and `600s` active ceilings,
measures all 19 metrics (`M01`–`M19`) alongside `W01`–`W16` and `LW-03`–`LW-06`
(explicitly verifying `M08` adapter/DB dominance where pure proofs alone cannot
establish cross-record isolation and `M14` `commit_unknown`/`rollback_failed`/
actor-restart honesty), enforces `B-RULE-01`, `B-RULE-02`, `C48-02`, and
`S10-01`–`S10-12`, and preserves `C47-02` `G4-TOOLCHAIN` != `G5` separation.

## Session 11 roadmap migration, conflict dispositions, and 12-element V3 completeness (`ADR-025`)

Under [ADR-025](01-architecture/decisions/ADR-025-roadmap-task-contracts-and-revision-3-migration.md)
and [REVISION-3-MIGRATION](06-project-management/REVISION-3-MIGRATION.md), all
20 V3 task contracts (`T301`–`T320`) explicitly carry all twelve mandatory
contract elements without moving any V3 feature milestone or changing live
`PLANNED` statuses:
- **Candidate-resolved non-semantic conflicts (`S11-02`):** `C45-01` (`T302`
  stale `bounded for loop` prose superseded by `CORE_V2` finite `Stream::fold`)
  and `C45-02` (`T308` recognizes all 11 normative `CORE_V3` §5 effects
  including `Actor::Spawn`/`Actor::Send`; `T320` owns actor AST/runtime).
- **Explicitly quarantined `OPEN` V3 semantic conflicts (`S11-03`):** `D12-02`
  (`T304` `std::math::clamp` ordinary-mode invalid-range fault vs fuzz-only
  `WOLIO-CONTRACT-002`) and `C45-03` (`T306` `std::secret::to_bytes` vs
  `CORE_V3` §3 9-module inventory) remain explicitly `OPEN` with zero invented
  language semantics pending coordinated V3 language/std-library amendment.

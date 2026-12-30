`.blueprint/BASELINE-V2.md`
# Wolio V2 — Finite Streams, Collections, Pure Predicates, and Architecture Policy

**Status:** revision `3.0` documentation candidate, 2026-12-05; owner acceptance pending.
**Entry prerequisite:** Complete V1 (`M01`–`M07`) and owner V2 gate acceptance, followed by M08. Advancing earlier needs a new coordinated dependency/baseline amendment; no prose exception bypasses T201 prerequisites.

## 1. Purpose of V2

V1 proves the core thesis—nominal types, explicit `Result`/`Option`, first-class
refinement boundaries, adversarial property synthesis, explicit
`effects`/`dependencies`, Macro-Capability envelopes, Context Spine integrity,
and structured AST mutations—on an acyclic, loop-free language slice.

V2 completes the **core systems & application programming language** so Wolio can
express real industrial algorithms, low-level data manipulation, and multi-module
domain architectures without opening the door to AI workarounds:
1. **V1 Bug-Fix & Regression Hardening (`M08`):** Triage, reproduce with failing
   conformance fixtures, and fix all compiler, diagnostic, protocol, and backend
   defects discovered during V1 implementation and the M06 benchmark before adding
   any V2 syntax.
2. **Finite Functional Streams:** Express iteration exclusively with map/filter/fold/
   chunk/paginate/zip/take/flat_map over finite sources, pure callbacks and structural
   termination. No manual loop bound or invariant syntax.
3. **Immutable Value Collections with Turbofish Syntax (ADR-009):** Add `List<T>`,
   canonical-order `Map<K, V>`, and canonical `Set<T>` with unambiguous generic turbofish
   constructor syntax (`List::empty::<T>()`, `Map::empty::<K, V>()`, `Set::empty::<T>()`)
   or declaration-target type inference, resolving Pratt parser `<` comparison ambiguities.
   Collections are pure and immutable with deterministic value ordering; physical
   layout and allocator strategy remain implementation details.
4. **Exact Financial Decimal Arithmetic & Explicit Rounding:** Add 128-bit fixed-scale
   `Decimal` (scale `10^6`, zero IEEE-754 float drift). Standard `*` and `/` operators
   strictly trap on unrepresentable fractional remainders, while explicit financial
   builtins `Decimal::mul_round(a, b, RoundingMode)` and `Decimal::div_round(a, b, RoundingMode)`
   provide audited rounding modes (`HalfEven`, `HalfUp`, `Floor`, `Ceil`, `Truncate`).
   `Decimal` is unitless: currency identity, domain scale, conversion rates, and
   ledger balancing are explicit application/library or adapter obligations, not
   implicit language semantics.
5. **Checked Bitwise Operations for Systems Programming:** Add functional bitwise
   primitives for `Int` and `UInt`: `bit_and`, `bit_or`, `bit_xor`, `bit_shl`, `bit_shr`,
   `bit_not`. Shift amounts are strictly controlled (`0 <= n < 64`) with zero silent
   wraparound or undefined behavior.
6. **Reusable Pure `predicate` Declarations:** Allow refinements, stream filters,
   and optional fuzz `requires`/`ensures` clauses to call reusable, guaranteed-pure, acyclic `predicate`
   declarations without duplicating complex boolean expressions.
7. **Multi-Module Agent Mutations & `[architecture]` Layer Enforcement:** Allow the
   agent protocol (`protocol_version: 2`) to create/delete modules and imports while
   statically enforcing module dependency allow/deny rules (`WOLIO-ARCH-001`) so AI
   can never import infrastructure from domain modules.
8. **Consolidated 14-Crate Toolchain & Checked Backend Boundary:** Implement all V2 compiler
   middle-end extensions inside `crates/wolio-semantic` (submodules `resolver`, `types`,
   `graph`, `contracts`, `effects`, `analyzer`), preserve finite stream semantics in
   checked IR regions in `crates/wolio-ir`, and use textual LLVM IR (`.ll`) as the
   current backend representation compiled hermetically via pinned `clang` in
   `crates/wolio-codegen`. LLVM is not the language semantic authority; MLIR is not
   a dependency.
9. **Full Algorithmic Comparative Benchmark Matrix (`T215`):** Execute a full 24-task
   × 10-seed × 7-arm (1,680 primary runs, `algorithm-v2-r4`) comparative evaluation across Wolio V2 core, Wolio V2 domain-contract, Go, Rust,
   TypeScript, Ada/SPARK, and ordinary agent coding (`OAC`), evaluating streams, collections, Decimal, architecture rules, and all 19 professional vibe-coding metrics (`M01`–`M19`).

## 2. Non-collision guarantees with V1 and V3

- **Lexical compatibility:** The canonical reservation sets and builtin-name
  restrictions in CORE_V1 and INTERFACE_CONTRACTS apply across all versions.
- **Manifest version gating:** Projects with `[language] version = "1"` continue to
  enforce V1 restrictions (`WOLIO-FEATURE-001` on V2 constructs); `[language] version = "2"`
  enables `CORE_V2.md`.
- **Diagnostics and IR:** WOLIO-ARCH-001 enforces module boundaries. Retired
  WOLIO-CONTRACT-005/006 remain reserved, never emitted or reassigned.

## 3. V2 delivery profiles (`M08`–`M11`)

| Milestone | Work units | Scope | Exit evidence |
|---|---|---|---|
| `M08` — V1 Bug-Fix & Regression Gate | `T201`–`T203` | Resolve all open V1 compiler/protocol/codegen defects; convert M06 benchmark failure patterns into regression tests; bump language gate for V2 | Zero open V1 P0/P1 bugs; all `BUG-*` fixtures pass in interpreter and native builds |
| `M09` — Finite Streams, Collections, Bitwise & Decimal | `T204`–`T208` | Parse pure lambdas and stream combinators; implement finite iteration, List/NonEmptyList/Map/Set, checked scalars and formatting | V2-STREAM and V2-DATA conformance, empty/short-circuit/cardinality faults |
| `M10` — Pure Predicates, Architecture Policy & Agent Protocol v2 | `T209`–`T212` | Implement `predicate` declarations and calls inside contracts, `[architecture]` module allow/deny rules (`WOLIO-ARCH-001`), and `protocol_version: 2` (`create_module`, `add_import`, canonical code snippet strings / stream/lambda/predicate AST payloads, purity checks) | Predicate cycle/purity rejection, architecture layer rejection, multi-module agent mutation fixtures |
| `M11` — V2 Native Parity, Tooling & Algorithmic Benchmark | `T213`–`T216` | Lower finite streams, collections, bitwise ops, and `Decimal` to `VerifiedWolioIr` and textual LLVM IR (`.ll`); update `wolio fmt` and `wolio lsp` for V2; run 24-task algorithmic/collection/policy benchmark (`W04`, `W07`, `W08`, 7 arms, 1,680 runs `r4`) | Interpreter/native differential parity on all V2 fixtures; published 1,680-run 19-metric V2 comparative benchmark report after 5-artifact freeze |

## 4. Normative V2 documents

V2 remains within the product and assurance boundary in
[BASELINE-V1.md](BASELINE-V1.md): fintech is the immediate priority, userspace
systems services are a future direction, kernel/driver/bare-metal support is not
claimed, and AI application integration is distinct from tensor/GPU compilation.
V2 inherits the scoped-obligation, protected policy/oracle, trusted-component,
input-invalidation, and source/toolchain-release/deployment separation rules from
V1.

- Paradigm authority: [ADR-009](01-architecture/decisions/ADR-009-unconventional-paradigm-unification.md)
- Language grammar and semantics: [CORE_V2.md](02-specifications/language/CORE_V2.md)
- Implementation architecture and crate extensions: [IMPLEMENTATION_SPECIFICATION_V2.md](03-implementation/IMPLEMENTATION_SPECIFICATION_V2.md)
- Standalone task contracts (`T201`–`T216`): [task-index.md](04-tasks/task-index.md) and [V2-TASKS.md](04-tasks/V2-TASKS.md)


## Session 4 systems and AI boundary

[ADR-013](01-architecture/decisions/ADR-013-systems-ai-extension-boundaries.md)
requires the semantic model and checked IR to remain independent of LLVM/MLIR.
Stream order, effects, faults, refinements, short-circuiting and first-fault
behavior remain obligations through lowering. Optional fusion/SIMD and scalar
lowering are implementation strategies only when preservation evidence passes.
Tensor/GPU semantics are not present in the V2 scalar IR.

## Session 5 reconciliation

Context Spine schema version 2 and its atomic root/detail publication contract are inherited from the V1 baseline and `LOCAL_PROTOCOL_V1`/`MUTATION_SCHEMA_V1`; the previous one-file/2,000-token shape is superseded. Compatibility of language, JSONL protocol, spine schema, runtime ABI, and persisted data remains independent.

The active diagnostic/evidence rules are
[DIAGNOSTIC_SPEC](02-specifications/verification/DIAGNOSTIC_SPEC.md) and
[EVIDENCE_MODEL](02-specifications/verification/EVIDENCE_MODEL.md). V1 T020 owns
MODULE-002 orphan logic; T044 owns SPINE-001 integrity, root-cause analyzer hints,
safe informational auto-prune and global regression integration. V2 inherits
these rules. V3 T309 owns authoritative schema adapters and real local sandbox
lifecycle; T312 adds full property fuzzing. Missing required evidence blocks the
gate. T204/T206/T213 are the only V2 stream surface; no loop-invariant verifier
is required or permitted. No owner acceptance or implementation execution is
asserted.

The financial boundary in [ADR-012](01-architecture/decisions/ADR-012-financial-semantics-and-failure-boundaries.md)
applies to V2 `Decimal`: no implicit currency, conversion, or rounding policy is
introduced, and ledger invariants remain application/adapter obligations.

## Revision 3.0 candidate workflow scope

[ADR-014](01-architecture/decisions/ADR-014-assurance-workflow-and-roadmap-migration.md)
and [migration register](06-project-management/REVISION-3-MIGRATION.md) integrate
the requirement/decision/contract workflow without changing CORE_V2 semantics.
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

The Session 5 language-assurance handoff assigns V2 pure predicates and finite
stream termination to derived structured proof obligations. Predicate purity,
acyclicity, finite source, order, short-circuiting, effects, and faults remain
checked semantics; no manual loop-invariant syntax or universal proof claim is
added. Formal discharge beyond the allocated T075–T079 V1 assurance lane remains unallocated.

## Session 7 financial scalar and runtime boundary handoff

Under [ADR-021](01-architecture/decisions/ADR-021-industrial-runtime-financial-external-boundary.md)
and [INDUSTRIAL_RUNTIME_AND_EXTERNAL_BOUNDARY](03-implementation/INDUSTRIAL_RUNTIME_AND_EXTERNAL_BOUNDARY.md),
V2 `Decimal` (`T205`) belongs strictly to Planes 1 and 2 as a unitless 128-bit
fixed-scale-6 numeric primitive with checked arithmetic and explicit
`RoundingMode`. It makes no universal claim on `currency policy`, `saldo ledger`,
`exactly-once`, `payment success`, `rollback external effect`, or `reconciliation`;
any financial claim in those six areas requires all six bound pillars (`policy`,
`adapter`, `durable identity`, `retention rule`, `isolation rule`, and
`independent oracle`) and remains `unknown`/`not_run`/`blocked` in pure V2 scope
whenever external adapter/database enforcement (`V3`) is absent.

## Session 8 agent protocol v2 and business-only interaction handoff

Under [ADR-022](01-architecture/decisions/ADR-022-agent-protocol-and-business-only-interaction.md)
and [AGENT_WORKFLOW_AND_BUSINESS_INTERACTION](02-specifications/protocol/AGENT_WORKFLOW_AND_BUSINESS_INTERACTION.md),
V2 multi-module mutations (`T211`: `protocol_version: 2` and profile-4 language-2
bodies for `create_module`, `delete_module`, `add_import`, `remove_import`,
`predicate`, finite `Stream`, `Decimal`) and V2 analyzer extensions (`T212`)
inherit the full zero-code-review firewall:
- Finite-by-construction `Stream` combinators eliminate manual loop-invariant
  writing for general V2 agent code while `[architecture]` violations fail
  statically (`WOLIO-ARCH-001`, never converted into a fourth approval trigger or
  human code review).
- Missing pure financial policy choices (currency set, scale, `RoundingMode`)
  route strictly through `T047`/`T046` bounded `Scalar` business questions with
  operational consequences, while absent external ledger/database adapters remain
  `unknown`/`not_run`/`blocked` technical limits (`Response.class = "unsupported"`
  or `"configuration_failure"`). Open benchmark repair-budget alignment conflict
  `C46-02` (`max_exploration_nodes` vs `T215` 3-repair wording) is tracked in
  `.execution/blockers/PREP-0046-agent-protocol-conflicts.md` for Session 10/11.

## Session 9 V2 evidence envelope and release-gate handoff

Under [ADR-023](01-architecture/decisions/ADR-023-evidence-envelope-release-gates-and-industrial-acceptance.md)
and [EVIDENCE_AND_RELEASE_ACCEPTANCE](02-specifications/verification/EVIDENCE_AND_RELEASE_ACCEPTANCE.md),
V2 (`M08`–`M11`) inherits the 18-field `wolio.evidence-envelope` (`schema_version: 3`,
alongside backward-compatible `evidence: 2`), `G4-PACKAGE` Git-native package
release/lock-2 integrity checks (`T070`/`T071` exercised across V2 multi-module
packages), and V2 `G4-TOOLCHAIN` (`T216`) emitting `RELEASE_EVIDENCE.json`
(`wolio.release-gate-receipt.v1`) bound to V1 `BUG-*` regression pass, V1 upward
version isolation, V2 interpreter/native differential parity (`T213`), and
protected `T046` `POST_REVIEW` dispositions—without claiming `G5-ADAPTER` or
`G5-FINANCIAL` live banking deployment authority.

## Session 10 V2 benchmark redesign (`algorithm-v2-r4`)

Under [ADR-024](01-architecture/decisions/ADR-024-professional-vibe-coding-benchmark-and-success-metrics.md)
and [BENCHMARK_PLAN](06-project-management/BENCHMARK_PLAN.md) (`r4`), `T215`
supersedes 5-arm `algorithm-v2-r3` (`1,200` runs) with 7-arm `algorithm-v2-r4`
(`24 × 10 × 7 = 1,680` primary runs across `WC`, `WD`, `GO`, `RUST`, `TS`,
`SPARK` [Ada fixed-point/`GNATprove`], and `OAC` [strict Rust], plus optional
`formal-r4` and `OAC-TS` strata), resolves `C46-02` via equal
`max_candidate_evaluations = 16` and `600s` active ceilings, permits pinned
industrial decimal/validation libraries in baseline arms, measures all 19
metrics (`M01`–`M19`) across `LW-01`/`LW-02` and the four V2 strata, and
enforces `B-RULE-01`, `B-RULE-02`, `C48-02`, and `S10-01`–`S10-12`.

## Session 11 roadmap migration and 12-element V2 contract completeness (`ADR-025`)

Under [ADR-025](01-architecture/decisions/ADR-025-roadmap-task-contracts-and-revision-3-migration.md)
and [REVISION-3-MIGRATION](06-project-management/REVISION-3-MIGRATION.md), all
16 V2 task contracts (`T201`–`T216`) carry explicit 12-element completeness
summaries without moving any V2 feature milestone, recycling any ID, or
changing live `PLANNED` statuses; `V2-TASKS.md` non-immediate `Blocks` mirrors
on `T204`/`T205` (`C49-01`) are synchronized with the sole normative task files.

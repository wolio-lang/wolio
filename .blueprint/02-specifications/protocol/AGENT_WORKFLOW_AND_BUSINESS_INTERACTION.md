# Agent workflow and business-only human interaction

- **Status:** Revision 3.0 documentation candidate; normative for `M04` (`T040`–`T044`, `T046`–`T047`), `M03` input/evaluator feeds (`T035`–`T036`), optional `M07-F` proof-attempt handoff (`T075`–`T079`), and `V2`/`V3` protocol extensions (`T211`–`T212`, `T312`–`T313`); owner baseline acceptance pending.
- **Decisions:** [ADR-010](../../01-architecture/decisions/ADR-010-vibe-native-zero-inspection-architecture.md), [ADR-014](../../01-architecture/decisions/ADR-014-assurance-workflow-and-roadmap-migration.md), [ADR-015](../../01-architecture/decisions/ADR-015-business-authority-and-machine-trust.md), [ADR-020](../../01-architecture/decisions/ADR-020-task-amendment-and-session-reconciliation.md), [ADR-021](../../01-architecture/decisions/ADR-021-industrial-runtime-financial-external-boundary.md), [ADR-022](../../01-architecture/decisions/ADR-022-agent-protocol-and-business-only-interaction.md).
- **Co-authorities:** Wire envelopes and transport stay owned by [LOCAL_PROTOCOL_V1.md](LOCAL_PROTOCOL_V1.md) and [ASSURANCE_PROTOCOL_V4.md](ASSURANCE_PROTOCOL_V4.md); AST/code mutation encoding and Context Spine schema 2 by [MUTATION_SCHEMA_V1.md](MUTATION_SCHEMA_V1.md); tier rules by [APPROVAL_MATRIX_V1.md](APPROVAL_MATRIX_V1.md); policy/descriptor encoding by [ASSURANCE_INPUTS_V1.md](../ASSURANCE_INPUTS_V1.md); requirement/contract semantics by [CONTRACT_DESIGN.md](../CONTRACT_DESIGN.md); diagnostics by [DIAGNOSTIC_SPEC.md](../verification/DIAGNOSTIC_SPEC.md); evidence/gates by [EVIDENCE_MODEL.md](../verification/EVIDENCE_MODEL.md) and [ASSURANCE_MODEL.md](../verification/ASSURANCE_MODEL.md); principal isolation by [EXECUTION_TRUST_V1.md](../../03-implementation/EXECUTION_TRUST_V1.md) and [INDUSTRIAL_RUNTIME_AND_EXTERNAL_BOUNDARY.md](../../03-implementation/INDUSTRIAL_RUNTIME_AND_EXTERNAL_BOUNDARY.md).

---

## 1. Architectural invariant: zero human code review by construction

In Wolio's product workflow, humans act exclusively on **Plane 4 (`Human Business
& Operational Authority`)** and never inspect source code, diffs, AST fragments,
patches, test bodies, or proof scripts. Mechanical enforcement means:

1. **Protocol-level payload exclusion:** Every human-facing dialogue, adoption,
   approval, and distribution record (`T047` / `T046`) operates strictly over
   typed `Scalar` choices, bounded capability/compatibility deltas, explicit
   operational consequences, and scoped provenance (`Ref`, `Origin`, `Scope`)—never
   source hunks, `{code: string}`, AST diffs, or failing-test override flags.
2. **Principal-separated authority (`EXECUTION_TRUST_V1`):** The untrusted AI
   generator (`A`) and critic (`C`) have zero write access to protected policy,
   oracle, delegation, approval, review-disposition, or evidence-collector stores
   (`P`, `O`, `E`, `L`). Only the authenticated human/delegated controller
   endpoint (`T046`, `assurance.adopt`, mutation-approval issuer, `POST_REVIEW`
   disposition endpoint) mutates Plane-4 authority records via write-ahead CAS.
3. **Orthogonality of business consent and technical acceptance:** Authenticated
   human consent (`assurance.adopt`, `wolio.mutation-approval.v4`, `POST_REVIEW`
   `accepted`) clears only its specific Plane-4 authority requirement. Technical
   acceptance (`G2` `apply`, `G3` `finalize`, `G4` release packaging) is decided
   solely by Planes 1–3 (`K`, `I`, `V`, `R`, `D`, `X`, `O`, aggregated by `E` in
   `T032`). Neither plane can override or substitute for the other.

---

## 2. Deterministic end-to-end agent workflow state machine

Every strict zero-code-review session runs over `ASSURANCE_PROTOCOL_V4`
(`protocol_version: 4`) after negotiating `business-authority-only-v1` alongside
`bounded-applicability-v1`, `conjunctive-composition-v1`, `protected-authority-v1`,
`evidence-tuple-v2`, `gate-separation-v1`, and `assurance-dialogue-v1` (`T040`).
Unsupported consumers or feature-dropping retries fail closed before any staging.

```mermaid
flowchart TD
  N["1. Negotiate Profile 4 (T040)\nbusiness-authority-only-v1"] --> B["2. Brief & Spine Navigation (T040/T044)\ninspect(context_spine) + untrusted brief"]
  B --> A["3. Requirement & Epistemic Assessment (T035/T036/T047)\nassurance.assess -> fact / policy / assumption / default / unresolved"]
  A -->|"Unsupported syntax, target,\nX9 gap, or missing tool/enforcer"| U["Explicit Rejection (T047)\nResponse: unsupported / configuration_failure\nStatus: not_run / unknown / blocked"]
  A -->|"Unresolved business policy\noutside valid T046 delegation"| Q["4. Bounded Business Question (T047)\nassurance.propose + assurance.question\nFinite Scalar options + consequences"]
  Q -->|"H defers, rejects, or\ngives ambiguous prose"| UR["Remains Unresolved (T046/T047)\nWOLIO-ASSURANCE-001/002\nG1/G3 blocked; zero invented default"]
  Q -->|"Authenticated H / delegated\nanswer via T046 assurance.adopt"| A
  A -->|"Policy & safe_default resolved\nwithin active epoch"| P["5. Typed Implementation Plan (T041/T042/T044)\nAuto-Prune + AST diff + tier + assurance_binding"]
  P -->|"HUMAN_REQUIRED trigger\n(Capability / Public Schema / Quota)"| HR["6. Business-Consequence Approval (T046/T042)\nCapability/compatibility/quota prompt\nEd25519 single-use <=24h token"]
  HR -->|"Denied / expired / revoked"| UR
  HR -->|"Approved"| M["7. Staged Source, Critic & Proof-Attempt Verify (T025/T032/T043/T044 + opt. T075-T079)"]
  P -->|"AUTO or POST_REVIEW"| M
  M -->|"Counterexample or root_cause\nwithin MCTS node/quota budget"| R["8. MCTS Rollback & Structural Repair (T044)\nRollback staged source/Spine/evidence\nReuse T046 decisions; no oracle edit"]
  R --> P
  M -->|"MCTS / quota budget exhausted"| VF["Fail-Closed Verification Stop (T044/T047)\nResponse: verification_failure\nRoot-cause tree + residual uncertainty\nNEVER human code review"]
  M -->|"All required Plane 1-3 children pass"| AP["9. Atomic CAS Apply & Finalize (T043/T044)\nSource + Spine v2 + G3 receipt +\nmandatory residual uncertainty report"]
```

### The ten mandatory agent workflow capabilities

| # | Capability | Machine mechanism and boundary | Owning tasks |
|---|---|---|---|
| 1 | **Understand business brief** | Parse brief and `intent` as untrusted goals, never as self-adopted authority or heuristic domain guesses (`Hello World` implies zero banking obligations). Map goals against technical Context Spine (`inspect(context_spine)`) and `T036` logical `root_` (`application`, `export`, `adapter`, `actor`, `expected`), `req_`, `dec_`, and `obl_` nodes. | `T040`, `T036`, `T047` |
| 2 | **Discover missing requirements** | Evaluate `T035` local/package descriptor closure and `T036` three-valued applicability (`all`/`any`/`not`) + conjunctive composition to surface `decision_unresolved`, `applicability_undetermined`, `authority_missing`, `enforcer_missing`, `oracle_missing` (including Session 7's 6 financial pillars), unimplemented `expected` roots (`symbols: []`), deleted symbols/pointers, and missing `intent` (`WOLIO-LINT-005`). | `T035`, `T036`, `T044` |
| 3 | **Ask bounded-option questions** | Emit `assurance.propose` / `assurance.question` (`Response.class = "ask_owner"`) strictly when an applicable business decision lacks valid adopted policy and active `T046` delegation. Options are a finite non-empty set of typed `Scalar` values within the conjunctive `Requirement.choices` intersection (plus `H` `defer`/`reject`). Deduplicate by `(decision_id, root_id, tenant, requirement_revision, authority_role)` and reuse valid answers. | `T047`, `T036`, `T046` |
| 4 | **Explain option consequences** | Every presented option carries domain, risk, cost/storage/quota, compatibility, failure/uncertainty, and tenant consequences alongside exact `Scope`, `requirement_revision`, factual `Origin`, and authority-gap reason. Untrusted publisher/agent text is escaped, redacted, and inert. | `T047`, `T046` |
| 5 | **Distinguish `fact`, `policy`, `assumption`, `default`, `unresolved decision`** | Enforce the five-way epistemic state table in §3 across schema-1 inputs, `T036` evaluation, `SPO` premise closures (`T075`), and schema-2 diagnostic `assessment` views without conflating descriptive facts, authenticated rules, conditional proof premises, delegated defaults, or missing choices. | `T035`, `T036`, `T046`, `T047`, `T075` |
| 6 | **Produce typed implementation plan** | Build `plan` payloads (`wolio.mutation.v1`–`v4`) using typed AST operations or server-parsed canonical `{code: string}` within declared `scope.paths` and `scope.symbols`, execute deterministic Mechanical Auto-Prune (`WOLIO-ANALYZER-003` `info`), compute canonical `plan_hash`, `ast_diff_hash`, `sym_` rename/move provenance, `approval_tier`, and post-prune `assurance_binding`. | `T041`, `T042`, `T044` (`T211`/`T313`) |
| 7 | **Generate source and proof attempt** | Synthesize zero-unsafe Wolio source (nominal refinements, `Result`/`match`, explicit sets, V2 pure `predicate`s & finite `Stream`s without manual loop invariants for general code, V3 linear `resource`/`transaction`/`actor`/`wit`/`Secret<T>`); keep Critic (`C`) adversarial properties independent (`T032`/`T312`); treat optional `A` formal proof attempts (`A05`–`A09`) as untrusted candidate artifacts requiring `T075` admission and `T076` independent replay (or `unsupported`/`not_run`/`unknown` when unavailable). | `T041`, `T032`, `T312`, `T075`–`T079` |
| 8 | **Repair from counterexamples** | Consume shrunk fuzz counterexamples (`WOLIO-VERIFY-002`, `WOLIO-FUZZ-001`), formal/model refutations (`T076`–`T079`), and `DIAGNOSTIC_SPEC` §8 `root_cause` trees across isolated MCTS branches (`.wolio/staging/<branch_id>`) under `T025` parent quotas; roll back failed source/Spine/evidence atomically; preserve policy/oracle/required-set invariants; stop fail-closed on budget exhaustion. | `T044`, `T032`, `T312`, `T025` |
| 9 | **Explain residual uncertainty** | Populate CLI schema-2 `result.assurance.limitations`, profile-4 `Response.limitation` / `Gate.reasons`, and diagnostic `assessment.evidence.limitations` with explicit business-readable bounds: finite `tested` sampling, finite `model_checked` bounds, conditional `proven` premises/TCB, `not_run` stages, `commit_unknown`/`rollback_failed`/cleanup ambiguity, missing financial pillars, and `G3` != `G4` != `G5`. Forbid unqualified `"verified"` wording (`S3-14`). | `T047`, `T044`, `T032` |
| 10 | **Reject unsupported requests explicitly** | Return `Response.class = "unsupported"` or `"configuration_failure"` (`WOLIO-FEATURE-001`, `WOLIO-ASSURANCE-003`, or `WOLIO-ASSURANCE-001` `enforcer_missing`/`stage_not_run`) for higher-version syntax, unnegotiated features, unsupported targets (kernel/driver/bare-metal/GPU/tensor/native-OS FFI), deferred `X9-01`–`X9-06` gaps, missing host/container/formal tools, or unallocated vendor adapters—never lowering via meaning-changing fallbacks or asking `H` to inspect code. | `T040`, `T047`, `T035`, `T036`, `T050`–`T053` |

---

## 3. Five-way epistemic model (`fact`, `policy`, `assumption`, `default`, `unresolved decision`)

The evaluator (`T036`), authority controller (`T046`), dialogue presenter
(`T047`), and formal admission layer (`T075`) enforce five mutually exclusive
epistemic roles. No agent or compiler pass may silently promote one category into
another:

| Epistemic category | Canonical representation | Authority & validation rule | Allowed machine use | Failure / missing behavior |
|---|---|---|---|---|
| **`fact`** | `policy.facts` (`{key, value: Scalar, origin: Origin, closed: boolean}`) in `ASSURANCE_INPUTS_V1` + compiler-analyzed typed graph/target facts (`T023`/`T035`) | Descriptive input bound to `Origin`; `T035`/`T036` verify authority and completeness rather than trusting a self-declared `closed: true` flag from untrusted bytes | Drives three-valued `Requirement.applicability` (`applicable`, `not_applicable`, `undetermined`); `closed: true` verified facts may prove `not_applicable` exclusion with recorded reason | Missing, stale, or `closed: false` facts evaluate `not(unknown) = unknown` -> `applicability_undetermined` (`WOLIO-ASSURANCE-001`); never excluded silently |
| **`policy`** | `policy.requirements`, explicit `policy.decisions` (`selection: "explicit"`, `default_ref: null`, `authority_event: Ref`), `adoptions`, `claims` (`ASSURANCE_INPUTS_V1`) | Authenticated `H` adoption via `T046` (`P`) binding exact `Scope`, `requirement_revision`, value, interpretation, validity/expiry, revocation handle, predecessor, and `authority_epoch` | Establishes mandatory `obl_` obligations, limits, rounding/currency/retention/isolation parameters, and gate targets; survives symbol/test/manifest deletion | Invalid/out-of-range value, expired/revoked authority, wrong tenant/role, or empty conjunctive intersection fails `WOLIO-ASSURANCE-002` (`choice_invalid` / `authority_denied` / `authority_revoked` / `choice_conflict`) |
| **`assumption`** | `SPO` (`wolio.spo.v1`) and `ObligationGraph` premise/lemma closures (`T075`/`T078`), model bounds/fairness (`T077`), and `policy.providers` external boundary contracts | Explicit conditional premise declared in the obligation/model/lowering record; never self-discharged or erased during aggregation (`ASSURANCE_MODEL` §§3–5) | Bounds conditional `proven` / `model_checked` claims and generates dependent `A03`/`A10` runtime or adapter child requirements | Undischarged external assumption without `A10` evidence, vacuous/contradictory precondition, or circular lemma keeps claim `unknown` / conditional and blocks unconditional gate opening |
| **`default`** | `Requirement.default_rule` (`{kind: "delegated_candidate", choice: Scalar}`) paired with `policy.decisions` (`selection: "defaulted"`, `default_ref: Ref`, `authority_event: Ref`) and active `policy.delegations` | Package/descriptor installation **never** activates a default. Requires `delegated_candidate` surviving conjunctive composition + exact unexpired, unrevoked `T046` `delegation` matching `(scope, decision_key, choice, requirement_revision, default_ref, epoch)` | Resolves decision deterministically (`Response.class = "safe_default"`) without interrupting `H` | Forbidden when `default_rule` is `explicit_required` or `unsafe_to_default`; competing non-identical defaults without explicit `H` choice fail `WOLIO-ASSURANCE-002` (`default_conflict`); missing/expired delegation leaves decision `unresolved` |
| **`unresolved decision`** | `policy.decisions` with `selection: "unresolved"`, `value: null`, `default_ref: null`, `authority_event: null` (or omitted decision for an applicable choice-bearing requirement) | Absence of valid explicit `policy` and valid delegated `default` (including `H` deferral, silence, or ambiguous free-text answer) | Triggers `WOLIO-ASSURANCE-001` (`reason: "decision_unresolved"`) and `Response.class = "ask_owner"` via `T047`; `inspect`/`plan` proposals remain queryable as pending | Strictly blocks `G1` (effectful admission), `G2`/`G3` (`apply`/`finalize`), `G4`, and `G5`; agent is forbidden from hardcoding a magic fallback constant (`WOLIO-LINT-004` / `WOLIO-ANALYZER-004` / `WOLIO-ASSURANCE-001`) |

---

## 4. Machine-enforced human interaction firewall

### 4.1 Five forbidden human asks (hard protocol rejections)

`T047` (dialogue generator/validator), `T046` (protected controller), `T042`
(approval validator), and `T044` (analyzer/finalizer) mechanically block every
attempt to shift technical verification onto a human:

| Forbidden request to human (`H`) | Mechanical prevention & rejection rule | Diagnostic / response on violation |
|---|---|---|
| **1. Reading a diff (`membaca diff`)** | `assurance.propose`, `assurance.question`, `HUMAN_REQUIRED` prompts, and `POST_REVIEW` records carry business/capability/compatibility summaries and typed `Scalar` options—never unified text diffs or raw AST diff payloads for human inspection. Cryptographic `plan_hash` and `ast_diff_hash` remain internal controller integrity bindings (`T042`/`T046`). | Rejected at `T047`/`T046` payload validation (`WOLIO-ASSURANCE-003` / `WOLIO-ANALYZER-001`); zero human diff prompt emitted. |
| **2. Inspecting source code (`memeriksa source`)** | `Response.next_actions` and `diagnostic.repair.classes` are closed machine enums; `T073` LSP renames are mechanically validated (`S2-11`). Neither `T047` nor `T044` may emit `"review_source"`, `"inspect_code"`, or source snippets asking `H` to verify logic. | Rejected as protocol/bypass error (`WOLIO-ANALYZER-001`); technical defects route to `repair` or `verification_failure`. |
| **3. Choosing a code patch (`memilih patch`)** | `assurance.propose.options` accepts strictly `[{value: Scalar, consequence: string}]` where `Scalar` is `boolean | integer | string` validated against `Requirement.choices`. Code snippets (`{code: string}`) and AST operations are valid only in `plan` (`T041`), never in `assurance.propose` or `assurance.adopt`. | Schema rejection before staging (`WOLIO-ASSURANCE-003` / `WOLIO-SYNTAX-001`). Candidate patch selection belongs exclusively to MCTS + verifier (`T044`). |
| **4. Approving a failing test (`menyetujui test yang gagal`)** | `T046` exposes zero waiver/override record kind for `fail`, `unknown`, or `not_run` evidence children. Deleting required tests is unconditionally `REJECT` across all tiers (`APPROVAL_MATRIX_V1` §3). `T043` `apply`, `T044` `finalize`, and `T074`/`T216`/`T315` `G4` recompute `T032` required-set conjunction independently of approvals/dispositions. | `WOLIO-ANALYZER-001` / `WOLIO-SCOPE-001` on test deletion or waiver attempt; `G2`/`G3`/`G4` remain blocked (`S2-09`, `S3-15`). |
| **5. Judging whether code looks safe (`menilai apakah code terlihat aman`)** | Safety obligations (types, refinements, overflow, linear resources, `Secret<T>`, transactions, WASI, actors, database isolation, proofs) belong strictly to Planes 1–3 (`ADR-021`). Missing checkers, timeouts, or verification failures map to `repair`, `verification_failure`, `configuration_failure`, or `unsupported`—never `ask_owner`. | `T047` refuses `ask_owner` when no unresolved Plane-4 business decision ID exists; `T046` rejects unbound technical sign-offs (`WOLIO-ASSURANCE-002` / `WOLIO-SCOPE-001`). |

### 4.2 Seven exclusively permitted human asks (Plane-4 authority surface)

A human (`H`, or an authenticated delegate within an active `T046` delegation)
may be prompted **only** for the following seven business and operational
categories, each mapped to existing closed schema-1 / profile-4 structures:

| Permitted human decision category | Concrete examples (banking/fintech & industrial workloads) | Wire / controller binding (`T046` / `T047` / `T042`) |
|---|---|---|
| **1. `policy`** | Allowed currencies, minor-unit scale (`0..=6`), `RoundingMode`, FX rate authority, per-tx/daily limits, deduplication retention window `H` and post-expiry rule, PII-deletion vs audit-retention priority, reconciliation SLA. | `assurance.propose` / `assurance.question` -> `T046` `assurance.adopt` updating protected `wolio.project-policy` (`decisions` / `requirements`). |
| **2. `business intent`** | High-level product objective, expected domain roots (`policy.roots`), authoritative business facts (`policy.facts`), and explicit retirement of an obsolete requirement with reason and predecessor lineage. | Protected policy revision adoption (`T046`) with `predecessor`, `origin`, and `authority_event: Ref`. |
| **3. `jurisdiction`** | Tenant boundary, regulatory jurisdiction, timezone for daily limit windows, or explicit tenant-neutral scope (`Scope.tenant: null` strictly when authorized as tenant-neutral, never wildcard over all tenants). | `Scope = {project, root, tenant, claim}` + provenance-bound jurisdiction `facts`/`decisions` validated by `T035`/`T036`/`T046`. |
| **4. `risk appetite`** | Fail-closed rejection vs bounded retry, `Serializable` contention vs conflict-abort appetite, RPO/RTO recovery targets, delegated default permissions, and business decision validity/expiry durations. | Explicit `decisions` and bounded `delegations` (`valid_from`, `valid_until`, `revocation_handle`, `epoch`) in `T046`. |
| **5. `supported capability`** | Expanding `wolio.toml` Macro-Capability Envelopes: new outbound network domains (`[capabilities.network]`), filesystem roots (`[capabilities.filesystem]`), pinned WASI components (`[capabilities.wasi]`), CPU/memory/fuel/actor/mailbox quotas (`[capabilities.resources]`), or breaking exported `pub` contract compatibility. | `APPROVAL_MATRIX_V1` `HUMAN_REQUIRED` Triggers A, B, C -> business-consequence prompt (`T047`) -> `T046` Ed25519 `wolio.mutation-approval.v4` (single-use, `<= 24h`) -> `T042` check. |
| **6. `approval atau deployment authority`** | (a) `HUMAN_REQUIRED` capability/schema/quota mutation grant (`G2`), (b) `POST_REVIEW` public-addition/reorganization distribution, exposure, compatibility, and cost disposition (`pending -> accepted | rejected` for `G4`), (c) delegation/revocation events, and (d) external operator/environment production deployment (`G5`). | Separate protected record kinds in `T046` (`wolio.mutation-approval.v4`, review-disposition ledger, epoch revocation) plus external operator `G5` controller (`RELEASE_CRITERIA`). |
| **7. `keputusan atas ambiguity bisnis`** | Selecting one typed `Scalar` value when business brief prose is under-specified (`decision_unresolved`), resolving `default_conflict` across composed third-party contracts, or superseding a prior business decision via CAS. | `T047` bounded-option question -> `T046` authenticated `assurance.adopt` with explicit `predecessor` supersession (`S2-06`, `S2-08`). |

### 4.3 Deterministic `Response.class` routing table (`T047`)

`ASSURANCE_PROTOCOL_V4` defines eight closed `Response.class` values. `T047`
selects the class deterministically from `T035`/`T036`/`T032`/`T046` outputs so
technical failures never leak into `ask_owner`:

| Observed machine state | Mandatory `Response.class` | `question_ref` | Next machine action |
|---|---|---|---|
| All required applicable obligations, capabilities, and active epoch checks satisfied for requested stage | `continue` | `null` | Proceed to next lifecycle step (`plan`, `apply`, `finalize`) and emit residual limitations. |
| Applicable business `decision_id` is `unresolved` (or `HUMAN_REQUIRED` / `POST_REVIEW` business consent needed) and no active `T046` delegation applies | `ask_owner` | Non-null `Ref` | Present deduplicated bounded `Scalar` options and business consequences; wait for `T046` authenticated event. |
| Applicable requirement has `delegated_candidate` surviving composition and covered by exact active `T046` delegation | `safe_default` | `null` | Bind `selection: "defaulted"`, `default_ref`, and delegation `authority_event` without re-prompting `H`. |
| Syntax, type, refinement, effect/error/dependency, lint, analyzer (`001`/`002`/`004`/`006`), test, fuzz counterexample, or regression failure inside repairable code scope within MCTS budget | `repair` | `null` | Roll back failed MCTS branch; feed `root_cause` tree and shrunk counterexample to next candidate branch (`T044`). |
| MCTS exploration/quota budget exhausted, proven `WOLIO-ASSURANCE-002` conflict/denial, `rollback_failed`/`commit_unknown`, or non-repairable oracle refutation | `verification_failure` | `null` | Block `G2`/`G3`; report exact `root_cause` tree, failing/unknown children, and residual uncertainty; zero code review prompt. |
| Higher-version construct (`WOLIO-FEATURE-001`), unsupported target/lowering, deferred `X9-01`–`X9-06` feature, unnegotiated protocol feature, or unavailable optional `M07-F` formal method/verifier | `unsupported` | `null` | Reject explicitly without meaning-changing fallback, feature downgrade, or business-question disguise. |
| Missing/malformed manifest, descriptor, schema, unpinned sandbox image, missing mandatory quota, missing host namespace/Docker/anchor (`WOLIO-ASSURANCE-003` / exit `2`) | `configuration_failure` | `null` | Abort before effect; mark dependent children `not_run`/`blocked`; report exact missing prerequisite. |
| Unexpected compiler/verifier/controller invariant breach or panic (CLI exit `3`) | `internal_failure` | `null` | Fail closed; preserve workspace and journal; emit redacted internal diagnostic receipt. |

---

## 5. Mutation schema, Approval Matrix, and Context Spine enforcement

### 5.1 Mutation schema integrity (`MUTATION_SCHEMA_V1` & `wolio.mutation.v4`)

1. **Structured AST & server-parsed canonical code only (`T041`, `T211`, `T313`):**
   Every plan supplies 1..256 typed operations (`V1`: `create_declaration`,
   `replace_implementation`, `replace_contract`, `rename_symbol`, `move_symbol`,
   `add_test`, `delete_symbol`; `V2` adds `create_module`, `delete_module`,
   `add_import`, `remove_import`; `V3` adds `resource`, `modifies`/`old`/`transaction`,
   `wit`, `actor`/`supervise`, `property` with `TestEnv`) up to AST depth 128.
   Bodies may use typed JSON AST nodes or `{code: string}` parsed server-side by
   `wolio-parser` into verified AST diffs before staging. Raw line diffs, regex
   substitutions, JSON patches, byte offsets, and out-of-scope edits fail
   immediately (`WOLIO-SYNTAX-001` / `WOLIO-SCOPE-001`).
2. **Post-prune `assurance_binding` (`ASSURANCE_PROTOCOL_V4`):** Under profile 4,
   `wolio.mutation.v4` binds `{policy_ref, contract_set_digest, required_set_digest,
   input_digest, authority_epoch}` computed *after* deterministic Mechanical
   Auto-Prune (`WOLIO-ANALYZER-003` `info`). Any drift in `base_snapshot`,
   `input_digest`, or `authority_epoch` aborts `apply`/`finalize` with
   `WOLIO-STALE-001`.
3. **Unaddressable protected authority & oracle inputs:** Source and manifest
   mutations cannot address, edit, shadow, or delete protected `T046` policy
   anchors, independent oracles, assurance descriptors, review ledgers, or test
   harnesses (`WOLIO-SCOPE-001` / `WOLIO-ANALYZER-001`). Removing a `sym_`
   declaration, `test`, or `[assurance]` manifest pointer leaves the anchored
   `req_`/`root_`/`obl_` required-set entry unresolved (`T036`, `A10-02`, `S2-03`).

### 5.2 Approval Matrix business-consequence projection (`APPROVAL_MATRIX_V1`)

1. **Immutable tier hierarchy (`T042`):** `HUMAN_REQUIRED > POST_REVIEW > AUTO`
   is computed deterministically by the service over the post-prune AST diff and
   reverse-reachable `T033` impact closure. Agents cannot supply or lower a tier.
2. **Three and only three `HUMAN_REQUIRED` source-mutation triggers:**
   - **Trigger A (External capability escalation):** New network hosts/domains/ports,
     filesystem roots outside sandbox, or new WASI component/host privileges.
   - **Trigger B (Breaking public API contract change):** Deleting/un-exporting
     `pub` symbols, changing `pub` arity/nominal/refinement types, removing `pub enum`
     variants, weakening `pub` refinements/`ensures`, or `unknown` non-identical
     clause edits on exported operations.
   - **Trigger C (Resource/computational quota breach):** Increasing `timeout_ms`,
     `max_memory_mb`, disk, fuel, `max_actors`, or `max_mailbox_depth` ceilings.
3. **Cryptographic binding with business-only presentation (`T046`/`T047`):**
   Every `wolio.mutation-approval.v4` token signs canonical JSON binding exact
   `plan_hash`, `diff_hash`, `base_snapshot`, capability/schema/quota delta,
   `Scope`, `input_digest`, `policy_ref`, `authority_epoch`, Ed25519 issuer/role/key,
   `issued_at`/`expires_at` (`<= 24h` UTC, distinct from long-lived business
   decision lifetimes), `nonce`, and `revocation_handle` for single-transaction
   use. While hashes prevent candidate swapping, the prompt rendered to `H`
   presents **only** the structured capability, compatibility, quota, risk, and
   cost delta—never source code or AST diffs.
4. **Business-only `POST_REVIEW` (`T044`/`T046`):** Non-breaking additive `pub`
   exports and `[architecture]`-compliant module reorganizations allow local
   `apply`/`finalize` while recording a protected `pending` review entry. Owner
   `accepted`/`rejected` disposition evaluates public exposure, compatibility
   commitment, distribution, and maintenance cost only. `pending` or `rejected`
   blocks `G4` release packaging (`T074`/`T216`/`T315`); `accepted` never clears
   a failed/unknown/not_run technical check; `rejected` requires a fresh
   current-snapshot repair/revert plan without overwriting concurrent user edits.

### 5.3 Context Spine technical boundary (`LOCAL_PROTOCOL_V1` §3, `MUTATION_SCHEMA_V1` §7)

1. **Deterministic technical projection (`schema_version: 2`):** Published
   atomically via CAS journal at `.wolio/context-spine.json` plus
   `.wolio/context/modules/m-<sha256>.json` (with no fixed token budget and
   `generated_at` excluded from semantic/detail/generation hashes; see open
   documentation example conflict `C46-01` in
   [PREP-0046-agent-protocol-conflicts.md](../../../.execution/blockers/PREP-0046-agent-protocol-conflicts.md)).
2. **Strict non-authority rule:** The Context Spine is rebuildable compiler
   navigation output excluded from `project_snapshot`. It is **never**:
   - a business brief, policy store, or `fact`/`decision`/`assumption` authority,
   - proof that any listed operation, contract, test, or property executed or passed, or
   - an agent-editable file (tampered/malformed consumed spines fail `WOLIO-SPINE-001`;
     valid spines from an older snapshot fail `WOLIO-STALE-001`).

---

## 6. Source & proof-attempt generation and counterexample MCTS repair loop

### 6.1 Dual-agent source synthesis and untrusted proof-attempt handoff

1. **Generator (`A`) vs Independent Critic (`C`):** `A` synthesizes `implementation`
   bodies and private helpers satisfying nominal refinement boundaries and
   explicit `effects`/`errors`/`dependencies`. `C` independently synthesizes
   adversarial `test`, optional `requires`/`ensures`, and V3 `property` specs
   from protected policy/schema/intent (`T032`, `T312`). Candidate-copied
   expectations or shared-prompt self-certification fail `S2-02` provenance checks.
2. **Compiler-derived `SPO`s and optional `M07-F` proof attempts (`ADR-018`, `ADR-019`):**
   General Wolio code requires zero manual loop invariants because V2 iteration
   uses finite-by-construction `Stream` combinators (`T206`). From the normalized
   graph, `T036` and optional `T075` derive protected `obl_` nodes and `SPO`
   (`wolio.spo.v1`) records. When an obligation requires formal discharge
   (`A05`–`A09`), `A` may generate an untrusted candidate proof attempt
   (certificate, proof term, replayable solver trace, finite model specification,
   or lowering witness):
   - **Never self-certified:** Neither `A`, `C`, `wolio-agent`, nor `wolio-compiler`
     can mark a proof attempt `proven`, encode it as `static`/`review` `pass`, or
     inject unallocated keys into closed schema-2/profile-4 objects (`S3-13`).
   - **Independent verification or explicit `unsupported`:** Once Session 9
     formal wire schemas and optional `M07-F` (`T075`–`T079`) with pinned tools
     are active, candidate artifacts pass as untrusted data to `T075` admission
     and `T076` isolated-process replay (`T025`), returning immutable receipts
     via `crates/wolio-diagnostics` DTOs to `T032`. Whenever `M07-F`, Session 9
     wire schemas, or pinned kernels are absent, required formal children stay
     `not_run` / `unknown` and `T047` returns `Response.class = "unsupported"`.

### 6.2 Counterexample- and `root_cause`-driven MCTS repair (`T044`)

1. **Isolated branch staging under parent quotas:** Candidate repairs stage in
   `.wolio/staging/<branch_id>` under `T025` host admission. All branches share
   the parent invocation's positive CPU/wall/memory/disk/process quotas and
   `max_exploration_nodes` ceiling (default 16; see benchmark-harness wording
   alignment conflict `C46-02` in
   [PREP-0046-agent-protocol-conflicts.md](../../../.execution/blockers/PREP-0046-agent-protocol-conflicts.md)).
2. **Structured counterexample & root-cause feedback:** Failed branches receive:
   - Deterministically shrunk counterexamples (`WOLIO-VERIFY-002` in `M03` `T032`;
     `WOLIO-FUZZ-001` with SplitMix64 seed `0x574F4C494F33` and value-tree
     shrinking in `M15` `T312`; `Secret<T>` values redacted as `"<REDACTED:Secret>"`),
   - Formal counterexample/lasso traces (`disproven`) distinguished from corrupt/
     non-replayable proof certificates (`unknown`, certificate-validation failure)
     when `M07-F` `T076`–`T079` is active, and
   - `DIAGNOSTIC_SPEC` §8 `root_cause` payloads (`kind`, `certainty`, `origin`,
     `obligation`, shortest cross-module `path`, `related`, redacted `expected`/
     `observed`, `hints` constrained to legal `repair.classes`, `evidence_ids`).
3. **Anti-workaround ratchets during repair:** Every repair branch must pass:
   - `WOLIO-ANALYZER-001` (no suppression, `unsafe`, vacuous `predicate`/`property`,
     or policy/oracle tamper),
   - `WOLIO-ANALYZER-002` (no swallowed `Result::Err(_)` returning constant `Ok`),
   - `WOLIO-ANALYZER-004` (no raw or constant-folded forbidden business literals),
   - `WOLIO-ANALYZER-005` (`warning` on duplicate arms / test-literal mirroring,
     paired with independent boundary/property fuzzing to catch overfitting),
   - `WOLIO-ANALYZER-006` (no `with_mock` or hand-authored mock adapter tables in V3),
   - `WOLIO-LINT-001`..`006` (no unresolved unused bindings, dead code, tautological
     `ensures true`, naked business literals, missing public `intent`, or discarded
     non-`Unit` values), and
   - **Global Regression Gate (`T032`/`T044`):** full reverse transitive closure
     over both old and new semantic graphs (including removed edges).
4. **Transactional rollback & fail-closed exhaustion:** Any branch failure or
   cleanup error (`fail`) / ambiguous cleanup (`unknown`) rolls back staged
   source, staged Context Spine, and candidate evidence atomically. Valid `T046`
   business decisions are reused across branches without re-prompting `H`. If
   `max_exploration_nodes` or `T025` quotas exhaust, `wolio-agent` stops cleanly
   with `Response.class = "verification_failure"`, full `root_cause` diagnostics,
   and residual uncertainty—never requesting human code inspection.

---

## 7. Mandatory residual uncertainty and explicit unsupported rejection

1. **Residual uncertainty report (`T047`, `T044`, `T032`):** Every `assurance.assess`,
   `verify`, and `finalize` output surfaces structured business-level limitations:
   - **Method bounds:** `A04` `tested` covers sampled/shrunk inputs only; `A05`/`A06`
     `model_checked` covers declared finite bounds/abstraction/fairness only;
     `A07`–`A09` `proven` is conditional on formal premise closure and declared
     VC/kernel/ABI/hardware TCB (`ASSURANCE_MODEL` §§2–6).
   - **External & financial bounds (`ADR-021`):** Any financial claim across
     `saldo ledger`, bounded idempotency, `payment success`, `rollback external effect`,
     `currency policy`, or `reconciliation` names all six bound pillars or explicitly
     reports which missing pillar holds the gate `unknown`/`not_run`/`blocked`;
     `commit_unknown` and `rollback_failed` remain visible until reconciled.
   - **Gate non-equivalence:** `G2`/`G3` source/claim finalization never implies
     `G4` release distribution (gated on `POST_REVIEW` `accepted` + packaging checks)
     or `G5` production deployment (external operator/environment authority).
2. **Explicit `unsupported` rejection (`T040`, `T047`, `T035`, `T036`):**
   Unsupported language versions, unnegotiated schemas/features, unsupported
   compilation targets (kernel, driver, bare-metal, native OS FFI, CPU/GPU
   tensors), deferred `EXTENSION_BOUNDARIES` `X9-01`–`X9-06` workloads, missing
   host/OCI/WASI/formal toolchains, and unallocated vendor payment/chain adapters
   are rejected fail-closed with exact reason codes and reopen/prerequisite
   boundaries—never hidden behind degraded fallbacks or fake human questions.

---

## 8. Session 8 expected acceptance fixture designs (`S8-01`–`S8-14`)

These `S8` entries are expected conformance and adversarial fixture designs
mapped to existing task owners (`ACCEPTANCE_MATRIX.md`), not executed runs:

| ID | Scenario | Required mechanical outcome | Primary owner |
|---|---|---|---|
| `S8-01` | Brief ingestion without domain guessing | `Hello World` and generic pure modules trigger zero financial/auth questions (`LINT-005` public intent still enforced); domain brief maps only declared/reachable roots | `T036`, `T047` (`A10-01`) |
| `S8-02` | Missing requirement & deleted-symbol discovery | Deleting an operation, test, or `[assurance]` manifest pointer leaves anchored `req_`/`root_`/`obl_` in required set as `WOLIO-ASSURANCE-001` and blocks `G3` | `T036`, `T032`, `T044` (`A10-02`, `S2-03`) |
| `S8-03` | Bounded typed-option question & consequence projection | Unresolved business choice outside delegation emits deduplicated `ask_owner` with finite typed `Scalar` options, consequences, `Origin`, and `Scope`; valid answer reused across repairs | `T047`, `T046` (`A10-06`, `S2-06`) |
| `S8-04` | Five-way epistemic separation | `closed: false` fact -> `applicability_undetermined`; `unsafe_to_default` / `explicit_required` -> forbids default; competing defaults -> `WOLIO-ASSURANCE-002` `default_conflict`; active delegation -> `safe_default`; undischarged `SPO` assumption -> conditional/`unknown` | `T035`, `T036`, `T046`, `T075` (`A10-04`/`05`) |
| `S8-05` | Forbidden diff/source/patch prompt firewall | Proposal or remediation attempting to send `{code: string}`, unified diffs, AST hunks, or `"inspect_source"` to `H` is rejected before prompt emission | `T047`, `T046`, `T041` |
| `S8-06` | Forbidden failing-test waiver & test deletion | Deleting a required test fails at every tier; `HUMAN_REQUIRED` approval + `POST_REVIEW` `accepted` cannot allow `apply`/`finalize`/`G4` when any required test/check is `fail`/`unknown`/`not_run` | `T042`, `T043`, `T044`, `T046` (`S2-09`, `S3-15`) |
| `S8-07` | Forbidden `"does code look safe?"` technical escalation | Missing verifier/Docker/sandbox, type/refinement failure, or solver timeout emits `repair` / `verification_failure` / `configuration_failure` / `unsupported`, never `ask_owner` | `T047`, `T046` (`S2-08`) |
| `S8-08` | Permitted 7-category business & capability authority | Policy/intent/jurisdiction/risk adoption (`T046`), `HUMAN_REQUIRED` capability/public-schema/quota approval (`T042` single-use `<=24h` Ed25519), and `POST_REVIEW` business disposition (`G4`) bind exact hashes/epochs while presenting business consequences only | `T046`, `T042`, `T047`, `T044` (`A10-07`) |
| `S8-09` | Structured plan, Auto-Prune & raw-patch rejection | Raw line/regex/byte-offset patches rejected; unused imports/deps deterministically auto-pruned (`ANALYZER-003` `info`) before `plan_hash`, `ast_diff_hash`, tier, and `assurance_binding` computation | `T041`, `T044` (`T211`, `T313`) |
| `S8-10` | Context Spine technical-only & integrity gate | Tampered/malformed Spine fails `WOLIO-SPINE-001`; older snapshot fails `WOLIO-STALE-001`; Spine presence never counts as policy authority or executed test/proof evidence | `T040`, `T043`, `T044` |
| `S8-11` | Untrusted proof attempt non-self-certification | Generator/compiler proof attempt cannot self-certify or map to `static`/`review` `pass`; requires `T075` admission + `T076` isolated replay (once S9 wire schema & kernel exist) or yields `not_run`/`unknown` + `unsupported` | `T047`, `T032`, `T075`, `T076` (`S3-02`/`08`/`13`) |
| `S8-12` | Counterexample & `root_cause` MCTS repair loop | Hardcoded/swallowed-error branch caught by `VERIFY-002`/`FUZZ-001`/`ANALYZER-002`/`004` or downstream regression; failed branch rolls back source/Spine/evidence cleanly; valid repaired branch passes global closure; budget exhaustion stops fail-closed without code review | `T044`, `T032`, `T312`, `T025` |
| `S8-13` | Mandatory residual uncertainty & anti-overclaim wording | Finalized and blocked responses both report sampling/model/TCB/stage/6-pillar/gate-separation limitations; unqualified `"verified"`/`"certified"` claims rejected (`S3-14`) | `T047`, `T044`, `T032` |
| `S8-14` | Explicit `unsupported` capability/target rejection | Requesting GPU/tensor/bare-metal/native-C-FFI, `X9-01`–`X9-06` deferred features, unnegotiated profile-4 downgrade, or unallocated vendor payment adapter fails closed with `unsupported`/`configuration_failure` and zero meaning-changing fallback | `T040`, `T047`, `T035`, `T036`, `T050`–`T053` (`A10-10`/`15`, `A11-09`) |

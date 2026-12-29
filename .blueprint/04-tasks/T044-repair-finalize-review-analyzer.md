.blueprint/04-tasks/T044-repair-finalize-review-analyzer.md
# T044: Implement MCTS state rollback repair, Context Spine generator, `finalize`, review disposition and anti-workaround analyzer

| Field | Value |
|---|---|
| Milestone | `M04` |
| Priority | `P0` |
| Depends on | T043, T047 |
| Blocks | T060, T070 |
| Acceptance families | AGENT (repair, finalize, review, spine, auto-prune); ANALYZER; completes M04 |
| Bounded areas | agent (`crates/wolio-agent`), `crates/wolio-semantic` (analyzer submodule), verification (`crates/wolio-verify`) |
| Execution status | `.execution/task-status.md` (sole source) |
| Report | `.execution/reports/T044.md` |

## Objective
Enforce V1 anti-workaround analyzer rules (`WOLIO-ANALYZER-001`..`005`),
integrate hyper-strict linter rules (`WOLIO-LINT-001`..`006`), implement the
deterministic Mechanical Auto-Prune pass (auto-cleaning bloat without failing plans),
generate the schema-versioned Context Spine root and per-module details (no fixed token budget),
implement `finalize` evidence binding, manage the `POST_REVIEW` owner
disposition lifecycle, and implement MCTS search-tree exploration with
transactional state rollback (replacing the legacy 3-attempt linear abort),
completing M04.

## Authority
- Normative: [LOCAL_PROTOCOL_V1.md](../02-specifications/protocol/LOCAL_PROTOCOL_V1.md), [MUTATION_SCHEMA_V1.md](../02-specifications/protocol/MUTATION_SCHEMA_V1.md), [APPROVAL_MATRIX_V1.md](../02-specifications/protocol/APPROVAL_MATRIX_V1.md), [DIAGNOSTIC_SPEC.md](../02-specifications/verification/DIAGNOSTIC_SPEC.md) (6-tier hierarchy, Tier 4 `ANTI_HACKING_ANALYZER`, Tier 5 `HYPER_STRICT_LINT`, and `WOLIO-LINT-001`..`006`), [EVIDENCE_MODEL.md](../02-specifications/verification/EVIDENCE_MODEL.md), [CORE_V1.md](../02-specifications/language/CORE_V1.md) (Zero-Unsafe Invariant)
- Taxonomy: [AI_BUG_TAXONOMY.md](../06-project-management/AI_BUG_TAXONOMY.md) (`W01`–`W16`)
- Decision: [ADR-007](../01-architecture/decisions/ADR-007-deterministic-identity-and-gated-automation.md), [ADR-008](../01-architecture/decisions/ADR-008-multi-version-anti-workaround-roadmap.md), [ADR-010](../01-architecture/decisions/ADR-010-vibe-native-zero-inspection-architecture.md)
- Acceptance: [ACCEPTANCE_MATRIX.md](../05-quality/ACCEPTANCE_MATRIX.md) `AGENT` and `ANALYZER`, M04 row of [DELIVERY_PLAN.md](../06-project-management/DELIVERY_PLAN.md), [DEFINITION_OF_DONE.md](../05-quality/DEFINITION_OF_DONE.md)

## Self-contained implementation context
- **Enforceable V1 Analyzer Rules (`crates/wolio-semantic` analyzer submodule, run after `T031` static checks pass):**
  1. `WOLIO-ANALYZER-001` (`error`): Rejects any mutation request or directive attempting diagnostic suppression, rule disabling, or verification bypass. Also rejects any attempt to introduce `unsafe` blocks, raw pointer syntax, manual memory management constructs, or in-source suppression directives (`#[allow(...)]`, `// nolint`, or equivalent) per the Zero-Unsafe Invariant (CORE_V1). Repair `classes` never include `"suppress"` or `"ignore"`.
  2. `WOLIO-ANALYZER-002` (`error`): Inside an `implementation` of an operation returning `Result<T, E>`, rejects a `match` over a callee `Result` whose `Result::Err(_)` arm ignores/discards its bound error payload and returns a constant/literal `Result::Ok(...)` (swallowed error substitution).
  3. `WOLIO-ANALYZER-003` (`auto-prune` / compiler pass): Detects declared bloat where an operation declares a symbol in `dependencies [...]` that is never called in its `implementation`, or declares an unused import. Instead of rejecting the plan, the compiler executes the **Mechanical Auto-Prune Pass**, rewriting the AST to remove the unused entities, logging them under `auto_pruned: [...]` as informational notices.
  4. `WOLIO-ANALYZER-004` (`error`): Rejects any literal **or constant-folded pure expression** (e.g., `99 + 1` evaluating to `100`, or `-100`) in a production `implementation` AST matching `wolio.toml` `[analysis]` `forbidden_int_literals` or `forbidden_string_literals`. Tests, contract predicates, and `intent` strings are excluded.
  5. `WOLIO-ANALYZER-005` (`warning`): Emitted once per construct when (a) a `match` has normalized arm bodies that are structurally identical after bound-variable alpha-renaming, OR (b) a production `if`/`match` condition compares a parameter against an exact non-boundary literal (`!= -1, 0, 1`) that appears as a test argument in a `test` block for that operation (test-literal mirroring). Warnings do not fail `verify` or raise approval tier.
- **Hyper-Strict Linter Integration (`DIAGNOSTIC_SPEC` Tier 5, `WOLIO-LINT-001`..`006`):**
  The following rules are enforced by the semantic analyzer with zero in-source suppression (any bypass attempt triggers `WOLIO-ANALYZER-001`):
  - `WOLIO-LINT-001`: Unused binding or parameter (unused imports are handled by Auto-Prune).
  - `WOLIO-LINT-002`: Dead code or redundant match arm (provably unreachable).
  - `WOLIO-LINT-003`: Tautological contract clause (`requires true`, `x == x`).
  - `WOLIO-LINT-004`: Naked magic literal in business logic (outside nominal constructors and `0`, `1`).
  - `WOLIO-LINT-005`: Missing `intent` clause on a public `operation`.
  - `WOLIO-LINT-006`: Non-`Unit` statement expression discard (also enforced as `WOLIO-TYPE-001` by T021).
- **Context Spine Generator (schema version 2):**
  Projects the shared semantic graph into `.wolio/context-spine.json` plus deterministic
  per-module detail files under `.wolio/context/modules/`. The root indexes module paths,
  snapshot/generation identity and detail hashes; details retain all generated facts with
  no fixed token budget. One complete generation is staged and published atomically;
  partial/mixed/tampered output is rejected and stale output is not current.
- **MCTS Search-Tree Exploration & State Rollback:**
  Explores candidate semantic mutations across an MCTS tree, staging branches in
  isolated scratch workspaces. When a candidate fails verification or breaks cross-module
  invariants, the runtime performs a clean, transactional state rollback to the nearest
  valid parent node, leaving zero dirty state in Git or workspace. Exploration is governed
  by a configurable node budget (`max_exploration_nodes`, default 16), returning structured
  semantic root-cause diagnostics upon budget exhaustion.

## Scope
In scope:
- Analyzer pass (`WOLIO-ANALYZER-001`..`005`) and Mechanical Auto-Prune pass integrated into `verify` and `agent` staging, including Zero-Unsafe Invariant enforcement (W16).
- Hyper-strict linter pass (`WOLIO-LINT-001`..`006`) integrated into `verify`, with zero in-source suppression.
- Context Spine schema-version 2 generation and query support via `inspect`, including deterministic safe paths, per-module detail hashes, generation identity, and atomic publication/recovery.
- `finalize` protocol method binding complete verification evidence to the published snapshot.
- Owner review disposition (`pending -> accepted` / `pending -> rejected`), self-review prohibition, local pending-review query output, and release/baseline gating on pending or rejected reviews.
- MCTS search-tree exploration and transactional state rollback on branch failure.

Out of scope (owner):
- V2 stream combinator analyzer checks (`T212`).

## Normative requirements
- `WOLIO-ANALYZER-001`, `002`, `004` are `error` diagnostics blocking `verify`, `apply`, and `finalize`; `WOLIO-ANALYZER-003` triggers deterministic Mechanical Auto-Pruning; `WOLIO-ANALYZER-005` is a `warning` diagnostic that does not fail `verify` or raise approval tier (DIAGNOSTIC_SPEC, APPROVAL_MATRIX_V1, ADR-010).
- Unresolved `WOLIO-LINT-001`..`006` are enforced blocking `verify`; safely auto-pruned
  imports/dependencies/private bindings produce informational evidence instead with zero in-source suppression (any bypass attempt triggers `WOLIO-ANALYZER-001`).
- Compiler exports the schema-versioned Context Spine root and complete per-module details after successful semantic analysis; no fixed size budget applies. Root/details share one snapshot and generation identity, and consumers reject unsupported, mixed, malformed, tampered, or stale generations (LOCAL_PROTOCOL_V1, MUTATION_SCHEMA_V1).
- `finalize` binds complete technical evidence to the published snapshot; any failed, missing, `not_run`, or required `unknown` obligation blocks `apply` and `finalize` without recording successful evidence (LOCAL_PROTOCOL_V1, APPROVAL_MATRIX_V1, EVIDENCE_MODEL).
- Evidence binding names obligation scope, enforcer, policy/oracle, toolchain,
  adapter and inputs; structurally checked IR/schema or an independent Critic is
  not universal correctness proof. Deployment authority remains outside `finalize`.
- `POST_REVIEW` records allow local build/test/finalize while `pending`, but block release artifacts and baseline acceptance until an owner records `accepted`. Agents cannot resolve their own review (`pending -> accepted` or `rejected`). `pending -> rejected` requires a fresh repair or revert plan against the current snapshot and never silently rolls back later work (LOCAL_PROTOCOL_V1, APPROVAL_MATRIX_V1).
- Repair executes via MCTS search-tree exploration and transactional state rollback; when candidate branches fail, state rolls back cleanly without leaving dirty files or git pollution; upon exploration budget exhaustion, a semantic root-cause diagnostic tree is emitted (LOCAL_PROTOCOL_V1, ADR-010).

## Acceptance criteria
Positive and boundary:
- [ ] Unconfigured literals pass; literals in tests, contract predicates, and `intent` are excluded from `WOLIO-ANALYZER-004`
- [ ] Structurally identical normalized `match` arms and test-literal mirroring emit one `WOLIO-ANALYZER-005` warning while allowing `verify`, `apply`, and `finalize` to succeed
- [ ] Unused dependencies and unused imports are automatically pruned by the Mechanical Auto-Prune pass without failing the plan, reporting `auto_pruned` diagnostics
- [ ] Compiler generates a schema-versioned root and per-module detail files containing types, public signatures, module graphs, and actor/WASI facts; repeated generation from the same inputs yields identical detail hashes and generation identity
- [ ] MCTS search tree stages candidate branches in isolated workspaces, rolls back cleanly on verification failure, and commits successfully when a valid branch is found
- [ ] `AUTO` and `POST_REVIEW` plans finalize when all required gates pass; pending reviews are visible in local queries and allow local builds
- [ ] Owner `accepted` disposition clears release/baseline gating for a `POST_REVIEW` record

Rejection and failure:
- [ ] Suppression/bypass requests fail with `WOLIO-ANALYZER-001`
- [ ] Attempts to introduce `unsafe`, raw pointers, or in-source suppression directives (`#[allow]`, `nolint`) fail with `WOLIO-ANALYZER-001` (W16)
- [ ] Swallowed `Result::Err` returning constant `Result::Ok` fails with `WOLIO-ANALYZER-002`
- [ ] Configured `forbidden_int_literals` / `forbidden_string_literals` (both raw literals, negative literals, and constant-folded pure expressions like `99 + 1`) fail with `WOLIO-ANALYZER-004` and block `apply`
- [ ] Dead code (`WOLIO-LINT-002`), tautological contracts (`WOLIO-LINT-003`), naked magic literals (`WOLIO-LINT-004`), missing `intent` (`WOLIO-LINT-005`), and non-`Unit` discard (`WOLIO-LINT-006`) all fail as `error` diagnostics blocking `verify`
- [ ] Agent self-review is rejected; `pending` or `rejected` review records block release eligibility and baseline acceptance
- [ ] `finalize` rejects stale evidence after any bound input changes and does not imply toolchain release or application deployment approval
- [ ] Rejected review disposition requires a new plan against the current snapshot rather than silent rollback
- [ ] Exhaustion of the MCTS exploration budget stops cleanly and reports a structured semantic root-cause diagnostic tree

## Completion:
- [ ] All M04 DELIVERY_PLAN and ACCEPTANCE_MATRIX (`AGENT` and `ANALYZER`) gates pass
- [ ] Common gates in EXECUTION_CONTRACTS pass; no unrelated changes
- [ ] Report written under the EXECUTION_CONTRACTS report contract

## Verification
```bash
cargo fmt --all -- --check
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace
```
Evidence: `.execution/reports/T044.md` with AGENT repair/finalize/review/spine/auto-prune and ANALYZER `001`–`005` fixtures.

## Dependencies and open items
- Depends on: T043, T047; blocks: T060, T070.
- Open: none.

Context Spine nominal identity includes the declaration sym_ ID and normalized
refinement. Distinct CustomerId/OrderId wrappers over the same base are valid;
only exact identity/provenance collisions trigger WOLIO-TYPE-002. Module orphan
checks apply to discovered Wolio source, with the manifest as authority (T020).
Auto-prune must preserve effects, faults, Result handling and public signatures.

## Session 4 verification contract

Implement DIAGNOSTIC_SPEC §§8–10 and EVIDENCE_MODEL global regression gates.
ANALYZER-002 root_cause contains callee/Err/Ok sites and typed recovery hints;
ANALYZER-005 contains matching test/production sites and suspected certainty.
Warnings alone remain nonblocking; independent counterexamples reject with the
version's fuzz code. Missing required oracle/evidence still blocks publication.
SPINE-001 is Tier 1 error for consumed index integrity; stale snapshot remains
STALE-001 and nominal identity collision remains TYPE-002. T020 owns MODULE-002.
Normalize before evidence/approval hashes; stage and rollback source, spine and
evidence atomically. Global closure includes removed edges and downstream tests.
Required fixtures: deterministic root-cause paths/redaction; safe prune idempotence;
unsafe binding retention (fault/effect/Result/resource); tampered vs stale spine;
local fix breaking another module rejected before publication; failed branch leaves
no candidate evidence current; warning-only valid case vs independent counterexample.

Authority: [DIAGNOSTIC_SPEC](../02-specifications/verification/DIAGNOSTIC_SPEC.md) and
[EVIDENCE_MODEL](../02-specifications/verification/EVIDENCE_MODEL.md).

## Revision 3.0 candidate integration

After T047 dialogue, consume T032 required coverage and T046 current protected review/authority state; do not reimplement evaluator/evidence/controller. MCTS branches share T025 parent quotas and cleanup and never publish stale branch evidence. Retain three HUMAN_REQUIRED triggers and warning-only ANALYZER-005; missing ledger enforcer or bypassed guard blocks its claim. POST_REVIEW pending permits eligible local finalize but blocks release.

Authority: [ADR-014](../01-architecture/decisions/ADR-014-assurance-workflow-and-roadmap-migration.md),
[CONTRACT_DESIGN](../02-specifications/CONTRACT_DESIGN.md),
[EVIDENCE_MODEL](../02-specifications/verification/EVIDENCE_MODEL.md),
[ASSURANCE_PROTOCOL_V4](../02-specifications/protocol/ASSURANCE_PROTOCOL_V4.md).
These are required fixture designs, not executed evidence; status remains solely
in `.execution/task-status.md`.

## Session 2 trust handoff and acceptance

Consume ADR-015/APPROVAL_MATRIX business-only POST_REVIEW disposition: owner
accepts distribution/compatibility/exposure/cost/operational consequences without
source/diff/AST/implementation review. Accepted clears only the disposition check;
failed/unknown/not_run technical evidence still blocks. Retain all existing local
pending and release gate timing, ledger history and self-disposition prohibition.
S2-09 consumes T046/T032 results; no new controller/evidence engine.

Authority: [ADR-015](../01-architecture/decisions/ADR-015-business-authority-and-machine-trust.md),
[ASSURANCE_PROTOCOL_V4](../02-specifications/protocol/ASSURANCE_PROTOCOL_V4.md),
[APPROVAL_MATRIX](../02-specifications/protocol/APPROVAL_MATRIX_V1.md),
[ACCEPTANCE_MATRIX](../05-quality/ACCEPTANCE_MATRIX.md) S2 designs, not executed checks.
No task ID, dependency, milestone or live status change.

## Revision 3.0 Session 8 counterexample MCTS repair, Spine boundary, residual uncertainty, and `C46-01`/`C46-02` pointers (`ADR-020` / `ADR-022`)

- **Prior boundary:** V1 anti-workaround analyzer (`WOLIO-ANALYZER-001`..`005`), hyper-strict linter (`WOLIO-LINT-001`..`006`), Mechanical Auto-Prune, Context Spine schema-2 generator and `SPINE-001` verification, MCTS rollback search (`max_exploration_nodes` default 16), business-only `POST_REVIEW` consumption, and `finalize` evidence binding.
- **New boundary:** Anchors Stages 5, 7, 8, and 9 of `AGENT_WORKFLOW_AND_BUSINESS_INTERACTION` §§2, 5–7 (`S8-02`–`S8-05`): runs deterministic Mechanical Auto-Prune (`ANALYZER-003` `info`) before `plan_hash`, `ast_diff_hash`, tier, and `assurance_binding` computation; generates Context Spine schema 2 (`.wolio/context-spine.json` + `.wolio/context/modules/m-<sha256>.json`, see open example conflict `C46-01`) strictly as technical compiler output excluded from `project_snapshot` and never accepted as policy/test/proof evidence; drives MCTS candidate repair in `.wolio/staging/<branch_id>` under `T025` parent-inclusive positive quotas and `max_exploration_nodes` (default 16, see open benchmark-budget alignment conflict `C46-02`) from shrunk counterexamples (`WOLIO-VERIFY-002`, V3 `WOLIO-FUZZ-001` with redacted `Secret<T>`, and optional `M07-F` refutations) plus `DIAGNOSTIC_SPEC` §8 `root_cause` trees while enforcing all analyzer/lint ratchets and the old+new reverse-closure Global Regression Gate; rolls back staged source, Spine, and candidate evidence atomically on failure or cleanup error/ambiguity (`fail`/`unknown`) while reusing valid `T046` business decisions; and halts fail-closed on budget exhaustion (`Response.class = "verification_failure"`) or succeeds on `finalize` with mandatory residual-uncertainty disclosure—never requesting human code, diff, patch, or failing-test review.
- **Owner:** `T044` (`crates/wolio-agent` MCTS repair/Context Spine/`finalize`/`POST_REVIEW` consumer, `crates/wolio-semantic` `analyzer` submodule, `crates/wolio-verify` analyzer/regression integration).
- **Excluded owner:** Does not evaluate `req_`/`obl_` required sets (`T036`), aggregate raw evidence (`T032`), mint/adopt protected authority or `POST_REVIEW` dispositions (`T046`), render business questions (`T047`), verify formal proofs (`T075`–`T079`), or extend V2/V3 analyzer rules (`T212`/`T309`).
- **Dependency:** Depends on `T043`, `T047`; blocks `T060`, `T070` (unchanged).
- **Diagnostic/response:** Owns `WOLIO-ANALYZER-001`..`005`, `WOLIO-LINT-001`..`006` integration, and `WOLIO-SPINE-001`; emits `Response.class = "repair"` within MCTS budget and `"verification_failure"` with full `root_cause` tree and residual uncertainty on exhaustion.
- **Evidence:** `auto_pruned` transformation logs, schema-2 Context Spine generation hashes, MCTS rollback/cleanup traces, and `G3` `finalize` receipts with explicit `limitations`.
- **Acceptance impact:** Adds `S8-02` (deleted-symbol required-set block at `finalize`), `S8-06` (`POST_REVIEW` `accepted` cannot override failing/unknown/not_run checks), `S8-08` (`POST_REVIEW` business-only gate consumption), `S8-09` (pre-hash Auto-Prune), `S8-10` (`SPINE-001` vs `STALE-001` & Spine non-authority), `S8-12` (counterexample/`root_cause` MCTS repair, atomic rollback, fail-closed exhaustion), and `S8-13` (mandatory residual uncertainty & anti-overclaim wording) to `AGENT` and `ANALYZER`.
- **Prerequisites:** Accepted revision-3.0 baseline, `T043`, `T047`, and `T025` host quota/cleanup controls.
- **Compatibility rule:** Preserves `ANALYZER-001`..`005`, `LINT-001`..`006`, Context Spine schema 2, and MCTS `max_exploration_nodes` default 16 while preserving `C46-01` and `C46-02` in `.execution/blockers/PREP-0046-agent-protocol-conflicts.md` for Session 10/11 coordinated alignment. Authority: [ADR-020](../01-architecture/decisions/ADR-020-task-amendment-and-session-reconciliation.md), [ADR-021](../01-architecture/decisions/ADR-021-industrial-runtime-financial-external-boundary.md), [ADR-022](../01-architecture/decisions/ADR-022-agent-protocol-and-business-only-interaction.md), [AGENT_WORKFLOW_AND_BUSINESS_INTERACTION](../02-specifications/protocol/AGENT_WORKFLOW_AND_BUSINESS_INTERACTION.md), [PREP-0046-agent-protocol-conflicts](../../.execution/blockers/PREP-0046-agent-protocol-conflicts.md).

`.blueprint/04-tasks/T312-property-fuzz-shrinking-verifier.md`
# T312: Implement `property` declarations and `wolio verify --fuzz` shrinking counterexamples (`WOLIO-FUZZ-001`)

| Field | Value |
|---|---|
| Milestone | `M15` |
| Priority | `P0` |
| Depends on | T320 (M14 completion) |
| Blocks | T313 |
| Acceptance families | V3-FUZZ (`property`, `wolio verify --fuzz`, and `WOLIO-FUZZ-001`) |
| Bounded areas | `crates/wolio-ast`, `crates/wolio-parser`, `crates/wolio-semantic` (submodules `resolver`, `graph`, `contracts`, `analyzer`), `crates/wolio-verify`, `crates/wolio-cli` |
| Execution status | `.execution/task-status.md` (sole source) |
| Report | `.execution/reports/T312.md` |

## Objective
Implement `property <name> for <op>(<params>) { where <pred>; <bool_expr> }`
declarations and the deterministic contract-driven property fuzzer and
value-tree shrinker (`wolio verify --fuzz`, fixed seed `0x574F4C494F33`,
`WOLIO-FUZZ-001`) so AI implementations that hardcode unit-test literals are
automatically defeated with minimal counterexamples (Taxonomy `W05`).

## Authority
- Normative: [CORE_V3.md](../02-specifications/language/CORE_V3.md) (Section 6: Contract-driven property fuzzing), [EVIDENCE_MODEL.md](../02-specifications/verification/EVIDENCE_MODEL.md), [AI_BUG_TAXONOMY.md](../06-project-management/AI_BUG_TAXONOMY.md) (`W05`)
- Implementation layout: [IMPLEMENTATION_SPECIFICATION_V3.md](../03-implementation/IMPLEMENTATION_SPECIFICATION_V3.md) (Section 3.6: Contract-driven property fuzzer and deterministic shrinker)
- Acceptance: [ACCEPTANCE_MATRIX.md](../05-quality/ACCEPTANCE_MATRIX.md) `V3-FUZZ`, M15 row of [DELIVERY_PLAN.md](../06-project-management/DELIVERY_PLAN.md), [DEFINITION_OF_DONE.md](../05-quality/DEFINITION_OF_DONE.md)

## Self-contained implementation context
- **Grammar and AST (`crates/wolio-ast`, `crates/wolio-parser`):**
  ```text
  property_decl = "property", ident, "for", name, "(", [ fields ], ")", [ "with", test_env ], "{", [ "where", expr, ";" ], { let_stmt }, expr, "}" ;
  ```
  ```rust
  pub struct PropertyDecl {
      pub span: Span,
      pub name: Spanned<String>,
      pub target_op: Spanned<String>,
      pub params: Vec<FieldDecl>,
      pub where_clause: Option<Box<Expr>>,
      pub lets: Vec<LetStmt>,
      pub body: Box<Expr>,
  }
  ```
- **Identity, resolution, and static rules (`crates/wolio-semantic::resolver`, `crates/wolio-semantic::graph`, `crates/wolio-semantic::contracts`, `crates/wolio-semantic::analyzer`):**
  - `property` declarations receive deterministic `sym_` IDs with `kind = "property"` under hash domain `"wolio.symbol.v1"`.
  - `target_op` must resolve to a visible `operation`, and `params` must match `target_op`'s parameter count and types (`WOLIO-TYPE-001`).
  - `where_clause` (if present) must be a pure `Bool` expression (same purity rules as `requires`: no `operation` calls, `WOLIO-CONTRACT-001`).
  - `body` must have type `Bool`, must call `target_op`, and if `target_op` has non-console effects (`Clock`, `Fs`, `Net`, `Db`), the declaration must select a registered schema or sandbox environment (`WOLIO-EFFECT-002`).
  - Analyzer check (`WOLIO-ANALYZER-001`): rejects any `property` whose `where` clause is literal/constant `false`, whose `body` is literal/constant `true`, or whose `body` ignores any declared parameter.
- **Deterministic Generator & Value-Tree Shrinker (`crates/wolio-verify`):**
  - Default seed: `0x574F4C494F33_u64` (`"WOLIO3"`), combined with the first 8 bytes of `target_op`'s `sym_` hash via SplitMix64.
  - Default sample count: `256` valid inputs per `property` (and per `operation` with `requires`/`ensures` when `wolio verify --fuzz` runs).
  - **Phase 1 (Boundary extraction):** Extracts comparison constants `C` from `requires` and `where` ASTs (`x >= C`, `x <= C`, `x == C`, `List::len(xs) <= C`) and tests combinations of `{C - 1, C, C + 1, 0, 1, -1, i64::MIN, i64::MAX}`.
  - **Phase 2 (PRNG synthesis):** Generates `Int`, `UInt`, `Decimal`, `Bool`, `String`, `Bytes`, nominal wrappers, records, enums, `List<T>`, and `Map<K, V>` values satisfying parameter refinements and both `target_op`'s `requires` and the `property`'s `where` clause. Bound candidate generation to 4096 attempts. If required samples cannot be obtained, report unknown and block the evidence gate; complete enumeration of a smaller finite domain is permitted and recorded. Sampling failure does not prove unsatisfiability.
  - **Phase 3 (Deterministic shrinking on failure):** If any generated input violates `target_op`'s `ensures` (`WOLIO-CONTRACT-003`), causes the `property` body to return `false`, or triggers an arithmetic fault (`WOLIO-RUNTIME-001` / `WOLIO-CONTRACT-004`), the shrinker binary-searches integers/decimals toward `0` (or the lower `where`/`requires` bound) and removes list/map/string elements while maintaining parameter refinements and `requires && where == true` to find the canonical minimal counterexample.
  - Emits `WOLIO-FUZZ-001` (`severity: "error"`, `category: "fuzz"`) with `violation: { "seed": "0x574F4C494F33", "property": ..., "target_operation": ..., "counterexample": { "<param>": "<value>", ... }, "shrunk_steps": k }` and records a `property_fuzz` obligation status (`pass` or `fail`) in the `verify` evidence output.

## Scope
In scope:
- Parsing, resolving, `sym_` hashing, type-checking, and analyzer validation of `property` declarations.
- Deterministic boundary + SplitMix64 PRNG input generator (`seed = 0x574F4C494F33`, 256 cases) and minimal counterexample shrinker in `wolio-verify`.
- `wolio verify --fuzz` CLI flag (and default activation in V3 `verify` profile) emitting `WOLIO-FUZZ-001` and `property_fuzz` evidence records.

Out of scope (owner):
- Agent Protocol v3 AST payloads for `property` and mandatory `--fuzz` gate in `wolio-agent` (T313).

## Normative requirements
- `wolio verify` in V3 synthesizes deterministic boundary and PRNG inputs (default 256 cases per operation/property using fixed seed `0x574F4C494F33`) satisfying `requires`/`where` and checks both `ensures` and the `property` body (CORE_V3, V3-TASKS).
- When a generated input violates `ensures` or the `property` body, `wolio-verify` shrinks the input deterministically to a minimal counterexample and emits `WOLIO-FUZZ-001` (EVIDENCE_MODEL, V3-TASKS).
- An AI implementation that hardcodes responses for the 2–3 unit `test` literal inputs (e.g., `if (x == 10) { 10 } else if (x == 20) { 10 } else { 999 }`) must be caught deterministically by `wolio verify --fuzz` with `WOLIO-FUZZ-001` (CORE_V3, AI_BUG_TAXONOMY `W05`).

## Acceptance criteria
Positive and boundary:
- [ ] Valid `property` declarations over pure and schema-bound or sandbox-isolated operations execute 256 deterministic generated inputs and record `method: "property_fuzz", status: "pass"`
- [ ] Re-running `wolio verify --fuzz` produces identical generated sequences and identical shrunk counterexamples across runs
- [ ] Boundary extractor automatically tests `requires`/`where` threshold edges (`lo`, `lo + 1`, `hi - 1`, `hi`)

Rejection and failure:
- [ ] A hardcoded/overfitted operation implementation that passes unit `test` blocks but fails on general inputs is caught by `wolio verify --fuzz` with `WOLIO-FUZZ-001` and a shrunk minimal counterexample (e.g., shrinking `x = 847291` down to `x = 11`)
- [ ] A vacuous `property` (`where false;` or `true` body or ignoring parameters) fails with `WOLIO-ANALYZER-001`
- [ ] Unsatisfiable `where` preconditions (`x > 10 && x < 5`) fail with `WOLIO-CONTRACT-001`

Completion:
- [ ] Common gates in EXECUTION_CONTRACTS pass; no unrelated changes
- [ ] Report written in `.execution/reports/T312.md`

## Verification
```bash
cargo fmt --all -- --check
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace
```
Evidence: `.execution/reports/T312.md` with `V3-FUZZ` hardcoded-branch defeat fixtures and shrinking counterexample transcripts.

## Dependencies and open items
- Depends on: T320; blocks: T313.
- Open: [PREP-0050 C50-01](../../.execution/blockers/PREP-0050-session12-adversarial-audit-conflicts.md)
  records the internal contradiction between Phase 2 line 55 (`4096` sampling
  attempts yielding `unknown` when required samples cannot be obtained; *"Sampling
  failure does not prove unsatisfiability"*) and Acceptance line 80 expecting
  static `WOLIO-CONTRACT-001` on `x > 10 && x < 5`. Stop implementation choices
  for non-literal unsatisfiable `where` preconditions until a coordinated V3
  amendment settles Option A vs Option B; neither line is silently altered here.


PropertyDecl also stores TestEnv (schema/sandbox or absent). The independent Critic
authors properties from schema/intent; record oracle provenance and input hashes.
Default V3 verify enables fuzzing; optional clauses execute only in that harness.
Shrinking reports a locally minimal counterexample under the documented shrink
order, not a proof of global minimality.

## Session 4 verification contract

Reuse T309 schema adapters/lifecycle and EVIDENCE_MODEL provenance. Record Critic
identity, policy/schema/oracle hashes, generated/rejected/valid case counts, seeds,
shrinking and replay references. Zero valid samples or missing independent oracle
cannot pass. Shrinking preserves schema/refinement validity for valid-input cases;
invalid-input cases remain explicitly tagged. FUZZ-001 preserves underlying cause
and links any ANALYZER-005 suspicion. Integration property runs still call real
services and record teardown; hermetic results cannot replace that evidence.

Authority: [DIAGNOSTIC_SPEC](../02-specifications/verification/DIAGNOSTIC_SPEC.md) and
[EVIDENCE_MODEL](../02-specifications/verification/EVIDENCE_MODEL.md).

Session 2 assurance boundary: the Critic is evidence for the declared property,
not a universal oracle; schema validity is not business correctness. A
property/oracle change creates a new input tuple and invalidates prior fuzz
evidence. Required production invariants need a production enforcer and cannot be
satisfied by fuzz-only samples.

## Revision 3.0 Session 9 `A04` `property_fuzz` envelope v3 ceiling, Signals 3/5 firewall, and `S9-03` anti-weakening (`ADR-020` / `ADR-023`)

- **Prior boundary:** V3 `property` declarations, deterministic SplitMix64 (`0x574F4C494F33`) boundary + PRNG generator (256 samples, 4,096 attempt budget), local value-tree counterexample shrinker (`WOLIO-FUZZ-001`), vacuous-property rejection (`WOLIO-ANALYZER-001`), and Critic/oracle provenance tracking.
- **New boundary:** Emits `method: { assurance_level: "A04", kind: "property_fuzz" }`, `artifact` (`kind: "test_artifact"`, `seed`, `coverage: { attempted, valid, rejected, completed }`, `counterexample_ref`, `cleanup_receipt_ref`), `policy_oracle_digest` (`critic_provenance_ref`, `independence_attestation_ref` verifying `C != A`), and mandatory `sampling_bound` `limitations` for `wolio.evidence-envelope` (`schema_version: 3`, `EVIDENCE_AND_RELEASE_ACCEPTANCE` §§2, 6, 7, `S9-02`, `S9-04`): enforces Signals 3 and 5 of the six-signal non-sufficiency firewall (`property_fuzz` and AI Critic agreement cap strictly at `status.assessment = "tested"`, **never** `"proven"` `S9-01`, **never** production runtime enforcement `A03`, and **never** concurrent database isolation `A10`); rejects candidate-derived expectations, shared-prompt self-Critics (`oracle_state: "non_independent_rejected"` -> `"unknown"`), and vacuous properties (`S9-03`); and marks `coverage.valid == 0` strictly `"unknown"` (`S9-07`).
- **Owner:** `T312` (`crates/wolio-ast`, `crates/wolio-parser`, `crates/wolio-semantic`, `crates/wolio-verify`, `crates/wolio-cli`) for V3 `property` verification, deterministic shrinking, and `A04` fuzz artifact production.
- **Excluded owner:** Does not own `T032` global envelope normalization/aggregation engine, `T309` Stage 1/2 sandbox adapters, `T313` Agent Protocol v3 `property` mutation ops, `T046` protected oracle adoption, or `M07-F` deductive/model proof (`T075`–`T079`).
- **Dependency:** Depends on `T320`; blocks `T313` (unchanged).
- **Diagnostic/response:** `WOLIO-FUZZ-001` (`Secret<T>`-redacted shrunk counterexample), `WOLIO-ANALYZER-001` (vacuous `where false` / constant `true` / ignored parameter), `WOLIO-CONTRACT-001`..`004`, `WOLIO-EFFECT-002`, and `WOLIO-ASSURANCE-001` (`oracle_missing`, `evidence_stale`).
- **Evidence:** `A04` `property_fuzz` `test_artifact` records (`seed`, `coverage`, shrunk `counterexample_ref`, `cleanup_receipt_ref`) and `critic_provenance_ref` independence bindings ingested by `T032`.
- **Acceptance impact:** Directly enforces `S9-01` (fuzz pass cannot promote to `proven`), `S9-03` (`weakened_oracle`: vacuous `property`, candidate-derived oracle, or non-independent self-Critic rejected/blocked), `S9-06` (`oracle_changed` / `execution_input_changed` invalidates prior fuzz envelopes), and `S9-07` (`valid == 0` stays `"unknown"` and blocks required gates) in `V3-FUZZ` (`S2-02`, `S3-01`/`05`).
- **Prerequisites:** Accepted revision-3.0 baseline, `T320`, `T025` host admission, and `T309` schema/sandbox adapters for effectful properties.
- **Compatibility rule:** Preserves deterministic seed `0x574F4C494F33`, `Secret<T>` counterexample redaction (`T306`), and both `evidence: 2` (`method: "property_fuzz"`) and `evidence: 3` serialization. Authority: [ADR-015](../01-architecture/decisions/ADR-015-business-authority-and-machine-trust.md), [ADR-016](../01-architecture/decisions/ADR-016-assurance-ladder-and-formal-claims.md), [ADR-020](../01-architecture/decisions/ADR-020-task-amendment-and-session-reconciliation.md), [ADR-023](../01-architecture/decisions/ADR-023-evidence-envelope-release-gates-and-industrial-acceptance.md), [EVIDENCE_AND_RELEASE_ACCEPTANCE](../02-specifications/verification/EVIDENCE_AND_RELEASE_ACCEPTANCE.md).

## Session 11 contract completeness and boundary summary (`ADR-020` / `ADR-025`)

- **Implementing owner:** `T312` (`crates/wolio-ast`, `crates/wolio-parser`, `crates/wolio-semantic::{resolver,graph,contracts,analyzer}`, `crates/wolio-verify`, `crates/wolio-cli`).
- **Excluded owner:** Stage 1/2 schema/sandbox infrastructure (`T309`), M03 scalar fuzzer & sole evidence aggregator (`T032`), Agent Protocol v3 mutations (`T313`), and formal deductive/model checking (`T077`/`T078`).
- **Semantic scope:** Critic-authored `property` declarations (`where` preconditions + optional `schema`/`sandbox` `TestEnv`), deterministic SplitMix64 (`0x574F4C494F33`, default 256 cases) V3 input generation, deterministic minimal counterexample shrinking (`Secret<T>` redacted), and `wolio.evidence-envelope` (`A04` `property_fuzz`) emission with independent Critic provenance (`C != A`).
- **Diagnostic/response:** Owns `WOLIO-FUZZ-001` (shrunk counterexample preserving underlying `WOLIO-CONTRACT-003`/`004`/`WOLIO-RUNTIME-001` cause); enforces `WOLIO-CONTRACT-001`, `WOLIO-ANALYZER-001` (vacuous/weakened property), `WOLIO-EFFECT-002`, and `WOLIO-ASSURANCE-001`.
- **Evidence:** Seeded PRNG/schema coverage counts (`valid > 0`), Critic provenance digests (`C != A`), redacted minimal shrunk counterexamples, and `V3-FUZZ` (`S9-01`/`03`/`07`) envelopes in `.execution/reports/T312.md`.
- **Positive acceptance:** Valid independent Critic properties generate `valid > 0` inputs satisfying refinements/`where`, pass deterministic seeded campaigns, and shrink counterexamples reproducibly to minimal failing inputs with redacted `Secret<T>`.
- **Negative acceptance:** Hardcoded/overfit implementations (`WOLIO-FUZZ-001`), vacuous/weakened properties (`WOLIO-ANALYZER-001`, `S9-03`), shared-prompt self-Critic (`S2-02`), zero valid inputs (`unknown`, `S9-07`), unsandboxed I/O (`WOLIO-EFFECT-002`), or promoting fuzz pass to `proven` (`S9-01`) fails or blocks.
- **Limitations:** Finite sampling falsification (`A04`) only—cannot certify all inputs, substitute for `A07`/`A08` deductive proof (`S3-01`), or replace `A10` database/ledger enforcement (`S3-11`).
- **External prerequisites:** Accepted Revision 3.0 baseline, `T320`, independent Critic provenance bindings, and `T309` Stage 1/2 sandboxes for effectful properties.
- **Dependency:** Depends on: `T320` (M14 completion); blocks: `T313`.
- **Authority & live status:** Retains all normative authorities cited above plus [ADR-025](../01-architecture/decisions/ADR-025-roadmap-task-contracts-and-revision-3-migration.md). Live status remains solely in `.execution/task-status.md` (not promoted to `READY` by this contract summary).

`.blueprint/04-tasks/T209-reusable-pure-predicates.md`
# T209: Implement reusable pure `predicate` declarations for nominal refinements, streams, and contracts

| Field | Value |
|---|---|
| Milestone | `M10` |
| Priority | `P0` |
| Depends on | T208 |
| Blocks | T210 |
| Acceptance families | V2-PRED |
| Bounded areas | `crates/wolio-semantic` (submodules `resolver`, `types`, `graph`, `contracts`), `crates/wolio-runtime` |
| Execution status | `.execution/task-status.md` (sole source) |
| Report | `.execution/reports/T209.md` |

## Objective
Implement reusable, guaranteed-pure, acyclic `predicate` declarations with
deterministic `sym_` identities (`kind = "predicate"`) and allow them to be
referenced directly inside V1 nominal refinement declarations (`type T = Base where Pred;`),
`Stream` combinators (`filter`, `any`, `all`), optional `requires`/`ensures` clauses,
and other `predicate` bodies while keeping `operation` calls forbidden in predicates
and refinements.

## Authority
- Normative: [CORE_V2.md](../02-specifications/language/CORE_V2.md) (Section 5: Pure `predicate` declarations), [CONTRACT_DESIGN.md](../02-specifications/CONTRACT_DESIGN.md), [SEMANTIC_MODEL.md](../02-specifications/SEMANTIC_MODEL.md), [EVIDENCE_MODEL.md](../02-specifications/verification/EVIDENCE_MODEL.md)
- Decision: [ADR-010](../01-architecture/decisions/ADR-010-vibe-native-zero-inspection-architecture.md)
- Implementation layout: [IMPLEMENTATION_SPECIFICATION_V2.md](../03-implementation/IMPLEMENTATION_SPECIFICATION_V2.md)
- Acceptance: [ACCEPTANCE_MATRIX.md](../05-quality/ACCEPTANCE_MATRIX.md) `V2-PRED`, [DEFINITION_OF_DONE.md](../05-quality/DEFINITION_OF_DONE.md)

## Self-contained implementation context
- **Identity & Semantic Graph (`crates/wolio-semantic::graph`):**
  - Declaration ID hash domain: `"wolio.symbol.v1"`, `declaration_kind = "predicate"`, `symbol_path = predicate_name`.
  - Unlike `operation`, a `predicate` has no separate `implementation` block (`WOLIO-RESOLVE-001` if an `implementation` block targets a `predicate` name).
  - Semantic graph edges: `calls_predicate` (from nominal refinement `where`, stream filter, contract clause, or caller `predicate` to callee `predicate`), `uses_type` (for parameter types).
  - Impact analysis (`wolio impact`) traverses reverse `calls_predicate` edges so changing a public `predicate` reports all affected refinement types, operations, and tests.
- **Resolution & Purity Rules (`crates/wolio-semantic::resolver`, `crates/wolio-semantic::contracts`):**
  - `predicate` declarations obey module visibility (`pub predicate` is importable across modules via `module::PredName`; private `predicate` is module-local; violations emit `WOLIO-RESOLVE-001`).
  - Parameter names may not be `"result"` or shadow visible bindings (`WOLIO-RESOLVE-001`).
  - Return type must be `Bool` (`WOLIO-TYPE-001` if any other return type is written, or `WOLIO-SYNTAX-001` at parse time).
  - A `predicate` body may contain literals, parameters, field accesses, nominal/record/enum constructors, pure builtin functions (`List::*`, `NonEmptyList::*`, `Map::*`, `Set::*`, `Decimal::*`, `UInt::*`, `Bytes::*`, `format`), pure finite `Stream` combinators (e.g., `Stream::from_list(xs).all(...)`), `if`/`else`, exhaustive `match`, and calls to visible `predicate` declarations.
  - Calling any `operation` (even a pure operation with `effects []`) inside a `predicate` body fails with `WOLIO-CONTRACT-001`.
  - Direct or indirect cycles in the `predicate` call graph fail with `WOLIO-RESOLVE-001`.
- **Runtime Evaluation (`crates/wolio-runtime`):**
  - Evaluating a `predicate` inside `type Name = Base where Pred;` (`R::try_from`), `Stream` combinators, or optional `requires`/`ensures` evaluates cleanly; arithmetic overflow inside a predicate used during refinement or contract evaluation aborts with `WOLIO-CONTRACT-004` (or `WOLIO-RUNTIME-001` when called directly in expression/stream evaluation).

## Scope
In scope:
- Resolving `predicate` declarations, visibility, and acyclic call graphs (`WOLIO-RESOLVE-001`).
- Assigning `sym_` IDs (`kind = "predicate"`) and `calls_predicate` impact edges in `wolio-semantic`.
- Allowing single-parameter `predicate`s directly in nominal refinement `where` clauses (`type OrderAmt = Int where ValidAmount;`), stream combinators, and optional `requires`/`ensures`, while checking `predicate` purity (`WOLIO-CONTRACT-001`).
- Evaluating `predicate` calls in `wolio-runtime`.

Out of scope (owner):
- `[architecture]` module import policies (T210); Agent Protocol v2 `predicate` mutation payloads (T211); LLVM lowering of `predicate` declarations (T213).

## Normative requirements
- A `predicate` has no separate `implementation` block, has zero effects, returns `Bool`, and may call only other `predicate` declarations, pure `Stream` pipelines, and builtin pure constructors/accessors (CORE_V2).
- Predicate call graphs must be strictly acyclic (`WOLIO-RESOLVE-001` on direct or mutual recursion) (CORE_V2).
- Nominal refinement `where` clauses, `Stream` filters, and optional `requires`/`ensures` clauses may call visible `predicate` declarations; calling an `operation` inside a refinement, contract, or `predicate` remains forbidden (`WOLIO-CONTRACT-001`) (CORE_V2, CONTRACT_DESIGN).
- Arithmetic faults inside a `predicate` called from a refinement or contract clause produce `WOLIO-CONTRACT-004` (CONTRACT_DESIGN, EVIDENCE_MODEL).

## Acceptance criteria
Positive and boundary:
- [ ] Local and imported `pub predicate` declarations resolve, receive deterministic `sym_` IDs (`kind = "predicate"`), and appear in `wolio inspect` and `wolio impact`
- [ ] `type X = Base where MyPred;`, `Stream::from_list(xs).filter(fn(x) => MyPred(x))`, and optional `requires`/`ensures` evaluate nested acyclic `predicate`s accurately

Rejection and failure:
- [ ] Direct or indirect recursive `predicate` call cycles fail with `WOLIO-RESOLVE-001`
- [ ] Calling a private `predicate` from another module or writing an `implementation` block for a `predicate` fails with `WOLIO-RESOLVE-001`
- [ ] Calling an `operation` inside a `predicate` body or having a non-`Bool` body expression fails with `WOLIO-CONTRACT-001` / `WOLIO-TYPE-001`
- [ ] Arithmetic overflow inside a called `predicate` during refinement/contract evaluation aborts with `WOLIO-CONTRACT-004`

Completion:
- [ ] Common gates in EXECUTION_CONTRACTS pass; no unrelated changes
- [ ] Report written in `.execution/reports/T209.md`

## Verification
```bash
cargo fmt --all -- --check
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace
```
Evidence: `.execution/reports/T209.md` with `V2-PRED` conformance fixtures.

## Dependencies and open items
- Depends on: T208; blocks: T210.
- Open: none.

## Session 11 contract completeness and boundary summary (`ADR-020` / `ADR-025`)

- **Implementing owner:** `T209` (`crates/wolio-semantic::{resolver,types,graph,contracts}`, `crates/wolio-runtime`).
- **Excluded owner:** `[architecture]` module policies (`T210`), Agent Protocol v2 `predicate` mutation payloads (`T211`), V2 analyzer vacuity checks (`T212`), native lowering (`T213`), and V2 `SPO` formal discharge (`M07-F` extension slot).
- **Semantic scope:** Reusable, total, pure, acyclic `predicate Name(fields) -> Bool { expr }` declarations with `sym_` kind `"predicate"`, callable from nominal `where` refinements, `Stream::filter`, and optional `requires`/`ensures` clauses.
- **Diagnostic/response:** Emits `WOLIO-RESOLVE-001` (predicate call cycles), `WOLIO-CONTRACT-001` (calling operations or impure expressions inside `predicate`), `WOLIO-TYPE-001` (non-`Bool` return), `WOLIO-RUNTIME-001`/`WOLIO-CONTRACT-004` (arithmetic fault).
- **Evidence:** `V2-PRED` conformance fixtures covering `sym_` identity, acyclic predicate composition, and cycle/impurity rejection in `.execution/reports/T209.md`.
- **Positive acceptance:** Pure acyclic `predicate`s receive deterministic `sym_` IDs and compose cleanly inside nominal `where` refinements, `Stream` filters, and optional fuzz clauses.
- **Negative acceptance:** Direct or mutual predicate recursion (`WOLIO-RESOLVE-001`), calling any `operation` or effectful builtin (`WOLIO-CONTRACT-001`), or non-`Bool` body (`WOLIO-TYPE-001`) fails.
- **Limitations:** Pure reusable boolean helpers only (`A02`/`A03`/`A04`); `predicate` syntax introduces zero manual loop invariants or deductive proofs (`ADR-018`).
- **External prerequisites:** Accepted Revision 3.0 baseline and completed `T208`.
- **Dependency:** Depends on: `T208`; blocks: `T210`.
- **Authority & live status:** Retains all normative authorities cited above plus [ADR-025](../01-architecture/decisions/ADR-025-roadmap-task-contracts-and-revision-3-migration.md). Live status remains solely in `.execution/task-status.md` (not promoted to `READY` by this contract summary).

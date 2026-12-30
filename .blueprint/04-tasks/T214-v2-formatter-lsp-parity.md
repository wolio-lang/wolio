`.blueprint/04-tasks/T214-v2-formatter-lsp-parity.md`
# T214: Update `wolio fmt` and `wolio lsp` for all `CORE_V2` constructs

| Field | Value |
|---|---|
| Milestone | `M11` |
| Priority | `P0` |
| Depends on | T213 |
| Blocks | T215 |
| Acceptance families | V2-NATIVE, TOOL |
| Bounded areas | `crates/wolio-format`, `crates/wolio-lsp` |
| Execution status | `.execution/task-status.md` (sole source) |
| Report | `.execution/reports/T214.md` |

## Objective
Update the canonical source formatter (`wolio fmt`) and Language Server Protocol
server (`wolio lsp`) to support all `CORE_V2` declarations, expressions, and
types—including Functional Stream Combinators, pure `fn` lambdas, `NonEmptyList<T>`,
and `predicate` declarations—with comment preservation, `sym_` ID invariance, and
incremental editor navigation.

## Authority
- Normative: [DELIVERY_POLICY.md](../03-implementation/DELIVERY_POLICY.md) (Section 4: Formatter and LSP), [CORE_V2.md](../02-specifications/language/CORE_V2.md), [INTERFACE_CONTRACTS.md](../02-specifications/INTERFACE_CONTRACTS.md)
- Implementation layout: [IMPLEMENTATION_SPECIFICATION_V2.md](../03-implementation/IMPLEMENTATION_SPECIFICATION_V2.md)
- Acceptance: [ACCEPTANCE_MATRIX.md](../05-quality/ACCEPTANCE_MATRIX.md) `V2-NATIVE` and `TOOL`, [DEFINITION_OF_DONE.md](../05-quality/DEFINITION_OF_DONE.md)

## Self-contained implementation context
- **Canonical V2 formatting rules (`crates/wolio-format`):**
  - `predicate` declaration:
    ```wol
    pub predicate ValidRange(lo: Int, hi: Int) -> Bool {
        lo >= 0 && lo <= hi
    }
    ```
  - Functional `Stream` combinator pipelines and pure `fn` lambdas (4-space indentation, LF line endings):
    ```wol
    let total = Stream::from_list(items)
        .filter(fn(item) => item >= 0)
        .fold(0, fn(acc, item) => acc + item);
    ```
  - Preserve `//` comments attached to `predicate`, stream combinator chains, and lambda bodies; verify that formatting preserves every `sym_` declaration ID (including `kind = "predicate"`) and normalized refinement/contract clause hash.
  - Format turbofish constructor calls canonically without spaces inside `::<...>` (e.g., `List::empty::<Int>()`, `Map::empty::<String, Int>()`, `Set::empty::<Int>()`).
- **LSP V2 capabilities (`crates/wolio-lsp`):**
  - Diagnostics: publish real-time `WOLIO-ARCH-001` import diagnostics and V2 analyzer diagnostics on unsaved in-memory document overlays.
  - Hover: display `predicate` signatures, `Stream<T>` / `NonEmptyList<T>` / `Page<T>` / `Pair<A, B>` / `List<T>` / `Map<K, V>` / `Set<T>` / `Decimal` / `UInt` / `Bytes` inferred types, bitwise functions, and lambda parameter types.
  - Go-to-definition & Find-references: resolve `predicate` calls inside nominal refinement `where` clauses, `Stream` combinators, optional `requires`/`ensures`, and other `predicate`s, as well as local references to lambda parameters.
  - Workspace rename (`textDocument/rename`): safely rename `predicate` declarations (updating all callers across modules, refinements, and streams) and lambda parameters with document version checking.

## Scope
In scope:
- Canonical formatting of `predicate`, `Stream` combinator pipelines, `fn(...)` lambdas, `NonEmptyList`, `format(...)`, and V2 type applications in `wolio-format`.
- Hover, go-to-definition, find-references, diagnostics, and version-checked rename for V2 constructs in `wolio-lsp`.

Out of scope (owner):
- 24-task V2 benchmark execution (T215); V2 release packaging (T216).

## Normative requirements
- `wolio fmt` is idempotent (`fmt(fmt(x)) == fmt(x)`), preserves all `//` comments, uses 4-space indentation and LF newlines, and verifies that all `sym_` declaration IDs and clause hashes are unchanged after formatting (DELIVERY_POLICY).
- `wolio lsp` operates over the shared `wolio-semantic` model with in-memory unsaved-buffer overlays (never writing unsaved editor buffers to disk) and rejects stale-version rename edits (DELIVERY_POLICY, ACCEPTANCE_MATRIX).

## Acceptance criteria
Positive and boundary:
- [ ] `wolio fmt` formats all `CORE_V2` fixtures canonically, preserves `//` comments, passes `wolio fmt --check` on the second run, and preserves all `sym_` IDs
- [ ] `wolio lsp` returns accurate hover types, definitions, and references for `predicate` symbols, `Stream` combinators, lambda bindings, and `List`/`NonEmptyList`/`Map`/`Set`/`Decimal` expressions
- [ ] Workspace rename of a `pub predicate` updates all module imports, nominal `where` refinements, and stream/contract call sites atomically

Rejection and failure:
- [ ] `wolio fmt --check` exits non-zero (`1`) on unformatted V2 source without modifying files on disk
- [ ] `wolio lsp` rejects rename requests on stale document versions or collisions with reserved V1/V2/V3 keywords

Completion:
- [ ] Common gates in EXECUTION_CONTRACTS pass; no unrelated changes
- [ ] Report written in `.execution/reports/T214.md`

## Verification
```bash
cargo fmt --all -- --check
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace
```
Evidence: `.execution/reports/T214.md` with V2 formatter idempotence and LSP protocol session transcripts.

## Dependencies and open items
- Depends on: T213; blocks: T215.
- Open: none.

## Session 11 contract completeness and boundary summary (`ADR-020` / `ADR-025`)

- **Implementing owner:** `T214` (`crates/wolio-format`, `crates/wolio-lsp`).
- **Excluded owner:** V2 native codegen (`T213`), 24-task V2 benchmark (`T215`), V2 release distribution (`T216`), and V3 LSP profiling/constructs (`T303`, `T314`).
- **Semantic scope:** Canonical idempotent comment-preserving `wolio fmt` and incremental `wolio lsp` (hover, definition, references, mechanically validated rename, `WOLIO-ARCH-001` diagnostics) for all `CORE_V2` constructs (`predicate`, `Stream` chains, `fn` lambdas, `NonEmptyList`, turbofish).
- **Diagnostic/response:** Surfaces `WOLIO-ARCH-001` and all V1/V2 diagnostics in LSP without introducing new `WOLIO-*` codes; rejects stale editor versions and invalid syntax.
- **Evidence:** `V2-NATIVE` and `TOOL` formatting-idempotence, `sym_`-invariance, and LSP session fixture logs in `.execution/reports/T214.md`.
- **Positive acceptance:** `wolio fmt` formats all V2 constructs idempotently preserving comments and `sym_` IDs; `wolio lsp` resolves hover/def/refs/mechanical rename across V2 modules.
- **Negative acceptance:** Unformatted files fail `fmt --check` without disk writes; stale LSP versions and invalid cross-module renames are rejected.
- **Limitations:** V2 editor/formatting ergonomics only; LSP checks never replace `T032` evidence aggregation or release gates.
- **External prerequisites:** Accepted Revision 3.0 baseline and completed `T213`.
- **Dependency:** Depends on: `T213`; blocks: `T215`.
- **Authority & live status:** Retains all normative authorities cited above plus [ADR-025](../01-architecture/decisions/ADR-025-roadmap-task-contracts-and-revision-3-migration.md). Live status remains solely in `.execution/task-status.md` (not promoted to `READY` by this contract summary).

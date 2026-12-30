`.blueprint/04-tasks/T204-v2-loop-predicate-parser.md`
# T204: Parse `CORE_V2` Functional Stream Combinators, pure `fn` lambdas, `NonEmptyList`, and `predicate` declarations

| Field | Value |
|---|---|
| Milestone | `M09` |
| Priority | `P0` |
| Depends on | T203 |
| Blocks | T205 |
| Acceptance families | V2-STREAM (syntax cases) |
| Bounded areas | `crates/wolio-lexer`, `crates/wolio-ast`, `crates/wolio-parser` |
| Execution status | `.execution/task-status.md` (sole source) |
| Report | `.execution/reports/T204.md` |

## Objective
Extend the lexer, AST, and parser to support all `CORE_V2.md` syntax extensions—
`predicate` declarations, inline pure `fn` lambda expressions, fluent postfix
`Stream<T>` combinator chains, turbofish generic calls (`path::<TArgs>(...)`),
`NonEmptyList<T>`, `Page<T>`, `Pair<A, B>`, and `format(...)`—while rejecting V2
constructs with `WOLIO-FEATURE-001` when `[language] version = "1"` and rejecting
obsolete pre-ADR-010 `bound`/`invariant` loop syntax with `WOLIO-SYNTAX-001`.

## Authority
- Normative: [CORE_V2.md](../02-specifications/language/CORE_V2.md) (Section 2: Grammar extensions over CORE_V1), [CORE_V1.md](../02-specifications/language/CORE_V1.md), [INTERFACE_CONTRACTS.md](../02-specifications/INTERFACE_CONTRACTS.md)
- Decision: [ADR-010](../01-architecture/decisions/ADR-010-vibe-native-zero-inspection-architecture.md) (Pillar 4)
- Implementation layout: [IMPLEMENTATION_SPECIFICATION_V2.md](../03-implementation/IMPLEMENTATION_SPECIFICATION_V2.md)
- Acceptance: [ACCEPTANCE_MATRIX.md](../05-quality/ACCEPTANCE_MATRIX.md) `V2-STREAM`, [DEFINITION_OF_DONE.md](../05-quality/DEFINITION_OF_DONE.md)

## Self-contained implementation context
- **Lexer promotion (`crates/wolio-lexer`):**
  - V2 tokens promoted from Set 3 to active V2 terminals: `stream`, `Stream`, `NonEmptyList`, `Page`, `Pair`, `predicate`, `List`, `Map`, `Set`, `Decimal`, `UInt`, `Bytes`, `format`, `fn` (already tokenized by `T002`).
  - V3 forward-reserved keywords (`secret`, `Secret`, `resource`, `transaction`, `modifies`, `old`, `property`, `std`, `actor`, `receive`, `spawn`, `send`, `ask`, `supervise`, `wit`, `wasi`, `schema`, `sandbox`, `with`, `foreign`, `with_mock`) remain reserved and fail with `WOLIO-SYNTAX-001` if used as identifiers in V2.
- **AST additions (`crates/wolio-ast`):**
  ```rust
  pub struct PredicateDecl {
      pub span: Span,
      pub is_pub: bool,
      pub name: Spanned<String>,
      pub params: Vec<FieldDecl>,
      pub return_type: TypeAst,
      pub body: Expr,
  }

  pub struct LambdaParam {
      pub span: Span,
      pub name: Spanned<String>,
      pub ty: Option<TypeAst>,
  }

  pub struct LambdaExpr {
      pub span: Span,
      pub params: Vec<LambdaParam>,
      pub return_type: Option<TypeAst>,
      pub body: Box<Expr>,
  }

  pub struct MethodCallExpr {
      pub span: Span,
      pub receiver: Box<Expr>,
      pub method: Spanned<String>,
      pub turbofish: Option<Vec<TypeAst>>,
      pub args: Vec<Expr>,
  }
  ```
- **Grammar rules (`CORE_V2.md`):**
  - `predicate = "predicate", ident, "(", [ fields ], ")", "->", "Bool", "{", expr, "}" ;`
  - `unary = [ "!" | "-" ], primary, { postfix } ;`
  - `postfix = ".", ident, [ [ "::", "<", type_args, ">" ], "(", [ args ], ")" ] ;`
  - `lambda_expr = "fn", "(", [ lambda_params ], ")", [ "->", type ], ( block | "=>", expr ) ;`
  - `call_expr = name, [ "::", "<", type_args, ">" ], "(", [ args ], ")" ;`
  - Legacy `for (...) { bound ...; invariant ...; ... }` loop syntax is removed and rejected with `WOLIO-SYNTAX-001`.
  - Generic call expressions MUST use turbofish `path::<TArgs>(...)` when explicit type arguments are passed (e.g., `List::empty::<Int>()`), eliminating Pratt parser ambiguity with the `<` comparison operator.
  - Using `predicate`, `fn`, `Stream`, `NonEmptyList`, `format(...)`, or V2 type names under `LanguageVersion::V1` emits `WOLIO-FEATURE-001`.

## Scope
In scope:
- Spanned AST nodes for `PredicateDecl`, `LambdaExpr`, `MethodCallExpr` (stream combinators), `Expr::Format`, and turbofish type argument vectors in `CallExpr` in `wolio-ast`.
- Recursive-descent/Pratt parsing of `predicate`, `fn(...)` lambdas, postfix `Stream` combinators, turbofish constructor calls (`List::empty::<T>()`, `Map::empty::<K, V>()`, `Set::empty::<T>()`, `Stream::empty::<T>()`), and V2 builtin type applications in `wolio-parser`.
- Version-gate checks emitting `WOLIO-FEATURE-001` when V2 syntax is parsed under `[language] version = "1"`.

Out of scope (owner):
- Type checking and runtime evaluation of `UInt`/`Bytes`/`Decimal` (T205), `Stream` combinators (T206), `List`/`NonEmptyList`/`Map`/`Set` (T207), `format` (T208), and `predicate` declarations (T209).

## Normative requirements
- `lambda_expr` accepts either shorthand `fn(x) => expr` or explicit `fn(x: T) -> U { ... }`, capturing outer bindings strictly by value (CORE_V2).
- Postfix `.method(...)` chaining parses cleanly without breaking unary `-x.value` precedence (`-(x.value)`), and is type-restricted in `T206` solely to `Stream<T>` combinators (CORE_V2).
- `predicate` declaration header requires explicit `-> Bool` return type annotation (`WOLIO-SYNTAX-001` if omitted) and a single expression body `{ expr }` (CORE_V2).
- Legacy `for..bound..invariant` loops, `while`, `break`, and `continue` fail parsing with `WOLIO-SYNTAX-001` (CORE_V2, ADR-010).
- Turbofish syntax `path::<TArgs>(...)` is required for explicit generic type parameters in expression positions; parsing `name < a > (...)` as a generic call without turbofish is forbidden (CORE_V2).
- Under `[language] version = "1"`, V2 keywords used as identifiers fail with `WOLIO-SYNTAX-001`, and valid V2 constructs fail with `WOLIO-FEATURE-001` (CORE_V1, CORE_V2).

## Acceptance criteria
Positive and boundary:
- [ ] Valid `Stream::from_list(items).filter(fn(x) => x > 0).map(fn(x) => x * 2).fold(0, fn(acc, x) => acc + x)` and `chunk`/`paginate` chains parse into AST nodes with exact byte spans
- [ ] Valid `pub predicate Name(a: Int) -> Bool { ... }` and `type Port = Int where Name;` parse deterministically under `LanguageVersion::V2`
- [ ] `List::empty::<Int>()`, `Map::empty::<String, Int>()`, `Set::empty::<Int>()`, `NonEmptyList<Int>`, `Decimal`, `UInt`, `Bytes`, and `format("...", ...)` parse deterministically under `LanguageVersion::V2`
- [ ] Expression `a < b` unambiguously parses as a binary comparison, and `-x.value` preserves unary-after-field binding order

Rejection and failure:
- [ ] Legacy `for (item in xs with acc: Int = 0) { bound ...; invariant ...; }` or `while`/`break` fails with `WOLIO-SYNTAX-001`
- [ ] `predicate` missing `-> Bool` or attempting a `requires`/`ensures` contract block fails with `WOLIO-SYNTAX-001`
- [ ] Valid V2 `Stream`, `fn`, or `predicate` syntax in a `[language] version = "1"` project fails with `WOLIO-FEATURE-001`
- [ ] V3 reserved keywords used as identifiers in V2 fail with `WOLIO-SYNTAX-001`

Completion:
- [ ] Common gates in EXECUTION_CONTRACTS pass; no unrelated changes
- [ ] Report written in `.execution/reports/T204.md`

## Verification
```bash
cargo test -p wolio-lexer -p wolio-parser
cargo fmt --all -- --check
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace
```
Evidence: `.execution/reports/T204.md` with `V2-STREAM` syntax fixture list.

## Dependencies and open items
- Depends on: T203; blocks: T205.

## Session 11 contract completeness and boundary summary (`ADR-020` / `ADR-025`)

- **Implementing owner:** `T204` (`crates/wolio-lexer`, `crates/wolio-ast`, `crates/wolio-parser`; legacy filename retained per `ADR-010`).
- **Excluded owner:** Type checking and runtime execution of `UInt`/`Bytes`/`Decimal`/bitwise (`T205`), `Stream` combinators (`T206`), collections (`T207`), `format` (`T208`), and `predicate` (`T209`).
- **Semantic scope:** Promoting V2 reserved tokens (`stream`, `Stream`, `NonEmptyList`, `Page`, `Pair`, `predicate`, `List`, `Map`, `Set`, `Decimal`, `UInt`, `Bytes`, `format`, `fn`) under `version = "2"`, parsing `predicate`, pure `fn` lambdas, fluent `Stream` pipelines, and Pratt turbofish constructors (`List::empty::<T>()`, etc.), while permanently rejecting legacy `for`/`bound`/`invariant`/`while`/`break` loops.
- **Diagnostic/response:** Emits `WOLIO-SYNTAX-001` on malformed V2 syntax or legacy `for`/`bound`/`invariant`/`while`/`break` loops, and `WOLIO-FEATURE-001` on V2 syntax under `version = "1"` or V3 keywords under `version = "2"`.
- **Evidence:** `V2-STREAM` syntax conformance and legacy-loop rejection fixture transcripts recorded in `.execution/reports/T204.md`.
- **Positive acceptance:** All `CORE_V2` `predicate`, `fn` lambda, fluent `Stream`, and turbofish (`List::empty::<T>()`, `Map::empty::<K, V>()`, `Set::empty::<T>()`, `Stream::empty::<T>()`) expressions parse unambiguously without `<` comparison conflicts.
- **Negative acceptance:** Legacy `for (item in xs with acc...) { bound ...; invariant ...; }`, `while`/`break`, V2 tokens under `version = "1"` (`WOLIO-FEATURE-001`), and malformed turbofish fail cleanly.
- **Limitations:** V2 lexical/syntactic layer (`A01`) only; does not type-check lambdas, check purity/acyclicity, or execute streams.
- **External prerequisites:** Accepted Revision 3.0 baseline and completed `T203`.
- **Dependency:** Depends on: `T203`; blocks: `T205`.
- **Authority & live status:** Retains all normative authorities cited above plus [ADR-025](../01-architecture/decisions/ADR-025-roadmap-task-contracts-and-revision-3-migration.md). Live status remains solely in `.execution/task-status.md` (not promoted to `READY` by this contract summary).

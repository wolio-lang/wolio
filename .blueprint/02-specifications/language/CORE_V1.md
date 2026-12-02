`.blueprint/02-specifications/language/CORE_V1.md`
# Core language V1

Normative for the V1 profiles in `BASELINE-V1.md` and aligned with
[ADR-010](../../01-architecture/decisions/ADR-010-vibe-native-zero-inspection-architecture.md).
Grammar version `1` (`[language] version = "1"`).
All programs are UTF-8. Identifiers are ASCII `[A-Za-z_][A-Za-z0-9_]*`, case
sensitive; keywords are reserved in every position. Whitespace is insignificant,
`//` comments end at newline. Strings use JSON escapes. Integer literals are
decimal digits with no separators; unary minus is an operator. No implicit
semicolon insertion.

## Reserved words and forward compatibility

To guarantee zero source collisions across V1, V2 (`CORE_V2.md`), and V3
(`CORE_V3.md`), the V1 lexer and binder reserve all three sets below:

1. **V1 active keywords (23):** `module`, `import`, `pub`, `type`, `record`,
   `enum`, `operation`, `where`, `requires`, `ensures`, `effects`, `dependencies`,
   `errors`, `intent`, `implementation`, `test`, `for`, `let`, `if`, `else`,
   `match`, `true`, `false`.
2. **V1 reserved builtins & bindings (18):** `Bool`, `Int`, `String`, `Unit`,
   `Option`, `Result`, `None`, `Some`, `Ok`, `Err`, `unit`, `console`, `result`,
   `PositiveInt`, `NonNegativeInt`, `NonEmptyString`, `SanitizedString`,
   `RefinementError`.
3. **V2/V3 and retired forward-reserved keywords (38):**
   - V2 (14): `stream`, `Stream`, `NonEmptyList`, `Page`, `Pair`, `predicate`,
     `List`, `Map`, `Set`, `Decimal`, `UInt`, `Bytes`, `format`, `fn`.
   - V3 (21): `secret`, `Secret`, `resource`, `transaction`, `modifies`, `old`,
     `property`, `std`, `actor`, `receive`, `spawn`, `send`, `ask`, `supervise`,
     `wit`, `wasi`, `schema`, `sandbox`, `with`, `foreign`, `with_mock`.
   - Retired (3): `in`, `bound`, `invariant`.

Using any keyword in (1) or (3) as an identifier produces `WOLIO-SYNTAX-001`.
Redeclaring any builtin in (2) or binding `result` produces `WOLIO-RESOLVE-001`.

## Grammar

EBNF: `{x}` repeats, `[x]` is optional, `|` is alternative. Quoted text is literal.
`ident`, `integer`, and `string` use the lexical rules above.

```ebnf
file = "module", ident, ";", { import }, { declaration } ;
import = "import", ident, ";" ;
declaration = [ "pub" ], ( nominal | record | enum | operation )
            | implementation | test ;
nominal = "type", ident, "=", type, [ "where", refinement_constraint ], ";" ;
refinement_constraint = "(", ident, ")", "=>", expr ;
record = "record", ident, "{", [ fields ], "}" ;
fields = ident, ":", type, { ",", ident, ":", type } ;
enum = "enum", ident, "{", variant, { ",", variant }, "}" ;
variant = ident, [ "(", type, ")" ] ;
type = name, [ "<", type, { ",", type }, ">" ] ;
name = ident, { "::", ident } ;
operation = "operation", ident, "(", [ fields ], ")", "->", type,
            "{", { clause }, "}" ;
clause = ( "requires" | "ensures" ), expr, ";"
       | ( "effects" | "dependencies" | "errors" ), "[", [ names ], "]", ";"
       | "intent", string, ";" ;
names = name, { ",", name } ;
implementation = "implementation", ident, block ;
block = "{", { statement }, expr, "}" ;
statement = "let", ident, "=", expr, ";"
          | expr, ";" ;
test = "test", ident, "for", name, block ;
expr = unary, { binary_op, unary } ;
unary = [ "!" | "-" ], primary, { ".", ident } ;
primary = block | integer | string | "true" | "false" | "(", expr, ")"
        | name, [ "(", [ args ], ")" ]
        | name, "{", [ initializers ], "}"
        | "if", "(", expr, ")", block, "else", block
        | "match", "(", expr, ")", "{", arm, { ",", arm }, "}" ;
args = expr, { ",", expr } ;
initializers = ident, ":", expr, { ",", ident, ":", expr } ;
arm = pattern, "=>", expr ;
pattern = name, [ "(", ident, ")" ] | "true" | "false" ;
binary_op = "||" | "&&" | "==" | "!=" | "<" | "<=" | ">" | ">="
          | "+" | "-" | "*" | "/" | "%" ;
```

Precedence low to high: `||`, `&&`, equality, ordering, `+ -`, `* / %`,
unary, field access. Binary arithmetic/logical operators associate left;
comparison chaining is rejected. Evaluation is left-to-right; `&&`, `||`,
`if`, and `match` evaluate only the selected continuation. Parentheses around
if conditions and match subjects disambiguate record construction from blocks.

## Types, Nominal Refinements, and Values

- **Core Builtins:** `Bool`, signed 64-bit `Int`, UTF-8 `String`, `Unit`, `Option<T>`,
  `Result<T, E>`. `unit()` constructs `Unit`. Other builtin generics are rejected in V1.
- **First-Class Nominal Refinement Types (V1 Builtins):**
  - `PositiveInt`: nominal refinement of `Int` guaranteeing `value > 0`.
  - `NonNegativeInt`: nominal refinement of `Int` guaranteeing `value >= 0`.
  - `NonEmptyString`: nominal refinement of `String` guaranteeing non-empty UTF-8 byte length.
  - `SanitizedString`: nominal refinement of `String` guaranteeing validated boundary input (rejecting decoded ASCII control characters `U+0000`..`U+001F`).
  - `RefinementError`: builtin closed error enum `{ ConstraintViolated(String) }` returned by checked smart constructors.
- **User-Defined Nominal and Refinement Types:**
  - `type CustomerId = Int;` creates an unrefined nominal type, not an alias.
    `CustomerId(1)` constructs it; `.value` explicitly extracts its representation.
  - `type DiscountRate = Int where (x) => x >= 0 && x <= 100;` creates a
    **First-Class Nominal Refinement Type**. In V1, `refinement_constraint` is an
    inline pure `Bool` lambda `(ident) => expr` (in V2, a named pure `predicate`
    identifier is also accepted). `type OrderId = PositiveInt;` wraps a refined type
    and inherits its constraint transitively.
  - **Refinement Construction:**
    - `R::try_from(base_val) -> Result<R, RefinementError>` is the total runtime smart
      constructor for any refined nominal type `R` (builtin or user-defined). It checks
      all refinement constraints and returns `Result::Ok(R)` or `Result::Err(RefinementError)`.
    - Direct constructor `R(const_expr)` on a refined nominal type is permitted **only**
      for compile-time constant expressions statically verified to satisfy the refinement;
      statically falsifiable constants (e.g. `PositiveInt(0)`) or non-constant expressions
      passed directly to `R(...)` fail static checking (`WOLIO-TYPE-001`).
    - `.value` extracts the underlying base value (`PositiveInt(5).value == 5`).
  - Distinct nominal types do not coerce. Recursive value-type declarations are rejected in V1.
- **Checked Arithmetic:** Checked integer overflow and division by zero produce runtime
  faults (`WOLIO-RUNTIME-001`), including `MIN / -1`; division truncates toward zero,
  remainder has the dividend's sign, and `MIN % -1` is `0`. The literal magnitude
  `9223372036854775808` is allowed only immediately under unary minus, producing `MIN`.
  Arithmetic never wraps, in any backend or build mode.
- **Immutability & Sums:** Values are immutable, structurally copied by semantics.
  Runtime may share immutable storage. No references, pointers, assignment, or observable
  identity. Records require exactly their declared named fields; declaration order does
  not affect construction. Enum variants have zero or one payload and form **closed
  algebraic sum types** (preventing fake string sentinel workarounds). Constructors are
  `Status::Ready`, `Status::Failed(reason)`, `Option::None`, `Option::Some(x)`,
  `Result::Ok(x)`, `Result::Err(e)`. Expected types may resolve builtin constructors;
  unresolved type parameters are errors, not dynamic values.
- **Operators & Statements:** `+ - * / %` accept `Int`; ordering accepts `Int`; equality
  accepts identical types recursively (including records/enums); logical operators accept
  `Bool`. No implicit conversions, truthiness, null, float, or string concatenation in V1
  (deterministic `format(...)` and `Decimal` are introduced in `CORE_V2.md`).
- Let bindings are immutable and cannot shadow within an operation. A block's final
  expression is its result. Branch results must have the same type.
- Statements in a block are either `let` bindings or statement expressions (`expr;`).
  A statement expression `expr;` is permitted ONLY if `expr` statically has type
  `Unit` (e.g. `console::print(...)`). Discarding any non-`Unit` expression without
  explicit handling or binding is an error (`WOLIO-TYPE-001` / `WOLIO-LINT-006`).
- Match is permitted on enums, `Option`, `Result`, and `Bool`; one arm per constructor,
  no wildcards/guards, missing and duplicate cases are errors (`WOLIO-MATCH-001`). Payload
  bindings exist only within their arm. Ignoring a `Result`-valued let binding is an error
  (`WOLIO-ERROR-001`).

## Zero-Unsafe Invariant

Wolio is engineered with a strict **Zero-Unsafe Invariant**. Unlike C, C++, or Rust:
- **NO `unsafe` keyword or syntax exists in the language.**
- **NO raw pointers, manual memory allocation/deallocation, or address manipulation.**
- **NO unchecked type casting, union reinterpretation, or transmute.**
- **NO inline assembly or raw hardware intrinsics.**
- **NO in-source suppression directives:** Attributes or comments requesting compiler
  silence, rule disabling, or verification bypass are fatal errors (`WOLIO-ANALYZER-001`).
All memory management is guaranteed safe by construction through immutable value
semantics, reference counting with copy-on-write, and linear resource handles.
External library interop (in V3) executes strictly inside **Sandboxed WASI Component
Model** instances using Wasm Interface Types (WIT) with zero host pointer exposure.

## Modules, calls, and execution

- **Zero-Tolerance Anti-Orphan Architecture:** Every `.wol` file, function, and type
  must belong to a Nominal Domain Module registered in `wolio.toml`. Unmapped files,
  stray utility scripts, or orphan declarations fail Tier 0 resolution (`WOLIO-MODULE-001`).
- One flat module per file; module names must be unique within the package.
  Imports name modules, not paths. `module::symbol` resolves only imported public
  declarations; local names resolve lexically. No implicit prelude except builtins.
- Operation signatures are explicit; exactly one local implementation is required.
  No overloading, dynamic dispatch, general closures, loops, or recursive call cycles in V1
  (composable Functional Stream Combinators and pure lambdas are introduced in `CORE_V2.md`).
  Operation calls are the only user-defined computation calls in V1.
- All called operations must appear in `dependencies`, including local calls;
  constructors and builtin `unit()` are exempt. Unused `dependencies` entries are
  stripped deterministically by the compiler's Mechanical Auto-Prune pass rather than
  triggering panic-driven workarounds. Effects are upper bounds and propagate transitively.
  Missing lists mean empty. Duplicate list clauses are errors. Builtin
  `console::print(String) -> Unit` has effect `Console::Write`; it is the sole V1 I/O
  operation and must be declared as a dependency. Tests capture its output. No implicit
  clock, randomness, environment, or network.
- **Optional `requires`/`ensures` & Adversarial Property Fuzzing:** `requires` and
  `ensures` are optional. They are not treated as self-referential proofs; when present
  (or paired with Critic Agent properties), they are verified via Adversarial Property
  Fuzzing (`wolio verify --fuzz`, `CONTRACT_DESIGN.md`).
- Entry operation `main() -> Unit` or `main() -> Int` is selected by manifest.
  `run` prints a returned `Int` as the result, not as a process exit code. Runtime
  faults abort the invocation and produce diagnostics. Optional clauses are evaluated
  only by adversarial fuzzing; refined values are checked in every mode.
  `check` does not execute programs or imply universal contract correctness.

## Tests and example

Test blocks return `Bool`: `true` passes, `false`/fault fails. Each test names its
target operation. Contract-failure fixtures are host-side tests expecting a
specific diagnostic; source tests cannot catch or suppress contract violations.

```wol
module discount;

type ClampedScore = Int where (v) => v >= 0 && v <= 10;

pub operation Clamp(x: NonNegativeInt) -> Result<ClampedScore, RefinementError> {
    effects [];
    dependencies [];
    errors [RefinementError::ConstraintViolated];
    intent "Return at most ten units from a non-negative input.";
}
implementation Clamp {
    if (x.value > ClampedScore(10).value) {
        Result::Ok(ClampedScore(10))
    } else {
        ClampedScore::try_from(x.value)
    }
}
test boundary for Clamp {
    match (Clamp(NonNegativeInt(0))) {
        Result::Ok(score) => score.value == 0,
        Result::Err(_) => false
    }
}
```

*(Note: Optional `requires` / `ensures` may still be attached where cross-parameter
relations apply, e.g. `requires lo.value <= hi.value;`, and are checked via
Adversarial Property Fuzzing in `wolio verify --fuzz`.)*

## Milestone staging rule (M01 -> M02 -> M03)

- **M01 (`T001`–`T004`):** Parses the full `CORE_V1` grammar (including nominal
  `where` refinements and optional `requires`/`ensures`) and reports all
  semantic/contract obligations as `not_run`.
- **M02 (`T020`–`T024`):** Resolves modules/symbols, type-checks nominal types and
  First-Class Nominal Refinement Types (`PositiveInt`, `NonNegativeInt`,
  `NonEmptyString`, `SanitizedString`, `type Name = Base where ...;`, `R::try_from`),
  assigns `sym_` IDs, and executes programs via `wolio run`. Declarative `effects`,
  `dependencies`, `errors`, and `intent` clauses are parsed and allowed in M02
  (static set verification reported `not_run` until `T031`). Optional clauses remain `not_run` during ordinary execution; `T030` adds their
  well-formedness checks and fuzz-only evaluation.
- **M03 (`T030`–`T034`):** Enables full V1 optional `requires`/`ensures` evaluation
  and Adversarial Property Fuzzing (`T030`, `T032`), plus static `errors`/`effects`/`dependencies`
  set enforcement (`T031`).

## Lexical and refinement clarifications

`name` accepts reserved builtin names in reference positions (`Int`, `Result`,
`PositiveInt`, `console`, etc.); it never permits their redeclaration. The
`result` reference is valid only in an `ensures` expression. Lowercase grammar
nonterminal `type` is distinct from the declaration keyword `type`.
`_` in an enum payload pattern explicitly discards that payload; it is not a
wildcard arm. Block expressions allow structured `match` arms.

Refinement expressions are pure and operation-free. A fault or false result in
`R::try_from` returns `RefinementError::ConstraintViolated`; constant construction
fails statically. `SanitizedString` rejects decoded control characters only and
provides no universal injection-safety guarantee. See CONTRACT_DESIGN §9 for
nested nominal construction and independent Critic evidence.

Forward-reservation also protects retired words `in`, `bound`, `invariant` from
reuse. They have no loop grammar. Additional builtin names reserved against
redeclaration from V1 are `RoundingMode`, `Resource`, `Actor`, `ActorRef`, `Reply`,
`ActorError`, `RestartStrategy`, `WitError`, `UInt8`, `UInt16`, `UInt32`, `Int8`,
`Int16`, `Int32`; referencing higher-version builtins in V1 is `WOLIO-FEATURE-001`.

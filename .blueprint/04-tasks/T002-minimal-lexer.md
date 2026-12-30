`.blueprint/04-tasks/T002-minimal-lexer.md`
# T002: Implement lexer for minimal source slice and V1–V3 keyword reservation

| Field | Value |
|---|---|
| Milestone | `M01` |
| Priority | `P0` |
| Depends on | T001 |
| Blocks | T003 |
| Acceptance families | FRONT (lexical cases) |
| Bounded areas | lexer crate (`crates/wolio-lexer`), shared diagnostic values |
| Execution status | `.execution/task-status.md` (sole source) |
| Report | `.execution/reports/T002.md` |

## Objective
Tokenize the complete `CORE_V1` lexical vocabulary and reserve all V1, V2, and V3
keywords with deterministic zero-based UTF-8 byte spans and structured errors.

## Authority
- Normative: [CORE_V1.md](../02-specifications/language/CORE_V1.md), [INTERFACE_CONTRACTS.md](../02-specifications/INTERFACE_CONTRACTS.md) (lexical and binding clarifications), [EVIDENCE_MODEL.md](../02-specifications/verification/EVIDENCE_MODEL.md) (spans, codes)
- Decision: [ADR-008](../01-architecture/decisions/ADR-008-multi-version-anti-workaround-roadmap.md)
- Acceptance: [ACCEPTANCE_MATRIX.md](../05-quality/ACCEPTANCE_MATRIX.md) `FRONT`, [DEFINITION_OF_DONE.md](../05-quality/DEFINITION_OF_DONE.md)

## Self-contained implementation context
- **Punctuation & operators:** `;`, `,`, `:`, `::`, `.`, `(`, `)`, `{`, `}`, `[`, `]`, `->`, `=>`, `=`, `==`, `!=`, `<`, `<=`, `>`, `>=`, `+`, `-`, `*`, `/`, `%`, `!`, `&&`, `||`.
- **V1 active keywords (23):** `module`, `import`, `pub`, `type`, `record`, `enum`, `operation`, `where`, `requires`, `ensures`, `effects`, `dependencies`, `errors`, `intent`, `implementation`, `test`, `for`, `let`, `if`, `else`, `match`, `true`, `false`.
- **V2 & V3 forward-reserved keywords (38):**
  - V2 (14): `stream`, `Stream`, `NonEmptyList`, `Page`, `Pair`, `predicate`, `List`, `Map`, `Set`, `Decimal`, `UInt`, `Bytes`, `format`, `fn`.
  - V3 (21): `secret`, `Secret`, `resource`, `transaction`, `modifies`, `old`, `property`, `std`, `actor`, `receive`, `spawn`, `send`, `ask`, `supervise`, `wit`, `wasi`, `schema`, `sandbox`, `with`, `foreign`, `with_mock`.
  - Retired (3): `in`, `bound`, `invariant`.
  (Tokenize as reserved keywords so parser/binder rejects their use as identifiers in V1 with `WOLIO-SYNTAX-001`.)
- **Literals:**
  - `integer`: ASCII `[0-9]+` (no `_` separators; `-` is a separate unary operator token).
  - `string`: `"..."` with JSON escapes (`\"`, `\\`, `\/`, `\b`, `\f`, `\n`, `\r`, `\t`, `\uXXXX` including valid UTF-16 surrogate pairs decoded to one Unicode scalar; unescaped `U+0000`..`U+001F` and unpaired surrogates fail with `WOLIO-SYNTAX-001`).

## Scope
In scope: the complete `CORE_V1` lexical vocabulary and V1–V3 keyword reservation in `crates/wolio-lexer`.

Out of scope (owner):
- Grammar, precedence and integer-literal range in context (T003).
- CLI output envelopes (T004); semantic validation (T020 onward).

## Normative requirements
- Source is UTF-8; invalid UTF-8 is rejected with `WOLIO-SYNTAX-001` (CORE_V1, ACCEPTANCE_MATRIX).
- Identifiers are ASCII `[A-Za-z_][A-Za-z0-9_]*`, case sensitive; all V1 active keywords and V2/V3 forward-reserved keywords are reserved in every position (CORE_V1, INTERFACE_CONTRACTS).
- `//` comments end at newline; no block comments (`/* */`). CRLF and LF are whitespace (INTERFACE_CONTRACTS).
- Spans are zero-based original UTF-8 byte offsets, `start` inclusive, `end` exclusive (EVIDENCE_MODEL, INTERFACE_CONTRACTS). All lexical errors emit `WOLIO-SYNTAX-001`.

## Acceptance criteria
- [ ] Valid minimal examples tokenize deterministically
- [ ] Invalid characters produce structured `WOLIO-SYNTAX-001` diagnostics
- [ ] All V1 active keywords and V2/V3 forward-reserved keywords are distinguished from ordinary identifiers
- [ ] Unicode strings, surrogate pairs, and CRLF inputs yield exact original UTF-8 byte spans
- [ ] Invalid UTF-8, invalid token, unescaped control character, unpaired surrogate, invalid escape, and unfinished string are rejected with `WOLIO-SYNTAX-001`
- [ ] Common gates in EXECUTION_CONTRACTS pass; report written

## Verification
```bash
cargo test -p wolio-lexer
cargo fmt --all -- --check
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace
```
Evidence: `.execution/reports/T002.md`

## Dependencies and open items
- Depends on: T001; blocks: T003.
- Open: none.

Additional future builtin names reserved against redeclaration from V1 (14):
`RoundingMode`, `Resource`, `Actor`, `ActorRef`, `Reply`, `ActorError`, `RestartStrategy`, `WitError`, `UInt8`, `UInt16`, `UInt32`, `Int8`, `Int16`, `Int32`. Higher-version use is WOLIO-FEATURE-001; redeclaration
is WOLIO-RESOLVE-001. Retired in/bound/invariant remain reserved without loop
grammar. The canonical inventory is CORE_V1; active uses in grammar reference
positions do not permit binding these names.

## Session 11 contract completeness and boundary summary (`ADR-020` / `ADR-025`)

- **Implementing owner:** `T002` (`crates/wolio-lexer`, consuming leaf types in `crates/wolio-diagnostics`).
- **Excluded owner:** Grammar/precedence/integer-range parsing (`T003`), CLI envelopes (`T004`), semantic resolution/redeclaration checks (`T020`), and V2/V3 syntax activation (`T204`, `T303`).
- **Semantic scope:** Deterministic UTF-8 lexing of all `CORE_V1` tokens, 23 active V1 keywords, 38 forward-reserved V2/V3/retired keywords (`C28-02` reconciled: 14 V2 + 21 V3 + 3 retired), 14 future builtin names, JSON string escapes/surrogate pairs, and zero-based UTF-8 byte spans.
- **Diagnostic/response:** Emits Tier 0 fatal `WOLIO-SYNTAX-001` on lexical errors; `WOLIO-FEATURE-001` and `WOLIO-RESOLVE-001` apply downstream for higher-version use or redeclaration.
- **Evidence:** Lexer unit tests and `FRONT` lexical conformance fixture results with exact byte-span transcripts recorded in `.execution/reports/T002.md`.
- **Positive acceptance:** Valid `CORE_V1` tokens, Unicode strings, UTF-16 surrogate pairs, and CRLF/LF inputs yield identical deterministic token streams and zero-based UTF-8 byte spans.
- **Negative acceptance:** Invalid UTF-8, invalid characters/escapes, unescaped control chars (`U+0000`..`U+001F`), unpaired surrogates, unfinished strings, and reserved keywords in identifier positions fail with `WOLIO-SYNTAX-001`.
- **Limitations:** Lexical tokenization only (`A01`); does not validate AST grammar, integer magnitude under unary `-`, type/contract safety, or runtime execution.
- **External prerequisites:** Accepted Revision 3.0 baseline and completed `T001` workspace skeleton (no external runtime or solver prerequisites).
- **Dependency:** Depends on: `T001`; blocks: `T003`.
- **Authority & live status:** Retains all normative authorities cited above plus [ADR-025](../01-architecture/decisions/ADR-025-roadmap-task-contracts-and-revision-3-migration.md). Live status remains solely in `.execution/task-status.md` (not promoted to `READY` by this contract summary).

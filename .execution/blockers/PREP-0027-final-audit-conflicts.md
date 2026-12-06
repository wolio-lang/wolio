# PREP-0027 — Final adversarial documentation conflicts

Discovered 2026-12-05 in WOLIO-BLUEPRINT-RESTRUCTURE Session 12, guide v2.
This is a documentation finding, not a task-status ledger or runtime result.

## D12-01 — V2 distribution contradicts current language and review authority

[T216](../../.blueprint/04-tasks/T216-v2-release-distribution.md), Self-contained
implementation context, requested release notes describing `bounded loops` and
clean-install execution `using bounded for loops`. Its Normative requirements
treated review records `in .wolio-log/` as the release gate. In contrast:

- [CORE_V2 §2](../../.blueprint/02-specifications/language/CORE_V2.md) rejects
  legacy loop syntax and defines finite pure streams.
- [ASSURANCE_PROTOCOL_V4, Publication](../../.blueprint/02-specifications/protocol/ASSURANCE_PROTOCOL_V4.md)
  makes generator-writable `.wolio-log/` a mirror; protected controller disposition
  is authoritative. [RELEASE_CRITERIA](../../.blueprint/05-quality/RELEASE_CRITERIA.md)
  requires the current evidence tuple and protected review state.
- [INTERFACE_CONTRACTS, CLI](../../.blueprint/02-specifications/INTERFACE_CONTRACTS.md)
  defines no `wolio release` command, although older active release prose named it.

Resolution: ADR-014 C12-01 reconciles T216, release/protocol wording, acceptance
and navigation/migration mirrors with these existing owners. No language, schema,
task dependency, new release command or live state changes. Expected acceptance
is A12-01; no clean-install or release test was executed.

## D12-02 — Unresolved clamp fault and execution-mode contract

Exact conflicting sources:

| Source | Active rule |
|---|---|
| [T304, Self-contained context / std::math](../../.blueprint/04-tasks/T304-std-string-math-modules.md) | `clamp(x: Int, lo: Int, hi: Int) -> Int` has `requires lo <= hi;` and faults with `WOLIO-CONTRACT-002` for `lo > hi`. Normative requirements and rejection acceptance repeat that unqualified abort. |
| [CONTRACT_DESIGN §4](../../.blueprint/02-specifications/CONTRACT_DESIGN.md) | Optional requires/ensures are never evaluated by ordinary run/test/production builds; CONTRACT-002 is a nested-call failure in adversarial fuzz mode only. |
| [DIAGNOSTIC_SPEC, Session 3 mode rules](../../.blueprint/02-specifications/verification/DIAGNOSTIC_SPEC.md) and [EVIDENCE_MODEL registry](../../.blueprint/02-specifications/verification/EVIDENCE_MODEL.md) | CONTRACT-002/003/004 optional-clause failures belong to the fuzz harness; there is no registered production clamp exception. |
| [CORE_V3 §3](../../.blueprint/02-specifications/language/CORE_V3.md) / [IMPLEMENTATION_SPECIFICATION_V3 §3.2](../../.blueprint/03-implementation/IMPLEMENTATION_SPECIFICATION_V3.md) | Name the pure std operations but supply no replacement ordinary-mode invalid-range rule that resolves the contradiction. |

Counterexample design: call `std::math::clamp(5, 10, 2)` in ordinary run, ordinary
test, production native execution, a fuzz target, and a nested fuzz call. A task
implementer cannot decide whether to execute an optional precondition in production,
emit a fuzz-only code there, or invent a different invalid-range result.

Stop implementation decisions depending on this rule under DOCUMENT_AUTHORITY §3
and EXECUTION_CONTRACTS §2. Independent audit continues; all Tnnn states remain
unchanged. This conflict is still unresolved at Session-12 exit. T304's open-items
pointer exposes it; no conflicting behavioral sentence is silently reinterpreted.

Required amendment: the language/standard-library contract owner must define the
invalid-range behavior and diagnostic in each mode, distinguish any mandatory
builtin guard from optional clauses, and reconcile CORE_V3, CONTRACT_DESIGN,
DIAGNOSTIC_SPEC/EVIDENCE_MODEL, implementation V3, T304 and V3-STD/native fixtures
in one ADR/compatibility package. A typed result or a separately defined intrinsic
guard are alternatives, not adopted behavior. Neither may weaken ordinary
refinement/arithmetic safety or reuse CONTRACT-002 with an unstated new meaning.
Record signature/diagnostic compatibility and interpreter/native parity before
closing this finding. This is a technical amendment, not a request for the owner
to write compiler predicates or review generated code.

The older PREP-0017/0020/0023 and PREP-0026 conflicts have candidate resolution
addenda and are not reopened by their historical discovery text.

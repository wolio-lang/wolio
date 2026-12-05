# Current state

2026-12-05: [PREP-0018](reports/PREP-0018.md) completes Session 3 of
`WOLIO-BLUEPRINT-RESTRUCTURE` (guide version 2) as non-normative requirement/
decision preparation. It proposes persistent requirement and logical-root identity
separate from `sym_` declarations, one protected project-policy input referenced by
the manifest, bounded three-valued applicability, separate selection/default,
validity/authority, enforcer, evidence and gate dimensions, and lifecycle rules for
delegation, conflict, default drift and revocation. Transfer, pure-interest,
library-without-main, missing implementation, invalid choice and uncertain
applicability controls are traced. No `.blueprint/` authority, baseline acceptance,
task readiness or implementation status changed; T001 remains `BLOCKED`. Sesi 4 is
the next handoff for Assurance Contract representation/composition. No compiler,
runtime or transaction validation was run; user changes remain preserved.

2026-12-05: [PREP-0017](reports/PREP-0017.md) completes Session 2 of
`WOLIO-BLUEPRINT-RESTRUCTURE` (guide version 2) as non-normative architecture
preparation. It maps six layers and their authority/enforcement boundaries,
proposes a local contract-metadata subset before full package management, compares
three delivery options, and traces payment planning through live adapter gates.
User-defined generics/interfaces, data-sized effectful batches, and service/resource
lifetime remain expressivity gaps for Session 9. Legacy crate scopes in
T070/T306/T310 are recorded in a [conflict report](blockers/PREP-0017-task-crate-placement.md)
for coordinated amendment. Session 3 is the next handoff. Active revision 2.1,
baseline acceptance, and implementation readiness are unchanged; no compiler or
runtime validation was run. Existing user and Session 1 changes remain preserved.

2026-12-05: [PREP-0016](reports/PREP-0016.md) completes Session 1 of
`WOLIO-BLUEPRINT-RESTRUCTURE`. The audit confirms that language, evidence,
mutation trust, and release/deployment boundaries are already specified, and
records three cross-layer design gaps for later sessions: a canonical
requirement/decision/applicability model, a minimum library/framework assurance
contract surface, and AI business-question/decision transport. A payment transfer
walkthrough shows that the workflow benefit should be tested earlier while
Decimal/adapter/transaction mechanics remain owned by their V2/V3 tasks. No active
normative rule, baseline acceptance, or task readiness changed; T001 remains
`BLOCKED`, and no implementation or validation run has started. User changes to
`WOLIO-BLUEPRINT-SESSION-PROMPTS.md` and the untracked session guide remain
preserved.

2026-12-04: [PREP-0015](reports/PREP-0015.md) completes Session 6's final
cross-layer audit. Revision 2.1 is ready for owner review and remains unfrozen.
The audit corrected one gate-ordering conflict: T311 accepts interpreter and
supporting resource-adapter transaction evidence, while T314 owns full CORE_V3
native differential parity after M15 dependencies. No semantic feature or task
status changed; T001 remains `BLOCKED`, and no implementation or validation run
has started.

2026-12-04: [PREP-0014](reports/PREP-0014.md) completes Session 5's Context Spine and compatibility amendment. The active blueprint is revision 2.1: Context Spine schema version 2 is a generated root index plus deterministic per-module detail files with no fixed token limit; generation identity binds snapshot, schema, and detail hashes, while publication is atomic and partial/mixed/stale output is rejected. Generated context is rebuildable technical output, excluded from its own source hash, and does not assert evidence or business meaning. Language, JSONL protocol, spine schema, runtime ABI, and persisted-data schema are separate compatibility axes with no automatic migration or stable ABI claim. Owner baseline acceptance remains pending; no compiler implementation or task execution has started.


2026-12-03: [PREP-0013](reports/PREP-0013.md) completes Session 4's systems/AI extension
boundary amendment. PREP-0012 completes Session 3's financial semantics and
failure-boundary amendment. The prior active blueprint was revision 2.0:
banking and
fintech are the immediate priority; routine manual review of generated code is not
the intended workflow; assurance claims are scoped to named obligations and
evidence; userspace services above an OS are a future direction; kernel, driver,
bare-metal, and tensor/GPU compilation are not claimed. Existing language versions
and syntax remain intact while the financial and systems/AI boundaries are amended. Evidence now binds policy/oracle, dependency,
toolchain, adapter, input and snapshot provenance; mutation acceptance, toolchain
release, and financial deployment remain separate. Financial values remain unitless
`Decimal` plus explicit currency/policy inputs; ledger balance needs a production
enforcer; transaction outcomes distinguish rollback and commit uncertainty;
retry/deduplication and persisted replay require explicit identity/version rules.
Context Spine schema details are
deferred to the dedicated amendment. PREP-0013 records the systems/AI boundary
amendment; Session 5 remains the Context Spine handoff. Owner baseline acceptance remains pending.

2026-12-03: [PREP-0011](reports/PREP-0011.md) completes Session 2's verification
and release-boundary amendment. It is superseded as the current handoff by
PREP-0012, while its assurance decisions remain active.

2026-12-03: [PREP-0010](reports/PREP-0010.md) completes Session 1's foundation
and product-boundary amendment. It is superseded as the current handoff by
PREP-0011, while its product scope decisions remain active.

2026-12-03: [PREP-0009](reports/PREP-0009.md) records the owner's clarified Context
Spine direction: automatically generated technical facts, a root index with
per-module detail files, and no fixed 2,000-token limit. It supersedes the broader
business/session-context proposal in [PREP-0008](reports/PREP-0008.md). These are
non-normative design records; revision 2.1 has not been owner-accepted and no compiler
implementation or owner baseline acceptance is asserted.

2026-12-02: documentation preparation only. ADR-010 Session 4 defines semantic
root-cause diagnostics, safe auto-prune, orphan/spine integrity checks, schema
provenance and two-stage unit/live integration evidence. Affected task contracts,
protocol and quality gates are synchronized. Session 3 edits are preserved.
The report is [PREP-0006](reports/PREP-0006.md); task status is exclusively in
[task-status.md](task-status.md).

Owner baseline acceptance remains pending in `baseline-acceptance.md`, updated to
identify revision 2.1 without recording acceptance.
There is no Cargo workspace, compiler,
interpreter, executable conformance suite or measured benchmark. Documentation
checks do not constitute compiler/runtime validation. No T001 execution follows.

Session 5 reconciliation is recorded in [PREP-0007](reports/PREP-0007.md).
Owner acceptance must now be recorded in baseline-acceptance.md before T001.

## Prior preparation snapshot (historical, 2026-11-14)

The record below predates ADR-010 and is retained as preparation history. Its
keyword counts, C-FFI/loop/mock descriptions and proposed next step are superseded
by the current language amendment; it is not current execution authority.

Historical snapshot (2026-12-03 before PREP-0010): design and preparation only;
Revision 1.6 was a freeze candidate.
No Cargo workspace, compiler, interpreter, executable conformance suite, or
benchmark result exists yet.

Revision 1.5 (`PREP-0004`) completed:
- Extended V1 forward-reserved keywords to 23 (adding `with_mock`, `where`, `fn`, `foreign`)
  to guarantee zero cross-version collision for V2/V3 systems capabilities.
- Resolved LLM JSON-AST paradox in `MUTATION_SCHEMA_V1` and `LOCAL_PROTOCOL_V1` by
  allowing canonical Wolio code snippet strings (`code: string`) parsed server-side by
  `wolio-parser` into validated AST diffs, eliminating manual JSON-AST hallucination.
- Added scalar boundary and property fuzzing in M03 (`wolio verify --fuzz`) with
  `WOLIO-VERIFY-002` to defeat AI test-overfitting and hardcoding on scalar types in V1.
- Rescoped V1 M06 evaluation to a 10-task Contract & Protocol Benchmark (200 runs),
  formally scheduling the 24-task algorithmic benchmark matrix for V2 M11 (`T215`).
- Consolidated compiler middle-end into `crates/wolio-semantic` (submodules `resolver`,
  `types`, `graph`, `contracts`, `effects`, `analyzer`), reducing workspace crates from
  19 to 14 and eliminating cyclic/inverted dependency hazards across V1, V2, and V3.
- Pinned native lowering in `wolio-codegen` to verified textual LLVM IR (`.ll`) emission
  and `clang` compilation, eliminating brittle Cargo `llvm-sys` / `inkwell` C++ build risks.
- Standardized conformance fixture header directives (`// @mode:`, `// @expect-status:`,
  `// @expect-code:`) across all `tests/conformance/` fixtures.
- Registered all non-normative overview files in `DOCUMENT_AUTHORITY.md` and designated
  `04-tasks/Tnnn-*.md` as sole normative authority for all tasks.
- Completed V2 blueprint specification (`CORE_V2.md`, `IMPLEMENTATION_SPECIFICATION_V2.md`,
  `T201`–`T216`): Pratt turbofish syntax (`List::empty::<T>()`), checked bitwise operations
  (`bit_and`..`bit_not`), exact decimal with audited rounding modes (`Decimal::mul_round`),
  architecture policy linting (`[architecture]`), and 960-run algorithmic benchmark (`T215`).
- Completed V3 blueprint specification (`CORE_V3.md`, `IMPLEMENTATION_SPECIFICATION_V3.md`,
  `T301`–`T319`): Capability-gated FFI (`foreign type`, `foreign operation`, `[foreign] allowed_libraries`,
  `Foreign::Call`), fixed-width integers (`UInt8`..`UInt32`, `Int8`..`Int32`), linear resource acquisition
  deadlock resolution (`Resource::acquire::<T>(...)` / `Resource::mock::<T>()`), and expanded M14 with
  tasks `T316`–`T319` (19 total V3 tasks).

Next: owner review/acceptance of the Revision 2.1 baseline in
`.execution/baseline-acceptance.md`, then `T001`.

`.blueprint/03-implementation/DELIVERY_POLICY.md`
# Delivery, toolchain, and cross-version bug-fix policy

## 1. Platform and toolchain pinning

Rust/Cargo implements the compiler; Linux x86_64 is the V1–V3 supported platform.
Other platforms are best-effort until added with CI. `T001` selects the
then-current stable Rust release, records its exact version in
`rust-toolchain.toml`, commits `Cargo.lock`, and uses GitHub Actions on a pinned
runner image. No floating version is permitted in recorded release evidence.
`M05` similarly pins a supported LLVM major and exact build/container digest
before backend implementation.

## 2. Interpreter-first and verified native lowering

Typed semantic expressions execute sequentially in `wolio-runtime` with checked
arithmetic and nominal refinement checks. A host Rust panic is an internal compiler failure
(exit code `3`), never a language `Result`.

`M05` lowers the same checked semantics into typed SSA-like IR with explicit
blocks, branches, calls, constructors, tags, arithmetic guards, nominal
refinement boundary checks, and fuzz-only optional contract checks (plus V2 structured finite-stream regions and V3 WASI component / Actor supervision regions). The IR
verifier rejects ill-typed edges and missing terminators. Only the
verifier may construct the opaque `VerifiedWolioIr` input accepted by codegen. It
binds immutable IR to the snapshot and completed static checks; transformed IR
must be reverified. Runtime arithmetic and refinement guards remain mandatory in
release builds. `run` and
`test` use the interpreter by default; `build` explicitly invokes native codegen.
`wolio-codegen` emits verified textual LLVM IR (`.ll`) and compiles to native
binaries via the pinned `clang` toolchain (linking with `libwolio_runtime.a`),
ensuring hermetic reproducibility without Cargo `llvm-sys` FFI build failures.
LLVM/clang is a backend target, not the language semantic authority. Backend target
capabilities and unsupported features are explicit; no meaning-changing fallback is
allowed. Every transform must preserve effects, faults, refinement checks, evaluation
order, and observable behavior. Structural IR validation, differential/equivalence
fixtures, and semantic-preservation proofs are separate evidence methods. Differential
fixtures comparing interpreter and native execution are the release gate for the
selected target. Immutable heap
values use reference counting initially (with copy-on-write optimization for
`List`/`Map` in V3 `M12`); no pointer identity is exposed.

## 3. Cross-version Bug-Fix & Regression Gate Policy (`V1 -> V2 -> V3`)

To prevent technical debt and regressions as Wolio evolves from V1 (`CORE_V1.md`)
to V2 (`CORE_V2.md`) and V3 (`CORE_V3.md`):

1. **Dedicated Inter-Version Stabilization Milestones:**
   - `M08` (`T201`–`T203`) is a mandatory **V1 Bug-Fix & Regression Gate** before
     any V2 language feature (`M09`) can be implemented.
   - `M12` (`T301`–`T303`) is a mandatory **V2 Bug-Fix, Memory & Performance Gate**
     before any V3 standard library or stateful feature (`M13`) can be implemented.
2. **Regression-First Bug Protocol (`BUG-nnnn`):**
   - Every compiler, runtime, protocol, or tooling defect discovered during
     milestone execution or benchmark campaigns (`M03`, `M06`, `M11`, `M15`) is
     recorded in `.execution/reports/BUG-nnnn.md`.
   - Every bug fix MUST first add a minimal failing conformance fixture under
     `tests/conformance/regressions/BUG-nnnn/` that reproduces the defect, then
     fix the implementation without weakening any existing contract or acceptance
     case.
   - All `tests/conformance/regressions/**` fixtures run in CI on every subsequent
     task across V1, V2, and V3.
3. **Strict Upward Version Isolation:**
   - Upgrading the compiler binary to V2 or V3 must never change the behavior,
     diagnostics, or `sym_` hashes of a project declaring `[language] version = "1"`
     in `wolio.toml`.

## 4. Manifest, versions, and M07 services

Use `[package] name/version`, `[language] version = "1" | "2" | "3"`, and
`[entrypoint] module/operation`. `[module] path` is required only for published
Git packages. Compiler, language, diagnostic schema, protocol, and package
versions are independent. Unsupported major versions fail explicitly
(`WOLIO-FEATURE-001`).

Release artifacts: Linux x86_64 `.tar.gz`, SHA-256 checksums, exact toolchain/lock
metadata, license, and release notes. `install --locked --offline` never resolves
new versions or accesses the network.

Toolchain release evidence is bound to the source/dependency, manifest/lockfile,
policy/oracle, adapter, compiler/runtime/backend and input snapshot. A changed
member invalidates dependent evidence. Releasing the Wolio toolchain is separate
from accepting a source mutation and from deploying a banking or fintech
application; deployment remains an owner/operator decision outside compiler and
release checks.

Formatter (`wolio fmt`) parses and prints canonical syntax, preserves `//`
comments, uses four-space indentation and LF, is idempotent, and verifies that
all `sym_` declaration IDs and clause identities are unchanged after formatting.
LSP (`wolio lsp`) supports `initialize`/`shutdown`, incremental document updates,
diagnostics, hover, definition, references, and version-checked workspace rename
using the shared semantic snapshot model without writing unsaved buffers to disk.

## Session 3 execution-mode and lowering constraints

Optional requires/ensures/old evaluation belongs only to adversarial fuzz mode;
production/interpreter/native execution always retains nominal refinement and
arithmetic checks. Stream callbacks are pure and acyclic; reject effectful calls
with WOLIO-CONTRACT-001. SIMD/fusion is optional and must preserve source order,
short-circuiting and first-fault behavior; scalar lowering is the fallback.


## 5. Compatibility axes and generated context (Session 5)

Language profile version, JSONL protocol/mutation schema version, Context Spine schema
version, runtime ABI version, and persisted-data schema/encoding version are independent.
A toolchain upgrade must select the declared language profile and reject unsupported
constructs; it must not silently reinterpret an older protocol, spine, ABI, or persisted
record. Runtime/ABI compatibility is target and adapter scoped; no stable ABI promise is
made by the language baseline. Persisted replay requires an explicit schema/encoding and
migration or replay rule; automatic data migration is not provided.

The Context Spine schema version 2 is generated from the shared semantic model as a root
index plus per-module details. The complete set is bound to one source snapshot and
generation ID, is excluded from its own hash, and is published atomically. A missing,
malformed, mixed, tampered, stale, or unsupported generation is rejected or marked stale
according to the protocol; it never becomes successful evidence by existence alone.

## 6. Systems and AI extension boundary

The semantic model remains independent of LLVM and MLIR. Structured operations such
as finite streams retain their source order, effect/fault/refinement obligations,
and first-fault behavior until lowering accounts for them. Runtime/ABI adapters must
state ownership, lifetime, release/drop, errors, target capability, and quotas;
cleanup or quota failures are observable evidence. Current WASI/WIT interop does not
provide native OS or GPU access. A future tensor/numeric path requires a concrete
workload, target, representation, conversions, determinism, and acceptance owner.

## Revision 3.0 candidate assurance delivery

Use EXECUTION_TRUST_V1 before all generated execution and EVIDENCE_MODEL schema 2
for adopted assurance claims. Keep M03 local/provisioned workflow, M04 authority/
dialogue, V2 numeric policy and V3 supporting adapter/runtime scopes distinct.
Toolchain packaging is G4; application deployment is G5 with separate operator
policy/environment authority. T074/T216/T315 do not become deployment controllers.
The new requirement/contract schemas cannot enable unsupported targets or hidden
host loops, and missing prerequisites never become simulated evidence.

## Session 9 unified evidence envelope and five industrial release gates (`ADR-023`)

Under [ADR-023](../01-architecture/decisions/ADR-023-evidence-envelope-release-gates-and-industrial-acceptance.md)
and [EVIDENCE_AND_RELEASE_ACCEPTANCE](../02-specifications/verification/EVIDENCE_AND_RELEASE_ACCEPTANCE.md):

1. **Coordinated schema axis preservation:** Closed `policy: 1, contract: 1,
   evaluator: 1, evidence: 2` remains intact for core non-formal claims
   (`S3-13`, `C47-01`), while coordinated `policy: 2, contract: 2, evaluator: 2,
   evidence: 3` (`[assurance] consumer_schema = 2`, negotiated via
   `ASSURANCE_PROTOCOL_V4`) serializes the 18-field `wolio.evidence-envelope`
   (`schema_version: 3`), 24-cause `invalidation_causes`, mandatory non-empty
   `limitations`, and `M07-F` formal receipts (`wolio.checked-ir.v1`,
   `wolio.spo.v1`, `wolio.assurance-artifact.v1`, `wolio.verifier-receipt.v1`).
2. **Standardized release bundle & five non-substitutable gates:** V1 (`T074`),
   V2 (`T216`), and V3 (`T315`) `toolchain_release` (`G4-TOOLCHAIN`) archives
   include `RELEASE_EVIDENCE.json` (`wolio.release-gate-receipt.v1`) alongside
   the Linux x86_64 `.tar.gz`, `SHA256SUMS`, `TOOLCHAIN.json` (zero floating
   versions), `LICENSE`, and `RELEASE_NOTES_Vn.md`, validating `POST_REVIEW`
   dispositions exclusively from the protected `T046` controller (`C47-02`).
   `G4-TOOLCHAIN`, Git-native `G4-PACKAGE` (zero `wolio publish` CLI),
   `generated_application_acceptance` (`G2`/`G3`), `production_adapter_activation`
   (`G5-ADAPTER`), and `financial_deployment` (`G5-FINANCIAL`) remain strictly
   non-substitutable, and none ever opens solely on `cargo test`, compiler pass,
   fuzz pass, schema pass, Critic agreement, or plausible-looking code.

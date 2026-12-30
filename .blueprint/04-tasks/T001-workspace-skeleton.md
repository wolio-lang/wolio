`.blueprint/04-tasks/T001-workspace-skeleton.md`
# T001: Establish Rust workspace and crate skeleton

| Field | Value |
|---|---|
| Milestone | `M01` |
| Priority | `P0` |
| Depends on | owner acceptance of the revision 3.0 candidate baseline |
| Blocks | T002 |
| Acceptance families | common gates (ACCEPTANCE_MATRIX) |
| Bounded areas | repository root manifests, toolchain/CI configuration, M01 crate skeletons |
| Execution status | `.execution/task-status.md` (sole source) |
| Report | `.execution/reports/T001.md` |

## Objective
Create the minimal buildable Rust workspace and crate boundaries for the M01
vertical slice, without implementing language behavior.

## Authority
- Baseline: [DOCUMENT_AUTHORITY.md](../DOCUMENT_AUTHORITY.md), [BASELINE-V1.md](../BASELINE-V1.md)
- Toolchain & Crates: [DELIVERY_POLICY.md](../03-implementation/DELIVERY_POLICY.md), [IMPLEMENTATION_SPECIFICATION_V1.md](../03-implementation/IMPLEMENTATION_SPECIFICATION_V1.md)
- Acceptance: [ACCEPTANCE_MATRIX.md](../05-quality/ACCEPTANCE_MATRIX.md) common gates, [DEFINITION_OF_DONE.md](../05-quality/DEFINITION_OF_DONE.md)

## Self-contained implementation context
- **M01 workspace crates to create at `T001`:**
  1. `crates/wolio-diagnostics`: zero-dependency leaf crate holding `Span { start: usize, end: usize }`, `Diagnostic`, `EvidenceRecord`, error codes, and JSON envelope types.
  2. `crates/wolio-ast`: depends only on `wolio-diagnostics`.
  3. `crates/wolio-lexer`: depends only on `wolio-diagnostics`.
  4. `crates/wolio-parser`: depends on `wolio-lexer`, `wolio-ast`, `wolio-diagnostics`.
  5. `crates/wolio-cli`: binary crate `wolio` depending on `wolio-lexer`, `wolio-parser`, `wolio-ast`, `wolio-diagnostics`.
- **Standard Conformance Test Directory:** Create root `tests/conformance/` directory layout anticipating standard fixture comment headers (`// @mode: ...`, `// @expect-status: ...`, `// @expect-code: ...`).
- Do **not** create stub crates for M02–M07 at `T001`.

## Scope
In scope:
- Repository root `Cargo.toml` workspace manifest and only the M01 crates above.
- `rust-toolchain.toml` with the exact then-current stable Rust version,
  tracked `Cargo.lock`, `rustfmt` and `clippy` components.
- GitHub Actions workflow (`.github/workflows/ci.yml`) on a pinned Linux x86_64
  runner image running the common gates.

Out of scope (owner):
- Tokenization (T002), grammar/AST (T003), CLI behavior and diagnostics (T004).
- Crates for later milestones; create them only when their task needs them.
- LLVM or any native backend dependency (T051).

## Normative requirements
- Linux x86_64 is the supported V1 platform; no floating tool version in
  recorded release evidence (DELIVERY_POLICY).
- Dependency arrows: `wolio-parser` -> `wolio-lexer`/`wolio-ast`; diagnostics
  are shared low-level data; no dependency cycles; LLVM is not a dependency of
  frontend/interpreter-only builds (DELIVERY_POLICY, IMPLEMENTATION_SPECIFICATION_V1).

## Acceptance criteria
- [ ] `cargo check --workspace` succeeds
- [ ] `cargo test --workspace` succeeds
- [ ] Dependency direction follows the architecture rules
- [ ] No unrelated files are modified
- [ ] Exact stable Rust version pinned; `rustfmt`/`clippy` installed; `Cargo.lock` tracked
- [ ] CI runs the common ACCEPTANCE_MATRIX checks on a pinned Linux environment
- [ ] Selected crate layout and Rust version recorded in the report

## Verification
```bash
cargo check --workspace
cargo fmt --all -- --check
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace
```
Evidence: `.execution/reports/T001.md`

## Dependencies and open items
- Depends on: owner acceptance recorded in `.execution/baseline-acceptance.md`; blocks: T002.
- Execution prerequisites: Rust toolchain installation on the host.
- Open: none.

## Session 11 contract completeness and boundary summary (`ADR-020` / `ADR-025`)

- **Implementing owner:** `T001` (repository root `Cargo.toml`, `rust-toolchain.toml`, `Cargo.lock`, `.github/workflows/ci.yml`, `tests/conformance/` layout, and M01 crate skeletons `crates/wolio-diagnostics`, `crates/wolio-ast`, `crates/wolio-lexer`, `crates/wolio-parser`, `crates/wolio-cli`).
- **Excluded owner:** Tokenization (`T002`), grammar/AST parsing (`T003`), CLI commands/diagnostics (`T004`), M02–M07 core crates (`T020`–`T074`), optional `crates/wolio-assurance` (`T075`–`T079`), and LLVM codegen (`T051`).
- **Semantic scope:** Minimal compilable M01 Rust workspace skeleton enforcing the acyclic crate DAG (`wolio-diagnostics` leaf, `wolio-parser -> wolio-lexer/wolio-ast`, zero LLVM dependency) and pinned Linux x86_64 CI gates.
- **Diagnostic/response:** No new `WOLIO-*` diagnostic code is emitted; `crates/wolio-diagnostics` defines only the leaf skeleton types (`Span`, `Diagnostic`, `EvidenceRecord`, envelope stubs).
- **Evidence:** Common Rust gate transcripts (`cargo check`, `fmt`, `clippy`, `test`), pinned toolchain version, crate-DAG verification, and `Cargo.lock` summary recorded in `.execution/reports/T001.md`.
- **Positive acceptance:** `cargo check --workspace` and `cargo test --workspace` succeed on the pinned Linux x86_64 toolchain; `rustfmt`/`clippy` components installed; `Cargo.lock` tracked; `tests/conformance/` initialized.
- **Negative acceptance:** Rejects cyclic crate dependencies, premature M02–M07/LLVM crate stubs, floating Rust toolchain versions, or unrelated repository modifications.
- **Limitations:** Workspace scaffolding only—provides zero language lexing, parsing, execution, formal proof, or deployment authority; does not record owner baseline acceptance.
- **External prerequisites:** Owner acceptance of the Revision 3.0 candidate baseline recorded in `.execution/baseline-acceptance.md`, plus stable Rust toolchain installation on Linux x86_64.
- **Dependency:** Depends on: owner acceptance of the revision 3.0 candidate baseline; blocks: `T002`.
- **Authority & live status:** Retains all normative authorities cited above plus [ADR-025](../01-architecture/decisions/ADR-025-roadmap-task-contracts-and-revision-3-migration.md). Live status remains solely in `.execution/task-status.md` (not promoted to `READY` by this contract summary).

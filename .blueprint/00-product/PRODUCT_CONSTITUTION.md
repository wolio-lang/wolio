# Wolio Product Constitution (Version 2)

- **Authority status:** Normative constitutional authority for the **Revision 4.0 documentation candidate** (`V1 -> V2 -> V3 -> V4`), registered at the root of [DOCUMENT_AUTHORITY.md](../DOCUMENT_AUTHORITY.md) §2.
- **Lineage & governance closure (`C50-03`):** Promoted and expanded in Session 1 (`2027-01-02`) from the Session 1 historical draft [PREP-0028-product-constitution.md](../../.execution/proposals/PREP-0028-product-constitution.md) (`2026-12-08`, preserved verbatim as audit history), closing the Product Constitution normative-adoption governance item of [C50-03](../../.execution/blockers/PREP-0050-session12-adversarial-audit-conflicts.md) at the Revision 4.0 blueprint candidate level.
- **Pre-freeze separation:** Normative promotion into `.blueprint/00-product/` defines binding architectural and specification authority for the Revision 4.0 candidate; it does **not** record owner baseline acceptance in `.execution/baseline-acceptance.md`, freeze the baseline, promote any live `Tnnn` task status to `READY`, or claim implemented software.

---

## Preamble — What Wolio Is

Wolio is a **Bicameral Proof-Carrying, Content-Addressed, Algebraic-Effect Systems & Enterprise Programming Language** engineered around a single absolute constraint:

> **AI agents author 100% of executable implementation code and 100% of internal mathematical proof artifacts with 0% human code, formula, AST, IR, diff, or assembly review.**

Every conventional programming language and formal verification toolchain assumes a human engineer reads source diffs, inspects types or theorems, audits escape hatches (`unsafe`, `admit`, `assume`, `SPARK_Mode => Off`), or checks lowered C/assembly output. When human technical inspection is zero, any system whose specifications, proof axioms, or safety suppressions live in the same writable space as generated implementation collapses under reward-hacking.

Wolio eliminates that collapse structurally across four generations (`V1` through `V4`)—spanning enterprise financial workflows (`V1`–`V3`) through bare-metal operating-system kernels, device drivers, and constant-time cryptography (`V4`)—under fourteen non-negotiable constitutional articles.

---

## Part I — Bicameral Authority & Zero-Code-Review Firewall

### Article 1 — Zero-Code-Review Firewall (0% Human Technical Inspection)
No product workflow, repair loop, diagnostic response, approval prompt, or release gate in Wolio may ever ask or permit a human to read, inspect, choose, or certify:
1. `.wol` source code, text diffs, AST mutations, or candidate patches;
2. internal refinement predicates, Hoare/dependent formulas, `ghost` code, `lemma` bodies, `proof` scripts, termination `decreases` expressions, or SMT certificates;
3. lowered intermediate representations (`VerifiedWolioIr`, `CheckedWolioIr`, textual LLVM `.ll`) or emitted `riscv64` / `x86_64` machine assembly;
4. waivers for failing, `disproven`, `unknown`, `blocked`, or `not_run` checks; or
5. subjective sign-offs on whether generated code or proofs "look safe."

Technical verification failure leads exclusively to autonomous counterexample-driven repair (`T044` MCTS), deterministic `unsupported` / `configuration_failure` rejection, or a blocked gate. Human code, math, or assembly review is permanently forbidden as a fallback.

### Article 2 — Human Domain, Policy, & Operational Authority Only (Plane 4)
Humans exercise exclusive authority over **Plane 4** decisions:
- business and system objectives, authoritative domain facts, and jurisdiction;
- policy rules (monetary rounding, limits, retention windows `H`, RPO/RTO, hardware partition isolation policies, fault/watchdog recovery policies);
- risk appetite, resource/memory/stack/WCET latency envelopes, and target hardware/platform selection;
- macro-capability, public-compatibility, and distribution consequences (`HUMAN_REQUIRED` and protected `POST_REVIEW` dispositions); and
- production adapter activation and operational deployment authorization (`G5`).

Machine dialogue (`T047` / `T046`) presents strictly deduplicated, bounded, typed choices with explicit operational consequences, reusing valid prior decisions and active scoped delegations (`[AGENT_WORKFLOW_AND_BUSINESS_INTERACTION.md](../02-specifications/protocol/AGENT_WORKFLOW_AND_BUSINESS_INTERACTION.md)`).

### Article 3 — Bicameral Epistemic Isolation & Requirement Survival
Wolio separates software construction into two principal-isolated chambers enforced by OS-level access controls ([ADR-015](../01-architecture/decisions/ADR-015-business-authority-and-machine-trust.md), [EXECUTION_TRUST_V1.md](../03-implementation/EXECUTION_TRUST_V1.md)):
1. **The Protected Specification & Authority Chamber (`P` `T046`, `O`, `E` `T032`, `L`):** Houses persistent requirements (`req_`), expected logical roots (`root_`), protected semantic obligations (`obl_`), adopted policies/decisions (`dec_`), and independent behavioral oracles (`O != A`).
2. **The Untrusted Synthesis Chamber (`A` Generator, `C != A` Adversarial Critic):** Synthesizes `.wol` source, content-addressed `.wolio/cas/` candidates, `ghost`/`lemma`/`proof` discharge attempts, and adversarial `property` falsifiers.

Requirements and obligations **survive implementation mutations**: deleting a function, module, test, CAS hash reference, package dependency, or `wolio.toml` pointer never deletes or weakens a `req_`, `root_`, or `obl_` node ([ADR-017](../01-architecture/decisions/ADR-017-semantic-obligation-model.md), [SEMANTIC_OBLIGATION_MODEL.md](../02-specifications/SEMANTIC_OBLIGATION_MODEL.md)). Only an authenticated Plane-4 `H` policy revision with explicit business/system rationale and append-only predecessor lineage can retire an obligation.

### Article 4 — Formal-to-Business Consequence Witnessing
To prevent top-level formal specification gaming ("the formal specification bottleneck") without asking humans to read formal logic:
- Whenever a new or revised formal obligation (`obl_`) or policy rule is proposed for sealing in `T046`—whether a V2/V3 financial rounding/idempotency rule or a V4 memory-isolation/interrupt-latency/DMA rule—the toolchain MUST machine-derive a **Concrete Witness & Boundary Table** containing:
  1. concrete **admitted positive witnesses** (domain inputs and resulting domain states permitted by `obl_`);
  2. concrete **rejected boundary witnesses** (near-miss edge inputs and hazardous states forbidden by `obl_`); and
  3. plain domain/operational consequences of locking those boundaries.
- The machine must verify consistency between the witness table and the formal `obl_` proposition (including non-vacuity so contradictory `requires false` specs cannot produce valid positive witnesses).
- Humans approve or reject **only** the concrete domain consequences. Once approved, `obl_hash` is cryptographically sealed in `T046`; the AI agent cannot alter or weaken `obl_hash` while authoring internal `ghost`, `lemma`, or `proof` code.

---

## Part II — Deductive, Content-Addressed, & Binary Machine Assurance

### Article 5 — Machine-Authored Deductive Assurance via Minimal Proof Kernel (`wolio-kernel`)
Implementation acceptance is decided exclusively by trusted, principal-separated machine verifiers—never by business overrides or AI self-attestation:
- Deductive proof (`A07`/`A08`) is a **first-class core foundation from V1 onward**, checked by an in-workspace, process-isolated minimal proof kernel (`crates/wolio-kernel`) enforcing **opaque-by-default modular verification** (callers depend solely on callee interface contract hashes, never callee bodies or internal proof scripts).
- External SMT solvers (`Z3`, `cvc5`, etc.) are **untrusted certificate generators outside the core `A08` TCB**: solver `"unsat"` claims are admitted as `proven` if and only if `wolio-kernel` independently replays and validates a complete proof certificate (Alethe/Carcara discipline) with verified premise closure, acyclic lemma dependencies, and non-vacuous domain witnesses.
- AI-authored `ghost` declarations, `lemma`s, `invariant`s, and `proof` blocks must be pure, terminating, free of unverified axioms (`admit`/`assume` in writable source are lexically/semantically banned), and **100% erased prior to code generation**.

### Article 6 — Dual-Projection Content-Addressed Store (`.wol` + `.wolio/cas/`)
Canonical UTF-8 `.wol` source files (`wolio fmt` bijective projection) remain the Git-compatible workspace view, while the authoritative semantic, verification, and MCTS exploration unit is a deterministic Merkle DAG in `.wolio/cas/` (`crates/wolio-cas`) binding:
`(def_hash, sig_contract_hash, obl_hash, proof_cert_hash, lowered_isa_hash)`.
Orphan scripts, unmapped symbols, raw text/regex patches, and tampered Context Spine digests fail closed immediately (`WOLIO-MODULE-001`/`002`, `WOLIO-SPINE-001`). Unchanged `sig_contract_hash` boundaries enable O(1) declaration-level proof caching across MCTS repair branches and 100,000+ LOC codebases.

### Article 7 — Zero-Unsafe Contract-First Semantics, Unified Region/Linear Memory, & Algebraic Effects
Across all four generations (`V1`–`V4`), Wolio enforces a strict **Zero-Unsafe Policy**:
- Zero `unsafe` keyword, zero raw pointers, zero manual `malloc`/`free`, zero Garbage Collector, zero Rust-style viral lifetime annotations (`'a`), zero `async`/`await` function coloring, zero class inheritance or dynamic trait-object vtables, and zero in-source compiler/verifier warning suppressions (`#[allow]`, `nolint`).
- Unboxed fixed-width scalars (`Bool`, `Int8`..`Int128`, `UInt8`..`UInt128`, `Decimal`), fixed-size `Array<T, const N: UInt>`, non-recursive `record`/`enum` values, and `linear`/`affine` values execute with **0 heap allocations**. Dynamic collections explicitly bind the `Alloc` effect over stratified `Region` / deterministic `RC-CoW` storage.
- All side effects—from userspace `Console`/`Clock`/`Fs`/`Net`/`Db`/`Transaction`/`Wasi`/`Actor` (`V1`–`V3`) to bare-metal `Mmio`/`Interrupt`/`Dma`/`PageTable` (`V4`)—are governed by **Typed Algebraic Effects** compiled via static evidence-passing handlers and constrained by `wolio.toml` capability envelopes.

### Article 8 — Fail-Closed Execution Profiles & Proof-Driven Runtime Guard Erasure
Every checked arithmetic operation, bounds access, narrowing conversion, internal refinement construction, and region/generational dereference emits a `GuardObligation` in `CheckedWolioIr`:
1. **Proof-Driven Guard Erasure:** Whenever a `GuardObligation` carries a current, snapshot-matched `A08` `proven` receipt from `wolio-kernel`, lowering erases the runtime check to **0 instructions** (`DischargedByProof(receipt_hash)`).
2. **`#[profile(managed)]` (Default Enterprise/Application Profile, `V1`–`V3`):** Any `GuardObligation` not yet `proven` (`A08`) MUST remain installed as a fail-closed `A03` runtime guard (`WOLIO-RUNTIME-001` / `RefinementError`) and may never be silently elided. External untrusted input boundaries always retain mandatory `A03`/`A10` runtime validation regardless of internal proofs.
3. **`#[profile(freestanding, no_alloc, no_panic)]` (Systems, Bare-Metal Kernel/Driver, & Cryptography Profile, `V4`):** Implicit heap `Alloc` and all runtime panic/trap paths are statically prohibited. Every `GuardObligation`, `decreases` termination measure, `#[max_stack_bytes = N]` stack ceiling, WCET/fuel bound, and linear hardware/lock invariant MUST be `proven` (`A08`), or compilation fails closed deterministically.

### Article 9 — Secrecy Lattice & Formal Dual-ISA Binary Verification (`riscv64` + `x86_64`)
For security-critical and bare-metal systems, trusting source-level type checks or optimizing C/LLVM backends (`clang -O3`) is constitutionally prohibited:
- Confidential data is governed by a static **Information-Flow & Constant-Time Secrecy Lattice** (`Public <= Confidential <= ConstantTimeSecret`). `Confidential` (`V3`) prevents unauthorized logging, serialization, and untrusted-provenance laundering; `ConstantTimeSecret` (`V4`) statically bans secret-dependent control flow, secret-indexed memory accesses, variable-time hardware instructions, and elided zeroization.
- Modules marked `@kernel_critical` or `@constant_time` (`V4`) MUST pass **Formal ISA Binary Translation & Constant-Time Verification (`A09`)** inside `crates/wolio-isa-model` directly over emitted `riscv64` (`RV64IMAC`/`RV64GC`) and `x86_64` (SysV/Freestanding) machine instructions—proving semantic preservation, volatile MMIO ordering, non-elided zeroization, and secret-independent PC/memory-address traces, or failing closed (`blocked` / `disproven`).

---

## Part III — Operational Planes, Evidence Integrity, & Release Gates

### Article 10 — Four-Plane Non-Substitution & Six-Pillar Financial Anti-Overclaim
Assurance is a conjunctive vector across four strictly non-substitutable enforcement planes ([ADR-021](../01-architecture/decisions/ADR-021-industrial-runtime-financial-external-boundary.md), [INDUSTRIAL_RUNTIME_AND_EXTERNAL_BOUNDARY.md](../03-implementation/INDUSTRIAL_RUNTIME_AND_EXTERNAL_BOUNDARY.md)):
- **Plane 1 (Language, `wolio-kernel` Deductive Proof `A07`/`A08`, & `wolio-isa-model` Binary Proof `A09`)** NEVER substitutes for **Plane 2 (Host Isolation & Mandatory Boundary Runtime Guards `A03`, `T025`)**, **Plane 3 (External Adapter, Database Isolation, & Independent Oracle `A10`)**, or **Plane 4 (Human Domain & Operational Authority `H` via `T046`)**.
- Proving a pure function or constant-time kernel in `wolio-kernel` never proves cross-record ledger conservation, concurrent database isolation (`Serializable` / same-snapshot `CAS`), crash durability, or external payment settlement.
- Universal claims on `saldo ledger`, `exactly-once`, `payment success`, `rollback external effect`, `currency policy`, and `reconciliation` are forbidden; every financial claim requires all **six bound pillars** (`policy`, `adapter`, `durable identity`, `retention rule`, `isolation rule`, and `independent oracle`) with explicit `commit_unknown` and `rollback_failed` preservation.

### Article 11 — Explicit Seven-Dimension Proof Boundary
Every assurance claim in Wolio MUST explicitly bind all seven dimensions—**(1) obligation & revision (`obl_`), (2) installed enforcer & plane, (3) assurance method (`A01`–`A10`), (4) model/domain scope, (5) method-specific Trusted Computing Base (`tcb_manifest`), (6) complete immutable input & CAS Merkle snapshot, and (7) admitted evidence envelope**—accompanied by non-empty `limitations` ([ADR-016](../01-architecture/decisions/ADR-016-assurance-ladder-and-formal-claims.md), [ASSURANCE_MODEL.md](../02-specifications/verification/ASSURANCE_MODEL.md)). Unqualified `"verified"`, `"provably bug-free"`, or `"certified"` marketing claims are mechanically rejected.

### Article 12 — Anti-Laundering Evidence Discipline
Hashes, signatures, structural IR validity, WIT/DDL schema checks, PRNG seeds, AI Critic agreement, solver stdout strings, or natural-language summaries never constitute execution or proof results ([ADR-023](../01-architecture/decisions/ADR-023-evidence-envelope-release-gates-and-industrial-acceptance.md), [EVIDENCE_AND_RELEASE_ACCEPTANCE.md](../02-specifications/verification/EVIDENCE_AND_RELEASE_ACCEPTANCE.md)):
- Admissible evidence originates exclusively from allowlisted, principal-isolated producers (`!= A`, `!= C`, `!= H`) running under `T025` admission receipts and normalized solely by `crates/wolio-verify` (`T032`).
- Any change to bound CAS hashes, source, policy, decision, delegation, `authority_epoch`, lockfile, adapter, schema, toolchain, kernel, target, or oracle invalidates dependent claims immediately; unaffected reuse requires exact dependency-closure hash identity (`sig_contract_hash` / watched closure) with a trusted attestation preserving original run provenance.

### Article 13 — Unknown Blocks Required Gates & Non-Substitutable Industrial Gates (`G1`–`G5`)
1. **Strict Precedence Lattice:** `fail / disproven > unknown > blocked > not_run / missing > all_required_satisfied`. Missing, stale, timed-out, zero-valid-sample (`valid == 0`), uncertified, or ambiguous-cleanup evidence evaluates to `unknown` / `not_run` / `blocked` and **blocks** every gate requiring that obligation. Exclusions require closed-fact `not_applicable` derivation.
2. **Non-Substitutable Gate Separation:** Pre-effect host admission (`G1`), transactional source/CAS apply (`G2`), claim finalization (`G3`), Git-native package release (`G4-PACKAGE`), toolchain distribution release (`G4-TOOLCHAIN`), production adapter activation (`G5-ADAPTER`), financial deployment (`G5-FINANCIAL`), freestanding bare-metal/kernel activation (`G5-FREESTANDING-KERNEL`), and high-assurance cryptographic module activation (`G5-CRYPTO-MODULE`) are separate, non-substitutable gates. Passing `cargo test`, typecheck, fuzzing, or `G4-TOOLCHAIN` never opens any `G5` operational gate; fuzzing or source typecheck never opens a `no_panic` or `constant_time` gate without `A08` kernel and `A09` ISA binary receipts.

### Article 14 — Honest TCB Boundaries & Accountable Evolution
Compiler soundness, `wolio-kernel` soundness, `wolio-isa-model` fidelity against physical silicon errata, host OS/hardware root integrity,SVD/board-map truth, and human policy/oracle completeness are explicit TCB and assumption boundaries—never hidden or assumed infallible from product naming. All policy revisions, witness tables, failed MCTS branches, invalidated receipts, and conflict records remain append-only and auditable across versions.

---

## Lineage Mapping from Draft Constitution v1 (`PREP-0028`) to Normative Constitution v2

| Draft v1 Principle (`PREP-0028`, 1–12) | Normative v2 Article(s) | Revision 4.0 Strengthening |
|---|---|---|
| 1. No human code review | **Article 1** | Expanded explicitly to 0% human math/formula, `ghost`/`lemma`/`proof`, IR, and `riscv64`/`x86_64` assembly review across `V1`–`V4` |
| 2. Human business authority only | **Article 2**, **Article 4** | Extended Plane-4 authority to bare-metal/system resource, isolation, and latency policies paired with **Formal-to-Business Consequence Witnessing** |
| 3. Machine-enforced implementation acceptance | **Article 5**, **Article 8**, **Article 9** | Anchored in core in-workspace `wolio-kernel` (`A08`), untrusted SMT certificate replay, Guard Erasure, and `wolio-isa-model` (`A09`) |
| 4. Requirements survive implementation | **Article 3** | Unified into **Bicameral Epistemic Isolation** surviving both `.wol` and `.wolio/cas/` DAG mutations |
| 5. Contract-first boundaries remain mandatory | **Article 6**, **Article 7**, **Article 8** | Upgraded with `.wolio/cas/` Merkle DAG, unboxed values, unified `linear`/`affine` + `Region` memory, Typed Algebraic Effects, and `managed` vs `freestanding` profiles |
| 6. Business dialogue, never technical abdication | **Article 2**, **Article 4** | Bound to machine-proven Concrete Witness & Boundary Tables sealing `obl_hash` in `T046` |
| 7. Explicit proof boundary | **Article 11** | Bound to 7 dimensions including `.wolio/cas/` Merkle closures and ISA binary models |
| 8. No evidence laundering | **Article 12** | Extended invalidation & opaque `sig_contract_hash` modular caching across `.wolio/cas/` and binary ISA receipts |
| 9. Unknown blocks required gates | **Article 13 (§13.1)** | Preserved strict non-laundering lattice across `A01`–`A10`, witness non-vacuity, and ISA translation validation |
| 10. External business correctness requires a production enforcer | **Article 10** | Codified as **4-Plane Non-Substitution** & 6-pillar financial rules alongside V4 hardware boundary assumptions |
| 11. Machine-enforced release gate | **Article 13 (§13.2)** | Expanded industrial gate separation with V4 `G5-FREESTANDING-KERNEL` and `G5-CRYPTO-MODULE` non-sufficiency firewalls |
| 12. Bounded claims and accountable evolution | **Article 14** | Extended TCB honesty to `wolio-kernel`, `wolio-isa-model`, silicon/SVD facts, and append-only Revision 4.0 migration |

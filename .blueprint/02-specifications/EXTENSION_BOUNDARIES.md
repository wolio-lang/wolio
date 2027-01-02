# Version progression and extension boundaries (V1 -> V2 -> V3 -> V4)

This document defines the strict non-colliding boundary rules across **V1**
([CORE_V1.md](language/CORE_V1.md)), **V2** ([CORE_V2.md](language/CORE_V2.md)),
**V3** ([CORE_V3.md](language/CORE_V3.md)), and **V4** (`CORE_V4.md`, authored
in Session 6), governed by [PRODUCT_CONSTITUTION.md](../00-product/PRODUCT_CONSTITUTION.md),
[ADR-026](../01-architecture/decisions/ADR-026-four-generation-deductive-and-baremetal-architecture.md),
[ADR-010](../01-architecture/decisions/ADR-010-vibe-native-zero-inspection-architecture.md),
and [ADR-013](../01-architecture/decisions/ADR-013-systems-ai-extension-boundaries.md)
(as amended by `ADR-026`).

## 0. Product and constitutional scope boundary (`ADR-026`)

Under [PRODUCT_CONSTITUTION.md](../00-product/PRODUCT_CONSTITUTION.md) (Product
Constitution v2) and [ADR-015](../01-architecture/decisions/ADR-015-business-authority-and-machine-trust.md),
AI writes 100% of executable code and 100% of mathematical proofs with **0%
human code, diff, AST, formula, proof, IR, or assembly review**. Humans decide
only domain goals, facts, policy, risk appetite, resource/latency/target
envelopes, concrete domain consequences verified via **Formal-to-Business
Consequence Witnessing**, and operational release/deployment authorization.

Per [ADR-026](../01-architecture/decisions/ADR-026-four-generation-deductive-and-baremetal-architecture.md),
the historical Revision 1.7–3.0 exclusion of bare-metal, OS kernels/drivers, and
high-assurance constant-time cryptography is **revoked**:
- **`V1`–`V3` (`#[profile(managed)]` default):** Banking, fintech, enterprise
  workflows, and isolated userspace services backed by core deductive proofs
  (`crates/wolio-kernel`), Proof-Driven Runtime Guard Erasure, stratified
  `Region`/`RC-CoW` memory, Typed Algebraic Effects, WASI/WIT sandboxes,
  6-pillar transactional adapters (`A10`), and supervised actors.
- **`V4` (`#[profile(freestanding, no_alloc, no_panic)]`):** Bare-metal systems,
  verified microkernels, device drivers, firmware, and F\*/HACL\*-grade
  constant-time & post-quantum cryptography verified down to `riscv64` and
  `x86_64` machine-code binaries (`crates/wolio-isa-model`).
- **Remains outside `V1`–`V4`:** Calling an external AI service via `V3` effects
  is supported, whereas compiling local AI tensor/GPU/autodiff kernels (`X9-06`)
  and multi-node distributed actor consensus (`E04`) remain outside `V1`–`V4`
  and fail closed (`WOLIO-FEATURE-001` / `unsupported`).

## 1. Upward compatibility rules

1. **Unified V1–V4 reserved lexical space:** Every keyword required across `V1`,
   `V2`, `V3`, and `V4` (including proof, recursion/generics, linearity/region/
   effect, layout, freestanding, and hardware/secrecy constructs; finalized in
   Session 4 `CORE_V1.md`) is forward-reserved in the V1 lexer so valid lower-
   version source never collides with higher-version keywords.
2. **Manifest version & profile gating:** `[language] version = "1" | "2" | "3" | "4"`
   in `wolio.toml` selects the active grammar and semantic generation. Using a
   higher-generation construct in a lower-version project fails deterministically
   with `WOLIO-FEATURE-001`. Execution profile attributes (`#[profile(managed)]`
   vs V4 `#[profile(freestanding, no_alloc, no_panic)]`) enforce fail-closed
   compile-time rejections whenever an effect (`Alloc`) or unproven
   `GuardObligation` violates the active profile.
3. **Mandatory Bug-Fix & Regression Gate before each generation:** Neither `V2`
   (`M09`), `V3` (`M13`), nor `V4` (`M16` feature slice / `M17`) may advance
   past its entry gate until the dedicated defect-remediation milestone (`M08`
   for `V1 -> V2`, `M12` for `V2 -> V3`, `M16` entry gate for `V3 -> V4`) closes
   all open P0/P1 defects with permanent `BUG-*` conformance fixtures.

## 2. Four-generation capability progression matrix (`V1 -> V2 -> V3 -> V4`)

| Capability | V1 (`version = "1"`, `M01`–`M07`) | V2 (`version = "2"`, `M08`–`M11`) | V3 (`version = "3"`, `M12`–`M15`) | V4 (`version = "4"`, `M16`–`M19`) |
|---|---|---|---|---|
| Execution profile & memory model | `#[profile(managed)]`; **0-heap unboxed scalars & fixed `Array<T, const N: UInt>`**, non-recursive `record`/`enum`; `String` managed | + **Stratified memory & `Region` foundations** separating canonical value semantics of `List<T>`, `Map<K,V>`, `Set<T>`, `Bytes` from `Alloc` storage | + **First-class `linear` & `affine` types** + cycle-free lexical `Region` / generational references (`A08` check erasure) + deterministic `RC-CoW` | + **`#[profile(freestanding, no_alloc, no_panic)]`** (zero OS/libc/RC, implicit `Alloc` banned, `#[max_stack_bytes = N]` & WCET/fuel bounds); `#[layout(C \| packed \| align(N) \| transparent)]` & verified bitfields |
| Control flow, iteration & concurrency | `if`/`else`, exhaustive `match`, acyclic runtime calls | + **Proven structural/well-founded recursion (`decreases <expr>` `A08`)** + ergonomic finite `Stream<T>` combinators (`map`, `filter`, `fold`, `chunk`, `paginate`, `zip`, `take`, `flat_map`) | + Process-isolated `actor`s, sequential bounded mailboxes, `spawn`/`send`/`ask`, `supervise` (`OneForOne`, `AllForOne`, `RestForOne`); zero `async`/`await` coloring | + **Typed non-blocking interrupt/trap contexts**, preemption boundaries, deadlock-free (`A06`+`A08`) linear spinlock tokens, and explicit memory fences |
| Types, generics & secrecy | `Bool`, `Int8`..`Int128`, `UInt8`..`UInt128`, `Int`/`UInt` (64-bit), `Array<T, const N: UInt>`, `String`, `Unit`, `Option<T>`, `Result<T,E>`, First-Class Nominal Refinements (`where`/`try_from`) | + **Monomorphized Lawful Generics & Const-Generics** (`<T: Interface, const N: UInt>` with proven algebraic `law`s, closing `X9-03`), `Decimal` (128-bit scale 6 + `RoundingMode`), `Bytes`, `List<T>`, `Map<K,V>`, `Set<T>`, `NonEmptyList<T>`, `Page<T>`, `Pair<A,B>` | + **Information-Flow Secrecy Lattice Level 1 (`Public <= Confidential`, `Secret<T>`, `std::secret` closing `C45-03`)**, `UntrustedOrigin`, `linear`/`affine` handles, `ActorRef<Msg>`, `Reply<R>`, `WitError`, `std::*` | + **`ConstantTimeSecret<T>` (Secrecy Lattice Level 2)**, `U256`/`U512`/finite-field/post-quantum NTT rings (closing `X9-05`), `LinearPageFrame<Size, Perms>`, `LinearDmaBuffer<T, N>`, `Mmio<BaseAddr, RegisterSpec>` |
| Proof & contract surface (100% AI-authored) | Machine-authored `ghost`, `lemma`, `proof`, `forall`, `exists`, `invariant`, `opaque` (100% ghost-erased); dual-mode `requires`/`ensures` (`A08` + `A04`); **Proof-Driven Runtime Guard Erasure** | + Reusable pure `predicate`s, **inductive `lemma`s over `decreases`**, and **interface `law` obligations (`A08`)** | + `modifies`, `old(expr)` snapshots, linear consumption & region-escape proofs, `transaction` rollback contracts, Critic `property` fuzzing + witness non-vacuity (`C50-01`) | + **100% mandatory `A08` `GuardObligation` discharge (`no_panic`)**, bitfield non-overlap, page-table W^X/non-aliasing, DMA ownership, lock-order, linear zeroization, & **ISA binary equivalence (`A09`)** |
| Effects, architecture & FFI | Static `effects`/`errors`/`dependencies`; `Console::Write`; Nominal Domain Modules (`WOLIO-MODULE-001`/`002`); `.wol` ↔ `.wolio/cas/` Merkle DAG | + `[architecture]` allow/deny module import rules (`WOLIO-ARCH-001`); `Alloc` / `Region` effect parameterization | + **Typed Algebraic Effects (`effect Name { ... }`) lowered via static evidence-passing**; `Clock`/`Fs`/`Net`/`Db`/`Transaction`; Stage 1 Schema Fuzzing & Stage 2 Container Sandboxes; WASI/WIT (`[capabilities.wasi]`) | + **Zero-unsafe hardware algebraic effects**: SVD/device-tree-pinned volatile `Mmio`, `Interrupt`, `Dma`, `PageTable`, `Fence` — zero raw pointers, zero `unsafe`, zero C-glue |
| Agent workflow & human dialogue | `protocol_version: 1` / profile 4 over `.wolio/cas/`; **Formal-to-Business Consequence Witnessing** (`T046`/`T047` sealing `obl_hash`); CAS-indexed Context Spine v2+; O(1) modular proof-cached MCTS | + Multi-module CAS/module mutations, generics/recursion/lemma payloads (`protocol_version: 2`) | + Algebraic effect handler, `linear`/`affine`, `wit`, `actor`/`supervise`, `property`, `schema`/`sandbox` payloads (`protocol_version: 3`) | + Bare-metal/SVD/board-map fact pinning, stack/WCET/partition Plane-4 Consequence Witnessing, `@kernel_critical` / `@constant_time` binary receipts (`protocol_version: 4`) |
| Verification kernel, backend & gates | In-workspace `crates/wolio-kernel` + Alethe/Carcara untrusted SMT certificate replay (`A08`, `C50-02` closed S3); textual LLVM `.ll` (`x86_64` Linux); `G1`–`G4` | + `wolio-kernel` structural induction & monomorphized law verification; V2 LLVM parity; `G4-TOOLCHAIN` | + `A06` bounded model checking + `A10` Stage 1/2 & 6-pillar financial dominance; `G5-ADAPTER` & `G5-FINANCIAL` | + **`crates/wolio-isa-model` (`riscv64` `RV64IMAC`/`RV64GC` + `x86_64` SysV/Freestanding)** ELF binary translation & constant-time verification (`A09`); `wolio.evidence-envelope` v4; **`G5-FREESTANDING-KERNEL`** & **`G5-CRYPTO-MODULE`** |

## 3. Semantic, physical representation, and ISA verification boundaries

1. **Compiler & backend independence:** Wolio semantics and `CheckedWolioIr`
   remain independent of LLVM and MLIR. Backends accept only checked
   representations, declare supported target capabilities, and fail closed
   without meaning-changing fallbacks.
2. **Stratified value vs. physical layout boundary (`ADR-013` amended by `ADR-026`):**
   - In `V1`–`V3` `#[profile(managed)]`, collection equality, canonical
     iteration, hashing, and canonical serialization remain independent of
     arena/`RC-CoW` physical memory addresses.
   - In `V4` `#[profile(freestanding, no_alloc, no_panic)]`, types annotated
     with `#[layout(C | packed | align(N) | transparent)]` and verified bitfield
     records possess exact, deterministic byte/bit layouts, explicit endianness,
     proven non-overlapping bit ranges, and static prohibition of padding/
     uninitialized byte leakage across MMIO, DMA, or ABI boundaries.
3. **Opaque-by-default `.wolio/cas/` & Context Spine boundary:** Context Spine
   v2+ remains deterministic, rebuildable technical navigation output indexed
   over `.wolio/cas/` contract hashes (`sig_contract_hash`), excluded from input
   authority, and never substituting for `T046` policy or `T032` evidence.
4. **Distrust of optimizing compilers for `@kernel_critical` & `@constant_time`:**
   Because C/LLVM `-O2`/`-O3` passes can introduce secret-dependent branches,
   reorder non-modeled accesses, or delete secret zeroization as dead stores, V4
   never trusts `clang`/LLVM optimizations for `@kernel_critical` or
   `@constant_time` claims: emitted `riscv64` and `x86_64` ELF machine code must
   be validated directly against `CheckedWolioIr` by `crates/wolio-isa-model`
   (`A09`) or the build/gate fails closed (`blocked` / `disproven`).

## 4. Revision 4.0 disposition of the Revision 3.0 expressivity & target register

Per [ADR-026](../01-architecture/decisions/ADR-026-four-generation-deductive-and-baremetal-architecture.md),
several items previously deferred in Revision 3.0 are promoted into scheduled
`V2` or `V4` generations, while genuinely out-of-scope workloads remain
fail-closed post-V4 extensions:

| ID / Workload Item | Revision 3.0 Status | Revision 4.0 Disposition (`ADR-026`) | Owning Generation / Remaining Gate |
|---|---|---|---|
| **`X9-03` User generics & interfaces** | Deferred post-V3 | **PROMOTED to V2 (`M09`–`M11`)** via Monomorphized Lawful Generics, Const-Generics (`<T: Interface, const N: UInt>`), and `A08`-proven algebraic `law`s (zero vtables/OOP) | **V2** (`CORE_V2.md` overhaul in Session 4; tasks allocated Session 5A/9) |
| **`X9-05` Exact crypto `> scale 6` / `U256` math & codecs** | Deferred post-V3 | **PROMOTED to V4 (`M18`)** via `ConstantTimeSecret<T>`, multi-limb `U256`/`U512`, elliptic-curve finite fields, and post-quantum NTT rings; external blockchain consensus/custody adapters remain workload-specific `A10` adapters | **V4** (`CORE_V4.md` & `ISA_AND_CONSTANT_TIME_VERIFICATION.md` in Session 7; tasks allocated Session 5A/9) |
| **`Bare metal` targets** | Excluded / deferred | **PROMOTED to V4 (`M16`–`M19`)** via `#[profile(freestanding, no_alloc, no_panic)]`, static stack/WCET proofs, SVD-pinned volatile `Mmio`, and `riscv64`/`x86_64` `wolio-isa-model` verification | **V4** (`BASELINE-V4.md` & `CORE_V4.md` in Session 6–7; `G5-FREESTANDING-KERNEL` in Session 8) |
| **`Driver / kernel` targets** | Excluded / deferred | **PROMOTED to V4 (`M17`, `M19`)** via zero-unsafe `LinearPageFrame` (W^X & non-aliasing), `LinearDmaBuffer`, typed interrupts, deadlock-free linear spinlocks (`A06`+`A08`), and dual-ISA ELF verification | **V4** (`CORE_V4.md` in Session 6–7; `G5-FREESTANDING-KERNEL` in Session 8) |
| `Native OS userspace` (beyond `T052`/`T308`/WIT) | Deferred post-V3 | `V1`–`V3` target Linux `x86_64` + WASI/WIT; `V4` adds freestanding `riscv64` & Linux/freestanding `x86_64` verified binaries; arbitrary unverified POSIX/Win32 host C-FFI remains banned | Partially covered in **V4** (`riscv64`/`x86_64`); arbitrary host syscall wrappers remain adapter-gated |
| `X9-01` Data-sized effectful batch traversal | Deferred post-V3 | Typed Algebraic Effects (`V3` Session 5) & `decreases` recursion (`V2` Session 4) enable verified bounded effectful folds within quota/transaction rules; unbounded host loops remain forbidden | Re-evaluated under **V3** Typed Algebraic Effects (Session 5) with explicit 6-pillar partial-commit rules |
| `X9-02` Data-driven retry engine | Deferred post-V3 | Remains an explicit policy/adapter/library pattern bounded by quotas, durable operation identity, and `commit_unknown` reconciliation (`ADR-012`/`ADR-021`); no implicit auto-resend runtime | Explicit library/adapter scope (`V3` 6-pillar rules preserved) |
| `X9-04` Indefinite daemon/pool resource escape | Deferred post-V3 | Lexical `Region`s & `linear`/`affine` ownership (`V3`) + static freestanding pools (`V4`) expand safe lifetimes without GC; unleased cross-supervisor handle escape remains statically rejected | Bounded by lexical `Region` / supervised actor / freestanding static pool contracts |
| **`X9-06` Local AI numeric / CPU tensor / GPU device compilation** | Deferred post-V3 | **REMAINS DEFERRED POST-V4** (`WOLIO-FEATURE-001` / `unsupported`): scalar/crypto/ISA IR makes zero tensor, float-autodiff, SIMT/GPU, or MLIR claim | Post-V4 separate target, numeric-determinism, memory-space, and ADR decision required |
| **Multi-node distributed actors (`E04`) & multi-tenant cloud daemon (`E09`)** | Deferred post-V3 | **REMAINS DEFERRED POST-V4** (`unsupported`): V3 actors are single-node process-isolated; V4 concurrency is intra-kernel/SMP hardware-synchronized | Post-V4 distributed consensus/transport ADR required |

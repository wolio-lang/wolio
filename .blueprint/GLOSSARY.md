`.blueprint/GLOSSARY.md`
# Wolio Glossary (V1–V3)

- **Nominal Refinement Type (`type Name = Base where ...;`, V1+):** A distinct semantic nominal type (`PositiveInt`, `NonNegativeInt`, `NonEmptyString`, `SanitizedString`, V2 `NonEmptyList<T>`, or user `type T = Base where (v) => expr;`) whose invariant is verified statically on constants and via `R::try_from(val) -> Result<R, RefinementError>` at runtime boundaries without implicit coercion.
- **Adversarial Dual-Agent Property Synthesis (V1+):** Verification model (ADR-010) separating the Generator Agent (implementation author) from the Critic Agent (property/adversarial attack author), replacing manual self-referential boolean proofs with Adversarial Property Fuzzing (`wolio verify --fuzz`).
- **Context Spine (`.wolio/`, V1+):** Compiler-generated technical context from
  nominal/refinement types, public signatures, module dependencies, and actor
  state-machine protocols. Schema version 2 uses a generated root index plus per-module
  details without a fixed token limit, with one snapshot/generation identity per publication. It is a navigation aid; it does not
  guarantee complete AI understanding or eliminate all context loss.
- **Declaration identity (`sym_<sha256>`):** Deterministic SHA-256 identifier computed from `("wolio.symbol.v1", package_id, module, kind, name)`, independent of file paths, formatting, or byte offsets.
- **Functional Stream Combinators (`Stream<T>`, V2):** Composable iteration pipelines (`map`, `filter`, `fold`, `chunk`, `paginate`, `zip`, `take`, `flat_map`) over finite sequences guaranteeing termination-by-construction; lowering must preserve the declared stream semantics (replacing manual `bound`/`invariant` loops).
- **Pure `predicate` (V2):** A total, effect-free, acyclic boolean declaration callable inside nominal refinement `where` constraints, stream filters, and optional `requires`/`ensures` clauses.
- **Sandboxed WASI Component Model (WIT, V3):** Third-party foreign interop via `wit` component declarations executing in capability-sandboxed linear WebAssembly memory over the WIT Canonical ABI, without exposing host pointers through the defined WIT ABI; isolation is not a universal correctness guarantee.
- **Process-Isolated Actor & Supervision Tree (V3):** Concurrency model (`actor`, `ActorRef<Msg>`, `spawn`, `send`, `ask`, `supervise` with `OneForOne`/`AllForOne`/`RestForOne`) providing isolated non-shared state, sequential bounded mailboxes, and deterministic fail-stop restart trees without locks or `async`/`await`.
- **Schema-Driven Fuzzing & Ephemeral Sandboxes (V3):** Two-stage verification replacing manual `with_mock` tables: Stage 1 synthesizes unit fuzz inputs from OpenAPI/JSON Schema/Protobuf/WIT schemas (`with schema(...)`), while Stage 2 runs integration tests against real ephemeral containers (`with sandbox(...)`).
- **Anti-workaround analyzer (`WOLIO-ANALYZER-001`..`006`):** Static compiler pass rejecting suppression (`001`), swallowed errors returning dummy `Ok` (`002`), auto-pruning unused dependencies/imports (`003` rewrite pass), forbidden constant-folded literals (`004`), test-literal mirroring (`005`), and manual `with_mock` overrides (`006`).
- **Verified IR (`VerifiedWolioIr`):** Opaque token constructed exclusively by the `wolio-ir` structural verifier and required by `wolio-codegen` before LLVM lowering.
- **Package identity:** Canonical repository path (`github.com/<owner>/<repo>`) bound in `wolio.lock` with commit, source, contract, and dependency SHA-256 hashes.

## Revision 3.0 candidate terms

- **Assurance Contract:** declarative package requirement metadata, distinct from
  Wolio source clauses; meaning in CONTRACT_DESIGN, encoding in ASSURANCE_INPUTS_V1.
- **Logical root / requirement / decision:** persistent scoped policy identities
  in SEMANTIC_MODEL, separate from declaration sym_ identity and authority events.
- **Authority anchor:** protected controller generation/root/claim inventory;
  candidate manifest/Spine/log output cannot adopt or replace it.
- **Gate eligibility:** EVIDENCE_MODEL derived current required-set result for
  G1–G5; command success, AUTO and historical replay receipt are separate facts.
- **Assurance Ladder (`A01`–`A10`, `ADR-016`):** Non-substitutable ten-level method vector separating static/type checks (`A01`/`A02`), mandatory runtime guards (`A03`), testing/fuzzing (`A04`), bounded exhaustive/model checking (`A05`/`A06`), deductive proof & independent kernel replay (`A07`/`A08`), per-artifact translation validation (`A09`), and external adapter/database/oracle enforcement (`A10`), paired with nine logical assessment statuses (`proven`, `disproven`, `tested`, `runtime_enforced`, `model_checked`, `unknown`, `not_run`, `blocked`, `not_applicable`).
- **Protected semantic obligation (`obl_`, `ADR-017`) & Structured Proof Obligation (`SPO`, `wolio.spo.v1`, `ADR-018`):** Requirement-anchored obligation identities surviving source/test/package deletion (`T036`) and compiler-derived semantic proof obligations projected into optional `M07-F` (`T075`) without adding manual proof/loop-invariant syntax.
- **`CheckedWolioIr` (`T075`, `ADR-019`):** Canonical assurance IR projection bound to exact `T023`/`T036`/`T050` snapshots for optional `M07-F` verification, distinct from core `T050` structural `VerifiedWolioIr`.
- **Evidence Envelope v3 (`wolio.evidence-envelope`, `ADR-023`):** Closed 18-field immutable evidence record (`crates/wolio-diagnostics` leaf DTO, normalized solely by `T032`) with 24-cause invalidation, mandatory non-empty `limitations`, five non-substitutable industrial release/activation gates (`G4-TOOLCHAIN`, `G4-PACKAGE`, `G2`/`G3`, `G5-ADAPTER`, `G5-FINANCIAL`), and the six-signal non-sufficiency firewall.
- **Six-Pillar Financial Gate (`ADR-021`):** Conjunction of `policy`, `adapter`, `durable identity`, `retention rule`, `isolation rule`, and `independent oracle` required for any admissible claim over `saldo ledger`, bounded idempotency (universal `exactly-once` forbidden), `payment success`, `rollback external effect`, `currency policy`, or `reconciliation`.
- **Five-Artifact Pre-Claim Freeze Gate (`B-RULE-02`, `ADR-024`):** Pre-execution SHA-256 commitment over `corpus`, `oracle`, `held-out`, `budget` (`max_candidate_evaluations = 16`), and `evidence provenance` required alongside `B-RULE-01` (zero diagnostic-count correctness proxies) and `C48-02` conjunctive non-regression before any comparative benchmark improvement claim across the 7-arm `r4` protocol.

See [revision migration](06-project-management/REVISION-3-MIGRATION.md); these
are navigation definitions, not a second normative schema.

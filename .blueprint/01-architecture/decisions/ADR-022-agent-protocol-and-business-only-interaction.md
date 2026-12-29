# ADR-022 — Machine-enforced agent workflow and business-only human interaction

- **Status:** Revision 3.0 documentation candidate; owner baseline acceptance pending
- **Date:** 2026-12-28
- **Scope:** Session 8 agent orchestration protocol, epistemic separation, human interaction firewall, Context Spine boundary, and counterexample-driven MCTS repair loop
- **Normative specification:** [AGENT_WORKFLOW_AND_BUSINESS_INTERACTION.md](../../02-specifications/protocol/AGENT_WORKFLOW_AND_BUSINESS_INTERACTION.md)

## Context

Sessions 1–7 (reconciled through [PREP-0044](../../../.execution/reports/PREP-0044.md)
and [PREP-0045](../../../.execution/reports/PREP-0045.md)) established zero human
code review ([ADR-015](ADR-015-business-authority-and-machine-trust.md)), the
ten-level assurance ladder ([ADR-016](ADR-016-assurance-ladder-and-formal-claims.md)),
thirteen protected semantic obligation categories ([ADR-017](ADR-017-semantic-obligation-model.md)),
compiler-derived Structured Proof Obligations ([ADR-018](ADR-018-language-assurance-surface.md)),
the `CheckedWolioIr` / independent verifier pipeline ([ADR-019](ADR-019-checked-ir-proof-architecture.md)),
and the four-plane runtime/financial/external operational boundary ([ADR-021](ADR-021-industrial-runtime-financial-external-boundary.md)).

To make zero-code-review vibe coding mechanically enforceable end-to-end rather
than an aspirational prompt guideline, the local protocol
([LOCAL_PROTOCOL_V1](../../02-specifications/protocol/LOCAL_PROTOCOL_V1.md)),
profile-4 assurance dialogue ([ASSURANCE_PROTOCOL_V4](../../02-specifications/protocol/ASSURANCE_PROTOCOL_V4.md)),
structured mutation schema ([MUTATION_SCHEMA_V1](../../02-specifications/protocol/MUTATION_SCHEMA_V1.md)),
approval matrix ([APPROVAL_MATRIX_V1](../../02-specifications/protocol/APPROVAL_MATRIX_V1.md)),
Context Spine schema 2, and MCTS repair loop must enforce one closed,
non-bypassable state machine governing what the agent computes, how epistemic
states are distinguished, what a human may and may never be asked, how candidate
source and proof attempts are verified or repaired from counterexamples, and how
residual uncertainty and unsupported capabilities are surfaced.

## Decisions

| Entry | Prior boundary / gap → Session 8 candidate rule | Sole authority & compatibility | Owning tasks (`ADR-020` in-place) |
|---|---|---|---|
| `S8-01` Five-way epistemic partition & ten-stage agent lifecycle | Implicit grouping of facts, policies, defaults, assumptions, and unresolved choices across `ASSURANCE_INPUTS_V1` and `CONTRACT_DESIGN` → explicit machine-enforced partition of **(1) `fact`** (provenance-bound closed/unclosed descriptive inputs), **(2) `policy`** (authenticated `H` requirements/explicit decisions surviving source deletion), **(3) `assumption`** (explicit conditional `SPO`/environment premises requiring independent `A10` or formal discharge), **(4) `default`** (`delegated_candidate` active only under exact unexpired/unrevoked `T046` delegation; forbidden for `explicit_required`/`unsafe_to_default`), and **(5) `unresolved decision`** (`WOLIO-ASSURANCE-001` `decision_unresolved`, gate-ineligible, zero fallback invention), embedded in a ten-capability lifecycle from untrusted business brief to `finalize` or explicit `unsupported` rejection. | `AGENT_WORKFLOW_AND_BUSINESS_INTERACTION` §§1–3; `CONTRACT_DESIGN` §11; `ASSURANCE_INPUTS_V1`; `ASSURANCE_MODEL` §4. Closed schema-1/schema-2/profile-4 wire shapes remain unchanged. | `T035` (input decoding), `T036` (epistemic & `obl_` evaluation), `T040` (`negotiate`), `T046` (adoption/delegation), `T047` (epistemic presentation & deduplicated questions). |
| `S8-02` Machine-enforced human interaction firewall (5 forbidden vs 7 permitted categories) | Policy prose banning human code review (`ADR-015`) without a single enumerated payload firewall across dialogue, mutation approvals, and `POST_REVIEW` → mechanical rejection at `T047`/`T046`/`T042`/`T044` of all five forbidden asks (**reading diffs**, **inspecting source**, **choosing code patches**, **approving/waiving failing tests**, **judging whether code looks safe**) and strict restriction of `ask_owner`, `assurance.adopt`, `HUMAN_REQUIRED`, `POST_REVIEW`, and `G5` prompts to seven permitted Plane-4 business categories: **`policy`**, **`business intent`**, **`jurisdiction`**, **`risk appetite`**, **`supported capability`**, **`approval / deployment authority`**, and **`business ambiguity resolution`**, projected as bounded typed `Scalar` choices with explicit operational consequences while cryptographically binding `plan_hash`/`diff_hash`/`base_snapshot`/`input_digest`/`authority_epoch` internally. | `AGENT_WORKFLOW_AND_BUSINESS_INTERACTION` §4; `APPROVAL_MATRIX_V1`; `ASSURANCE_PROTOCOL_V4`; `EXECUTION_TRUST_V1`. Retains all 3 `HUMAN_REQUIRED` triggers and Ed25519 `wolio.mutation-approval.v4`. | `T046` (protected firewall & signing), `T047` (bounded-option consequence projection & `Response.class` routing), `T042` (tier & single-use token validation), `T044` (`POST_REVIEW` consumption). |
| `S8-03` Context Spine technical-only authority & mutation-schema protection | Risk of agents treating Context Spine or source mutations as business/evidence state → Context Spine schema 2 remains a deterministic, rebuildable compiler projection of technical module/declaration/edge facts (`T023`/`T044`) excluded from `project_snapshot`, never storing `policy`, `decision`, `assumption`, `proof`, or `pass` status (`WOLIO-SPINE-001` on tamper, `WOLIO-STALE-001` on old snapshot). `wolio.mutation.v1`–`v4` accept only typed AST or server-parsed `{code: string}` within `scope` (`T041`/`T211`/`T313`), bind normalized post-Auto-Prune `assurance_binding`, and reject raw diffs, patches, or any mutation targeting protected policy/oracle/harness stores (`WOLIO-SCOPE-001` / `WOLIO-ANALYZER-001`). | `AGENT_WORKFLOW_AND_BUSINESS_INTERACTION` §§5–6; `LOCAL_PROTOCOL_V1` §3; `MUTATION_SCHEMA_V1`; `SEMANTIC_MODEL`. Spine schema 2 and mutation schemas 1–4 unchanged. | `T040` (`context_spine` query & replay), `T041`/`T211`/`T313` (typed plans & `assurance_binding`), `T043` (atomic CAS publication), `T044` (`SPINE-001` & Spine generation). |
| `S8-04` Assurance-carrying source, untrusted proof attempts, counterexample MCTS repair, residual uncertainty & fail-closed `unsupported` | Need to connect agent source/proof generation and repair to `M07-F` (`T075`–`T079`) and Session 7 boundaries without self-certification or human code review → `A` synthesizes source (deriving `obl_`/`SPO`) while independent `C` authors adversarial properties (`T032`/`T312`); untrusted `A` proof attempts never self-certify and either cross `crates/wolio-diagnostics` DTOs into `T075`→`T076` (once Session 9 formal wire schemas and pinned kernels exist) or deterministically yield `not_run`/`unknown` (`Response.class = "unsupported"`). Counterexample- and `root_cause`-driven MCTS repair (`T044` under `T025` parent quotas) rolls back source/Spine/candidate evidence atomically on failure, reuses valid `T046` business decisions, and halts fail-closed on budget exhaustion with mandatory residual-uncertainty disclosure (`tested`/`model_checked`/conditional-`proven`/6-pillar limits)—never escalating to human code review or meaning-changing fallbacks. | `AGENT_WORKFLOW_AND_BUSINESS_INTERACTION` §§7–8; `LOCAL_PROTOCOL_V1` §§4–7; `DIAGNOSTIC_SPEC` §§8–10; `CHECKED_IR_PROOF_ARCHITECTURE`; `ASSURANCE_MODEL` §6. Formal wire serialization stays deferred to Session 9. | `T044` (MCTS repair, Auto-Prune, analyzer, `finalize`), `T047` (residual uncertainty & `unsupported` routing), `T075` (untrusted artifact admission handoff), consuming `T025`/`T032`/`T312`/`T076`. |
| `S8-05` Conflict transparency without silent semantic invention | Audit of protocol/mutation/benchmark alignment uncovered two documentation conflicts alongside inherited `D12-02` and `C45-01`–`C45-03` → record `C46-01` (`MUTATION_SCHEMA_V1` §7 illustrative `detail_path` string vs normative `m-<sha256>.json` formula) and `C46-02` (`LOCAL_PROTOCOL_V1`/`T044` MCTS `max_exploration_nodes` default 16 vs `BENCHMARK_PLAN`/`T060`/`T061`/`T215`/`T315` `"maximum three repair attempts"` ceiling) in `.execution/blockers/PREP-0046-agent-protocol-conflicts.md` with explicit resolution proposals without silently altering historical prose or benchmark budgets. | `DOCUMENT_AUTHORITY` §3; `ADR-020`. Zero silent rewriting of frozen numbers or historical JSON blocks. | `T044`/`T040` (`C46-01` pointer), `T044`/`T060`/`T061`/`T215`/`T315` (`C46-02` pointer for Session 10/11). |

## Non-decisions and compatibility

- No compiler, agent server, authority controller, LSP, fuzzer, formal verifier,
  or benchmark runner is implemented or executed by this amendment.
- No `Tnnn` live status is changed (`T001` remains `BLOCKED`; `T002`–`T320` remain
  `PLANNED`) and owner baseline acceptance is not asserted.
- No new source keyword, closed wire key, schema version number, approval tier,
  fourth `HUMAN_REQUIRED` trigger, crate, task ID, or DAG dependency edge is added.
- Exact serialized formal wire schemas for `CheckedWolioIr`, `SPO` (`wolio.spo.v1`),
  and the nine logical assessment statuses remain allocated to Session 9; benchmark
  metric/budget harmonization (`C46-02`) connects directly to Session 10 and
  Session 11 reconciliation.
- Unallocated external vendor banking/database/chain adapters (`ADR-021`) receive
  zero invented protocol commands or fake simulation fallbacks; missing external
  enforcers remain `WOLIO-ASSURANCE-001` (`enforcer_missing` / `stage_not_run`)
  and `unknown`/`not_run`/`blocked`.

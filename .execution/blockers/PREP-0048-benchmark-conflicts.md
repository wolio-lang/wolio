# PREP-0048 — Session 10 benchmark budget, comparator-arm, and improvement-gate conflicts

Recorded 2026-12-29 during Session 10 (`Benchmark dan ukuran keberhasilan`).
Per global rule 4, `.blueprint/DOCUMENT_AUTHORITY.md` §3, and
`.blueprint/04-tasks/EXECUTION_CONTRACTS.md` §2, these conflicts and their
coordinated candidate resolutions are recorded explicitly without silently
erasing historical prose or altering any live `Tnnn` task status.

---

## C46-02 (Inherited from `PREP-0046` — `RESOLVED AT CANDIDATE DESIGN VIA ADR-024`) — MCTS `max_exploration_nodes` (default `16`) versus `"maximum three repair attempts"`

### Exact conflicting sources

| Source | Active text |
|---|---|
| [ADR-010 Pillar 3](../../.blueprint/01-architecture/decisions/ADR-010-vibe-native-zero-inspection-architecture.md), [LOCAL_PROTOCOL_V1.md §5](../../.blueprint/02-specifications/protocol/LOCAL_PROTOCOL_V1.md), and [T044-repair-finalize-review-analyzer.md](../../.blueprint/04-tasks/T044-repair-finalize-review-analyzer.md) | Eliminates the legacy `"3-attempt bounded linear abort"` policy and bounds MCTS exploration by `max_exploration_nodes` (default `16`). |
| Historical body prose of `BENCHMARK_PLAN` (`r3`), [T060](../../.blueprint/04-tasks/T060-benchmark-corpus.md), [T061](../../.blueprint/04-tasks/T061-baseline-runners.md), [T215](../../.blueprint/04-tasks/T215-v2-algorithmic-benchmark.md), and [T315](../../.blueprint/04-tasks/T315-v3-industrial-benchmark-release.md) | Specified `"maximum three repair attempts"` / `"three repairs"` alongside `"ten-minute active budget"` without harmonizing MCTS node evaluations across arms. |

### Explicit coordinated resolution (`ADR-024` `S10-03`)

1. **`T034` (`M03` pre-MCTS descriptive pilot):** Retains `3` linear CLI repair
   attempts because `M03` executes before `M04` (`T044` MCTS) exists.
2. **`M06` (`T060`–`T063`), `M11` (`T215`), and `M15` (`T315`) comparative `r4` runs:**
   Harmonize all seven primary arms (`WC`, `WD`, `GO`, `RUST`, `TS`, `SPARK`,
   `OAC`, plus optional `formal-r4` and `OAC-TS`) on identical
   **`max_candidate_evaluations = 16`** (directly matching `T044` MCTS
   `max_exploration_nodes = 16`, while allowing conventional arms identical
   16-evaluation compile/test/prove/branch-backtracking budgets),
   **`max_active_wall_clock = 600s`**, frozen numeric `max_tokens` and
   `max_tool_calls`, and `T025` parent-inclusive host quotas. Historical body
   lines on `T060`/`T061`/`T215`/`T315` are preserved and explicitly superseded
   by 10-element `ADR-020` Session 10 `Revision` sections.

---

## C48-01 (`RESOLVED AT CANDIDATE DESIGN VIA VERSIONED DATASET r4; OWNER BUDGET REVIEW OPEN`) — Five-arm `r3` matrices (`250`/`1,200`/`1,500`) versus Session 10 seven-arm comparison (`Go`, `Rust`, `TypeScript`, `Ada/SPARK`, and ordinary agent coding)

### Exact conflicting sources

| Source | Active text |
|---|---|
| [ADR-014 C11-01](../../.blueprint/01-architecture/decisions/ADR-014-assurance-workflow-and-roadmap-migration.md), predecessor `BENCHMARK_PLAN` (`r3`), and historical task bodies of [T060](../../.blueprint/04-tasks/T060-benchmark-corpus.md)–[T063](../../.blueprint/04-tasks/T063-benchmark-analysis-report.md), [T215](../../.blueprint/04-tasks/T215-v2-algorithmic-benchmark.md), [T315](../../.blueprint/04-tasks/T315-v3-industrial-benchmark-release.md) | Fixed five arms (`WC`, `WD`, `GO`, `RUST`, `TS`) yielding `M06 = 250`, `M11 = 1,200`, `M15 = 1,500` primary runs, omitting both `Ada/SPARK` and ordinary agent coding (`OAC`) and lacking `M07` (`proof_success`) / `M08` (`safe_fallback_to_runtime_enforcement`) variants. |
| Session 10 mandate & [ADR-024](../../.blueprint/01-architecture/decisions/ADR-024-professional-vibe-coding-benchmark-and-success-metrics.md) | Requires fair comparative evaluation against `Go`, `Rust`, `TypeScript`, `Ada/SPARK`, and ordinary agent coding workflows (`workflow agent coding biasa`) across all 19 professional vibe-coding metrics (`M01`–`M19`) without strawmanning or blocking core `M06` on optional `M07-F`. |

### Explicit coordinated resolution (`ADR-024` `S10-02`)

1. **Supersede `r3` with dataset series `r4` (preserving `r3` and 4-arm counts as dated history):**
   Seven predeclared primary arms (`WC`, `WD`, `GO`, `RUST`, `TS`, `SPARK`
   [pinned `GNAT` + `GNATprove`], and `OAC` [best-practice standard coding-agent
   workflow on strict Rust]) yielding `M06` `workflow-v1-r4` = **`350`**, `M11`
   `algorithm-v2-r4` = **`1,680`**, and `M15` `industrial-v3-r4` = **`2,100`**
   primary runs, plus optional non-blocking **`formal-r4`** (`WF` = Wolio +
   optional `M07-F` `T075`–`T079` consumed via `T032` without adding any `M06`→
   `M07-F` edge) and **`OAC-TS`** (ordinary agent workflow on strict TypeScript)
   sensitivity strata.
2. **Open owner budget & cohort decision recorded transparently:** Expanding
   from 5 arms to 7 arms adds 40% more primary LLM/compute runs (`+100` in
   `M06`, `+480` in `M11`, `+600` in `M15`) and adds a pinned `GNAT`/`GNATprove`
   toolchain prerequisite. Owner approval of the 7-arm `r4` budget—and whether
   `OAC-TS` remains an optional sensitivity arm or becomes an 8th primary arm
   (`400`/`1,920`/`2,400`)—remains explicitly `OPEN` before execution.

---

## C48-02 (`RESOLVED AT CANDIDATE DESIGN VIA ADR-024`) — Predecessor single-dimension improvement threshold versus conjunctive 19-metric non-regression and Five-Artifact Pre-Claim Freeze Gate

### Exact conflicting sources

| Source | Active text |
|---|---|
| Predecessor `BENCHMARK_PLAN` (`r3`) §6, [T063](../../.blueprint/04-tasks/T063-benchmark-analysis-report.md), and [T215](../../.blueprint/04-tasks/T215-v2-algorithmic-benchmark.md) | Defined improvement claims as `"positive paired correctness 95% lower bound and median cost/time <= 2x that named baseline"` without mechanically blocking claims that improve pass rate by violating policy (`M05`), shrinking obligations (`M06`), laundering `unknown` (`M14`), asking for code review (`M18`), or faking unsupported capabilities (`M19`). |
| Session 10 anti-gaming rules & [ADR-024](../../.blueprint/01-architecture/decisions/ADR-024-professional-vibe-coding-benchmark-and-success-metrics.md) (`S10-04`) | Forbids diagnostic-count correctness proxies (`B-RULE-01`) and victory claims prior to freezing corpus, oracle, held-out set, budget, and evidence provenance (`B-RULE-02`), requiring multi-dimensional vibe-coding safety. |

### Explicit coordinated resolution (`ADR-024` `S10-04`)

Tighten improvement-claim eligibility across `BENCHMARK_PLAN` `r4`,
`RELEASE_CRITERIA`, `EXECUTION_CONTRACTS`, and `T063`/`T215`/`T315` into one
**conjunctive gate**: (1) all five pre-execution freeze manifests verified
(`B-RULE-02`) and 100% scheduled cell completion, (2) zero violation of
`B-RULE-01` (no diagnostic-count proxy), (3) positive 95% task-clustered
10,000-resample paired bootstrap lower bound on `M01` / zero-code-review valid
acceptance **plus strict non-regression (zero hard-invariant violations)** on
`M05`/`M06`/`M11`/`M14`/`M18`/`M19`, (4) median `M15` time and `M16` cost
`<= 2×` that named comparator, and (5) full reporting of all pairwise contrasts,
baseline wins (including `SPARK` V1 pure-proof wins before `M07-F`), and
negative findings.

---

## Inherited open conflicts preserved untouched for Session 11 / semantic amendment

- **[PREP-0027 D12-02](PREP-0027-final-audit-conflicts.md):** `T304`
  `std::math::clamp` ordinary-mode invalid-range fault vs fuzz-only
  `WOLIO-CONTRACT-002` remains explicitly `OPEN`.
- **[PREP-0045 C45-01, C45-02, C45-03](PREP-0045-runtime-boundary-conflicts.md):**
  `C45-01` (`T302` stale `bounded for loop` prose), `C45-02` (`T308` 9-effect
  list vs `CORE_V3` 11 effects), and `C45-03` (`T306` `std::secret::to_bytes` vs
  `CORE_V3` §3 module inventory) remain explicitly `OPEN`.
- **[PREP-0046 C46-01](PREP-0046-agent-protocol-conflicts.md):**
  `MUTATION_SCHEMA_V1` §7 illustrative `detail_path` string vs normative
  `m-<sha256>.json` formula remains `OPEN` for Session 11 cleanup.
- **[PREP-0047 C47-01, C47-02](PREP-0047-evidence-release-conflicts.md):**
  Reconciled at candidate design in Session 9 (`policy: 2 / evidence: 3`
  upgrade preserving closed Schema 1/2, and `T315`/`T053` `ADR-020` `POST_REVIEW`
  & `M05` independence revisions); preserved in full audit lineage for Session 11.

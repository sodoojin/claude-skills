# Harness Audit — Detailed Scoring Rubric

Each layer is scored out of 20. Award partial credit per item. Score **quality**, not mere file
existence. Cite the file + line/section that justifies each score so the report is auditable.

---

## ① Task Specification — /20

| Item | Pts | Pass criteria |
|------|-----|---------------|
| Definition of Done exists | 8 | A "Definition of Done" (or equivalent) lists conditions that are **machine-verifiable** (concrete commands/outcomes), not vibes. 0 if absent; 4 if present but vague ("works well"). |
| Scope boundaries | 6 | Explicit in/out of scope; work is decomposed to feature granularity (one feature at a time / WIP=1). |
| Acceptance criteria | 6 | Per-feature acceptance criteria exist (e.g. `feature_list.json` descriptions or PRODUCT.md), specific enough that two readers would agree on "done". |

Red flag: a one-line task prompt with no DoD (the "starter" anti-pattern) → near zero.

## ② Context Provision — /20

| Item | Pts | Pass criteria |
|------|-----|---------------|
| Entry doc present | 5 | `AGENTS.md` or `CLAUDE.md` at repo root acts as the agent's starting point. |
| Right-sized + progressive disclosure | 5 | Entry doc is a *map, not a manual*: ~100 lines ideal (≤200 acceptable), links to detail docs in `docs/` rather than inlining everything. Penalize giant monoliths (Lost-in-the-Middle risk) and empty stubs equally. Deduct for: >300 lines or >~10–15% of context window (instruction bloat); low SNR (mostly irrelevant-to-typical-task rules); no priority signaling (HARD constraints not distinguished from soft guidance, or >~15 HARD rules); critical constraints buried mid-file instead of top/bottom; contradictory/stale rules. |
| Architecture & conventions | 5 | Layer boundaries, naming/export conventions, tech-stack versions documented (in entry doc or `docs/ARCHITECTURE.md`). Higher marks when key boundary rules are **enforced as executable checks** (Lecture 10) — lint rule / `grep` guard / CI ("renderer must not import `fs`"), checked every commit — not just prose. Bonus: agent-oriented error messages (what/why/**how to fix**) and a review-feedback-promotion habit (recurring review comments become automated checks). |
| Cold-start test | 5 | A brand-new session, with only the repo, can answer the five cold-start questions — **what** is it (→①②), **how structured** (→②), **how to run** (→③), **how to verify** (→④), **where it is now** (→⑤). Award 1 pt per question answerable *from a discoverable, committed file*. Buried/gitignored info = high discovery cost, does not count. |

## ③ Execution Environment — /20

| Item | Pts | Pass criteria |
|------|-----|---------------|
| Reproducible setup | 8 | `init.sh` (or documented equivalent) that installs + verifies + builds in one command, fail-fast. Full marks need a *warm start*: it doesn't just install but proves the foundation — e.g. runs the test suite with ≥1 passing example test (the framework is wired, not merely present). 0 if setup is undocumented/manual-guesswork (cold start, conventions only). |
| Pinned deps & tools | 6 | Lockfile present; runtime/tool versions pinned (`engines`, `.nvmrc`, `.tool-versions`, etc.). |
| Setup runs clean *(verification phase)* | 6 | When run, setup completes without error. `--no-run`: mark "not run" and score this item on documentation quality only (max 3). |

## ④ Verification Feedback — /20

| Item | Pts | Pass criteria |
|------|-----|---------------|
| Verification commands defined (3-tier) | 6 | test / lint / typecheck / build commands exist and are discoverable (scripts, CI, or docs). Full marks need a **three-tier termination check** (Lecture 9): ① static (lint/typecheck) → ② runtime/behavior (app starts, core path runs) → ③ end-to-end/integration. **Deduct hard for unit-tests-only / static-only** — mocked, isolated tests miss interface mismatches, state propagation, and env issues, so they enable premature "done". Bonus: failures emit *actionable* ("red-pen") messages with fix hints, not bare "test failed". |
| Per-feature evidence gates | 5 | Features carry **executable** completion evidence (Lecture 7) — a runnable verification command/output (e.g. `curl … | jq .status == 201`, `pytest tests/x`), not a boolean and not prose like "looks good". Bonus signal: an explicit WIP=1 / single-active-task rule and a scope surface (machine-readable task states) so the agent finishes one feature before starting the next. Deduct when many features sit `in_progress`/unverified at once (overreach/under-finish). |
| Verification actually passes *(verification phase)* | 5 | When run, the project's own verification bar passes. `--no-run`: mark "not run", score on definition quality only (max 2). |
| Worker/checker separation | 4 | An *independent* checker, distinct from the author (evaluator rubric, separate review pass, CI gate, tests written independently, planner→generator→evaluator). Self-grading is systematically lenient (calibration bias, Lecture 9), so completion judged by the same agent that wrote the code scores low here. |

**Verification gap rule:** if any feature is claimed `pass` but its verification command fails when
run, this layer is capped at **8/20** and a P0 finding is raised. The contradiction matters more than
the raw subscores.

**False-positive rule (Lecture 2):** even with *no* explicit "pass" claim, a project with no blocking
rules / stop conditions — nothing that can mark work **blocked or failed** (no required tests, no
enforced scope, no gate) — is a false-positive machine: every task silently "passes". Score the
"evidence gates" item at most **2/5** in that case and raise it as a P1 (or P0 if a verification
command is actually red). Loud failure is healthy; silent success is the defect.

## ⑤ State Management — /20

| Item | Pts | Pass criteria |
|------|-----|---------------|
| Progress log + decision log | 5 | `claude-progress.md` (or equivalent) records per-session goal, what was done, evidence, and next step. Award full marks only if the *why* is captured too — a decision log (`DECISIONS.md` or inline) noting chosen approach + rejected alternatives. Compaction keeps the "what" and drops the "why"; a project that never records the "why" loses design intent across sessions. |
| Session handoff + rebuild cost | 5 | A handoff doc lets a fresh session resume without re-discovery (`session-handoff.md`). Apply the rebuild-cost test: could a brand-new session reach a working state in ~3 min from artifacts alone? Strong handoffs carry four fields — repo state (commit hash), run state (test pass/fail), blockers, next action. Bonus signal: an explicit check-in/check-out routine in AGENTS.md/init.sh (read PROGRESS → verify → continue; update → verify → commit). |
| Machine-readable feature list + task breakdown | 6 | `feature_list.json` (or equivalent) is the harness **primitive** (Lecture 8) and single source of truth. Full marks need the **triple** per feature — behavior description + executable verification command + state (not_started/active/blocked/passing) — plus evidence; nothing deleted, only updated. Credit **pass-state gating**: the only path to `passing` is the verification command succeeding (the agent can't self-promote state), and no contradiction between the list and conversation/TODOs. Also credit a **task breakdown** (Lecture 6): ordered tasks each with an acceptance criterion, so a fresh session knows the *next step*. Missing next-step/breakdown is the most common reason a project fails the `--init-check` gate. |
| Clean-state discipline (5 dimensions) | 4 | A clean-state checklist and/or git-checkpoint convention covering all **five dimensions** (Lecture 12): ① build passes · ② tests pass (incl. pre-existing, in CI) · ③ progress recorded · ④ no stale artifacts (debug logs, temp files, commented code, TODOs, uncommitted changes) · ⑤ working standard startup path. Bonus: a quality document tracking per-module health, idempotent cleanup, and periodic harness simplification. Deduct for uncommitted/stale artifacts at rest — entropy is the default. |

**ACID lens (Lecture 3)** — use to judge state quality, not as extra points:
- **Atomicity** — one logical change = one commit; failed work rolls back cleanly (no half-done states).
- **Consistency** — a defined "consistent state" check (tests pass, lint clean) gates every commit.
- **Isolation** — concurrent agents don't race on shared state (per-agent progress file or branch).
- **Durability** — cross-session knowledge lives in git-tracked files, not session memory. "In someone's head" does not count.

---

## Grade bands

| Grade | Total |
|-------|-------|
| A | 90–100 |
| B | 75–89 |
| C | 60–74 |
| D | 40–59 |
| F | <40 |

A confirmed verification gap caps the overall grade at **C** regardless of total.

## Stack adaptation

The artifact names above are conventions from the JS/Electron course context. For other stacks, map
to equivalents and do not penalize the absence of a JS-specific file when an equivalent exists:

| Concept | JS | Python | Go | Rust |
|---------|----|--------|----|------|
| Deps/lock | package-lock.json | poetry.lock / requirements.txt | go.sum | Cargo.lock |
| Typecheck | tsc --noEmit | mypy / pyright | go vet / build | cargo check |
| Test | vitest/jest | pytest | go test | cargo test |
| Setup | init.sh / npm ci | init.sh / make setup | make / mage | cargo build |

The five layers and the verification-gap principle are stack-independent.

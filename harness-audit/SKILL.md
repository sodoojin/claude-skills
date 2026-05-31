---
name: harness-audit
description: Audit a project's documentation and harness completeness against harness-engineering theory (the five defense layers + Definition of Done + verification gap). Produces per-layer scores (0-100) and prioritized P0/P1/P2 improvement suggestions. Read-only — never modifies the target project. TRIGGER when the user wants to evaluate, score, grade, or review how "agent-ready" a repo is, asks "is this project well set up for AI agents / Claude Code / Codex", mentions harness completeness, AGENTS.md/feature_list/init.sh quality, or asks for harness/documentation gaps and improvement suggestions.
user-invocable: true
---

# Harness Audit

Evaluate how reliably an AI coding agent could work in a target project, scored against
harness-engineering theory. **Read-only**: this skill inspects and runs verification commands,
but never edits, creates, or deletes files in the target project. Output is a graded report
plus prioritized, actionable suggestions.

## Theory basis (the rubric anchor)

Reliability comes from five **defense layers** around the model, not from the model itself.
A project is "agent-ready" to the degree each layer is present AND verifiable:

1. **Task Specification** — explicit Definition of Done, scope boundaries, acceptance criteria
2. **Context Provision** — entry doc (AGENTS.md/CLAUDE.md), architecture/conventions, progressive disclosure, repo-as-system-of-record
3. **Execution Environment** — reproducible setup (init.sh), pinned dependencies/tool versions
4. **Verification Feedback** — test/lint/typecheck/build commands, per-feature evidence gates, worker/checker separation
5. **State Management** — progress log, session handoff, machine-readable feature list, clean-state discipline

The single most important principle this skill enforces: **a claim of "done" is not evidence.**
Files that *say* a feature passes mean nothing until the verification command is actually run.
The gap between claimed status and real result is the **verification gap** — surface it loudly.

The five layers map to five kitchen subsystems: **instruction** (recipe shelf), **tool** (knife rack),
**environment** (stove), **state** (prep station), **feedback** (quality window). Any one missing and
the kitchen still cooks — just always awkwardly. Reliability is the harness, not the model.

### Evaluation principles (what "good" looks like)

Apply these when scoring quality, not just presence:

- **Map, not manual.** The entry doc is a directory page, not an encyclopedia. ~100 lines is the
  target; overflow belongs in `docs/` read on demand. Penalize both bloated monoliths and empty stubs.
- **Instruction bloat is tech debt (Lecture 4).** A monolithic entry file fails in measurable ways:
  it eats the context budget (>200 lines / >~10–15% of the window is a red flag), buries critical
  rules in the **middle** where "Lost in the Middle" makes them ignored, and drops **instruction SNR**
  (how much of the file is relevant to a typical task). Check for: a routing file that links to topic
  docs vs one giant dump; HARD constraints clearly marked and **kept to ~15**, separated from soft
  guidance (priority signaling); critical constraints at the **top/bottom**, never mid-file; no
  contradictory or stale rules. Prefer "split into a topic doc" over "add another rule".
- **Constrain, don't micromanage.** A good harness enforces HARD invariants ("all endpoints require
  auth", "no sync I/O in the UI layer") but does not script every step. Reward enforced invariants;
  don't reward step-by-step over-specification.
- **False-positive test.** A harness with no blocking rules / stop conditions lets *every* task "pass"
  — even flawed ones. If nothing in the project can cause work to be **blocked or failed** (no gates,
  no required tests, no enforced scope), treat that as a layer ④ red flag **even when no explicit
  "pass" claim exists**. Silent success is the failure mode, not loud failure.
- **Worker ≠ checker.** Authoring and verification should be separable (tests, CI gate, eval rubric,
  review pass) — an agent grading its own work is systematically overconfident.
- **Harness rots like code.** Completeness decays as the project grows. Close the report by
  recommending a re-audit cadence (e.g. each milestone) rather than treating one pass as permanent.
- **Repo is the only system of record (Lecture 3).** Knowledge in Slack/Jira/someone's head does not
  exist for the agent. Only committed, discoverable files count — gitignored or uncommitted state is
  not portable harness.
- **Knowledge decay is worse than no docs.** A doc that references files, commands, or APIs that no
  longer exist actively misleads. When cheap to check, verify that doc-referenced paths/commands still
  resolve; flag stale references as findings.
- **Continuity: preserve the "why", minimize rebuild cost (Lecture 5).** Context windows are finite;
  long tasks span sessions and lose information. Treat the agent as a brilliant but *amnesiac*
  craftsman who needs a reliable journal. The test: could a fresh session resume in ~3 minutes from
  the persisted artifacts alone? Reward state that captures not just *what* was done (progress) but
  *why* (decision log — chosen approach + rejected alternatives), plus an explicit check-in/check-out
  routine. Missing continuity artifacts → drift, duplicated work, and silent goal-creep across sessions.
- **Initialization is a separate phase (Lecture 6).** Setup of the foundation (runnable env, a *verified*
  test framework with ≥1 passing example test, bootstrap contract, task breakdown, checkpoint) is a
  one-time investment distinct from feature work — repaid over the next 3–4 sessions. Reward a *warm
  start* (template/scaffold + documented startup) over a *cold start* (empty dir, conventions only).
  A key efficiency signal is **time to first verification**: how fast a fresh session reaches a passing
  check from the repo alone. For a full readiness pass/fail, the `--init-check` gate exists separately.
- **Scope discipline: WIP=1, executable completion evidence (Lecture 7).** Agents overreach (start many
  things) and under-finish (complete none) — symbiotic failures. Reward an explicit **single-active-task
  / WIP=1** rule in the harness, a **scope surface** externalized to a machine-readable file (task
  states: not_started/active/blocked/passing), and **completion evidence that is executable** ("curl
  returns 201", "pytest passes") rather than prose ("looks good"). Red flag: many features sitting
  `in_progress`/unverified at once — code volume correlates *negatively* with completion. Less-but-
  finished beats more-but-half-done.
- **Premature completion & calibration bias (Lecture 9).** Models are *systematically overconfident*
  (Guo 2017): "done" is felt, not proven. The harness must externalize the termination decision — the
  harness decides done, not the agent's self-report. Look for a **three-tier termination check**
  (static → runtime/behavior → end-to-end), each gating the next; **unit-tests-only is a red flag**
  because mocked/isolated tests can't catch interface mismatches, state-propagation, or env issues.
  Self-evaluation is reliably lenient, so an *independent* checker (separate evaluator, CI gate,
  planner→generator→evaluator) beats self-grading. And: no refactoring before core behavior is verified
  (completion-priority constraint) — it moves the verified/unverified boundary and can silently break it.
- **Executable architecture & review-feedback promotion (Lecture 10).** Architecture rules ("renderer
  must not import `fs`", "data parsed at the boundary") are worth little as prose — they must be
  **enforced as runnable checks** (lint rule, `grep` guard, CI), checked every commit, not waiting to be
  read. Treat them as 1-day-one preconditions: agents copy existing patterns, so unenforced boundaries
  drift each session. Bonus signals: agent-oriented error messages (what / why / **how to fix**) that
  form a self-correction loop, and a *review-feedback promotion* habit (recurring review comments become
  permanent automated checks) so the harness hardens over time instead of rotting.
- **Observability is a harness property (Lecture 11).** Without it, decisions are made blind, evaluation
  is subjective, and retries are blind guesses (30–50% of session time lost to re-diagnosis). Reward two
  layers: **runtime observability** — structured, machine-readable logs (correlation IDs, input/output,
  error context) that turn debugging from guesswork into a deterministic lookup, not ad-hoc `console.log`
  — and **process observability** — a sprint contract (scope / pass criteria / exclusions negotiated
  before coding, front-loading alignment) and an evaluator rubric (dimensional A/B/C/D scoring so two
  reviewers reach the same verdict). Both are designed in, not bolted on.
- **Clean state is a completion requirement (Lecture 12).** Entropy is the default (Lehman): without
  active cleanup, build/test pass-rates and new-session startup time decay sharply over weeks. A session
  is "done" only if it leaves a **clean state across five dimensions** — build passes, tests pass
  (including pre-existing ones, in CI), progress recorded, no stale artifacts (debug logs, temp files,
  TODOs), and a working standard startup path. "Clean up later" means never. Bonus: a *quality document*
  tracking per-module health so the codebase's trajectory is visible, idempotent cleanup, and periodic
  **harness simplification** (this audit IS that discipline — remove constraints the model has outgrown).

## Invocation

```
/harness-audit                    # audit the current working directory
/harness-audit <path>             # audit a specific project directory
/harness-audit <path> --no-run    # static analysis only; skip running verification commands
/harness-audit <path> --init-check # bootstrap readiness GATE (pass/fail), not a graded audit
```

Default behavior runs the hybrid audit (static + verification). `--no-run` makes it purely static.
`--init-check` switches to the bootstrap-readiness gate described under **Mode: --init-check** below —
a binary READY / NOT READY verdict instead of the graded 5-layer report.

## Workflow

Create a TodoWrite item per phase, then work through them in order.

### Phase 0 — Resolve target & scope
- Resolve the target path (argument, else cwd). Confirm it is a directory and looks like a project root.
- Detect the stack (package.json / pyproject.toml / go.mod / Cargo.toml …) to know which verification commands are meaningful.

### Phase 1 — Static scan (always)
Locate and read the harness artifacts. Use `references/rubric.md` for the full per-item scoring table.
Look for (names are conventional, accept reasonable equivalents):
- Entry/instruction docs: `AGENTS.md`, `CLAUDE.md`, `README.md`, `docs/ARCHITECTURE.md`, `docs/PRODUCT.md`
- Scope/state: `feature_list.json`, `claude-progress.md`, `session-handoff.md`, `clean-state-checklist.md`
- Environment: `init.sh` (or equivalent), lockfiles, `.nvmrc`/engines, CI config
- Verification: test/lint/typecheck/build scripts in `package.json` (or stack equivalent)

Run the **cold-start test** (Lecture 3): pretending you are a brand-new session with *only* the repo
(no chat history), can you answer these five questions from committed files alone?
1. **What** is this system? → AGENTS.md / README
2. **How** is it structured? → ARCHITECTURE.md / per-module docs
3. **How** do I run it? → Makefile / init.sh / package scripts
4. **How** do I verify it? → test / lint / typecheck commands
5. **Where** is it now? → PROGRESS.md / feature list / git
Anything unanswerable is a map gap where the agent will guess — record which questions fail.
Credit info only if it is *discoverable from the entry point*: something buried ten directories deep
or in an uncommitted/gitignored file has high **discovery cost** and barely counts (it exists but the
agent won't find it). This is exactly how a repo can have docs yet still fail the cold-start test.

Score each of the 5 layers out of 20 (total 100). Score **quality, not mere existence** — e.g. an
`AGENTS.md` that is 800 lines with no links scores low on progressive disclosure even though it exists.

### Phase 2 — Verification gap cross-check (skip if `--no-run`)
This is the heart of the audit. **Ask the user for approval before running anything.**
- Collect the verification commands the project claims as its bar: the Definition of Done commands
  in `AGENTS.md`, and/or the commands referenced as `evidence`/verification in `feature_list.json`,
  and/or standard scripts (`npm run check`, `npm test`, `npm run build`, etc.).
- Run them (prefer non-mutating ones: typecheck/lint/build/test). Run in background for long ones.
- Compare **claimed vs actual**:
  - If `feature_list.json` marks features `"pass"` but a verification command fails → **verification gap**. This caps layer ④ and becomes a P0 finding.
  - Record exact failing output as evidence (counts, first errors).
- Never "fix" anything. Only observe and report.

### Phase 3 — Report
Emit the report in the format below. Then stop. Do not modify the target project.

## Scoring → grade

Total /100. Bands: **A** 90-100 · **B** 75-89 · **C** 60-74 · **D** 40-59 · **F** <40.
A confirmed verification gap forces the overall grade no higher than **C** regardless of raw total,
because the project misrepresents its own state — exactly the failure harness engineering exists to prevent.

## Output format

```
하네스 완성도: <GRADE>등급 (<total>/100)   —  <target path>

레이어별 점수
① 작업 명세      <bar> <n>/20  — <one-line rationale>
② 컨텍스트 제공   <bar> <n>/20  — <one-line rationale>
③ 실행 환경      <bar> <n>/20  — <one-line rationale>
④ 검증 피드백    <bar> <n>/20  — <one-line rationale>
⑤ 상태 관리      <bar> <n>/20  — <one-line rationale>

⚠ 검증 격차: <claimed vs actual, or "없음">

우선순위 개선안
[P0] <critical: contradictions, missing verification, no Definition of Done> — <concrete action> (참조: <template path/url>)
[P1] <important gaps: missing init.sh, oversized entry doc, no handoff> — <concrete action>
[P2] <polish: progressive disclosure, evidence formatting> — <concrete action>
```

Render bars with 10 cells (filled = round(score/2)). Keep each rationale to one line.

### Suggestion rules
- **Prioritize by harm, not by effort.** P0 = the project lies about its state or has no way to verify
  itself. P1 = a defense layer is absent. P2 = a layer is present but weak.
- Every suggestion is **concrete and actionable** (name the file and the change), not "improve docs".
- When a course template fits, cite it: `docs/<lang>/resources/templates/` in the
  learn-harness-engineering repo (`AGENTS.md`, `feature_list.json`, `init.sh`, `claude-progress.md`,
  `session-handoff.md`, `clean-state-checklist.md`, `evaluator-rubric.md`).
- If a layer scores full marks, say so briefly — don't invent problems.
- **Affordance lens (Lecture 2).** Classify each gap as a *Gulf of Execution* (the agent wouldn't know
  HOW — missing instruction/context/setup → layers ①②③) or a *Gulf of Evaluation* (the agent can't
  tell if it's RIGHT — missing verification/state → layers ④⑤). Point each suggestion at the layer
  that closes its gulf.

## Mode: --init-check — bootstrap readiness gate

A focused **gate** (Lecture 6), not a graded audit. It answers one question: *can a fresh session
start real work here, or does the project still need an initialization phase?* Initialization is a
one-time investment that builds infrastructure (runnable env, verifiable test framework, bootstrap
contract, task breakdown, checkpoint); this mode verifies that investment landed. It does **not** build
anything — authoring the contract/tasks is the agent's job; this only checks the result.

Evaluate the **four bootstrap-contract conditions** — all four must pass for READY:
1. **Can start** — a setup/run command exists (`make setup`, `npm run dev`, `init.sh`, …) and, unless
   `--no-run`, completes cleanly (environment is actually runnable, not just documented).
2. **Can test** — a test framework is configured AND at least one example test **passes when run**
   (proves the framework itself is wired up, not merely installed). With `--no-run`, downgrade to
   "configured?" only and mark the pass-status as "not run".
3. **Can see progress** — a progress/state artifact exists (`PROGRESS.md`, `claude-progress.md`,
   feature list, or equivalent) so a new session knows the current state.
4. **Can find next step** — a task breakdown or explicit next-action exists (ideally ≥3 tasks each with
   an acceptance criterion), so the agent knows what to do without re-deriving the plan.

Also run the init checklist: setup succeeds from scratch · ≥1 passing test · a fresh session can answer
"how to run" and "how to test" from the repo alone (cold-start Q3+Q4) · task breakdown present ·
everything committed (clean or committed git state).

**Verdict rule:** READY only if all four conditions pass (and, when run, setup + example test are
green). Otherwise NOT READY, listing exactly which conditions block and the next action to close each.

### Output format (--init-check)

```
초기화 게이트: <✅ READY | ❌ NOT READY>   —  <target path>

부트스트랩 계약 4조건
[<✅|❌>] ① 시작 가능   — <evidence: command + run result, or "not run">
[<✅|❌>] ② 테스트 가능 — <framework + example-test pass/fail>
[<✅|❌>] ③ 진행 확인   — <artifact found / missing>
[<✅|❌>] ④ 다음 단계   — <task breakdown / next action found / missing>

초기화 체크리스트
[<✅|❌>] setup succeeds from scratch
[<✅|❌>] ≥1 passing example test
[<✅|❌>] fresh session can answer how-to-run + how-to-test from repo alone
[<✅|❌>] task breakdown present (≥3 tasks w/ acceptance criteria)
[<✅|❌>] everything committed

다음 액션 (초기화 완료까지)   ← only when NOT READY
1. <concrete step to close a failing condition> (참조: <template if applicable>)
2. ...
```

This gate composes with worker≠checker (Lecture 2): the agent builds the foundation, the gate blocks
work until the four conditions are objectively met — neither self-approves the other.

## Guardrails
- **Read-only.** Never edit/create/delete files in the target. The only writes allowed are TodoWrite items and the report to the user.
- **Ask before running** verification commands; honor `--no-run`. Prefer non-mutating commands; never run deploy/release/install-global or anything with side effects beyond the repo.
- **Evidence over assertion.** Any claim in the report about pass/fail must come from a command you actually ran (or be explicitly marked "static, not run").
- Adapt artifact names to the stack; absence of a JS-specific file is not automatically a zero if an equivalent exists.

See `references/rubric.md` for the full per-item scoring breakdown.

## Source & attribution

The five-layer rubric, the verification-gap principle, the `--init-check` bootstrap gate, and every
"(Lecture N)" reference in this skill are derived from the **Learn Harness Engineering** course:

- Repository: https://github.com/walkinglabs/learn-harness-engineering (`walkinglabs/learn-harness-engineering`)
- Local checkout used to build this skill: `/Users/sodoojin/ai-work/learn-harness-engineering`
- Basis: the 12 lectures under `docs/<lang>/lectures/` (lecture-01 … lecture-12) and the copy-ready
  templates under `docs/<lang>/resources/templates/` (`AGENTS.md`, `feature_list.json`, `init.sh`,
  `claude-progress.md`, `session-handoff.md`, `clean-state-checklist.md`, `evaluator-rubric.md`).
- The course in turn synthesizes OpenAI's "Harness engineering" and Anthropic's long-running-agent
  harness guidance; see each lecture's "더 읽을거리 / Further reading" for primary sources.

Captured at course commit `d9b90b9` (2026-05-28). The sibling `spec-review` skill shares this source.

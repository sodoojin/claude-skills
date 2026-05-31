---
name: spec-review
description: Review a single task spec — a Jira/Linear/GitHub ticket, an issue, or a work instruction — for agent-readiness, scored against harness-engineering theory (the behavior/verification/state triple + executable Definition of Done + WIP-sized scope). Tells you exactly what's missing (no verification command? vague behavior? no acceptance criteria? scope too broad?) and rewrites it into an agent-ready draft. Read-only. TRIGGER when the user wants to review/grade/lint a ticket, issue, or task description before handing it to an agent; asks "is this ticket clear enough for Claude/Codex?", "what's missing from this spec/ticket?", "review this Jira ticket"; or mentions a task lacking a verification command / behavior description / acceptance criteria.
user-invocable: true
---

# Spec Review

Lint a **single task specification** (ticket, issue, work instruction) for *agent-readiness*: could an
AI coding agent execute it reliably and know when it's done? **Read-only** — never edits or posts back
to the tracker. Output is a graded review plus a rewritten, agent-ready draft.

Scope note: this reviews ONE task description (text). It is the sibling of `harness-audit` (which
audits a whole repo) — keep that separation. If the user asks to evaluate a *project*, use harness-audit.

## Theory basis

An agent's failure usually traces to an under-specified task (Lecture 1). A spec is agent-ready when it
carries the **feature triple** (Lecture 8) plus the surrounding context an agent can't ask a human for:

1. **Behavior** — a concrete, *observable* outcome ("`POST /cart/items` returns 201"), not a noun
   phrase ("add cart").
2. **Verification** — an **executable** check (Lecture 7): a runnable command/output
   (`curl … | jq .status==201`, `pytest tests/x`), not "looks good" and not a bare boolean.
3. **Acceptance / Definition of Done** — machine-verifiable completion conditions (Lecture 1).
4. **Scope** — WIP-sized: completable in one session, with in/out boundaries (Lecture 7). Not "implement
   user management" (too broad) and not "add a name field" (too narrow).
5. **Context & affordances** — the files, conventions, and prior decisions the task touches, so the
   agent isn't guessing tribal knowledge (Lectures 2–3). The repo is the agent's only system of record.
6. **Dependencies / blockers** — prerequisites and what's out of reach (Lecture 7 scope surface).

The single principle: **a claim of "done" without an executable check is not done.** The most common —
and highest-impact — gap is a missing verification command.

## Invocation

```
/spec-review                      # review the spec pasted in the message / most recent context
/spec-review <path-to-file>       # review a .md/.txt/.json spec file
/spec-review <ticket-id-or-url>   # fetch from the tracker via MCP if available, else ask to paste
```

## Workflow

### Phase 0 — Resolve the input
- If the arg is a readable file path → read it. If it's pasted text → use it.
- If it looks like a ticket ID/URL (e.g. `PROJ-123`, a Jira/Linear/GitHub URL): try to fetch it via a
  connected tracker MCP — use ToolSearch (query e.g. "jira issue", "linear issue", "github issue") to
  find a fetch tool, then call it. If no tracker MCP is connected, say so and ask the user to paste the
  ticket text (do **not** fabricate ticket contents).
- Echo back the spec you're reviewing (or a short summary) so the user can confirm you got the right one.

### Phase 1 — Evaluate the six dimensions
Score each dimension. For each, decide ✅ present & strong / ⚠️ present but weak / ❌ missing, and cite
the exact phrase that justifies it (or note the absence). Be concrete — name what's missing and why an
agent would stumble on it. Weight **Behavior** and **Verification** most heavily; a spec missing an
executable verification command cannot exceed grade C no matter how good the prose.

### Phase 2 — Report + rewrite
Emit the report below. Always include a **rewritten agent-ready draft** that fills the gaps — inventing
reasonable, clearly-marked placeholders (`<…>`) where the source genuinely lacks the info, so the user
can see the target shape and fill the blanks. If a dimension is unknowable from the input, list it as an
**open question to resolve with the author** rather than silently guessing.

## Output format

```
작업 명세 리뷰: <GRADE>등급   —  <ticket id / file / "pasted">

차원별 평가
[<✅|⚠️|❌>] ① 동작 설명     — <관찰 가능한가? 근거 인용 / 부재>
[<✅|⚠️|❌>] ② 검증 명령     — <실행 가능한 명령 있나? 가장 흔한 누락>
[<✅|⚠️|❌>] ③ 완료 기준     — <기계 검증 가능한가>
[<✅|⚠️|❌>] ④ 범위          — <한 세션 크기? 너무 넓/좁>
[<✅|⚠️|❌>] ⑤ 컨텍스트/전제 — <파일·규칙·결정 참조? 암묵지 의존>
[<✅|⚠️|❌>] ⑥ 의존성/차단   — <선행·blocker 명시>

핵심 누락 (우선순위)
[P0] <agent-blocking gap, e.g. no verification command> — <how to fix>
[P1] <important gap> — <how to fix>

에이전트 친화적 재작성 초안
---
동작: <observable behavior>
검증: <executable command>
완료기준: <machine-verifiable conditions>
범위: <in / out, session-sized>
컨텍스트: <files / conventions / decisions to honor>
의존성: <prerequisites / blockers>
---

작성자에게 확인할 질문   ← only if some dimension is unknowable from the input
- <question>
```

Grade bands: A (agent-ready as-is) · B (minor gaps) · C (missing an executable verification) ·
D (behavior or scope also unclear) · F (one vague sentence, e.g. "add search").

## Guardrails
- **Read-only.** Never edit the source file or post comments/updates back to Jira/Linear/GitHub. The
  rewritten draft is a suggestion shown to the user; only post it if the user explicitly asks.
- **Don't fabricate ticket contents.** If you can't fetch a ticket, ask for the text. Mark every invented
  value in the draft as a `<placeholder>`.
- **Evidence over assertion.** Quote the spec's own words for each verdict; don't infer requirements that
  aren't there — surface them as open questions instead.
- One task per review. If handed an epic with many sub-tasks, say so and offer to review each, or to
  check whether it should be decomposed (Lecture 7 / 8 granularity).

## Source & attribution

The agent-readiness rubric — the behavior/verification/state triple, executable Definition of Done,
WIP-sized scope, and every "(Lecture N)" reference — is derived from the **Learn Harness Engineering**
course (especially Lectures 1, 7, and 8):

- Repository: https://github.com/walkinglabs/learn-harness-engineering (`walkinglabs/learn-harness-engineering`)
- Local checkout used to build this skill: `/Users/sodoojin/ai-work/learn-harness-engineering`
- Basis: `docs/<lang>/lectures/` (lecture-01 … lecture-12) and the templates under
  `docs/<lang>/resources/templates/`.
- The course synthesizes OpenAI's "Harness engineering" and Anthropic's long-running-agent guidance;
  see each lecture's "더 읽을거리 / Further reading" for primary sources.

Captured at course commit `d9b90b9` (2026-05-28). The sibling `harness-audit` skill shares this source.

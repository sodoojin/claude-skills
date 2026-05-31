# claude-skills

Personal [Claude Code](https://claude.com/claude-code) skills.

## Skills

### `harness-audit`
Audit a project's documentation and harness completeness against harness-engineering theory
(the five defense layers + Definition of Done + verification gap). Produces per-layer scores
(0–100) and prioritized P0/P1/P2 improvement suggestions. Read-only.

- `/harness-audit [path]` — graded 5-layer audit (static + verification)
- `/harness-audit <path> --no-run` — static analysis only
- `/harness-audit <path> --init-check` — bootstrap readiness gate (READY / NOT READY)

### `spec-review`
Review a single task spec — a Jira/Linear/GitHub ticket, an issue, or a work instruction —
for agent-readiness (behavior/verification/state triple + executable Definition of Done +
WIP-sized scope). Tells you what's missing and rewrites it into an agent-ready draft. Read-only.

- `/spec-review` — review the spec pasted in the message
- `/spec-review <file>` — review a `.md`/`.txt`/`.json` spec file
- `/spec-review <ticket-id-or-url>` — fetch via a connected tracker MCP, else ask to paste

## Install

Copy the skill directories into your Claude Code skills folder:

```sh
cp -R harness-audit spec-review ~/.claude/skills/
```

They then appear as `/harness-audit` and `/spec-review`.

## Source & attribution

The rubrics and every `(Lecture N)` reference are derived from the **Learn Harness Engineering**
course: https://github.com/walkinglabs/learn-harness-engineering — which in turn synthesizes
OpenAI's "Harness engineering" and Anthropic's long-running-agent harness guidance. See each
skill's `## Source & attribution` section for details.

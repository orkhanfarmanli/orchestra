# Harness reference

`conductor` runs in Claude Code natively and in any other agent harness that can spawn fresh subagents with file-edit and shell tools. Use the row for your harness.

## Tool & capability mapping

| Capability | Claude Code | Antigravity (`agy`) | OpenAI Codex CLI (`codex`) | Other agents |
| --- | --- | --- | --- | --- |
| Spawn fresh subagent | `Agent` (`subagent_type: general-purpose`, `model`, `effort`) | `invoke_subagent` (`TypeName: "self"`, `Model`) | `spawn_agent` (`worker` or `default`) | Native subagent / task tool with read, write, and shell access |
| Wait for subagent | Synchronous tool return | Async: end your turn (call no more tools) and wait for its message; never poll | Wait for spawned agents to finish | Per harness |
| Model & effort | Pass `model` and `effort` unless `inherit` | Pass `Model` unless `inherit`; effort is part of model selection or inherited (no separate `effort` arg) | Pass model / reasoning effort if supported, or configure via `.codex/agents/*.toml`; otherwise inherit | Pass if supported, otherwise inherit |
| Run a skill | `Skill` tool (`mattpocock-skills:tdd`, `mattpocock-skills:code-review`), or read `SKILL.md` when installed via `npx skills` | Read the skill's `SKILL.md` with `read_file` and follow it | Invoke skill or read its `SKILL.md` and follow it | Invoke skill or read its `SKILL.md` and follow it |
| Correctness review | Built-in `Skill` tool with `code-review` (`/review`), or `CORRECTNESS_REVIEW.md` if shadowed/unavailable | `CORRECTNESS_REVIEW.md` (parallel `invoke_subagent` lenses + adversarial verifier, scaled by `<review effort>`) | `CORRECTNESS_REVIEW.md` (parallel `spawn_agent` lenses + adversarial verifier, or sequential passes if depth-limited) | Native programmatic review skill if present; otherwise `CORRECTNESS_REVIEW.md` |
| Structured user prompt (`flagman`) | `AskUserQuestion` | `ask_question` | `request_user_input` (or end turn on the question) | Native question tool, or end turn on the question |

## Harness-specific notes

### Antigravity

- Use `TypeName: "self"` for ticket, final-review, fix-round, and `CORRECTNESS_REVIEW.md` reviewer/verifier subagents so they have file-read, git/shell, and `invoke_subagent` tools. Launch each review wave's subagents in a single turn so lenses run in parallel, then wait for all reports before launching the verifier.
- In parallel mode, call `invoke_subagent` for all newly claimed tickets in the same turn, then stop calling tools so notifications wake you as each ticket finishes. Keep git worktrees from `PARALLEL.md` (with `Workspace: "inherit"`) rather than Antigravity's `branch`/`share` workspace modes, so cherry-picking, shared test locking, and keeping failed worktrees work identically.
- Because `invoke_subagent` has no separate `effort` argument, omit effort on subagent calls unless the user passed a specific model variant (for example `Gemini Neon (High)`). `--review-effort` still controls review depth inside `CORRECTNESS_REVIEW.md` (number of parallel lenses, deep-trace scope, and adversarial verification).

### OpenAI Codex CLI

- `conductor` spawns ticket agents (depth 1), and each ticket agent runs `code-review` (two parallel subagents) plus `CORRECTNESS_REVIEW.md` (parallel specialist reviewers and an adversarial verifier — all depth 2, never nested deeper). That requires `agents.max_depth >= 2` in `~/.codex/config.toml`.
- Codex CLI's interactive `/review` command is for humans in the TUI, not a programmatic subagent skill, so ticket and final-review agents use `CORRECTNESS_REVIEW.md`.
- If `spawn_agent` inside a ticket or final-review subagent is rejected due to depth limits or sandbox settings, do not fail the ticket: run the Spec review, Standards review, and `CORRECTNESS_REVIEW.md` lenses + verification as separate, clean sequential passes in-context instead.

### Other agents

- If a harness has no subagent tool at all, `flagman` still works natively, while `conductor` and `fixer` cannot isolate ticket/fix contexts without subagents — report that clearly rather than silently implementing everything in one context.

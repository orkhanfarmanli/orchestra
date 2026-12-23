# Harness reference

`conductor` runs in Claude Code natively and in any other agent harness that can spawn fresh subagents with file-edit and shell tools. Use the row for your harness.

## Tool & capability mapping

| Capability | Claude Code | Antigravity (`agy`) | OpenAI Codex CLI (`codex`) | Other agents |
| --- | --- | --- | --- | --- |
| Spawn fresh subagent | `Agent` (`subagent_type: general-purpose`, `model`, `effort`) | `invoke_subagent` (`TypeName: "self"`, `Model`) | `spawn_agent` (`worker` or `default`) | Native subagent / task tool with read, write, and shell access |
| Wait for subagent | Synchronous tool return | Async: end your turn (call no more tools) and wait for its message; never poll | Wait for spawned agents to finish | Per harness |
| Model & effort | Pass `model` and `effort` unless `inherit` | Pass `Model` unless `inherit`; effort is part of model selection or inherited (no separate `effort` arg) | Pass model / reasoning effort if supported, or configure via `.codex/agents/*.toml`; otherwise inherit | Pass if supported, otherwise inherit |
| Run a skill | `Skill` tool (`mattpocock-skills:tdd`, `mattpocock-skills:code-review`) | Read the skill's `SKILL.md` with `read_file` and follow it | Invoke skill or read its `SKILL.md` and follow it | Invoke skill or read its `SKILL.md` and follow it |
| Correctness review | Built-in `Skill` tool with `code-review` | Fresh subagent (`invoke_subagent`) with the correctness-review prompt | Fresh subagent (`spawn_agent`) with the correctness-review prompt (or in-context pass if depth-limited) | Fresh subagent with the correctness-review prompt |
| Structured user prompt (`flagman`) | `AskUserQuestion` | `ask_question` | `request_user_input` (or end turn on the question) | Native question tool, or end turn on the question |

## Harness-specific notes

### Antigravity

- Use `TypeName: "self"` for ticket, final-review, and fix-round subagents so they have write, shell, and `invoke_subagent` tools.
- In parallel mode, call `invoke_subagent` for all newly claimed tickets in the same turn, then stop calling tools so notifications wake you as each ticket finishes. Keep git worktrees from `PARALLEL.md` (with `Workspace: "inherit"`) rather than Antigravity's `branch`/`share` workspace modes, so cherry-picking, shared test locking, and keeping failed worktrees work identically.
- Because `invoke_subagent` has no separate `effort` argument, omit effort unless the user passed a specific model variant (for example `Gemini Neon (High)`).

### OpenAI Codex CLI

- `conductor` spawns ticket agents, and each ticket agent runs `code-review` (which spawns two review subagents) plus the correctness review. That requires nested subagent depth (`agents.max_depth >= 2` in `~/.codex/config.toml`).
- If `spawn_agent` inside a ticket or final-review subagent is rejected due to depth limits or sandbox settings, do not fail the ticket: run the Spec review, Standards review, and correctness review as separate, clean in-context passes instead.

### Other agents

- If a harness has no subagent tool at all, `flagman` still works natively, while `conductor` and `fixer` cannot isolate ticket/fix contexts without subagents — report that clearly rather than silently implementing everything in one context.

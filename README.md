<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/mark-dark.svg">
    <img src="assets/mark-light.svg" alt="" width="96" height="96">
  </picture>
</p>

<h1 align="center">orchestra</h1>

<p align="center">
  Three agent skills that take a directory of tickets to reviewed commits.<br>
  Then they walk you through whatever still needs a human decision.
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/flow-dark.svg">
    <img src="assets/flow-light.svg" width="456" alt="The flow in five steps. /to-spec writes spec.md and /to-tickets writes issues/NN-slug.md, both from Matt Pocock's skills. /conductor implements, reviews and writes flags.md. /flagman has you decide each flag and writes fixes.md. /fixer implements the agreed fixes, uncommitted.">
  </picture>
</p>

## Skills

| Skill | Invoked as | What it does |
| --- | --- | --- |
| [conductor](skills/conductor/SKILL.md) | `/orchestra:conductor` or `/conductor <issues-dir> [model] [--impl-effort=<level>] [--review-effort=<level>] [--parallel[=N]]` | Runs one fresh subagent per ticket on the current branch, reviews the whole ticket set, runs fix rounds, and writes what needs you to `flags.md`. Never pushes or opens a PR. |
| [flagman](skills/flagman/SKILL.md) | `/orchestra:flagman` or `/flagman <path/to/flags.md>` | Walks `flags.md` one entry per turn. You answer fix or ignore, and agreed fixes are copied to `fixes.md`. |
| [fixer](skills/fixer/SKILL.md) | `/orchestra:fixer` or `/fixer <path/to/fixes.md> [model] [--impl-effort=<level>]` | Implements the agreed fixes in `fixes.md` with fresh subagents. Commits nothing. |

## Usage

In Claude Code (plugin namespaced):

```text
/orchestra:conductor .scratch/<feature-slug>/issues
/orchestra:flagman .scratch/<feature-slug>/flags.md
/orchestra:fixer .scratch/<feature-slug>/fixes.md
```

In Antigravity, Codex, Cursor, OpenCode, and other Agent Skills harnesses — or in Claude Code when installed via `npx skills` or when no other command has taken the name — invoke them explicitly with the short forms `/conductor`, `/flagman` and `/fixer` (or `$conductor`, `$flagman`, `$fixer` in Codex). All three skills set `disable-model-invocation: true` so agents never start a ticket loop on their own.

`/conductor` refuses to start on a dirty working tree, because ticket agents commit. `--parallel` runs up to N tickets at once in git worktrees and is described in [PARALLEL.md](skills/conductor/PARALLEL.md). `--impl-effort=<level>` on `/conductor` or `/fixer` runs the subagents at `low`, `medium`, `high`, `xhigh` or `max` effort. `--review-effort=<level>` on `/conductor` sets the level of the reviews those subagents run. Without the model or these flags, the [settings](#settings) apply. Harness-specific subagent and review behavior is documented in [HARNESSES.md](skills/conductor/HARNESSES.md).

## Settings

In **Claude Code**, run `/config` to change the defaults. The orchestra plugin adds a row for each setting there, and a run's own argument or flag takes precedence.

| Setting | Claude Code default | Other harnesses default | Applies to | Overridden by |
| --- | --- | --- | --- | --- |
| Subagent model | `opus` | `inherit` | Every subagent `/conductor` and `/fixer` start | `[model]` |
| Implementation effort | `inherit` | `inherit` | Every subagent `/conductor` and `/fixer` start | `--impl-effort` |
| Ticket review effort | `high` | `high` | The reviews each ticket agent runs | `--review-effort` |
| Final review effort | `xhigh` | `xhigh` | The reviews in `/conductor`'s final review | `--review-effort` |

`inherit` leaves the model or effort to the harness. Claude Code saves the settings in `~/.claude/settings.json` under `pluginConfigs["orchestra@orkhanfarmanli"].options`. Other harnesses inherit their own configured model and effort defaults unless overridden by arguments or flags.

## Why these exist

Matt Pocock's skills produce the spec and the tickets, and his `implement` skill builds one piece of work from them. These three skills cover what was still done by hand around that.

- **Running a whole ticket set.** `/conductor` works through every ticket in dependency order, with one fresh subagent per ticket, and verifies each one's commits before starting the next.
- **A correctness review on top of the spec review.** Matt's `code-review` checks the work against the spec and the repo's standards. Code can pass that and still be wrong, so every ticket and the set as a whole also get an independent correctness review: Claude Code's built-in `/review` when available, or [CORRECTNESS_REVIEW.md](skills/conductor/CORRECTNESS_REVIEW.md) (effort-scaled parallel specialist reviewers + an adversarial verifier) in harnesses without a native programmatic review skill.
- **A short list for the human.** Early runs put every review finding into `flags.md`. Fix rounds now settle the findings that have one obvious fix, so what remains is what needs your input.
- **One decision per turn.** Going over `flags.md` by hand in a new session every time became `/flagman`, which gives a summary and a recommendation for each entry and asks fix or ignore.
- **Deciding apart from fixing.** `/flagman` only evaluates and records what you agreed to. `/fixer` implements those fixes afterwards with fresh subagents.
- **A history of the feature.** `flags.md` keeps every finding, marked `[fixed]`, `[refused]` or `[agreed]`, and a corrected spec or ticket line keeps its old text as `[was: ...]`.

## Prerequisites

### Matt Pocock's skills (required)

> [!IMPORTANT]
> This flow is built on top of [mattpocock/skills](https://github.com/mattpocock/skills) and does not run without them.

`/conductor` reaches them in two ways, so both have to be in place.

1. The skills themselves (`implement`, `tdd`, and `code-review`).
   - **Claude Code:** install the plugin (`mattpocock-skills:tdd`, `mattpocock-skills:code-review`, and `implement` from the plugin's install directory):

     ```bash
     claude plugin install mattpocock-skills@claude-plugins-official
     ```

   - **Antigravity, Codex, and other agents:** install them into your agent's skills directory (for example `~/.agents/skills/`):

     ```bash
     npx skills add mattpocock/skills --skill implement --skill tdd --skill code-review --skill setup-matt-pocock-skills --skill to-spec --skill to-tickets
     ```

2. Tickets in his local-markdown layout. Run `/setup-matt-pocock-skills` once per repo and pick local files as the issue tracker, then produce the spec with `/to-spec` and the tickets with `/to-tickets`. That gives `/conductor` what it expects:

   ```text
   .scratch/<feature-slug>/spec.md
   .scratch/<feature-slug>/issues/<NN>-<slug>.md    **Status:** ready-for-agent, **Blocked by:** ...
   ```

### Agent-specific requirements

- **Claude Code:** v2.1.292 or later uses its built-in `code-review` (`/review`) skill. Prefer `claude plugin install` for Matt Pocock's skills so `code-review` stays namespaced as `mattpocock-skills:code-review`; if installed via `npx skills` into `.claude/skills/code-review` or `~/.claude/skills/code-review`, `/conductor` automatically falls back to [CORRECTNESS_REVIEW.md](skills/conductor/CORRECTNESS_REVIEW.md).
- **Antigravity:** works out of the box using `invoke_subagent` (`self`), `ask_question`, and the fallback [CORRECTNESS_REVIEW.md](skills/conductor/CORRECTNESS_REVIEW.md) pipeline.
- **OpenAI Codex CLI:** set `agents.max_depth = 2` (or higher) in `~/.codex/config.toml` so ticket subagents can run parallel review subagents for Matt's `code-review` and [CORRECTNESS_REVIEW.md](skills/conductor/CORRECTNESS_REVIEW.md); otherwise reviews run as clean sequential passes in-context.
- **Other agents:** `flagman` works in any agent. `conductor` and `fixer` require a harness that can spawn fresh subagents with file-edit and shell access.

## Install

### Claude Code

```bash
claude plugin marketplace add orkhanfarmanli/orchestra
claude plugin install orchestra@orkhanfarmanli
```

Updates are off until you turn them on once. Run `/plugin`, open **Marketplaces**, select `orkhanfarmanli` and turn on auto-update. From then on every push to this repo reaches you in the background. Without it, pull the latest with:

```bash
claude plugin update orchestra@orkhanfarmanli
```

### Antigravity

```bash
agy plugin install https://github.com/orkhanfarmanli/orchestra
```

Or install from a local clone with `agy plugin install /path/to/orchestra`.

### OpenAI Codex CLI

```bash
codex plugin marketplace add orkhanfarmanli/orchestra
codex plugin add orchestra@orkhanfarmanli
```

### Any agent (`npx skills`)

Install the three skills into any Agent Skills-compatible harness (Antigravity, Codex, Cursor, OpenCode, Claude Code, etc.):

```bash
npx skills add orkhanfarmanli/orchestra
```

Also install Matt Pocock's prerequisite skills via `npx skills` (see [Prerequisites](#prerequisites)). In Claude Code, installing via `npx skills` skips the `/config` plugin settings UI, so defaults fall back to `inherit` for model and implementation effort (`high` / `xhigh` for reviews) unless overridden by arguments or flags.

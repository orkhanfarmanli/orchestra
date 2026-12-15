<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/mark-dark.svg">
    <img src="assets/mark-light.svg" alt="" width="96" height="96">
  </picture>
</p>

<h1 align="center">orchestra</h1>

<p align="center">
  Three Claude Code skills that take a directory of tickets to reviewed commits.<br>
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
| [conductor](skills/conductor/SKILL.md) | `/orchestra:conductor <issues-dir> [model] [--impl-effort=<level>] [--review-effort=<level>] [--parallel[=N]]` | Runs one fresh subagent per ticket on the current branch, reviews the whole ticket set, runs fix rounds, and writes what needs you to `flags.md`. Never pushes or opens a PR. |
| [flagman](skills/flagman/SKILL.md) | `/orchestra:flagman <path/to/flags.md>` | Walks `flags.md` one entry per turn. You answer fix or ignore, and agreed fixes are copied to `fixes.md`. |
| [fixer](skills/fixer/SKILL.md) | `/orchestra:fixer <path/to/fixes.md> [model] [--impl-effort=<level>]` | Implements the agreed fixes in `fixes.md` with fresh subagents. Commits nothing. |

## Usage

```text
/orchestra:conductor .scratch/<feature-slug>/issues
/orchestra:flagman .scratch/<feature-slug>/flags.md
/orchestra:fixer .scratch/<feature-slug>/fixes.md
```

The short forms `/conductor`, `/flagman` and `/fixer` also work as long as no other command has taken the name.

`/conductor` refuses to start on a dirty working tree, because ticket agents commit. `--parallel` runs up to N tickets at once in git worktrees and is described in [PARALLEL.md](skills/conductor/PARALLEL.md). `--impl-effort=<level>` on `/conductor` or `/fixer` runs the subagents at `low`, `medium`, `high`, `xhigh` or `max` effort. `--review-effort=<level>` on `/conductor` sets the level of the reviews those subagents run. Without the model or these flags, the [settings](#settings) apply.

## Settings

Run `/config` to change the defaults. The orchestra plugin adds a row for each setting there, and a run's own argument or flag takes precedence.

| Setting | Default | Applies to | Overridden by |
| --- | --- | --- | --- |
| Subagent model | `opus` | Every subagent `/conductor` and `/fixer` start | `[model]` |
| Implementation effort | `inherit` | Every subagent `/conductor` and `/fixer` start | `--impl-effort` |
| Ticket review effort | `high` | The reviews each ticket agent runs | `--review-effort` |
| Final review effort | `xhigh` | The reviews in `/conductor`'s final review | `--review-effort` |

`inherit` leaves the effort to the harness. Claude Code saves the settings in `~/.claude/settings.json` under `pluginConfigs["orchestra@orkhanfarmanli"].options`.

## Why these exist

Matt Pocock's skills produce the spec and the tickets, and his `implement` skill builds one piece of work from them. These three skills cover what was still done by hand around that.

- **Running a whole ticket set.** `/conductor` works through every ticket in dependency order, with one fresh subagent per ticket, and verifies each one's commits before starting the next.
- **A correctness review on top of the spec review.** Matt's `code-review` checks the work against the spec and the repo's standards. Code can pass that and still be wrong, so every ticket and the set as a whole also get Claude Code's built-in correctness review.
- **A short list for the human.** Early runs put every review finding into `flags.md`. Fix rounds now settle the findings that have one obvious fix, so what remains is what needs your input.
- **One decision per turn.** Going over `flags.md` by hand in a new session every time became `/flagman`, which gives a summary and a recommendation for each entry and asks fix or ignore.
- **Deciding apart from fixing.** `/flagman` only evaluates and records what you agreed to. `/fixer` implements those fixes afterwards with fresh subagents.
- **A history of the feature.** `flags.md` keeps every finding, marked `[fixed]`, `[refused]` or `[agreed]`, and a corrected spec or ticket line keeps its old text as `[was: ...]`.

## Prerequisites

### Matt Pocock's skills (required)

> [!IMPORTANT]
> This flow is built on top of [mattpocock/skills](https://github.com/mattpocock/skills) and does not run without them.

`/conductor` reaches them in two ways, so both have to be in place.

1. The Claude Code plugin. Ticket agents call `mattpocock-skills:tdd` and `mattpocock-skills:code-review` by their plugin names. They read the `implement` skill's file from the plugin's install directory, because a subagent cannot expand `/implement`.

   ```bash
   claude plugin install mattpocock-skills@claude-plugins-official
   ```

2. Tickets in his local-markdown layout. Run `/setup-matt-pocock-skills` once per repo and pick local files as the issue tracker, then produce the spec with `/to-spec` and the tickets with `/to-tickets`. That gives `/conductor` what it expects:

   ```text
   .scratch/<feature-slug>/spec.md
   .scratch/<feature-slug>/issues/<NN>-<slug>.md    **Status:** ready-for-agent, **Blocked by:** ...
   ```

### Also required

- Claude Code v2.1.292 or later.
- Claude Code's built-in `code-review` skill, which the correctness reviews call at the ticket or final review effort.

## Install

```bash
claude plugin marketplace add orkhanfarmanli/orchestra
claude plugin install orchestra@orkhanfarmanli
```

Updates are off until you turn them on once. Run `/plugin`, open **Marketplaces**, select `orkhanfarmanli` and turn on auto-update. From then on every push to this repo reaches you in the background. Without it, pull the latest with:

```bash
claude plugin update orchestra@orkhanfarmanli
```

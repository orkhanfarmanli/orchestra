# Correctness review (fallback)

Multi-agent correctness review for harnesses without a built-in programmatic `/review` skill (such as Antigravity and OpenAI Codex CLI). Run this when `conductor` asks for a correctness review at `<review effort>` on `<target>`.

## Goal

Find high-signal correctness defects introduced or exposed by `<target>` — wrong results, silent failures, crashes, data loss or corruption, concurrency bugs, security holes, and broken callers — while suppressing false positives, style comments, and spec-coverage remarks. Every surviving finding must score **≥ 80** confidence against the actual code at the target commit with a concrete trigger path.

## Stage 1: Scope, preflight & intent

1. **Resolve the checkout directory.** If `<target>` names a worktree (`checked out at <worktree path>`), run every `git` command and read every file under `<worktree path>`. Otherwise use the repository root. Never assume the main checkout's `HEAD` matches `<target>` in parallel runs.
2. **Resolve the commit range.** Extract the git range from `<target>` (for example `<sha>..HEAD` or `<sha>..<branch>`). Run:
   - `git -C <checkout> log --oneline <range>`
   - `git -C <checkout> diff --stat <range>`
   If the diff is empty, stop and report `none`.
3. **Write a 2–3 line intent summary.** Summarize what `<range>` is trying to achieve from the commit messages and `--stat` file list. Pass this `<intent summary>` to every reviewer so intentional behavior changes are not misread as regressions.
4. **Pass coordinates, not raw diffs.** Give subagents `<checkout>`, `<range>`, `<intent summary>`, `<commit list>`, and `<diff stat>` — let each subagent run `git -C <checkout> diff <range>` and read full surrounding files itself so its context stays focused on its lens.

## Stage 2: Effort tiers & lens routing

Pick the tier matching `<review effort>` (default `high` if unset or `inherit`):

| Effort | Reviewer wave (parallel) | Verification wave |
| --- | --- | --- |
| `low` | 1 subagent covering applicable lenses briefly | Self-verified (confidence ≥ 80) |
| `medium` | 2 subagents: **(A)** Logic + Callers, **(B)** Concurrency/Data + Security | Self-verified (confidence ≥ 80) |
| `high` | Core lenses (1 + 2) + any conditional lens (3, 4) whose surface appears in the diff | 1 fresh adversarial verifier subagent |
| `xhigh` | All 4 specialist subagents unconditionally in **deep-trace** mode | 1 fresh adversarial verifier subagent |
| `max` | All 4 specialist subagents unconditionally in **deep-trace** mode | Parallel adversarial verifier subagents (batches of ≤5 candidates) |

At `high`, inspect `<diff stat>` and the diff briefly before dispatching: always spawn **Core** lenses 1 and 2, and spawn **Conditional** lenses 3 and/or 4 whenever their trigger surface is present (when in doubt, include the lens).

## Stage 3: Spawn reviewer wave

Launch all selected reviewers **in parallel in a single turn** with fresh contexts and read-only, no-subagent instructions:

- **Claude Code (when built-in `/review` is unavailable or shadowed):** `Agent` tool (`subagent_type: general-purpose`, `effort: <review effort>`) for each reviewer in parallel in a single turn.
- **Antigravity:** `invoke_subagent` with `TypeName: "self"` for each reviewer in the same turn, then end your turn and wait for all reports.
- **OpenAI Codex CLI:** `spawn_agent` for each reviewer in parallel and wait for all to finish.
- **Other harnesses:** native subagent tool with file-read and shell access (for `git` and grep).
- **Depth-limit fallback:** if your harness rejects nested subagent spawning (for example Codex with `agents.max_depth < 2`), run each selected lens and then the adversarial verification as separate, explicit sequential passes in-context rather than failing.

### The four lenses

Give each specialist only its own lens so reviewers stay independent and free of cross-lens anchoring. Every reviewer MUST read the enclosing functions/files around changed hunks and search outside the diff when checking boundaries.

1. **Logic, state & silent failures** *(Core — always on)*
   - Wrong results, inverted predicates, off-by-one errors, operator precedence bugs, misordered branches.
   - Boundary inputs: `null`/`undefined`, empty strings/collections, zero/negative/max values, encoding/locale/timezone edge cases.
   - Silent failures: broad `catch`/`except` blocks hiding unrelated errors, empty catches, swallowed errors that log and continue, unjustified fallback defaults, optional chaining (`?.`) or null coalescing masking required failures, or production code falling back to mock/stub behavior.
   - Broken local invariants, partial failures leaving corrupt state, or behavior on unspecified inputs that breaks what a reasonable caller or user expects.

2. **Callers, contracts & integration** *(Core — always on)*
   - Grep `<checkout>` for every modified, renamed, or removed function, method, class, type, route, event, config key, and schema field.
   - Find callers passing old signatures/shapes, consumers expecting old return values or side effects, and sibling sites missed by the change.
   - Check serialization/deserialization, API request/response contracts, ORM/query-vs-model assumptions, and cross-module boundary mismatches.

3. **Concurrency, lifecycle & data integrity** *(Conditional at `high` — select when diff touches async/concurrent code, locks, transactions, queues/jobs/webhooks, retries/timeouts, caches, resource handles, DB migrations, schema dumps, or backfills)*
   - Race conditions (TOCTOU, non-atomic read-modify-write, lost updates, ordering hazards), missing locks or transactions, rollback gaps.
   - Retry, webhook, queue, and job idempotency bugs; duplicate processing or dropped work on crash/timeout.
   - Migrations and schema drift: non-reversible or destructive schema changes, backfill bugs, lock-heavy migrations, or drift between migrations, schema dumps, and models.
   - Resource leaks (connections, file handles, timers, listeners), unbounded queries/loops/memory growth, cache/index invalidation drift, and data-loss paths.

4. **Security & trust boundaries** *(Conditional at `high` — select when diff touches authn/authz, permissions/entitlements/feature-flag gates, public endpoints, user/external input handling, file/URL/command execution, crypto/tokens, or secrets/logging)*
   - Missing or bypassed authentication, authorization, tenant isolation, or ownership checks (IDOR, privilege escalation).
   - Injection paths: SQL, shell/command, template, XSS, SSRF, path traversal, open redirects, unsafe deserialization.
   - Broken cryptographic, signature, token, or constant-time checks; mass assignment; secrets or sensitive PII exposed in logs, responses, or error messages.
   - Report only concrete, exploitable paths reachable across a real trust boundary.

### Confidence bar & false-positive exclusions

Both reviewers and verifiers apply this rubric — report or confirm only findings scoring **≥ 80**:
- **0–25:** Likely false positive, speculative, or pre-existing untouched issue.
- **26–50:** Style nitpick, refactoring preference, or something a linter/typechecker already catches.
- **51–75:** Real concern but low impact, contrived trigger, or unverified assumption.
- **80–89:** Verified important correctness defect with a concrete trigger path.
- **90–100:** Verified critical bug (wrong result on normal path, crash, data loss/corruption, broken caller, exploitable security hole).

Exclude from findings:
- Pre-existing bugs untouched and unexposed by `<range>`.
- Issues caught by linters or static typecheckers, or explicitly silenced in code (for example via a documented lint-ignore or intentional guard).
- Spec-coverage remarks, missing tests (unless a broken test masks a production bug at `xhigh`/`max`), naming, style, or refactoring suggestions.
- Hypothetical "what if X were null/invalid" claims that callers, types, or the framework already prevent.

### Reviewer subagent prompt

Fill `<checkout>`, `<range>`, `<intent summary>`, `<commit list>`, `<diff stat>`, `<lens name and bullets>`, and `<deep-trace addendum>` (include the deep-trace addendum only for `xhigh` and `max`).

```text
You are a read-only correctness reviewer. Do not modify any files or run mutating commands. Do all of this review yourself — never spawn subagents. All tools work; call them only when needed for a clear purpose.

Checkout: `<checkout>`
Range: `<range>`
Intent: <intent summary>
Commits:
<commit list>

Changed files:
<diff stat>

Your sole lens is **<lens name>**:
<lens bullets>

Process:
1. Run `git -C <checkout> diff <range>` to inspect every changed hunk.
2. Open the full files around non-trivial hunks in `<checkout>` and grep callers, callees, types, schemas, and tests across `<checkout>` to verify every boundary assumption.
3. Hunt strictly for high-signal correctness bugs introduced or exposed by `<range>` in your lens.
<deep-trace addendum>

Prove every candidate against the code before reporting it: trace the concrete trigger path from a real caller or entry point and verify that types, upstream guards, or framework guarantees do not already prevent it. Score confidence 0–100 and emit only findings scoring ≥ 80. Skip pre-existing untouched bugs, linter/typechecker issues, explicitly silenced lines, style/refactoring preferences, and spec/test-coverage remarks. If nothing scores ≥ 80 in your lens, output `none` — an empty report is a good result.

Output format (one bullet per candidate, or `none`):
- `[<severity: critical|high|medium> | <confidence>/100] <file>:<line>` — **<short title>**: <concrete trigger path, what fails, and the code/caller evidence proving it>.
```

**Deep-trace addendum (`xhigh` and `max` only):**
```text
4. Trace multi-hop callers and callees across module boundaries, inspect `git -C <checkout> log -n 5 --oneline -- <file>` on high-risk touched files for prior bug-fix invariants this change could regress, check cross-commit interactions across the full `<range>`, and inspect changed or covering tests for mocks or assertions that mask a broken production path.
```

## Stage 4: Adversarial verification (`high`, `xhigh`, `max`)

Collect all non-`none` candidates from Stage 3. If every reviewer reported `none`, stop and return `none`.

Otherwise, spawn a fresh read-only **adversarial verifier** subagent (or parallel verifiers at `max`, splitting candidates into batches of ≤5) using the same subagent mechanism as Stage 3. Pass only the candidate list and intent summary — omit reviewers' intermediate reasoning so the verifier challenges each claim with fresh eyes.

```text
You are a read-only adversarial code-review verifier. Do not modify any files or run mutating commands. Do all verification yourself — never spawn subagents.

Checkout: `<checkout>`
Range: `<range>`
Intent: <intent summary>

Candidate findings from automated reviewers:
<numbered candidate list>

Your job is to **disprove** each candidate against the actual code in `<checkout>` at `<range>`. For every candidate:
1. Open the cited file and lines in `<checkout>`, inspect `git -C <checkout> diff <range> -- <file>`, and trace callers, types, guards, framework behavior, and tests.
2. Assign an independent confidence score (0–100) and decide **CONFIRMED** or **DROPPED**:
   - **DROP** if confidence < 80, the code does not behave as claimed, an upstream guard/type/invariant/framework guarantee prevents the trigger path, the line is explicitly silenced/intentional, the bug is pre-existing and untouched/unexposed by `<range>`, a linter/typechecker catches it, or it is a style/refactor/spec-coverage remark.
   - **CONFIRM** only at confidence ≥ 80 with a verified `file:line`, a concrete reachable trigger path, and real impact (wrong result, silent failure, crash, data loss/corruption, security hole, race with real impact, or broken caller).
3. Deduplicate overlapping confirmed candidates into one sharpest finding.

Output two sections:
## Confirmed
One line per surviving finding (or `none`):
- `[<severity> | <confidence>/100] <file>:<line>` — <concise bug statement with trigger path and verified evidence>

## Dropped
One line per dropped candidate (or `none`):
- `#<N>` — <one-line disproving evidence with file:line>
```

## Stage 5: Return findings

Return the `## Confirmed` findings to the calling ticket or final-review workflow so it can apply its ticket-scope rules (dropping items covered by unworked tickets or intentional ticket choices), fix the important confirmed bugs, rerun affected tests, and record confirmed findings in `## Review findings`.

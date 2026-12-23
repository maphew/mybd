# Agent Instructions

This project uses **bd** (beads) for issue tracking. Run `bd prime` for full workflow context.

> **Role note (2026-08-10).** maphew stepped down as a Beads maintainer and is
> now a normal contributor to `gastownhall/beads`. This repo no longer merges,
> closes, labels, or triages upstream work, and the five scheduled automation
> lanes (pr-babysit, verify-babysit, solo-sweep, tri-daily, reap-test-debris)
> were stopped and deleted. The maintainer-era policy is preserved unchanged at
> [archive/PR_MAINTAINER_GUIDELINES.md](archive/PR_MAINTAINER_GUIDELINES.md) for
> reference — do not apply it. See bd memory `maintainer-role-stepped-down`.

## Conventions

"gh ..." : use gh cli to interact with GitHub
"gh {number} ..." : use gh cli on gastownhall/beads repo for issue or PR {number}
"bd ..." : use bd cli to interact with beads

When scripting over bd output, prefer `scripts/bdj <args>` over `bd <args>
--json`: it normalizes the output shape to always be a JSON array (object ->
[object], empty -> []), ending the jq shape-guessing failures (retro F-004).
For any counting, pass `-n 0` - bd listing commands silently cap at 100 rows.

## Global conventions

Cross-project agent policy (delegation tiers, Codex routing, the Workflow
standing opt-in, worktree and stash cautions, non-interactive shell flags,
signing format, GitHub etiquette, validation posture, session handoff) lives
canonically in `~/.config/agents/AGENTS.md`. On generic policy that file wins;
on repo specifics (scripts, paths, layout, bd/Dolt rules) this one does.

Claude Code imports it via `~/.claude/CLAUDE.md`, Codex via the
`~/.codex/AGENTS.md` symlink. **Amp and Kilo read only this file**, so those
sessions must open `~/.config/agents/AGENTS.md` themselves before relying on
any pointer below.

## Repository Layout

The cwd (`~/dev/mybd/`, repo `maphew/mybd`) is a personal coordination repo,
**not** the beads source tree. In these instructions, `<mybd-root>` means the
root of this coordination repo, wherever it is cloned on the current machine.

The beads source is a **bare repo at `.bare/` with `bd-main/` as its main
worktree** (both gitignored). This is not a nested clone — `bd-main/.git` is a
gitfile pointing at `.bare/`, and repo-wide config such as `core.hooksPath` and
the remotes live in `.bare/config`.

| Path | `origin` | `upstream` | Purpose |
|------|----------|------------|---------|
| `~/dev/mybd/` | `maphew/mybd` | - | Coordination: beads issues, notes, agent config |
| `~/dev/mybd/.bare/` | `maphew/beads` (fork) | `gastownhall/beads` | Beads object store |
| `~/dev/mybd/bd-main/` | (worktree of `.bare`) | | Beads source - code edits, builds, PRs happen here |

In `bd-main/`, `main` tracks `upstream/main`; topic branches push to `origin`
(the fork). Do not add a `gastownhall` remote to the cwd repo.

**Never `rm -rf` a path that came out of `git worktree list`.** Here that list
includes the bare repo itself (`.bare`), so a delete-loop over it destroys the
object store for every worktree at once. Procedure and the `git bundle`
snapshot rule: "Git worktrees" in `~/.config/agents/AGENTS.md`. Written down
2026-08-10 because exactly this happened; the bundle made it recoverable.

### Worktree Location

Use git worktrees by default, but do not create sibling review/source worktrees
at the `mybd/` repo root.

For Beads source worktrees:

```bash
git -C bd-main worktree add /abs/path/to/<mybd-root>/.worktrees/beads/<short-purpose> <branch>
```

Pass an **absolute** path: a relative path resolves against the git process's
cwd (i.e. `bd-main/`), silently creating `bd-main/.worktrees/...`.

The `mybd/` root should contain only the coordination repo files, the `.bare/`
object store, the `bd-main/` worktree, and ignored container directories such
as `.worktrees/`.

#### Coordination-repo worktrees

Coordination-repo work that makes **git commits** must run from a worktree on a
topic branch:

```bash
git worktree add .worktrees/mybd/<short-purpose> -b <branch>
```

Pure **bead-only** sessions may stay in the root checkout: bead state syncs via
Dolt (`bd dolt push`/`pull`), not git, so those sessions make no commits to
race over.

Why: on 2026-05-29 two agents shared the root checkout; one ran `git checkout`
mid-session, racing the other's commits.

##### Landing a coordination-repo branch

Finish the job: a topic branch is a workspace, not a deliverable. **Merge it to
`main` locally and push — do not open a PR against `maphew/mybd`.**

```bash
git -C <mybd-root> merge --no-ff <branch>   # from the root checkout
git -C <mybd-root> push
git worktree remove .worktrees/mybd/<short-purpose>
git branch -d <branch>
```

This is a single-owner repo: a PR here has no *human* reviewer, so it is a
queue with nobody serving it. Reports in particular go straight to `main`.
PRs remain right for `gastownhall/beads`, where there genuinely is review.

**Standing exception (owner directive maphew, 2026-08-17): open a PR here
deliberately to summon the automated reviewers** (Codex, Kilo) **when the
change warrants adversarial eyes** — guardrail/hook scripts, anything
security-adjacent, or logic where a bypass would be silent. Precedent: PR 33,
where two review rounds caught real quoted-option and short-flag bypasses in
`scripts/destructive-guard`. A PR opened under this exception is still yours
to serve: address findings, merge when green, delete the branch — do not
leave it queued. Plain doc/report/bead changes keep using the local
merge above.

If you cannot land — dirty tree, a decision you need the owner to make — say so
in the handoff **and** file a bead naming the branch. An unlanded branch that
nothing points at is invisible to the cold-start path (`bd ready`).

Never use bare `git stash` while parallel worktrees may be live: the stash
stack is shared repo-wide. See "Git worktrees" in `~/.config/agents/AGENTS.md`.

## Contributing upstream

We open PRs against `gastownhall/beads` like any other contributor. We do not
merge, close, label, or request-changes on anyone's PR, and we do not triage
the upstream issue queue.

Preflight for duplicate work first (see "Cross-vendor review before a PR" in
`~/.config/agents/AGENTS.md`). Here that means both of:

```bash
bd-main/scripts/pr-preflight.sh --search "<topic keywords>" --repo gastownhall/beads
git -C bd-main log --all --oneline --since=3.days -- <path you are about to edit>
```

The path-scoped query matters: parallel sessions commit locally before pushing,
so `gh pr list` cannot see this machine's own unpushed state.

### Red-team + cross-vendor review before an upstream PR

Two verification stages run before `gh pr create`, in one verb:

```bash
scripts/pr-open -C <worktree> --base main --search "<topic keywords>"
```

It runs the preflight, then **`scripts/red-team`** (adversarial verification),
then `codex-agent reviewer --diff` on the branch, and writes findings to
`.worktrees/.review-logs/<head-sha>.md`. **Reconcile the review findings
before posting** (see "Cross-vendor review before a PR" in
`~/.config/agents/AGENTS.md`).

`scripts/red-team` spawns an adversarial agent in a throwaway sandbox worktree
whose only job is to break the change: write failing tests against the new
code paths, hunt bypasses in grep/regex-based checks, verify test hermeticity
(isolation, randomized order, different cwd), and probe for silent
fixture-state dependence. Findings come back as structured P0–P3 JSON. While
P0/P1 findings remain, a builder agent fixes and commits, then the adversary
re-runs — max 3 rounds. If rounds exhaust with P0/P1 still open, the script
files a bead with the findings and the verdict is FAIL: **do not open that
PR; move to the next queue item.** The verdict lands in
`.worktrees/.review-logs/<head-sha>.redteam.json`. Run it standalone with
`scripts/red-team -C <worktree> --base main` (add `--no-fix` when the calling
session is the builder — rounds then count across invocations, prior findings
are re-injected for re-verification, and a clean rerun on an unchanged
previously-failing commit is refused rather than trusted).

`scripts/pr-review-gate` (a `PreToolUse` hook in `.claude/settings.json` and
`.codex/hooks.json`) blocks `gh pr create` until BOTH a review log and a
passing red-team verdict exist for the **exact commit** proposed; amending
re-arms it. Scripts source `scripts/lib/brew-path.sh` to re-add linuxbrew to
non-interactive PATHs (Bluefin's brew.sh is interactive-only since 2026-09);
if codex is still missing on a host with `~/.codex`, the gate BLOCKS rather
than standing down (mybd-zvups). Only a host with no codex at all stands down. Codex hook trust is
per-machine and command-hash-specific: after changing `.codex/hooks.json`,
review and trust the changed hooks in an interactive Codex `/hooks` screen,
then run `scripts/check-codex-hook-trust`. A registered but untrusted, modified,
disabled, or wrong-source hook does not count as active. To skip deliberately,
prefix with `MYBD_SKIP_XVENDOR=1` (review half) and/or `MYBD_SKIP_REDTEAM=1`
(red-team half) and say why in the handoff. Each hatch skips only its own
requirement. Smoke-test with
`scripts/test-pr-review-gate` and `scripts/test-red-team-gate`.

This matters more as a contributor than it did as a maintainer: nobody here can
wave a rough PR through.

### After a PR is open

Our own open PRs are the contribution surface. Upkeep policy (keep them
rebased and green, respond to review, close what you no longer want): see
"Cross-vendor review before a PR" in `~/.config/agents/AGENTS.md`.

One contributor-scoped patrol exists (2026-08-12, replacing nothing from the
maintainer era): **`scripts/index-babysit`**, a zero-token systemd user timer
(every 30 min) that (a) ticks checkboxes in the step-down handoff index
gastownhall/beads#5711 when the underlying PR/issue closes, (b) comments on
`mybd-jart4` once PR 4720 merges, and (c) flags fleet regressions — merge
conflicts, real FAILURE checks (cancelled ignored), *new* CHANGES_REQUESTED —
as comments on `mybd-ykt9f` for the next session to act on. **It only flags
and ticks; it never merges, rebases, closes, or pushes.** Sessions doing PR
work should read recent `mybd-ykt9f` comments. Install/refresh with
`scripts/install-index-babysit` from the main checkout; re-run it after any
unit-template change (deployed units drift — see bd memory
`a-tracked-systemd-unit-template-under-scripts-systemd`). Smoke-test with
`scripts/test-index-babysit`.

### Overnight fleet (phase 1)

`scripts/fleet` is the overnight lane supervisor (epic `mybd-vlsnv`; design and
failure-mode analysis in
[reports/2026-08-16-overnight-fleet-architecture.md](reports/2026-08-16-overnight-fleet-architecture.md)).
It filters `bd ready` through the gate-label primitive (beads labeled `human`
etc. are excluded; default pool mode `optin` additionally requires the
`fleet-ok` label), claims beads atomically and SERIALLY before spawning, then
runs up to `FLEET_LANES` (default 2) parallel `scripts/fleet-lane` processes,
each in its own worktree/branch (`fleet/<bead>`) with a wall-clock budget
(default 45min). Lanes run implement (codex builder) -> test -> `scripts/pr-open`
(preflight + red-team + cross-vendor review) and park for ratification; the
fleet NEVER merges, and PR creation is off (`FLEET_OPEN_PR=0`) until phase 2.
On budget exhaustion a lane commits WIP, files a handoff bead, and removes its
worktree - never a dirty worktree. `scripts/fleet-digest <run-dir>` renders the
morning digest. Smoke-test with `scripts/test-fleet`; validate a night with
`scripts/fleet --dry-run` first.

## Validation

Run the suite locally before proposing a change (see "Validation" in
`~/.config/agents/AGENTS.md`). There is no queue and no babysitter here: long
runs block the session that started them, so scope tests to what you touched
and run the full suite when it is worth the wait.

Test runs leak `dolt sql-server` processes and temp trees into `$TMPDIR`.
Nothing reaps them automatically any more — check for and clean up your own
debris after heavy runs:

```bash
pgrep -af 'dolt sql-server'
du -sh "${TMPDIR:-/tmp}"/beads-bd-tests-* 2>/dev/null
```

Only kill current-user servers rooted in the suite's own temp-dir patterns, and
never one younger than a run that might still be live.

On hosts where /tmp is a small tmpfs, point Go's scratch space at the home
disk before heavy builds or test runs; exact `GOTMPDIR`/`GOCACHE` commands are
in "Shell hygiene" in `~/.config/agents/AGENTS.md`. Observed here 2026-07-31:
20G tmpfs at 78%, linker died with 'No space left on device', a failure that
looks nothing like a disk problem. `codex-agent` (on `PATH`, canonical in
`-o-/bin/codex-agent`) already does this for delegated builds; in-session runs
must do it themselves. Sweep `beads-bd-tests-*` dirs older than a day.

### Windows / Daily Housekeeping

On Windows, confirm the `bd` on `PATH` is the expected version before running
housekeeping or bead commands:

```powershell
Get-Command bd
bd --version
Get-Content .beads/.local_version
```

The repo-local source build is `bd-main\bd.exe`. If `bd --version` is older
than `.beads/.local_version`, replace the stale PATH binary at
`C:\Users\Matt\.local\bin\bd.exe` with the repo-local binary, after confirming
no `bd` process is running. Keep a backup named for the old version.

Several repo scripts are Bash scripts. From PowerShell, run them through Git
Bash rather than invoking them directly, or prefer the `.ps1` wrapper beside the
extensionless script:

```powershell
scripts/check-beads-config.ps1
```

Run embedded-Dolt `bd`/`dolt` commands serially in this repo. Parallel `bd`
commands can leave Git helper processes or embedded-Dolt locks behind.

Daily start routine:

```powershell
git pull --rebase
bd prime
& 'C:\Program Files\Git\bin\bash.exe' scripts/check-beads-config
bd context --json
git -C bd-main fetch --all --prune
bd ready
bd list --status=in_progress
```

If a newer `bd` refuses to auto-apply pending schema migrations on this
remote-backed database, do not override it casually. Do not run
`BD_ALLOW_REMOTE_MIGRATE=1` unless you are explicitly acting as the single
designated migrator.

If `bd list` unexpectedly appears empty, do not restore `.beads` blindly. Run
`scripts/check-beads-config`; the live local database is
`.beads/embeddeddolt/mybd` (issue prefix `mybd-`, synced via the Dolt remote to
maphew/mybd), and stale config can point `bd` at the empty `beads` bootstrap
database. For the narrow known drift case, run
`scripts/check-beads-config --fix`. Use `scripts/pre-commit-beads-config` in
local commit hooks to reject accidental `.beads/metadata.json` changes away from
`mybd`; intentional renames require `MYBD_ALLOW_DB_RENAME=1`.

### General hygiene pass

The routine above is a **floor, not a ceiling**. After the pinned checks, spend
one pass on general hygiene and use judgment about what else looks crufty:

```bash
git worktree list                 # stale/abandoned worktrees (both repos)
git branch --merged main          # local branches already merged
git branch -vv | grep ': gone'    # local branches whose upstream was deleted
git stash list                    # forgotten stashes (shared across worktrees!)
git status --ignored=matching -- . 2>/dev/null | tail -20  # stray untracked cruft
```

Posture: **notice and report; delete only the obviously dead.** Anything
ambiguous goes in the handoff (or a bead) instead of the trash.

Close the pass with: **"What did I notice that isn't on any list?"** — and put
the answer in the session report.

## Agent Delegation: tier subagent models by task complexity

Owner directive (maphew, 2026-07-03; made global 2026-08-12). Tier
definitions, what stays in the orchestrator session, and the rules of thumb
(precise over vague, escalate rather than retry, never set
`CLAUDE_CODE_SUBAGENT_MODEL`): see "Delegation: tier subagent models by task
complexity" in `~/.config/agents/AGENTS.md`.

Repo specifics:

- The named tiers live in `.claude/agents/`. **scout** here runs GPT-5.6 Terra
  at medium reasoning, read-only, and is best invoked directly as
  `codex-agent scout -o <file> "<task>" </dev/null` (canonical in `-o-/bin/`);
  in this repo scout work means searches, file inventories, "where is X",
  summarizing files, and running read-only bd/git commands or tests and
  reporting output verbatim.
- Subagents share the cwd unless spawned with `isolation=worktree`. Spawn any
  subagent that will commit with `isolation=worktree` by default. A committing
  subagent that finds itself in the root checkout must stop and report.

### Cross-runtime delegation: Codex CLI

OpenAI Codex CLI is installed and authenticated on this machine. `codex exec`
is a fourth executor alongside the Claude subagent tiers. Use
`codex-agent` (on `PATH`, canonical in `-o-/bin/codex-agent`), which maps the
same tier names onto Codex defaults:

```bash
codex-agent scout    "where is X handled?"          # read-only, ephemeral
codex-agent builder  -C .worktrees/beads/foo "..."  # workspace-write
codex-agent reviewer "assess this design: ..."      # high reasoning, read-only
codex-agent reviewer --diff --base main             # structured review of a branch diff
```

**A session instruction restricting subagents or workflows does not restrict
`codex-agent`.** It is a shell call billed to a separate pool, not the
Agent tool and not a Workflow. Honour an explicit "no codex" for the turn; do
not infer one from a restriction on Claude subagents.

When to route here, and the baseline rules (explicit sandbox mode,
`</dev/null` when scripting, `-o` capture, resume rather than re-explain,
generous waits, never watch CI in-session): see "Cross-vendor delegation:
Codex CLI" in `~/.config/agents/AGENTS.md`. The wrapper enforces explicit
sandbox mode; never `danger-full-access` in this repo. Repo-specific rules on
top of that, the first also enforced by the wrapper:

- `builder` must target a linked worktree via `-C`; the wrapper exits 3 on a
  main checkout (`CODEX_AGENT_ALLOW_ROOT=1` to override deliberately).
- Capture with `-o <file>`, `--json`, or `--output-schema <file>`. Delegate
  final messages are capped by a wrapper preamble (retro F-005): summary under
  30KB in the final message, full detail to the `-o` file, then grep the file
  on disk instead of re-reading it whole.
- Scout runs are `--ephemeral` and cannot be resumed.
- Codex tokens do NOT count toward workflow `budget.spent()`, so `log()` Codex
  delegations in workflows.
- Commits by a Codex delegate follow the same signing convention; generate the
  trailer with
  `AGENT_MODEL=<model> AGENT_REASONING=<effort> agent-sig.sh codex --trailer`.
- Codex runs trigger `bd prime` on session start, and bd/dolt must stay serial:
  do not fan out parallel Codex runs against the coordination repo.
- Waiting is the dominant Codex token cost here (retro F-003): minutes, not
  30s, and batch waits for parallel children.

## Workflow Orchestration: standing opt-in

**Owner directive (maphew, 2026-07-03): multi-agent Workflow orchestration is
pre-authorized for every substantive task in this repo.** That directive plus
"Workflow orchestration: standing opt-in" in `~/.config/agents/AGENTS.md` is
the durable user opt-in the Workflow tool requires; the global section carries
when to reach for a workflow, the budget rules (+200k default, a soft
performance target and not a reliability ceiling, shared `budget.spent()`), the
stage-aggregate validation rule, `agent()` tiering, and the "no workflow"
override.

Repo addendum: **run bd/dolt operations serially inside workflows.** Parallel
bd commands can leave Git helper processes or embedded-Dolt locks behind.

When a bead is correlated with a gh issue or PR, check for drift.

When upstream beads work changes product surface area, read
[bd-main/engdocs/PROJECT_CHARTER.md](bd-main/engdocs/PROJECT_CHARTER.md).

Assume you are not working alone, and use git worktrees by default: see
"Working alongside others" and "Git worktrees" in `~/.config/agents/AGENTS.md`.

Write reports as md only — no html twins (policy 2026-07-07; read long Markdown
with [`mdo`](https://github.com/maphew/mdo)). Reports are tracked in git
deliberately: they are the retroactive "why" record behind decisions that commit
messages don't carry.

GitHub etiquette (answer 'why' when opening a PR, bodies to a file with
`gh ... --body-file`, autolink-safe references): see "GitHub" in
`~/.config/agents/AGENTS.md`. Here: write `#1234` or `owner/repo#1234`, never
`GH#1234`, and run `gh-body-lint <body-file>` (on `PATH`, canonical in
`-o-/bin/gh-body-lint`) before posting.

### Signing

Signature format and the "never guess `{model}`/`{reasoning}`, keep the
`unknown-*` placeholders" rule: see "Signing" in `~/.config/agents/AGENTS.md`.
Repo specifics:

- Generate the line with `agent-sig.sh` (on `PATH`, canonical in
  `-o-/bin/agent-sig.sh`; add `--trailer`).
- **Run it via the Bash tool / Git Bash, never the PowerShell tool.** The
  `{reasoning}` field is read from `CLAUDE_EFFORT`, exported only into
  Bash-tool subprocesses; a PowerShell-tool invocation silently produces
  `unknown-reasoning`. There is intentionally no `.ps1` wrapper.
  ```bash
  agent-sig.sh --trailer
  ```
- The model cache counts as a "default" for the do-not-infer rule: never sign
  from it.
- A Claude Code subagent inherits the parent's `CLAUDE_CODE_SESSION_ID`, so a
  transcript lookup there would return the orchestrator's model, not the
  subagent's. `agent-sig.sh` detects subagent shells via
  `CLAUDE_CODE_CHILD_SESSION=1` and signs with the `unknown-*` placeholders
  unless the orchestrator passes `AGENT_MODEL` / `AGENT_REASONING`
  explicitly — the orchestrator knows which tier it spawned; the child
  cannot see its own model. Covered in `-o-/scripts/test-agent-sig.sh`.

For Amp, run `agent-sig.sh amp` (auto-detected when
`AMP_CURRENT_THREAD_ID` is set). Amp threads are server-resident (orb /
any-machine pickup; the local thread store stopped receiving files ~2026-04),
so the script fetches the live payload with
`amp threads export $AMP_CURRENT_THREAD_ID` — model from
`messages[].usage.model`, effort from the per-message `agentMode`
(smart/low/rush/deep; pre-2026-08 builds called it `reasoningEffort`) — with a
local file for that exact thread as offline fallback, then the CLI log and
`~/.local/share/amp/session.json`. It deliberately never signs from "newest
local thread file": that is months stale and would guess. Do not hand-roll
this lookup; if the schema drifts again, fix the script.

Drop only the `claude-` model-family prefix (write `opus-4-6`).

### Amp session guardrails (mybd-lq8i.3)

Amp has no repo-hook system, so these are opt-in mechanical backstops; smoke
test all three with `scripts/test-amp-parity`.

- **Serial-Dolt enforcement**: prepend the shim directory to PATH at session
  start — `export PATH="<mybd-root>/scripts/agentbin:$PATH"`. The `bd` shim
  takes a repo-scoped flock; a parallel `bd` waits up to `MYBD_BD_LOCK_WAIT`
  seconds (default 90) then fails loudly with exit 199 instead of racing the
  embedded Dolt store.
- **Close evidence**: end Amp sessions with `scripts/amp-session-close` (wraps
  `session-close-check` and appends a signed evidence row to the git-tracked
  `retro/amp-close-ledger.tsv`), so close proof survives even when Amp's local
  thread store does not retain the transcript.

## Git hooks

A tracked, **opt-in** `.githooks/` tree backs the worktree convention: the
root-commit guard (`.githooks/pre-commit`, fires only in the MAIN checkout,
warns by default), `scripts/pre-commit-beads-config`, and the bd hook events.
It is **not** auto-enabled. Turn it on with:

```bash
git config core.hooksPath .githooks
```

`bd hooks install --beads` is known to silently flip `core.hooksPath` to
`.beads/hooks`, deactivating this set — `scripts/check-beads-config` warns on
that drift and `--fix` restores `.githooks`. Smoke-test with
`scripts/test-git-hooks`. Two env knobs tune the root-commit guard:

- `MYBD_ENFORCE_ROOT_GUARD=1` — make a root commit a hard block.
- `MYBD_ALLOW_ROOT_COMMIT=1` — escape hatch for a deliberate root commit.

## Postmortem-to-guardrail pipeline

Recurring session friction gets a MECHANICAL guard, not a paragraph (bead
mybd-uqzt8; docs are the fallback, not the fix). The pieces:

- **`scripts/session-mine`** — mines session transcripts for friction:
  commands redone after an error, destructive ops without a pre-flight
  inspect, first-run failures of newly written tests, wrong-cwd errors.
  `--last N` / `--session <id>` / `--summary`. session-close-check runs it
  over the current session as its check 6; findings that recur should
  become a wrapper assertion, hook, or gitattribute — file a bead.
- **`scripts/destructive-guard`** - PreToolUse shell hook (wired in
  `.claude/settings.json` and `.codex/hooks.json`) that blocks: `rm -r` on
  `.bare` paths, `rm -r` composed with `git worktree list` output, repo-wide
  `-X theirs/ours` merges, and checkout/restore takeovers of memory-bearing
  files. Inline
  escape hatches (`MYBD_ALLOW_BARE_DELETE=1`, `MYBD_ALLOW_WORKTREE_RM=1`,
  `MYBD_ALLOW_MEMORY_CLOBBER=1`) go on the command line so the excuse is in
  the transcript next to the act.
- **`scripts/agentbin/bd` shim** — besides serializing Dolt, refuses to run
  bd with no `.beads/` in cwd or any ancestor (exit 198;
  `MYBD_BD_ANYWHERE=1` to override).
- **`.githooks/pre-commit`** — blocks staged conflict markers in every
  worktree (`MYBD_ALLOW_CONFLICT_MARKERS=1` for a deliberate literal).
- **`.gitattributes`** — memory-bearing files (`retro/*.tsv`,
  `retro/findings.md`, `MEMORY.md`, `memory/**`) carry `merge=binary`: a
  both-sides merge conflicts loudly instead of silently interleaving.

Smoke-test the whole set with `scripts/test-guardrails` — every test fails
if its guardrail is removed.

## Non-Interactive Shell Commands

**ALWAYS use non-interactive flags**: `cp -f`, `mv -f`, `rm -f`, `rm -rf`,
`ssh`/`scp -o BatchMode=yes`, `apt-get -y`, `HOMEBREW_NO_AUTO_UPDATE=1`. `cp`,
`mv`, and `rm` may be aliased to `-i` on some systems and will hang the agent
on a y/n prompt. Full list: see "Shell hygiene" in
`~/.config/agents/AGENTS.md`.

## Documentation Regeneration

When regenerating beads CLI doc artifacts, build `bd` with
`CGO_ENABLED=0 -tags gms_pure_go` (or let `scripts/generate-cli-docs.sh` build
its own pinned binary). A default CGO build emits the full `bd federation` help
tree and produces ~500 lines of spurious churn versus CI. Set
`BD_DOCS_ALLOW_CGO=1` only for a deliberate full-federation regen.

## Cold-start handoff

The Session Completion protocol covers the **warm** handoff (prose a human
reads). This covers the **cold** handoff: the next actor is often a fresh agent
that reads only `bd prime` + `bd ready`. Prose in a closed bead or a report is
invisible to it. Before closing, self-ask the three questions from "Session
handoff" in `~/.config/agents/AGENTS.md`, read against bd: learnings go in
`bd remember` (surfaced at `bd prime`), not only in a report; every
deliverable, **a branch included**, is reachable from an OPEN bead or a memory
(a pointer only in a *closed* bead is a smell); and prose ordering like "after
/ gated-on / once X lands" carries a real dependency edge, because prose is
invisible to `bd ready`.

A warn-only mechanical backstop catches the cheap omissions. It never blocks:

```bash
scripts/session-close-check            # warn, exit 0 (Windows: .ps1)
scripts/session-close-check --strict   # exit non-zero if any warning fired
scripts/session-close-check --since <git-ref|RFC3339>
```

The session boundary comes from `.beads/.session-start` (written by the
`bd prime` SessionStart hook) or `--since`. If bd is unavailable the bd-backed
checks warn-skip. The judgment prompts above are the real work; the script is
only a backstop. `/session-close` runs both.

## Beads Issue Tracker

```bash
bd ready              # Find available work
bd show <id>          # View issue details
bd update <id> --claim  # Claim work
bd close <id>         # Complete work
bd dolt push          # Push beads data to remote
```

### Rules

- Use `bd` for ALL task tracking — do NOT use TodoWrite, TaskCreate, or
  markdown TODO lists
- Run `bd prime` for detailed command reference
- Use `bd remember` for persistent knowledge — do NOT use MEMORY.md files
- Search memories with `bd memories <keyword>`, never bare `bd config list`

**Architecture in one line:** issues live in a local Dolt DB; sync uses
`refs/dolt/data` on your git remote; `.beads/issues.jsonl` is a passive export.

## Session Completion

1. **File issues for remaining work**
2. **Run quality gates** (if code changed) — tests, linters, builds
3. **Update issue status** — close finished work, update in-progress items
4. **Push to remote**:
   ```bash
   git pull --rebase
   bd dolt push
   git push
   git status
   ```
5. **Clean up** — clear stashes, prune remote branches
6. **Hand off** — summarize changes, validation, issue status, blocked steps

This repo runs `agent.profile=team-maintainer` (owner directive maphew
2026-07-08): commit, sync, and push are routine work here. That knob is about
*this* repo's git flow and is unaffected by the upstream role change — an
explicit in-prompt "do not commit"/"do not push" still overrides.

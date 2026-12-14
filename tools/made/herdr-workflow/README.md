# herdr-workflow

Multi-agent layout for [Herdr](https://herdr.dev) on indra: one workspace per project, agents coordinated through PRs and status files instead of a lead agent watching panes.

## Why not a lead that watches

A lead agent polling worker panes burns tokens, fills its context with status noise, and serializes every decision through one agent. It works for 2-3 agents, then becomes the bottleneck. The fix: make the PR the shared state. Workers write state where the lead can read it in one glance.

## Layout

One Herdr workspace per project. Inside it, four pane roles:

| Pane | Role |
| --- | --- |
| `<project>-lead` | Dispatches tasks, reviews PRs by risk tier, merges. Reads files and PRs, never polls panes. |
| `<project>-<task>` | Worker. One git worktree per task, one agent per worktree. Writes code, opens PRs, shepherds its own PR to green. Never merges. |
| `<project>-review` | Fresh-context reviewer. Reads diffs only, posts findings, never writes code. |
| `<project>-ops` | CI status, logs, deploys. |

Pane naming: `<project>-<role>` for fixed roles, `<project>-<task-slug>` for workers.

## Coordination

- Each worker keeps a `STATUS.md` in its worktree root: state (working / blocked / done), PR link when open, blocker with the exact error. Under 10 lines, updated at each milestone.
- The lead reads `STATUS.md` files and PRs. Terminal output is for humans attaching to panes, not for agent-to-agent communication.
- Review depth follows the `risk-tiered-review` skill: Tier 1 PRs get the lead's full read, Tier 3 PRs merge on green CI plus reviewer pass. Review bandwidth is the real limit; cap workers at 3-4 per lead.
- Token discipline: workers keep context local, the lead reads summaries and diffs only, RTK compresses shell output, CodeGraph gives every agent the same codebase map.

## How risk-tiered review wires in

The full wiring doc lives in the standalone skill repo: [risk-tiered-review/HERDR.md](https://github.com/abelprasad/risk-tiered-review/blob/main/HERDR.md). The mapping below is the same system, kept here so a dev-rules clone is self-contained. If the two ever disagree, HERDR.md wins and this section gets updated to match.

Layer to pane:

| Layer | Who runs it | How |
| --- | --- | --- |
| 1. Pre-PR verification | Worker pane | Tests, typecheck, lint, and evidence (screenshot, repro output, preview URL) in STATUS.md and the PR description before the PR opens. No proof, no PR. |
| 2. Fresh-context AI review | Review pane | A session that never saw the writing context reviews the diff and PR description only. Findings ranked by severity, each flagged once. |
| 3. Risk-tiered human approval | Me, via the lead | The lead surfaces the PR with its tier named. I read by tier (below), then approve or send back. |
| 4. CI and tests | GitHub Actions | Red gate blocks merge. The worker shepherds its own PR (lifecycle below). |
| 5. Staged rollout | Ops pane | Preview deploy per PR; feature flag or ship-dark for anything user-facing or hard to reverse. |
| 6. Monitoring | Ops pane | Error tracking and alerts watched after merge through a defined soak window. |
| 7. Fast rollback | Ops pane | One-command revert or redeploy of the last good build, written in the PR description before merge. If rollback would take more than a few minutes, the PR gets split. |

Tier to attention:

| Tier | Reviewer pane | Lead | Me |
| --- | --- | --- | --- |
| **Tier 1** (auth, payments, migrations, deletes, public API, irreversible) | Full fresh-context review, blocking findings only | Reads the diff and the rollback plan | Full read. I approve every Tier 1 merge personally. |
| **Tier 2** (business logic with tests, flagged features, refactors, dependency bumps) | Full fresh-context review | Skims diff plus evidence | Skim plus evidence, about 5 minutes. |
| **Tier 3** (copy, docs, isolated UI, new tests, formatting) | Spot check | Summary plus green gate | Summary only. Merge on green. |

When unsure which tier, go one tier up. Tier is set by blast radius, not diff size.

PR lifecycle (the shepherd loop):

1. Lead writes the task brief into the worker's worktree: goal, constraints, tier guess, rollback expectation.
2. Worker builds in its worktree, runs layer 1, writes STATUS.md milestones as it goes.
3. Worker opens the PR: one change, tier named, evidence linked, rollback written.
4. Review pane runs layer 2 cold. Findings go on the PR, ranked, each flagged once.
5. Worker shepherds: watches CI, fixes failures and blocking findings, pushes, re-requests review. This is the [shepherd](https://github.com/chrisbanes/skills) loop (linked in the skills catalog, not vendored). Maximum three rounds; if round three does not converge, the lead re-scopes the change instead of looping.
6. Lead checks the tier gate: Tier 3 merges on summary plus green, Tier 2 gets my skim, Tier 1 waits for my full read.
7. Merge. Ops pane watches the soak window. Any escaped bug triggers the incident loop: which layer should have caught it, and that layer gets a new test, checklist item, or reviewer eval case before the incident closes.

Rules that keep the workspace honest:

- The writing agent never approves or merges its own change. The reviewer pane can request changes; it does not silently rewrite and approve.
- The lead dispatches and reviews; it never polls.
- Cap workers per lead at 3 to 4. Past that, the lead becomes the bottleneck and review quality drops.
- Circuit breaker: if the revert rate climbs over a rolling window, every tier drops one level of automation (Tier 3 gets Tier 2 reads) until the rate recovers.
- Track two numbers: revert rate and human approvals per PR. Volume up and reverts flat or down means the system works.

## Setup (indra)

```bash
# install (as the user who runs Claude Code)
curl -fsSL https://herdr.dev/install.sh -o /tmp/herdr-install.sh
sh /tmp/herdr-install.sh
herdr integration install claude

# the server needs a TTY; host it in tmux so it survives SSH disconnects
tmux new-session -d -s herdr-host ~/.local/bin/herdr

# create a project workspace and panes
herdr workspace create --cwd ~/dogsrun --label dogsrun
herdr pane rename w2:p1 dogsrun-lead
herdr pane split --pane w2:p1 --direction right --cwd ~/dogsrun-next-bump
herdr pane rename w2:p2 dogsrun-next-bump
```

Attach from anywhere with `herdr --remote <ssh-target>`; agents keep running after detach.

## Worker launch pattern

Each worker worktree carries two files: `BRIEF.md` (task, steps, rules, never-merge boundary) and `run-worker.sh` (the `claude -p` invocation with scoped `--allowedTools`). Launch with:

```bash
herdr pane run <pane-id> bash run-worker.sh
```

Scoped tools only (npm/git/gh plus file access for a bump task). No session-wide permission grants.

## First run

DOGSRUN, Dec 12, 2026: workspace with lead / next-bump / review / ops panes; first worker task is the Next.js 16.5.1 security bump, opening a Tier 2 PR under the risk-tiered template.

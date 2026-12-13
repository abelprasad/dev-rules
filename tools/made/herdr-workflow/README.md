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

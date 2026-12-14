# Changelog

## 0.1.5 — 2026-12-14

- Synced the Herdr wiring into `herdr-workflow`: layer-to-pane and tier-to-attention tables plus the 7-step PR lifecycle with the shepherd loop and its 3-round convergence cap, matching [risk-tiered-review/HERDR.md](https://github.com/abelprasad/risk-tiered-review/blob/main/HERDR.md) in the new standalone skill repo. HERDR.md is canonical if the two ever disagree.
- Fixed the skills index: added the missing `risk-tiered-review` row (8 made skills were claimed, 7 rows were shown), with a link to the standalone repo.

## 0.1.4 — 2026-12-12

- Rewrote repo narration in first person: this is my dev workflow, so the docs say "my" and "I" instead of naming me in third person. Skill bodies still address agents about me by name, since agents read those as instructions. Author bylines unchanged.

## 0.1.3 — 2026-12-12

- Renamed the repo from `skills` to `dev-rules`: this is Abel's workflow repo, meant to be cloned onto any device. Old URLs redirect. Install commands and docs updated to `abelprasad/dev-rules`; ADRs left immutable. The GitHub Pages explorer still lives at abelprasad.github.io/skills (separate site repo, API redirect covers the rename).

## 0.1.2 — 2026-12-12

- Added `herdr-workflow` (made tool 8): multi-agent Herdr layout on indra. One workspace per project; lead dispatches and reviews by risk tier, workers coordinate through PRs and STATUS.md instead of a lead watching panes, fresh-context reviewer as a permanent pane role. First run: DOGSRUN Next.js 16.5.1 bump.

## 0.1.1 — 2026-12-12

- Added `risk-tiered-review` (made skill 8, plugin 13): review agent-written code by risk, not by line count. Seven layers from pre-PR verification to fast rollback, fresh-context AI review, human approval scaled by blast radius, incident loop. Modeled on Anthropic's Claude Code team practice.
- Linked `shepherd` (chrisbanes/skills) in the liked catalog: PR babysitting loop that pairs with risk-tiered-review.

## 0.1.0 — 2026-11-16

First public release. One central repo for everything Abel likes and makes.

- 7 made skills: local-ponytail, summary, repo-packaging, qa-agent, check_owned_before_recommending, flagged_board_submit_handoff, screenshot_guided_portal_filing.
- 5 vendored liked skills: i-have-adhd (MIT), local-ui-ux-pro-max (MIT), ffmpeg-skill (MIT, SKILL.md + LICENSE only), motion-design (MIT), unslop (CC-BY-4.0).
- 6 linked-only liked skills: video-editing, ai-video-prompts, social-media-designer, claude-mem, security-audit, modern-web-guidance.
- 7 made tools: note-taker (with Outlook COM live calendar sync), standup-notes (with Azure DevOps input-file merge), dependency-watch, qa-agent, codegraph-rtk-setup, work-laptop-local-ai, agent-worktree.
- 2 liked tools: CodeGraph, RTK (install via codegraph-rtk-setup).
- 12 Claude Code plugins + marketplace manifest, validated with `claude plugin validate`.
- GitHub Pages explorer at https://abelprasad.github.io/skills/ — VS Code-style file explorer, live tree from the GitHub API with a snapshot fallback, per-file download, download-everything zip, installer front and center.
- Copy-install scripts for Claude Code, Cursor, Copilot, Codex, Gemini CLI, OpenCode, and local `~/.agents/skills`.
- 5 ADRs, MIT license, author byline.

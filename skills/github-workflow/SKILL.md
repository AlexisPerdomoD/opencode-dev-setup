---
name: github-workflow
description: Use when starting a new session, exploring a codebase, or getting context about a project hosted on GitHub or GitLab, and for general session-context rules. Trigger: contexto, explorar, convenciones, proyecto, arquitectura, plan.
---

# Repository Workflow (GitHub / GitLab)

Forge access policy: `AGENTS.md` → "Forge Access: Authenticated CLIs First". Issues/epics and PRs/MRs methodology: `forge-workflow` skill. Title, label, and commit conventions: `github-issues` skill.

## Getting Context at Session Start

1. **Specific project**: read `README.md`, `AGENTS.md` (if present), and `doc/` in the repo.
2. **Code structure**: use `glob`, `grep`, and `read` to navigate; use the `explore` subagent for broad searches.
3. **Forge and teams** (requires an authenticated CLI per `AGENTS.md`):
   - GitHub: identity with `gh api user --jq .login`; teams with `gh api user/teams` (or `gh api orgs/<org>/teams`); find repos with `gh search repos <term>` or `gh api search/repositories -f q=<term>`; work status with `gh issue list` / `gh pr list`.
   - GitLab: identity with `glab api user --jq .username`; projects with `glab repo list` / `glab api projects`; work status with `glab issue list` / `glab mr list`. If a subcommand does not exist, use `glab api <endpoint>`.

## Context Rules

- **Do not assume** that context from a previous session applies to the current one.
- **Ask** when the user's instructions are unclear.
- **User notes** about scope, priorities, or decisions → belong to that session only, not global rules.

## Planning

- Propose first, wait for approval before executing.
- Issues: methodology in `forge-workflow`, commands and conventions in `github-issues`; on GitLab, use `glab` and the GitLab API.

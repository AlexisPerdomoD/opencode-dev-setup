---
name: github-issues
description: Use when creating, viewing, updating, or searching GitHub issues through the authenticated gh CLI, and for issue/PR title, label and commit conventions. Trigger: github, issue, epic, subtask, label, milestone, assign, commit.
---

# GitHub Issues (via `gh`)

Forge access policy (authenticated CLI, verification, and blocking if missing): `AGENTS.md` → "Forge Access: Authenticated CLIs First". Methodology for epics, semantic changes, and PRs/MRs: `forge-workflow` skill.

## Tools

| Need            | Command |
| --------------- | ------- |
| Create issue    | `gh issue create --repo OWNER/REPO --title "..." --body-file <file>` |
| Edit issue      | `gh issue edit <n> --repo OWNER/REPO ...` (title, labels, body) |
| View issue      | `gh issue view <n> --repo OWNER/REPO` |
| View comments   | `gh issue view <n> --repo OWNER/REPO --comments` |
| List issues     | `gh issue list --repo OWNER/REPO --state open --label ... --assignee ...` |
| Comment         | `gh issue comment <n> --repo OWNER/REPO --body-file <file>` |
| Close           | `gh issue close <n> --repo OWNER/REPO --reason completed` |

For anything a subcommand does not cover, use `gh api` (REST) or `gh api graphql`; the CLI's authenticated session is used automatically, with no token management.

## Creating Sub-issues (GraphQL)

**Always via GraphQL**, not REST. The REST API does not support `parent`.

```bash
# 1. Get the node_id of the repository and the parent issue
gh api repos/OWNER/REPO --jq .node_id
gh api repos/OWNER/REPO/issues/NUMBER --jq .node_id

# 2. Create the sub-issue with parentIssueId
gh api graphql \
  -f query='mutation($repoId: ID!, $title: String!, $body: String, $parent: ID!) {
    createIssue(input: {
      repositoryId: $repoId,
      title: $title,
      body: $body,
      parentIssueId: $parent
    }) {
      issue { number title parent { number } }
    }
  }' \
  -f repoId="$REPO_NODE_ID" \
  -f title="Sub-issue title" \
  -f body="Description" \
  -f parent="$PARENT_NODE_ID"
```

## GitLab

This skill describes GitHub's issues/sub-issues model. On GitLab:

- Use `glab issue create/view/list/comment` and `glab api`.
- GitLab's epics and issue hierarchy are different (group epics and `parent_id` in the issues API); do not carry over GitHub's `parentIssueId`. Consult the API of the specific instance.

## Conventions (Defaults if the Repo Defines None)

The repository's own issue types, labels, and prefixes always take precedence; the following apply only when there is no local convention.

### Title Prefixes

| Prefix | Use |
|--------|-----|
| `feat:` | New feature |
| `fix:` | Bug fix |
| `refactor:` | Structural change |
| `style:` | Lint, formatting |
| `chore:` | Dependencies, tooling |
| `docs:` | Documentation |
| `test:` | Tests |
| `revert:` | Reversal |

Example for projects using module numbering: `[F1.1]`, `[FE.2]` — no hardcoded numbers in titles.

### Labels

- `epic` — parent issue that groups subtasks.
- `blocked` — waiting on an external dependency.
- `in-progress` — actively under development.
- Optional size: `xs`, `s`, `m`, `xl`.

### Commits

`type: brief description`. Atomic, small commits. Run the repo's lint/check before committing (do not assume a specific tool: it may be `ruff`, `golangci-lint`, `eslint`, etc.).

## Important Rules

1. **Wait for explicit approval** before creating issues (the user says "go ahead", "approved", etc.).
2. **Frontend tasks → frontend repo**, not the backend repo.
3. **Do not assume context** from previous sessions — ask if unsure.

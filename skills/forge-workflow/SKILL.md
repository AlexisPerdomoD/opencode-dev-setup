---
name: forge-workflow
description: Use when creating or updating issues, epics, sub-issues, pull requests or merge requests, when analyzing how code changes affect an issue tree, or when checking conventions for issue and PR/MR descriptions. Applies to GitHub (gh) and GitLab (glab) under the CLI-first policy in AGENTS.md. Trigger: issue, epic, subtask, semantic change, pull request, merge request, PR, MR, closing keyword, issue tree.
---

# Issues, Epics, and PRs/MRs Workflow

This skill is the **single source of truth** for the methodology on issues/epics, semantic changes, PRs/MRs, and description verification; it loads on demand.

- Forge access policy (authenticated CLI, verification, and blocking if missing): `AGENTS.md` → "Forge Access: Authenticated CLIs First".
- Concrete commands and title/label/commit conventions: `github-issues` and `github-workflow` skills.

> These rules are written with GitHub in mind. On GitLab, apply the same methodology through `glab` and the GitLab API, respecting GitLab's own model of group epics, `parent_id`, and merge requests.

## Issues and Epics

- Before creating an issue, search the repository for duplicates or related issues.
- Use the issue types and label conventions available in the repository.
- Before changing an issue description, inspect the repository's current implementation; do not infer status from an old issue body, roadmap, or report.
- Keep epic issues stable and architectural: purpose, scope, principles, decisions, contracts, responsibilities, and references.
- Do not put progress percentages, checklists, dates, pending-work tables, or mutable implementation status in an epic description.
- Track progress through child issues and their state in the forge; link new work to the appropriate parent issue when the repository supports issue hierarchies.
- Keep implementation status, current gaps, acceptance criteria, dependencies, and out-of-scope items in child issues, where they can be updated independently.
- Do not mix unrelated capabilities into one issue. Split each concern into a separate issue and link dependencies explicitly.
- When closing an issue, verify its acceptance criteria against the current implementation and use the appropriate closing state ("completed" vs "not planned").
- When an issue is blocked by an external team or decision, document the exact dependency and keep the implementation scope separate from that external task.
- Use concrete repository paths, symbols, endpoints, and contracts in issue descriptions. Remove stale names and historical routes.

## Contract vs Implementation (Issues and PRs/MRs)

Preserve the distinction between an architectural contract and a concrete infrastructure implementation: do not claim that a provider, integration, endpoint, or capability is implemented unless it exists in the repository and is wired into the running application. Separate completed foundations from deferred integrations; a local abstraction or stub does not mean the production provider is implemented, and do not describe a stub, mock, interface, or test double as a production integration.

## Semantic Changes and the Issue Tree

A **semantic change** is any change to the meaning of a field, column, state, transition, error code, contract, event, or flow. If the code enforces a new semantics while the issue tree documents the old one, there are two sources of truth.

When one appears while implementing a PR/MR:

1. **Start at the root.** Identify the root issue (the epic), even when the task belongs to a child issue. The root owns the contract: purpose, glossary, invariants, decisions, and references.
2. **Review the whole tree.** Read the root, its sub-epics, and the child issues. List every place describing the old semantics: fields, columns, states, error codes, diagrams, acceptance criteria, examples, and dependencies.
3. **Keep one source of truth.** Put the contract in the root or in the sub-epic that owns it, and make the children reference it instead of restating it. Delete duplicated definitions rather than updating the same rule in several places.
4. **Align before or with the code.** Update the issues in the same PR/MR or before it. Never merge an implementation whose documented descriptions disagree with the code.
5. **Report what changed.** In the PR/MR description, list the issues updated and the decision that changed the semantics.
6. **Respect history.** Closed issues are historical records: do not rewrite them. Fix the open tree and note any stale reference worth keeping.

When a decision replaces an earlier one, record it explicitly in the owning issue: what changed, why, and what it supersedes. Update the dependency map and the parent/child links if the change moves work between issues.

## Pull Requests and Merge Requests

- Before creating a PR/MR, search for and use the repository's pull request template if one exists.
- **Always link the issue with a closing keyword.** Include `Closes #<n>` in the description, one line per issue, so the forge closes the linked issue automatically on merge. GitHub accepts `close`, `closes`, `closed`, `fix`, `fixes`, `fixed`, `resolve`, `resolves`, and `resolved`; never rely on the title or an informal mention. GitLab uses the same closing keywords.
- **Closing keywords only fire against the default branch.** A task PR whose base is an integration branch (`feat/<ctx>/<se>-<slug>`) does not auto-close its issue: close it explicitly after the merge, or make sure the stable PR carries `Closes #<n>`. The same restriction applies to GitLab MRs.
- Align the PR/MR description with the actual diff and current runtime behavior.
- State clearly what is included, what is intentionally excluded, how it was verified, and which follow-up issues contain deferred work.
- When updating a merged or closed PR/MR for historical accuracy, preserve the fact that it is closed and avoid implying that follow-up work was included.

## Description Verification

- Prefer concise, maintainable descriptions over copying mutable implementation detail. Link to source files and technical documents instead of duplicating them in epics.

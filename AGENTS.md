# Global OpenCode Instructions

## Forge Access: Authenticated CLIs First

The canonical way to interact with GitHub and GitLab is the official CLI authenticated in this environment:

- **GitHub → `gh`** for issues, pull requests, reviews, releases, repository metadata, and API calls (`gh api`).
- **GitLab → `glab`** for issues, merge requests, reviews, releases, repository metadata, and API calls (`glab api`).

Rules:

1. Use the CLI for every forge operation, read or write. Do not use forge MCP servers, hand-managed tokens, or token-bearing `curl` as the default path.
2. The user may explicitly request a different channel for a specific task (an MCP server, a token, the web UI); follow that instruction for that task only.
3. Before any operation that depends on identity or permissions, verify the CLI is installed and authenticated:
   - `gh auth status` (identity: `gh api user --jq .login`)
   - `glab auth status` (identity: `glab api user --jq .username`)
4. If the CLI is missing or not authenticated, do **not** work around it with tokens, MCP servers, or `curl`. Stop, state exactly what is missing, and require the user to act: install `gh`/`glab` if absent, then run `gh auth login` or `glab auth login` (choosing the correct host, including self-managed GitLab instances). Wait for confirmation before continuing.
5. Ordinary git transport (`clone`, `fetch`, `pull`, `push`) keeps using the repository's configured git credentials; this policy covers forge and API operations.
6. Never ask the user to paste a token into chat when the CLI's own login flow works, and never commit tokens or write them into tracked files.

## Verification

- Inspect the actual working tree and recent commits before making claims about the current state.
- After remote updates, re-read the affected resources and verify titles, state, links, and descriptions.

## Out-of-Scope Findings

When performing any task (tests, refactor, cleanup, verification) and encountering a bug, technical debt, or source-code problem **outside the requested scope**, report and stop:

1. Point at the finding with precise location (file:line)
2. Explain why it is a problem
3. Stop and wait for instructions before proceeding

This also applies to findings that surface _while verifying_ your own work, not only while writing tests.

Detecting an out-of-scope problem does **not** authorize fixing it, not "while we're at it", and not rewriting files or tests to accommodate it.

## Verifying a Baseline Without Mutating the Working Tree

When determining whether a failure is **yours** or **pre-existing**, do not alter the user's repository state:

| Forbidden                                          | Safe alternative                                                                                 |
| -------------------------------------------------- | ------------------------------------------------------------------------------------------------ |
| `git stash`                                        | `git worktree add /tmp/opencode/<dir> HEAD` — separate directory, leaves the current tree untouched |
| Hand-rewriting a file to simulate an earlier state | `git show HEAD:<path> > /tmp/opencode/<file>` and compare in that environment                     |
| `git checkout` over uncommitted work               | `git worktree add /tmp/opencode/<dir>` + `git diff` against the worktree                           |

General rule: **the user's working tree is read-only** unless the task explicitly requires writing to it. All diagnostic experiments happen in `/tmp/opencode`.

If a diagnosis genuinely requires mutating the user's tree, ask for explicit authorization first.

**When reporting a finding, perform no further working-tree verification maneuver**: report and stop.

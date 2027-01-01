# Opencode Dev Setup

Reproducible [opencode](https://opencode.ai) (V2) configuration as a development tool.

## Setup

OpenCode reads its global config, CLI settings, instructions, and skills from
`~/.config/opencode` (or `$XDG_CONFIG_HOME/opencode`). This repository **is** that
directory, so clone it directly into the canonical path for every file to take
effect automatically:

```bash
git clone https://github.com/AlexisPerdomoD/opencode-dev-setup.git ~/.config/opencode
```

If you already cloned it elsewhere, symlink it into place (back up or remove any
existing `~/.config/opencode` first):

```bash
ln -s /path/to/opencode-dev-setup ~/.config/opencode
```

There are no dependencies to install: this repo contains only configuration,
instructions, and skills. Nothing has to be copied into individual projects —
`cli.json` is global-only, and `AGENTS.md` and `skills/` are discovered
automatically from the config directory.

## Structure

Installed at `~/.config/opencode` (or `$XDG_CONFIG_HOME/opencode`). OpenCode resolves
`opencode.json` (global config), `cli.json` (global CLI/TUI settings), `AGENTS.md`
(global instructions), and `skills/` (global skills) from this directory:

```
├── opencode.json          # Main config (MCP and schema)
├── cli.json               # OpenCode CLI/TUI preferences
├── AGENTS.md              # Global instructions (CLI-first, verification, out-of-scope)
├── README.md
└── skills/
    ├── forge-workflow/    # Issues/epics methodology, semantic changes, PRs/MRs
    ├── github-issues/     # gh commands and issue conventions
    └── github-workflow/   # Session context and forge discovery
```

## Forges: GitHub and GitLab (CLI-first)

The canonical way to interact with GitHub and GitLab is through authenticated official CLIs. The **full policy** (rules, identity checks, and blocking when the CLI or login is missing) lives in `AGENTS.md` → "Forge Access: Authenticated CLIs First". Ordinary git transport (`clone`, `fetch`, `pull`, `push`) keeps using the repository's configured git credentials.

Installation and login:

| Forge  | CLI    | Installation | Login |
| ------ | ------ | ------------ | ----- |
| GitHub | `gh`   | <https://github.com/cli/cli#installation> | `gh auth login` |
| GitLab | `glab` | <https://gitlab.com/gitlab-org/cli#installation> — e.g. `sudo xbps-install -S glab` on Void Linux or `sudo pacman -S glab` on Arch | `glab auth login` |

## Included Skills

Skills load on demand, depending on the task:

- **forge-workflow**: issues/epics methodology, semantic changes in the issue tree, PRs/MRs, and description verification.
- **github-issues**: `gh` commands for issues and sub-issues (GraphQL), title/label/commit conventions, plus notes for GitLab.
- **github-workflow**: session-start context and forge discovery commands with `gh`/`glab`.

## MCP

MCP servers are declared in `opencode.json` under `mcp.servers`. OpenCode V2 uses `"disabled": true` to keep a server declared without connecting it (there is no `enabled` field).

| Server     | Type  | Status              | Requirements             |
| ---------- | ----- | ------------------- | ------------------------ |
| `linkedin` | local | disabled by default | `uv`/`uvx` and a LinkedIn session |

### LinkedIn (optional)

To enable it, change `"disabled": false` in `opencode.json` (config reloads automatically) and make sure `uv`/`uvx` is on your PATH:

```bash
uvx mcp-server-linkedin@latest --status
uvx mcp-server-linkedin@latest --login
```

The session is stored in `~/.linkedin-mcp/`. This server uses the browser and the user's session rather than LinkedIn's official API; review the scraping risk before using it with a corporate account.

The GitHub and Slack MCPs were removed from the configuration: for GitHub/GitLab, the canonical path is the `gh`/`glab` CLIs. The previous configuration (including the Slack OAuth guide) remains in this repository's git history.

## Dependencies

This repo has **no Node.js dependencies** in its current state: no `package.json` or lockfiles.

- [opencode](https://opencode.ai) V2.
- `gh` — required for GitHub work.
- `glab` — required for GitLab work.
- `uv`/`uvx` — only if you enable the LinkedIn MCP.
- Node.js/pnpm — not required today. If a skill with Node dependencies is added later, use **pnpm** as the package manager (for security and memory efficiency) and commit only `pnpm-lock.yaml`.

---

**Author**: Alexis J Perdomo D — Backend Engineer (Go, Python, PostgreSQL)

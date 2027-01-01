# Opencode Dev Setup

Configuración reproducible de [opencode](https://opencode.ai) (V2) como herramienta de desarrollo.

## Setup

```bash
git clone https://github.com/AlexisPerdomoD/opencode-dev-setup.git
cd opencode-dev-setup
```

No hay dependencias que instalar: este repo solo contiene configuración, instrucciones y skills. OpenCode descubre automáticamente los skills de `skills/` y carga `AGENTS.md` como instrucciones globales.

## Estructura

```
├── opencode.json          # Configuración principal (MCP y schema)
├── cli.json               # Ajustes de la CLI/TUI de OpenCode
├── AGENTS.md              # Instrucciones globales (CLI-first, verificación, out-of-scope)
├── README.md
└── skills/
    ├── forge-workflow/    # Metodología de issues/epics, cambios semánticos y PRs/MRs
    ├── github-issues/     # Comandos gh y convenciones de issues
    └── github-workflow/   # Contexto de sesión y descubrimiento en forjas
```

## Forjas: GitHub y GitLab (CLI-first)

La vía canónica para GitHub y GitLab son las CLIs autenticadas. La **política completa** (reglas, verificación de identidad y bloqueo si falta CLI o login) está en `AGENTS.md` → "Forge Access: Authenticated CLIs First". El transporte git (`clone`, `fetch`, `pull`, `push`) sigue usando las credenciales git del repositorio.

Instalación y login:

| Forja  | CLI    | Instalación | Login |
| ------ | ------ | ----------- | ----- |
| GitHub | `gh`   | <https://github.com/cli/cli#installation> | `gh auth login` |
| GitLab | `glab` | <https://gitlab.com/gitlab-org/cli#installation> — p. ej. `sudo xbps-install -S glab` en Void Linux o `sudo pacman -S glab` en Arch | `glab auth login` |

## Skills incluidos

Los skills se cargan bajo demanda, según la tarea:

- **forge-workflow**: metodología de issues/epics, cambios semánticos en el árbol de issues, PRs/MRs y verificación de descripciones.
- **github-issues**: comandos `gh` para issues y sub-issues (GraphQL), convenciones de títulos, labels y commits; notas para GitLab.
- **github-workflow**: contexto al inicio de sesión y comandos de descubrimiento de forja con `gh`/`glab`.

## MCP

Los servidores MCP se declaran en `opencode.json` bajo `mcp.servers`. En OpenCode V2 se usa `"disabled": true` para dejar un servidor declarado sin conectarlo (no existe `enabled`).

| Servidor   | Tipo  | Estado                    | Requisitos              |
| ---------- | ----- | ------------------------- | ----------------------- |
| `linkedin` | local | deshabilitado por defecto | `uv`/`uvx` y sesión de LinkedIn |

### LinkedIn (opcional)

Para usarlo, cambia `"disabled": false` en `opencode.json` (la recarga de config es automática) y asegúrate de tener `uv`/`uvx` en el PATH:

```bash
uvx mcp-server-linkedin@latest --status
uvx mcp-server-linkedin@latest --login
```

La sesión se guarda en `~/.linkedin-mcp/`. Este servidor usa el navegador y la sesión del usuario, no la API oficial de LinkedIn; revisa el riesgo de scraping antes de usarlo con una cuenta corporativa.

Los MCPs de GitHub y Slack se retiraron de la configuración: para GitHub/GitLab la vía canónica son las CLIs `gh`/`glab`. La configuración anterior (incluida la guía de OAuth de Slack) permanece en el historial de git de este repositorio.

## Dependencias

Este repositorio **no tiene dependencias de Node.js** en el estado actual: no hay `package.json` ni lockfiles.

- [opencode](https://opencode.ai) V2.
- `gh` — requerido para trabajar con GitHub.
- `glab` — requerido para trabajar con GitLab.
- `uv`/`uvx` — solo si se habilita el MCP de LinkedIn.
- Node.js/pnpm — no requeridos hoy. Si en el futuro se añade una skill con dependencias de Node, se usará **pnpm** como gestor (por seguridad y eficiencia de memoria) y se commiteará únicamente `pnpm-lock.yaml`.

---

**Autor**: Alexis J Perdomo D — Backend Engineer (Go, Python, PostgreSQL)

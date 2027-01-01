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
├── AGENTS.md              # Instrucciones globales (issues, PRs, forjas, verificación)
├── README.md
└── skills/
    ├── github-issues/     # Issues, epics y sub-issues de GitHub vía gh
    └── github-workflow/   # Contexto, convenciones y acceso a forjas
```

## Forjas: GitHub y GitLab (CLI-first)

La forma canónica de interactuar con GitHub y GitLab son las CLIs oficiales autenticadas en el entorno, no servidores MCP ni tokens gestionados a mano:

| Forja  | CLI    | Verificar estado   | Autenticación    |
| ------ | ------ | ------------------ | ---------------- |
| GitHub | `gh`   | `gh auth status`   | `gh auth login`  |
| GitLab | `glab` | `glab auth status` | `glab auth login` |

- Issues, PRs/MRs, comentarios, labels, releases y llamadas a la API van por `gh`/`glab` (y `gh api`/`glab api` para lo que no cubra un subcomando).
- Si la CLI no está instalada o no está autenticada, el agente debe **detener la tarea y exigir la acción del usuario** (instalar la CLI y hacer login), en lugar de improvisar con tokens, `curl` o MCP.
- El transporte git habitual (`clone`, `fetch`, `pull`, `push`) sigue usando las credenciales git del repositorio; esta política aplica a operaciones de forja/API.
- Si el usuario pide explícitamente otro canal para una tarea concreta, se usa ese canal solo para esa tarea.

Instalación de las CLIs (según tu distribución):

- `gh`: <https://github.com/cli/cli#installation>
- `glab`: <https://gitlab.com/gitlab-org/cli#installation> — por ejemplo `sudo xbps-install -S glab` en Void Linux o `sudo pacman -S glab` en Arch; en otros sistemas usa los paquetes oficiales o los binarios del proyecto.

## Skills incluidos

- **github-issues**: creación y gestión de issues/epics/sub-issues de GitHub con `gh` (GraphQL para sub-issues). Incluye notas para el equivalente en GitLab.
- **github-workflow**: contexto de sesión, convenciones de commits/PRs y navegación de repositorios con `gh`/`glab`.

## MCP

Los servidores MCP se declaran en `opencode.json` bajo `mcp.servers`. En OpenCode V2 se usa `"disabled": true` para dejar un servidor declarado sin conectarlo (no existe `enabled`).

| Servidor   | Tipo  | Estado                     | Requisitos              |
| ---------- | ----- | -------------------------- | ----------------------- |
| `linkedin` | local | deshabilitado por defecto  | `uv`/`uvx` y sesión de LinkedIn |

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

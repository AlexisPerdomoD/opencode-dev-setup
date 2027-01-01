# Cómo obtener contexto

## Proyecto

- `README.md`, `AGENTS.md` si existe, `doc/` — configuración y arquitectura.
- `glob` + `grep` — estructura y navegación del codebase.
- `read` — archivos relevantes.

## Forja (GitHub / GitLab)

La vía canónica son las CLIs autenticadas; ver `AGENTS.md` ("Forge Access: Authenticated CLIs First").

- GitHub (`gh`):
  - `gh api user --jq .login` — identidad.
  - `gh api user/teams` — equipos del usuario (o `gh api orgs/<org>/teams`).
  - `gh search repos <query>` — encontrar repos.
  - `gh issue list` / `gh pr list` — estado de trabajo.
- GitLab (`glab`):
  - `glab api user --jq .username` — identidad.
  - `glab repo list` / `glab api projects` — proyectos.
  - `glab issue list` / `glab mr list` — estado de trabajo.
- Si la CLI no existe o no está autenticada, no improvises con tokens/MCP: repórtalo y exige el login correspondiente.

## Código

- Subagente `explore` — búsquedas amplias.
- `grep` / `glob` — navegación directa.

## Notas

Instrucciones del usuario sobre scope o prioridades = sesión actual, no globales. Preguntar si no está claro.

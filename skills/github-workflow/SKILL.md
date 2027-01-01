---
name: github-workflow
description: Use when starting a new session, exploring a codebase, or getting context about a project hosted on GitHub or GitLab. Also use when planning work, reviewing code, or asking about conventions. Trigger: contexto, explorar, convenciones, proyecto, arquitectura, plan.
---

# Workflow de repositorio (GitHub / GitLab)

## Convenciones de issues y PRs

Ver skill `github-issues` para el detalle de GitHub. La política de acceso a forjas (CLI autenticada) está en `AGENTS.md`, sección "Forge Access: Authenticated CLIs First".

## Obtener contexto al inicio de sesión

1. **Proyecto específico**: leer `README.md`, `AGENTS.md` (si existe), `doc/` del repo.
2. **Estructura del código**: `glob` y `grep` para navegar.
3. **Forja y equipos** (requiere CLI autenticada):
   - GitHub: identidad con `gh api user --jq .login`; equipos con `gh api user/teams` (o `gh api orgs/<org>/teams`); buscar repos con `gh search repos <término>` o `gh api search/repositories -f q=<término>`; estado de trabajo con `gh issue list` / `gh pr list`.
   - GitLab: identidad con `glab api user --jq .username`; proyectos con `glab repo list` / `glab api projects`; estado de trabajo con `glab issue list` / `glab mr list`. Si un subcomando no existe, usa `glab api <endpoint>`.
   - Si `gh` o `glab` no están instalados/autenticados, **detente y pide al usuario** `gh auth login` / `glab auth login`; no lo sustituyas con tokens o MCP.

## Reglas de contexto

- **No asumir** que el contexto de una sesión anterior aplica a la actual.
- **Preguntar** si las instrucciones del usuario no están claras.
- **Notas del usuario** sobre scope, prioridades o decisiones → son de esa sesión, no globales.

## Planning y Commits

- Commits: atómicos, una sola preocupación, prefijo de tipo.
- Planning: proponer primero, esperar aprobación antes de ejecutar.
- Issues: skill `github-issues` (GitHub); en GitLab usa `glab` y la API de GitLab.

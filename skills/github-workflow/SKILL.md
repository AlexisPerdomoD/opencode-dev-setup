---
name: github-workflow
description: Use when starting a new session, exploring a codebase, or getting context about a project hosted on GitHub or GitLab, and for general session-context rules. Trigger: contexto, explorar, convenciones, proyecto, arquitectura, plan.
---

# Workflow de repositorio (GitHub / GitLab)

Política de acceso a la forja: `AGENTS.md` → "Forge Access: Authenticated CLIs First". Metodología de issues, epics y PRs/MRs: skill `forge-workflow`. Convenciones de títulos, labels y commits: skill `github-issues`.

## Obtener contexto al inicio de sesión

1. **Proyecto específico**: leer `README.md`, `AGENTS.md` (si existe), `doc/` del repo.
2. **Estructura del código**: `glob`, `grep` y `read` para navegar; subagente `explore` para búsquedas amplias.
3. **Forja y equipos** (requiere CLI autenticada según `AGENTS.md`):
   - GitHub: identidad con `gh api user --jq .login`; equipos con `gh api user/teams` (o `gh api orgs/<org>/teams`); buscar repos con `gh search repos <término>` o `gh api search/repositories -f q=<término>`; estado de trabajo con `gh issue list` / `gh pr list`.
   - GitLab: identidad con `glab api user --jq .username`; proyectos con `glab repo list` / `glab api projects`; estado de trabajo con `glab issue list` / `glab mr list`. Si un subcomando no existe, usa `glab api <endpoint>`.

## Reglas de contexto

- **No asumir** que el contexto de una sesión anterior aplica a la actual.
- **Preguntar** si las instrucciones del usuario no están claras.
- **Notas del usuario** sobre scope, prioridades o decisiones → son de esa sesión, no globales.

## Planning

- Proponer primero, esperar aprobación antes de ejecutar.
- Issues: metodología en `forge-workflow`, comandos y convenciones en `github-issues`; en GitLab usa `glab` y la API de GitLab.

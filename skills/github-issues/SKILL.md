---
name: github-issues
description: Use when creating, viewing, updating, or searching GitHub issues through the authenticated gh CLI. Also use when analyzing a repository to plan issues or epics with subtasks. Trigger: github, issue, epic, subtask, label, milestone, assign.
---

# GitHub Issues (vía `gh`)

## Herramientas

Toda operación contra GitHub se hace con `gh` (ver la política "Forge Access: Authenticated CLIs First" en `AGENTS.md`). Si `gh` no está instalado o no está autenticado, **detente y exige** `gh auth login`; no uses tokens, `curl` con tokens ni MCP.

| Necesidad      | Comando |
| -------------- | ------- |
| Crear issue    | `gh issue create --repo OWNER/REPO --title "..." --body-file <archivo>` |
| Editar issue   | `gh issue edit <n> --repo OWNER/REPO ...` (título, labels, body) |
| Ver issue      | `gh issue view <n> --repo OWNER/REPO` |
| Ver comentarios| `gh issue view <n> --repo OWNER/REPO --comments` |
| Listar issues  | `gh issue list --repo OWNER/REPO --state open --label ... --assignee ...` |
| Comentar       | `gh issue comment <n> --repo OWNER/REPO --body-file <archivo>` |
| Cerrar         | `gh issue close <n> --repo OWNER/REPO --reason completed` |

Para lo que no cubra un subcomando, usa `gh api` (REST) o `gh api graphql`.

## Crear sub-issues (GraphQL)

**Siempre vía GraphQL**, no REST. La REST API no soporta `parent`.

```bash
# 1. Obtener los node_id del repositorio y del issue padre
gh api repos/OWNER/REPO --jq .node_id
gh api repos/OWNER/REPO/issues/NUMBER --jq .node_id

# 2. Crear el sub-issue con parentIssueId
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
  -f title="Título del sub-issue" \
  -f body="Descripción" \
  -f parent="$PARENT_NODE_ID"
```

`gh api` usa la sesión autenticada de la CLI; no hace falta gestionar tokens.

## GitLab

Este skill describe el modelo de issues/sub-issues de GitHub. En GitLab:

- Usa `glab issue create/view/list/comment` y `glab api`.
- Los epics y la jerarquía de issues de GitLab son distintos (epics de grupo y `parent_id` en la API de issues); no traslades `parentIssueId` de GitHub. Consulta la API de la instancia concreta.
- Si `glab` no está instalado o autenticado, detente y exige `glab auth login`.

## Prefijos de título

| Prefijo | Uso |
|---------|-----|
| `feat:` | Nueva funcionalidad |
| `fix:` | Corrección de bug |
| `refactor:` | Cambio de estructura |
| `style:` | Lint, formato |
| `chore:` | Dependencias, tooling |
| `docs:` | Documentación |
| `test:` | Tests |
| `revert:` | Reversión |

Sub-issues de proyecto: `[F1.1]`, `[FE.2]` — sin números hardcodeados en títulos.

## Labels

- `epic` — issue padre que agrupa subtasks.
- `blocked` — esperando dependencia externa.
- `in-progress` — en desarrollo activo.

Tamaño opcional: `xs`, `s`, `m`, `xl`.

## Commits

`tipo: descripción breve`. Commits atómicos y pequeños. Pasa el lint/check definido por el repositorio antes de commit (no asumas una herramienta concreta: puede ser `ruff`, `golangci-lint`, `eslint`, etc.).

## Reglas importantes

1. **Esperar aprobación explícita** antes de crear issues (el usuario dice "dale", "approved", etc.).
2. **Frontend tasks → repo de frontend**, no en el repo de backend.
3. **No asumir contexto** de sesiones anteriores — preguntar si no estás seguro.

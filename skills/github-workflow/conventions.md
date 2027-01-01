# Convenciones de issues y commits

Ver skill `github-issues` para detalle completo.

## Resumen

- **Sub-issues**: siempre GraphQL con `parentIssueId` (GitHub).
- **Prefijos**: `feat:`, `fix:`, `refactor:`, `style:`, `chore:`, `docs:`, `test:`, `revert:`.
- **Labels**: `epic` para padres, `blocked`/`in-progress` según estado.
- **Commits**: atómicos, pequeños, prefijo de tipo.

## Importante

- Crear issues con `gh issue create` (GitHub) o `glab issue create` (GitLab), nunca con herramientas MCP.
- Frontend tasks → repo de frontend.

---
name: forge-workflow
description: Use when creating or updating issues, epics, sub-issues, pull requests or merge requests, when analyzing how code changes affect an issue tree, or when checking conventions for issue and PR/MR descriptions. Applies to GitHub (gh) and GitLab (glab) under the CLI-first policy in AGENTS.md. Trigger: issue, epic, subtask, semantic change, pull request, merge request, PR, MR, closing keyword, issue tree.
---

# Workflow de issues, epics y PRs/MRs

Este skill es la **única fuente** de la metodología de issues/epics, cambios semánticos, PRs/MRs y verificación de descripciones; se carga bajo demanda.

- Política de acceso a la forja (CLI autenticada, verificación y bloqueo si falta): `AGENTS.md` → "Forge Access: Authenticated CLIs First".
- Comandos concretos y convenciones de títulos/labels/commits: skills `github-issues` y `github-workflow`.

> Estas reglas están escritas pensando en GitHub. En GitLab aplica la misma metodología mediante `glab` y la API de GitLab, respetando su modelo propio de epics de grupo, `parent_id` y merge requests.

## Issues y epics

- Antes de crear un issue, busca en el repositorio duplicados o relacionados.
- Usa los tipos de issue y las convenciones de labels disponibles en el repositorio.
- Antes de modificar la descripción de un issue, inspecciona la implementación actual del repositorio; no infieras el estado a partir de un issue body, roadmap o informe antiguo.
- Mantén los epics estables y arquitectónicos: propósito, alcance, principios, decisiones, contratos, responsabilidades y referencias.
- No incluyas porcentajes de progreso, checklists, fechas, tablas de trabajo pendiente ni estado de implementación mutable en la descripción de un epic.
- Haz seguimiento del progreso mediante child issues y su estado en la forja; enlaza el trabajo nuevo al issue padre cuando el repositorio soporte jerarquías.
- Mantén el estado de implementación, gaps actuales, criterios de aceptación, dependencias y fuera de alcance en los child issues, donde puedan actualizarse de forma independiente.
- No mezcles capacidades no relacionadas en un mismo issue: separa cada preocupación y enlaza las dependencias explícitamente.
- Al cerrar un issue, verifica sus criterios de aceptación contra la implementación actual y usa el estado de cierre ("completed" vs "not planned") correspondiente.
- Si un issue está bloqueado por un equipo o decisión externa, documenta la dependencia exacta y mantén separado el alcance de la implementación de esa tarea externa.
- Usa rutas, símbolos, endpoints y contratos concretos del repositorio en las descripciones; elimina nombres y rutas históricas obsoletas.

## Contrato vs implementación (issues y PRs/MRs)

Preserva la distinción entre un contrato arquitectónico y una implementación de infraestructura concreta: no afirmes que un proveedor, integración, endpoint o capacidad está implementada salvo que exista en el repositorio y esté conectada a la aplicación en ejecución. Separa los fundamentos completados de las integraciones diferidas; una abstracción o stub local no significa que el proveedor de producción esté implementado, y no describas un stub, mock, interfaz o test double como una integración de producción.

## Cambios semánticos y el árbol de issues

Un **cambio semántico** es cualquier cambio en el significado de un campo, columna, estado, transición, código de error, contrato, evento o flujo. Si el código impone una semántica nueva mientras el árbol de issues documenta la anterior, existen dos fuentes de verdad.

Cuando aparezca uno al implementar un PR/MR:

1. **Empieza por la raíz.** Identifica el issue raíz (el epic), incluso si la tarea pertenece a un child issue. La raíz posee el contrato: propósito, glosario, invariantes, decisiones y referencias.
2. **Revisa todo el árbol.** Lee la raíz, los sub-epics y los issues hijos. Enumera cada lugar que describa la semántica anterior: campos, columnas, estados, códigos de error, diagramas, criterios de aceptación, ejemplos y dependencias.
3. **Una sola fuente de verdad.** Coloca el contrato en la raíz o en el sub-epic que lo posee y haz que los hijos lo referencien en lugar de repetirlo. Borra definiciones duplicadas en vez de actualizar la misma regla en varios sitios.
4. **Alinea antes o junto al código.** Actualiza los issues en el mismo PR/MR o antes de él. Nunca fusiones una implementación cuyas descripciones documentadas discrepen del código.
5. **Reporta qué cambió.** En la descripción del PR/MR, lista los issues actualizados y la decisión que cambió la semántica.
6. **Respeta el historial.** Los issues cerrados son registros históricos: no los reescribas. Corrige el árbol abierto y anota cualquier referencia obsoleta que convenga conservar.

Cuando una decisión sustituye a otra anterior, regístralo explícitamente en el issue propietario: qué cambió, por qué y a qué sustituye. Actualiza el mapa de dependencias y los enlaces padre/hijo si el cambio mueve trabajo entre issues.

## Pull Requests y Merge Requests

- Antes de crear un PR/MR, busca y usa la plantilla del repositorio si existe.
- **Enlaza siempre el issue con una keyword de cierre.** Incluye `Closes #<n>` en la descripción, una línea por issue, para que la forja lo cierre automáticamente al fusionar. GitHub acepta `close`, `closes`, `closed`, `fix`, `fixes`, `fixed`, `resolve`, `resolves` y `resolved`; nunca confíes solo en el título ni en una mención informal. GitLab usa las mismas keywords de cierre.
- **Las keywords de cierre solo actúan contra la rama por defecto.** Un PR de tarea cuya base sea una rama de integración (`feat/<ctx>/<se>-<slug>`) no cierra el issue automáticamente: ciérralo explícitamente tras el merge o asegúrate de que el PR estable lleve `Closes #<n>`. En GitLab aplica la misma restricción para los MRs.
- Alinea la descripción del PR/MR con el diff real y el comportamiento en ejecución.
- Indica claramente qué incluye, qué excluye intencionalmente, cómo se verificó y qué issues de seguimiento contienen trabajo diferido.
- Al actualizar un PR/MR ya fusionado o cerrado por precisión histórica, preserva el hecho de que está cerrado y no insinúes que el trabajo posterior estuvo incluido.

## Verificación de descripciones

- Prefiere descripciones concisas y mantenibles antes que copiar detalle de implementación mutable. Enlaza a archivos fuente y documentos técnicos en lugar de duplicarlos en los epics.

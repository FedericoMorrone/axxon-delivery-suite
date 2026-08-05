# WIQL Cookbook — Consultas adicionales para Daily Prep

Queries WIQL útiles para casos que se salen del flujo estándar de la daily.
Todas asumen que ya tenés definidos `@project`, `@me` y un Iteration Path conocido.

---

## 1. Work items que movieron entre sprints en los últimos 7 días

Útil cuando el PM acomoda backlog y querés saber qué se sumó/sacó de tu sprint.

```sql
SELECT [System.Id], [System.Title], [System.IterationPath], [System.ChangedDate]
FROM workitems
WHERE [System.TeamProject] = @project
  AND [System.AssignedTo] = @me
  AND [System.ChangedDate] >= @today - 7
  AND [System.WorkItemType] IN ('User Story', 'Task', 'Bug')
ORDER BY [System.ChangedDate] DESC
```

Después comparás `IterationPath` actual vs el del revision anterior llamando a:
`GET /workitems/{id}/revisions?api-version=7.1`

---

## 2. Tasks con tiempo restante mayor que el estimado original (overruns)

Indicador de que algo se está yendo de presupuesto antes de la daily.

```sql
SELECT [System.Id], [System.Title],
       [Microsoft.VSTS.Scheduling.OriginalEstimate],
       [Microsoft.VSTS.Scheduling.RemainingWork],
       [Microsoft.VSTS.Scheduling.CompletedWork]
FROM workitems
WHERE [System.TeamProject] = @project
  AND [System.AssignedTo] = @me
  AND [System.IterationPath] = '<IterationPath>'
  AND [System.WorkItemType] = 'Task'
  AND [System.State] <> 'Closed'
  AND [Microsoft.VSTS.Scheduling.RemainingWork] > [Microsoft.VSTS.Scheduling.OriginalEstimate]
```

---

## 3. User Stories del sprint sin tasks hijas

Detecta US "huérfanas" que aún no fueron desglosadas — podría ser una US para tomar y planificar (ahí entra la skill `ado-us-planner`).

```sql
SELECT [System.Id], [System.Title], [System.State]
FROM workitemLinks
WHERE (Source.[System.TeamProject] = @project
       AND Source.[System.IterationPath] = '<IterationPath>'
       AND Source.[System.WorkItemType] = 'User Story')
  AND ([System.Links.LinkType] = 'System.LinkTypes.Hierarchy-Forward')
  AND (Target.[System.WorkItemType] = 'Task')
MODE (DoesNotContain)
```

---

## 4. Bugs nuevos abiertos contra el equipo en las últimas 24h

Para mencionar en la daily si hay regresiones recientes.

```sql
SELECT [System.Id], [System.Title], [System.CreatedBy], [Microsoft.VSTS.Common.Severity]
FROM workitems
WHERE [System.TeamProject] = @project
  AND [System.WorkItemType] = 'Bug'
  AND [System.CreatedDate] >= @today - 1
  AND [System.AreaPath] UNDER '<AreaPath>'
ORDER BY [Microsoft.VSTS.Common.Severity] ASC
```

---

## 5. Work items con Pull Requests asociados pendientes de merge

ADO no expone esto directo en WIQL — hay que combinar con la API de Git.
Pero podés filtrar work items con tag `pr-pending` o estado `Code Review`.

```sql
SELECT [System.Id], [System.Title], [System.State], [System.Tags]
FROM workitems
WHERE [System.TeamProject] = @project
  AND [System.AssignedTo] = @me
  AND ([System.State] = 'Code Review' OR [System.Tags] CONTAINS 'pr-pending')
```

Para enriquecer con info de PRs reales:
```
GET https://dev.azure.com/{org}/{project}/_apis/git/pullrequests?searchCriteria.creatorId={userId}&searchCriteria.status=active&api-version=7.1
```

---

## 6. Horas imputadas por día en el sprint (chequeo rápido)

Útil si el consultor quiere chequear que no haya días sin imputar antes de la daily semanal.

```sql
SELECT [System.Id], [System.Title], [Microsoft.VSTS.Scheduling.CompletedWork],
       [System.ChangedDate]
FROM workitems
WHERE [System.TeamProject] = @project
  AND [System.AssignedTo] = @me
  AND [System.IterationPath] = '<IterationPath>'
  AND [Microsoft.VSTS.Scheduling.CompletedWork] > 0
ORDER BY [System.ChangedDate] DESC
```

Después en Python agrupás por día (`ChangedDate.date()`) y sumás `CompletedWork`.

---

## 7. Items asignados a otros del equipo que dependen de mi trabajo

Detecta dependencias outbound — útil para saber a quién avisar en la daily si vas demorado.

```sql
SELECT [System.Id], [System.Title], [System.AssignedTo], [System.State]
FROM workitemLinks
WHERE (Source.[System.AssignedTo] = @me
       AND Source.[System.TeamProject] = @project)
  AND ([System.Links.LinkType] = 'System.LinkTypes.Dependency-Reverse')
MODE (MustContain)
```

---

## Tips generales

- Las macros `@me`, `@today`, `@project`, `@currentIteration` te ahorran hardcodear valores.
- `@currentIteration` requiere que el equipo tenga iteración configurada — si falla, usá el path explícito.
- Los nombres de campos a veces varían según el process template (Agile, Scrum, CMMI). Si una query devuelve error de campo desconocido, llamá a `GET /wit/fields?api-version=7.1` para ver los disponibles en ese proyecto.
- Para projects con muchos work items, paginá con `$top` y `$skip`, o limitá por `[System.ChangedDate]`.

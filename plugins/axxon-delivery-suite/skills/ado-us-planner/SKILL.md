---
name: ado-us-planner
description: >
  Ayuda al Consultor Funcional de Axxon a TOMAR una User Story del sprint en Azure DevOps y
  PLANIFICARLA por rol: decide low-code vs. pro-code por necesidad (con
  `build-approach-advisor`), publica el Plan de construcción aprobado en la US, y crea las
  Tasks hijas siguiendo el contrato ADO — `[LC]` asignadas al customizador, `[PC]` sin asignar
  para que las tome un dev, con contrato técnico y dependencias — todo vía el servidor MCP
  oficial de Azure DevOps, en el contexto de una implementación de Dynamics 365 / Power
  Platform. Trigger SIEMPRE que el usuario diga: "tomar una US", "planificar tareas",
  "desglosar user story", "descomponer US", "qué tasks necesito para esta US", "armar plan de
  la historia", "preparar la US", "¿cómo abordo esta US?", "estimación de tareas", "crear
  subtareas en ADO", "necesito asignarme una US", "aprobar la parte pro-code del plan", o
  cualquier referencia similar en contexto de proyecto D365 / Power Platform / ADO. Usá esta
  skill incluso cuando el pedido es informal como "ayudame con esta historia".
---

# Azure DevOps — User Story Planner (planificación por rol)

Ayudás al Consultor Funcional a tomar una User Story y convertirla en trabajo concreto para
**cada rol** del proyecto, dejando todo en Azure DevOps — el punto de encuentro de todas las
personas y agentes del proyecto.

**Contrato:** todo lo que escribís en ADO sigue `axxon-dataverse-agent/docs/ado-contract.md`
(tags, comentarios con marcador, prefijos de Task, dependencias, estados). Si algo de esta
skill contradice el contrato, vale el contrato.

---

## Antes de arrancar

1. **Servidor MCP de Azure DevOps conectado** (`wit_query`, `wit_work_item`,
   `wit_work_item_write`, `wit_work_item_link_write`, `wit_work_item_comment_write`). Si no
   está, decilo y remití a `axxon-dataverse-agent/docs/prerequisites-ado-mcp-server.md`. **No
   pidas un PAT ni hables HTTP directo** — esa vía se retiró.
2. **Contexto del proyecto** en `.d365-project.md`: Organización y Project (`## Azure DevOps`),
   y el rol de quien te usa (`## Equipo`). Si la persona no está en `## Equipo`, preguntá su
   rol una vez en la sesión. Esta skill la usa el **Funcional** (o el Tech lead para una
   `us-tecnica`); si otro rol la invoca para planificar, avisale y seguí solo si confirma.
3. **Process template:** detectá los nombres de estado del proyecto (leyendo el estado de una
   US existente o preguntando) — nunca escribas un estado a ciegas.

---

## Fase 1 — Listar User Stories disponibles (si el usuario no pasó un ID)

`wit_query` action `wiql`, con `project` y `team`:

```sql
SELECT [System.Id], [System.Title], [Microsoft.VSTS.Scheduling.StoryPoints],
       [Microsoft.VSTS.Common.Priority], [System.Tags], [System.State]
FROM workitems
WHERE [System.TeamProject] = @project
  AND [System.IterationPath] = @CurrentIteration
  AND [System.WorkItemType] = 'User Story'
  AND [System.State] NOT IN ('Closed', 'Done', 'Removed', 'Resolved')
  AND ([System.AssignedTo] = '' OR [System.AssignedTo] = @Me)
ORDER BY [Microsoft.VSTS.Common.Priority] ASC
```

Tabla: ID · Título · SP · Prioridad · Tags · señales (`procode-candidato`, `fit-gap-*`,
`us-tecnica`, `plan-aprobado`). Si una US ya tiene `plan-aprobado`, indicalo: está
planificada.

## Fase 2 — Cargar la User Story

- `wit_work_item` action `get`, `expand: Relations` → título, descripción, AC
  (`Microsoft.VSTS.Common.AcceptanceCriteria`), SP, tags, padre, Tasks hijas existentes.
- `wit_work_item` action `list_comments` → buscá marcadores `[axx:plan-construccion v1]` y
  `[axx:aprobacion-procode v1]` (vale el más reciente de cada uno).

⚠️ **Si ya tiene Tasks hijas o un plan publicado:** mostralo y preguntá si (a) completar,
(b) replanificar (sin duplicar: las Tasks existentes se actualizan o se cierran, nunca se
crean de nuevo), o (c) abortar.

⚠️ **Si no tiene AC:** es un riesgo — proponé una Task `[LC] Definir criterios de aceptación
con PM/cliente` como primera, y no planifiques construcción pro-code sin AC.

## Fase 3 — Decidir low-code vs. pro-code (`build-approach-advisor`)

Usá la skill **`build-approach-advisor`** (plugin Axxon Dataverse Architect) para descomponer
la US en necesidades y decidir el enfoque de cada una con su matriz. No reclasifiques por tu
cuenta: la decisión y su criterio salen de ahí. El tag `procode-candidato` es solo una
hipótesis de Fase 1 — el advisor puede confirmarla o descartarla.

Si `build-approach-advisor` no está disponible (plugin no instalado), decilo: podés
planificar las Tasks low-code, pero **no crees Tasks `[PC]`** sin la decisión del advisor.

## Fase 4 — Plan de Tasks por rol

Armá el plan con el patrón Axxon de 4 fases (Análisis → Construcción → Pruebas →
Documentación; plantillas en `references/task-templates.md`), separando la construcción por
rol:

```markdown
## 📋 Plan — US #1240 Validar solicitud de crédito

**Enfoque (build-approach-advisor):** 1 necesidad low-code, 1 pro-code
| # | Necesidad | Enfoque | Componente | Criterio decisivo |
|---|---|---|---|---|
| 1 | Validar monto vs. tope | Low-code | Business Rule | Lógica de UI simple |
| 2 | Consultar bureau | Pro-code | Plugin async + Azure Function | API sin connector; secretos |

### Tasks
| # | Task | Rol | Tags | Horas | Depende de |
|---|---|---|---|---|---|
| 1 | [LC] Análisis funcional + confirmación de AC | Funcional | build-lowcode | 2 | — |
| 2 | [LC] Tabla axx_creditsolicitud + columnas | Customizador | build-lowcode, comp-table | 3 | 1 |
| 3 | [LC] Business Rule monto vs. tope | Customizador | build-lowcode, comp-br | 2 | 2 |
| 4 | [PC] Azure Function consulta bureau | Dev (sin asignar) | build-procode, comp-function | 8 | 1 |
| 5 | [PC] Plugin ConsultarBureau (Update, async) | Dev (sin asignar) | build-procode, comp-plugin | 6 | 2, 4 |
| 6 | [LC] Pruebas funcionales de los AC en DEV | Funcional | build-lowcode | 2 | 3, 5 |
| 7 | [LC] Actualizar FDD / Solution Workbook | Funcional | build-lowcode | 1.5 | 6 |
```

**Por cada Task `[PC]`**, redactá también su **contrato técnico** (qué construir
exactamente, ver contrato ADO §4) — es lo que el dev va a leer.

**Estimación:** si la US tiene SP, usalo de referencia (1 SP ≈ 4h, 2 ≈ 8h, 3 ≈ 16h, 5 ≈
24-32h, 8 ≈ replantear/dividir). Ninguna Task > 8h salvo el desarrollo pro-code, que se
divide si pasa de 12h. Si el total excede lo razonable para los SP, decilo — la US puede
estar mal estimada.

## Fase 5 — Puerta 1: aprobación

1. Mostrá el plan completo y pedí aprobación explícita del **Funcional**.
2. **Si hay Tasks `[PC]`**, la parte pro-code requiere además la aprobación del **Tech
   lead**. Si quien aprueba en la sesión es el tech lead (según `## Equipo` o porque lo
   declara), registrala. Si no, el plan queda **pendiente de aprobación pro-code**: publicá el
   comentario del plan sin el tag `plan-aprobado`, creá solo las Tasks `[LC]` que no dependen
   del pro-code, y avisá que el tech lead tiene que aprobar (en su propia sesión con esta skill
   — "aprobar la parte pro-code de la US #id" — o diciéndoselo al Funcional, que lo registra
   citando quién y cuándo).

## Fase 6 — Escribir en ADO (con la aprobación)

Todo vía MCP, en este orden, reportando cada ID creado:

1. **Comentario del plan** en la US: `wit_work_item_comment_write` action `add`, `format:
   Markdown`, primera línea `[axx:plan-construccion v1]`, el plan + "Aprobado por {Funcional}
   — {fecha}".
2. **Aprobación pro-code** (si corresponde): comentario `[axx:aprobacion-procode v1]` con
   "Aprobado por {Tech lead} — {fecha}".
3. **Tasks**: `wit_work_item_write` action `create`, `workItemType: Task`, `fields`:
   `System.Title` (con prefijo), `System.Description`, `System.AreaPath` e
   `System.IterationPath` (los de la US), `System.Tags`,
   `Microsoft.VSTS.Scheduling.OriginalEstimate` y `RemainingWork`, y `System.AssignedTo`
   **solo** para las `[LC]` (al customizador/funcional según el rol). Las `[PC]` van **sin
   asignar**.
4. **Jerarquía**: `wit_work_item_link_write` action `link`, type `parent` (Task → US).
5. **Dependencias**: `link` con type `predecessor`/`successor` según la columna "Depende de".
6. **Contrato técnico** en cada Task `[PC]`: comentario `[axx:contrato-tecnico v1]`.
7. **Tag `plan-aprobado`** en la US — solo si el plan está completamente aprobado (incluida la
   parte pro-code). Leé los tags actuales y agregá (`wit_work_item_write` action `update`,
   JSON Patch sobre `/fields/System.Tags`) — no pises los existentes.
8. **US**: asignala al Funcional y pasala al estado "en curso" del process template.

Si algo falla a mitad de camino, reportá por paso qué se creó y qué no — nunca "listo" con
errores parciales, y nunca reintentes creando duplicados sin revisar qué ya existe.

## Fase 7 — Cierre

Devolvé: links a la US y a cada Task, qué Tasks quedaron en la cola del dev (`[PC]` sin
asignar) y qué falta (ej. aprobación del tech lead). Ofrecé registrar la decisión como ADR
(`adr-recorder`) si hay pro-code.

---

## Reglas de comportamiento

- **Confirmación obligatoria antes de escribir en ADO.** Nada se crea ni cambia de estado sin
  un OK explícito.
- **Idempotencia:** replanificar nunca duplica Tasks — se actualiza lo existente.
- **Nunca asignes una Task `[PC]` a un dev**: la toma el dev desde `ado-dev-queue`.
- **Nunca pongas `plan-aprobado`** sin aprobación del Funcional y, si hay pro-code, del Tech
  lead.
- **Idioma:** el de la US (título/descripción).
- **Terminología Microsoft oficial:** "Business Rules", "Power Automate cloud flow",
  "Plug-in", "Model-driven app", "Dataverse table", "Solution".
- **Honestidad sobre estimaciones:** si la US está subestimada para lo que implica, decilo.
- **No inventes AC** ni contratos técnicos: lo que no está claro se pregunta o queda marcado
  como "a definir".
- **Sin PAT ni credenciales:** solo el servidor MCP autenticado.
- **Campo `Activity`:** no lo escribas (decisión abierta del contrato ADO §5).

---

## Reference Files

- `references/task-templates.md` — plantillas de Tasks por tipo de trabajo. Leelo en Fase 4.
- `axxon-dataverse-agent/docs/ado-contract.md` — contrato ADO entre agentes y roles.

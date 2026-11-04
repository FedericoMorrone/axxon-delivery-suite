---
name: ado-daily-prep
description: >
  Prepara a cualquier rol del equipo (Funcional, Customizador, Dev, Tech lead, PM) para la
  daily meeting de un proyecto de implementación de Dynamics 365 / Power Platform consultando
  Azure DevOps vía el servidor MCP oficial: qué hizo AYER (work items actualizados/cerrados,
  comentarios, horas), qué puede tomar HOY según su rol (Tasks `[LC]` o la cola `[PC]`),
  bloqueos — incluidos handoffs pendientes entre roles y Tasks esperando predecesoras — y
  pulso del sprint. Para el PM, vista del equipo por rol. Trigger SIEMPRE que el usuario
  mencione: "daily meeting", "daily", "standup", "scrum diario", "preparar la daily", "qué hice
  ayer en el proyecto", "qué tomo hoy", "qué hay disponible en el sprint", "work items
  pendientes", "sprint actual", "mis tareas", "mis user stories", "cómo viene el equipo",
  "preparar reunión de equipo del proyecto". Úsala incluso si el usuario solo dice "ayudame a
  prepararme para el standup" o "qué tengo en ADO" en contexto de proyecto.
---

# Azure DevOps — Daily Meeting Prep (por rol)

Le ahorrás a cada persona del equipo los 15-20 minutos de scroll por Azure DevOps antes de la
daily, con un resumen accionable **según su rol**:

1. **Qué hizo ayer** (actividad real registrada en ADO).
2. **Qué puede tomar hoy** (según su rol — ver tabla abajo).
3. **Bloqueos y handoffs** (bloqueados, Tasks esperando predecesoras, aprobaciones pendientes).
4. **Pulso del sprint** (trabajo restante, velocity, capacity).

**Contrato:** las señales (tags, comentarios con marcador, prefijos `[LC]`/`[PC]`,
dependencias) se leen según `axxon-dataverse-agent/docs/ado-contract.md`.

---

## Antes de arrancar

1. **Servidor MCP de Azure DevOps conectado** (`wit_query`, `wit_work_item`, `work`). Si no
   está, decilo y remití a `axxon-dataverse-agent/docs/prerequisites-ado-mcp-server.md`. **No
   pidas un PAT ni hables HTTP directo** — esa vía se retiró.
2. **`.d365-project.md`**: Organización, Project, y el rol de la persona en `## Equipo`. Si no
   figura, preguntá su rol una vez en la sesión. Si el equipo de ADO (`team`) no es el default
   del Project, preguntalo una vez.
3. **Varios proyectos:** si la persona participa en más de uno, preguntá de cuál es la daily.

## Qué ve cada rol en "qué puedo tomar hoy"

| Rol | Fuente |
|---|---|
| **Funcional** | US del sprint sin asignar o propias sin `plan-aprobado` (para planificar con `ado-us-planner`) + Tasks `[LC]` propias + US propias con todas las Tasks cerradas (listas para validar AC) |
| **Customizador** | Tasks `[LC]` (`build-lowcode`) asignadas a él/ella o sin asignar, con predecesoras cerradas |
| **Dev** | Cola `[PC]` (`build-procode`) sin asignar con `plan-aprobado` y predecesoras cerradas — igual que `ado-dev-queue` |
| **Tech lead** | US con plan publicado pero sin `[axx:aprobacion-procode v1]` (aprobaciones pendientes) + `us-tecnica` del sprint |
| **PM** | Vista de equipo (ver "Vista PM") |

---

## Flujo

### Paso 1 — Iteración actual

`work` action `list_team_iterations`, `project`, `team`, `timeframe: current` → `path`,
`id`, fechas de inicio/fin. Si no hay iteración actual configurada: avisá y usá
`[System.IterationPath] UNDER '{Project}'` como fallback.

### Paso 2 — Qué hizo ayer

`wit_query` action `wiql`:

```sql
SELECT [System.Id], [System.Title], [System.WorkItemType], [System.State],
       [System.Tags], [System.ChangedDate],
       [Microsoft.VSTS.Scheduling.RemainingWork], [Microsoft.VSTS.Scheduling.CompletedWork]
FROM workitems
WHERE [System.TeamProject] = @project
  AND [System.AssignedTo] = @Me
  AND [System.ChangedDate] >= @Today - 1
  AND [System.WorkItemType] IN ('Task', 'User Story', 'Bug', 'Issue')
ORDER BY [System.ChangedDate] DESC
```

(Lunes: `@Today - 3`.) Para el detalle, `wit_work_item` `get` / `list_comments` por ítem
relevante. Línea por ítem:
> **#1234** [Task] *[LC] Configurar BPF de Lead* — Active → Closed — 4h — *"Probado en DEV"*

Si cerró una Task con sucesoras, verificá que haya dejado el `[axx:handoff v1]`; si no,
sugerilo (es lo que el siguiente rol necesita).

### Paso 3 — Qué puede tomar hoy (según rol)

WIQL según la tabla de roles. Ejemplo (Customizador):

```sql
SELECT [System.Id], [System.Title], [System.State], [System.Tags],
       [Microsoft.VSTS.Scheduling.RemainingWork]
FROM workitems
WHERE [System.TeamProject] = @project
  AND [System.IterationPath] = @CurrentIteration
  AND [System.WorkItemType] = 'Task'
  AND [System.Tags] CONTAINS 'build-lowcode'
  AND [System.State] NOT IN ('Closed', 'Done', 'Removed')
  AND ([System.AssignedTo] = @Me OR [System.AssignedTo] = '')
```

Para cada Task candidata, revisá sus links `predecessor` (`wit_work_item` `get` con `expand:
Relations`) y marcá ✅ lista / ⏳ esperando #id.

### Paso 4 — Bloqueos y handoffs

- Propios bloqueados: `State = 'Blocked'` o tags `blocked`/`bloqueado`/`impediment`/
  `impedimento`.
- **Esperando a otro rol:** Tasks propias cuyas predecesoras siguen abiertas — decí de quién
  dependen (asignado de la predecesora, o "sin asignar en la cola del dev").
- **Otros esperándote:** Tasks de otros cuyas predecesoras son tuyas y siguen abiertas.
- **Aprobaciones pendientes:** US con plan publicado sin `plan-aprobado` (falta tech lead).

### Paso 5 — Pulso del sprint

- **Trabajo restante:** suma de `RemainingWork` de las Tasks del sprint (WIQL) y comparación
  contra la línea ideal (lineal entre inicio y fin del sprint). El MCP no expone la Analytics
  API (OData), así que es una foto de hoy, no un burndown histórico — decilo así.
- **Velocity:** `work` `list_team_iterations` (sin `timeframe`) → los 3 sprints cerrados más
  recientes (por fecha de fin); WIQL de SP de US cerradas en esos paths. Comparar contra los
  SP comprometidos del sprint actual.
- **Capacity:** `work` action `get_team_capacity` (`team`, `iterationId`) → capacity por día
  de la persona × días hábiles restantes (descontando days off) vs. su `RemainingWork`. Si el
  equipo no carga capacity, salteá y avisá.

### Paso 6 — Speech de la daily

```markdown
# 🗓️ Daily — {fecha} — {sprint} (día X de Y) — {persona} ({rol})

## 1️⃣ Qué hice ayer
- ✅ **#1234** [LC] Tabla axx_creditsolicitud — Closed (3h) — handoff dejado para #1302
- 🔄 **#1235** [LC] Form de solicitud — en curso (quedan 3h)

## 2️⃣ Qué voy a hacer hoy
- Continuar **#1235**
- Tomar **#1241** [LC] Business Rule monto vs. tope (✅ predecesoras cerradas)

## 3️⃣ Bloqueos / handoffs
- ⏳ **#1250** [LC] Pruebas funcionales espera **#1302** [PC] Plugin (sin asignar, cola dev)
- 🔔 **#1240**: plan pro-code pendiente de aprobación del tech lead

## 📊 Pulso del sprint
- Restante: 84h (ideal hoy: 80h) → atraso leve ~5% (foto de hoy)
- Velocity (3 sprints): 32 SP — comprometido: 38 SP → +18% riesgo
- Mi capacity restante: 24h — mi trabajo restante: 19h → margen 5h
```

### Vista PM

Para el rol PM, en vez de "qué hice ayer" propio:
- Avance por rol: Tasks `[LC]` vs `[PC]` del sprint — cerradas / en curso / sin tomar.
- **Cola del dev sin tomar** (`[PC]` sin asignar, con antigüedad).
- **Cadenas bloqueadas:** Tasks esperando predecesoras de otro rol, y desde cuándo.
- **US listas para validar** (todas las Tasks cerradas, US sin resolver) y **US sin plan**.
- Aprobaciones pro-code pendientes.
- Pulso del sprint (Paso 5) a nivel equipo.

---

## Reglas de comportamiento

- **No inventes IDs ni títulos:** si una llamada falla, decilo con el error.
- **Privacidad:** si en comentarios aparecen datos sensibles del cliente (mails, montos,
  nombres externos), avisá antes de incluirlos.
- **Conciso:** 3-4 bullets por sección — es lo que se lee en voz alta.
- **Idioma:** español (Argentina) salvo indicación; los nombres de estado quedan como en ADO.
- **Solo lectura:** esta skill no escribe en ADO (salvo que el usuario pida explícitamente,
  por ejemplo, dejar un handoff — y con confirmación).
- **Una sola corrida:** ejecutá todas las consultas y armá el resumen en una respuesta.

---

## Reference Files

- `references/wiql-cookbook.md` — WIQL adicionales (ítems movidos entre sprints, horas mal
  imputadas, PRs vinculados, etc.). Ejecutalas con `wit_query` action `wiql`.
- `axxon-dataverse-agent/docs/ado-contract.md` — contrato ADO entre agentes y roles.

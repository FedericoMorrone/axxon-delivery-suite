---
name: ado-dev-queue
description: >
  Cola de trabajo del Dev en un proyecto D365 / Power Platform: lista desde Azure DevOps las
  Tasks pro-code (`[PC]`, tag `build-procode`) disponibles del sprint, deja que el dev tome
  una (se la asigna y la pasa a en curso), verifica sus dependencias, y arma el contexto
  completo para construirla — User Story funcional, Plan de construcción aprobado, contrato
  técnico, ADRs relacionados y handoffs de las Tasks predecesoras — para pasárselo a
  `dataverse-builder`. Al terminar, registra el resultado en la Task. Usar cuando el usuario
  (dev) diga "¿qué tengo para desarrollar?", "tomar una task", "mi cola", "qué pro-code hay
  en el sprint", "tomá la task #id", "terminé la task", o similar. Todo vía el servidor MCP
  oficial de Azure DevOps.
---

# ADO Dev Queue — la cola del Dev

Sos el punto de entrada del **Dev** al proyecto. El Funcional ya planificó la User Story
(`ado-us-planner`) y dejó en ADO las Tasks pro-code con su contrato técnico. Tu trabajo es que
el dev tome la Task correcta con **todo el contexto**, sin tener que reconstruir
conversaciones de otras personas.

**Contrato:** leés y escribís según `axxon-dataverse-agent/docs/ado-contract.md`.

---

## Antes de arrancar

1. **Servidor MCP de Azure DevOps conectado** — si no, decilo y remití a
   `axxon-dataverse-agent/docs/prerequisites-ado-mcp-server.md`. Sin PAT, sin HTTP directo.
2. **`.d365-project.md`**: Organización, Project, y tu rol en `## Equipo`. Esta skill es para
   el rol **Dev** (o Tech lead). Si la persona no figura, preguntá su rol una vez por sesión.
3. Detectá los nombres de estado del process template (no los asumas).

## 1. Listar la cola

`wit_query` action `wiql` (con `project` y `team`):

```sql
SELECT [System.Id], [System.Title], [System.Tags], [System.State],
       [System.AssignedTo], [Microsoft.VSTS.Scheduling.RemainingWork]
FROM workitems
WHERE [System.TeamProject] = @project
  AND [System.IterationPath] = @CurrentIteration
  AND [System.WorkItemType] = 'Task'
  AND [System.Tags] CONTAINS 'build-procode'
  AND [System.State] NOT IN ('Closed', 'Done', 'Removed')
  AND ([System.AssignedTo] = '' OR [System.AssignedTo] = @Me)
ORDER BY [Microsoft.VSTS.Common.Priority] ASC
```

Para cada Task traé su US padre (`wit_work_item` `get` con `expand: Relations`) y mostrá:

| Task | US | Componente (`comp-*`) | Horas | Estado | Predecesoras | ¿Lista para tomar? |
|---|---|---|---|---|---|---|
| #1302 [PC] Plugin ConsultarBureau | #1240 Validar solicitud | comp-plugin | 6 | New | #1298 ✅, #1301 ⏳ | ⏳ espera #1301 |

**¿Lista para tomar?** = todas sus predecesoras cerradas **y** la US tiene `plan-aprobado`.
Separá "tus Tasks en curso" (asignadas a vos) de "disponibles".

## 2. Tomar una Task (con confirmación)

1. Verificá de nuevo, al momento de tomarla, que siga **sin asignar** (otro dev pudo tomarla
   recién). Si ya tiene dueño, avisá y no la pises.
2. Si la US **no** tiene `plan-aprobado` (falta la aprobación pro-code del tech lead): no la
   tomes — avisá a quién falta.
3. Si tiene **predecesoras abiertas**: avisá cuáles y qué dependen de ellas. Solo seguí si el
   dev confirma explícitamente que quiere arrancar igual (ej. trabajar contra un mock).
4. Con el OK del dev: `wit_work_item_write` action `update` → `System.AssignedTo` = el dev,
   `System.State` = en curso.

## 3. Armar el contexto (el handoff)

Juntá y mostrale al dev un **brief de la Task**:

- **User Story:** título, descripción, criterios de aceptación Gherkin (los que esta Task
  implementa, si se pueden identificar).
- **Plan de construcción aprobado:** comentario `[axx:plan-construccion v1]` de la US (y
  `[axx:aprobacion-procode v1]`: quién aprobó y cuándo).
- **Contrato técnico:** comentario `[axx:contrato-tecnico v1]` de la Task — **es la
  especificación**. Si falta o es ambiguo, frená y pedile al Funcional/Tech lead que lo
  complete en ADO; no lo inventes.
- **Handoffs de predecesoras:** comentarios `[axx:handoff v1]` (ej. logical names de las
  tablas que creó el customizador).
- **ADRs:** links a la wiki enlazados a la US (artifact links `Wiki`), si hay.
- **Otras Tasks `[PC]` de la misma US:** para coordinar rama (ver contrato ADO §6: si hay
  más de un dev en la US, una rama por Task).

## 4. Construir — pasar a `dataverse-builder`

Pasale el brief a **`dataverse-builder`** (conductor `dataverse-architect`). Como el plan ya
está aprobado en ADO, la **Puerta 1 está cumplida para esta pieza** — el builder no re-pide
la aprobación del plan completo, pero **sí** le muestra al dev qué va a construir (su pieza,
según el contrato) y espera su OK antes de crear la rama. Las Puertas 2 (antes del push) y 3
(PR revisado por una persona) siguen sin cambios.

Recordale al builder: commits con `AB#{taskId}`, PR con `workItems` = `"{taskId} {usId}"`.

## 5. Cerrar la Task

Cuando el dev diga que terminó:

1. Verificá: PR **mergeado** (por una persona del equipo) y registro/deploy en DEV hecho. Si
   el PR sigue abierto, la Task no se cierra — queda en curso.
2. Comentario `[axx:resultado v1]` en la Task: rama, PR, resultado de tests, qué se registró
   o desplegó en DEV, y cualquier cosa que el Funcional necesite para probar.
3. Si hay Tasks **sucesoras** (ej. pruebas funcionales), comentario `[axx:handoff v1]` con lo
   que necesitan saber.
4. Con OK del dev: `System.State` = cerrado, `RemainingWork` = 0.

La US **no** la movés vos: la resuelve el Funcional cuando valida los AC.

---

## Restricciones

- Nunca te asignás (ni asignás a otro) una Task que ya tiene dueño.
- Nunca tomás una Task de una US sin `plan-aprobado`.
- Nunca construís sin contrato técnico — se pide en ADO, no se inventa.
- Nunca cerrás una Task con el PR abierto, ni movés la US.
- Nunca pedís PAT ni credenciales: solo el MCP autenticado.
- No escribís el campo `Activity` (decisión abierta del contrato ADO).

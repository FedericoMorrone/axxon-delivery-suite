# Axxon Delivery Suite

Skills de Delivery y Gobierno ALM diario de Axxon Consulting sobre Azure DevOps.

## Skills

| Skill | Qué hace |
|---|---|
| `ado-daily-prep` | Prepara la daily meeting: qué se hizo ayer, qué hay disponible para tomar hoy, bloqueos, y métricas del sprint (burndown, velocity, capacity) |
| `ado-us-planner` | Toma una User Story del sprint y la desglosa en Tasks siguiendo el patrón Axxon de 4 fases (Análisis → Configuración/Custom → Pruebas → Documentación) |

## Pendiente conocido: sin `ado-connector`

Ambas skills traen su propia implementación Python inline (auth Basic con PAT + helpers de
WIQL) en vez de compartir un cliente común — `ado-connector` (el módulo compartido que
originalmente encapsulaba esa lógica) no estaba disponible al momento de empaquetar este
plugin. Esto **no bloquea el funcionamiento**: cada skill es autosuficiente tal como está. Es
una duplicación de código a resolver como refactor futuro, no un blocker funcional.

## Origen del contenido

Ambas skills llegaron ya empaquetadas en un único archivo markdown (formato "SKILL.md +
referencias en un solo doc"). Se separaron a la estructura real de carpetas:
- `ado-daily-prep/SKILL.md` + `ado-daily-prep/references/wiql-cookbook.md`
- `ado-us-planner/SKILL.md` + `ado-us-planner/references/task-templates.md`

Sin cambios de contenido — el frontmatter y el cuerpo ya venían en formato válido de Claude
Skill.

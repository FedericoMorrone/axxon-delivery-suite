# Axxon Delivery Suite

Skills de Delivery y Gobierno ALM diario de Axxon Consulting sobre Azure DevOps.

## Skills

| Skill | Qué hace |
|---|---|
| `ado-daily-prep` | Prepara la daily meeting: qué se hizo ayer, qué hay disponible para tomar hoy, bloqueos, y métricas del sprint (burndown, velocity, capacity) |
| `ado-us-planner` | Toma una User Story del sprint y la desglosa en Tasks siguiendo el patrón Axxon de 4 fases (Análisis → Configuración/Custom → Pruebas → Documentación) |

## Pendiente conocido: resuelto en v0.2.0

Ambas skills usaban su propia implementación Python inline (auth Basic con PAT + helpers de
WIQL), duplicada entre ambas. A partir de v0.2.0, las dos vendorizan `scripts/ado_client.py`
desde el repo canónico **`axxon-ado-connector`** — mismo código fuente, mantenido en un solo
lugar de referencia. Ver ese repo antes de tocar `ado_client.py` en cualquiera de las dos
carpetas directamente.

## Origen del contenido

Ambas skills llegaron ya empaquetadas en un único archivo markdown (formato "SKILL.md +
referencias en un solo doc"). Se separaron a la estructura real de carpetas:
- `ado-daily-prep/SKILL.md` + `ado-daily-prep/references/wiql-cookbook.md`
- `ado-us-planner/SKILL.md` + `ado-us-planner/references/task-templates.md`

Sin cambios de contenido — el frontmatter y el cuerpo ya venían en formato válido de Claude
Skill.

# Changelog — Axxon Delivery Suite

## v0.1.0 (2026-08-05)

Primera versión empaquetada como plugin de Claude Cowork.

- `ado-daily-prep` y `ado-us-planner`: separadas de su formato original de "un solo archivo"
  a la estructura real de carpeta + `SKILL.md` + `references/`. Sin cambios de contenido.
- Pendiente: `ado-connector` (cliente compartido) no estaba disponible al empaquetar — ambas
  skills funcionan igual con su implementación Python inline, duplicada entre ambas.

## v0.2.0 (2026-08-06)

- Vendorizado `scripts/ado_client.py` en ambas skills, desde el nuevo repo canónico
  `axxon-ado-connector` — reemplaza las implementaciones inline duplicadas de v0.1.0.
- `ado-daily-prep` ahora usa `expand="all"` a través del cliente compartido para seguir
  trayendo comentarios/relations, sin regresión funcional respecto a la versión inline.
- Sin cambios de comportamiento para el usuario final — mismo output, mismas variables de
  entorno (`ADO_ORG`, `ADO_PROJECT`, `ADO_PAT`, `ADO_USER`).

## v0.3.0 (2026-11-04)

Flujo entre roles con el Azure DevOps del proyecto como punto de encuentro (contrato ADO —
`axxon-dataverse-agent/docs/ado-contract.md`, ADR-005 de ese repo).

- **`ado-dev-queue`** (nueva): cola del Dev — Tasks `[PC]` / `build-procode` sin asignar, con
  `plan-aprobado` y predecesoras cerradas; tomar (asignar + en curso, re-verificando que nadie
  la tomó), armar el brief (US + plan + contrato técnico + handoffs + ADRs), pasar a
  `dataverse-builder`, cerrar con `[axx:resultado v1]` solo con el PR mergeado.
- **`ado-us-planner`**: reescrita — decide con `build-approach-advisor` (ya no clasifica por
  su cuenta), Puerta 1 con aprobación del Funcional y del Tech lead para la parte pro-code,
  publica el plan (`[axx:plan-construccion v1]`), crea Tasks `[LC]` asignadas y `[PC]` sin
  asignar con contrato técnico (`[axx:contrato-tecnico v1]`) y dependencias
  predecessor/successor, y pone `plan-aprobado` solo con el plan completo aprobado.
- **`ado-daily-prep`**: daily por rol (Funcional, Customizador, Dev, Tech lead) + vista PM;
  bloqueos por dependencias entre roles, handoffs y aprobaciones pendientes. Burndown pasa a
  "foto de hoy" (el MCP no expone la Analytics API/OData).
- **Migración a MCP**: las tres skills usan solo el servidor MCP oficial de Azure DevOps. Se
  retiró `scripts/ado_client.py` de ambas skills y el uso de PAT por variable de entorno.
- `task-templates.md`: plantilla pro-code alineada (Tasks `[PC]`, PR aprobado por una
  persona, tests sin FakeXrmEasy v2+).

## v0.4.0 (2026-11-04)

- **Process template (hallazgo H-10):** se elimina el supuesto Agile (`User Story` +
  `StoryPoints`). Ver contrato ADO §9 (`axxon-dataverse-agent/docs/ado-contract.md`).
  - `ado-us-planner`: lee el proceso de `.d365-project.md` (o lo pregunta); lista
    requerimientos por categoría; esfuerzo según proceso; `OriginalEstimate` solo en Agile y
    CMMI; estado "en curso" según proceso.
  - `ado-daily-prep`: WIQL por categoría de requerimiento; velocity con el campo de esfuerzo
    del proceso.
- **Descripciones de skills acortadas (hallazgo H-02):** Claude Code carga en cada turno un
  listado de skills con presupuesto de caracteres (~1% del contexto) y, si se excede,
  descarta las descripciones de las skills menos usadas — verificado en la documentación
  oficial y en una sesión real, donde las skills de este paquete aparecían sin descripción
  (afecta la activación automática). Se reescribieron a < 300 caracteres, caso de uso
  principal primero, en bloque YAML `>-`. Total de las 35 skills axxon: 26.540 → ~6.400
  caracteres.

## v0.4.1 (2026-11-30)

- **Referencias empaquetadas (AB#45558).** Lo que se instala de un plugin es solo su carpeta
  `plugins/<plugin>/`: las rutas a `docs/` de la raíz del repo o a ADR de otro repo no existían en
  la máquina del consultor. Ahora las skills apuntan a copias dentro del plugin.
- Nuevos `references/ado-contract.md` y `references/ado-mcp-setup.md` (copias generadas; la guía de
  MCP ahora recomienda stdio local con `-a azcli`). `ado-us-planner`, `ado-dev-queue`,
  `ado-daily-prep`, `task-templates.md` y el README apuntan ahí.

## v0.4.2 (2026-12-02)

- **WIQL de referencia sin tipo fijo (AB#45560).** `ado-daily-prep/references/wiql-cookbook.md` filtraba
  por `'User Story'` (consultas 1 y 3) y devolvía vacío en proyectos Scrum, Basic o CMMI. Ahora usa
  `IN GROUP 'Microsoft.RequirementCategory'`, como el resto de las skills.
- **Descripción de `plugin.json` actualizada (AB#45566).** Ya no menciona `axxon-ado-connector`
  (retirado en 0.3.0) y nombra las 3 skills, incluida `ado-dev-queue`.
- Copia del contrato ADO regenerada (§9 con fuente verificada).

## v0.4.3 (2026-12-02)

- Copia del contrato ADO regenerada (v1.1): tag `fase0-peso-{n}` y `backlog-{id local}` en §3 y
  sección §10 «Backlog local» (FEAT-001, AB#45961).


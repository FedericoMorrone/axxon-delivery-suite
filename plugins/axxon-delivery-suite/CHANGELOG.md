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

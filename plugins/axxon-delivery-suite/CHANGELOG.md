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

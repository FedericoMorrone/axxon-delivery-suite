# Axxon Delivery Suite

Skills de Delivery y Gobierno ALM diario de Axxon Consulting sobre Azure DevOps.

## Skills

| Skill | Rol | Qué hace |
|---|---|---|
| `ado-us-planner` | Funcional (Tech lead para `us-tecnica`) | Toma una User Story, decide low-code vs. pro-code con `build-approach-advisor`, publica el Plan de construcción aprobado y crea Tasks por rol (`[LC]` asignadas, `[PC]` para la cola del dev) con contrato técnico y dependencias |
| `ado-dev-queue` | Dev | Cola de Tasks `[PC]`: tomar una, verificar dependencias, armar el contexto (US + plan + contrato + handoffs + ADRs) y pasarlo a `dataverse-builder`; cerrar con resultado |
| `ado-daily-prep` | Todos (vista PM incluida) | Daily por rol: qué hice ayer, qué puedo tomar hoy, bloqueos y handoffs entre roles, pulso del sprint |

Las tres siguen el **contrato ADO** (`axxon-dataverse-agent/docs/ado-contract.md`): el
Azure DevOps del proyecto es el punto de encuentro entre roles y agentes.

## Acceso a Azure DevOps

Desde v0.3.0 las tres skills usan **solo el servidor MCP oficial de Azure DevOps** (ver
`axxon-dataverse-agent/docs/prerequisites-ado-mcp-server.md`). Se retiró el cliente
vendorizado `scripts/ado_client.py` y el uso de PAT por variable de entorno.

## Origen del contenido

Ambas skills llegaron ya empaquetadas en un único archivo markdown (formato "SKILL.md +
referencias en un solo doc"). Se separaron a la estructura real de carpetas:
- `ado-daily-prep/SKILL.md` + `ado-daily-prep/references/wiql-cookbook.md`
- `ado-us-planner/SKILL.md` + `ado-us-planner/references/task-templates.md`

(`ado-dev-queue` se agregó en v0.3.0.)

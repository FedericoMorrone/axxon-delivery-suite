<!-- COPIA GENERADA — no editar acá. Original: axxon-dataverse-agent/docs/prerequisites-ado-mcp-server.md. Regenerar con axxon-dataverse-agent/scripts/sync_referencias.py -->

# Prerequisite — Servidor MCP de Azure DevOps (oficial de Microsoft)

**Versión:** 2.0 · **Fecha:** 2026-11-30 · **Reemplaza:** la v1 (remoto + PAT), ver AB#45558 / H-11

Todas las skills del ecosistema que leen o escriben en Azure DevOps lo hacen **por el servidor
MCP oficial de Microsoft** — sin PAT en el chat, sin HTTP directo. Este documento es el
prerrequisito de instalación para el consultor.

> Este archivo es el **original**. Los plugins que lo necesitan llevan una copia en
> `plugins/<plugin>/references/ado-mcp-setup.md`. Si cambia algo, se cambia acá primero y se
> recopia (ver `docs/referencias-compartidas.md`).

## Vía recomendada — servidor local por stdio, con autenticación de Azure CLI

### Prerrequisitos

- [Node.js 20 o superior](https://nodejs.org/en/download) (el servidor corre con `npx`).
- [Azure CLI](https://learn.microsoft.com/cli/azure/install-azure-cli) con sesión iniciada en
  la cuenta que tiene acceso a la organización de Azure DevOps del proyecto:

  ```bash
  az login
  ```

### Instalación en Claude Code

```bash
claude mcp add --transport stdio azure-devops -- npx -y @azure-devops/mcp {organization} -a azcli
```

Reemplazar `{organization}` por la organización de Azure DevOps del proyecto (solo el nombre,
no la URL). Verificar con `claude mcp list` y, adentro de Claude Code, con `/mcp`.

Si `az login` vence, las llamadas al MCP fallan por autenticación: volver a correr `az login`
y reconectar el servidor desde `/mcp`.

## Por qué esta vía y no otra

| Vía | Resultado | Motivo |
|---|---|---|
| Local stdio + `-a azcli` | **Funciona** (verificado en AXXONGROUP, 2026-11-25) | Reutiliza la sesión de Azure CLI; no hay token que guardar |
| Remoto `https://mcp.dev.azure.com/{organization}` | Falló en AXXONGROUP: *"Incompatible auth server: does not support dynamic client registration"* | Depende de la configuración de Entra ID del tenant; puede andar en otros tenants, no asumirlo |
| Local con auth interactiva (default) | Las llamadas vencen esperando el login | El login del navegador no se completa desde el proceso stdio |
| Local con PAT (`-a pat`) | No recomendado | Obliga a generar y guardar un token; ninguna skill lo necesita |

## Excepción conocida — `ado_client.py`

Las cinco skills de sprint0-suite que tocan ADO (`refinement-prep`, `backlog-refiner`,
`fit-gap-rollup`, `effort-recalibration`, `blueprint-builder`) todavía usan un cliente REST
propio (`scripts/ado_client.py`) que lee `ADO_PAT` del entorno. Hasta que se migren al MCP:

- El PAT lo configura el consultor como variable de entorno, **nunca** se pega en el chat.
- El resto de las skills no lo necesita.

## Fuente

- Repo oficial [`microsoft/azure-devops-mcp`](https://github.com/microsoft/azure-devops-mcp)
  (README y `docs/GETTINGSTARTED.md`, secciones de instalación local y autenticación).
- Pruebas propias contra la organización AXXONGROUP (2026-11-25).

Si Microsoft cambia el paquete o sus opciones de autenticación, revisar el repo oficial antes
de seguir esta guía.

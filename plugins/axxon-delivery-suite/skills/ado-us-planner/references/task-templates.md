# Task Templates por Tipo de User Story — Patrón Axxon (4 fases)

Plantillas de Tasks reutilizables para acelerar el desglose de US en proyectos de implementación
de Microsoft Dynamics 365. **Todas las plantillas siguen el patrón Axxon de 4 fases**:

> **1. Análisis funcional → 2. Configuración / Custom → 3. Pruebas → 4. Documentación**

Las plantillas están pensadas para Story Points medianos (3-5 SP). Ajustá horas según el SP
real de la US. Las fases 1, 3 y 4 son relativamente estables; la fase 2 es la que más varía
según el tipo de US.

---

## 1. Configuración estándar (Sales / CS / FS / F&O)

Ejemplos: configurar SLA, Business Process Flow, Business Rules, Duplicate Detection, Auto-Number,
Queues, Routing rules, Goals, formularios estándar, dashboards OOTB.

**Fase 1 — Análisis funcional**
| # | Title | Description | Horas |
|---|-------|-------------|-------|
| 1 | Análisis funcional + decisión de approach | Revisar AC, validar supuestos con PM/cliente, identificar componente OOTB que cubre el requerimiento, documentar casos edge en el FDD. | 2h |

**Fase 2 — Configuración**
| # | Title | Description | Horas |
|---|-------|-------------|-------|
| 2 | Configurar en DEV dentro de la Solution | Realizar la configuración en el ambiente DEV dentro de la Solution del proyecto. Publicar cambios. | 2-4h |
| 3 | Promover Solution a TEST | Export Solution → Import en TEST. | 1h |

**Fase 3 — Pruebas**
| # | Title | Description | Horas |
|---|-------|-------------|-------|
| 4 | Pruebas funcionales unitarias en DEV | Ejecutar los AC + casos negativos. Capturar evidencias en SharePoint del proyecto. | 2h |
| 5 | Smoke test en TEST | Validar funcionamiento post-import. | 0.5h |

**Fase 4 — Documentación**
| # | Title | Description | Horas |
|---|-------|-------------|-------|
| 6 | Actualizar FDD y Solution Workbook | Documentar approach, parámetros y screenshots. Si aplica, agregar al User Guide. | 1h |

---

## 2. Customización con Power Platform (Low-code)

Ejemplos: Power Automate flow, Canvas app, Model-driven app form custom, custom column,
custom table, view, chart con FetchXML, Power Fx logic, PCF control de marketplace.

**Fase 1 — Análisis funcional**
| # | Title | Description | Horas |
|---|-------|-------------|-------|
| 1 | Análisis funcional + diseño técnico low-code | Detallar requerimiento, identificar tablas afectadas, validar con PM. Diseñar componente: trigger, acciones, conexiones, variables. Crear diagrama si aplica. | 3h |

**Fase 2 — Custom (low-code)**
| # | Title | Description | Horas |
|---|-------|-------------|-------|
| 2 | Build en DEV dentro de la Solution | Construir el flow/app/componente en DEV. Configurar conexiones y referencias. | 4-6h |
| 3 | Peer review / Code review | Revisión por consultor par o tech lead. Aplicar feedback. | 1h |
| 4 | Promover Solution a TEST | Export/Import. Reconfigurar conexiones en TEST. | 1.5h |

**Fase 3 — Pruebas**
| # | Title | Description | Horas |
|---|-------|-------------|-------|
| 5 | Pruebas unitarias en DEV | Probar cada rama lógica + manejo de errores + permisos. Documentar evidencias. | 2h |
| 6 | Smoke test en TEST | Validar funcionamiento post-deploy con conexiones reales. | 1h |

**Fase 4 — Documentación**
| # | Title | Description | Horas |
|---|-------|-------------|-------|
| 7 | Actualizar FDD/TDD + Solution Workbook | Documentar diseño y operación, agregar diagramas y screenshots. | 1.5h |

---

## 3. Customización Pro-code

Ejemplos: plug-in C#, JavaScript web resource, custom workflow activity, X++ extension,
PCF control desarrollado a medida.

**Fase 1 — Análisis funcional**
| # | Title | Description | Horas |
|---|-------|-------------|-------|
| 1 | Análisis funcional + revisión con tech lead | Revisar AC, validar que no haya alternativa OOTB o low-code. | 2h |
| 2 | Diseño técnico (TDD) | Definir clases, métodos, eventos, secured fields, performance. Documentar en TDD. | 3h |

> Contrato ADO (`axxon-dataverse-agent/docs/ado-contract.md`): las Tasks de Fase 2 llevan
> prefijo `[PC]`, tags `build-procode` + `comp-{componente}`, se crean **sin asignar** (las
> toma un dev desde `ado-dev-queue`) y cada una lleva un comentario `[axx:contrato-tecnico v1]`.

**Fase 2 — Custom (pro-code)** — una Task `[PC]` por pieza del plan aprobado
| # | Title | Description | Horas |
|---|-------|-------------|-------|
| 3 | `[PC] {pieza}` — desarrollo + tests | Rama por User Story (`code-repo-manager`), código según el contrato técnico, tests unitarios, Puerta 2, PR enlazado a la Task. | 6-12h |
| 4 | `[PC] {pieza}` — revisión de PR y registro/deploy en DEV | Atender la revisión (la aprueba y mergea una persona del equipo, nunca el agente) y registrar/desplegar en DEV. | 1.5h |
| 5 | Promoción a TEST | Por pipeline con gate de aprobación (plugins dentro de la solución; Functions con su pipeline). | 1.5h |

**Fase 3 — Pruebas**
| # | Title | Description | Horas |
|---|-------|-------------|-------|
| 6 | Unit tests automatizados | xUnit + mocks con licencia permisiva (no FakeXrmEasy v2+ salvo licencia comercial del cliente) / Jest para JS. Cobertura mínima 70%. | 3h |
| 7 | Pruebas funcionales E2E en DEV/TEST | Probar AC end-to-end (las valida el Funcional). | 2h |

**Fase 4 — Documentación**
| # | Title | Description | Horas |
|---|-------|-------------|-------|
| 8 | TDD final + links al PR | Actualizar TDD con la implementación real, dejar referencias al PR y commits. | 1.5h |

---

## 4. Integración

Ejemplos: integración con SAP, Workday, banco, AFIP, SharePoint, Service Bus, Logic Apps,
Azure Functions, custom API consumiendo Dataverse Web API.

**Fase 1 — Análisis funcional**
| # | Title | Description | Horas |
|---|-------|-------------|-------|
| 1 | Análisis de endpoints y contratos | Documentar request/response, autenticación, retry policy, payload, frecuencia. | 3h |
| 2 | Diseño de integración (TDD) | Definir patrón (sync/async), error handling, monitoring, modelo de staging si aplica. | 3h |

**Fase 2 — Custom (integración)**
| # | Title | Description | Horas |
|---|-------|-------------|-------|
| 3 | Modelo de datos en Dataverse / staging | Crear tablas/columnas para staging. Definir mapping. | 2h |
| 4 | Build de la integración | Implementar Logic App / Function / Power Automate. Configurar secrets en Key Vault. | 6-10h |
| 5 | Deploy a TEST | Configurar la integración en TEST con secrets correspondientes. | 2h |

**Fase 3 — Pruebas**
| # | Title | Description | Horas |
|---|-------|-------------|-------|
| 6 | Pruebas con mock / sandbox | Probar contra mock o sandbox del sistema externo. Validar retries y errores. | 3h |
| 7 | Pruebas E2E con sistema real | Test en ambiente integrado. Validar volumen y performance. | 3h |

**Fase 4 — Documentación**
| # | Title | Description | Horas |
|---|-------|-------------|-------|
| 8 | TDD final + runbook operativo | Diagrama de secuencia, manejo de errores, runbook para soporte. | 2h |

---

## 5. Migración de datos

Ejemplos: carga de master data (clientes, productos, contactos), migración desde legacy,
Configuration Migration Tool, Dataverse Bulk Operations.

**Fase 1 — Análisis funcional**
| # | Title | Description | Horas |
|---|-------|-------------|-------|
| 1 | Análisis del modelo origen + mapping | Entender estructura origen, volumen, calidad. Definir mapping en spreadsheet, transformaciones, defaults. | 5h |

**Fase 2 — Custom (migración)**
| # | Title | Description | Horas |
|---|-------|-------------|-------|
| 2 | Construcción de templates / paquetes | Armar templates Excel / Data Migration packages / scripts de carga. | 4h |
| 3 | Ajustes de mapping post-validación | Aplicar correcciones detectadas en validación de muestra. | 2h |

**Fase 3 — Pruebas**
| # | Title | Description | Horas |
|---|-------|-------------|-------|
| 4 | Carga de muestra (10-50 registros) | Carga inicial. Validación con usuario funcional. | 3h |
| 5 | Carga full en TEST | Carga completa en TEST. Reportar conteos y errores. | 3h |

**Fase 4 — Documentación**
| # | Title | Description | Horas |
|---|-------|-------------|-------|
| 6 | Procedimiento de carga + matriz de mapping | Documento operativo + matriz de mapping + lessons learned. | 2h |

---

## 6. Reportería / Analytics

Ejemplos: dashboard en Power BI, view personalizada, FetchXML report, chart, KPI en Customer Insights.

**Fase 1 — Análisis funcional**
| # | Title | Description | Horas |
|---|-------|-------------|-------|
| 1 | Análisis del KPI + diseño visual | Validar pregunta de negocio, granularidad, refresh. Wireframe del dashboard/view. | 3h |
| 2 | Modelado de datos | Identificar entidades, joins, métricas, filtros. Si Power BI, modelo semántico. | 3h |

**Fase 2 — Custom (reporte)**
| # | Title | Description | Horas |
|---|-------|-------------|-------|
| 3 | Build del reporte | Construir en Power BI / Dataverse view / FetchXML. Configurar permisos. | 4-6h |
| 4 | Publicación en workspace correspondiente | Publicar y configurar refresh schedule si aplica. | 1h |

**Fase 3 — Pruebas**
| # | Title | Description | Horas |
|---|-------|-------------|-------|
| 5 | Pruebas con datos reales | Validar números contra fuente de verdad. Ajustar fórmulas DAX. | 2h |
| 6 | Validación con usuario | Walkthrough con stakeholder. Ajustes finales. | 2h |

**Fase 4 — Documentación**
| # | Title | Description | Horas |
|---|-------|-------------|-------|
| 7 | Documentación del reporte | Doc del dataset, métricas, refresh schedule, audiencia. | 1h |

---

## 7. Seguridad / Roles / Teams

Ejemplos: definir security roles, business units, teams, field-level security, hierarchy security.

**Fase 1 — Análisis funcional**
| # | Title | Description | Horas |
|---|-------|-------------|-------|
| 1 | Análisis del modelo de seguridad | Mapear roles del cliente a security roles de D365. Validar matriz de permisos. | 3h |
| 2 | Diseño de Business Units / Teams | Definir BU hierarchy, teams (owner / access), territorial scope. | 2h |

**Fase 2 — Configuración (seguridad)**
| # | Title | Description | Horas |
|---|-------|-------------|-------|
| 3 | Build en DEV dentro de la Solution | Crear BUs, teams, security roles. Aplicar field security profiles. | 4h |
| 4 | Promover Solution a TEST | Export/Import. Re-asignar usuarios test. | 2h |

**Fase 3 — Pruebas**
| # | Title | Description | Horas |
|---|-------|-------------|-------|
| 5 | Pruebas con usuarios test | Crear usuarios test con cada rol, validar lo que ven y pueden hacer. | 3h |

**Fase 4 — Documentación**
| # | Title | Description | Horas |
|---|-------|-------------|-------|
| 6 | Matriz de seguridad + diagrama | Documento Excel con BU/Team hierarchy y matriz de permisos. | 2h |

---

## Tasks transversales que SIEMPRE conviene considerar

Estas no son una task por sí solas, pero acordate de revisar si la US las requiere:

- **Actualizar Master Data Sheet** si la US introduce nuevas tablas/columnas configurables.
- **Actualizar el Glossary del proyecto** si introduce un término nuevo.
- **Generar item de UAT** vinculado a la US (algunos clientes lo piden como work item separado).
- **Actualizar los Test Cases** del repositorio del proyecto (Azure Test Plans).
- **Notificar al Training Lead** si la US implica cambio en pantallas/procesos del usuario final.
- **Pedir aprobación de cambio** si el proyecto está en una fase con CCB (Change Control Board).

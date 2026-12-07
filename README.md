# CerebroDigital - Ecommerce

Conocimientos del equipo de Data sobre el modelo semántico de ventas ecommerce: tablas, relaciones, glosario y medidas.

## Contenido

| Ruta | Descripción |
|---|---|
| [modelo-ventas-ecommerce/](modelo-ventas-ecommerce/README.md) | Documentación del modelo semántico PB ECOM - DS008 - Ventas Ecommerce. |
| [.github/agents/ventas-ecommerce-modelo.agent.md](.github/agents/ventas-ecommerce-modelo.agent.md) | Agente de Copilot especializado en el modelo, que consulta Power BI en vivo. |

## Documentación del modelo

- [Tablas](modelo-ventas-ecommerce/tablas.md): tablas del modelo y su origen en Snowflake.
- [Diagrama de relaciones](modelo-ventas-ecommerce/diagrama-modelo.md): 27 relaciones (activas e inactivas).
- [Glosario](modelo-ventas-ecommerce/glosario.md): definiciones y convenciones de nombre.
- [Métricas originales](modelo-ventas-ecommerce/metricas_originales.md): medidas base del modelo.
- [Métricas extendidas](modelo-ventas-ecommerce/metricas-extendidas.md): 873 medidas de 9 informes.

## Modelo semántico

- **Workspace:** PB_Data
- **Modelo:** PB ECOM - DS008 - Ventas Ecommerce
- **Conexión XMLA:** `powerbi://api.powerbi.com/v1.0/myorg/PB_Data`

## Uso del agente

El agente se conecta al modelo con el MCP de Power BI (`ConnectFabric`, con `workspaceName=PB_Data` y `semanticModelName="PB ECOM - DS008 - Ventas Ecommerce"`). Las consultas son de solo lectura.

## Pendientes

- Confirmar la versión de las medidas de devoluciones (`TODAY()-364` o `TODAY()-365`).
- Confirmar la convención "mmdd com A1".
- Completar las definiciones pendientes del glosario.

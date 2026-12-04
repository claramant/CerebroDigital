# Modelo semántico: PB ECOM - DS008 - Ventas Ecommerce

- **Workspace:** PB_Data
- **Semantic model ID:** f810a6d2-1868-443f-9499-3e9d0bb46c25
- **Conexión (XMLA):** powerbi://api.powerbi.com/v1.0/myorg/PB_Data
- **Conexión desde el MCP:** `ConnectFabric` con `workspaceName=PB_Data` y `semanticModelName="PB ECOM - DS008 - Ventas Ecommerce"`
- **Fuente de definiciones:** MedidasVentasEcommerce.txt (exportación del 2026-11-30)

## Índice

- [Tablas](tablas.md)
- [Convenciones de nombre](convenciones.md)
- [Medidas de ventas (Click)](medidas-ventas-click.md)
- [Medidas de pedidos, envíos, rotura y SINT](medidas-pedidos.md)
- [Medidas de márgenes y costes](medidas-margenes-costes.md)

## Limitaciones de la exportación

- Las líneas 398 a 771 se omiten en el export, así que muchas medidas no aparecen completas.
- Algunas expresiones aparecen truncadas (`/* Lines ... omitted */`). Se indica en cada medida.
- Las carpetas Ventas\Facturada-Prescriptora y Trafico no aparecen en el export.
- Las relaciones entre tablas y las columnas no están documentadas aún.

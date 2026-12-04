# Modelo semántico: PB ECOM - DS008 - Ventas Ecommerce

- **Workspace:** PB_Data
- **Modelo:** PB ECOM - DS008 - Ventas Ecommerce
- **Semantic model ID:** f810a6d2-1868-443f-9499-3e9d0bb46c25
- **Conexión (XMLA):** powerbi://api.powerbi.com/v1.0/myorg/PB_Data
- **Modo de almacenamiento:** Import (todas las tablas)
- **Conexión desde el MCP:** `ConnectFabric` con `workspaceName=PB_Data` y `semanticModelName="PB ECOM - DS008 - Ventas Ecommerce"`

## Tablas (16)

| Tabla | Tipo | Columnas | Notas |
|---|---|---|---|
| PEDIDOS_DEVOS | Hechos | 28 | 123 particiones |
| VENTA_GLOBAL | Hechos | 6 | |
| ARTICULO_MCC | Dimensión/hechos | 42 | 1 medida (`rows`) |
| V_DIM_TIEMPO | Calendario | 23 | |
| V_DIM_TIEMPO_COMPLETA | Calendario | 17 | |
| PAIS | Dimensión | 11 | |
| LOCALIZACION | Dimensión | 8 | |
| DISPOSITIVO | Dimensión | 2 | |
| TIPO_PAGO | Dimensión | 2 | |
| TIPO_MOVIMIENTO | Dimensión | 2 | |
| TIPO_ORIGEN | Dimensión | 3 | |
| TIPO ENVIO | Dimensión | 3 | |
| TEMPORADA | Dimensión | 2 | |
| TRAFICO | Hechos | 4 | |
| Tipo_KPI | Auxiliar | 1 | |
| #Medidas | Tabla de medidas | 1 | 182 medidas |

## Medidas (183 en total)

Carpetas de visualización principales (`displayFolder`):

- **Ventas\\Click**: importes y unidades (Base, A1, YOY, Sint)
- **Ventas\\Facturada-Prescriptora**: importes y unidades facturados, peso por canal (sin ASOS y AY)
- **Pedidos**: número de pedidos, subpedidos, cesta media, unidades por pedido, FreeShipping, tipo de envío (Standard, Express, SameDay, Drop Point, Tienda, Otros), SINT
- **Pedidos\\Rotura**: rotura de stock (%, A1, YOY p.p., Acum 1S)
- **Margenes** y **Costes e Ingresos** (mayoría ocultas): coste de compra, costes operativos, logística, transporte, tarjetas, call centre, margen bruto y operativo
- **Trafico**: tráfico, conversión, variación de tráfico, € generado por visita

Sufijos y convenciones observadas en los nombres:

- **A1**: año anterior (comparable)
- **mmdd com A1**: periodo comparable con el mismo día de la semana y fecha equivalente del año anterior (interpretación a confirmar)
- **Acum 1S / Acum 4S / Acum FY Actual**: acumulados por semestre, cuatrimestre o año fiscal
- **S1**: semestre
- **YOY p.p. / WOW p.p.**: variación interanual o semanal en puntos porcentuales
- **(Facturadas)**: versión sobre ventas facturadas, en lugar de ventas por click
- **Excepcion Filtro**: medidas que ignoran el filtro estándar (a confirmar)

Medidas clave:

- Ventas: Importe €, Ventas: Importe € sin impuesto, Ventas: Unidades
- Venta bruta €, Devoluciones €
- Numero de Pedidos, Numero de Subpedidos, Cesta Media, Unidades medias por Pedido
- Rotura %, Conversion, Trafico
- Margen Bruto €, Margen Operativo €, Coste Logística €

## Pendiente de documentar

- Relaciones entre tablas (no revisadas aún; se pueden exportar con el MCP de Power BI)
- Columnas de cada tabla (solo se ha revisado el conteo)
- Significado exacto de las medidas ocultas y de las convenciones marcadas como "a confirmar"

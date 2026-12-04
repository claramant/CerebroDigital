# Tablas del modelo

| Tabla | Tipo | Columnas | Notas |
|---|---|---|---|
| PEDIDOS_DEVOS | Hechos | 28 | 123 particiones. Tabla principal de ventas. Columnas usadas en medidas: IMPORTE_EUROS, IMPORTE_EUROS_SIMP, UNIDADES, ID_PEDIDO, ID_FECHA, INGRESO_TRANSPORTE |
| VENTA_GLOBAL | Hechos | 6 | |
| TRAFICO | Hechos | 4 | |
| ARTICULO_MCC | Dimensión/hechos | 42 | Medida `rows` = COUNTROWS(ARTICULO_MCC) |
| V_DIM_TIEMPO | Calendario | 23 | Usa FECHA_MISMO_DIA_COMERCIAL (relación inactiva con PEDIDOS_DEVOS[ID_FECHA]) y ID_FECHA |
| V_DIM_TIEMPO_COMPLETA | Calendario | 17 | |
| PAIS | Dimensión | 11 | |
| LOCALIZACION | Dimensión | 8 | |
| DISPOSITIVO | Dimensión | 2 | |
| TIPO_PAGO | Dimensión | 2 | |
| TIPO_MOVIMIENTO | Dimensión | 2 | Columna DESCRIPCION; filtra "VENTA" en Numero de Pedidos |
| TIPO_ORIGEN | Dimensión | 3 | |
| TIPO ENVIO | Dimensión | 3 | Columna TIPO_ENVIO_PEDIDO: Standard, Express, SameDay, Drop point, Tienda, Otros |
| TEMPORADA | Dimensión | 2 | |
| Tipo_KPI | Auxiliar | 1 | |
| #Medidas | Tabla de medidas | 1 | Contiene las medidas del modelo |

Pendiente: columnas completas de cada tabla y relaciones.

## Origen en Snowflake

Fuente según metadatos de Power BI. Las vistas existen en `DATAWAREHOUSE_PULL` (verificado); los datos aún no se han contrastado con las medidas.

| Tabla en Power BI | Vista de origen en Snowflake |
|---|---|
| PEDIDOS_DEVOS | PB_ECOMMERCE.V_FACT_VENTAS_SIN_COSTES |
| VENTA_GLOBAL | PB_ECOMMERCE.V_FACT_AGG_VENTA_GLOBAL_PRESCRIPTORA |
| LOCALIZACION | PB_ECOMMERCE.V_DIM_LOCALIZACION |
| ARTICULO_MCC | PB_ECOMMERCE.V_DIM_ARTICULO_TALLA_COLOR |
| PAIS | PB_COMERCIAL.V_DIM_PAIS |
| DISPOSITIVO | PB_ECOMMERCE.V_DIM_TIPO_DISPOSITIVO_UNIFICADO |
| TIPO_PAGO | PB_ECOMMERCE.V_DIM_TIPO_PAGO_UNIFICADO (renombra ID y DESC) |
| TIPO_ORIGEN | PB_ECOMMERCE.DIM_TIPO_ORIGEN_STOCK (tabla base) |
| TIPO ENVIO | PB_ECOMMERCE.DIM_TIPO_ENVIO (tabla base) |
| TIPO_MOVIMIENTO | PB_ECOMMERCE.V_DIM_TIPO_MOVIMIENTO |
| TEMPORADA | PB_ECOMMERCE.V_DIM_TEMPORADA |
| Tipo_KPI | Sin origen en Snowflake: valores fijos en el M |
| #Medidas | Tabla de medidas, sin origen en Snowflake. `Medidas` no consultada |
Nota: `UNIFIED_DATA.ECOMMERCE.V_FACT_ORDERS_RETURNS` (con equivalencias a `MIC_FACT`) explica el origen funcional, pero no se ha confirmado que el modelo lea de ella directamente. PEDIDOS_DEVOS usa particiones por rango (PolicyRange) y su expresión M no es accesible desde la API, así que `PB_ECOMMERCE.V_FACT_VENTAS_SIN_COSTES` sigue sin confirmar. TIPO_ORIGEN, TIPO ENVIO y TIPO_MOVIMIENTO leen el esquema de un parámetro de conexión; los objetos existen en PB_ECOMMERCE. Confirmados por M: VENTA_GLOBAL, LOCALIZACION, TIPO_PAGO, DISPOSITIVO y ARTICULO_MCC.

Acceso: las 7 vistas se encuentran en `DATAWAREHOUSE_PULL` (6 en `PB_ECOMMERCE` y `V_DIM_PAIS` en `PB_COMERCIAL`). `V_FACT_VENTAS_SIN_COSTES` tiene 158.186 filas para 2026-09-14. La vista no tiene columna de país ni de canal: el país se obtiene uniendo `ID_LOCALIZACION` con `V_DIM_LOCALIZACION`.

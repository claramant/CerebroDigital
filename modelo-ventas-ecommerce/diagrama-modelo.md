# Diagrama del modelo semántico

Relaciones leídas del modelo `PB ECOM - DS008 - Ventas Ecommerce` (workspace PB_Data) con la API de Power Bi (2026-12-07). Son 27 relaciones, todas con cardinalidad muchos a uno (Many a One) y filtro en una dirección (OneDirection), desde la tabla de hechos o dimensión "muchos" hacia la dimensión "uno".

Las líneas discontinuas son relaciones **inactivas**. No filtran por defecto y solo se usan dentro de una medida con `USERELATIONSHIP`. Por eso `PEDIDOS_DEVOS` tiene varias relaciones con `V_DIM_TIEMPO`: solo una está activa (`ID_FECHA`) y el resto se usan en medidas "mmdd com A1", de semana anterior o de devoluciones.

Las columnas mostradas son solo las que intervienen en las relaciones. Las demás columnas de cada tabla están en [tablas.md](tablas.md).

## Diagrama

```mermaid
erDiagram
    VENTA_GLOBAL {
        col ID_FECHA
        col ID_SALE_TYPE
        col LOC
    }
    PEDIDOS_DEVOS {
        col ID_FECHA
        col ID_FECHA_DEVOL
        col ID_TIPO_MOVIMIENTO
        col ID_CAMPANA_PERIODO
        col ID_TIPO_ENVIO
        col ID_TIPO_ORIGEN_STOCK
        col ID_LOCALIZACION
        col ID_TIPO_DISPOSITIVO
        col ID_TIPO_PAGO
        col SKU
    }
    TRAFICO {
        col ID_FECHA
        col ID_PAIS
        col ID_TIPO_DISPOSITIVO
    }
    V_DIM_TIEMPO {
        col ID_FECHA
        col FECHA_MISMO_DIA_COMERCIAL
        col FECHA_SEMANA_ANTERIOR
    }
    V_DIM_TIEMPO_COMPLETA {
        col ID_FECHA
        col FECHA_MISMO_DIA_COMERCIAL
    }
    LOCALIZACION {
        col ID_LOCALIZACION
        col ID_PAIS
    }
    PAIS {
        col ID_PAIS_PEDIDOS
    }
    DISPOSITIVO {
        col ID_TIPO_DISPOSITIVO
    }
    TIPO_MOVIMIENTO {
        col ID_TIPO_MOVIMIENTO
    }
    TIPO_ENVIO {
        col ID_TIPO_ENVIO_PEDIDO_ECOMMERCE
    }
    TIPO_ORIGEN {
        col ID_TIPO_ORIGEN
    }
    TIPO_PAGO {
        col ID_TIPO_PAGO_ECOMMERCE
    }
    TEMPORADA {
        col ID_CAMPANA_PERIODO
    }
    ARTICULO_MCC {
        col SKU
    }

    VENTA_GLOBAL }o--|| LOCALIZACION : "LOC a ID_LOCALIZACION"
    VENTA_GLOBAL }o--|| TIPO_MOVIMIENTO : "ID_SALE_TYPE a ID_TIPO_MOVIMIENTO"
    VENTA_GLOBAL }o--|| V_DIM_TIEMPO : "ID_FECHA (activa)"
    VENTA_GLOBAL }o..|| V_DIM_TIEMPO : "ID_FECHA a FECHA_MISMO_DIA_COMERCIAL (inactiva)"
    VENTA_GLOBAL }o..|| V_DIM_TIEMPO : "ID_FECHA a FECHA_SEMANA_ANTERIOR (inactiva)"
    PEDIDOS_DEVOS }o--|| V_DIM_TIEMPO : "ID_FECHA (activa)"
    PEDIDOS_DEVOS }o..|| V_DIM_TIEMPO : "ID_FECHA a FECHA_MISMO_DIA_COMERCIAL (inactiva)"
    PEDIDOS_DEVOS }o..|| V_DIM_TIEMPO : "ID_FECHA a FECHA_SEMANA_ANTERIOR (inactiva)"
    PEDIDOS_DEVOS }o..|| V_DIM_TIEMPO : "ID_FECHA_DEVOL a ID_FECHA (inactiva)"
    PEDIDOS_DEVOS }o..|| V_DIM_TIEMPO : "ID_FECHA_DEVOL a FECHA_MISMO_DIA_COMERCIAL (inactiva)"
    PEDIDOS_DEVOS }o..|| V_DIM_TIEMPO : "ID_FECHA_DEVOL a FECHA_SEMANA_ANTERIOR (inactiva)"
    PEDIDOS_DEVOS }o--|| V_DIM_TIEMPO_COMPLETA : "ID_FECHA (activa)"
    PEDIDOS_DEVOS }o..|| V_DIM_TIEMPO_COMPLETA : "ID_FECHA a FECHA_MISMO_DIA_COMERCIAL (inactiva)"
    PEDIDOS_DEVOS }o--|| TIPO_MOVIMIENTO : "ID_TIPO_MOVIMIENTO"
    PEDIDOS_DEVOS }o--|| TEMPORADA : "ID_CAMPANA_PERIODO"
    PEDIDOS_DEVOS }o--|| TIPO_ENVIO : "ID_TIPO_ENVIO"
    PEDIDOS_DEVOS }o--|| TIPO_ORIGEN : "ID_TIPO_ORIGEN_STOCK"
    PEDIDOS_DEVOS }o--|| LOCALIZACION : "ID_LOCALIZACION"
    PEDIDOS_DEVOS }o--|| DISPOSITIVO : "ID_TIPO_DISPOSITIVO"
    PEDIDOS_DEVOS }o--|| TIPO_PAGO : "ID_TIPO_PAGO"
    PEDIDOS_DEVOS }o--|| ARTICULO_MCC : "SKU"
    TRAFICO }o--|| V_DIM_TIEMPO : "ID_FECHA (activa)"
    TRAFICO }o..|| V_DIM_TIEMPO : "ID_FECHA a FECHA_MISMO_DIA_COMERCIAL (inactiva)"
    TRAFICO }o..|| V_DIM_TIEMPO : "ID_FECHA a FECHA_SEMANA_ANTERIOR (inactiva)"
    TRAFICO }o--|| PAIS : "ID_PAIS a ID_PAIS_PEDIDOS"
    TRAFICO }o--|| DISPOSITIVO : "ID_TIPO_DISPOSITIVO"
    LOCALIZACION }o--|| PAIS : "ID_PAIS a ID_PAIS_PEDIDOS"
```

## Lista de relaciones

| # | Tabla origen (muchos) | Columna origen | Tabla destino (uno) | Columna destino | Cardinalidad | Activa | Filtro |
|---|---|---|---|---|---|---|---|
| 1 | VENTA_GLOBAL | LOC | LOCALIZACION | ID_LOCALIZACION | N:1 | Sí | Una dirección |
| 2 | VENTA_GLOBAL | ID_SALE_TYPE | TIPO_MOVIMIENTO | ID_TIPO_MOVIMIENTO | N:1 | Sí | Una dirección |
| 3 | VENTA_GLOBAL | ID_FECHA | V_DIM_TIEMPO | ID_FECHA | N:1 | Sí | Una dirección |
| 4 | VENTA_GLOBAL | ID_FECHA | V_DIM_TIEMPO | FECHA_MISMO_DIA_COMERCIAL | N:1 | No | Una dirección |
| 5 | VENTA_GLOBAL | ID_FECHA | V_DIM_TIEMPO | FECHA_SEMANA_ANTERIOR | N:1 | No | Una dirección |
| 6 | PEDIDOS_DEVOS | ID_FECHA | V_DIM_TIEMPO | ID_FECHA | N:1 | Sí | Una dirección |
| 7 | PEDIDOS_DEVOS | ID_FECHA | V_DIM_TIEMPO | FECHA_MISMO_DIA_COMERCIAL | N:1 | No | Una dirección |
| 8 | PEDIDOS_DEVOS | ID_FECHA | V_DIM_TIEMPO | FECHA_SEMANA_ANTERIOR | N:1 | No | Una dirección |
| 9 | PEDIDOS_DEVOS | ID_FECHA_DEVOL | V_DIM_TIEMPO | ID_FECHA | N:1 | No | Una dirección |
| 10 | PEDIDOS_DEVOS | ID_FECHA_DEVOL | V_DIM_TIEMPO | FECHA_MISMO_DIA_COMERCIAL | N:1 | No | Una dirección |
| 11 | PEDIDOS_DEVOS | ID_FECHA_DEVOL | V_DIM_TIEMPO | FECHA_SEMANA_ANTERIOR | N:1 | No | Una dirección |
| 12 | PEDIDOS_DEVOS | ID_FECHA | V_DIM_TIEMPO_COMPLETA | ID_FECHA | N:1 | Sí | Una dirección |
| 13 | PEDIDOS_DEVOS | ID_FECHA | V_DIM_TIEMPO_COMPLETA | FECHA_MISMO_DIA_COMERCIAL | N:1 | No | Una dirección |
| 14 | PEDIDOS_DEVOS | ID_TIPO_MOVIMIENTO | TIPO_MOVIMIENTO | ID_TIPO_MOVIMIENTO | N:1 | Sí | Una dirección |
| 15 | PEDIDOS_DEVOS | ID_CAMPANA_PERIODO | TEMPORADA | ID_CAMPANA_PERIODO | N:1 | Sí | Una dirección |
| 16 | PEDIDOS_DEVOS | ID_TIPO_ENVIO | TIPO ENVIO | ID_TIPO_ENVIO_PEDIDO_ECOMMERCE | N:1 | Sí | Una dirección |
| 17 | PEDIDOS_DEVOS | ID_TIPO_ORIGEN_STOCK | TIPO_ORIGEN | ID_TIPO_ORIGEN | N:1 | Sí | Una dirección |
| 18 | PEDIDOS_DEVOS | ID_LOCALIZACION | LOCALIZACION | ID_LOCALIZACION | N:1 | Sí | Una dirección |
| 19 | PEDIDOS_DEVOS | ID_TIPO_DISPOSITIVO | DISPOSITIVO | ID_TIPO_DISPOSITIVO | N:1 | Sí | Una dirección |
| 20 | PEDIDOS_DEVOS | ID_TIPO_PAGO | TIPO_PAGO | ID_TIPO_PAGO_ECOMMERCE | N:1 | Sí | Una dirección |
| 21 | PEDIDOS_DEVOS | SKU | ARTICULO_MCC | SKU | N:1 | Sí | Una dirección |
| 22 | TRAFICO | ID_FECHA | V_DIM_TIEMPO | ID_FECHA | N:1 | Sí | Una dirección |
| 23 | TRAFICO | ID_FECHA | V_DIM_TIEMPO | FECHA_MISMO_DIA_COMERCIAL | N:1 | No | Una dirección |
| 24 | TRAFICO | ID_FECHA | V_DIM_TIEMPO | FECHA_SEMANA_ANTERIOR | N:1 | No | Una dirección |
| 25 | TRAFICO | ID_PAIS | PAIS | ID_PAIS_PEDIDOS | N:1 | Sí | Una dirección |
| 26 | TRAFICO | ID_TIPO_DISPOSITIVO | DISPOSITIVO | ID_TIPO_DISPOSITIVO | N:1 | Sí | Una dirección |
| 27 | LOCALIZACION | ID_PAIS | PAIS | ID_PAIS_PEDIDOS | N:1 | Sí | Una dirección |

## Puntos a tener en cuenta

- `PEDIDOS_DEVOS` se conecta a `V_DIM_TIEMPO` y a `V_DIM_TIEMPO_COMPLETA` directamente. No hay relación entre `V_DIM_TIEMPO` y `V_DIM_TIEMPO_COMPLETA`.
- `PEDIDOS_DEVOS` no tiene relación directa con `PAIS`. El país se obtiene a través de `LOCALIZACION` (relación 27 y 18).
- `ARTICULO_MCC` se une solo con `PEDIDOS_DEVOS` por `SKU` (relación 21).
- `VENTA_GLOBAL` no tiene relación con `ARTICULO_MCC` ni con `TIPO ENVIO`, `TIPO_PAGO` o `DISPOSITIVO`.
- `TRAFICO` se relaciona con `V_DIM_TIEMPO`, `PAIS` y `DISPOSITIVO`, pero no con `LOCALIZACION`.
- Todas las relaciones son de un solo sentido. No hay relaciones bidireccionales ni de muchos a muchos.

Nota: el diagrama anterior (captura del 2026-11-30) tenía varios errores: una relación `VENTA_GLOBAL` con `LOCALIZACION` por `ID_LOCALIZACION` (es por `LOC`), otra entre `V_DIM_TIEMPO` y `V_DIM_TIEMPO_COMPL` (no existe) y no mostraba las relaciones inactivas.

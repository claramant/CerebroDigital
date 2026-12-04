# Diagrama del modelo semántico

Representación de las tablas visibles en la vista de modelo (captura del 2026-11-30). Las relaciones se han leído de la captura y no están verificadas con TMDL; las columnas mostradas son solo las visibles o parcialmente visibles.

```mermaid
erDiagram
    VENTA_GLOBAL {
        string ID_FECHA
        string ID_SALE_TYPE
        decimal IMPORTE_EUROS
        int UNIDADES
    }
    PEDIDOS_DEVOS {
        string ID_FECHA
        string ID_CAMPANA_PERIODO
        string GENERO
        string FECHA_INCREMENTAL
    }
    V_DIM_TIEMPO {
        string FECHA
        string DESCRIPCION_MES
        string DIA_SEMANA
        string FECHA_MISMO_DIA_COMERCIAL
    }
    V_DIM_TIEMPO_COMPL {
        string DESC_FECHA
        string DESC_QUARTER
        string FECHA_MISMO_DIA_CALENDARIO
    }
    TRAFICO {
        string ID_FECHA
        string ID_PAIS
        string ID_TIPO_DISPOSITIVO
        int NUM_VISITAS
    }
    LOCALIZACION {
        string CANAL_VENTA
        string ID_LOCALIZACION
        string ID_PAIS
        string TIPO_TIENDA
    }
    PAIS {
        string DESCRIPCION
        string ID_PAIS
        string PAIS_ISO
    }
    DISPOSITIVO {
        string DESCRIPCION
        string ID_TIPO_DISPOSITIVO
    }
    ARTICULO_MCC {
        string CAMPANIA
        string COLOR
        string FAMILY
    }
    TIPO_ENVIO {
        string ID_TIPO_ENVIO_PEDIDO_ECOMMERCE
        string TIPO_ENVIO_PEDIDO
    }
    TIPO_PAGO {
        string ID_TIPO_PAGO_ECOMMERCE
        string TIPO_PAGO
    }
    TEMPORADA {
        string ID_CAMPANA_PERIODO
        string TEMPORADA
    }

    VENTA_GLOBAL }o--|| V_DIM_TIEMPO : "ID_FECHA"
    PEDIDOS_DEVOS }o--|| V_DIM_TIEMPO : "ID_FECHA"
    V_DIM_TIEMPO ||--|| V_DIM_TIEMPO_COMPL : "FECHA"
    TRAFICO }o--|| V_DIM_TIEMPO : "ID_FECHA"
    TRAFICO }o--|| PAIS : "ID_PAIS"
    TRAFICO }o--|| DISPOSITIVO : "ID_TIPO_DISPOSITIVO"
    LOCALIZACION }o--|| PAIS : "ID_PAIS"
    VENTA_GLOBAL }o--|| LOCALIZACION : "ID_LOCALIZACION"
    PEDIDOS_DEVOS }o--o| ARTICULO_MCC : "ID_ARTICULO"
    PEDIDOS_DEVOS }o--|| TIPO_ENVIO : "ID_TIPO_ENVIO"
    PEDIDOS_DEVOS }o--|| TIPO_PAGO : "ID_TIPO_PAGO"
    PEDIDOS_DEVOS }o--|| TEMPORADA : "ID_CAMPANA_PERIODO"
```

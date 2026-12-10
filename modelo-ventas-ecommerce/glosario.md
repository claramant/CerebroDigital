# Glosario del modelo de ventas ecommerce

Modelo semántico: PB ECOM - DS008 - Ventas Ecommerce (workspace PB_Data).

Este documento explica los conceptos, tablas, medidas y convenciones del modelo. Cuando algo no está confirmado en el modelo o en los datos, se marca como **pendiente**. Las definiciones que dependen de la exportación de medidas indican si el cuerpo DAX está completo o truncado.

## Índice

1. [Cómo leer este documento](#1-cómo-leer-este-documento)
2. [Contexto del modelo](#2-contexto-del-modelo)
3. [Tablas y su papel](#3-tablas-y-su-papel)
4. [Calendario y fechas](#4-calendario-y-fechas)
5. [Convenciones de nombre](#5-convenciones-de-nombre)
6. [Pedidos, subpedidos y unidades](#6-pedidos-subpedidos-y-unidades)
7. [Rotura](#7-rotura)
8. [Envíos y free shipping](#8-envíos-y-free-shipping)
9. [SINT](#9-sint)
10. [Ventas Click y Facturada](#10-ventas-click-y-facturada)
11. [Márgenes y costes](#11-márgenes-y-costes)
12. [Tráfico](#12-tráfico)
13. [Artículos: jerarquía, tipos y dobles referencias](#13-artículos-jerarquía-tipos-y-dobles-referencias)
14. [Relaciones entre tablas](#14-relaciones-entre-tablas)
15. [Limitaciones y pendientes](#15-limitaciones-y-pendientes)
16. [Glosario alfabético](#16-glosario-alfabético)

## 1. Cómo leer este documento

- Los nombres de tablas y medidas se escriben tal y como aparecen en el modelo.
- Las expresiones DAX se muestran como están en la exportación del 2026-11-30. Si una expresión aparece truncada, se indica.
- Para el detalle medida a medida, consultar [métricas originales del modelo](metricas_originales.md).

## 2. Contexto del modelo

El modelo recoge la actividad de ventas online. Su tabla central es `PEDIDOS_DEVOS`, con un registro por línea de pedido. Sobre ella se calculan importes, unidades, número de pedidos, cesta media, rotura, tipos de envío y comparativas con el año anterior.

Los datos proceden de vistas de Snowflake. El origen de cada tabla está en [tablas.md](tablas.md).

## 3. Tablas y su papel

| Tabla | Tipo | Función |
|---|---|---|
| PEDIDOS_DEVOS | Hechos | Tabla principal de ventas. Contiene importes, unidades, pedidos y envíos. |
| VENTA_GLOBAL | Hechos | Venta agregada de la prescriptora. |
| TRAFICO | Hechos | Visitas por fecha, país y dispositivo. |
| ARTICULO_MCC | Dimensión y hechos | Información de artículos. Ver [sección 13](#13-artículos-jerarquía-tipos-y-dobles-referencias). |
| V_DIM_TIEMPO | Calendario | Fechas, mes, día de la semana y fecha del mismo día comercial del año anterior. |
| V_DIM_TIEMPO_COMPLETA | Calendario | Fechas con trimestres y fecha del mismo día del calendario. |
| PAIS | Dimensión | Países. |
| LOCALIZACION | Dimensión | Localizaciones de venta, con canal y tipo de tienda. |
| DISPOSITIVO | Dimensión | Tipo de dispositivo. |
| TIPO_PAGO | Dimensión | Forma de pago. |
| TIPO_MOVIMIENTO | Dimensión | Tipo de movimiento. Se filtra por `VENTA` en el número de pedidos. |
| TIPO_ORIGEN | Dimensión | Origen del stock. |
| TIPO ENVIO | Dimensión | Tipo de envío del pedido. Valores: Standard, Express, SameDay, Drop point, Tienda, Otros. |
| TEMPORADA | Dimensión | Temporada o campaña. |
| Tipo_KPI | Auxiliar | Tabla auxiliar de una columna. Función no documentada. |
| #Medidas | Tabla de medidas | Contenedor de las medidas del modelo. |

## 4. Calendario y fechas

### ID_FECHA

Clave de fecha que usan `PEDIDOS_DEVOS` y `VENTA_GLOBAL` para unirse con `V_DIM_TIEMPO`. Es de tipo fecha (DATE), no AAAAMMDD: restar 7 o 28 equivale a días naturales. Verificado en Snowflake (`PB_COMERCIAL.V_DIM_TIEMPO`).

### FECHA_MISMO_DIA_COMERCIAL

Columna de `V_DIM_TIEMPO` que indica la fecha del mismo día comercial del año anterior. Está desplazada 364 días (52 semanas) respecto a `ID_FECHA`, con el mismo día de la semana. Verificado en Snowflake: 1097 filas, ninguna con desfase de 365 días. Se usa en una relación inactiva con `PEDIDOS_DEVOS[ID_FECHA]`. Las medidas que la usan activan esa relación con `USERELATIONSHIP`.

### Relación inactiva

Relación que no filtra por defecto. Solo se activa dentro de una medida concreta con `USERELATIONSHIP`. Por eso las medidas "mmdd com A1" pueden comparar contra el año anterior sin alterar el resto de medidas.

## 5. Convenciones de nombre

### A1

Año anterior. Una medida con A1 en el nombre calcula el mismo indicador sobre el periodo comparable del año anterior.

### mmdd com A1

"mmdd com A1" significa "mismo día comercial del año anterior". Las medidas lo implementan así:

```dax
CALCULATE(..., USERELATIONSHIP(V_DIM_TIEMPO[FECHA_MISMO_DIA_COMERCIAL], PEDIDOS_DEVOS[ID_FECHA]))
```

Es un desplazamiento de calendario: no aplica un filtro bilateral sobre el MMDD de ambos periodos. Confirmado en el DAX en vivo de `Ventas: Importe € mmdd com A1`, `Ventas: Importe € Acum 1S mmdd com A1` y `Numero de Pedidos A1`.

### Acumulados

- **Acum 1S**: últimos 7 días hasta la fecha máxima. Filtro `ID_FECHA <= MAX(ID_FECHA) && ID_FECHA > MAX(ID_FECHA) - 7`.
- **Acum 4S**: últimos 28 días hasta la fecha máxima. Filtro `ID_FECHA <= MAX(ID_FECHA) && ID_FECHA > MAX(ID_FECHA) - 28`.
- **Acum FY Actual**: acumulado del año fiscal. Citado en la ficha del agente; no aparece en la exportación.

Como `ID_FECHA` es de tipo fecha, 7 y 28 equivalen a días naturales.

### Variaciones

- **YOY**: variación interanual. Se calcula como `DIVIDE(actual, A1) - 1`. Muchas medidas devuelven vacío con `IF(..., BLANK())` para no mostrar valores engañosos.
- **WOW**: variación semanal.
- **p.p.**: puntos porcentuales. Es la diferencia entre dos ratios, por ejemplo `[Rotura %] - [Rotura % A1]`. No es una variación relativa.
- **% <tipo>**: proporción de un tipo sobre el total, `DIVIDE(Numero de Pedidos <tipo>, Numero de Pedidos)`.

### Otros sufijos

- **(Facturadas)**: versión sobre venta facturada. No está en la exportación.
- **Excepcion Filtro**: medidas de subpedidos que usan `CALCULATETABLE` sobre `DISTINCT(PEDIDOS_DEVOS[ID_PEDIDO])`. El cuerpo está truncado; el significado exacto del filtro no está confirmado.
- **S1**: semestre. No hay medidas S1 en la exportación.
- **Sint / SINT**: subpedidos o unidades con un tipo concreto. El significado de negocio no está confirmado. Ver [sección 9](#9-sint).

## 6. Pedidos, subpedidos y unidades

### Numero de Pedidos

Pedidos distintos con movimiento de tipo venta. El glosario corporativo (Glomen) define pedido ecommerce excluyendo cancelados y reposición; no está confirmado que el filtro `VENTA` aplique esa misma regla.

```dax
CALCULATE(DISTINCTCOUNT(PEDIDOS_DEVOS[ID_PEDIDO]), TIPO_MOVIMIENTO[DESCRIPCION] = "VENTA")
```

### Numero de Subpedidos

Cuenta de filas de `PEDIDOS_DEVOS`. El cuerpo está truncado en la exportación, así que no se puede confirmar qué filas exactamente se cuentan.

### Cesta Media

```dax
DIVIDE(Ventas: Importe €, Numero de Pedidos)
```

Importe medio por pedido.

### Unidades medias por Pedido y por Subpedido

- `DIVIDE(Ventas: Unidades, Numero de Pedidos)`
- `DIVIDE(Ventas: Unidades, Numero de Subpedidos)`

### Numero de MCC-Camp con venta 1S

Cuenta de productos (MCC y campaña) con venta en el periodo 1S. Usa `FILTER` y `SUMX`. El cuerpo está truncado.

## 7. Rotura

La rotura mide la fragmentación de pedidos: cuántos subpedidos genera cada pedido. Es el porcentaje de pedidos que dan lugar a más de un subpedido. No es demanda no servida.

**Pendiente:** la fórmula `DIVIDE(Numero de Subpedidos, Numero de Pedidos) - 1` mide subpedidos adicionales por pedido, no la proporción de pedidos fragmentados. Confirmar si esa es la intención.

- **Rotura %**: `DIVIDE(Numero de Subpedidos, Numero de Pedidos) - 1`
- **Rotura % A1**: igual sobre el año anterior, con `USERELATIONSHIP`.
- **Rotura % YOY p.p.**: `[Rotura %] - [Rotura % A1]`
- **Rotura % Acum 1S**: rotura con filtro de los últimos 7 días.
- **Rotura % Excepcion Filtro**: `DIVIDE(Numero Subpedidos Excepcion Filtro, Numero de Pedidos) - 1`

**Atención:** la expresión está tal cual en la exportación, con `- 1` al final. Verificar en el modelo antes de usarla en un informe.

## 8. Envíos y free shipping

### Free shipping

- **Numero de Pedidos con FreeShiping**: pedidos con envío gratuito. Cuerpo truncado.
- **Porcentaje de Pedidos con Freeshiping %**: `DIVIDE(Numero de Pedidos con FreeShiping, Numero de Pedidos)`.
- **Porcentaje de Pedidos con Freeshiping % mmdd com A1**: `DIVIDE(FreeShiping A1, Numero de Pedidos A1)`.
- **YOY Numero de Pedidos con FreeShiping mmdd com A1**: `DIVIDE(FreeShiping - FreeShiping A1, FreeShiping A1)`, en blanco si no hay dato.

### Tipos de envío

La tabla `TIPO ENVIO` contiene seis valores: Standard, Express, SameDay, Drop point, Tienda y Otros. Cada uno tiene el mismo patrón de medidas:

- **Numero de Pedidos <tipo>**: filtra por `'TIPO ENVIO'[TIPO_ENVIO_PEDIDO]`.
- **Numero de Pedidos <tipo> A1**: igual con `USERELATIONSHIP`.
- **% Pedidos <tipo>**: proporción sobre el total de pedidos.
- **% Pedidos <tipo> A1** y **% Pedidos <tipo> Acum 1S**: versiones comparativa y acumulada.

En Drop Point, el valor en la tabla es "Drop point" (con minúscula). El resto usa mayúscula inicial.

## 9. SINT

La venta SINT es la venta neta de devoluciones, servida con stock de tienda física para un pedido online. Excluye los IPOD. En las medidas aparece en dos formas:

- **Numero de Subpedidos SINT** y **Ventas: Unidades Sint**: subpedidos o unidades con el tipo SINT.
- **% SINT (uds)**: `DIVIDE(Ventas: Unidades Sint, Ventas: Unidades)`.
- **% SINT (uds) A1**, **% SINT (uds) YOY p.p.** y versiones Acum 1S: mismo patrón que la rotura.

### SINT+

SINT+ es un modelo logístico de picking transfer de tienda a almacén. El almacén hace llegar el pedido final al usuario.

Diferencia con SINT:

- **SINT**: la tienda física prepara y expide el pedido final al cliente.
- **SINT+**: la tienda envía las unidades al almacén mediante picking transfer, y el almacén completa y expide el pedido al cliente.

_Fuentes verificadas:_ `ecommercedoc-457-omnichannel-otros-enlaces-indice.md`, `ecommercedoc-451-omnichannel-proc-ops-indice.md`, `ecommercedoc-82-fulfillment-ecommerce.md`

**Pendiente:** confirmar qué filtro aplica el cuerpo truncado de `Numero de Subpedidos SINT`, si `Ventas: Unidades Sint` es neta de devoluciones y si el modelo excluye realmente los IPOD.

## 10. Ventas Click y Facturada

"Click" es la venta online. Las medidas de `Ventas\Click` usan `PEDIDOS_DEVOS`:

- **Ventas: Importe €**: `SUM(PEDIDOS_DEVOS[IMPORTE_EUROS])`.
- **Ventas: Importe € sin impuesto**: `SUM(PEDIDOS_DEVOS[IMPORTE_EUROS_SIMP])`.
- **Ventas: Unidades**: `SUM(PEDIDOS_DEVOS[UNIDADES])`.

Cada una tiene versiones Acum 1S, Acum 4S, mmdd com A1 y YOY.

La venta ecommerce incluye los pedidos formalizados con o sin facturación, excluye cancelados y reposición, e incluye los IPOD. En este dataset, los IPOD se excluyen siempre.

"Facturada" es la venta facturada. La carpeta `Ventas\Facturada-Prescriptora` no aparece en la exportación, así que sus medidas no están documentadas aquí.

## 11. Márgenes y costes

**Aviso:** casi todas las medidas de esta carpeta están comentadas en el modelo y no calculan nada. Verificar antes de usarlas.

| Medida | Definición |
|---|---|
| Ingreso Transporte € | `SUM(PEDIDOS_DEVOS[INGRESO_TRANSPORTE])`. Activa. |
| Coste Compra € | `SUM(PEDIDOS_DEVOS[PRECIO_PFR_PFRE_COBERTURA_NACIONALIZACION])` |
| Margen Bruto € | `SUM(PEDIDOS_DEVOS[IMPORTE_MARGEN_BRUTO])` |
| Margen Bruto % | `DIVIDE(Margen Bruto €, Ventas: Importe € sin impuesto)` |
| Coste Call Centre € | `SUM(PEDIDOS_DEVOS[COSTE_CALL_CENTRE])` |
| Coste Logística € | `SUM(PEDIDOS_DEVOS[COSTE_LOGISTICA])` |
| Coste Tarjetas € | `SUM(PEDIDOS_DEVOS[COSTE_TARJETAS])` |
| Coste Transporte € | `SUM(PEDIDOS_DEVOS[GASTO_TRANSPORTE])` |
| Costes Operativos € | Logística + Call Centre + Tarjetas + Transporte - Ingreso Transporte |
| Margen Operativo € | Margen Bruto € - Costes Operativos € |
| Margen Operativo % | `DIVIDE(Margen Operativo €, Ventas: Importe € sin impuesto)` |


## 12. Tráfico

La tabla `TRAFICO` tiene visitas (`NUM_VISITAS`) por fecha, país y dispositivo. Definiciones corporativas (Glomen):

- **Visita**: sesión que termina tras 60 minutos sin actividad.
- **Tasa de conversión**: pedidos ecommerce / visitas.

La carpeta `Trafico` (tráfico, conversión, variación de tráfico y € generado por visita) no aparece en la exportación, así que sus fórmulas no se documentan aquí.

## 13. Artículos: jerarquía, tipos y dobles referencias

Fuente: `DATAWAREHOUSE_PULL.PB_ECOMMERCE.V_DIM_ARTICULO_TALLA_COLOR` (vista de origen de `ARTICULO_MCC`). Cifras de la consulta del 2026-12-07 sobre 317.637 filas.

### Clasificación de producto

| Columna | Valores distintos | Uso |
|---|---|---|
| PRODUCT | 2 | Nivel superior (p. ej. ROPA, CALZADO) |
| PRODUCT_LINE | 12 | Línea de producto (p. ej. CIRCULAR, DENIM, PULL & BEAR, COMPLEMENTOS) |
| SECTION | 3 | Sección |
| FAMILY | 64 | Familia |
| SUBFAMILY | 140 | Subfamilia |
| MCC | 41.751 | MoCaCo: modelo, calidad y color (glosario corporativo Glomen). |
| PURCHASE_GROUP | | Grupo de compra |

Notas verificadas:
- `PRODUCT_LINE = 'PULL & BEAR'` aparece con `PRODUCT = 'CALZADO'`. El resto de líneas de la muestra está en `ROPA`.
- Ninguna `FAMILY` ni `SUBFAMILY` contiene "MOCA" ni "DOBLE".
- Según Glomen, MOCA es Modelo + Calidad, no un tipo de producto.

### Identificadores de articulos

- **SKU**:
El campo SKU está formado por:
- Producto[1]
- Modelo[4]
- Calidad[3]
- Color[3]
- Talla[2]
- Guión[-]
- Campaña[4]
Ejemplo:
SKU = 0768853042705-V2024
Producto=0
Modelo=7688
Calidad=530
Color=427
Talla=05
Campaña= V2024

- **PARTNUMBER**:
Igual que el campo SKU pero sin la información de talla.

- **MCC**:
Solo modelo, calidad, color. Sin información de producto, talla y campaña

### Dobles referencias

Un producto físicamente idéntico necesita varios códigos internos (MOCAs distintos) por razones operativas. Se crea un artículo hijo con referencia propia, vinculado a un padre. Comercial y físicamente es el mismo producto, pero internamente son artículos diferentes. Todos comparten el mismo artículo padre.

Motivos por los que se crean:

| Motivo | Ejemplo |
|---|---|
| Mismo artículo | Recompra del mismo producto, cambio de proveedor |
| Exclusivo | Mismo producto reservado para mercados específicos (se bloquea el padre en el resto) |
| Reoperación | Artículo que necesita reprocesado (p. ej. etiquetado específico para un mercado) |
| Exclusivo BABY/China | Etiquetado específico para Niño en mercado chino |
| Prioritario mercados | Envío prioritario a ciertos mercados por decisión comercial |

La información de esta agrupación se encuentra en la siguiente tabla:
UNIFIED_DATA.MASTER.V_DIM_MOCACO_DOUBLE_RFC

Hay diferentes criterios para agrupar estos artículos, que podemos ver en esta tabla: UNIFIED_DATA.MASTER.V_DIM_DOUBLE_RFC_VISIBILITY

1) Comercial: ID_DOUBLE_RFC_VISIBILITY = 1
2) Distribución: ID_DOUBLE_RFC_VISIBILITY = 2
3) .COM: ID_DOUBLE_RFC_VISIBILITY = 3

Todos los SKU deberían apuntar a un PARENT_SKU. Si no hay varios ID para ese artículo SKU=PARENT_SKU. Los casos que aparecen en blanco el PARENT_SKU es debido a errores en la tabla UNIFIED_DATA.MASTER.V_DIM_MOCACO_DOUBLE_RFC

- `PARENT_SKU` tiene valor en 317.069 de 317.637 filas. Casi todos los SKU apuntan a un SKU padre.

### Dos visibilidades

- `PARENT_SKU` es el padre comercial (visibilidad 1). Sirve para análisis de ventas, rankings y profundidad.
- `PARENT_DISTRIBUCION_SKU` es el padre logístico (visibilidad 2). Sirve para stock, reparto y almacén.

Dos artículos pueden ser dobles referencias a nivel comercial pero no a nivel distribución, o al revés. Por eso hay 317.069 filas con padre comercial y 266.176 valores distintos de padre logístico.

### Impacto en el modelo

Sin consolidar por padre, un producto con 3 referencias hijas aparece como 3 artículos con ventas divididas. Para la venta real del producto, agrupar por `PARENT_MODEL + PARENT_QUALITY + PARENT_COLOR`. La relación se define por campaña, así que puede cambiar entre V2026 e I2026.

**Pendiente:** confirmar si alguna medida DAX usa los campos `PARENT_*` (podrían estar en las líneas 398-771 ausentes de la exportación) y definir los tipos de artículo de negocio. Raquel Gomez explicará el caso concreto de petite y tall.

### Analisis productos

Hay diferentes tipos de productos que podemos analizar a partir de este dataset:

**STWD**:
Consideramos artículos STWD los que cumplen alguna de estas dos condiciones:
- select distinct a.id_article, desc_label_collection from UNIFIED_DATA.MASTER.V_FACT_ARTICLE_LABEL_ALARM a
left join UNIFIED_DATA.MASTER.V_DIM_LABEL l
on a.id_label = l.id_label
where id_label_type = 79
and desc_label_collection = 'STWD'
-select id_article, desc_special_labelling,*
from UNIFIED_DATA.MASTER.V_DIM_ARTICLE_ATTRIBUTES
where desc_special_labelling = 'STWD'

**Mix&Match**:
Consideramos pedidos Mix%Match a los que cumplen los sigueintes criterios:
- Sus artículos tienen la promocion Crea tu pack asignada
  select distinct to_number(order_id) as order_id, country_id FROM DATAWAREHOUSE_PULL.DMECOMMERCE_COMERCIAL_VIEWS.V_PROMOTIONS_ORDERS
WHERE UPPER(PROMOTION_NAME) LIKE '%TU PACK%'
- Además el importe de de descuento tiene que ser 5 o 10 en todos los países, menos en EEUU que es 5,10 o 15.
  
**Licencias**:
Consideramos artículos de licencia cuando se cumple las siguiente condición:
select id_article, id_licence,*
FROM UNIFIED_DATA.MASTER.V_DIM_ARTICLE_ATTRIBUTES
where id_licence <> -1

**Exclusivos Online**:
Consideramos artículos exclusivos online los que cumplen la siguiente condición:
(COD_QUALITY >= 400 AND COD_QUALITY < 500) or COD_QUALITY >= 900 

**Petite / Tall**:
Algunos artículos tipo pantalón tienen la opción de elegir entre largo Standard, Petite o Tall. Esta información se obtiene de ID_SPECIAL_LENGTH DE UNIFIED_DATA.MASTER.V_DIM_ARTICLE_ATTRIBUTES.
- Según el criterio de doble referencia comercial, la versión del artículo Standard, Petite o Tall, se considera el mismo artículo. Es decir, el padre sería el artículo Standard y los hijos Petite y Tall. Esto debería ser así pero no siempre se cumple, en las tablas te puedes encontrar artículos padre como tall por ejemplo.
- Según el criterio doble referencia distribución estos artículos son artículos distintos (se tienen que contar de manera independiente para stock por ejemplo) por tanto los artículos padre e hijo siempre tendrán el mismo special length.
Este es el motivo por el que incluimos en este dataset los datos de los padres con criterio distribución, necesitamos poder mostrar los datos agrupados a dobles referencias pero diferenciando entre petite/tall/standard.

## 14. Relaciones entre tablas

El diagrama y las relaciones leídas de la vista del modelo están en [diagrama-modelo.md](diagrama-modelo.md). Son lecturas de captura, no verificadas con TMDL.

Relaciones principales:

- `PEDIDOS_DEVOS` y `VENTA_GLOBAL` se unen con `V_DIM_TIEMPO` por `ID_FECHA`.
- `PEDIDOS_DEVOS` se une con `ARTICULO_MCC`, `TIPO ENVIO`, `TIPO_PAGO` y `TEMPORADA`.
- `TRAFICO` se une con `PAIS` y `DISPOSITIVO`.
- `LOCALIZACION` se une con `PAIS`.

La vista `PB_ECOMMERCE.V_FACT_VENTAS_SIN_COSTES` no tiene columna de país ni de canal. El país se obtiene uniendo `ID_LOCALIZACION` con `V_DIM_LOCALIZACION`.

## 15. Limitaciones y pendientes

- Las líneas 398 a 771 de la exportación no aparecen, así que muchas medidas están incompletas.
- Varias expresiones están truncadas (`/* Lines ... omitted */`). Cada medida lo indica.
- Las carpetas `Ventas\Facturada-Prescriptora` y `Trafico` no aparecen en la exportación.
- Las columnas completas de cada tabla y sus relaciones no están documentadas.
- Excepcion Filtro no tiene significado de negocio confirmado. SINT tiene definición corporativa (sección 9), pero no el filtro de sus medidas.
- La medida `Numero de MCC-Camp con venta 1S` tiene cuerpo truncado.

## 16. Glosario alfabético

- **A1**: año anterior. [Sección 5](#5-convenciones-de-nombre).
- **Acum 1S / Acum 4S**: acumulados de 7 y 28 días. [Sección 5](#5-convenciones-de-nombre).
- **Acum FY Actual**: acumulado del año fiscal. Citado en la ficha del agente.
- **ARTICULO_MCC**: tabla de artículos. [Sección 13](#13-artículos-jerarquía-tipos-y-dobles-referencias).
- **Cesta Media**: importe medio por pedido. [Sección 6](#6-pedidos-subpedidos-y-unidades).
- **Dobles referencias**: artículos con distinto código interno que comparten padre. [Sección 13](#13-artículos-jerarquía-tipos-y-dobles-referencias).
- **Drop point**: tipo de envío. [Sección 8](#8-envíos-y-free-shipping).
- **Excepcion Filtro**: medidas con filtro especial. [Sección 5](#5-convenciones-de-nombre).
- **Free shipping**: envío gratuito. [Sección 8](#8-envíos-y-free-shipping).
- **FECHA_MISMO_DIA_COMERCIAL**: fecha del mismo día comercial del año anterior. [Sección 4](#4-calendario-y-fechas).
- **ID_FECHA**: clave de fecha. [Sección 4](#4-calendario-y-fechas).
- **MCC**: MoCaCo, modelo, calidad y color. [Sección 13](#13-artículos-jerarquía-tipos-y-dobles-referencias).
- **mmdd com A1**: mismo día comercial del año anterior. [Sección 5](#5-convenciones-de-nombre).
- **Numero de Pedidos**: pedidos distintos de venta. [Sección 6](#6-pedidos-subpedidos-y-unidades).
- **Numero de Subpedidos**: cuenta de filas de pedidos. [Sección 6](#6-pedidos-subpedidos-y-unidades).
- **p.p.**: puntos porcentuales. [Sección 5](#5-convenciones-de-nombre).
- **PEDIDOS_DEVOS**: tabla principal de ventas. [Sección 3](#3-tablas-y-su-papel).
- **Rotura %**: fragmentación de pedidos (subpedidos por pedido). [Sección 7](#7-rotura).
- **SINT**: venta online servida con stock de tienda física. [Sección 9](#9-sint).
- **TIPO ENVIO**: tabla de tipos de envío. [Sección 8](#8-envíos-y-free-shipping).
- **USERELATIONSHIP**: función DAX que activa una relación inactiva. [Sección 4](#4-calendario-y-fechas).
- **V_DIM_TIEMPO**: calendario. [Sección 4](#4-calendario-y-fechas).
- **VENTA_GLOBAL**: tabla de venta agregada. [Sección 3](#3-tablas-y-su-papel).
- **YOY**: variación interanual. [Sección 5](#5-convenciones-de-nombre).
- **WOW**: variación semanal. [Sección 5](#5-convenciones-de-nombre).

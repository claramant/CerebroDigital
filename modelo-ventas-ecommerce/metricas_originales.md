# Métricas originales del modelo semántico

## PB ECOM - DS008 - Ventas Ecommerce

Este libro recoge las medidas originales del modelo semántico **PB ECOM - DS008 - Ventas Ecommerce** (workspace PB_Data). Son las medidas definidas en el propio modelo, no las creadas en los informes. Para las medidas de los informes, ver [metricas-extendidas.md](metricas-extendidas.md).

Fuente: MedidasVentasEcommerce.txt (exportación del 2026-11-30). Las líneas 398 a 771 se omiten en el export, así que algunas medidas aparecen truncadas. Se indica en cada una.

---

## Índice

1. [Cómo leer este documento](#1-cómo-leer-este-documento)
2. [Ventas Click: importes](#2-ventas-click-importes)
3. [Ventas Click: unidades](#3-ventas-click-unidades)
4. [Pedidos: base](#4-pedidos-base)
5. [Rotura](#5-rotura)
6. [Free shipping](#6-free-shipping)
7. [Tipo de envío](#7-tipo-de-envío)
8. [SINT](#8-sint)
9. [Márgenes y costes](#9-márgenes-y-costes)
10. [Limitaciones de la exportación](#10-limitaciones-de-la-exportación)

---

## 1. Cómo leer este documento

Cada tabla muestra la medida, su carpeta en el modelo y su definición DAX resumida.

- **Acum 1S**: suma del periodo de los últimos 7 días (MAX-7 a MAX).
- **Acum 4S**: igual, con los últimos 28 días (MAX-28 a MAX).
- **mmdd com A1**: versión del año anterior sobre `FECHA_MISMO_DIA_COMERCIAL`, con `USERELATIONSHIP`.
- **YOY**: variación interanual, calculada como `DIVIDE(actual, A1) - 1`. Devuelve vacío si no hay dato.
- **p.p.**: puntos porcentuales (diferencia entre dos porcentajes).

Las medidas de la carpeta de márgenes y costes están **comentadas** en el modelo. No calculan nada hasta que se descomenten.

---

## 2. Ventas Click: importes

Tabla de origen: `PEDIDOS_DEVOS`.

| Medida | Carpeta | Definición |
|---|---|---|
| Ventas: Importe € | Ventas\Click\Importes\Base | `SUM(PEDIDOS_DEVOS[IMPORTE_EUROS])` |
| Ventas: Importe € sin impuesto | Ventas\Click\Importes\Base | `SUM(PEDIDOS_DEVOS[IMPORTE_EUROS_SIMP])` |
| Ventas: Importe € Acum 1S | Ventas\Click\Importes\Base | Importe con filtro `ID_FECHA` entre MAX-7 y MAX (ver [glosario](glosario.md)) |
| Ventas: Importe € Acum 4S | Ventas\Click\Importes\Base | Igual que Acum 1S con MAX-28 |
| Ventas: Importe € mmdd com A1 | Ventas\Click\Importes\A1 | Importe con `USERELATIONSHIP` sobre `FECHA_MISMO_DIA_COMERCIAL`. Cuerpo parcialmente omitido |
| Ventas: Importe € sin impuesto mmdd com A1 | Ventas\Click\Importes\A1 | Igual que la anterior, sobre importe sin impuesto. Cuerpo parcialmente omitido |
| Ventas: Importe € Acum 1S mmdd com A1 | Ventas\Click\Importes\A1 | Acum 1S con `USERELATIONSHIP`. Cuerpo parcialmente omitido |
| Ventas: Importe € Acum 4S mmdd com A1 | Ventas\Click\Importes\A1 | Acum 4S con `USERELATIONSHIP`. Cuerpo parcialmente omitido |
| Ventas: YOY Importe € mmdd com A1 | Ventas\Click\Importes\YOY | `DIVIDE(Ventas: Importe €, Ventas: Importe € mmdd com A1) - 1`, en blanco si no hay dato |
| % YOY Importe € Acum 1S mmdd com A1 | Ventas\Click\Importes\YOY | `DIVIDE(Acum 1S, Acum 1S mmdd com A1) - 1`, en blanco si no hay dato |
| % YOY Importe € Acum 4S mmdd com A1 | Ventas\Click\Importes\YOY | `DIVIDE(Acum 4S, Acum 4S mmdd com A1) - 1`, en blanco si no hay dato |
| % YOY Importe € sin impuesto mmdd com A1 | Ventas\Click\Importes\YOY | `DIVIDE(sin impuesto, sin impuesto mmdd com A1) - 1` |

---

## 3. Ventas Click: unidades

| Medida | Carpeta | Definición |
|---|---|---|
| Ventas: Unidades | Ventas\Click\Unidades\Base | `SUM(PEDIDOS_DEVOS[UNIDADES])` |
| Ventas: Unidades Acum 1S | Ventas\Click\Unidades\Base | Unidades con filtro MAX-7. Cuerpo parcialmente omitido |
| Ventas: Unidades Acum 4S | Ventas\Click\Unidades\Base | Unidades con filtro MAX-28. Cuerpo parcialmente omitido |
| Ventas: Unidades mmdd com A1 | Ventas\Click\Unidades\A1 | Unidades con `USERELATIONSHIP`. Cuerpo parcialmente omitido |
| Ventas: Unidades Acum 1S mmdd com A1 | Ventas\Click\Unidades\A1 | Cuerpo parcialmente omitido |
| Ventas: Unidades Acum 4S mmdd com A1 | Ventas\Click\Unidades\A1 | Cuerpo parcialmente omitido |
| Ventas: YOY Unidades mmdd com A1 | Ventas\Click\Unidades\YOY | `DIVIDE(Ventas: Unidades, Ventas: Unidades mmdd com A1) - 1` |
| Ventas: YOY Unidades Acum 1S mmdd com A1 | Ventas\Click\Unidades\YOY | `DIVIDE(Acum 1S, Acum 1S mmdd com A1) - 1` |
| Ventas: YOY Unidades Acum 4S mmdd com A1 | Ventas\Click\Unidades\YOY | `DIVIDE(Acum 4S, Acum 4S mmdd com A1) - 1` |
| Ventas: Unidades Sint | Ventas\Click\Unidades\Sint | Cuerpo vacío en el export |
| Ventas: Unidades Sint mmdd com A1 | Ventas\Click\Unidades\Sint | `USERELATIONSHIP`. Cuerpo parcialmente omitido |
| Ventas: YOY Unidades Sint mmdd com A1 | Ventas\Click\Unidades\Sint | `DIVIDE(Unidades Sint, Unidades Sint mmdd com A1) - 1` |

Nota: `Ventas: YOY Unidades Acum 1S mmdd com A1` usa la medida sin `#Medidas` en el denominador. No cambia el resultado, pero conviene homogeneizarlo.

---

## 4. Pedidos: base

| Medida | Carpeta | Definición |
|---|---|---|
| Numero de Pedidos | Pedidos\Base | `CALCULATE(DISTINCTCOUNT(PEDIDOS_DEVOS[ID_PEDIDO]), TIPO_MOVIMIENTO[DESCRIPCION] = "VENTA")` |
| Numero de Pedidos A1 | Pedidos\Base | Igual con `USERELATIONSHIP` sobre `FECHA_MISMO_DIA_COMERCIAL`. Cuerpo parcialmente omitido |
| Numero de Subpedidos | Pedidos\Base | `COUNTROWS(...)`. Cuerpo truncado en el export |
| Numero de Subpedidos mmdd com A1 | Pedidos\Base | Con `USERELATIONSHIP`. Cuerpo parcialmente omitido |
| Numero de Subpedidos Excepcion Filtro | Pedidos\Base | Cuenta subpedidos de `DISTINCT(PEDIDOS_DEVOS[ID_PEDIDO])` con `CALCULATETABLE`. Cuerpo truncado. El significado del filtro no está confirmado |
| Numero de MCC-Camp con venta 1S | Pedidos\Base | Cuenta productos con venta mediante `FILTER` y `SUMX`. Cuerpo truncado |
| Cesta Media | Pedidos\Base | `DIVIDE(Ventas: Importe €, Numero de Pedidos)` |
| Unidades medias por Pedido | Pedidos\Base | `DIVIDE(Ventas: Unidades, Numero de Pedidos)` |
| Unidades medias por Subpedido | Pedidos\Base | `DIVIDE(Ventas: Unidades, Numero de Subpedidos)` |

---

## 5. Rotura

| Medida | Carpeta | Definición |
|---|---|---|
| Rotura % | Pedidos\Rotura | `DIVIDE(Numero de Subpedidos, Numero de Pedidos) - 1` |
| Rotura % A1 | Pedidos\Rotura | Igual con `USERELATIONSHIP`. Cuerpo parcialmente omitido |
| Rotura % YOY p.p. | Pedidos\Rotura | `[Rotura %] - [Rotura % A1]` |
| Rotura % Acum 1S | Pedidos\Rotura | Filtro MAX-7. Cuerpo parcialmente omitido |
| Rotura % Excepcion Filtro | Pedidos\Rotura | `DIVIDE(Numero Subpedidos Excepcion Filtro, Numero de Pedidos) - 1` |

---

## 6. Free shipping

| Medida | Carpeta | Definición |
|---|---|---|
| Numero de Pedidos con FreeShiping | Pedidos\FreeShiping | `COUNTROWS(...)`. Cuerpo truncado |
| Numero de Pedidos con FreeShiping mmdd com A1 | Pedidos\FreeShiping | Con `USERELATIONSHIP`. Cuerpo parcialmente omitido |
| Porcentaje de Pedidos con Freeshiping % | Pedidos\FreeShiping | `DIVIDE(Numero de Pedidos con FreeShiping, Numero de Pedidos)` |
| Porcentaje de Pedidos con Freeshiping % mmdd com A1 | Pedidos\FreeShiping | `DIVIDE(FreeShiping A1, Numero de Pedidos A1)` |
| YOY Numero de Pedidos con FreeShiping mmdd com A1 | Pedidos\FreeShiping | `DIVIDE(FreeShiping - FreeShiping A1, FreeShiping A1)`, en blanco si no hay dato |

---

## 7. Tipo de envío

Patrón común a Drop Point, Express, Otros, SameDay, Standard y Tienda.

| Medida | Definición |
|---|---|
| Numero de Pedidos <tipo> | `CALCULATE(..., 'TIPO ENVIO'[TIPO_ENVIO_PEDIDO] IN { "<tipo>" })`. Cuerpo parcialmente omitido |
| Numero de Pedidos <tipo> A1 | Igual con `USERELATIONSHIP` |
| Numero de Pedidos <tipo> S1 | No aparece en el export |
| % Pedidos <tipo> | `DIVIDE(Numero de Pedidos <tipo>, Numero de Pedidos)` |
| % Pedidos <tipo> A1 | `DIVIDE(Numero de Pedidos <tipo> A1, Numero de Pedidos A1)` |
| % Pedidos <tipo> Acum 1S | Filtro MAX-7. Cuerpo parcialmente omitido |

Nota: en Drop Point, el valor en la tabla TIPO ENVIO es "Drop point" (con minúscula). El resto de valores usan mayúscula inicial.

---

## 8. SINT

| Medida | Carpeta | Definición |
|---|---|---|
| Numero de Subpedidos SINT | Pedidos\Sint | `CALCULATE(...)`. Cuerpo truncado |
| Porcentaje de Subpedidos SINT % | Pedidos\Sint | `DIVIDE(Numero de Subpedidos SINT, Numero de Subpedidos)` |
| % SINT (uds) | Pedidos\Sint | `DIVIDE(Ventas: Unidades Sint, Ventas: Unidades)` |
| % SINT (uds) A1 | Pedidos\Sint | `DIVIDE(Ventas: Unidades Sint mmdd com A1, Ventas: Unidades mmdd com A1)`. Cuerpo parcialmente omitido |
| % SINT (uds) YOY p.p. | Pedidos\Sint | `[% SINT (uds)] - [% SINT (uds) A1]` |
| % SINT (uds) Acum 1S | Pedidos\Sint | Filtro MAX-7. Cuerpo parcialmente omitido |
| % SINT (uds) A1 Acum 1S | Pedidos\Sint | Cuerpo parcialmente omitido |
| % SINT (uds) YOY p.p. Acum 1S | Pedidos\Sint | `[% SINT (uds) Acum 1S] - [% SINT (uds) A1 Acum 1S]` |

---

## 9. Márgenes y costes

Aviso: casi todas las expresiones de esta carpeta están comentadas (`/* ... */`). Verificar en el modelo antes de usarlas en un informe.

| Medida | Estado | Definición (comentada salvo indicación) |
|---|---|---|
| Ingreso Transporte € | Activa | `SUM(PEDIDOS_DEVOS[INGRESO_TRANSPORTE])` |
| Coste Compra € | Comentada | `SUM(PEDIDOS_DEVOS[PRECIO_PFR_PFRE_COBERTURA_NACIONALIZACION])` |
| Margen Bruto € | Comentada | `SUM(PEDIDOS_DEVOS[IMPORTE_MARGEN_BRUTO])` |
| Margen Bruto % | Comentada | `DIVIDE(Margen Bruto €, Ventas: Importe € sin impuesto)` |
| Coste Call Centre € | Comentada | `SUM(PEDIDOS_DEVOS[COSTE_CALL_CENTRE])` |
| Coste Logística € | Comentada | `SUM(PEDIDOS_DEVOS[COSTE_LOGISTICA])` |
| Coste Tarjetas € | Comentada | `SUM(PEDIDOS_DEVOS[COSTE_TARJETAS])` |
| Coste Transporte € | Comentada | `SUM(PEDIDOS_DEVOS[GASTO_TRANSPORTE])` |
| Costes Operativos € | Comentada | Logística + Call Centre + Tarjetas + Transporte - Ingreso Transporte |
| Margen Operativo € | Comentada | `Margen Bruto € - Costes Operativos €` |
| Margen Operativo % | Comentada | `DIVIDE(Margen Operativo €, Ventas: Importe € sin impuesto)` |

---

## 10. Limitaciones de la exportación

- Las líneas 398 a 771 se omiten en el export, así que muchas medidas no aparecen completas.
- Algunas expresiones aparecen truncadas (`/* Lines ... omitted */`). Se indica en cada medida.
- Las carpetas Ventas\Facturada-Prescriptora y Trafico no aparecen en el export.
- Las relaciones entre tablas y las columnas no están documentadas aún.

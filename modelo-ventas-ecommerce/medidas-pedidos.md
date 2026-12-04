# Medidas de pedidos, envíos, rotura y SINT

## Pedidos base

| Medida | Carpeta | Definición |
|---|---|---|
| Numero de Pedidos | Pedidos\Base | `CALCULATE(DISTINCTCOUNT(PEDIDOS_DEVOS[ID_PEDIDO]), TIPO_MOVIMIENTO[DESCRIPCION] = "VENTA")` |
| Numero de Pedidos A1 | Pedidos\Base | Igual con `USERELATIONSHIP` sobre `FECHA_MISMO_DIA_COMERCIAL`. Cuerpo parcialmente omitido |
| Numero de Subpedidos | Pedidos\Base | `COUNTROWS(...)`. Cuerpo truncado en el export |
| Numero de Subpedidos mmdd com A1 | Pedidos\Base | Con `USERELATIONSHIP`. Cuerpo parcialmente omitido |
| Numero de Subpedidos Excepcion Filtro | Pedidos\Base | Cuenta subpedidos de `DISTINCT(PEDIDOS_DEVOS[ID_PEDIDO])` con `CALCULATETABLE`. Cuerpo truncado |
| Numero de MCC-Camp con venta 1S | Pedidos\Base | Cuenta productos con venta mediante `FILTER` y `SUMX`. Cuerpo truncado |
| Cesta Media | Pedidos\Base | `DIVIDE(Ventas: Importe €, Numero de Pedidos)` |
| Unidades medias por Pedido | Pedidos\Base | `DIVIDE(Ventas: Unidades, Numero de Pedidos)` |
| Unidades medias por Subpedido | Pedidos\Base | `DIVIDE(Ventas: Unidades, Numero de Subpedidos)` |

## Rotura

| Medida | Carpeta | Definición |
|---|---|---|
| Rotura % | Pedidos\Rotura | `DIVIDE(Numero de Subpedidos, Numero de Pedidos) - 1` |
| Rotura % A1 | Pedidos\Rotura | Igual con `USERELATIONSHIP`. Cuerpo parcialmente omitido |
| Rotura % YOY p.p. | Pedidos\Rotura | `[Rotura %] - [Rotura % A1]` |
| Rotura % Acum 1S | Pedidos\Rotura | Filtro MAX-7. Cuerpo parcialmente omitido |
| Rotura % Excepcion Filtro | Pedidos\Rotura | `DIVIDE(Numero Subpedidos Excepcion Filtro, Numero de Pedidos) - 1` |

## Free shipping

| Medida | Carpeta | Definición |
|---|---|---|
| Numero de Pedidos con FreeShiping | Pedidos\FreeShiping | `COUNTROWS(...)`. Cuerpo truncado |
| Numero de Pedidos con FreeShiping mmdd com A1 | Pedidos\FreeShiping | Con `USERELATIONSHIP`. Cuerpo parcialmente omitido |
| Porcentaje de Pedidos con Freeshiping % | Pedidos\FreeShiping | `DIVIDE(Numero de Pedidos con FreeShiping, Numero de Pedidos)` |
| Porcentaje de Pedidos con Freeshiping % mmdd com A1 | Pedidos\FreeShiping | `DIVIDE(FreeShiping A1, Numero de Pedidos A1)` |
| YOY Numero de Pedidos con FreeShiping mmdd com A1 | Pedidos\FreeShiping | `DIVIDE(FreeShiping - FreeShiping A1, FreeShiping A1)`, en blanco si no hay dato |

## Tipo de envío

Patrón común a Drop Point, Express, Otros, SameDay, Standard y Tienda:

| Medida | Definición |
|---|---|
| Numero de Pedidos <tipo> | `CALCULATE(..., 'TIPO ENVIO'[TIPO_ENVIO_PEDIDO] IN { "<tipo>" })`. Cuerpo parcialmente omitido |
| Numero de Pedidos <tipo> A1 | Igual con `USERELATIONSHIP` |
| Numero de Pedidos <tipo> S1 | No aparece en el export |
| % Pedidos <tipo> | `DIVIDE(Numero de Pedidos <tipo>, Numero de Pedidos)` |
| % Pedidos <tipo> A1 | `DIVIDE(Numero de Pedidos <tipo> A1, Numero de Pedidos A1)` |
| % Pedidos <tipo> Acum 1S | Filtro MAX-7. Cuerpo parcialmente omitido |

Nota: en Drop Point, el valor en la tabla TIPO ENVIO es "Drop point" (con minúscula). El resto de valores usan mayúscula inicial.

## SINT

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

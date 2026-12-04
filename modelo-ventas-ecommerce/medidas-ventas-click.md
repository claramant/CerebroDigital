# Medidas de ventas (Click)

| Medida | Carpeta | Definición |
|---|---|---|
| Ventas: Importe € | Ventas\Click\Importes\Base | `SUM(PEDIDOS_DEVOS[IMPORTE_EUROS])` |
| Ventas: Importe € sin impuesto | Ventas\Click\Importes\Base | `SUM(PEDIDOS_DEVOS[IMPORTE_EUROS_SIMP])` |
| Ventas: Importe € Acum 1S | Ventas\Click\Importes\Base | Importe con filtro `ID_FECHA` entre MAX-7 y MAX (ver [convenciones](convenciones.md)) |
| Ventas: Importe € Acum 4S | Ventas\Click\Importes\Base | Igual que Acum 1S con MAX-28 |
| Ventas: Importe € mmdd com A1 | Ventas\Click\Importes\A1 | Importe con `USERELATIONSHIP` sobre `FECHA_MISMO_DIA_COMERCIAL`. Cuerpo parcialmente omitido |
| Ventas: Importe € sin impuesto mmdd com A1 | Ventas\Click\Importes\A1 | Igual que la anterior, sobre importe sin impuesto. Cuerpo parcialmente omitido |
| Ventas: Importe € Acum 1S mmdd com A1 | Ventas\Click\Importes\A1 | Acum 1S con `USERELATIONSHIP`. Cuerpo parcialmente omitido |
| Ventas: Importe € Acum 4S mmdd com A1 | Ventas\Click\Importes\A1 | Acum 4S con `USERELATIONSHIP`. Cuerpo parcialmente omitido |
| Ventas: YOY Importe € mmdd com A1 | Ventas\Click\Importes\YOY | `DIVIDE(Ventas: Importe €, Ventas: Importe € mmdd com A1) - 1`, en blanco si no hay dato |
| % YOY Importe € Acum 1S mmdd com A1 | Ventas\Click\Importes\YOY | `DIVIDE(Acum 1S, Acum 1S mmdd com A1) - 1`, en blanco si no hay dato |
| % YOY Importe € Acum 4S mmdd com A1 | Ventas\Click\Importes\YOY | `DIVIDE(Acum 4S, Acum 4S mmdd com A1) - 1`, en blanco si no hay dato |
| % YOY Importe € sin impuesto mmdd com A1 | Ventas\Click\Importes\YOY | `DIVIDE(sin impuesto, sin impuesto mmdd com A1) - 1` |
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

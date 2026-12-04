# Convenciones de nombre

## A1 y "mmdd com A1"

"mmdd com A1" significa "mismo día comercial del año anterior". Las medidas lo implementan con:

```dax
CALCULATE(..., USERELATIONSHIP(V_DIM_TIEMPO[FECHA_MISMO_DIA_COMERCIAL], PEDIDOS_DEVOS[ID_FECHA]))
```

Es decir, una relación inactiva sobre `FECHA_MISMO_DIA_COMERCIAL`. Confirmado en las expresiones.

## Acumulados

- **Acum 1S**: filtro `ID_FECHA <= MAX(ID_FECHA) && ID_FECHA > MAX(ID_FECHA) - 7`.
- **Acum 4S**: filtro `ID_FECHA <= MAX(ID_FECHA) && ID_FECHA > MAX(ID_FECHA) - 28`.

Pendiente de verificar: si ID_FECHA es una clave correlativa de días, la ventana de Acum 1S son 7 días. Si es una clave tipo AAAAMMDD, la resta no equivale a días naturales.

## Variaciones

- **YOY** (con A1): `DIVIDE(actual, A1) - 1`, con `IF(..., BLANK())` en varias medidas para no mostrar vacíos.
- **YOY p.p.** y **WOW p.p.**: diferencia entre dos ratios (por ejemplo, `[Rotura %] - [Rotura % A1]`). Se expresa en puntos porcentuales.
- **% Pedidos <tipo>**: `DIVIDE(Numero de Pedidos <tipo>, Numero de Pedidos)`.

## Otros

- **(Facturadas)**: versión sobre venta facturada. No está en el export.
- **Excepcion Filtro**: medidas de subpedidos que usan `CALCULATETABLE` sobre `DISTINCT(PEDIDOS_DEVOS[ID_PEDIDO])`. El cuerpo está truncado, por lo que el significado exacto del filtro no está confirmado.
- **S1**: semestre. No hay medidas S1 en el export.
- **Sint / SINT**: subpedidos o unidades con un tipo concreto. Significado de negocio no confirmado.

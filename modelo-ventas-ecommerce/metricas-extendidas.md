# Métricas extendidas de los informes

Documento generado el 2026-12-07 a partir de los archivos `definition/reportExtensions.json` de los informes de Power BI de la carpeta `PBIX Ecommerce`.

## Cómo leer este documento

Las métricas extendidas son medidas creadas dentro de cada informe. No están en el modelo semántico. Sus fórmulas usan medidas y columnas del modelo, por ejemplo `[Ventas: Importe €]`, `[Numero de Pedidos]` o `PEDIDOS_DEVOS[ID_SUBPEDIDO]`.

Cada medida incluye tabla, tipo de dato, formato, carpeta de visualización, fórmula DAX y dependencias. Las dependencias salen del campo `references` del JSON.

Los archivos `report.json` no contienen medidas (solo configuración visual y filtros), así que no se documentan aquí.

## Resumen

| Informe | Medidas |
|---|---|
| 5_Informe Semanal | 20 |
| Business Review Producto-Comercial | 42 |
| Caídas métodos de pago (4) | 134 |
| Devoluciones (1) | 159 |
| Devoluciones_backup | 159 |
| Informe Semanal KPIs Operativos | 52 |
| KPIs Operativos | 120 |
| Online performance overview | 183 |
| Trafico | 4 |
| **Total** | **873** |

## Índice

1. [5_Informe Semanal](#1-5_informe-semanal) (20 medidas)
2. [Business Review Producto-Comercial](#2-business-review-producto-comercial) (42 medidas)
3. [Caídas métodos de pago (4)](#3-caídas-métodos-de-pago-4) (134 medidas)
4. [Devoluciones (1)](#4-devoluciones-1) (159 medidas)
5. [Devoluciones_backup](#5-devoluciones_backup) (159 medidas)
6. [Informe Semanal KPIs Operativos](#6-informe-semanal-kpis-operativos) (52 medidas)
7. [KPIs Operativos](#7-kpis-operativos) (120 medidas)
8. [Online performance overview](#8-online-performance-overview) (183 medidas)
9. [Trafico](#9-trafico) (4 medidas)

## 1. 5_Informe Semanal

Archivo de origen: `5_Informe Semanal.Report/definition/reportExtensions.json`.

Índice de medidas:

- Numero de Pedidos Bruto (tabla #Medidas)
- Numero de Pedidos Bruto A-1 (tabla #Medidas)
- Cesta Media Bruto (tabla #Medidas)
- Cesta Media Bruto A-1 (tabla #Medidas)
- Ventas Brutas (tabla #Medidas)
- Ventas Brutas A-1 (tabla #Medidas)
- PVP (tabla #Medidas)
- Unidades por Pedido (tabla #Medidas)
- Unidades por Pedido A-1 (tabla #Medidas)
- Unidades Bruto (tabla #Medidas)
- Unidades Bruto A-1 (tabla #Medidas)
- PVP A-1 (tabla #Medidas)
- Devoluciones (Uds) (tabla #Medidas)
- Devoluciones (Uds) A-1 (tabla #Medidas)
- Devoluciones A-1 (tabla #Medidas)
- Devoluciones (tabla #Medidas)
- % Devoluciones (tabla #Medidas)
- % Devoluciones A-1 (tabla #Medidas)
- Diferencia Venta Neta vs. A-1 (tabla #Medidas)
- €generado_visita (tabla #Medidas)

### Numero de Pedidos Bruto

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | #,0 |

**Fórmula DAX**

```dax
CALCULATE(
    [Numero de Pedidos],
    FILTER(TIPO_MOVIMIENTO, TIPO_MOVIMIENTO[DESCRIPCION] = "VENTA")
)
```

**Dependencias:**

- #Medidas[Numero de Pedidos]

### Numero de Pedidos Bruto A-1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | #,0 |

**Fórmula DAX**

```dax
CALCULATE(
    [Numero de Pedidos A1],
    FILTER(TIPO_MOVIMIENTO, TIPO_MOVIMIENTO[DESCRIPCION] = "VENTA")
)
```

**Dependencias:**

- #Medidas[Numero de Pedidos A1]

### Cesta Media Bruto

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | #,0.00\ "€";-#,0.00\ "€";#,0.00\ "€" |

**Fórmula DAX**

```dax
DIVIDE(
CALCULATE(
    [Ventas: Importe €],
    FILTER(TIPO_MOVIMIENTO, TIPO_MOVIMIENTO[DESCRIPCION] = "VENTA")
),
[Numero de Pedidos Bruto])
```

**Dependencias:**

- #Medidas[Ventas: Importe €]
- #Medidas[Numero de Pedidos Bruto]

### Cesta Media Bruto A-1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | #,0.00\ "€";-#,0.00\ "€";#,0.00\ "€" |

**Fórmula DAX**

```dax
DIVIDE(
CALCULATE(
    [Ventas: Importe € mmdd com A1],
    FILTER(TIPO_MOVIMIENTO, TIPO_MOVIMIENTO[DESCRIPCION] = "VENTA")
),
[Numero de Pedidos Bruto A-1])
```

**Dependencias:**

- #Medidas[Ventas: Importe € mmdd com A1]
- #Medidas[Numero de Pedidos Bruto A-1]

### Ventas Brutas

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | #,0 |

**Fórmula DAX**

```dax
CALCULATE(
    [Ventas: Importe €],
    FILTER(TIPO_MOVIMIENTO, TIPO_MOVIMIENTO[DESCRIPCION] = "VENTA")
)
```

**Dependencias:**

- #Medidas[Ventas: Importe €]

### Ventas Brutas A-1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | #,0 |

**Fórmula DAX**

```dax
CALCULATE(
    [Ventas: Importe € mmdd com A1],
    FILTER(TIPO_MOVIMIENTO, TIPO_MOVIMIENTO[DESCRIPCION] = "VENTA")
)
```

**Dependencias:**

- #Medidas[Ventas: Importe € mmdd com A1]

### PVP

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.00 |

**Fórmula DAX**

```dax
DIVIDE(
CALCULATE(
    [Cesta Media Bruto],
    FILTER(TIPO_MOVIMIENTO, TIPO_MOVIMIENTO[DESCRIPCION] = "VENTA")
),
[Unidades por Pedido])
```

**Dependencias:**

- #Medidas[Cesta Media Bruto]
- #Medidas[Unidades por Pedido]

### Unidades por Pedido

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | #,0.00 |

**Fórmula DAX**

```dax
CALCULATE(
    [Unidades medias por Pedido],
    FILTER(TIPO_MOVIMIENTO, TIPO_MOVIMIENTO[DESCRIPCION] = "VENTA")
)
```

**Dependencias:**

- #Medidas[Unidades medias por Pedido]

### Unidades por Pedido A-1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | #,0.00 |

**Fórmula DAX**

```dax
DIVIDE(
CALCULATE(
    [Unidades Bruto A-1],
    FILTER(TIPO_MOVIMIENTO, TIPO_MOVIMIENTO[DESCRIPCION] = "VENTA")
),
[Numero de Pedidos Bruto A-1])
```

**Dependencias:**

- #Medidas[Unidades Bruto A-1]
- #Medidas[Numero de Pedidos Bruto A-1]

### Unidades Bruto

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | #,0 |

**Fórmula DAX**

```dax
CALCULATE(
    [Ventas: Unidades],
    FILTER(TIPO_MOVIMIENTO, TIPO_MOVIMIENTO[DESCRIPCION] = "VENTA")
)
```

**Dependencias:**

- #Medidas[Ventas: Unidades]

### Unidades Bruto A-1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | #,0 |

**Fórmula DAX**

```dax
CALCULATE(
    [Ventas: Unidades mmdd com A1],
    FILTER(TIPO_MOVIMIENTO, TIPO_MOVIMIENTO[DESCRIPCION] = "VENTA")
)
```

**Dependencias:**

- #Medidas[Ventas: Unidades mmdd com A1]

### PVP A-1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | #,0.00 |

**Fórmula DAX**

```dax
DIVIDE(
CALCULATE(
    [Cesta Media Bruto A-1],
    FILTER(TIPO_MOVIMIENTO, TIPO_MOVIMIENTO[DESCRIPCION] = "VENTA")
),
[Unidades por Pedido A-1])
```

**Dependencias:**

- #Medidas[Cesta Media Bruto A-1]
- #Medidas[Unidades por Pedido A-1]

### Devoluciones (Uds)

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | #,0 |

**Fórmula DAX**

```dax
CALCULATE(
    [Unidades Bruto]-[Ventas: Unidades]
)
```

**Dependencias:**

- #Medidas[Unidades Bruto]
- #Medidas[Ventas: Unidades]

### Devoluciones (Uds) A-1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | #,0 |

**Fórmula DAX**

```dax
CALCULATE(
    [Unidades Bruto A-1]-[Ventas: Unidades mmdd com A1]
)
```

**Dependencias:**

- #Medidas[Unidades Bruto A-1]
- #Medidas[Ventas: Unidades mmdd com A1]

### Devoluciones A-1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | #,0 |

**Fórmula DAX**

```dax
CALCULATE(
    [Ventas Brutas A-1]-[Ventas: Importe € mmdd com A1]
)
```

**Dependencias:**

- #Medidas[Ventas Brutas A-1]
- #Medidas[Ventas: Importe € mmdd com A1]

### Devoluciones

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | #,0 |

**Fórmula DAX**

```dax
CALCULATE(
    [Ventas Brutas]-[Ventas: Importe €]
)
```

**Dependencias:**

- #Medidas[Ventas Brutas]
- #Medidas[Ventas: Importe €]

### % Devoluciones

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.00\ %;-0.00\ %;0.00\ % |

**Fórmula DAX**

```dax
DIVIDE(
    [Devoluciones]
    ,
    [Ventas Brutas]
)
```

**Dependencias:**

- #Medidas[Devoluciones]
- #Medidas[Ventas Brutas]

### % Devoluciones A-1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.00\ %;-0.00\ %;0.00\ % |

**Fórmula DAX**

```dax
DIVIDE(
    [Devoluciones A-1]
    ,
    [Ventas Brutas A-1]
)
```

**Dependencias:**

- #Medidas[Devoluciones A-1]
- #Medidas[Ventas Brutas A-1]

### Diferencia Venta Neta vs. A-1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | #,0 |

**Fórmula DAX**

```dax
CALCULATE(
    [Ventas: Importe €] - [Ventas: Importe € mmdd com A1]
)
```

**Dependencias:**

- #Medidas[Ventas: Importe €]
- #Medidas[Ventas: Importe € mmdd com A1]

### €generado_visita

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.00 |

**Fórmula DAX**

```dax
DIVIDE([Ventas Brutas],[Trafico])
```

**Dependencias:**

- #Medidas[Ventas Brutas]
- #Medidas[Trafico]

## 2. Business Review Producto-Comercial

Archivo de origen: `Business Review Producto-Comercial.Report/definition/reportExtensions.json`.

Índice de medidas:

- .Cesta media A1 (tabla #Medidas)
- .Variacion cesta media (tabla #Medidas)
- .Cesta media uds A1 (tabla #Medidas)
- .PVP Medio (tabla #Medidas)
- .PVP Medio A1 (tabla #Medidas)
- .Venta bruta € (tabla #Medidas)
- .Venta bruta € A1 (tabla #Medidas)
- .Var % venta bruta € vs A-1 (tabla #Medidas)
- .Devolucion € (tabla #Medidas)
- .Devolucion € A1 (tabla #Medidas)
- .% Devolucion € (tabla #Medidas)
- .% Devolucion € A1 (tabla #Medidas)
- .Var % Devolucion € (tabla #Medidas)
- .€ por visita (tabla #Medidas)
- .€ por viista A1 (tabla #Medidas)
- .€ por visita para Aplicación Android (tabla #Medidas)
- .€ por visita para Aplicación IOS (tabla #Medidas)
- .€ por visita para Desktop (tabla #Medidas)
- .€ por visita para Móvil (tabla #Medidas)
- .Venta bruta Uds (tabla #Medidas)
- .Venta bruta € para Pack (tabla #Medidas)
- .Venta bruta € A1 para Pack (tabla #Medidas)
- .Peso venta bruta € para Pack (tabla #Medidas)
- .Peso venta bruta € para Pack A1 (tabla #Medidas)
- .Venta bruta € para Licencia (tabla #Medidas)
- .Venta bruta € A1 para Licencia (tabla #Medidas)
- .Peso venta bruta € A1 Licencia (tabla #Medidas)
- .Peso venta bruta € Licencia (tabla #Medidas)
- .Venta bruta € para Exclusivo Online (tabla #Medidas)
- .Venta bruta € A1 para Exclusivo Online (tabla #Medidas)
- .Peso venta bruta € para Exclusivo Online (tabla #Medidas)
- .Peso venta bruta € para Exclusivo Online A1 (tabla #Medidas)
- .Venta € S-1 (tabla #Medidas)
- .Var% Venta € vs S-1 (tabla #Medidas)
- .Venta bruta € S-1 (tabla #Medidas)
- .Var % venta bruta € vs S-1 (tabla #Medidas)
- .Venta bruta Uds para Exclusivo Online (tabla #Medidas)
- .Var. Peso EO vs A1 (tabla #Medidas)
- . Venta Neta € Licencia (tabla #Medidas)
- . Venta Neta € Licencia dividido por Ventas: Importe € (tabla #Medidas)
- .Venta Neta € A-1 Licencia (tabla #Medidas)
- .Venta Neta € A-1 Licencia dividido por Ventas: Importe € mmdd com A1 (tabla #Medidas)

### .Cesta media A1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | #,0.00 |

**Fórmula DAX**

```dax
DIVIDE([Ventas: Importe € mmdd com A1], [Numero de Pedidos A1])
```

**Dependencias:**

- #Medidas[Ventas: Importe € mmdd com A1]
- #Medidas[Numero de Pedidos A1]

### .Variacion cesta media

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.00\ %;-0.00\ %;0.00\ % |

**Fórmula DAX**

```dax
[Cesta Media]/[.Cesta media A1]-1
```

**Dependencias:**

- #Medidas[Cesta Media]
- #Medidas[.Cesta media A1]

### .Cesta media uds A1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | #,0.0 |

**Fórmula DAX**

```dax
DIVIDE([Ventas: Unidades mmdd com A1], [Numero de Pedidos A1])
```

**Dependencias:**

- #Medidas[Ventas: Unidades mmdd com A1]
- #Medidas[Numero de Pedidos A1]

### .PVP Medio

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | #,0.00 |

**Fórmula DAX**

```dax
DIVIDE([Ventas: Importe €], [Ventas: Unidades])
```

**Dependencias:**

- #Medidas[Ventas: Importe €]
- #Medidas[Ventas: Unidades]

### .PVP Medio A1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | #,0.00 |

**Fórmula DAX**

```dax
DIVIDE([Ventas: Importe € mmdd com A1], [Ventas: Unidades mmdd com A1])
```

**Dependencias:**

- #Medidas[Ventas: Importe € mmdd com A1]
- #Medidas[Ventas: Unidades mmdd com A1]

### .Venta bruta €

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | #,0 |

**Fórmula DAX**

```dax
CALCULATE(
	[Ventas: Importe €],
	'TIPO_MOVIMIENTO'[DESCRIPCION] IN { "VENTA" }
)
```

**Dependencias:**

- #Medidas[Ventas: Importe €]

### .Venta bruta € A1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | #,0\ "€";-#,0\ "€";#,0\ "€" |

**Fórmula DAX**

```dax
CALCULATE(
	[Ventas: Importe € mmdd com A1],
	'TIPO_MOVIMIENTO'[DESCRIPCION] IN { "VENTA" }
)
```

**Dependencias:**

- #Medidas[Ventas: Importe € mmdd com A1]

### .Var % venta bruta € vs A-1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0\ %;-0\ %;0\ % |

**Fórmula DAX**

```dax
[.Venta bruta €]/[.Venta bruta € A1]-1
```

**Dependencias:**

- #Medidas[.Venta bruta €]
- #Medidas[.Venta bruta € A1]

### .Devolucion €

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
CALCULATE(
	[Ventas: Importe €],
	'TIPO_MOVIMIENTO'[DESCRIPCION] IN { "DEVOLUCION" }
)
```

**Dependencias:**

- #Medidas[Ventas: Importe €]

### .Devolucion € A1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
CALCULATE(
	[Ventas: Importe € mmdd com A1],
	'TIPO_MOVIMIENTO'[DESCRIPCION] IN { "DEVOLUCION" }
)
```

**Dependencias:**

- #Medidas[Ventas: Importe € mmdd com A1]

### .% Devolucion €

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0\ %;-0\ %;0\ % |

**Fórmula DAX**

```dax
-[.Devolucion €]/[.Venta bruta €]
```

**Dependencias:**

- #Medidas[.Devolucion €]
- #Medidas[.Venta bruta €]

### .% Devolucion € A1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
-[.Devolucion € A1]/[.Venta bruta € A1]
```

**Dependencias:**

- #Medidas[.Devolucion € A1]
- #Medidas[.Venta bruta € A1]

### .Var % Devolucion €

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.00\ %;-0.00\ %;0.00\ % |

**Fórmula DAX**

```dax
[.% Devolucion €] - [.% Devolucion € A1]
```

**Dependencias:**

- #Medidas[.% Devolucion €]
- #Medidas[.% Devolucion € A1]

### .€ por visita

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | "€"\ #,0.00;-"€"\ #,0.00;"€"\ #,0.00 |

**Fórmula DAX**

```dax
DIVIDE([Ventas: Importe €], [Trafico])
```

**Dependencias:**

- #Medidas[Ventas: Importe €]
- #Medidas[Trafico]

### .€ por viista A1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
DIVIDE([Ventas: Importe € mmdd com A1], [Trafico A1])
```

**Dependencias:**

- #Medidas[Ventas: Importe € mmdd com A1]
- #Medidas[Trafico A1]

### .€ por visita para Aplicación Android

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
CALCULATE(
	[.€ por visita],
	'DISPOSITIVO'[DESCRIPCION] IN { "Aplicación Android" }
)
```

**Dependencias:**

- #Medidas[.€ por visita]

### .€ por visita para Aplicación IOS

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
CALCULATE(
	[.€ por visita],
	'DISPOSITIVO'[DESCRIPCION] IN { "Aplicación IOS" }
)
```

**Dependencias:**

- #Medidas[.€ por visita]

### .€ por visita para Desktop

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
CALCULATE([.€ por visita], 'DISPOSITIVO'[DESCRIPCION] IN { "Desktop" })
```

**Dependencias:**

- #Medidas[.€ por visita]

### .€ por visita para Móvil

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
CALCULATE([.€ por visita], 'DISPOSITIVO'[DESCRIPCION] IN { "Móvil" })
```

**Dependencias:**

- #Medidas[.€ por visita]

### .Venta bruta Uds

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | #,0 |

**Fórmula DAX**

```dax
CALCULATE(
	[Ventas: Unidades],
	'TIPO_MOVIMIENTO'[DESCRIPCION] IN { "VENTA" }
)
```

**Dependencias:**

- #Medidas[Ventas: Unidades]

### .Venta bruta € para Pack

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | #,0 |

**Fórmula DAX**

```dax
CALCULATE([.Venta bruta €], 'ARTICULO_MCC'[PACK] IN { "Pack" })
```

**Dependencias:**

- #Medidas[.Venta bruta €]

### .Venta bruta € A1 para Pack

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | \$#,0;(\$#,0);\$#,0 |

**Fórmula DAX**

```dax
CALCULATE([.Venta bruta € A1], 'ARTICULO_MCC'[PACK] IN { "Pack" })
```

**Dependencias:**

- #Medidas[.Venta bruta € A1]

### .Peso venta bruta € para Pack

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.00\ %;-0.00\ %;0.00\ % |

**Fórmula DAX**

```dax
DIVIDE([.Venta bruta € para Pack], [.Venta bruta €])
```

**Dependencias:**

- #Medidas[.Venta bruta € para Pack]
- #Medidas[.Venta bruta €]

### .Peso venta bruta € para Pack A1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | #,0.00\ %;-#,0.00\ %;#,0.00\ % |

**Fórmula DAX**

```dax
DIVIDE([.Venta bruta € A1 para Pack], [.Venta bruta € A1])
```

**Dependencias:**

- #Medidas[.Venta bruta € A1 para Pack]
- #Medidas[.Venta bruta € A1]

### .Venta bruta € para Licencia

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0 |

**Fórmula DAX**

```dax
CALCULATE([.Venta bruta €], 'ARTICULO_MCC'[LICENCIA] IN { "Licencia" })
```

**Dependencias:**

- #Medidas[.Venta bruta €]

### .Venta bruta € A1 para Licencia

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | \$#,0.0;(\$#,0.0);\$#,0.0 |

**Fórmula DAX**

```dax
CALCULATE([.Venta bruta € A1], 'ARTICULO_MCC'[LICENCIA] IN { "Licencia" })
```

**Dependencias:**

- #Medidas[.Venta bruta € A1]

### .Peso venta bruta € A1 Licencia

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | #,0.00\ %;-#,0.00\ %;#,0.00\ % |

**Fórmula DAX**

```dax
DIVIDE([.Venta bruta € A1 para Licencia], [.Venta bruta € A1])
```

**Dependencias:**

- #Medidas[.Venta bruta € A1 para Licencia]
- #Medidas[.Venta bruta € A1]

### .Peso venta bruta € Licencia

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.00\ %;-0.00\ %;0.00\ % |

**Fórmula DAX**

```dax
DIVIDE([.Venta bruta € para Licencia], [.Venta bruta €])
```

**Dependencias:**

- #Medidas[.Venta bruta € para Licencia]
- #Medidas[.Venta bruta €]

### .Venta bruta € para Exclusivo Online

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | #,0 |

**Fórmula DAX**

```dax
CALCULATE(
	[.Venta bruta €],
	'ARTICULO_MCC'[EXCLUSIVIDAD_ONLINE] IN { "Exclusivo Online" }
)
```

**Dependencias:**

- #Medidas[.Venta bruta €]

### .Venta bruta € A1 para Exclusivo Online

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | \$#,0;(\$#,0);\$#,0 |

**Fórmula DAX**

```dax
CALCULATE(
	[.Venta bruta € A1],
	'ARTICULO_MCC'[EXCLUSIVIDAD_ONLINE] IN { "Exclusivo Online" }
)
```

**Dependencias:**

- #Medidas[.Venta bruta € A1]

### .Peso venta bruta € para Exclusivo Online

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.00\ %;-0.00\ %;0.00\ % |

**Fórmula DAX**

```dax
DIVIDE([.Venta bruta € para Exclusivo Online], [.Venta bruta €])
```

**Dependencias:**

- #Medidas[.Venta bruta € para Exclusivo Online]
- #Medidas[.Venta bruta €]

### .Peso venta bruta € para Exclusivo Online A1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.00\ %;-0.00\ %;0.00\ % |

**Fórmula DAX**

```dax
DIVIDE([.Venta bruta € A1 para Exclusivo Online], [.Venta bruta € A1])
```

**Dependencias:**

- #Medidas[.Venta bruta € A1 para Exclusivo Online]
- #Medidas[.Venta bruta € A1]

### .Venta € S-1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | #,0 |

**Fórmula DAX**

```dax
CALCULATE(
    [Ventas: Importe €],
    USERELATIONSHIP(PEDIDOS_DEVOS[ID_FECHA],V_DIM_TIEMPO[FECHA_SEMANA_ANTERIOR])
)
```

**Dependencias:**

- #Medidas[Ventas: Importe €]

### .Var% Venta € vs S-1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0\ %;-0\ %;0\ % |

**Fórmula DAX**

```dax
[Ventas: Importe €]/[.Venta € S-1]-1
```

**Dependencias:**

- #Medidas[Ventas: Importe €]
- #Medidas[.Venta € S-1]

### .Venta bruta € S-1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | #,0.0 |

**Fórmula DAX**

```dax
CALCULATE([.Venta € S-1], 'TIPO_MOVIMIENTO'[DESCRIPCION] IN { "VENTA" })
```

**Dependencias:**

- #Medidas[.Venta € S-1]

### .Var % venta bruta € vs S-1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0\ %;-0\ %;0\ % |

**Fórmula DAX**

```dax
[.Venta bruta €]/[.Venta bruta € S-1]-1
```

**Dependencias:**

- #Medidas[.Venta bruta €]
- #Medidas[.Venta bruta € S-1]

### .Venta bruta Uds para Exclusivo Online

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | #,0 |

**Fórmula DAX**

```dax
CALCULATE(
	[.Venta bruta Uds],
	'ARTICULO_MCC'[EXCLUSIVIDAD_ONLINE] IN { "Exclusivo Online" }
)
```

**Dependencias:**

- #Medidas[.Venta bruta Uds]

### .Var. Peso EO vs A1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0\ %;-0\ %;0\ % |

**Fórmula DAX**

```dax
[.Peso venta bruta € para Exclusivo Online]-[.Peso venta bruta € para Exclusivo Online A1]
```

**Dependencias:**

- #Medidas[.Peso venta bruta € para Exclusivo Online]
- #Medidas[.Peso venta bruta € para Exclusivo Online A1]

### . Venta Neta € Licencia

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
CALCULATE([Ventas: Importe €], 'ARTICULO_MCC'[LICENCIA] IN { "Licencia" })
```

**Dependencias:**

- #Medidas[Ventas: Importe €]

### . Venta Neta € Licencia dividido por Ventas: Importe €

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.00\ %;-0.00\ %;0.00\ % |

**Fórmula DAX**

```dax
DIVIDE([. Venta Neta € Licencia], [Ventas: Importe €])
```

**Dependencias:**

- #Medidas[. Venta Neta € Licencia]
- #Medidas[Ventas: Importe €]

### .Venta Neta € A-1 Licencia

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
CALCULATE(
	[Ventas: Importe € mmdd com A1],
	'ARTICULO_MCC'[LICENCIA] IN { "Licencia" }
)
```

**Dependencias:**

- #Medidas[Ventas: Importe € mmdd com A1]

### .Venta Neta € A-1 Licencia dividido por Ventas: Importe € mmdd com A1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.00\ %;-0.00\ %;0.00\ % |

**Fórmula DAX**

```dax
DIVIDE([.Venta Neta € A-1 Licencia], [Ventas: Importe € mmdd com A1])
```

**Dependencias:**

- #Medidas[.Venta Neta € A-1 Licencia]
- #Medidas[Ventas: Importe € mmdd com A1]

## 3. Caídas métodos de pago (4)

Archivo de origen: `Caídas métodos de pago (4).Report/definition/reportExtensions.json`.

Índice de medidas:

- % SINT (tabla Medidas)
- Subpedidos_SINT (tabla Medidas)
- DCount_Subpedidos (tabla Medidas)
- %SINT acumulado año (tabla Medidas)
- .Cesta Media PVP (tabla #Medidas)
- .Cesta media Unidades (tabla #Medidas)
- .% Devolución (tabla #Medidas)
- .Ventas (Venta) € (tabla #Medidas)
- .Ventas (Devolución) € (tabla #Medidas)
- .PVP Medio (tabla #Medidas)
- .%SINT (uds) (tabla #Medidas)
- .% SINT (uds) A1 (tabla #Medidas)
- .%SINT (uds) YOY p.p. (tabla #Medidas)
- .YOY %FS p.p. (tabla #Medidas)
- .YOY Rotura % p.p. (tabla #Medidas)
- .Numero de Subpedidos Instant Delivery (tabla #Medidas)
- .% Instant Delivery (tabla #Medidas)
- .Numero de Subpedidos Instant Delivery A1 (tabla #Medidas)
- .% Instant Delivery A1 (tabla #Medidas)
- .% Instant Delivery YOY p.p. (tabla #Medidas)
- .Cesta Media Unidades A1 (tabla #Medidas)
- .YOY AOU (tabla #Medidas)
- .PVP Medio A1 (tabla #Medidas)
- .Cesta Media PVP A1 (tabla #Medidas)
- .YOY Cesta Media PVP (tabla #Medidas)
- .Numero de Subpedidos NO Instant Delivery (tabla #Medidas)
- .Saldo V2022 Venta € sin impuesto (tabla #Medidas)
- .Peso Saldo V2022 (tabla #Medidas)
- .Saldo V2021 Venta € sin impuesto (tabla #Medidas)
- .Peso Saldo V2021 (tabla #Medidas)
- .Numero de Pedidos Tienda (tabla #Medidas)
- .Numero de Pedidos Drop point (tabla #Medidas)
- .Numero de Pedidos Standard (tabla #Medidas)
- .Numero de Pedidos Express (tabla #Medidas)
- .Numero de Pedidos Otros (tabla #Medidas)
- .Numero de Pedidos SameDay (tabla #Medidas)
- .% Pedidos Drop point (tabla #Medidas)
- .% Pedidos Tienda (tabla #Medidas)
- .% Pedidos Standard (tabla #Medidas)
- .% Pedidos SameDay (tabla #Medidas)
- .% Pedidos Otros (tabla #Medidas)
- .% Pedidos Express (tabla #Medidas)
- .Venta Promo (tabla #Medidas)
- .Peso Venta Promo (EN PRUEBA) (tabla #Medidas)
- .Uds / SP (tabla #Medidas)
- .Numero de Pedidos sin FS (tabla #Medidas)
- .Ingreso/Pedido sin FS (tabla #Medidas)
- .Ingreso de Transporte (tabla #Medidas)
- .Excepción Filtro Tipo Origen UDS (tabla #Medidas)
- .Peso Tipo Origen UDS (tabla #Medidas)
- .Excepción Filtro Tipo Origen SP (tabla #Medidas)
- .Peso Tipo Origen SP (tabla #Medidas)
- .Numero de Subpedidos USA (tabla #Medidas)
- .Numero de Subpedidos LOGIS (tabla #Medidas)
- .%Subpedidos LOGIS (tabla #Medidas)
- .%Subpedidos USA (tabla #Medidas)
- .Numero de Unidades LOGIS (tabla #Medidas)
- .Numero de Unidades USA (tabla #Medidas)
- .%Unidades LOGIS (tabla #Medidas)
- .%Unidades USA (tabla #Medidas)
- .YOY uds/SP (tabla #Medidas)
- .Uds/SP A-1 (tabla #Medidas)
- .Unidades Trendyol (tabla #Medidas)
- .Numero de Unidades Trendyol (tabla #Medidas)
- .Numero de Unidades Web Propia (tabla #Medidas)
- .%Unidades Trendyol (tabla #Medidas)
- .%Unidades Web Propia (tabla #Medidas)
- .Venta Trendyol sin IVA (tabla #Medidas)
- .Venta Web Propia sin IVA (tabla #Medidas)
- .%Venta Trendyol sin IVA (tabla #Medidas)
- .%Venta Web Propia sin IVA (tabla #Medidas)
- .YOY PVP Medio (tabla #Medidas)
- .Excepción Filtro Tipo de Pago (tabla #Medidas)
- .Peso Tipo de Pago (tabla #Medidas)
- .Peso Tipo de Pago A-1 (tabla #Medidas)
- .Peso Tipo de Pago vs A-1 (tabla #Medidas)
- .% Devolución A-1 (tabla #Medidas)
- .Devolución Comercial (tabla #Medidas)
- .% Devolución Comercial (tabla #Medidas)
- .% Devolución Comercial A-1 (tabla #Medidas)
- .Devolución Comercial A-1 (tabla #Medidas)
- .YOY p.p. %Devolución (tabla #Medidas)
- .YOY p.p. %Devolución Comercial (tabla #Medidas)
- .Excepción Filtro Sección (tabla #Medidas)
- .Peso Sección (tabla #Medidas)
- .Peso Sección A-1 (tabla #Medidas)
- .YOY p.p. %Sección (tabla #Medidas)
- .Excepción Filtro Producto (tabla #Medidas)
- .Peso Producto (tabla #Medidas)
- .Peso Producto A-1 (tabla #Medidas)
- .YOY p.p. %Producto (tabla #Medidas)
- .Excepción Filtro Dispositivo (tabla #Medidas)
- .Peso Dispositivo (tabla #Medidas)
- .Peso Dispositivo A-1 (tabla #Medidas)
- .YOY p.p. %Dispositivo (tabla #Medidas)
- .Excepción Filtro Origen (tabla #Medidas)
- .Peso Origen (tabla #Medidas)
- .Peso Origen A-1 (tabla #Medidas)
- .YOY p.p. %Origen (tabla #Medidas)
- .Excepción Filtro Envío (tabla #Medidas)
- .Peso Envío (tabla #Medidas)
- .Peso Envío A-1 (tabla #Medidas)
- .YOY p.p. %Envío (tabla #Medidas)
- .Excepción Filtro Familia (tabla #Medidas)
- .Peso Familia (tabla #Medidas)
- .Unidades Instant Delivery (tabla #Medidas)
- .% Uds Instant Delivery / Uds SINT (tabla #Medidas)
- .Excepción Filtro Mercado (tabla #Medidas)
- .Peso Mercado (tabla #Medidas)
- .Peso Mercado A-1 (tabla #Medidas)
- .YOY p.p. %Mercado (tabla #Medidas)
- .Rangos PVP (tabla #Medidas)
- .Cantidad Saldo 140 (tabla #Medidas)
- .Cantidad Temporada 142 (tabla #Medidas)
- .Cantidad Saldo 143 (tabla #Medidas)
- .Cantidad Saldo (tabla #Medidas)
- .Cantidad Temporada 145 (tabla #Medidas)
- .Cantidad Temporada 148 (tabla #Medidas)
- .Cantidad Temporada (tabla #Medidas)
- .Cestas Clasificacion (tabla #Medidas)
- .Ventas (Devolución sin IVA) € (tabla #Medidas)
- .Ventas (Venta sin IVA) € (tabla #Medidas)
- .Devolución Comercial sin IVA (tabla #Medidas)
- .Devolución Comercial sin IVA A-1 (tabla #Medidas)
- .Ventas (Venta) A-1 € (tabla #Medidas)
- .Ventas (Venta sin IVA) A-1 € (tabla #Medidas)
- .Ventas (Venta) Uds (tabla #Medidas)
- .Ventas (Venta) A-1 Uds (tabla #Medidas)
- .Ventas (Devolución) Uds (tabla #Medidas)
- .Devolución Comercial Uds (tabla #Medidas)
- .Devolución Comercial Uds A-1 (tabla #Medidas)
- .PVP Medio sin IVA (tabla #Medidas)
- .Ventas (Neta Comercial) € sin IVA (tabla #Medidas)
- .Ventas (Neta) € sin IVA (tabla #Medidas)

### % SINT

| Campo | Valor |
|---|---|
| Tabla | Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
DIVIDE(Medidas[Subpedidos_SINT], [DCount_Subpedidos])
```

**Dependencias:**

- Medidas[Subpedidos_SINT]
- Medidas[DCount_Subpedidos]

### Subpedidos_SINT

| Campo | Valor |
|---|---|
| Tabla | Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
CALCULATE(
    DISTINCTCOUNT(PEDIDOS_DEVOS[ID_SUBPEDIDO]),
    FILTER('TIPO_ORIGEN', TIPO_ORIGEN[TIPO_ORIGEN] = "SINT (TIENDA)")
)
```

### DCount_Subpedidos

| Campo | Valor |
|---|---|
| Tabla | Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
DISTINCTCOUNT(PEDIDOS_DEVOS[ID_SUBPEDIDO])
```

### %SINT acumulado año

| Campo | Valor |
|---|---|
| Tabla | Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
CALCULATE(
    [% SINT],
    ALL(TIEMPO[NumeroSemana])
)
```

**Dependencias:**

- Medidas[% SINT]

### .Cesta Media PVP

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | #,0.00\ "€";-#,0.00\ "€";#,0.00\ "€" |

**Fórmula DAX**

```dax
DIVIDE([Ventas: Importe €], [Numero de Pedidos])
```

**Dependencias:**

- #Medidas[Ventas: Importe €]
- #Medidas[Numero de Pedidos]

### .Cesta media Unidades

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0 |

**Fórmula DAX**

```dax
DIVIDE(SUM('PEDIDOS_DEVOS'[UNIDADES]), [Numero de Pedidos])
```

**Dependencias:**

- #Medidas[Numero de Pedidos]

### .% Devolución

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
DIVIDE(
	-[.Ventas (Devolución) €],
	[.Ventas (Venta) €]
)
```

**Dependencias:**

- #Medidas[.Ventas (Devolución) €]
- #Medidas[.Ventas (Venta) €]

### .Ventas (Venta) €

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | #,0.00\ "€";-#,0.00\ "€";#,0.00\ "€" |

**Fórmula DAX**

```dax
CALCULATE(
	[Ventas: Importe €],
	'TIPO_MOVIMIENTO'[DESCRIPCION] IN { "VENTA" }
)
```

**Dependencias:**

- #Medidas[Ventas: Importe €]

### .Ventas (Devolución) €

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | #,0.00\ "€";-#,0.00\ "€";#,0.00\ "€" |

**Fórmula DAX**

```dax
CALCULATE(
	[Ventas: Importe €],
	'TIPO_MOVIMIENTO'[DESCRIPCION] IN { "DEVOLUCION" }
)
```

**Dependencias:**

- #Medidas[Ventas: Importe €]

### .PVP Medio

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | #,0.00\ "€";-#,0.00\ "€";#,0.00\ "€" |

**Fórmula DAX**

```dax
DIVIDE([Ventas: Importe €], [Ventas: Unidades])
```

**Dependencias:**

- #Medidas[Ventas: Importe €]
- #Medidas[Ventas: Unidades]

### .%SINT (uds)

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
DIVIDE([Ventas: Unidades Sint], [Ventas: Unidades])
```

**Dependencias:**

- #Medidas[Ventas: Unidades Sint]
- #Medidas[Ventas: Unidades]

### .% SINT (uds) A1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
DIVIDE(
	[Ventas: Unidades Sint mmdd com A1],
	[Ventas: Unidades mmdd com A1]
)
```

**Dependencias:**

- #Medidas[Ventas: Unidades Sint mmdd com A1]
- #Medidas[Ventas: Unidades mmdd com A1]

### .%SINT (uds) YOY p.p.

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0 |

**Fórmula DAX**

```dax
CALCULATE(
([.%SINT (uds)] - [.% SINT (uds) A1])*100)
```

**Dependencias:**

- #Medidas[.%SINT (uds)]
- #Medidas[.% SINT (uds) A1]

### .YOY %FS p.p.

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0 |

**Fórmula DAX**

```dax
CALCULATE(
([Porcentaje de Pedidos con Freeshiping %] - [Porcentaje de Pedidos con Freeshiping % mmdd com A1])*100)
```

**Dependencias:**

- #Medidas[Porcentaje de Pedidos con Freeshiping %]
- #Medidas[Porcentaje de Pedidos con Freeshiping % mmdd com A1]

### .YOY Rotura % p.p.

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0 |

**Fórmula DAX**

```dax
CALCULATE(
([Rotura %] - [Rotura % A1])*100)
```

**Dependencias:**

- #Medidas[Rotura %]
- #Medidas[Rotura % A1]

### .Numero de Subpedidos Instant Delivery

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
CALCULATE(
	[Numero de Subpedidos],
	'TIPO ENVIO'[TIPO_ENVIO_SUBPEDIDO] IN { "Instant Delivery" }
)
```

**Dependencias:**

- #Medidas[Numero de Subpedidos]

### .% Instant Delivery

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.00\ %;-0.00\ %;0.00\ % |

**Fórmula DAX**

```dax
DIVIDE([.Numero de Subpedidos Instant Delivery], [Numero de Subpedidos])
```

**Dependencias:**

- #Medidas[.Numero de Subpedidos Instant Delivery]
- #Medidas[Numero de Subpedidos]

### .Numero de Subpedidos Instant Delivery A1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
CALCULATE(
	[Numero de Subpedidos mmdd com A1],
	'TIPO ENVIO'[TIPO_ENVIO_SUBPEDIDO] IN { "Instant Delivery" }
)
```

**Dependencias:**

- #Medidas[Numero de Subpedidos mmdd com A1]

### .% Instant Delivery A1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.00\ %;-0.00\ %;0.00\ % |

**Fórmula DAX**

```dax
DIVIDE(
	[.Numero de Subpedidos Instant Delivery A1],
	[Numero de Subpedidos mmdd com A1]
)
```

**Dependencias:**

- #Medidas[.Numero de Subpedidos Instant Delivery A1]
- #Medidas[Numero de Subpedidos mmdd com A1]

### .% Instant Delivery YOY p.p.

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.00\ %;-0.00\ %;0.00\ % |

**Fórmula DAX**

```dax
[.% Instant Delivery] - [.% Instant Delivery A1]
```

**Dependencias:**

- #Medidas[.% Instant Delivery]
- #Medidas[.% Instant Delivery A1]

### .Cesta Media Unidades A1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.00 |

**Fórmula DAX**

```dax
DIVIDE([Ventas: Unidades mmdd com A1], [Numero de Pedidos A1])
```

**Dependencias:**

- #Medidas[Ventas: Unidades mmdd com A1]
- #Medidas[Numero de Pedidos A1]

### .YOY AOU

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0 |

**Fórmula DAX**

```dax
[.Cesta media Unidades] - [.Cesta Media Unidades A1]
```

**Dependencias:**

- #Medidas[.Cesta media Unidades]
- #Medidas[.Cesta Media Unidades A1]

### .PVP Medio A1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | #,0.00\ "€";-#,0.00\ "€";#,0.00\ "€" |

**Fórmula DAX**

```dax
DIVIDE([Ventas: Importe € mmdd com A1], [Ventas: Unidades mmdd com A1])
```

**Dependencias:**

- #Medidas[Ventas: Importe € mmdd com A1]
- #Medidas[Ventas: Unidades mmdd com A1]

### .Cesta Media PVP A1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | #,0.00\ "€";-#,0.00\ "€";#,0.00\ "€" |

**Fórmula DAX**

```dax
DIVIDE([Ventas: Importe € mmdd com A1], [Numero de Pedidos A1])
```

**Dependencias:**

- #Medidas[Ventas: Importe € mmdd com A1]
- #Medidas[Numero de Pedidos A1]

### .YOY Cesta Media PVP

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
VAR __BASELINE_VALUE = [.Cesta media PVP A1]
VAR __VALUE_TO_COMPARE = [.Cesta Media PVP]
RETURN
	IF(
		NOT ISBLANK(__VALUE_TO_COMPARE),
		DIVIDE(__VALUE_TO_COMPARE - __BASELINE_VALUE, __BASELINE_VALUE)
	)
```

**Dependencias:**

- #Medidas[.Cesta Media PVP A1]
- #Medidas[.Cesta Media PVP]

### .Numero de Subpedidos NO Instant Delivery

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
[Numero de Subpedidos] - [.Numero de Subpedidos Instant Delivery]
```

**Dependencias:**

- #Medidas[Numero de Subpedidos]
- #Medidas[.Numero de Subpedidos Instant Delivery]

### .Saldo V2022 Venta € sin impuesto

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
CALCULATE(
	[Ventas: Importe € sin impuesto],
	'ARTICULO_MCC'[CAMPAIGN] IN { "V2022" }
)
```

**Dependencias:**

- #Medidas[Ventas: Importe € sin impuesto]

### .Peso Saldo V2022

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.00\ %;-0.00\ %;0.00\ % |

**Fórmula DAX**

```dax
DIVIDE(
	[.Saldo V2022 Venta € sin impuesto],
	[Ventas: Importe € sin impuesto]
)
```

**Dependencias:**

- #Medidas[.Saldo V2022 Venta € sin impuesto]
- #Medidas[Ventas: Importe € sin impuesto]

### .Saldo V2021 Venta € sin impuesto

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
CALCULATE(
	[Ventas: Importe € sin impuesto],
	'ARTICULO_MCC'[CAMPAIGN] IN { "V2021" }
)
```

**Dependencias:**

- #Medidas[Ventas: Importe € sin impuesto]

### .Peso Saldo V2021

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.00\ %;-0.00\ %;0.00\ % |

**Fórmula DAX**

```dax
DIVIDE(
	[.Saldo V2021 Venta € sin impuesto],
	[Ventas: Importe € sin impuesto]
)
```

**Dependencias:**

- #Medidas[.Saldo V2021 Venta € sin impuesto]
- #Medidas[Ventas: Importe € sin impuesto]

### .Numero de Pedidos Tienda

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
CALCULATE(
	[Numero de Pedidos],
	'TIPO ENVIO'[TIPO_ENVIO_PEDIDO] IN { "Tienda" }
)
```

**Dependencias:**

- #Medidas[Numero de Pedidos]

### .Numero de Pedidos Drop point

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
CALCULATE(
	[Numero de Pedidos],
	'TIPO ENVIO'[TIPO_ENVIO_PEDIDO] IN { "Drop point" }
)
```

**Dependencias:**

- #Medidas[Numero de Pedidos]

### .Numero de Pedidos Standard

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
CALCULATE(
	[Numero de Pedidos],
	'TIPO ENVIO'[TIPO_ENVIO_PEDIDO] IN { "Standard" }
)
```

**Dependencias:**

- #Medidas[Numero de Pedidos]

### .Numero de Pedidos Express

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
CALCULATE(
	[Numero de Pedidos],
	'TIPO ENVIO'[TIPO_ENVIO_PEDIDO] IN { "Express" }
)
```

**Dependencias:**

- #Medidas[Numero de Pedidos]

### .Numero de Pedidos Otros

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
CALCULATE(
	[Numero de Pedidos],
	'TIPO ENVIO'[TIPO_ENVIO_PEDIDO] IN { "Otros" }
)
```

**Dependencias:**

- #Medidas[Numero de Pedidos]

### .Numero de Pedidos SameDay

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
CALCULATE(
	[Numero de Pedidos],
	'TIPO ENVIO'[TIPO_ENVIO_PEDIDO] IN { "SameDay" }
)
```

**Dependencias:**

- #Medidas[Numero de Pedidos]

### .% Pedidos Drop point

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.00\ %;-0.00\ %;0.00\ % |

**Fórmula DAX**

```dax
DIVIDE([.Numero de Pedidos Drop point], [Numero de Pedidos])
```

**Dependencias:**

- #Medidas[.Numero de Pedidos Drop point]
- #Medidas[Numero de Pedidos]

### .% Pedidos Tienda

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.00\ %;-0.00\ %;0.00\ % |

**Fórmula DAX**

```dax
DIVIDE([.Numero de Pedidos Tienda], [Numero de Pedidos])
```

**Dependencias:**

- #Medidas[.Numero de Pedidos Tienda]
- #Medidas[Numero de Pedidos]

### .% Pedidos Standard

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.00\ %;-0.00\ %;0.00\ % |

**Fórmula DAX**

```dax
DIVIDE([.Numero de Pedidos Standard], [Numero de Pedidos])
```

**Dependencias:**

- #Medidas[.Numero de Pedidos Standard]
- #Medidas[Numero de Pedidos]

### .% Pedidos SameDay

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.00\ %;-0.00\ %;0.00\ % |

**Fórmula DAX**

```dax
DIVIDE([.Numero de Pedidos SameDay], [Numero de Pedidos])
```

**Dependencias:**

- #Medidas[.Numero de Pedidos SameDay]
- #Medidas[Numero de Pedidos]

### .% Pedidos Otros

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.00\ %;-0.00\ %;0.00\ % |

**Fórmula DAX**

```dax
DIVIDE([.Numero de Pedidos Otros], [Numero de Pedidos])
```

**Dependencias:**

- #Medidas[.Numero de Pedidos Otros]
- #Medidas[Numero de Pedidos]

### .% Pedidos Express

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.00\ %;-0.00\ %;0.00\ % |

**Fórmula DAX**

```dax
DIVIDE([.Numero de Pedidos Express], [Numero de Pedidos])
```

**Dependencias:**

- #Medidas[.Numero de Pedidos Express]
- #Medidas[Numero de Pedidos]

### .Venta Promo

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
CALCULATE(
	[Ventas: Importe € sin impuesto],
	'PEDIDOS_DEVOS'[PROMOCION] IN { "Promocionado" }
)
```

**Dependencias:**

- #Medidas[Ventas: Importe € sin impuesto]

### .Peso Venta Promo (EN PRUEBA)

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.00\ %;-0.00\ %;0.00\ % |

**Fórmula DAX**

```dax
DIVIDE([.Venta Promo], [Ventas: Importe € sin impuesto])
```

**Dependencias:**

- #Medidas[.Venta Promo]
- #Medidas[Ventas: Importe € sin impuesto]

### .Uds / SP

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0 |

**Fórmula DAX**

```dax
DIVIDE([Ventas: Unidades], [Numero de Subpedidos])
```

**Dependencias:**

- #Medidas[Ventas: Unidades]
- #Medidas[Numero de Subpedidos]

### .Numero de Pedidos sin FS

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
[Numero de Pedidos]-[Numero de Pedidos con FreeShiping]
```

**Dependencias:**

- #Medidas[Numero de Pedidos]
- #Medidas[Numero de Pedidos con FreeShiping]

### .Ingreso/Pedido sin FS

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.00 |

**Fórmula DAX**

```dax
'#Medidas'[Ingreso Transporte €]/[.Numero de Pedidos sin FS]
```

**Dependencias:**

- #Medidas[Ingreso Transporte €]
- #Medidas[.Numero de Pedidos sin FS]

### .Ingreso de Transporte

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.00 |

**Fórmula DAX**

```dax
SUM(PEDIDOS_DEVOS[INGRESO_TRANSPORTE])
```

### .Excepción Filtro Tipo Origen UDS

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
CALCULATE(
    [Ventas: Unidades],
    ALL(TIPO_ORIGEN[NOMBRE_ALMACEN])
)
```

**Dependencias:**

- #Medidas[Ventas: Unidades]

### .Peso Tipo Origen UDS

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
DIVIDE([Ventas: Unidades],'#Medidas'[.Excepción Filtro Tipo Origen UDS],0)
```

**Dependencias:**

- #Medidas[Ventas: Unidades]
- #Medidas[.Excepción Filtro Tipo Origen UDS]

### .Excepción Filtro Tipo Origen SP

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
CALCULATE(
    [Numero de Subpedidos],
    ALL(TIPO_ORIGEN[NOMBRE_ALMACEN])
)
```

**Dependencias:**

- #Medidas[Numero de Subpedidos]

### .Peso Tipo Origen SP

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
DIVIDE([Numero de Subpedidos],'#Medidas'[.Excepción Filtro Tipo Origen SP],0)
```

**Dependencias:**

- #Medidas[Numero de Subpedidos]
- #Medidas[.Excepción Filtro Tipo Origen SP]

### .Numero de Subpedidos USA

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
CALCULATE(
	[Numero de Subpedidos],
	'TIPO_ORIGEN'[NOMBRE_ALMACEN] IN { "USA" }
)
```

**Dependencias:**

- #Medidas[Numero de Subpedidos]

### .Numero de Subpedidos LOGIS

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
CALCULATE(
	[Numero de Subpedidos],
	'TIPO_ORIGEN'[NOMBRE_ALMACEN] IN { "LOGIS" }
)
```

**Dependencias:**

- #Medidas[Numero de Subpedidos]

### .%Subpedidos LOGIS

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
DIVIDE([.Numero de Subpedidos LOGIS],[Numero de Subpedidos],0)
```

**Dependencias:**

- #Medidas[.Numero de Subpedidos LOGIS]
- #Medidas[Numero de Subpedidos]

### .%Subpedidos USA

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
DIVIDE([.Numero de Subpedidos USA],[Numero de Subpedidos],0)
```

**Dependencias:**

- #Medidas[.Numero de Subpedidos USA]
- #Medidas[Numero de Subpedidos]

### .Numero de Unidades LOGIS

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.00\ %;-0.00\ %;0.00\ % |

**Fórmula DAX**

```dax
CALCULATE(
	[Ventas: Unidades],
	'TIPO_ORIGEN'[NOMBRE_ALMACEN] IN { "LOGIS" }
)
```

**Dependencias:**

- #Medidas[Ventas: Unidades]

### .Numero de Unidades USA

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
CALCULATE(
	[Ventas: Unidades],
	'TIPO_ORIGEN'[NOMBRE_ALMACEN] IN { "USA" }
)
```

**Dependencias:**

- #Medidas[Ventas: Unidades]

### .%Unidades LOGIS

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
DIVIDE([.Numero de Unidades LOGIS],[Ventas: Unidades],0)
```

**Dependencias:**

- #Medidas[.Numero de Unidades LOGIS]
- #Medidas[Ventas: Unidades]

### .%Unidades USA

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
DIVIDE([.Numero de Unidades USA],[Ventas: Unidades],0)
```

**Dependencias:**

- #Medidas[.Numero de Unidades USA]
- #Medidas[Ventas: Unidades]

### .YOY uds/SP

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0 |

**Fórmula DAX**

```dax
[Unidades medias por Subpedido]-[.Uds/SP A-1]
```

**Dependencias:**

- #Medidas[Unidades medias por Subpedido]
- #Medidas[.Uds/SP A-1]

### .Uds/SP A-1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0 |

**Fórmula DAX**

```dax
[Ventas: Unidades mmdd com A1]/[Numero de Subpedidos mmdd com A1]
```

**Dependencias:**

- #Medidas[Ventas: Unidades mmdd com A1]
- #Medidas[Numero de Subpedidos mmdd com A1]

### .Unidades Trendyol

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
DIVIDE
```

### .Numero de Unidades Trendyol

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
CALCULATE(
	[Ventas: Unidades],
	'LOCALIZACION'[CANAL_VENTA] IN { "Trendyol" }
)
```

**Dependencias:**

- #Medidas[Ventas: Unidades]

### .Numero de Unidades Web Propia

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
CALCULATE(
	[Ventas: Unidades],
	'LOCALIZACION'[CANAL_VENTA] IN { "Web Propia" }
)
```

**Dependencias:**

- #Medidas[Ventas: Unidades]

### .%Unidades Trendyol

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
DIVIDE([.Numero de Unidades Trendyol],[Ventas: Unidades],0)
```

**Dependencias:**

- #Medidas[.Numero de Unidades Trendyol]
- #Medidas[Ventas: Unidades]

### .%Unidades Web Propia

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
DIVIDE([.Numero de Unidades Web Propia],[Ventas: Unidades],0)
```

**Dependencias:**

- #Medidas[.Numero de Unidades Web Propia]
- #Medidas[Ventas: Unidades]

### .Venta Trendyol sin IVA

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
CALCULATE(
	[Ventas: Importe € sin impuesto],
	'LOCALIZACION'[CANAL_VENTA] IN { "Trendyol" }
)
```

**Dependencias:**

- #Medidas[Ventas: Importe € sin impuesto]

### .Venta Web Propia sin IVA

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
CALCULATE(
	[Ventas: Importe € sin impuesto],
	'LOCALIZACION'[CANAL_VENTA] IN { "Web Propia" }
)
```

**Dependencias:**

- #Medidas[Ventas: Importe € sin impuesto]

### .%Venta Trendyol sin IVA

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
DIVIDE([.Venta Trendyol sin IVA],[Ventas: Importe € sin impuesto],0)
```

**Dependencias:**

- #Medidas[.Venta Trendyol sin IVA]
- #Medidas[Ventas: Importe € sin impuesto]

### .%Venta Web Propia sin IVA

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
DIVIDE([.Venta Web Propia sin IVA],[Ventas: Importe € sin impuesto],0)
```

**Dependencias:**

- #Medidas[.Venta Web Propia sin IVA]
- #Medidas[Ventas: Importe € sin impuesto]

### .YOY PVP Medio

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
VAR __BASELINE_VALUE = [.PVP Medio A1]
VAR __VALUE_TO_COMPARE = [.PVP Medio]
RETURN
	IF(
		NOT ISBLANK(__VALUE_TO_COMPARE),
		DIVIDE(__VALUE_TO_COMPARE - __BASELINE_VALUE, __BASELINE_VALUE)
	)
```

**Dependencias:**

- #Medidas[.PVP Medio A1]
- #Medidas[.PVP Medio]

### .Excepción Filtro Tipo de Pago

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
CALCULATE(
    [Ventas: Importe €],
    ALL(TIPO_PAGO[TIPO_PAGO])
)
```

**Dependencias:**

- #Medidas[Ventas: Importe €]

### .Peso Tipo de Pago

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
DIVIDE([Ventas: Importe €],'#Medidas'[.Excepción Filtro Tipo de Pago],0)
```

**Dependencias:**

- #Medidas[Ventas: Importe €]
- #Medidas[.Excepción Filtro Tipo de Pago]

### .Peso Tipo de Pago A-1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
CALCULATE([.Peso Tipo de Pago],
USERELATIONSHIP(V_DIM_TIEMPO[FECHA_MISMO_DIA_COMERCIAL],PEDIDOS_DEVOS[ID_FECHA]))
```

**Dependencias:**

- #Medidas[.Peso Tipo de Pago]

### .Peso Tipo de Pago vs A-1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0 |

**Fórmula DAX**

```dax
CALCULATE(
([.Peso Tipo de Pago]-[.Peso Tipo de Pago A-1])*100)
```

**Dependencias:**

- #Medidas[.Peso Tipo de Pago]
- #Medidas[.Peso Tipo de Pago A-1]

### .% Devolución A-1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
CALCULATE(
    '#Medidas'[.% Devolución],USERELATIONSHIP(V_DIM_TIEMPO[FECHA_MISMO_DIA_COMERCIAL],PEDIDOS_DEVOS[ID_FECHA]))
```

**Dependencias:**

- #Medidas[.% Devolución]

### .Devolución Comercial

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | #,0.00\ "€";-#,0.00\ "€";#,0.00\ "€" |

**Fórmula DAX**

```dax
CALCULATE(
    [.Ventas (Devolución) €],USERELATIONSHIP(PEDIDOS_DEVOS[ID_FECHA_DEVOL],V_DIM_TIEMPO[ID_FECHA]))
```

**Dependencias:**

- #Medidas[.Ventas (Devolución) €]

### .% Devolución Comercial

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
-DIVIDE('#Medidas'[.Devolución Comercial],[Ventas: Importe €])
```

**Dependencias:**

- #Medidas[.Devolución Comercial]
- #Medidas[Ventas: Importe €]

### .% Devolución Comercial A-1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
-DIVIDE(
    '#Medidas'[.Devolución Comercial A-1],
    [Ventas: Importe € mmdd com A1])
```

**Dependencias:**

- #Medidas[.Devolución Comercial A-1]
- #Medidas[Ventas: Importe € mmdd com A1]

### .Devolución Comercial A-1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | #,0.00\ "€";-#,0.00\ "€";#,0.00\ "€" |

**Fórmula DAX**

```dax
CALCULATE(
    [.Ventas (Devolución) €],USERELATIONSHIP(PEDIDOS_DEVOS[ID_FECHA_DEVOL],V_DIM_TIEMPO[FECHA_MISMO_DIA_COMERCIAL]))
```

**Dependencias:**

- #Medidas[.Ventas (Devolución) €]

### .YOY p.p. %Devolución

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0 |

**Fórmula DAX**

```dax
ROUND(CALCULATE(
    ('#Medidas'[.% Devolución]-'#Medidas'[.% Devolución A-1])*100),
1)
```

**Dependencias:**

- #Medidas[.% Devolución]
- #Medidas[.% Devolución A-1]

### .YOY p.p. %Devolución Comercial

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
ROUND(CALCULATE(
    ('#Medidas'[.% Devolución Comercial]-'#Medidas'[.% Devolución Comercial A-1])*100),
1)
```

**Dependencias:**

- #Medidas[.% Devolución Comercial]
- #Medidas[.% Devolución Comercial A-1]

### .Excepción Filtro Sección

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
CALCULATE(
    [Ventas: Importe €],
    ALL(ARTICULO_MCC[SECTION])
)
```

**Dependencias:**

- #Medidas[Ventas: Importe €]

### .Peso Sección

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
DIVIDE([Ventas: Importe €],'#Medidas'[.Excepción Filtro Sección],0)
```

**Dependencias:**

- #Medidas[Ventas: Importe €]
- #Medidas[.Excepción Filtro Sección]

### .Peso Sección A-1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
CALCULATE([.Peso Sección],
USERELATIONSHIP(V_DIM_TIEMPO[FECHA_MISMO_DIA_COMERCIAL],PEDIDOS_DEVOS[ID_FECHA]))
```

**Dependencias:**

- #Medidas[.Peso Sección]

### .YOY p.p. %Sección

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
ROUND(CALCULATE(
    ([.Peso Sección]-[.Peso Sección A-1])*100),
1)
&" p.p."
```

**Dependencias:**

- #Medidas[.Peso Sección]
- #Medidas[.Peso Sección A-1]

### .Excepción Filtro Producto

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
CALCULATE(
    [Ventas: Importe €],
    ALL(ARTICULO_MCC[PRODUCT])
)
```

**Dependencias:**

- #Medidas[Ventas: Importe €]

### .Peso Producto

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
DIVIDE([Ventas: Importe €],'#Medidas'[.Excepción Filtro Producto],0)
```

**Dependencias:**

- #Medidas[Ventas: Importe €]
- #Medidas[.Excepción Filtro Producto]

### .Peso Producto A-1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
CALCULATE([.Peso Producto],
USERELATIONSHIP(V_DIM_TIEMPO[FECHA_MISMO_DIA_COMERCIAL],PEDIDOS_DEVOS[ID_FECHA]))
```

**Dependencias:**

- #Medidas[.Peso Producto]

### .YOY p.p. %Producto

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
ROUND(CALCULATE(
    ([.Peso Producto]-[.Peso Producto A-1])*100),
1)
&" p.p."
```

**Dependencias:**

- #Medidas[.Peso Producto]
- #Medidas[.Peso Producto A-1]

### .Excepción Filtro Dispositivo

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
CALCULATE(
    [Ventas: Importe €],
    ALL(DISPOSITIVO[DESCRIPCION]))-CALCULATE(
    [Ventas: Importe €],DISPOSITIVO[DESCRIPCION]="Aplicación Tienda")
```

**Dependencias:**

- #Medidas[Ventas: Importe €]

### .Peso Dispositivo

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
DIVIDE([Ventas: Importe €],'#Medidas'[.Excepción Filtro Dispositivo],0)
```

**Dependencias:**

- #Medidas[Ventas: Importe €]
- #Medidas[.Excepción Filtro Dispositivo]

### .Peso Dispositivo A-1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
CALCULATE([.Peso Dispositivo],
USERELATIONSHIP(V_DIM_TIEMPO[FECHA_MISMO_DIA_COMERCIAL],PEDIDOS_DEVOS[ID_FECHA]))
```

**Dependencias:**

- #Medidas[.Peso Dispositivo]

### .YOY p.p. %Dispositivo

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
ROUND(CALCULATE(
    ([.Peso Dispositivo]-[.Peso Dispositivo A-1])*100),
1)
```

**Dependencias:**

- #Medidas[.Peso Dispositivo]
- #Medidas[.Peso Dispositivo A-1]

### .Excepción Filtro Origen

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
CALCULATE(
    [Ventas: Importe €],
    ALL(TIPO_ORIGEN[TIPO_ORIGEN])
)-CALCULATE([Ventas: Importe €],TIPO_ORIGEN[TIPO_ORIGEN]="SINT +")
```

**Dependencias:**

- #Medidas[Ventas: Importe €]

### .Peso Origen

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
DIVIDE([Ventas: Importe €],'#Medidas'[.Excepción Filtro Origen],0)
```

**Dependencias:**

- #Medidas[Ventas: Importe €]
- #Medidas[.Excepción Filtro Origen]

### .Peso Origen A-1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
CALCULATE([.Peso Origen],
USERELATIONSHIP(V_DIM_TIEMPO[FECHA_MISMO_DIA_COMERCIAL],PEDIDOS_DEVOS[ID_FECHA]))
```

**Dependencias:**

- #Medidas[.Peso Origen]

### .YOY p.p. %Origen

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
ROUND(CALCULATE(
    ([.Peso Origen]-[.Peso Origen A-1])*100),
1)
&" p.p."
```

**Dependencias:**

- #Medidas[.Peso Origen]
- #Medidas[.Peso Origen A-1]

### .Excepción Filtro Envío

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
CALCULATE(
    [Numero de Pedidos],
    ALL('TIPO ENVIO'[TIPO_ENVIO_PEDIDO])
)
```

**Dependencias:**

- #Medidas[Numero de Pedidos]

### .Peso Envío

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
DIVIDE([Numero de Pedidos],'#Medidas'[.Excepción Filtro Envío],0)
```

**Dependencias:**

- #Medidas[Numero de Pedidos]
- #Medidas[.Excepción Filtro Envío]

### .Peso Envío A-1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
CALCULATE([.Peso Envío],
USERELATIONSHIP(V_DIM_TIEMPO[FECHA_MISMO_DIA_COMERCIAL],PEDIDOS_DEVOS[ID_FECHA]))
```

**Dependencias:**

- #Medidas[.Peso Envío]

### .YOY p.p. %Envío

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
ROUND(CALCULATE(
    ([.Peso Envío]-[.Peso Envío A-1])*100),
1)
```

**Dependencias:**

- #Medidas[.Peso Envío]
- #Medidas[.Peso Envío A-1]

### .Excepción Filtro Familia

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
CALCULATE(
    [Ventas: Importe €],
    ALL(ARTICULO_MCC[FAMILY])
)
```

**Dependencias:**

- #Medidas[Ventas: Importe €]

### .Peso Familia

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
DIVIDE([Ventas: Importe €],'#Medidas'[.Excepción Filtro Familia],0)
```

**Dependencias:**

- #Medidas[Ventas: Importe €]
- #Medidas[.Excepción Filtro Familia]

### .Unidades Instant Delivery

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
CALCULATE([Ventas: Unidades],'TIPO ENVIO'[TIPO_ENVIO_SUBPEDIDO]="Instant Delivery")
```

**Dependencias:**

- #Medidas[Ventas: Unidades]

### .% Uds Instant Delivery / Uds SINT

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
[.Unidades Instant Delivery]/[Ventas: Unidades Sint]
```

**Dependencias:**

- #Medidas[.Unidades Instant Delivery]
- #Medidas[Ventas: Unidades Sint]

### .Excepción Filtro Mercado

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
CALCULATE(
    [Ventas: Importe €],
    ALL(PAIS[DESCRIPCION])
)
```

**Dependencias:**

- #Medidas[Ventas: Importe €]

### .Peso Mercado

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
DIVIDE([Ventas: Importe €],'#Medidas'[.Excepción Filtro Mercado],0)
```

**Dependencias:**

- #Medidas[Ventas: Importe €]
- #Medidas[.Excepción Filtro Mercado]

### .Peso Mercado A-1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
CALCULATE([.Peso Mercado],
USERELATIONSHIP(V_DIM_TIEMPO[FECHA_MISMO_DIA_COMERCIAL],PEDIDOS_DEVOS[ID_FECHA]))
```

**Dependencias:**

- #Medidas[.Peso Mercado]

### .YOY p.p. %Mercado

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0 |

**Fórmula DAX**

```dax
ROUND(CALCULATE(
    ([.Peso Mercado]-[.Peso Mercado A-1])*100),
1)
```

**Dependencias:**

- #Medidas[.Peso Mercado]
- #Medidas[.Peso Mercado A-1]

### .Rangos PVP

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
SWITCH(
TRUE(),
[.PVP Medio] <= 10,"0-10",
10 < [.PVP Medio] <= 20, "10-20",
"Más de 20")
```

**Dependencias:**

- #Medidas[.PVP Medio]

### .Cantidad Saldo 140

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
CALCULATE(
    SUM(PEDIDOS_DEVOS[UNIDADES]),
    PEDIDOS_DEVOS[ID_CAMPANA_PERIODO] = 140
)
```

### .Cantidad Temporada 142

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
CALCULATE(
    SUM(PEDIDOS_DEVOS[UNIDADES]),
    PEDIDOS_DEVOS[ID_CAMPANA_PERIODO] = 142
)
```

### .Cantidad Saldo 143

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
CALCULATE(
    SUM(PEDIDOS_DEVOS[UNIDADES]),
    PEDIDOS_DEVOS[ID_CAMPANA_PERIODO] = 143
)
```

### .Cantidad Saldo

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
[.Cantidad Saldo 140]+[.Cantidad Saldo 143]
```

**Dependencias:**

- #Medidas[.Cantidad Saldo 140]
- #Medidas[.Cantidad Saldo 143]

### .Cantidad Temporada 145

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
CALCULATE(
    SUM(PEDIDOS_DEVOS[UNIDADES]),
    PEDIDOS_DEVOS[ID_CAMPANA_PERIODO] = 145
)
```

### .Cantidad Temporada 148

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
CALCULATE(
    SUM(PEDIDOS_DEVOS[UNIDADES]),
    PEDIDOS_DEVOS[ID_CAMPANA_PERIODO] = 148
)
```

### .Cantidad Temporada

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
[.Cantidad Temporada 142]+[.Cantidad Temporada 145]+[.Cantidad Temporada 148]
```

**Dependencias:**

- #Medidas[.Cantidad Temporada 142]
- #Medidas[.Cantidad Temporada 145]
- #Medidas[.Cantidad Temporada 148]

### .Cestas Clasificacion

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
SWITCH(
    TRUE(),
    SUMX(
        ADDCOLUMNS(
            VALUES(PEDIDOS_DEVOS[ID_PEDIDO]),
            "TotalSaldo", CALCULATE(SUM(PEDIDOS_DEVOS[UNIDADES]),TEMPORADA[ID_CAMPANA_PERIODO]="Saldo"),
            "TotalTemporada", CALCULATE(SUM(PEDIDOS_DEVOS[UNIDADES]),TEMPORADA[ID_CAMPANA_PERIODO]="Temporada")
        ),
        [TotalSaldo] > 0 && [TotalTemporada] > 0
    ), "Mixta",
    SUMX(
        ADDCOLUMNS(
            VALUES(PEDIDOS_DEVOS[ID_PEDIDO]),
            "TotalSaldo", CALCULATE(SUM(PEDIDOS_DEVOS[UNIDADES]),TEMPORADA[ID_CAMPANA_PERIODO]="Saldo"),
            "TotalTemporada", CALCULATE(SUM(PEDIDOS_DEVOS[UNIDADES]),TEMPORADA[ID_CAMPANA_PERIODO]="Temporada")
        ),
        [TotalSaldo] > 0 && [TotalTemporada] = 0
    ), "Saldo",
    SUMX(
        ADDCOLUMNS(
            VALUES(PEDIDOS_DEVOS[ID_PEDIDO]),
            "TotalSaldo", CALCULATE(SUM(PEDIDOS_DEVOS[UNIDADES]),TEMPORADA[ID_CAMPANA_PERIODO]="Saldo"),
            "TotalTemporada", CALCULATE(SUM(PEDIDOS_DEVOS[UNIDADES]),TEMPORADA[ID_CAMPANA_PERIODO]="Temporada")
        ),
        [TotalSaldo] = 0 && [TotalTemporada] > 0
    ), "Temporada",
    "Error"
)
```

### .Ventas (Devolución sin IVA) €

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | #,0.00\ "€";-#,0.00\ "€";#,0.00\ "€" |

**Fórmula DAX**

```dax
CALCULATE(
	[Ventas: Importe € sin impuesto],
	'TIPO_MOVIMIENTO'[DESCRIPCION] IN { "DEVOLUCION" }
)
```

**Dependencias:**

- #Medidas[Ventas: Importe € sin impuesto]

### .Ventas (Venta sin IVA) €

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | #,0.00\ "€";-#,0.00\ "€";#,0.00\ "€" |

**Fórmula DAX**

```dax
CALCULATE(
	[Ventas: Importe € sin impuesto],
	'TIPO_MOVIMIENTO'[DESCRIPCION] IN { "VENTA" }
)
```

**Dependencias:**

- #Medidas[Ventas: Importe € sin impuesto]

### .Devolución Comercial sin IVA

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | #,0.00\ "€";-#,0.00\ "€";#,0.00\ "€" |

**Fórmula DAX**

```dax
CALCULATE(
    [.Ventas (Devolución sin IVA) €],USERELATIONSHIP(PEDIDOS_DEVOS[ID_FECHA_DEVOL],V_DIM_TIEMPO[ID_FECHA]))
```

**Dependencias:**

- #Medidas[.Ventas (Devolución sin IVA) €]

### .Devolución Comercial sin IVA A-1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | #,0.00\ "€";-#,0.00\ "€";#,0.00\ "€" |

**Fórmula DAX**

```dax
CALCULATE(
    [.Ventas (Devolución sin IVA) €],USERELATIONSHIP(PEDIDOS_DEVOS[ID_FECHA_DEVOL],V_DIM_TIEMPO[FECHA_MISMO_DIA_COMERCIAL]))
```

**Dependencias:**

- #Medidas[.Ventas (Devolución sin IVA) €]

### .Ventas (Venta) A-1 €

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | #,0.00\ "€";-#,0.00\ "€";#,0.00\ "€" |

**Fórmula DAX**

```dax
CALCULATE(
    [.Ventas (Venta) €],USERELATIONSHIP(PEDIDOS_DEVOS[ID_FECHA_DEVOL],V_DIM_TIEMPO[FECHA_MISMO_DIA_COMERCIAL]))
```

**Dependencias:**

- #Medidas[.Ventas (Venta) €]

### .Ventas (Venta sin IVA) A-1 €

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | #,0.00\ "€";-#,0.00\ "€";#,0.00\ "€" |

**Fórmula DAX**

```dax
CALCULATE(
    [.Ventas (Venta sin IVA) €],USERELATIONSHIP(PEDIDOS_DEVOS[ID_FECHA_DEVOL],V_DIM_TIEMPO[FECHA_MISMO_DIA_COMERCIAL]))
```

**Dependencias:**

- #Medidas[.Ventas (Venta sin IVA) €]

### .Ventas (Venta) Uds

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0 |

**Fórmula DAX**

```dax
CALCULATE(
	[Ventas: Unidades],
	'TIPO_MOVIMIENTO'[DESCRIPCION] IN { "VENTA" }
)
```

**Dependencias:**

- #Medidas[Ventas: Unidades]

### .Ventas (Venta) A-1 Uds

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0 |

**Fórmula DAX**

```dax
CALCULATE(
    [.Ventas (Venta) Uds],USERELATIONSHIP(PEDIDOS_DEVOS[ID_FECHA_DEVOL],V_DIM_TIEMPO[FECHA_MISMO_DIA_COMERCIAL]))
```

**Dependencias:**

- #Medidas[.Ventas (Venta) Uds]

### .Ventas (Devolución) Uds

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0 |

**Fórmula DAX**

```dax
CALCULATE(
	[Ventas: Unidades],
	'TIPO_MOVIMIENTO'[DESCRIPCION] IN { "DEVOLUCION" }
)
```

**Dependencias:**

- #Medidas[Ventas: Unidades]

### .Devolución Comercial Uds

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0 |

**Fórmula DAX**

```dax
CALCULATE(
    [.Ventas (Devolución) Uds],USERELATIONSHIP(PEDIDOS_DEVOS[ID_FECHA_DEVOL],V_DIM_TIEMPO[ID_FECHA]))
```

**Dependencias:**

- #Medidas[.Ventas (Devolución) Uds]

### .Devolución Comercial Uds A-1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0 |

**Fórmula DAX**

```dax
CALCULATE(
    [.Ventas (Devolución) Uds],USERELATIONSHIP(PEDIDOS_DEVOS[ID_FECHA_DEVOL],V_DIM_TIEMPO[FECHA_MISMO_DIA_COMERCIAL]))
```

**Dependencias:**

- #Medidas[.Ventas (Devolución) Uds]

### .PVP Medio sin IVA

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | #,0.00\ "€";-#,0.00\ "€";#,0.00\ "€" |

**Fórmula DAX**

```dax
DIVIDE([Ventas: Importe € sin impuesto], [Ventas: Unidades])
```

**Dependencias:**

- #Medidas[Ventas: Importe € sin impuesto]
- #Medidas[Ventas: Unidades]

### .Ventas (Neta Comercial) € sin IVA

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | #,0.00\ "€";-#,0.00\ "€";#,0.00\ "€" |

**Fórmula DAX**

```dax
[.Ventas (Venta sin IVA) €]+[.Devolución Comercial sin IVA]
```

**Dependencias:**

- #Medidas[.Ventas (Venta sin IVA) €]
- #Medidas[.Devolución Comercial sin IVA]

### .Ventas (Neta) € sin IVA

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | #,0.00\ "€";-#,0.00\ "€";#,0.00\ "€" |

**Fórmula DAX**

```dax
[.Ventas (Venta) €]+[.Ventas (Devolución sin IVA) €]
```

**Dependencias:**

- #Medidas[.Ventas (Venta) €]
- #Medidas[.Ventas (Devolución sin IVA) €]

## 4. Devoluciones (1)

Archivo de origen: `Devoluciones (1).Report/definition/reportExtensions.json`.

Índice de medidas:

- % SINT (tabla Medidas)
- Subpedidos_SINT (tabla Medidas)
- DCount_Subpedidos (tabla Medidas)
- %SINT acumulado año (tabla Medidas)
- .Cesta Media PVP (tabla #Medidas)
- .Cesta media Unidades (tabla #Medidas)
- .% Devolución (tabla #Medidas)
- .Ventas (Venta) € (tabla #Medidas)
- .Ventas (Devolución) € (tabla #Medidas)
- .PVP Medio (tabla #Medidas)
- .%SINT (uds) (tabla #Medidas)
- .% SINT (uds) A1 (tabla #Medidas)
- .%SINT (uds) YOY p.p. (tabla #Medidas)
- .YOY %FS p.p. (tabla #Medidas)
- .YOY Rotura % p.p. (tabla #Medidas)
- .Numero de Subpedidos Instant Delivery (tabla #Medidas)
- .% Instant Delivery (tabla #Medidas)
- .Numero de Subpedidos Instant Delivery A1 (tabla #Medidas)
- .% Instant Delivery A1 (tabla #Medidas)
- .% Instant Delivery YOY p.p. (tabla #Medidas)
- .Cesta Media Unidades A1 (tabla #Medidas)
- .YOY AOU (tabla #Medidas)
- .PVP Medio A1 (tabla #Medidas)
- .Cesta Media PVP A1 (tabla #Medidas)
- .YOY Cesta Media PVP (tabla #Medidas)
- .Numero de Subpedidos NO Instant Delivery (tabla #Medidas)
- .Saldo V2022 Venta € sin impuesto (tabla #Medidas)
- .Peso Saldo V2022 (tabla #Medidas)
- .Saldo V2021 Venta € sin impuesto (tabla #Medidas)
- .Peso Saldo V2021 (tabla #Medidas)
- .Numero de Pedidos Tienda (tabla #Medidas)
- .Numero de Pedidos Drop point (tabla #Medidas)
- .Numero de Pedidos Standard (tabla #Medidas)
- .Numero de Pedidos Express (tabla #Medidas)
- .Numero de Pedidos Otros (tabla #Medidas)
- .Numero de Pedidos SameDay (tabla #Medidas)
- .% Pedidos Drop point (tabla #Medidas)
- .% Pedidos Tienda (tabla #Medidas)
- .% Pedidos Standard (tabla #Medidas)
- .% Pedidos SameDay (tabla #Medidas)
- .% Pedidos Otros (tabla #Medidas)
- .% Pedidos Express (tabla #Medidas)
- .Venta Promo (tabla #Medidas)
- .Peso Venta Promo (EN PRUEBA) (tabla #Medidas)
- .Uds / SP (tabla #Medidas)
- .Numero de Pedidos sin FS (tabla #Medidas)
- .Ingreso/Pedido sin FS (tabla #Medidas)
- .Ingreso de Transporte (tabla #Medidas)
- .Excepción Filtro Tipo Origen UDS (tabla #Medidas)
- .Peso Tipo Origen UDS (tabla #Medidas)
- .Excepción Filtro Tipo Origen SP (tabla #Medidas)
- .Peso Tipo Origen SP (tabla #Medidas)
- .Numero de Subpedidos USA (tabla #Medidas)
- .Numero de Subpedidos LOGIS (tabla #Medidas)
- .%Subpedidos LOGIS (tabla #Medidas)
- .%Subpedidos USA (tabla #Medidas)
- .Numero de Unidades LOGIS (tabla #Medidas)
- .Numero de Unidades USA (tabla #Medidas)
- .%Unidades LOGIS (tabla #Medidas)
- .%Unidades USA (tabla #Medidas)
- .YOY uds/SP (tabla #Medidas)
- .Uds/SP A-1 (tabla #Medidas)
- .Unidades Trendyol (tabla #Medidas)
- .Numero de Unidades Trendyol (tabla #Medidas)
- .Numero de Unidades Web Propia (tabla #Medidas)
- .%Unidades Trendyol (tabla #Medidas)
- .%Unidades Web Propia (tabla #Medidas)
- .Venta Trendyol sin IVA (tabla #Medidas)
- .Venta Web Propia sin IVA (tabla #Medidas)
- .%Venta Trendyol sin IVA (tabla #Medidas)
- .%Venta Web Propia sin IVA (tabla #Medidas)
- .YOY PVP Medio (tabla #Medidas)
- .Excepción Filtro Tipo de Pago (tabla #Medidas)
- .Peso Tipo de Pago (tabla #Medidas)
- .Peso Tipo de Pago A-1 (tabla #Medidas)
- .Peso Tipo de Pago vs A-1 (tabla #Medidas)
- .% Devolución A-1 (tabla #Medidas)
- .Devolución Comercial (tabla #Medidas)
- .% Devolución Comercial (tabla #Medidas)
- .% Devolución Comercial A-1 (tabla #Medidas)
- .Devolución Comercial A-1 (tabla #Medidas)
- .YOY p.p. %Devolución (tabla #Medidas)
- .YOY p.p. %Devolución Comercial (tabla #Medidas)
- .Excepción Filtro Sección (tabla #Medidas)
- .Peso Sección (tabla #Medidas)
- .Peso Sección A-1 (tabla #Medidas)
- .YOY p.p. %Sección (tabla #Medidas)
- .Excepción Filtro Producto (tabla #Medidas)
- .Peso Producto (tabla #Medidas)
- .Peso Producto A-1 (tabla #Medidas)
- .YOY p.p. %Producto (tabla #Medidas)
- .Excepción Filtro Dispositivo (tabla #Medidas)
- .Peso Dispositivo (tabla #Medidas)
- .Peso Dispositivo A-1 (tabla #Medidas)
- .YOY p.p. %Dispositivo (tabla #Medidas)
- .Excepción Filtro Origen (tabla #Medidas)
- .Peso Origen (tabla #Medidas)
- .Peso Origen A-1 (tabla #Medidas)
- .YOY p.p. %Origen (tabla #Medidas)
- .Excepción Filtro Envío (tabla #Medidas)
- .Peso Envío (tabla #Medidas)
- .Peso Envío A-1 (tabla #Medidas)
- .YOY p.p. %Envío (tabla #Medidas)
- .Ventas (Devolución) € A-1 (tabla #Medidas)
- .YOY Ventas (Devolución) € (tabla #Medidas)
- .Ventas (Venta) € A-1 (tabla #Medidas)
- .YOY Ventas (Venta) € (tabla #Medidas)
- .Ventas (Venta) € -21d (tabla #Medidas)
- .Excepción Filtro Mercado (tabla #Medidas)
- .Peso Mercado (tabla #Medidas)
- .Peso Mercado A-1 (tabla #Medidas)
- .YOY p.p. %Mercado (tabla #Medidas)
- .Devolución Comercial estimada € (tabla #Medidas)
- .Devolución Financiera estimada € (tabla #Medidas)
- .Excepción Filtro Familia (tabla #Medidas)
- .Peso Familia (tabla #Medidas)
- .Peso Familia A-1 (tabla #Medidas)
- .YOY p.p. %Familia (tabla #Medidas)
- .Lag Devolución (días) (tabla #Medidas)
- .Ventas (Devolución) Uds (tabla #Medidas)
- .Devolución Comercial Uds (tabla #Medidas)
- .Venta Neta Comercial € (tabla #Medidas)
- .Ventas (Venta) Uds (tabla #Medidas)
- .Venta Neta Comercial Uds (tabla #Medidas)
- .PVP Medio Comercial (tabla #Medidas)
- .Devolución comercial A-1 procesada a misma fecha (tabla #Medidas)
- .% Devolución Comercial A-1 procesada a misma fecha (tabla #Medidas)
- .YOY p.p. %Devolución Comercial procesada a misma fecha (tabla #Medidas)
- .YOY Lag Devolución (días) (tabla #Medidas)
- .Lag Devolución (días) A-1 (tabla #Medidas)
- .Rango PVP (tabla #Medidas)
- .% Devolución Comercial Uds (tabla #Medidas)
- .Devolución Comercial Uds A-1 (tabla #Medidas)
- .Devolución comercial Uds A-1 procesada a misma fecha (tabla #Medidas)
- .% Devolución Comercial Uds A-1 (tabla #Medidas)
- .% Devolución Comercial Uds A-1 procesada a misma fecha (tabla #Medidas)
- .YOY p.p. %Devolución Comercial Uds procesada a misma fecha (tabla #Medidas)
- .YOY p.p. %Devolución Comercial Uds (tabla #Medidas)
- .Ventas (Devolución) € A-1 Fecha Devol (tabla #Medidas)
- .Devolución € Fecha Devol (tabla #Medidas)
- .Ventas (Venta) € Excepción Filtro Fecha (tabla #Medidas)
- .Ventas (Devolución) € sin IVA (tabla #Medidas)
- .Devolución Comercial sin IVA (tabla #Medidas)
- .% Devolución Comercial sin IVA (tabla #Medidas)
- .(-) Ventas (Devolución) € Excepción Filtro Fecha (tabla #Medidas)
- .Ventas (Venta) € A-1 Excepción Filtro Fecha (tabla #Medidas)
- .Venta € Fecha Devol (tabla #Medidas)
- .(-) Ventas (Devolución) € A-1 2 (tabla #Medidas)
- .Devolución € A-1 Fecha Devol Proyectado (tabla #Medidas)
- .Venta € A-1 Fecha Devol (tabla #Medidas)
- .Devolución € A-1 Fecha Devol (tabla #Medidas)
- .Var Venta € Fecha Devol (tabla #Medidas)
- .Var Devolución € Fecha Devol (tabla #Medidas)
- .ConteoPorRango (tabla #Medidas)
- .Excepción Filtro Canal (tabla #Medidas)
- .Peso Canal (tabla #Medidas)
- .Peso Canal A-1 (tabla #Medidas)
- .YOY p.p. %Canal (tabla #Medidas)
- .PESO CANAL % V2 (tabla #Medidas)

### % SINT

| Campo | Valor |
|---|---|
| Tabla | Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
DIVIDE(Medidas[Subpedidos_SINT], [DCount_Subpedidos])
```

**Dependencias:**

- Medidas[Subpedidos_SINT]
- Medidas[DCount_Subpedidos]

### Subpedidos_SINT

| Campo | Valor |
|---|---|
| Tabla | Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
CALCULATE(
    DISTINCTCOUNT(PEDIDOS_DEVOS[ID_SUBPEDIDO]),
    FILTER('TIPO_ORIGEN', TIPO_ORIGEN[TIPO_ORIGEN] = "SINT (TIENDA)")
)
```

### DCount_Subpedidos

| Campo | Valor |
|---|---|
| Tabla | Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
DISTINCTCOUNT(PEDIDOS_DEVOS[ID_SUBPEDIDO])
```

### %SINT acumulado año

| Campo | Valor |
|---|---|
| Tabla | Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
CALCULATE(
    [% SINT],
    ALL(TIEMPO[NumeroSemana])
)
```

**Dependencias:**

- Medidas[% SINT]

### .Cesta Media PVP

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | #,0.00\ "€";-#,0.00\ "€";#,0.00\ "€" |

**Fórmula DAX**

```dax
DIVIDE([Ventas: Importe €], [Numero de Pedidos])
```

**Dependencias:**

- #Medidas[Ventas: Importe €]
- #Medidas[Numero de Pedidos]

### .Cesta media Unidades

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.00 |

**Fórmula DAX**

```dax
DIVIDE(SUM('PEDIDOS_DEVOS'[UNIDADES]), [Numero de Pedidos])
```

**Dependencias:**

- #Medidas[Numero de Pedidos]

### .% Devolución

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
DIVIDE(
	-[.Ventas (Devolución) €],
	[.Ventas (Venta) €]
)
```

**Dependencias:**

- #Medidas[.Ventas (Devolución) €]
- #Medidas[.Ventas (Venta) €]

### .Ventas (Venta) €

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | #,0.00\ "€";-#,0.00\ "€";#,0.00\ "€" |

**Fórmula DAX**

```dax
CALCULATE(
	[Ventas: Importe €],
	'TIPO_MOVIMIENTO'[DESCRIPCION] IN { "VENTA" }
)
```

**Dependencias:**

- #Medidas[Ventas: Importe €]

### .Ventas (Devolución) €

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | #,0\ "€";-#,0\ "€";#,0\ "€" |

**Fórmula DAX**

```dax
CALCULATE(
	[Ventas: Importe €],
	'TIPO_MOVIMIENTO'[DESCRIPCION] IN { "DEVOLUCION" }
)
```

**Dependencias:**

- #Medidas[Ventas: Importe €]

### .PVP Medio

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | #,0.00\ "€";-#,0.00\ "€";#,0.00\ "€" |

**Fórmula DAX**

```dax
DIVIDE([Ventas: Importe €], [Ventas: Unidades])
```

**Dependencias:**

- #Medidas[Ventas: Importe €]
- #Medidas[Ventas: Unidades]

### .%SINT (uds)

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.00\ %;-0.00\ %;0.00\ % |

**Fórmula DAX**

```dax
DIVIDE([Ventas: Unidades Sint], [Ventas: Unidades])
```

**Dependencias:**

- #Medidas[Ventas: Unidades Sint]
- #Medidas[Ventas: Unidades]

### .% SINT (uds) A1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.00\ %;-0.00\ %;0.00\ % |

**Fórmula DAX**

```dax
DIVIDE(
	[Ventas: Unidades Sint mmdd com A1],
	[Ventas: Unidades mmdd com A1]
)
```

**Dependencias:**

- #Medidas[Ventas: Unidades Sint mmdd com A1]
- #Medidas[Ventas: Unidades mmdd com A1]

### .%SINT (uds) YOY p.p.

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
[.%SINT (uds)] - [.% SINT (uds) A1]
```

**Dependencias:**

- #Medidas[.%SINT (uds)]
- #Medidas[.% SINT (uds) A1]

### .YOY %FS p.p.

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
[Porcentaje de Pedidos con Freeshiping %] - [Porcentaje de Pedidos con Freeshiping % mmdd com A1]
```

**Dependencias:**

- #Medidas[Porcentaje de Pedidos con Freeshiping %]
- #Medidas[Porcentaje de Pedidos con Freeshiping % mmdd com A1]

### .YOY Rotura % p.p.

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
[Rotura %] - [Rotura % A1]
```

**Dependencias:**

- #Medidas[Rotura %]
- #Medidas[Rotura % A1]

### .Numero de Subpedidos Instant Delivery

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
CALCULATE(
	[Numero de Subpedidos],
	'TIPO ENVIO'[TIPO_ENVIO_SUBPEDIDO] IN { "Instant Delivery" }
)
```

**Dependencias:**

- #Medidas[Numero de Subpedidos]

### .% Instant Delivery

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.00\ %;-0.00\ %;0.00\ % |

**Fórmula DAX**

```dax
DIVIDE([.Numero de Subpedidos Instant Delivery], [Numero de Subpedidos])
```

**Dependencias:**

- #Medidas[.Numero de Subpedidos Instant Delivery]
- #Medidas[Numero de Subpedidos]

### .Numero de Subpedidos Instant Delivery A1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
CALCULATE(
	[Numero de Subpedidos mmdd com A1],
	'TIPO ENVIO'[TIPO_ENVIO_SUBPEDIDO] IN { "Instant Delivery" }
)
```

**Dependencias:**

- #Medidas[Numero de Subpedidos mmdd com A1]

### .% Instant Delivery A1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.00\ %;-0.00\ %;0.00\ % |

**Fórmula DAX**

```dax
DIVIDE(
	[.Numero de Subpedidos Instant Delivery A1],
	[Numero de Subpedidos mmdd com A1]
)
```

**Dependencias:**

- #Medidas[.Numero de Subpedidos Instant Delivery A1]
- #Medidas[Numero de Subpedidos mmdd com A1]

### .% Instant Delivery YOY p.p.

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.00\ %;-0.00\ %;0.00\ % |

**Fórmula DAX**

```dax
[.% Instant Delivery] - [.% Instant Delivery A1]
```

**Dependencias:**

- #Medidas[.% Instant Delivery]
- #Medidas[.% Instant Delivery A1]

### .Cesta Media Unidades A1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.00 |

**Fórmula DAX**

```dax
DIVIDE([Ventas: Unidades mmdd com A1], [Numero de Pedidos A1])
```

**Dependencias:**

- #Medidas[Ventas: Unidades mmdd com A1]
- #Medidas[Numero de Pedidos A1]

### .YOY AOU

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.00 |

**Fórmula DAX**

```dax
[.Cesta media Unidades] - [.Cesta Media Unidades A1]
```

**Dependencias:**

- #Medidas[.Cesta media Unidades]
- #Medidas[.Cesta Media Unidades A1]

### .PVP Medio A1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | #,0.00\ "€";-#,0.00\ "€";#,0.00\ "€" |

**Fórmula DAX**

```dax
DIVIDE([Ventas: Importe € mmdd com A1], [Ventas: Unidades mmdd com A1])
```

**Dependencias:**

- #Medidas[Ventas: Importe € mmdd com A1]
- #Medidas[Ventas: Unidades mmdd com A1]

### .Cesta Media PVP A1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | #,0.00\ "€";-#,0.00\ "€";#,0.00\ "€" |

**Fórmula DAX**

```dax
DIVIDE([Ventas: Importe € mmdd com A1], [Numero de Pedidos A1])
```

**Dependencias:**

- #Medidas[Ventas: Importe € mmdd com A1]
- #Medidas[Numero de Pedidos A1]

### .YOY Cesta Media PVP

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
VAR __BASELINE_VALUE = [.Cesta media PVP A1]
VAR __VALUE_TO_COMPARE = [.Cesta Media PVP]
RETURN
	IF(
		NOT ISBLANK(__VALUE_TO_COMPARE),
		DIVIDE(__VALUE_TO_COMPARE - __BASELINE_VALUE, __BASELINE_VALUE)
	)
```

**Dependencias:**

- #Medidas[.Cesta Media PVP A1]
- #Medidas[.Cesta Media PVP]

### .Numero de Subpedidos NO Instant Delivery

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
[Numero de Subpedidos] - [.Numero de Subpedidos Instant Delivery]
```

**Dependencias:**

- #Medidas[Numero de Subpedidos]
- #Medidas[.Numero de Subpedidos Instant Delivery]

### .Saldo V2022 Venta € sin impuesto

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
CALCULATE(
	[Ventas: Importe € sin impuesto],
	'ARTICULO_MCC'[CAMPAIGN] IN { "V2022" }
)
```

**Dependencias:**

- #Medidas[Ventas: Importe € sin impuesto]

### .Peso Saldo V2022

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.00\ %;-0.00\ %;0.00\ % |

**Fórmula DAX**

```dax
DIVIDE(
	[.Saldo V2022 Venta € sin impuesto],
	[Ventas: Importe € sin impuesto]
)
```

**Dependencias:**

- #Medidas[.Saldo V2022 Venta € sin impuesto]
- #Medidas[Ventas: Importe € sin impuesto]

### .Saldo V2021 Venta € sin impuesto

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
CALCULATE(
	[Ventas: Importe € sin impuesto],
	'ARTICULO_MCC'[CAMPAIGN] IN { "V2021" }
)
```

**Dependencias:**

- #Medidas[Ventas: Importe € sin impuesto]

### .Peso Saldo V2021

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.00\ %;-0.00\ %;0.00\ % |

**Fórmula DAX**

```dax
DIVIDE(
	[.Saldo V2021 Venta € sin impuesto],
	[Ventas: Importe € sin impuesto]
)
```

**Dependencias:**

- #Medidas[.Saldo V2021 Venta € sin impuesto]
- #Medidas[Ventas: Importe € sin impuesto]

### .Numero de Pedidos Tienda

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
CALCULATE(
	[Numero de Pedidos],
	'TIPO ENVIO'[TIPO_ENVIO_PEDIDO] IN { "Tienda" }
)
```

**Dependencias:**

- #Medidas[Numero de Pedidos]

### .Numero de Pedidos Drop point

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
CALCULATE(
	[Numero de Pedidos],
	'TIPO ENVIO'[TIPO_ENVIO_PEDIDO] IN { "Drop point" }
)
```

**Dependencias:**

- #Medidas[Numero de Pedidos]

### .Numero de Pedidos Standard

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
CALCULATE(
	[Numero de Pedidos],
	'TIPO ENVIO'[TIPO_ENVIO_PEDIDO] IN { "Standard" }
)
```

**Dependencias:**

- #Medidas[Numero de Pedidos]

### .Numero de Pedidos Express

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
CALCULATE(
	[Numero de Pedidos],
	'TIPO ENVIO'[TIPO_ENVIO_PEDIDO] IN { "Express" }
)
```

**Dependencias:**

- #Medidas[Numero de Pedidos]

### .Numero de Pedidos Otros

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
CALCULATE(
	[Numero de Pedidos],
	'TIPO ENVIO'[TIPO_ENVIO_PEDIDO] IN { "Otros" }
)
```

**Dependencias:**

- #Medidas[Numero de Pedidos]

### .Numero de Pedidos SameDay

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
CALCULATE(
	[Numero de Pedidos],
	'TIPO ENVIO'[TIPO_ENVIO_PEDIDO] IN { "SameDay" }
)
```

**Dependencias:**

- #Medidas[Numero de Pedidos]

### .% Pedidos Drop point

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.00\ %;-0.00\ %;0.00\ % |

**Fórmula DAX**

```dax
DIVIDE([.Numero de Pedidos Drop point], [Numero de Pedidos])
```

**Dependencias:**

- #Medidas[.Numero de Pedidos Drop point]
- #Medidas[Numero de Pedidos]

### .% Pedidos Tienda

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.00\ %;-0.00\ %;0.00\ % |

**Fórmula DAX**

```dax
DIVIDE([.Numero de Pedidos Tienda], [Numero de Pedidos])
```

**Dependencias:**

- #Medidas[.Numero de Pedidos Tienda]
- #Medidas[Numero de Pedidos]

### .% Pedidos Standard

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.00\ %;-0.00\ %;0.00\ % |

**Fórmula DAX**

```dax
DIVIDE([.Numero de Pedidos Standard], [Numero de Pedidos])
```

**Dependencias:**

- #Medidas[.Numero de Pedidos Standard]
- #Medidas[Numero de Pedidos]

### .% Pedidos SameDay

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.00\ %;-0.00\ %;0.00\ % |

**Fórmula DAX**

```dax
DIVIDE([.Numero de Pedidos SameDay], [Numero de Pedidos])
```

**Dependencias:**

- #Medidas[.Numero de Pedidos SameDay]
- #Medidas[Numero de Pedidos]

### .% Pedidos Otros

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.00\ %;-0.00\ %;0.00\ % |

**Fórmula DAX**

```dax
DIVIDE([.Numero de Pedidos Otros], [Numero de Pedidos])
```

**Dependencias:**

- #Medidas[.Numero de Pedidos Otros]
- #Medidas[Numero de Pedidos]

### .% Pedidos Express

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.00\ %;-0.00\ %;0.00\ % |

**Fórmula DAX**

```dax
DIVIDE([.Numero de Pedidos Express], [Numero de Pedidos])
```

**Dependencias:**

- #Medidas[.Numero de Pedidos Express]
- #Medidas[Numero de Pedidos]

### .Venta Promo

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
CALCULATE(
	[Ventas: Importe € sin impuesto],
	'PEDIDOS_DEVOS'[PROMOCION] IN { "Promocionado" }
)
```

**Dependencias:**

- #Medidas[Ventas: Importe € sin impuesto]

### .Peso Venta Promo (EN PRUEBA)

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.00\ %;-0.00\ %;0.00\ % |

**Fórmula DAX**

```dax
DIVIDE([.Venta Promo], [Ventas: Importe € sin impuesto])
```

**Dependencias:**

- #Medidas[.Venta Promo]
- #Medidas[Ventas: Importe € sin impuesto]

### .Uds / SP

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.00 |

**Fórmula DAX**

```dax
DIVIDE([Ventas: Unidades], [Numero de Subpedidos])
```

**Dependencias:**

- #Medidas[Ventas: Unidades]
- #Medidas[Numero de Subpedidos]

### .Numero de Pedidos sin FS

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
[Numero de Pedidos]-[Numero de Pedidos con FreeShiping]
```

**Dependencias:**

- #Medidas[Numero de Pedidos]
- #Medidas[Numero de Pedidos con FreeShiping]

### .Ingreso/Pedido sin FS

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.00 |

**Fórmula DAX**

```dax
'#Medidas'[Ingreso Transporte €]/[.Numero de Pedidos sin FS]
```

**Dependencias:**

- #Medidas[Ingreso Transporte €]
- #Medidas[.Numero de Pedidos sin FS]

### .Ingreso de Transporte

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.00 |

**Fórmula DAX**

```dax
SUM(PEDIDOS_DEVOS[INGRESO_TRANSPORTE])
```

### .Excepción Filtro Tipo Origen UDS

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
CALCULATE(
    [Ventas: Unidades],
    ALL(TIPO_ORIGEN[NOMBRE_ALMACEN])
)
```

**Dependencias:**

- #Medidas[Ventas: Unidades]

### .Peso Tipo Origen UDS

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
DIVIDE([Ventas: Unidades],'#Medidas'[.Excepción Filtro Tipo Origen UDS],0)
```

**Dependencias:**

- #Medidas[Ventas: Unidades]
- #Medidas[.Excepción Filtro Tipo Origen UDS]

### .Excepción Filtro Tipo Origen SP

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
CALCULATE(
    [Numero de Subpedidos],
    ALL(TIPO_ORIGEN[NOMBRE_ALMACEN])
)
```

**Dependencias:**

- #Medidas[Numero de Subpedidos]

### .Peso Tipo Origen SP

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
DIVIDE([Numero de Subpedidos],'#Medidas'[.Excepción Filtro Tipo Origen SP],0)
```

**Dependencias:**

- #Medidas[Numero de Subpedidos]
- #Medidas[.Excepción Filtro Tipo Origen SP]

### .Numero de Subpedidos USA

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
CALCULATE(
	[Numero de Subpedidos],
	'TIPO_ORIGEN'[NOMBRE_ALMACEN] IN { "USA" }
)
```

**Dependencias:**

- #Medidas[Numero de Subpedidos]

### .Numero de Subpedidos LOGIS

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
CALCULATE(
	[Numero de Subpedidos],
	'TIPO_ORIGEN'[NOMBRE_ALMACEN] IN { "LOGIS" }
)
```

**Dependencias:**

- #Medidas[Numero de Subpedidos]

### .%Subpedidos LOGIS

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
DIVIDE([.Numero de Subpedidos LOGIS],[Numero de Subpedidos],0)
```

**Dependencias:**

- #Medidas[.Numero de Subpedidos LOGIS]
- #Medidas[Numero de Subpedidos]

### .%Subpedidos USA

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
DIVIDE([.Numero de Subpedidos USA],[Numero de Subpedidos],0)
```

**Dependencias:**

- #Medidas[.Numero de Subpedidos USA]
- #Medidas[Numero de Subpedidos]

### .Numero de Unidades LOGIS

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.00\ %;-0.00\ %;0.00\ % |

**Fórmula DAX**

```dax
CALCULATE(
	[Ventas: Unidades],
	'TIPO_ORIGEN'[NOMBRE_ALMACEN] IN { "LOGIS" }
)
```

**Dependencias:**

- #Medidas[Ventas: Unidades]

### .Numero de Unidades USA

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
CALCULATE(
	[Ventas: Unidades],
	'TIPO_ORIGEN'[NOMBRE_ALMACEN] IN { "USA" }
)
```

**Dependencias:**

- #Medidas[Ventas: Unidades]

### .%Unidades LOGIS

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
DIVIDE([.Numero de Unidades LOGIS],[Ventas: Unidades],0)
```

**Dependencias:**

- #Medidas[.Numero de Unidades LOGIS]
- #Medidas[Ventas: Unidades]

### .%Unidades USA

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
DIVIDE([.Numero de Unidades USA],[Ventas: Unidades],0)
```

**Dependencias:**

- #Medidas[.Numero de Unidades USA]
- #Medidas[Ventas: Unidades]

### .YOY uds/SP

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.00 |

**Fórmula DAX**

```dax
[Unidades medias por Subpedido]-[.Uds/SP A-1]
```

**Dependencias:**

- #Medidas[Unidades medias por Subpedido]
- #Medidas[.Uds/SP A-1]

### .Uds/SP A-1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.00 |

**Fórmula DAX**

```dax
[Ventas: Unidades mmdd com A1]/[Numero de Subpedidos mmdd com A1]
```

**Dependencias:**

- #Medidas[Ventas: Unidades mmdd com A1]
- #Medidas[Numero de Subpedidos mmdd com A1]

### .Unidades Trendyol

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
DIVIDE
```

### .Numero de Unidades Trendyol

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
CALCULATE(
	[Ventas: Unidades],
	'LOCALIZACION'[CANAL_VENTA] IN { "Trendyol" }
)
```

**Dependencias:**

- #Medidas[Ventas: Unidades]

### .Numero de Unidades Web Propia

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
CALCULATE(
	[Ventas: Unidades],
	'LOCALIZACION'[CANAL_VENTA] IN { "Web Propia" }
)
```

**Dependencias:**

- #Medidas[Ventas: Unidades]

### .%Unidades Trendyol

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
DIVIDE([.Numero de Unidades Trendyol],[Ventas: Unidades],0)
```

**Dependencias:**

- #Medidas[.Numero de Unidades Trendyol]
- #Medidas[Ventas: Unidades]

### .%Unidades Web Propia

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
DIVIDE([.Numero de Unidades Web Propia],[Ventas: Unidades],0)
```

**Dependencias:**

- #Medidas[.Numero de Unidades Web Propia]
- #Medidas[Ventas: Unidades]

### .Venta Trendyol sin IVA

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
CALCULATE(
	[Ventas: Importe € sin impuesto],
	'LOCALIZACION'[CANAL_VENTA] IN { "Trendyol" }
)
```

**Dependencias:**

- #Medidas[Ventas: Importe € sin impuesto]

### .Venta Web Propia sin IVA

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
CALCULATE(
	[Ventas: Importe € sin impuesto],
	'LOCALIZACION'[CANAL_VENTA] IN { "Web Propia" }
)
```

**Dependencias:**

- #Medidas[Ventas: Importe € sin impuesto]

### .%Venta Trendyol sin IVA

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
DIVIDE([.Venta Trendyol sin IVA],[Ventas: Importe € sin impuesto],0)
```

**Dependencias:**

- #Medidas[.Venta Trendyol sin IVA]
- #Medidas[Ventas: Importe € sin impuesto]

### .%Venta Web Propia sin IVA

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
DIVIDE([.Venta Web Propia sin IVA],[Ventas: Importe € sin impuesto],0)
```

**Dependencias:**

- #Medidas[.Venta Web Propia sin IVA]
- #Medidas[Ventas: Importe € sin impuesto]

### .YOY PVP Medio

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
VAR __BASELINE_VALUE = [.PVP Medio A1]
VAR __VALUE_TO_COMPARE = [.PVP Medio]
RETURN
	IF(
		NOT ISBLANK(__VALUE_TO_COMPARE),
		DIVIDE(__VALUE_TO_COMPARE - __BASELINE_VALUE, __BASELINE_VALUE)
	)
```

**Dependencias:**

- #Medidas[.PVP Medio A1]
- #Medidas[.PVP Medio]

### .Excepción Filtro Tipo de Pago

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
CALCULATE(
    [Ventas: Importe €],
    ALL(TIPO_PAGO[TIPO_PAGO])
)
```

**Dependencias:**

- #Medidas[Ventas: Importe €]

### .Peso Tipo de Pago

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
DIVIDE([Ventas: Importe €],'#Medidas'[.Excepción Filtro Tipo de Pago],0)
```

**Dependencias:**

- #Medidas[Ventas: Importe €]
- #Medidas[.Excepción Filtro Tipo de Pago]

### .Peso Tipo de Pago A-1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
CALCULATE([.Peso Tipo de Pago],
USERELATIONSHIP(V_DIM_TIEMPO[FECHA_MISMO_DIA_COMERCIAL],PEDIDOS_DEVOS[ID_FECHA]))
```

**Dependencias:**

- #Medidas[.Peso Tipo de Pago]

### .Peso Tipo de Pago vs A-1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
ROUND(CALCULATE(
    ([.Peso Tipo de Pago]-[.Peso Tipo de Pago A-1])*100),
1)
```

**Dependencias:**

- #Medidas[.Peso Tipo de Pago]
- #Medidas[.Peso Tipo de Pago A-1]

### .% Devolución A-1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
CALCULATE(
    '#Medidas'[.% Devolución],USERELATIONSHIP(V_DIM_TIEMPO[FECHA_MISMO_DIA_COMERCIAL],PEDIDOS_DEVOS[ID_FECHA]))
```

**Dependencias:**

- #Medidas[.% Devolución]

### .Devolución Comercial

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | #,0.00\ "€";-#,0.00\ "€";#,0.00\ "€" |

**Fórmula DAX**

```dax
CALCULATE(
    [.Ventas (Devolución) €],USERELATIONSHIP(PEDIDOS_DEVOS[ID_FECHA_DEVOL],V_DIM_TIEMPO[ID_FECHA]))
```

**Dependencias:**

- #Medidas[.Ventas (Devolución) €]

### .% Devolución Comercial

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
-DIVIDE('#Medidas'[.Devolución Comercial],[Ventas: Importe €])
```

**Dependencias:**

- #Medidas[.Devolución Comercial]
- #Medidas[Ventas: Importe €]

### .% Devolución Comercial A-1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
-DIVIDE(
    '#Medidas'[.Devolución Comercial A-1],
    [Ventas: Importe € mmdd com A1])
```

**Dependencias:**

- #Medidas[.Devolución Comercial A-1]
- #Medidas[Ventas: Importe € mmdd com A1]

### .Devolución Comercial A-1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | #,0.00\ "€";-#,0.00\ "€";#,0.00\ "€" |

**Fórmula DAX**

```dax
CALCULATE(
    [.Ventas (Devolución) €],USERELATIONSHIP(PEDIDOS_DEVOS[ID_FECHA_DEVOL],V_DIM_TIEMPO[FECHA_MISMO_DIA_COMERCIAL]))
```

**Dependencias:**

- #Medidas[.Ventas (Devolución) €]

### .YOY p.p. %Devolución

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0 |

**Fórmula DAX**

```dax
ROUND(CALCULATE(
    ('#Medidas'[.% Devolución]-'#Medidas'[.% Devolución A-1])*100),
1)
```

**Dependencias:**

- #Medidas[.% Devolución]
- #Medidas[.% Devolución A-1]

### .YOY p.p. %Devolución Comercial

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
ROUND(CALCULATE(
    ('#Medidas'[.% Devolución Comercial]-'#Medidas'[.% Devolución Comercial A-1])*100),
1)
```

**Dependencias:**

- #Medidas[.% Devolución Comercial]
- #Medidas[.% Devolución Comercial A-1]

### .Excepción Filtro Sección

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
CALCULATE(
    [Ventas: Importe €],
    ALL(ARTICULO_MCC[SECTION])
)
```

**Dependencias:**

- #Medidas[Ventas: Importe €]

### .Peso Sección

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
DIVIDE([Ventas: Importe €],'#Medidas'[.Excepción Filtro Sección],0)
```

**Dependencias:**

- #Medidas[Ventas: Importe €]
- #Medidas[.Excepción Filtro Sección]

### .Peso Sección A-1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
CALCULATE([.Peso Sección],
USERELATIONSHIP(V_DIM_TIEMPO[FECHA_MISMO_DIA_COMERCIAL],PEDIDOS_DEVOS[ID_FECHA]))
```

**Dependencias:**

- #Medidas[.Peso Sección]

### .YOY p.p. %Sección

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
ROUND(CALCULATE(
    ([.Peso Sección]-[.Peso Sección A-1])*100),
1)
```

**Dependencias:**

- #Medidas[.Peso Sección]
- #Medidas[.Peso Sección A-1]

### .Excepción Filtro Producto

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
CALCULATE(
    [Ventas: Importe €],
    ALL(ARTICULO_MCC[PRODUCT])
)
```

**Dependencias:**

- #Medidas[Ventas: Importe €]

### .Peso Producto

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
DIVIDE([Ventas: Importe €],'#Medidas'[.Excepción Filtro Producto],0)
```

**Dependencias:**

- #Medidas[Ventas: Importe €]
- #Medidas[.Excepción Filtro Producto]

### .Peso Producto A-1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
CALCULATE([.Peso Producto],
USERELATIONSHIP(V_DIM_TIEMPO[FECHA_MISMO_DIA_COMERCIAL],PEDIDOS_DEVOS[ID_FECHA]))
```

**Dependencias:**

- #Medidas[.Peso Producto]

### .YOY p.p. %Producto

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
ROUND(CALCULATE(
    ([.Peso Producto]-[.Peso Producto A-1])*100),
1)
```

**Dependencias:**

- #Medidas[.Peso Producto]
- #Medidas[.Peso Producto A-1]

### .Excepción Filtro Dispositivo

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
CALCULATE(
    [Ventas: Importe €],
    ALL(DISPOSITIVO[DESCRIPCION]))-CALCULATE(
    [Ventas: Importe €],DISPOSITIVO[DESCRIPCION]="Aplicación Tienda")
```

**Dependencias:**

- #Medidas[Ventas: Importe €]

### .Peso Dispositivo

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
DIVIDE([Ventas: Importe €],'#Medidas'[.Excepción Filtro Dispositivo],0)
```

**Dependencias:**

- #Medidas[Ventas: Importe €]
- #Medidas[.Excepción Filtro Dispositivo]

### .Peso Dispositivo A-1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
CALCULATE([.Peso Dispositivo],
USERELATIONSHIP(V_DIM_TIEMPO[FECHA_MISMO_DIA_COMERCIAL],PEDIDOS_DEVOS[ID_FECHA]))
```

**Dependencias:**

- #Medidas[.Peso Dispositivo]

### .YOY p.p. %Dispositivo

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
ROUND(CALCULATE(
    ([.Peso Dispositivo]-[.Peso Dispositivo A-1])*100),
1)
```

**Dependencias:**

- #Medidas[.Peso Dispositivo]
- #Medidas[.Peso Dispositivo A-1]

### .Excepción Filtro Origen

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
CALCULATE(
    [Ventas: Importe €],
    ALL(TIPO_ORIGEN[TIPO_ORIGEN])
)-CALCULATE([Ventas: Importe €],TIPO_ORIGEN[TIPO_ORIGEN]="SINT +")
```

**Dependencias:**

- #Medidas[Ventas: Importe €]

### .Peso Origen

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
DIVIDE([Ventas: Importe €],'#Medidas'[.Excepción Filtro Origen],0)
```

**Dependencias:**

- #Medidas[Ventas: Importe €]
- #Medidas[.Excepción Filtro Origen]

### .Peso Origen A-1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
CALCULATE([.Peso Origen],
USERELATIONSHIP(V_DIM_TIEMPO[FECHA_MISMO_DIA_COMERCIAL],PEDIDOS_DEVOS[ID_FECHA]))
```

**Dependencias:**

- #Medidas[.Peso Origen]

### .YOY p.p. %Origen

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
ROUND(CALCULATE(
    ([.Peso Origen]-[.Peso Origen A-1])*100),
1)
```

**Dependencias:**

- #Medidas[.Peso Origen]
- #Medidas[.Peso Origen A-1]

### .Excepción Filtro Envío

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
CALCULATE(
    [Ventas: Importe €],
    ALL('TIPO ENVIO'[TIPO_ENVIO_PEDIDO])
)
```

**Dependencias:**

- #Medidas[Ventas: Importe €]

### .Peso Envío

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
DIVIDE([Ventas: Importe €],'#Medidas'[.Excepción Filtro Envío],0)
```

**Dependencias:**

- #Medidas[Ventas: Importe €]
- #Medidas[.Excepción Filtro Envío]

### .Peso Envío A-1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
CALCULATE([.Peso Envío],
USERELATIONSHIP(V_DIM_TIEMPO[FECHA_MISMO_DIA_COMERCIAL],PEDIDOS_DEVOS[ID_FECHA]))
```

**Dependencias:**

- #Medidas[.Peso Envío]

### .YOY p.p. %Envío

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
ROUND(CALCULATE(
    ([.Peso Envío]-[.Peso Envío A-1])*100),
1)
```

**Dependencias:**

- #Medidas[.Peso Envío]
- #Medidas[.Peso Envío A-1]

### .Ventas (Devolución) € A-1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | #,0 |

**Fórmula DAX**

```dax
CALCULATE([.Ventas (Devolución) €],
USERELATIONSHIP(V_DIM_TIEMPO[FECHA_MISMO_DIA_COMERCIAL],PEDIDOS_DEVOS[ID_FECHA]))
```

**Dependencias:**

- #Medidas[.Ventas (Devolución) €]

### .YOY Ventas (Devolución) €

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
CALCULATE(
DIVIDE([.Ventas (Devolución) €], [.Ventas (Devolución) € A-1])-1)
```

**Dependencias:**

- #Medidas[.Ventas (Devolución) €]
- #Medidas[.Ventas (Devolución) € A-1]

### .Ventas (Venta) € A-1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | #,0.00\ "€";-#,0.00\ "€";#,0.00\ "€" |

**Fórmula DAX**

```dax
CALCULATE([.Ventas (Venta) €],
USERELATIONSHIP(V_DIM_TIEMPO[FECHA_MISMO_DIA_COMERCIAL],PEDIDOS_DEVOS[ID_FECHA]))
```

**Dependencias:**

- #Medidas[.Ventas (Venta) €]

### .YOY Ventas (Venta) €

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
CALCULATE(
DIVIDE([.Ventas (Venta) €], [.Ventas (Venta) € A-1])-1)
```

**Dependencias:**

- #Medidas[.Ventas (Venta) €]
- #Medidas[.Ventas (Venta) € A-1]

### .Ventas (Venta) € -21d

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | #,0.00\ "€";-#,0.00\ "€";#,0.00\ "€" |

**Fórmula DAX**

```dax
CALCULATE(
    [.Ventas (Venta) €],
    USERELATIONSHIP(V_DIM_TIEMPO[ID_FECHA],PEDIDOS_DEVOS[ID_FECHA_DEVOL])
)
```

**Dependencias:**

- #Medidas[.Ventas (Venta) €]

### .Excepción Filtro Mercado

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
CALCULATE(
    [Ventas: Importe €],
    ALL(PAIS[DESCRIPCION])
)
```

**Dependencias:**

- #Medidas[Ventas: Importe €]

### .Peso Mercado

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
DIVIDE([Ventas: Importe €],'#Medidas'[.Excepción Filtro Mercado],0)
```

**Dependencias:**

- #Medidas[Ventas: Importe €]
- #Medidas[.Excepción Filtro Mercado]

### .Peso Mercado A-1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
CALCULATE([.Peso Mercado],
USERELATIONSHIP(V_DIM_TIEMPO[FECHA_MISMO_DIA_COMERCIAL],PEDIDOS_DEVOS[ID_FECHA]))
```

**Dependencias:**

- #Medidas[.Peso Mercado]

### .YOY p.p. %Mercado

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
ROUND(CALCULATE(
    ([.Peso Mercado]-[.Peso Mercado A-1])*100),
1)
```

**Dependencias:**

- #Medidas[.Peso Mercado]
- #Medidas[.Peso Mercado A-1]

### .Devolución Comercial estimada €

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | #,0.00\ "€";-#,0.00\ "€";#,0.00\ "€" |

**Fórmula DAX**

```dax
-CALCULATE(
([Ventas: Importe €]*'#Medidas'[.% Devolución Comercial A-1])
)
```

**Dependencias:**

- #Medidas[Ventas: Importe €]
- #Medidas[.% Devolución Comercial A-1]

### .Devolución Financiera estimada €

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
CALCULATE(
'#Medidas'[.Devolución Comercial estimada €],USERELATIONSHIP(PEDIDOS_DEVOS[ID_FECHA_DEVOL],V_DIM_TIEMPO[ID_FECHA])
)
```

**Dependencias:**

- #Medidas[.Devolución Comercial estimada €]

### .Excepción Filtro Familia

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
CALCULATE(
    [Ventas: Importe €],
    ALL(ARTICULO_MCC[FAMILY])
)
```

**Dependencias:**

- #Medidas[Ventas: Importe €]

### .Peso Familia

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
DIVIDE([Ventas: Importe €],'#Medidas'[.Excepción Filtro Familia],0)
```

**Dependencias:**

- #Medidas[Ventas: Importe €]
- #Medidas[.Excepción Filtro Familia]

### .Peso Familia A-1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
CALCULATE([.Peso Familia],
USERELATIONSHIP(V_DIM_TIEMPO[FECHA_MISMO_DIA_COMERCIAL],PEDIDOS_DEVOS[ID_FECHA]))
```

**Dependencias:**

- #Medidas[.Peso Familia]

### .YOY p.p. %Familia

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
ROUND(CALCULATE(
    ([.Peso Familia]-[.Peso Familia A-1])*100),
1)
```

**Dependencias:**

- #Medidas[.Peso Familia]
- #Medidas[.Peso Familia A-1]

### .Lag Devolución (días)

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.00 |

**Fórmula DAX**

```dax
CALCULATE(
    SUMX(PEDIDOS_DEVOS,PEDIDOS_DEVOS[ID_FECHA_DEVOL]-PEDIDOS_DEVOS[ID_FECHA])/SUM(PEDIDOS_DEVOS[UNIDADES]),
    TIPO_MOVIMIENTO[DESCRIPCION]="DEVOLUCION",USERELATIONSHIP(PEDIDOS_DEVOS[ID_FECHA_DEVOL],V_DIM_TIEMPO[ID_FECHA]))
```

### .Ventas (Devolución) Uds

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0 |

**Fórmula DAX**

```dax
CALCULATE(
	[Ventas: Unidades],
	'TIPO_MOVIMIENTO'[DESCRIPCION] IN { "DEVOLUCION" }
)
```

**Dependencias:**

- #Medidas[Ventas: Unidades]

### .Devolución Comercial Uds

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
CALCULATE(
    [.Ventas (Devolución) Uds],USERELATIONSHIP(PEDIDOS_DEVOS[ID_FECHA_DEVOL],V_DIM_TIEMPO[ID_FECHA]))
```

**Dependencias:**

- #Medidas[.Ventas (Devolución) Uds]

### .Venta Neta Comercial €

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | #,0.00\ "€";-#,0.00\ "€";#,0.00\ "€" |

**Fórmula DAX**

```dax
[.Ventas (Venta) €]+[.Devolución Comercial]
```

**Dependencias:**

- #Medidas[.Ventas (Venta) €]
- #Medidas[.Devolución Comercial]

### .Ventas (Venta) Uds

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
CALCULATE(
	[Ventas: Unidades],
	'TIPO_MOVIMIENTO'[DESCRIPCION] IN { "VENTA" }
)
```

**Dependencias:**

- #Medidas[Ventas: Unidades]

### .Venta Neta Comercial Uds

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0 |

**Fórmula DAX**

```dax
[.Ventas (Venta) Uds]+[.Devolución Comercial Uds]
```

**Dependencias:**

- #Medidas[.Ventas (Venta) Uds]
- #Medidas[.Devolución Comercial Uds]

### .PVP Medio Comercial

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | #,0.00\ "€";-#,0.00\ "€";#,0.00\ "€" |

**Fórmula DAX**

```dax
DIVIDE([.Venta Neta Comercial €],[.Venta Neta Comercial Uds])
```

**Dependencias:**

- #Medidas[.Venta Neta Comercial €]
- #Medidas[.Venta Neta Comercial Uds]

### .Devolución comercial A-1 procesada a misma fecha

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | #,0.00\ "€";-#,0.00\ "€";#,0.00\ "€" |

**Fórmula DAX**

```dax
CALCULATE(
'#Medidas'[.Devolución Comercial A-1],DATESBETWEEN(PEDIDOS_DEVOS[ID_FECHA],0,TODAY()-365))
```

**Dependencias:**

- #Medidas[.Devolución Comercial A-1]

### .% Devolución Comercial A-1 procesada a misma fecha

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
-DIVIDE(
    '#Medidas'[.Devolución comercial A-1 procesada a misma fecha],
    [Ventas: Importe € mmdd com A1])
```

**Dependencias:**

- #Medidas[.Devolución comercial A-1 procesada a misma fecha]
- #Medidas[Ventas: Importe € mmdd com A1]

### .YOY p.p. %Devolución Comercial procesada a misma fecha

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
ROUND(CALCULATE(
    ('#Medidas'[.% Devolución Comercial]-'#Medidas'[.% Devolución Comercial A-1 procesada a misma fecha])*100),
1)
```

**Dependencias:**

- #Medidas[.% Devolución Comercial]
- #Medidas[.% Devolución Comercial A-1 procesada a misma fecha]

### .YOY Lag Devolución (días)

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.00 |

**Fórmula DAX**

```dax
[.Lag Devolución (días)]-[.Lag Devolución (días) A-1]
```

**Dependencias:**

- #Medidas[.Lag Devolución (días)]
- #Medidas[.Lag Devolución (días) A-1]

### .Lag Devolución (días) A-1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.00 |

**Fórmula DAX**

```dax
CALCULATE(
    SUMX(PEDIDOS_DEVOS,PEDIDOS_DEVOS[ID_FECHA_DEVOL]-PEDIDOS_DEVOS[ID_FECHA])/SUM(PEDIDOS_DEVOS[UNIDADES]),
    TIPO_MOVIMIENTO[DESCRIPCION]="DEVOLUCION",USERELATIONSHIP(PEDIDOS_DEVOS[ID_FECHA_DEVOL],V_DIM_TIEMPO[FECHA_MISMO_DIA_COMERCIAL]))
```

### .Rango PVP

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Text |
| Formato | General Number |

**Fórmula DAX**

```dax
SWITCH(
    TRUE(),
    SELECTEDVALUE(PEDIDOS_DEVOS[PRECIO_UD]) <= 9.99, "0-9,99",
    SELECTEDVALUE(PEDIDOS_DEVOS[PRECIO_UD]) <= 19.99, "10-19,99",
    SELECTEDVALUE(PEDIDOS_DEVOS[PRECIO_UD]) <= 29.99, "20-29,99",
    SELECTEDVALUE(PEDIDOS_DEVOS[PRECIO_UD]) <= 39.99, "30-39,99",
    SELECTEDVALUE(PEDIDOS_DEVOS[PRECIO_UD]) > 39.99, ">40"
)
```

### .% Devolución Comercial Uds

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
-DIVIDE('#Medidas'[.Devolución Comercial Uds],[Ventas: Unidades])
```

**Dependencias:**

- #Medidas[.Devolución Comercial Uds]
- #Medidas[Ventas: Unidades]

### .Devolución Comercial Uds A-1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
CALCULATE(
    [.Ventas (Devolución) Uds],USERELATIONSHIP(PEDIDOS_DEVOS[ID_FECHA_DEVOL],V_DIM_TIEMPO[FECHA_MISMO_DIA_COMERCIAL]))
```

**Dependencias:**

- #Medidas[.Ventas (Devolución) Uds]

### .Devolución comercial Uds A-1 procesada a misma fecha

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
CALCULATE(
'#Medidas'[.Devolución Comercial Uds A-1],DATESBETWEEN(PEDIDOS_DEVOS[ID_FECHA],0,TODAY()-365))
```

**Dependencias:**

- #Medidas[.Devolución Comercial Uds A-1]

### .% Devolución Comercial Uds A-1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
-DIVIDE(
    '#Medidas'[.Devolución Comercial Uds A-1],
    [Ventas: Unidades mmdd com A1])
```

**Dependencias:**

- #Medidas[.Devolución Comercial Uds A-1]
- #Medidas[Ventas: Unidades mmdd com A1]

### .% Devolución Comercial Uds A-1 procesada a misma fecha

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
-DIVIDE(
    '#Medidas'[.Devolución comercial Uds A-1 procesada a misma fecha],
    [Ventas: Unidades mmdd com A1])
```

**Dependencias:**

- #Medidas[.Devolución comercial Uds A-1 procesada a misma fecha]
- #Medidas[Ventas: Unidades mmdd com A1]

### .YOY p.p. %Devolución Comercial Uds procesada a misma fecha

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
ROUND(CALCULATE(
    ('#Medidas'[.% Devolución Comercial Uds]-'#Medidas'[.% Devolución Comercial Uds A-1 procesada a misma fecha])*100),
1)
```

**Dependencias:**

- #Medidas[.% Devolución Comercial Uds]
- #Medidas[.% Devolución Comercial Uds A-1 procesada a misma fecha]

### .YOY p.p. %Devolución Comercial Uds

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
ROUND(CALCULATE(
    ('#Medidas'[.% Devolución Comercial Uds]-'#Medidas'[.% Devolución Comercial Uds A-1])*100),
1)
```

**Dependencias:**

- #Medidas[.% Devolución Comercial Uds]
- #Medidas[.% Devolución Comercial Uds A-1]

### .Ventas (Devolución) € A-1 Fecha Devol

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
CALCULATE([.Ventas (Devolución) €],
USERELATIONSHIP(V_DIM_TIEMPO[FECHA_MISMO_DIA_COMERCIAL],PEDIDOS_DEVOS[ID_FECHA]))
```

**Dependencias:**

- #Medidas[.Ventas (Devolución) €]

### .Devolución € Fecha Devol

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | #,0.00\ "€";-#,0.00\ "€";#,0.00\ "€" |

**Fórmula DAX**

```dax
CALCULATE(
    -[Ventas: Importe €],
    FILTER(ALL(TIPO_MOVIMIENTO), TIPO_MOVIMIENTO[DESCRIPCION] = "DEVOLUCION")
)
```

**Dependencias:**

- #Medidas[Ventas: Importe €]

### .Ventas (Venta) € Excepción Filtro Fecha

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | #,0.00\ "€";-#,0.00\ "€";#,0.00\ "€" |

**Fórmula DAX**

```dax
CALCULATE([.Ventas (Venta) €],USERELATIONSHIP(V_DIM_TIEMPO[ID_FECHA],PEDIDOS_DEVOS[ID_FECHA_DEVOL]),
ALL(V_DIM_TIEMPO[ID_FECHA]))
```

**Dependencias:**

- #Medidas[.Ventas (Venta) €]

### .Ventas (Devolución) € sin IVA

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
CALCULATE(
	[Ventas: Importe € sin impuesto],
	'TIPO_MOVIMIENTO'[DESCRIPCION] IN { "DEVOLUCION" }
)
```

**Dependencias:**

- #Medidas[Ventas: Importe € sin impuesto]

### .Devolución Comercial sin IVA

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
CALCULATE(
    [.Ventas (Devolución) € sin IVA],USERELATIONSHIP(PEDIDOS_DEVOS[ID_FECHA_DEVOL],V_DIM_TIEMPO[ID_FECHA]))
```

**Dependencias:**

- #Medidas[.Ventas (Devolución) € sin IVA]

### .% Devolución Comercial sin IVA

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.00\ %;-0.00\ %;0.00\ % |

**Fórmula DAX**

```dax
-DIVIDE('#Medidas'[.Devolución Comercial sin IVA],[Ventas: Importe € sin impuesto])
```

**Dependencias:**

- #Medidas[.Devolución Comercial sin IVA]
- #Medidas[Ventas: Importe € sin impuesto]

### .(-) Ventas (Devolución) € Excepción Filtro Fecha

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
CALCULATE(-[.Ventas (Devolución) €],USERELATIONSHIP(PEDIDOS_DEVOS[ID_FECHA_DEVOL],V_DIM_TIEMPO[ID_FECHA]),ALL(PEDIDOS_DEVOS[ID_FECHA_DEVOL]))
```

**Dependencias:**

- #Medidas[.Ventas (Devolución) €]

### .Ventas (Venta) € A-1 Excepción Filtro Fecha

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
CALCULATE([.Ventas (Venta) €],USERELATIONSHIP(V_DIM_TIEMPO[FECHA_MISMO_DIA_COMERCIAL],PEDIDOS_DEVOS[ID_FECHA_DEVOL]))
```

**Dependencias:**

- #Medidas[.Ventas (Venta) €]

### .Venta € Fecha Devol

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | #,0.00\ "€";-#,0.00\ "€";#,0.00\ "€" |

**Fórmula DAX**

```dax
CALCULATE(
    CALCULATE(
        [Ventas: Importe €],
        FILTER(ALL(TIPO_MOVIMIENTO), TIPO_MOVIMIENTO[DESCRIPCION] = "VENTA")
    ),
    ALL(V_DIM_TIEMPO)
)
```

**Dependencias:**

- #Medidas[Ventas: Importe €]

### .(-) Ventas (Devolución) € A-1 2

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
CALCULATE(-[.Ventas (Devolución) € A-1],USERELATIONSHIP(PEDIDOS_DEVOS[ID_FECHA_DEVOL],PEDIDOS_DEVOS[ID_FECHA]))
```

**Dependencias:**

- #Medidas[.Ventas (Devolución) € A-1]

### .Devolución € A-1 Fecha Devol Proyectado

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | #,0.00\ "€";-#,0.00\ "€";#,0.00\ "€" |

**Fórmula DAX**

```dax
CALCULATE(
    -[Ventas: Importe €],
    FILTER(ALL(TIPO_MOVIMIENTO), TIPO_MOVIMIENTO[DESCRIPCION] = "DEVOLUCION"),
    USERELATIONSHIP(V_DIM_TIEMPO[FECHA_MISMO_DIA_COMERCIAL],PEDIDOS_DEVOS[ID_FECHA]),  -- Relaciona la fecha del pedido con el año anterior
    DATEADD(PEDIDOS_DEVOS[ID_FECHA_DEVOL], -364, DAY)  -- Proyecta los valores un año adelante
)
```

**Dependencias:**

- #Medidas[Ventas: Importe €]

### .Venta € A-1 Fecha Devol

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | #,0.00\ "€";-#,0.00\ "€";#,0.00\ "€" |

**Fórmula DAX**

```dax
CALCULATE(
    CALCULATE(
        [Ventas: Importe €],
        USERELATIONSHIP(V_DIM_TIEMPO[FECHA_MISMO_DIA_COMERCIAL], PEDIDOS_DEVOS[ID_FECHA]),  -- Relaciona la fecha del pedido con el año anterior
        DATEADD(PEDIDOS_DEVOS[ID_FECHA_DEVOL], -364, DAY),  -- Proyecta los valores un año adelante
        FILTER(ALL(TIPO_MOVIMIENTO), TIPO_MOVIMIENTO[DESCRIPCION] = "VENTA")
    ),
    ALL(V_DIM_TIEMPO)
)
```

**Dependencias:**

- #Medidas[Ventas: Importe €]

### .Devolución € A-1 Fecha Devol

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
CALCULATE(
    -[Ventas: Importe €],
    FILTER(ALL(TIPO_MOVIMIENTO), TIPO_MOVIMIENTO[DESCRIPCION] = "DEVOLUCION"),
    USERELATIONSHIP(V_DIM_TIEMPO[FECHA_MISMO_DIA_COMERCIAL], PEDIDOS_DEVOS[ID_FECHA])  -- Relaciona la fecha del pedido con el año anterior
)
```

**Dependencias:**

- #Medidas[Ventas: Importe €]

### .Var Venta € Fecha Devol

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
DIVIDE([.Venta € Fecha Devol],[.Venta € A-1 Fecha Devol])-1
```

**Dependencias:**

- #Medidas[.Venta € Fecha Devol]
- #Medidas[.Venta € A-1 Fecha Devol]

### .Var Devolución € Fecha Devol

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
DIVIDE([.Devolución € Fecha Devol],[.Devolución € A-1 Fecha Devol Proyectado])-1
```

**Dependencias:**

- #Medidas[.Devolución € Fecha Devol]
- #Medidas[.Devolución € A-1 Fecha Devol Proyectado]

### .ConteoPorRango

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
VAR Dias = [.Lag Devolución (días)]  -- Medida con la diferencia de fechas
RETURN 
SWITCH(
    TRUE(),
    Dias <= 7, "0-7 días",
    Dias <= 15, "8-15 días",
    Dias <= 30, "16-30 días",
    Dias <= 60, "31-60 días",
    "Más de 60 días"
)
```

**Dependencias:**

- #Medidas[.Lag Devolución (días)]

### .Excepción Filtro Canal

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Integer |
| Formato | 0 |

**Fórmula DAX**

```dax
CALCULATE(
    [Ventas: Importe €],
    ALL(LOCALIZACION[CANAL_VENTA],'LOCALIZACION'[CANAL_VENTA_ORDEN])
)
```

**Dependencias:**

- #Medidas[Ventas: Importe €]

### .Peso Canal

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.00\ %;-0.00\ %;0.00\ % |

**Fórmula DAX**

```dax
DIVIDE([Ventas: Importe €],'#Medidas'[.Excepción Filtro Canal],0)
```

**Dependencias:**

- #Medidas[Ventas: Importe €]
- #Medidas[.Excepción Filtro Canal]

### .Peso Canal A-1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
CALCULATE([.Peso Canal],
USERELATIONSHIP(V_DIM_TIEMPO[FECHA_MISMO_DIA_COMERCIAL],PEDIDOS_DEVOS[ID_FECHA]))
```

**Dependencias:**

- #Medidas[.Peso Canal]

### .YOY p.p. %Canal

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
ROUND(CALCULATE(
    ([.Peso Canal]-[.Peso Canal A-1])*100),
1)
```

**Dependencias:**

- #Medidas[.Peso Canal]
- #Medidas[.Peso Canal A-1]

### .PESO CANAL % V2

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
VAR TOTAL= 
CALCULATE(
        SUM(PEDIDOS_DEVOS[IMPORTE_EUROS]),
        ALL('LOCALIZACION'[CANAL_VENTA],'LOCALIZACION'[CANAL_VENTA_ORDEN]))  -- Se quita el filtro de CANAL
RETURN
TOTAL --DIVIDE([Ventas: Importe €],TOTAL,0)
```

## 5. Devoluciones_backup

Archivo de origen: `Devoluciones_backup.Report/definition/reportExtensions.json`.

Índice de medidas:

- % SINT (tabla Medidas)
- Subpedidos_SINT (tabla Medidas)
- DCount_Subpedidos (tabla Medidas)
- %SINT acumulado año (tabla Medidas)
- .Cesta Media PVP (tabla #Medidas)
- .Cesta media Unidades (tabla #Medidas)
- .% Devolución (tabla #Medidas)
- .Ventas (Venta) € (tabla #Medidas)
- .Ventas (Devolución) € (tabla #Medidas)
- .PVP Medio (tabla #Medidas)
- .%SINT (uds) (tabla #Medidas)
- .% SINT (uds) A1 (tabla #Medidas)
- .%SINT (uds) YOY p.p. (tabla #Medidas)
- .YOY %FS p.p. (tabla #Medidas)
- .YOY Rotura % p.p. (tabla #Medidas)
- .Numero de Subpedidos Instant Delivery (tabla #Medidas)
- .% Instant Delivery (tabla #Medidas)
- .Numero de Subpedidos Instant Delivery A1 (tabla #Medidas)
- .% Instant Delivery A1 (tabla #Medidas)
- .% Instant Delivery YOY p.p. (tabla #Medidas)
- .Cesta Media Unidades A1 (tabla #Medidas)
- .YOY AOU (tabla #Medidas)
- .PVP Medio A1 (tabla #Medidas)
- .Cesta Media PVP A1 (tabla #Medidas)
- .YOY Cesta Media PVP (tabla #Medidas)
- .Numero de Subpedidos NO Instant Delivery (tabla #Medidas)
- .Saldo V2022 Venta € sin impuesto (tabla #Medidas)
- .Peso Saldo V2022 (tabla #Medidas)
- .Saldo V2021 Venta € sin impuesto (tabla #Medidas)
- .Peso Saldo V2021 (tabla #Medidas)
- .Numero de Pedidos Tienda (tabla #Medidas)
- .Numero de Pedidos Drop point (tabla #Medidas)
- .Numero de Pedidos Standard (tabla #Medidas)
- .Numero de Pedidos Express (tabla #Medidas)
- .Numero de Pedidos Otros (tabla #Medidas)
- .Numero de Pedidos SameDay (tabla #Medidas)
- .% Pedidos Drop point (tabla #Medidas)
- .% Pedidos Tienda (tabla #Medidas)
- .% Pedidos Standard (tabla #Medidas)
- .% Pedidos SameDay (tabla #Medidas)
- .% Pedidos Otros (tabla #Medidas)
- .% Pedidos Express (tabla #Medidas)
- .Venta Promo (tabla #Medidas)
- .Peso Venta Promo (EN PRUEBA) (tabla #Medidas)
- .Uds / SP (tabla #Medidas)
- .Numero de Pedidos sin FS (tabla #Medidas)
- .Ingreso/Pedido sin FS (tabla #Medidas)
- .Ingreso de Transporte (tabla #Medidas)
- .Excepción Filtro Tipo Origen UDS (tabla #Medidas)
- .Peso Tipo Origen UDS (tabla #Medidas)
- .Excepción Filtro Tipo Origen SP (tabla #Medidas)
- .Peso Tipo Origen SP (tabla #Medidas)
- .Numero de Subpedidos USA (tabla #Medidas)
- .Numero de Subpedidos LOGIS (tabla #Medidas)
- .%Subpedidos LOGIS (tabla #Medidas)
- .%Subpedidos USA (tabla #Medidas)
- .Numero de Unidades LOGIS (tabla #Medidas)
- .Numero de Unidades USA (tabla #Medidas)
- .%Unidades LOGIS (tabla #Medidas)
- .%Unidades USA (tabla #Medidas)
- .YOY uds/SP (tabla #Medidas)
- .Uds/SP A-1 (tabla #Medidas)
- .Unidades Trendyol (tabla #Medidas)
- .Numero de Unidades Trendyol (tabla #Medidas)
- .Numero de Unidades Web Propia (tabla #Medidas)
- .%Unidades Trendyol (tabla #Medidas)
- .%Unidades Web Propia (tabla #Medidas)
- .Venta Trendyol sin IVA (tabla #Medidas)
- .Venta Web Propia sin IVA (tabla #Medidas)
- .%Venta Trendyol sin IVA (tabla #Medidas)
- .%Venta Web Propia sin IVA (tabla #Medidas)
- .YOY PVP Medio (tabla #Medidas)
- .Excepción Filtro Tipo de Pago (tabla #Medidas)
- .Peso Tipo de Pago (tabla #Medidas)
- .Peso Tipo de Pago A-1 (tabla #Medidas)
- .Peso Tipo de Pago vs A-1 (tabla #Medidas)
- .% Devolución A-1 (tabla #Medidas)
- .Devolución Comercial (tabla #Medidas)
- .% Devolución Comercial (tabla #Medidas)
- .% Devolución Comercial A-1 (tabla #Medidas)
- .Devolución Comercial A-1 (tabla #Medidas)
- .YOY p.p. %Devolución (tabla #Medidas)
- .YOY p.p. %Devolución Comercial (tabla #Medidas)
- .Excepción Filtro Sección (tabla #Medidas)
- .Peso Sección (tabla #Medidas)
- .Peso Sección A-1 (tabla #Medidas)
- .YOY p.p. %Sección (tabla #Medidas)
- .Excepción Filtro Producto (tabla #Medidas)
- .Peso Producto (tabla #Medidas)
- .Peso Producto A-1 (tabla #Medidas)
- .YOY p.p. %Producto (tabla #Medidas)
- .Excepción Filtro Dispositivo (tabla #Medidas)
- .Peso Dispositivo (tabla #Medidas)
- .Peso Dispositivo A-1 (tabla #Medidas)
- .YOY p.p. %Dispositivo (tabla #Medidas)
- .Excepción Filtro Origen (tabla #Medidas)
- .Peso Origen (tabla #Medidas)
- .Peso Origen A-1 (tabla #Medidas)
- .YOY p.p. %Origen (tabla #Medidas)
- .Excepción Filtro Envío (tabla #Medidas)
- .Peso Envío (tabla #Medidas)
- .Peso Envío A-1 (tabla #Medidas)
- .YOY p.p. %Envío (tabla #Medidas)
- .Ventas (Devolución) € A-1 (tabla #Medidas)
- .YOY Ventas (Devolución) € (tabla #Medidas)
- .Ventas (Venta) € A-1 (tabla #Medidas)
- .YOY Ventas (Venta) € (tabla #Medidas)
- .Ventas (Venta) € -21d (tabla #Medidas)
- .Excepción Filtro Mercado (tabla #Medidas)
- .Peso Mercado (tabla #Medidas)
- .Peso Mercado A-1 (tabla #Medidas)
- .YOY p.p. %Mercado (tabla #Medidas)
- .Devolución Comercial estimada € (tabla #Medidas)
- .Devolución Financiera estimada € (tabla #Medidas)
- .Excepción Filtro Familia (tabla #Medidas)
- .Peso Familia (tabla #Medidas)
- .Peso Familia A-1 (tabla #Medidas)
- .YOY p.p. %Familia (tabla #Medidas)
- .Lag Devolución (días) (tabla #Medidas)
- .Ventas (Devolución) Uds (tabla #Medidas)
- .Devolución Comercial Uds (tabla #Medidas)
- .Venta Neta Comercial € (tabla #Medidas)
- .Ventas (Venta) Uds (tabla #Medidas)
- .Venta Neta Comercial Uds (tabla #Medidas)
- .PVP Medio Comercial (tabla #Medidas)
- .Devolución comercial A-1 procesada a misma fecha (tabla #Medidas)
- .% Devolución Comercial A-1 procesada a misma fecha (tabla #Medidas)
- .YOY p.p. %Devolución Comercial procesada a misma fecha (tabla #Medidas)
- .YOY Lag Devolución (días) (tabla #Medidas)
- .Lag Devolución (días) A-1 (tabla #Medidas)
- .Rango PVP (tabla #Medidas)
- .% Devolución Comercial Uds (tabla #Medidas)
- .Devolución Comercial Uds A-1 (tabla #Medidas)
- .Devolución comercial Uds A-1 procesada a misma fecha (tabla #Medidas)
- .% Devolución Comercial Uds A-1 (tabla #Medidas)
- .% Devolución Comercial Uds A-1 procesada a misma fecha (tabla #Medidas)
- .YOY p.p. %Devolución Comercial Uds procesada a misma fecha (tabla #Medidas)
- .YOY p.p. %Devolución Comercial Uds (tabla #Medidas)
- .Ventas (Devolución) € A-1 Fecha Devol (tabla #Medidas)
- .Devolución € Fecha Devol (tabla #Medidas)
- .Ventas (Venta) € Excepción Filtro Fecha (tabla #Medidas)
- .Ventas (Devolución) € sin IVA (tabla #Medidas)
- .Devolución Comercial sin IVA (tabla #Medidas)
- .% Devolución Comercial sin IVA (tabla #Medidas)
- .(-) Ventas (Devolución) € Excepción Filtro Fecha (tabla #Medidas)
- .Ventas (Venta) € A-1 Excepción Filtro Fecha (tabla #Medidas)
- .Venta € Fecha Devol (tabla #Medidas)
- .(-) Ventas (Devolución) € A-1 2 (tabla #Medidas)
- .Devolución € A-1 Fecha Devol Proyectado (tabla #Medidas)
- .Venta € A-1 Fecha Devol (tabla #Medidas)
- .Devolución € A-1 Fecha Devol (tabla #Medidas)
- .Var Venta € Fecha Devol (tabla #Medidas)
- .Var Devolución € Fecha Devol (tabla #Medidas)
- .ConteoPorRango (tabla #Medidas)
- .Excepción Filtro Canal (tabla #Medidas)
- .Peso Canal (tabla #Medidas)
- .Peso Canal A-1 (tabla #Medidas)
- .YOY p.p. %Canal (tabla #Medidas)
- .PESO CANAL % V2 (tabla #Medidas)

### % SINT

| Campo | Valor |
|---|---|
| Tabla | Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
DIVIDE(Medidas[Subpedidos_SINT], [DCount_Subpedidos])
```

**Dependencias:**

- Medidas[Subpedidos_SINT]
- Medidas[DCount_Subpedidos]

### Subpedidos_SINT

| Campo | Valor |
|---|---|
| Tabla | Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
CALCULATE(
    DISTINCTCOUNT(PEDIDOS_DEVOS[ID_SUBPEDIDO]),
    FILTER('TIPO_ORIGEN', TIPO_ORIGEN[TIPO_ORIGEN] = "SINT (TIENDA)")
)
```

### DCount_Subpedidos

| Campo | Valor |
|---|---|
| Tabla | Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
DISTINCTCOUNT(PEDIDOS_DEVOS[ID_SUBPEDIDO])
```

### %SINT acumulado año

| Campo | Valor |
|---|---|
| Tabla | Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
CALCULATE(
    [% SINT],
    ALL(TIEMPO[NumeroSemana])
)
```

**Dependencias:**

- Medidas[% SINT]

### .Cesta Media PVP

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | #,0.00\ "€";-#,0.00\ "€";#,0.00\ "€" |

**Fórmula DAX**

```dax
DIVIDE([Ventas: Importe €], [Numero de Pedidos])
```

**Dependencias:**

- #Medidas[Ventas: Importe €]
- #Medidas[Numero de Pedidos]

### .Cesta media Unidades

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.00 |

**Fórmula DAX**

```dax
DIVIDE(SUM('PEDIDOS_DEVOS'[UNIDADES]), [Numero de Pedidos])
```

**Dependencias:**

- #Medidas[Numero de Pedidos]

### .% Devolución

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
DIVIDE(
	-[.Ventas (Devolución) €],
	[.Ventas (Venta) €]
)
```

**Dependencias:**

- #Medidas[.Ventas (Devolución) €]
- #Medidas[.Ventas (Venta) €]

### .Ventas (Venta) €

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | #,0.00\ "€";-#,0.00\ "€";#,0.00\ "€" |

**Fórmula DAX**

```dax
CALCULATE(
	[Ventas: Importe €],
	'TIPO_MOVIMIENTO'[DESCRIPCION] IN { "VENTA" }
)
```

**Dependencias:**

- #Medidas[Ventas: Importe €]

### .Ventas (Devolución) €

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | #,0.00\ "€";-#,0.00\ "€";#,0.00\ "€" |

**Fórmula DAX**

```dax
CALCULATE(
	[Ventas: Importe €],
	'TIPO_MOVIMIENTO'[DESCRIPCION] IN { "DEVOLUCION" }
)
```

**Dependencias:**

- #Medidas[Ventas: Importe €]

### .PVP Medio

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | #,0.00\ "€";-#,0.00\ "€";#,0.00\ "€" |

**Fórmula DAX**

```dax
DIVIDE([Ventas: Importe €], [Ventas: Unidades])
```

**Dependencias:**

- #Medidas[Ventas: Importe €]
- #Medidas[Ventas: Unidades]

### .%SINT (uds)

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.00\ %;-0.00\ %;0.00\ % |

**Fórmula DAX**

```dax
DIVIDE([Ventas: Unidades Sint], [Ventas: Unidades])
```

**Dependencias:**

- #Medidas[Ventas: Unidades Sint]
- #Medidas[Ventas: Unidades]

### .% SINT (uds) A1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.00\ %;-0.00\ %;0.00\ % |

**Fórmula DAX**

```dax
DIVIDE(
	[Ventas: Unidades Sint mmdd com A1],
	[Ventas: Unidades mmdd com A1]
)
```

**Dependencias:**

- #Medidas[Ventas: Unidades Sint mmdd com A1]
- #Medidas[Ventas: Unidades mmdd com A1]

### .%SINT (uds) YOY p.p.

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
[.%SINT (uds)] - [.% SINT (uds) A1]
```

**Dependencias:**

- #Medidas[.%SINT (uds)]
- #Medidas[.% SINT (uds) A1]

### .YOY %FS p.p.

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
[Porcentaje de Pedidos con Freeshiping %] - [Porcentaje de Pedidos con Freeshiping % mmdd com A1]
```

**Dependencias:**

- #Medidas[Porcentaje de Pedidos con Freeshiping %]
- #Medidas[Porcentaje de Pedidos con Freeshiping % mmdd com A1]

### .YOY Rotura % p.p.

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
[Rotura %] - [Rotura % A1]
```

**Dependencias:**

- #Medidas[Rotura %]
- #Medidas[Rotura % A1]

### .Numero de Subpedidos Instant Delivery

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
CALCULATE(
	[Numero de Subpedidos],
	'TIPO ENVIO'[TIPO_ENVIO_SUBPEDIDO] IN { "Instant Delivery" }
)
```

**Dependencias:**

- #Medidas[Numero de Subpedidos]

### .% Instant Delivery

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.00\ %;-0.00\ %;0.00\ % |

**Fórmula DAX**

```dax
DIVIDE([.Numero de Subpedidos Instant Delivery], [Numero de Subpedidos])
```

**Dependencias:**

- #Medidas[.Numero de Subpedidos Instant Delivery]
- #Medidas[Numero de Subpedidos]

### .Numero de Subpedidos Instant Delivery A1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
CALCULATE(
	[Numero de Subpedidos mmdd com A1],
	'TIPO ENVIO'[TIPO_ENVIO_SUBPEDIDO] IN { "Instant Delivery" }
)
```

**Dependencias:**

- #Medidas[Numero de Subpedidos mmdd com A1]

### .% Instant Delivery A1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.00\ %;-0.00\ %;0.00\ % |

**Fórmula DAX**

```dax
DIVIDE(
	[.Numero de Subpedidos Instant Delivery A1],
	[Numero de Subpedidos mmdd com A1]
)
```

**Dependencias:**

- #Medidas[.Numero de Subpedidos Instant Delivery A1]
- #Medidas[Numero de Subpedidos mmdd com A1]

### .% Instant Delivery YOY p.p.

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.00\ %;-0.00\ %;0.00\ % |

**Fórmula DAX**

```dax
[.% Instant Delivery] - [.% Instant Delivery A1]
```

**Dependencias:**

- #Medidas[.% Instant Delivery]
- #Medidas[.% Instant Delivery A1]

### .Cesta Media Unidades A1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.00 |

**Fórmula DAX**

```dax
DIVIDE([Ventas: Unidades mmdd com A1], [Numero de Pedidos A1])
```

**Dependencias:**

- #Medidas[Ventas: Unidades mmdd com A1]
- #Medidas[Numero de Pedidos A1]

### .YOY AOU

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.00 |

**Fórmula DAX**

```dax
[.Cesta media Unidades] - [.Cesta Media Unidades A1]
```

**Dependencias:**

- #Medidas[.Cesta media Unidades]
- #Medidas[.Cesta Media Unidades A1]

### .PVP Medio A1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | #,0.00\ "€";-#,0.00\ "€";#,0.00\ "€" |

**Fórmula DAX**

```dax
DIVIDE([Ventas: Importe € mmdd com A1], [Ventas: Unidades mmdd com A1])
```

**Dependencias:**

- #Medidas[Ventas: Importe € mmdd com A1]
- #Medidas[Ventas: Unidades mmdd com A1]

### .Cesta Media PVP A1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | #,0.00\ "€";-#,0.00\ "€";#,0.00\ "€" |

**Fórmula DAX**

```dax
DIVIDE([Ventas: Importe € mmdd com A1], [Numero de Pedidos A1])
```

**Dependencias:**

- #Medidas[Ventas: Importe € mmdd com A1]
- #Medidas[Numero de Pedidos A1]

### .YOY Cesta Media PVP

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
VAR __BASELINE_VALUE = [.Cesta media PVP A1]
VAR __VALUE_TO_COMPARE = [.Cesta Media PVP]
RETURN
	IF(
		NOT ISBLANK(__VALUE_TO_COMPARE),
		DIVIDE(__VALUE_TO_COMPARE - __BASELINE_VALUE, __BASELINE_VALUE)
	)
```

**Dependencias:**

- #Medidas[.Cesta Media PVP A1]
- #Medidas[.Cesta Media PVP]

### .Numero de Subpedidos NO Instant Delivery

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
[Numero de Subpedidos] - [.Numero de Subpedidos Instant Delivery]
```

**Dependencias:**

- #Medidas[Numero de Subpedidos]
- #Medidas[.Numero de Subpedidos Instant Delivery]

### .Saldo V2022 Venta € sin impuesto

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
CALCULATE(
	[Ventas: Importe € sin impuesto],
	'ARTICULO_MCC'[CAMPAIGN] IN { "V2022" }
)
```

**Dependencias:**

- #Medidas[Ventas: Importe € sin impuesto]

### .Peso Saldo V2022

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.00\ %;-0.00\ %;0.00\ % |

**Fórmula DAX**

```dax
DIVIDE(
	[.Saldo V2022 Venta € sin impuesto],
	[Ventas: Importe € sin impuesto]
)
```

**Dependencias:**

- #Medidas[.Saldo V2022 Venta € sin impuesto]
- #Medidas[Ventas: Importe € sin impuesto]

### .Saldo V2021 Venta € sin impuesto

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
CALCULATE(
	[Ventas: Importe € sin impuesto],
	'ARTICULO_MCC'[CAMPAIGN] IN { "V2021" }
)
```

**Dependencias:**

- #Medidas[Ventas: Importe € sin impuesto]

### .Peso Saldo V2021

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.00\ %;-0.00\ %;0.00\ % |

**Fórmula DAX**

```dax
DIVIDE(
	[.Saldo V2021 Venta € sin impuesto],
	[Ventas: Importe € sin impuesto]
)
```

**Dependencias:**

- #Medidas[.Saldo V2021 Venta € sin impuesto]
- #Medidas[Ventas: Importe € sin impuesto]

### .Numero de Pedidos Tienda

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
CALCULATE(
	[Numero de Pedidos],
	'TIPO ENVIO'[TIPO_ENVIO_PEDIDO] IN { "Tienda" }
)
```

**Dependencias:**

- #Medidas[Numero de Pedidos]

### .Numero de Pedidos Drop point

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
CALCULATE(
	[Numero de Pedidos],
	'TIPO ENVIO'[TIPO_ENVIO_PEDIDO] IN { "Drop point" }
)
```

**Dependencias:**

- #Medidas[Numero de Pedidos]

### .Numero de Pedidos Standard

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
CALCULATE(
	[Numero de Pedidos],
	'TIPO ENVIO'[TIPO_ENVIO_PEDIDO] IN { "Standard" }
)
```

**Dependencias:**

- #Medidas[Numero de Pedidos]

### .Numero de Pedidos Express

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
CALCULATE(
	[Numero de Pedidos],
	'TIPO ENVIO'[TIPO_ENVIO_PEDIDO] IN { "Express" }
)
```

**Dependencias:**

- #Medidas[Numero de Pedidos]

### .Numero de Pedidos Otros

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
CALCULATE(
	[Numero de Pedidos],
	'TIPO ENVIO'[TIPO_ENVIO_PEDIDO] IN { "Otros" }
)
```

**Dependencias:**

- #Medidas[Numero de Pedidos]

### .Numero de Pedidos SameDay

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
CALCULATE(
	[Numero de Pedidos],
	'TIPO ENVIO'[TIPO_ENVIO_PEDIDO] IN { "SameDay" }
)
```

**Dependencias:**

- #Medidas[Numero de Pedidos]

### .% Pedidos Drop point

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.00\ %;-0.00\ %;0.00\ % |

**Fórmula DAX**

```dax
DIVIDE([.Numero de Pedidos Drop point], [Numero de Pedidos])
```

**Dependencias:**

- #Medidas[.Numero de Pedidos Drop point]
- #Medidas[Numero de Pedidos]

### .% Pedidos Tienda

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.00\ %;-0.00\ %;0.00\ % |

**Fórmula DAX**

```dax
DIVIDE([.Numero de Pedidos Tienda], [Numero de Pedidos])
```

**Dependencias:**

- #Medidas[.Numero de Pedidos Tienda]
- #Medidas[Numero de Pedidos]

### .% Pedidos Standard

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.00\ %;-0.00\ %;0.00\ % |

**Fórmula DAX**

```dax
DIVIDE([.Numero de Pedidos Standard], [Numero de Pedidos])
```

**Dependencias:**

- #Medidas[.Numero de Pedidos Standard]
- #Medidas[Numero de Pedidos]

### .% Pedidos SameDay

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.00\ %;-0.00\ %;0.00\ % |

**Fórmula DAX**

```dax
DIVIDE([.Numero de Pedidos SameDay], [Numero de Pedidos])
```

**Dependencias:**

- #Medidas[.Numero de Pedidos SameDay]
- #Medidas[Numero de Pedidos]

### .% Pedidos Otros

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.00\ %;-0.00\ %;0.00\ % |

**Fórmula DAX**

```dax
DIVIDE([.Numero de Pedidos Otros], [Numero de Pedidos])
```

**Dependencias:**

- #Medidas[.Numero de Pedidos Otros]
- #Medidas[Numero de Pedidos]

### .% Pedidos Express

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.00\ %;-0.00\ %;0.00\ % |

**Fórmula DAX**

```dax
DIVIDE([.Numero de Pedidos Express], [Numero de Pedidos])
```

**Dependencias:**

- #Medidas[.Numero de Pedidos Express]
- #Medidas[Numero de Pedidos]

### .Venta Promo

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
CALCULATE(
	[Ventas: Importe € sin impuesto],
	'PEDIDOS_DEVOS'[PROMOCION] IN { "Promocionado" }
)
```

**Dependencias:**

- #Medidas[Ventas: Importe € sin impuesto]

### .Peso Venta Promo (EN PRUEBA)

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.00\ %;-0.00\ %;0.00\ % |

**Fórmula DAX**

```dax
DIVIDE([.Venta Promo], [Ventas: Importe € sin impuesto])
```

**Dependencias:**

- #Medidas[.Venta Promo]
- #Medidas[Ventas: Importe € sin impuesto]

### .Uds / SP

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.00 |

**Fórmula DAX**

```dax
DIVIDE([Ventas: Unidades], [Numero de Subpedidos])
```

**Dependencias:**

- #Medidas[Ventas: Unidades]
- #Medidas[Numero de Subpedidos]

### .Numero de Pedidos sin FS

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
[Numero de Pedidos]-[Numero de Pedidos con FreeShiping]
```

**Dependencias:**

- #Medidas[Numero de Pedidos]
- #Medidas[Numero de Pedidos con FreeShiping]

### .Ingreso/Pedido sin FS

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.00 |

**Fórmula DAX**

```dax
'#Medidas'[Ingreso Transporte €]/[.Numero de Pedidos sin FS]
```

**Dependencias:**

- #Medidas[Ingreso Transporte €]
- #Medidas[.Numero de Pedidos sin FS]

### .Ingreso de Transporte

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.00 |

**Fórmula DAX**

```dax
SUM(PEDIDOS_DEVOS[INGRESO_TRANSPORTE])
```

### .Excepción Filtro Tipo Origen UDS

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
CALCULATE(
    [Ventas: Unidades],
    ALL(TIPO_ORIGEN[NOMBRE_ALMACEN])
)
```

**Dependencias:**

- #Medidas[Ventas: Unidades]

### .Peso Tipo Origen UDS

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
DIVIDE([Ventas: Unidades],'#Medidas'[.Excepción Filtro Tipo Origen UDS],0)
```

**Dependencias:**

- #Medidas[Ventas: Unidades]
- #Medidas[.Excepción Filtro Tipo Origen UDS]

### .Excepción Filtro Tipo Origen SP

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
CALCULATE(
    [Numero de Subpedidos],
    ALL(TIPO_ORIGEN[NOMBRE_ALMACEN])
)
```

**Dependencias:**

- #Medidas[Numero de Subpedidos]

### .Peso Tipo Origen SP

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
DIVIDE([Numero de Subpedidos],'#Medidas'[.Excepción Filtro Tipo Origen SP],0)
```

**Dependencias:**

- #Medidas[Numero de Subpedidos]
- #Medidas[.Excepción Filtro Tipo Origen SP]

### .Numero de Subpedidos USA

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
CALCULATE(
	[Numero de Subpedidos],
	'TIPO_ORIGEN'[NOMBRE_ALMACEN] IN { "USA" }
)
```

**Dependencias:**

- #Medidas[Numero de Subpedidos]

### .Numero de Subpedidos LOGIS

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
CALCULATE(
	[Numero de Subpedidos],
	'TIPO_ORIGEN'[NOMBRE_ALMACEN] IN { "LOGIS" }
)
```

**Dependencias:**

- #Medidas[Numero de Subpedidos]

### .%Subpedidos LOGIS

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
DIVIDE([.Numero de Subpedidos LOGIS],[Numero de Subpedidos],0)
```

**Dependencias:**

- #Medidas[.Numero de Subpedidos LOGIS]
- #Medidas[Numero de Subpedidos]

### .%Subpedidos USA

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
DIVIDE([.Numero de Subpedidos USA],[Numero de Subpedidos],0)
```

**Dependencias:**

- #Medidas[.Numero de Subpedidos USA]
- #Medidas[Numero de Subpedidos]

### .Numero de Unidades LOGIS

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.00\ %;-0.00\ %;0.00\ % |

**Fórmula DAX**

```dax
CALCULATE(
	[Ventas: Unidades],
	'TIPO_ORIGEN'[NOMBRE_ALMACEN] IN { "LOGIS" }
)
```

**Dependencias:**

- #Medidas[Ventas: Unidades]

### .Numero de Unidades USA

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
CALCULATE(
	[Ventas: Unidades],
	'TIPO_ORIGEN'[NOMBRE_ALMACEN] IN { "USA" }
)
```

**Dependencias:**

- #Medidas[Ventas: Unidades]

### .%Unidades LOGIS

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
DIVIDE([.Numero de Unidades LOGIS],[Ventas: Unidades],0)
```

**Dependencias:**

- #Medidas[.Numero de Unidades LOGIS]
- #Medidas[Ventas: Unidades]

### .%Unidades USA

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
DIVIDE([.Numero de Unidades USA],[Ventas: Unidades],0)
```

**Dependencias:**

- #Medidas[.Numero de Unidades USA]
- #Medidas[Ventas: Unidades]

### .YOY uds/SP

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.00 |

**Fórmula DAX**

```dax
[Unidades medias por Subpedido]-[.Uds/SP A-1]
```

**Dependencias:**

- #Medidas[Unidades medias por Subpedido]
- #Medidas[.Uds/SP A-1]

### .Uds/SP A-1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.00 |

**Fórmula DAX**

```dax
[Ventas: Unidades mmdd com A1]/[Numero de Subpedidos mmdd com A1]
```

**Dependencias:**

- #Medidas[Ventas: Unidades mmdd com A1]
- #Medidas[Numero de Subpedidos mmdd com A1]

### .Unidades Trendyol

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
DIVIDE
```

### .Numero de Unidades Trendyol

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
CALCULATE(
	[Ventas: Unidades],
	'LOCALIZACION'[CANAL_VENTA] IN { "Trendyol" }
)
```

**Dependencias:**

- #Medidas[Ventas: Unidades]

### .Numero de Unidades Web Propia

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
CALCULATE(
	[Ventas: Unidades],
	'LOCALIZACION'[CANAL_VENTA] IN { "Web Propia" }
)
```

**Dependencias:**

- #Medidas[Ventas: Unidades]

### .%Unidades Trendyol

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
DIVIDE([.Numero de Unidades Trendyol],[Ventas: Unidades],0)
```

**Dependencias:**

- #Medidas[.Numero de Unidades Trendyol]
- #Medidas[Ventas: Unidades]

### .%Unidades Web Propia

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
DIVIDE([.Numero de Unidades Web Propia],[Ventas: Unidades],0)
```

**Dependencias:**

- #Medidas[.Numero de Unidades Web Propia]
- #Medidas[Ventas: Unidades]

### .Venta Trendyol sin IVA

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
CALCULATE(
	[Ventas: Importe € sin impuesto],
	'LOCALIZACION'[CANAL_VENTA] IN { "Trendyol" }
)
```

**Dependencias:**

- #Medidas[Ventas: Importe € sin impuesto]

### .Venta Web Propia sin IVA

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
CALCULATE(
	[Ventas: Importe € sin impuesto],
	'LOCALIZACION'[CANAL_VENTA] IN { "Web Propia" }
)
```

**Dependencias:**

- #Medidas[Ventas: Importe € sin impuesto]

### .%Venta Trendyol sin IVA

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
DIVIDE([.Venta Trendyol sin IVA],[Ventas: Importe € sin impuesto],0)
```

**Dependencias:**

- #Medidas[.Venta Trendyol sin IVA]
- #Medidas[Ventas: Importe € sin impuesto]

### .%Venta Web Propia sin IVA

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
DIVIDE([.Venta Web Propia sin IVA],[Ventas: Importe € sin impuesto],0)
```

**Dependencias:**

- #Medidas[.Venta Web Propia sin IVA]
- #Medidas[Ventas: Importe € sin impuesto]

### .YOY PVP Medio

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
VAR __BASELINE_VALUE = [.PVP Medio A1]
VAR __VALUE_TO_COMPARE = [.PVP Medio]
RETURN
	IF(
		NOT ISBLANK(__VALUE_TO_COMPARE),
		DIVIDE(__VALUE_TO_COMPARE - __BASELINE_VALUE, __BASELINE_VALUE)
	)
```

**Dependencias:**

- #Medidas[.PVP Medio A1]
- #Medidas[.PVP Medio]

### .Excepción Filtro Tipo de Pago

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
CALCULATE(
    [Ventas: Importe €],
    ALL(TIPO_PAGO[TIPO_PAGO])
)
```

**Dependencias:**

- #Medidas[Ventas: Importe €]

### .Peso Tipo de Pago

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
DIVIDE([Ventas: Importe €],'#Medidas'[.Excepción Filtro Tipo de Pago],0)
```

**Dependencias:**

- #Medidas[Ventas: Importe €]
- #Medidas[.Excepción Filtro Tipo de Pago]

### .Peso Tipo de Pago A-1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
CALCULATE([.Peso Tipo de Pago],
USERELATIONSHIP(V_DIM_TIEMPO[FECHA_MISMO_DIA_COMERCIAL],PEDIDOS_DEVOS[ID_FECHA]))
```

**Dependencias:**

- #Medidas[.Peso Tipo de Pago]

### .Peso Tipo de Pago vs A-1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
ROUND(CALCULATE(
    ([.Peso Tipo de Pago]-[.Peso Tipo de Pago A-1])*100),
1)
```

**Dependencias:**

- #Medidas[.Peso Tipo de Pago]
- #Medidas[.Peso Tipo de Pago A-1]

### .% Devolución A-1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
CALCULATE(
    '#Medidas'[.% Devolución],USERELATIONSHIP(V_DIM_TIEMPO[FECHA_MISMO_DIA_COMERCIAL],PEDIDOS_DEVOS[ID_FECHA]))
```

**Dependencias:**

- #Medidas[.% Devolución]

### .Devolución Comercial

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | #,0.00\ "€";-#,0.00\ "€";#,0.00\ "€" |

**Fórmula DAX**

```dax
CALCULATE(
    [.Ventas (Devolución) €],USERELATIONSHIP(PEDIDOS_DEVOS[ID_FECHA_DEVOL],V_DIM_TIEMPO[ID_FECHA]))
```

**Dependencias:**

- #Medidas[.Ventas (Devolución) €]

### .% Devolución Comercial

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
-DIVIDE('#Medidas'[.Devolución Comercial],[Ventas: Importe €])
```

**Dependencias:**

- #Medidas[.Devolución Comercial]
- #Medidas[Ventas: Importe €]

### .% Devolución Comercial A-1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
-DIVIDE(
    '#Medidas'[.Devolución Comercial A-1],
    [Ventas: Importe € mmdd com A1])
```

**Dependencias:**

- #Medidas[.Devolución Comercial A-1]
- #Medidas[Ventas: Importe € mmdd com A1]

### .Devolución Comercial A-1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | #,0.00\ "€";-#,0.00\ "€";#,0.00\ "€" |

**Fórmula DAX**

```dax
CALCULATE(
    [.Ventas (Devolución) €],USERELATIONSHIP(PEDIDOS_DEVOS[ID_FECHA_DEVOL],V_DIM_TIEMPO[FECHA_MISMO_DIA_COMERCIAL]))
```

**Dependencias:**

- #Medidas[.Ventas (Devolución) €]

### .YOY p.p. %Devolución

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0 |

**Fórmula DAX**

```dax
ROUND(CALCULATE(
    ('#Medidas'[.% Devolución]-'#Medidas'[.% Devolución A-1])*100),
1)
```

**Dependencias:**

- #Medidas[.% Devolución]
- #Medidas[.% Devolución A-1]

### .YOY p.p. %Devolución Comercial

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
ROUND(CALCULATE(
    ('#Medidas'[.% Devolución Comercial]-'#Medidas'[.% Devolución Comercial A-1])*100),
1)
```

**Dependencias:**

- #Medidas[.% Devolución Comercial]
- #Medidas[.% Devolución Comercial A-1]

### .Excepción Filtro Sección

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
CALCULATE(
    [Ventas: Importe €],
    ALL(ARTICULO_MCC[SECTION])
)
```

**Dependencias:**

- #Medidas[Ventas: Importe €]

### .Peso Sección

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
DIVIDE([Ventas: Importe €],'#Medidas'[.Excepción Filtro Sección],0)
```

**Dependencias:**

- #Medidas[Ventas: Importe €]
- #Medidas[.Excepción Filtro Sección]

### .Peso Sección A-1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
CALCULATE([.Peso Sección],
USERELATIONSHIP(V_DIM_TIEMPO[FECHA_MISMO_DIA_COMERCIAL],PEDIDOS_DEVOS[ID_FECHA]))
```

**Dependencias:**

- #Medidas[.Peso Sección]

### .YOY p.p. %Sección

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
ROUND(CALCULATE(
    ([.Peso Sección]-[.Peso Sección A-1])*100),
1)
```

**Dependencias:**

- #Medidas[.Peso Sección]
- #Medidas[.Peso Sección A-1]

### .Excepción Filtro Producto

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
CALCULATE(
    [Ventas: Importe €],
    ALL(ARTICULO_MCC[PRODUCT])
)
```

**Dependencias:**

- #Medidas[Ventas: Importe €]

### .Peso Producto

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
DIVIDE([Ventas: Importe €],'#Medidas'[.Excepción Filtro Producto],0)
```

**Dependencias:**

- #Medidas[Ventas: Importe €]
- #Medidas[.Excepción Filtro Producto]

### .Peso Producto A-1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
CALCULATE([.Peso Producto],
USERELATIONSHIP(V_DIM_TIEMPO[FECHA_MISMO_DIA_COMERCIAL],PEDIDOS_DEVOS[ID_FECHA]))
```

**Dependencias:**

- #Medidas[.Peso Producto]

### .YOY p.p. %Producto

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
ROUND(CALCULATE(
    ([.Peso Producto]-[.Peso Producto A-1])*100),
1)
```

**Dependencias:**

- #Medidas[.Peso Producto]
- #Medidas[.Peso Producto A-1]

### .Excepción Filtro Dispositivo

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
CALCULATE(
    [Ventas: Importe €],
    ALL(DISPOSITIVO[DESCRIPCION]))-CALCULATE(
    [Ventas: Importe €],DISPOSITIVO[DESCRIPCION]="Aplicación Tienda")
```

**Dependencias:**

- #Medidas[Ventas: Importe €]

### .Peso Dispositivo

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
DIVIDE([Ventas: Importe €],'#Medidas'[.Excepción Filtro Dispositivo],0)
```

**Dependencias:**

- #Medidas[Ventas: Importe €]
- #Medidas[.Excepción Filtro Dispositivo]

### .Peso Dispositivo A-1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
CALCULATE([.Peso Dispositivo],
USERELATIONSHIP(V_DIM_TIEMPO[FECHA_MISMO_DIA_COMERCIAL],PEDIDOS_DEVOS[ID_FECHA]))
```

**Dependencias:**

- #Medidas[.Peso Dispositivo]

### .YOY p.p. %Dispositivo

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
ROUND(CALCULATE(
    ([.Peso Dispositivo]-[.Peso Dispositivo A-1])*100),
1)
```

**Dependencias:**

- #Medidas[.Peso Dispositivo]
- #Medidas[.Peso Dispositivo A-1]

### .Excepción Filtro Origen

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
CALCULATE(
    [Ventas: Importe €],
    ALL(TIPO_ORIGEN[TIPO_ORIGEN])
)-CALCULATE([Ventas: Importe €],TIPO_ORIGEN[TIPO_ORIGEN]="SINT +")
```

**Dependencias:**

- #Medidas[Ventas: Importe €]

### .Peso Origen

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
DIVIDE([Ventas: Importe €],'#Medidas'[.Excepción Filtro Origen],0)
```

**Dependencias:**

- #Medidas[Ventas: Importe €]
- #Medidas[.Excepción Filtro Origen]

### .Peso Origen A-1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
CALCULATE([.Peso Origen],
USERELATIONSHIP(V_DIM_TIEMPO[FECHA_MISMO_DIA_COMERCIAL],PEDIDOS_DEVOS[ID_FECHA]))
```

**Dependencias:**

- #Medidas[.Peso Origen]

### .YOY p.p. %Origen

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
ROUND(CALCULATE(
    ([.Peso Origen]-[.Peso Origen A-1])*100),
1)
```

**Dependencias:**

- #Medidas[.Peso Origen]
- #Medidas[.Peso Origen A-1]

### .Excepción Filtro Envío

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
CALCULATE(
    [Ventas: Importe €],
    ALL('TIPO ENVIO'[TIPO_ENVIO_PEDIDO])
)
```

**Dependencias:**

- #Medidas[Ventas: Importe €]

### .Peso Envío

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
DIVIDE([Ventas: Importe €],'#Medidas'[.Excepción Filtro Envío],0)
```

**Dependencias:**

- #Medidas[Ventas: Importe €]
- #Medidas[.Excepción Filtro Envío]

### .Peso Envío A-1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
CALCULATE([.Peso Envío],
USERELATIONSHIP(V_DIM_TIEMPO[FECHA_MISMO_DIA_COMERCIAL],PEDIDOS_DEVOS[ID_FECHA]))
```

**Dependencias:**

- #Medidas[.Peso Envío]

### .YOY p.p. %Envío

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
ROUND(CALCULATE(
    ([.Peso Envío]-[.Peso Envío A-1])*100),
1)
```

**Dependencias:**

- #Medidas[.Peso Envío]
- #Medidas[.Peso Envío A-1]

### .Ventas (Devolución) € A-1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
CALCULATE([.Ventas (Devolución) €],
USERELATIONSHIP(V_DIM_TIEMPO[FECHA_MISMO_DIA_COMERCIAL],PEDIDOS_DEVOS[ID_FECHA]))
```

**Dependencias:**

- #Medidas[.Ventas (Devolución) €]

### .YOY Ventas (Devolución) €

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
CALCULATE(
DIVIDE([.Ventas (Devolución) €], [.Ventas (Devolución) € A-1])-1)
```

**Dependencias:**

- #Medidas[.Ventas (Devolución) €]
- #Medidas[.Ventas (Devolución) € A-1]

### .Ventas (Venta) € A-1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | #,0.00\ "€";-#,0.00\ "€";#,0.00\ "€" |

**Fórmula DAX**

```dax
CALCULATE([.Ventas (Venta) €],
USERELATIONSHIP(V_DIM_TIEMPO[FECHA_MISMO_DIA_COMERCIAL],PEDIDOS_DEVOS[ID_FECHA]))
```

**Dependencias:**

- #Medidas[.Ventas (Venta) €]

### .YOY Ventas (Venta) €

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
CALCULATE(
DIVIDE([.Ventas (Venta) €], [.Ventas (Venta) € A-1])-1)
```

**Dependencias:**

- #Medidas[.Ventas (Venta) €]
- #Medidas[.Ventas (Venta) € A-1]

### .Ventas (Venta) € -21d

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | #,0.00\ "€";-#,0.00\ "€";#,0.00\ "€" |

**Fórmula DAX**

```dax
CALCULATE(
    [.Ventas (Venta) €],
    USERELATIONSHIP(V_DIM_TIEMPO[ID_FECHA],PEDIDOS_DEVOS[ID_FECHA_DEVOL])
)
```

**Dependencias:**

- #Medidas[.Ventas (Venta) €]

### .Excepción Filtro Mercado

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
CALCULATE(
    [Ventas: Importe €],
    ALL(PAIS[DESCRIPCION])
)
```

**Dependencias:**

- #Medidas[Ventas: Importe €]

### .Peso Mercado

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
DIVIDE([Ventas: Importe €],'#Medidas'[.Excepción Filtro Mercado],0)
```

**Dependencias:**

- #Medidas[Ventas: Importe €]
- #Medidas[.Excepción Filtro Mercado]

### .Peso Mercado A-1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
CALCULATE([.Peso Mercado],
USERELATIONSHIP(V_DIM_TIEMPO[FECHA_MISMO_DIA_COMERCIAL],PEDIDOS_DEVOS[ID_FECHA]))
```

**Dependencias:**

- #Medidas[.Peso Mercado]

### .YOY p.p. %Mercado

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
ROUND(CALCULATE(
    ([.Peso Mercado]-[.Peso Mercado A-1])*100),
1)
```

**Dependencias:**

- #Medidas[.Peso Mercado]
- #Medidas[.Peso Mercado A-1]

### .Devolución Comercial estimada €

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | #,0.00\ "€";-#,0.00\ "€";#,0.00\ "€" |

**Fórmula DAX**

```dax
-CALCULATE(
([Ventas: Importe €]*'#Medidas'[.% Devolución Comercial A-1])
)
```

**Dependencias:**

- #Medidas[Ventas: Importe €]
- #Medidas[.% Devolución Comercial A-1]

### .Devolución Financiera estimada €

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
CALCULATE(
'#Medidas'[.Devolución Comercial estimada €],USERELATIONSHIP(PEDIDOS_DEVOS[ID_FECHA_DEVOL],V_DIM_TIEMPO[ID_FECHA])
)
```

**Dependencias:**

- #Medidas[.Devolución Comercial estimada €]

### .Excepción Filtro Familia

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
CALCULATE(
    [Ventas: Importe €],
    ALL(ARTICULO_MCC[FAMILY])
)
```

**Dependencias:**

- #Medidas[Ventas: Importe €]

### .Peso Familia

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
DIVIDE([Ventas: Importe €],'#Medidas'[.Excepción Filtro Familia],0)
```

**Dependencias:**

- #Medidas[Ventas: Importe €]
- #Medidas[.Excepción Filtro Familia]

### .Peso Familia A-1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
CALCULATE([.Peso Familia],
USERELATIONSHIP(V_DIM_TIEMPO[FECHA_MISMO_DIA_COMERCIAL],PEDIDOS_DEVOS[ID_FECHA]))
```

**Dependencias:**

- #Medidas[.Peso Familia]

### .YOY p.p. %Familia

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
ROUND(CALCULATE(
    ([.Peso Familia]-[.Peso Familia A-1])*100),
1)
```

**Dependencias:**

- #Medidas[.Peso Familia]
- #Medidas[.Peso Familia A-1]

### .Lag Devolución (días)

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.00 |

**Fórmula DAX**

```dax
CALCULATE(
    SUMX(PEDIDOS_DEVOS,PEDIDOS_DEVOS[ID_FECHA_DEVOL]-PEDIDOS_DEVOS[ID_FECHA])/SUM(PEDIDOS_DEVOS[UNIDADES]),
    TIPO_MOVIMIENTO[DESCRIPCION]="DEVOLUCION",USERELATIONSHIP(PEDIDOS_DEVOS[ID_FECHA_DEVOL],V_DIM_TIEMPO[ID_FECHA]))
```

### .Ventas (Devolución) Uds

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0 |

**Fórmula DAX**

```dax
CALCULATE(
	[Ventas: Unidades],
	'TIPO_MOVIMIENTO'[DESCRIPCION] IN { "DEVOLUCION" }
)
```

**Dependencias:**

- #Medidas[Ventas: Unidades]

### .Devolución Comercial Uds

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
CALCULATE(
    [.Ventas (Devolución) Uds],USERELATIONSHIP(PEDIDOS_DEVOS[ID_FECHA_DEVOL],V_DIM_TIEMPO[ID_FECHA]))
```

**Dependencias:**

- #Medidas[.Ventas (Devolución) Uds]

### .Venta Neta Comercial €

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | #,0.00\ "€";-#,0.00\ "€";#,0.00\ "€" |

**Fórmula DAX**

```dax
[.Ventas (Venta) €]+[.Devolución Comercial]
```

**Dependencias:**

- #Medidas[.Ventas (Venta) €]
- #Medidas[.Devolución Comercial]

### .Ventas (Venta) Uds

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
CALCULATE(
	[Ventas: Unidades],
	'TIPO_MOVIMIENTO'[DESCRIPCION] IN { "VENTA" }
)
```

**Dependencias:**

- #Medidas[Ventas: Unidades]

### .Venta Neta Comercial Uds

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0 |

**Fórmula DAX**

```dax
[.Ventas (Venta) Uds]+[.Devolución Comercial Uds]
```

**Dependencias:**

- #Medidas[.Ventas (Venta) Uds]
- #Medidas[.Devolución Comercial Uds]

### .PVP Medio Comercial

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | #,0.00\ "€";-#,0.00\ "€";#,0.00\ "€" |

**Fórmula DAX**

```dax
DIVIDE([.Venta Neta Comercial €],[.Venta Neta Comercial Uds])
```

**Dependencias:**

- #Medidas[.Venta Neta Comercial €]
- #Medidas[.Venta Neta Comercial Uds]

### .Devolución comercial A-1 procesada a misma fecha

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | #,0.00\ "€";-#,0.00\ "€";#,0.00\ "€" |

**Fórmula DAX**

```dax
CALCULATE(
'#Medidas'[.Devolución Comercial A-1],DATESBETWEEN(PEDIDOS_DEVOS[ID_FECHA],0,TODAY()-364))
```

**Dependencias:**

- #Medidas[.Devolución Comercial A-1]

### .% Devolución Comercial A-1 procesada a misma fecha

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
-DIVIDE(
    '#Medidas'[.Devolución comercial A-1 procesada a misma fecha],
    [Ventas: Importe € mmdd com A1])
```

**Dependencias:**

- #Medidas[.Devolución comercial A-1 procesada a misma fecha]
- #Medidas[Ventas: Importe € mmdd com A1]

### .YOY p.p. %Devolución Comercial procesada a misma fecha

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
ROUND(CALCULATE(
    ('#Medidas'[.% Devolución Comercial]-'#Medidas'[.% Devolución Comercial A-1 procesada a misma fecha])*100),
1)
```

**Dependencias:**

- #Medidas[.% Devolución Comercial]
- #Medidas[.% Devolución Comercial A-1 procesada a misma fecha]

### .YOY Lag Devolución (días)

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.00 |

**Fórmula DAX**

```dax
[.Lag Devolución (días)]-[.Lag Devolución (días) A-1]
```

**Dependencias:**

- #Medidas[.Lag Devolución (días)]
- #Medidas[.Lag Devolución (días) A-1]

### .Lag Devolución (días) A-1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.00 |

**Fórmula DAX**

```dax
CALCULATE(
    SUMX(PEDIDOS_DEVOS,PEDIDOS_DEVOS[ID_FECHA_DEVOL]-PEDIDOS_DEVOS[ID_FECHA])/SUM(PEDIDOS_DEVOS[UNIDADES]),
    TIPO_MOVIMIENTO[DESCRIPCION]="DEVOLUCION",USERELATIONSHIP(PEDIDOS_DEVOS[ID_FECHA_DEVOL],V_DIM_TIEMPO[FECHA_MISMO_DIA_COMERCIAL]))
```

### .Rango PVP

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Text |
| Formato | General Number |

**Fórmula DAX**

```dax
SWITCH(
    TRUE(),
    SELECTEDVALUE(PEDIDOS_DEVOS[PRECIO_UD]) <= 9.99, "0-9,99",
    SELECTEDVALUE(PEDIDOS_DEVOS[PRECIO_UD]) <= 19.99, "10-19,99",
    SELECTEDVALUE(PEDIDOS_DEVOS[PRECIO_UD]) <= 29.99, "20-29,99",
    SELECTEDVALUE(PEDIDOS_DEVOS[PRECIO_UD]) <= 39.99, "30-39,99",
    SELECTEDVALUE(PEDIDOS_DEVOS[PRECIO_UD]) > 39.99, ">40"
)
```

### .% Devolución Comercial Uds

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
-DIVIDE('#Medidas'[.Devolución Comercial Uds],[Ventas: Unidades])
```

**Dependencias:**

- #Medidas[.Devolución Comercial Uds]
- #Medidas[Ventas: Unidades]

### .Devolución Comercial Uds A-1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
CALCULATE(
    [.Ventas (Devolución) Uds],USERELATIONSHIP(PEDIDOS_DEVOS[ID_FECHA_DEVOL],V_DIM_TIEMPO[FECHA_MISMO_DIA_COMERCIAL]))
```

**Dependencias:**

- #Medidas[.Ventas (Devolución) Uds]

### .Devolución comercial Uds A-1 procesada a misma fecha

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
CALCULATE(
'#Medidas'[.Devolución Comercial Uds A-1],DATESBETWEEN(PEDIDOS_DEVOS[ID_FECHA],0,TODAY()-364))
```

**Dependencias:**

- #Medidas[.Devolución Comercial Uds A-1]

### .% Devolución Comercial Uds A-1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
-DIVIDE(
    '#Medidas'[.Devolución Comercial Uds A-1],
    [Ventas: Unidades mmdd com A1])
```

**Dependencias:**

- #Medidas[.Devolución Comercial Uds A-1]
- #Medidas[Ventas: Unidades mmdd com A1]

### .% Devolución Comercial Uds A-1 procesada a misma fecha

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
-DIVIDE(
    '#Medidas'[.Devolución comercial Uds A-1 procesada a misma fecha],
    [Ventas: Unidades mmdd com A1])
```

**Dependencias:**

- #Medidas[.Devolución comercial Uds A-1 procesada a misma fecha]
- #Medidas[Ventas: Unidades mmdd com A1]

### .YOY p.p. %Devolución Comercial Uds procesada a misma fecha

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
ROUND(CALCULATE(
    ('#Medidas'[.% Devolución Comercial Uds]-'#Medidas'[.% Devolución Comercial Uds A-1 procesada a misma fecha])*100),
1)
```

**Dependencias:**

- #Medidas[.% Devolución Comercial Uds]
- #Medidas[.% Devolución Comercial Uds A-1 procesada a misma fecha]

### .YOY p.p. %Devolución Comercial Uds

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
ROUND(CALCULATE(
    ('#Medidas'[.% Devolución Comercial Uds]-'#Medidas'[.% Devolución Comercial Uds A-1])*100),
1)
```

**Dependencias:**

- #Medidas[.% Devolución Comercial Uds]
- #Medidas[.% Devolución Comercial Uds A-1]

### .Ventas (Devolución) € A-1 Fecha Devol

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
CALCULATE([.Ventas (Devolución) €],
USERELATIONSHIP(V_DIM_TIEMPO[FECHA_MISMO_DIA_COMERCIAL],PEDIDOS_DEVOS[ID_FECHA]))
```

**Dependencias:**

- #Medidas[.Ventas (Devolución) €]

### .Devolución € Fecha Devol

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | #,0.00\ "€";-#,0.00\ "€";#,0.00\ "€" |

**Fórmula DAX**

```dax
CALCULATE(
    -[Ventas: Importe €],
    FILTER(ALL(TIPO_MOVIMIENTO), TIPO_MOVIMIENTO[DESCRIPCION] = "DEVOLUCION")
)
```

**Dependencias:**

- #Medidas[Ventas: Importe €]

### .Ventas (Venta) € Excepción Filtro Fecha

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | #,0.00\ "€";-#,0.00\ "€";#,0.00\ "€" |

**Fórmula DAX**

```dax
CALCULATE([.Ventas (Venta) €],USERELATIONSHIP(V_DIM_TIEMPO[ID_FECHA],PEDIDOS_DEVOS[ID_FECHA_DEVOL]),
ALL(V_DIM_TIEMPO[ID_FECHA]))
```

**Dependencias:**

- #Medidas[.Ventas (Venta) €]

### .Ventas (Devolución) € sin IVA

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
CALCULATE(
	[Ventas: Importe € sin impuesto],
	'TIPO_MOVIMIENTO'[DESCRIPCION] IN { "DEVOLUCION" }
)
```

**Dependencias:**

- #Medidas[Ventas: Importe € sin impuesto]

### .Devolución Comercial sin IVA

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
CALCULATE(
    [.Ventas (Devolución) € sin IVA],USERELATIONSHIP(PEDIDOS_DEVOS[ID_FECHA_DEVOL],V_DIM_TIEMPO[ID_FECHA]))
```

**Dependencias:**

- #Medidas[.Ventas (Devolución) € sin IVA]

### .% Devolución Comercial sin IVA

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.00\ %;-0.00\ %;0.00\ % |

**Fórmula DAX**

```dax
-DIVIDE('#Medidas'[.Devolución Comercial sin IVA],[Ventas: Importe € sin impuesto])
```

**Dependencias:**

- #Medidas[.Devolución Comercial sin IVA]
- #Medidas[Ventas: Importe € sin impuesto]

### .(-) Ventas (Devolución) € Excepción Filtro Fecha

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
CALCULATE(-[.Ventas (Devolución) €],USERELATIONSHIP(PEDIDOS_DEVOS[ID_FECHA_DEVOL],V_DIM_TIEMPO[ID_FECHA]),ALL(PEDIDOS_DEVOS[ID_FECHA_DEVOL]))
```

**Dependencias:**

- #Medidas[.Ventas (Devolución) €]

### .Ventas (Venta) € A-1 Excepción Filtro Fecha

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
CALCULATE([.Ventas (Venta) €],USERELATIONSHIP(V_DIM_TIEMPO[FECHA_MISMO_DIA_COMERCIAL],PEDIDOS_DEVOS[ID_FECHA_DEVOL]))
```

**Dependencias:**

- #Medidas[.Ventas (Venta) €]

### .Venta € Fecha Devol

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | #,0.00\ "€";-#,0.00\ "€";#,0.00\ "€" |

**Fórmula DAX**

```dax
CALCULATE(
    CALCULATE(
        [Ventas: Importe €],
        FILTER(ALL(TIPO_MOVIMIENTO), TIPO_MOVIMIENTO[DESCRIPCION] = "VENTA")
    ),
    ALL(V_DIM_TIEMPO)
)
```

**Dependencias:**

- #Medidas[Ventas: Importe €]

### .(-) Ventas (Devolución) € A-1 2

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
CALCULATE(-[.Ventas (Devolución) € A-1],USERELATIONSHIP(PEDIDOS_DEVOS[ID_FECHA_DEVOL],PEDIDOS_DEVOS[ID_FECHA]))
```

**Dependencias:**

- #Medidas[.Ventas (Devolución) € A-1]

### .Devolución € A-1 Fecha Devol Proyectado

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | #,0.00\ "€";-#,0.00\ "€";#,0.00\ "€" |

**Fórmula DAX**

```dax
CALCULATE(
    -[Ventas: Importe €],
    FILTER(ALL(TIPO_MOVIMIENTO), TIPO_MOVIMIENTO[DESCRIPCION] = "DEVOLUCION"),
    USERELATIONSHIP(V_DIM_TIEMPO[FECHA_MISMO_DIA_COMERCIAL],PEDIDOS_DEVOS[ID_FECHA]),  -- Relaciona la fecha del pedido con el año anterior
    DATEADD(PEDIDOS_DEVOS[ID_FECHA_DEVOL], -364, DAY)  -- Proyecta los valores un año adelante
)
```

**Dependencias:**

- #Medidas[Ventas: Importe €]

### .Venta € A-1 Fecha Devol

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | #,0.00\ "€";-#,0.00\ "€";#,0.00\ "€" |

**Fórmula DAX**

```dax
CALCULATE(
    CALCULATE(
        [Ventas: Importe €],
        USERELATIONSHIP(V_DIM_TIEMPO[FECHA_MISMO_DIA_COMERCIAL], PEDIDOS_DEVOS[ID_FECHA]),  -- Relaciona la fecha del pedido con el año anterior
        DATEADD(PEDIDOS_DEVOS[ID_FECHA_DEVOL], -364, DAY),  -- Proyecta los valores un año adelante
        FILTER(ALL(TIPO_MOVIMIENTO), TIPO_MOVIMIENTO[DESCRIPCION] = "VENTA")
    ),
    ALL(V_DIM_TIEMPO)
)
```

**Dependencias:**

- #Medidas[Ventas: Importe €]

### .Devolución € A-1 Fecha Devol

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
CALCULATE(
    -[Ventas: Importe €],
    FILTER(ALL(TIPO_MOVIMIENTO), TIPO_MOVIMIENTO[DESCRIPCION] = "DEVOLUCION"),
    USERELATIONSHIP(V_DIM_TIEMPO[FECHA_MISMO_DIA_COMERCIAL], PEDIDOS_DEVOS[ID_FECHA])  -- Relaciona la fecha del pedido con el año anterior
)
```

**Dependencias:**

- #Medidas[Ventas: Importe €]

### .Var Venta € Fecha Devol

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
DIVIDE([.Venta € Fecha Devol],[.Venta € A-1 Fecha Devol])-1
```

**Dependencias:**

- #Medidas[.Venta € Fecha Devol]
- #Medidas[.Venta € A-1 Fecha Devol]

### .Var Devolución € Fecha Devol

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
DIVIDE([.Devolución € Fecha Devol],[.Devolución € A-1 Fecha Devol Proyectado])-1
```

**Dependencias:**

- #Medidas[.Devolución € Fecha Devol]
- #Medidas[.Devolución € A-1 Fecha Devol Proyectado]

### .ConteoPorRango

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
VAR Dias = [.Lag Devolución (días)]  -- Medida con la diferencia de fechas
RETURN 
SWITCH(
    TRUE(),
    Dias <= 7, "0-7 días",
    Dias <= 15, "8-15 días",
    Dias <= 30, "16-30 días",
    Dias <= 60, "31-60 días",
    "Más de 60 días"
)
```

**Dependencias:**

- #Medidas[.Lag Devolución (días)]

### .Excepción Filtro Canal

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Integer |
| Formato | 0 |

**Fórmula DAX**

```dax
CALCULATE(
    [Ventas: Importe €],
    ALL(LOCALIZACION[CANAL_VENTA],'LOCALIZACION'[CANAL_VENTA_ORDEN])
)
```

**Dependencias:**

- #Medidas[Ventas: Importe €]

### .Peso Canal

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.00\ %;-0.00\ %;0.00\ % |

**Fórmula DAX**

```dax
DIVIDE([Ventas: Importe €],'#Medidas'[.Excepción Filtro Canal],0)
```

**Dependencias:**

- #Medidas[Ventas: Importe €]
- #Medidas[.Excepción Filtro Canal]

### .Peso Canal A-1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
CALCULATE([.Peso Canal],
USERELATIONSHIP(V_DIM_TIEMPO[FECHA_MISMO_DIA_COMERCIAL],PEDIDOS_DEVOS[ID_FECHA]))
```

**Dependencias:**

- #Medidas[.Peso Canal]

### .YOY p.p. %Canal

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
ROUND(CALCULATE(
    ([.Peso Canal]-[.Peso Canal A-1])*100),
1)
```

**Dependencias:**

- #Medidas[.Peso Canal]
- #Medidas[.Peso Canal A-1]

### .PESO CANAL % V2

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
VAR TOTAL= 
CALCULATE(
        SUM(PEDIDOS_DEVOS[IMPORTE_EUROS]),
        ALL('LOCALIZACION'[CANAL_VENTA],'LOCALIZACION'[CANAL_VENTA_ORDEN]))  -- Se quita el filtro de CANAL
RETURN
TOTAL --DIVIDE([Ventas: Importe €],TOTAL,0)
```

## 6. Informe Semanal KPIs Operativos

Archivo de origen: `Informe Semanal KPIs Operativos.Report/definition/reportExtensions.json`.

Índice de medidas:

- % SINT (tabla Medidas)
- Subpedidos_SINT (tabla Medidas)
- DCount_Subpedidos (tabla Medidas)
- %SINT acumulado año (tabla Medidas)
- .Cesta Media PVP (tabla #Medidas)
- .Cesta media Unidades (tabla #Medidas)
- .% Devolución (tabla #Medidas)
- .Ventas (Venta) € sin impuesto (tabla #Medidas)
- .Ventas (Devolución) € sin impuesto (tabla #Medidas)
- .PVP Medio (tabla #Medidas)
- .%SINT (uds) (tabla #Medidas)
- .% SINT (uds) A1 (tabla #Medidas)
- .%SINT (uds) YOY p.p. (tabla #Medidas)
- .YOY %FS p.p. (tabla #Medidas)
- .YOY Rotura % p.p. (tabla #Medidas)
- .Numero de Subpedidos Instant Delivery (tabla #Medidas)
- .% Instant Delivery (tabla #Medidas)
- .Numero de Subpedidos Instant Delivery A1 (tabla #Medidas)
- .% Instant Delivery A1 (tabla #Medidas)
- .% Instant Delivery YOY p.p. (tabla #Medidas)
- .Cesta Media Unidades A1 (tabla #Medidas)
- .YOY AOU (tabla #Medidas)
- .PVP Medio A1 (tabla #Medidas)
- .Cesta Media PVP A1 (tabla #Medidas)
- .YOY Cesta Media PVP (tabla #Medidas)
- .Numero de Subpedidos NO Instant Delivery (tabla #Medidas)
- .Saldo V2022 Venta € sin impuesto (tabla #Medidas)
- .Peso Saldo V2022 (tabla #Medidas)
- .Saldo V2021 Venta € sin impuesto (tabla #Medidas)
- .Peso Saldo V2021 (tabla #Medidas)
- .Numero de Pedidos Tienda (tabla #Medidas)
- .Numero de Pedidos Drop point (tabla #Medidas)
- .Numero de Pedidos Standard (tabla #Medidas)
- .Numero de Pedidos Express (tabla #Medidas)
- .Numero de Pedidos Otros (tabla #Medidas)
- .Numero de Pedidos SameDay (tabla #Medidas)
- .% Pedidos Drop point (tabla #Medidas)
- .% Pedidos Tienda (tabla #Medidas)
- .% Pedidos Standard (tabla #Medidas)
- .% Pedidos SameDay (tabla #Medidas)
- .% Pedidos Otros (tabla #Medidas)
- .% Pedidos Express (tabla #Medidas)
- .Venta Promo (tabla #Medidas)
- .Peso Venta Promo (EN PRUEBA) (tabla #Medidas)
- .Excepción Filtro Tipo de Pago (tabla #Medidas)
- .Peso Tipo de Pago (tabla #Medidas)
- .Número de Pedidos con FS (tabla #Medidas)
- .Peso Tipo de Pago A-1 (tabla #Medidas)
- .Peso Tipo de Pago vs A-1 (tabla #Medidas)
- .Peso Tipo de Pago 1S (tabla #Medidas)
- .Peso Tipo de Pago S-1 (tabla #Medidas)
- .Peso Tipo de Pago vs S-1 (tabla #Medidas)

### % SINT

| Campo | Valor |
|---|---|
| Tabla | Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
DIVIDE(Medidas[Subpedidos_SINT], [DCount_Subpedidos])
```

**Dependencias:**

- Medidas[Subpedidos_SINT]
- Medidas[DCount_Subpedidos]

### Subpedidos_SINT

| Campo | Valor |
|---|---|
| Tabla | Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
CALCULATE(
    DISTINCTCOUNT(PEDIDOS_DEVOS[ID_SUBPEDIDO]),
    FILTER('TIPO_ORIGEN', TIPO_ORIGEN[TIPO_ORIGEN] = "SINT (TIENDA)")
)
```

### DCount_Subpedidos

| Campo | Valor |
|---|---|
| Tabla | Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
DISTINCTCOUNT(PEDIDOS_DEVOS[ID_SUBPEDIDO])
```

### %SINT acumulado año

| Campo | Valor |
|---|---|
| Tabla | Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
CALCULATE(
    [% SINT],
    ALL(TIEMPO[NumeroSemana])
)
```

**Dependencias:**

- Medidas[% SINT]

### .Cesta Media PVP

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | #,0.00\ "€";-#,0.00\ "€";#,0.00\ "€" |

**Fórmula DAX**

```dax
DIVIDE([Ventas: Importe €], [Numero de Pedidos])
```

**Dependencias:**

- #Medidas[Ventas: Importe €]
- #Medidas[Numero de Pedidos]

### .Cesta media Unidades

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.00 |

**Fórmula DAX**

```dax
DIVIDE(SUM('PEDIDOS_DEVOS'[UNIDADES]), [Numero de Pedidos])
```

**Dependencias:**

- #Medidas[Numero de Pedidos]

### .% Devolución

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
DIVIDE(
	-[.Ventas (Devolución) € sin impuesto],
	[.Ventas (Venta) € sin impuesto]
)
```

**Dependencias:**

- #Medidas[.Ventas (Devolución) € sin impuesto]
- #Medidas[.Ventas (Venta) € sin impuesto]

### .Ventas (Venta) € sin impuesto

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | #,0.00\ "€";-#,0.00\ "€";#,0.00\ "€" |

**Fórmula DAX**

```dax
CALCULATE(
	[Ventas: Importe € sin impuesto],
	'TIPO_MOVIMIENTO'[DESCRIPCION] IN { "VENTA" }
)
```

**Dependencias:**

- #Medidas[Ventas: Importe € sin impuesto]

### .Ventas (Devolución) € sin impuesto

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
CALCULATE(
	[Ventas: Importe € sin impuesto],
	'TIPO_MOVIMIENTO'[DESCRIPCION] IN { "DEVOLUCION" }
)
```

**Dependencias:**

- #Medidas[Ventas: Importe € sin impuesto]

### .PVP Medio

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | #,0.00\ "€";-#,0.00\ "€";#,0.00\ "€" |

**Fórmula DAX**

```dax
DIVIDE([Ventas: Importe €], [Ventas: Unidades])
```

**Dependencias:**

- #Medidas[Ventas: Importe €]
- #Medidas[Ventas: Unidades]

### .%SINT (uds)

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.00\ %;-0.00\ %;0.00\ % |

**Fórmula DAX**

```dax
DIVIDE([Ventas: Unidades Sint], [Ventas: Unidades])
```

**Dependencias:**

- #Medidas[Ventas: Unidades Sint]
- #Medidas[Ventas: Unidades]

### .% SINT (uds) A1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.00\ %;-0.00\ %;0.00\ % |

**Fórmula DAX**

```dax
DIVIDE(
	[Ventas: Unidades Sint mmdd com A1],
	[Ventas: Unidades mmdd com A1]
)
```

**Dependencias:**

- #Medidas[Ventas: Unidades Sint mmdd com A1]
- #Medidas[Ventas: Unidades mmdd com A1]

### .%SINT (uds) YOY p.p.

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.00\ %;-0.00\ %;0.00\ % |

**Fórmula DAX**

```dax
[.%SINT (uds)] - [.% SINT (uds) A1]
```

**Dependencias:**

- #Medidas[.%SINT (uds)]
- #Medidas[.% SINT (uds) A1]

### .YOY %FS p.p.

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
[Porcentaje de Pedidos con Freeshiping %] - [Porcentaje de Pedidos con Freeshiping % mmdd com A1]
```

**Dependencias:**

- #Medidas[Porcentaje de Pedidos con Freeshiping %]
- #Medidas[Porcentaje de Pedidos con Freeshiping % mmdd com A1]

### .YOY Rotura % p.p.

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
[Rotura %] - [Rotura % A1]
```

**Dependencias:**

- #Medidas[Rotura %]
- #Medidas[Rotura % A1]

### .Numero de Subpedidos Instant Delivery

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
CALCULATE(
	[Numero de Subpedidos],
	'TIPO ENVIO'[TIPO_ENVIO_SUBPEDIDO] IN { "Instant Delivery" }
)
```

**Dependencias:**

- #Medidas[Numero de Subpedidos]

### .% Instant Delivery

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.00\ %;-0.00\ %;0.00\ % |

**Fórmula DAX**

```dax
DIVIDE([.Numero de Subpedidos Instant Delivery], [Numero de Subpedidos])
```

**Dependencias:**

- #Medidas[.Numero de Subpedidos Instant Delivery]
- #Medidas[Numero de Subpedidos]

### .Numero de Subpedidos Instant Delivery A1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
CALCULATE(
	[Numero de Subpedidos mmdd com A1],
	'TIPO ENVIO'[TIPO_ENVIO_SUBPEDIDO] IN { "Instant Delivery" }
)
```

**Dependencias:**

- #Medidas[Numero de Subpedidos mmdd com A1]

### .% Instant Delivery A1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.00\ %;-0.00\ %;0.00\ % |

**Fórmula DAX**

```dax
DIVIDE(
	[.Numero de Subpedidos Instant Delivery A1],
	[Numero de Subpedidos mmdd com A1]
)
```

**Dependencias:**

- #Medidas[.Numero de Subpedidos Instant Delivery A1]
- #Medidas[Numero de Subpedidos mmdd com A1]

### .% Instant Delivery YOY p.p.

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.00\ %;-0.00\ %;0.00\ % |

**Fórmula DAX**

```dax
[.% Instant Delivery] - [.% Instant Delivery A1]
```

**Dependencias:**

- #Medidas[.% Instant Delivery]
- #Medidas[.% Instant Delivery A1]

### .Cesta Media Unidades A1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.00 |

**Fórmula DAX**

```dax
DIVIDE([Ventas: Unidades mmdd com A1], [Numero de Pedidos A1])
```

**Dependencias:**

- #Medidas[Ventas: Unidades mmdd com A1]
- #Medidas[Numero de Pedidos A1]

### .YOY AOU

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.00 |

**Fórmula DAX**

```dax
[.Cesta media Unidades] - [.Cesta Media Unidades A1]
```

**Dependencias:**

- #Medidas[.Cesta media Unidades]
- #Medidas[.Cesta Media Unidades A1]

### .PVP Medio A1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
DIVIDE([Ventas: Importe € mmdd com A1], [Ventas: Unidades mmdd com A1])
```

**Dependencias:**

- #Medidas[Ventas: Importe € mmdd com A1]
- #Medidas[Ventas: Unidades mmdd com A1]

### .Cesta Media PVP A1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | #,0.00\ "€";-#,0.00\ "€";#,0.00\ "€" |

**Fórmula DAX**

```dax
DIVIDE([Ventas: Importe € mmdd com A1], [Numero de Pedidos A1])
```

**Dependencias:**

- #Medidas[Ventas: Importe € mmdd com A1]
- #Medidas[Numero de Pedidos A1]

### .YOY Cesta Media PVP

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.00\ %;-0.00\ %;0.00\ % |

**Fórmula DAX**

```dax
VAR __BASELINE_VALUE = [.Cesta media PVP A1]
VAR __VALUE_TO_COMPARE = [.Cesta Media PVP]
RETURN
	IF(
		NOT ISBLANK(__VALUE_TO_COMPARE),
		DIVIDE(__VALUE_TO_COMPARE - __BASELINE_VALUE, __BASELINE_VALUE)
	)
```

**Dependencias:**

- #Medidas[.Cesta Media PVP A1]
- #Medidas[.Cesta Media PVP]

### .Numero de Subpedidos NO Instant Delivery

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
[Numero de Subpedidos] - [.Numero de Subpedidos Instant Delivery]
```

**Dependencias:**

- #Medidas[Numero de Subpedidos]
- #Medidas[.Numero de Subpedidos Instant Delivery]

### .Saldo V2022 Venta € sin impuesto

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
CALCULATE(
	[Ventas: Importe € sin impuesto],
	'ARTICULO_MCC'[CAMPAIGN] IN { "V2022" }
)
```

**Dependencias:**

- #Medidas[Ventas: Importe € sin impuesto]

### .Peso Saldo V2022

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.00\ %;-0.00\ %;0.00\ % |

**Fórmula DAX**

```dax
DIVIDE(
	[.Saldo V2022 Venta € sin impuesto],
	[Ventas: Importe € sin impuesto]
)
```

**Dependencias:**

- #Medidas[.Saldo V2022 Venta € sin impuesto]
- #Medidas[Ventas: Importe € sin impuesto]

### .Saldo V2021 Venta € sin impuesto

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
CALCULATE(
	[Ventas: Importe € sin impuesto],
	'ARTICULO_MCC'[CAMPAIGN] IN { "V2021" }
)
```

**Dependencias:**

- #Medidas[Ventas: Importe € sin impuesto]

### .Peso Saldo V2021

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.00\ %;-0.00\ %;0.00\ % |

**Fórmula DAX**

```dax
DIVIDE(
	[.Saldo V2021 Venta € sin impuesto],
	[Ventas: Importe € sin impuesto]
)
```

**Dependencias:**

- #Medidas[.Saldo V2021 Venta € sin impuesto]
- #Medidas[Ventas: Importe € sin impuesto]

### .Numero de Pedidos Tienda

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
CALCULATE(
	[Numero de Pedidos],
	'TIPO ENVIO'[TIPO_ENVIO_PEDIDO] IN { "Tienda" }
)
```

**Dependencias:**

- #Medidas[Numero de Pedidos]

### .Numero de Pedidos Drop point

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
CALCULATE(
	[Numero de Pedidos],
	'TIPO ENVIO'[TIPO_ENVIO_PEDIDO] IN { "Drop point" }
)
```

**Dependencias:**

- #Medidas[Numero de Pedidos]

### .Numero de Pedidos Standard

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
CALCULATE(
	[Numero de Pedidos],
	'TIPO ENVIO'[TIPO_ENVIO_PEDIDO] IN { "Standard" }
)
```

**Dependencias:**

- #Medidas[Numero de Pedidos]

### .Numero de Pedidos Express

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
CALCULATE(
	[Numero de Pedidos],
	'TIPO ENVIO'[TIPO_ENVIO_PEDIDO] IN { "Express" }
)
```

**Dependencias:**

- #Medidas[Numero de Pedidos]

### .Numero de Pedidos Otros

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
CALCULATE(
	[Numero de Pedidos],
	'TIPO ENVIO'[TIPO_ENVIO_PEDIDO] IN { "Otros" }
)
```

**Dependencias:**

- #Medidas[Numero de Pedidos]

### .Numero de Pedidos SameDay

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
CALCULATE(
	[Numero de Pedidos],
	'TIPO ENVIO'[TIPO_ENVIO_PEDIDO] IN { "SameDay" }
)
```

**Dependencias:**

- #Medidas[Numero de Pedidos]

### .% Pedidos Drop point

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.00\ %;-0.00\ %;0.00\ % |

**Fórmula DAX**

```dax
DIVIDE([.Numero de Pedidos Drop point], [Numero de Pedidos])
```

**Dependencias:**

- #Medidas[.Numero de Pedidos Drop point]
- #Medidas[Numero de Pedidos]

### .% Pedidos Tienda

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.00\ %;-0.00\ %;0.00\ % |

**Fórmula DAX**

```dax
DIVIDE([.Numero de Pedidos Tienda], [Numero de Pedidos])
```

**Dependencias:**

- #Medidas[.Numero de Pedidos Tienda]
- #Medidas[Numero de Pedidos]

### .% Pedidos Standard

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.00\ %;-0.00\ %;0.00\ % |

**Fórmula DAX**

```dax
DIVIDE([.Numero de Pedidos Standard], [Numero de Pedidos])
```

**Dependencias:**

- #Medidas[.Numero de Pedidos Standard]
- #Medidas[Numero de Pedidos]

### .% Pedidos SameDay

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.00\ %;-0.00\ %;0.00\ % |

**Fórmula DAX**

```dax
DIVIDE([.Numero de Pedidos SameDay], [Numero de Pedidos])
```

**Dependencias:**

- #Medidas[.Numero de Pedidos SameDay]
- #Medidas[Numero de Pedidos]

### .% Pedidos Otros

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.00\ %;-0.00\ %;0.00\ % |

**Fórmula DAX**

```dax
DIVIDE([.Numero de Pedidos Otros], [Numero de Pedidos])
```

**Dependencias:**

- #Medidas[.Numero de Pedidos Otros]
- #Medidas[Numero de Pedidos]

### .% Pedidos Express

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.00\ %;-0.00\ %;0.00\ % |

**Fórmula DAX**

```dax
DIVIDE([.Numero de Pedidos Express], [Numero de Pedidos])
```

**Dependencias:**

- #Medidas[.Numero de Pedidos Express]
- #Medidas[Numero de Pedidos]

### .Venta Promo

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
CALCULATE(
	[Ventas: Importe € sin impuesto],
	'PEDIDOS_DEVOS'[PROMOCION] IN { "Promocionado" }
)
```

**Dependencias:**

- #Medidas[Ventas: Importe € sin impuesto]

### .Peso Venta Promo (EN PRUEBA)

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.00\ %;-0.00\ %;0.00\ % |

**Fórmula DAX**

```dax
DIVIDE([.Venta Promo], [Ventas: Importe € sin impuesto])
```

**Dependencias:**

- #Medidas[.Venta Promo]
- #Medidas[Ventas: Importe € sin impuesto]

### .Excepción Filtro Tipo de Pago

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | #,0 |

**Fórmula DAX**

```dax
CALCULATE(
    [Ventas: Importe €],
    ALL(TIPO_PAGO[TIPO_PAGO])
)
```

**Dependencias:**

- #Medidas[Ventas: Importe €]

### .Peso Tipo de Pago

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
DIVIDE([Ventas: Importe €],'#Medidas'[.Excepción Filtro Tipo de Pago],0)
```

**Dependencias:**

- #Medidas[Ventas: Importe €]
- #Medidas[.Excepción Filtro Tipo de Pago]

### .Número de Pedidos con FS

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
COUNTROWS(
FILTER(
    SUMMARIZE(
        PEDIDOS_DEVOS,
        PEDIDOS_DEVOS[ID_PEDIDO],
    "Ingreso de Transporte",SUM(PEDIDOS_DEVOS[INGRESO_TRANSPORTE])
    ),
    [Ingreso de Transporte]=0||ISBLANK([Ingreso de Transporte])
)
)
```

### .Peso Tipo de Pago A-1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
CALCULATE([.Peso Tipo de Pago],
USERELATIONSHIP(V_DIM_TIEMPO[FECHA_MISMO_DIA_COMERCIAL],PEDIDOS_DEVOS[ID_FECHA]))
```

**Dependencias:**

- #Medidas[.Peso Tipo de Pago]

### .Peso Tipo de Pago vs A-1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
[.Peso Tipo de Pago]-[.Peso Tipo de Pago A-1]
```

**Dependencias:**

- #Medidas[.Peso Tipo de Pago]
- #Medidas[.Peso Tipo de Pago A-1]

### .Peso Tipo de Pago 1S

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
CALCULATE(
    [.Peso Tipo de Pago],
    FILTER(ALL(V_DIM_TIEMPO[ID_FECHA]),V_DIM_TIEMPO[ID_FECHA]>(MAX(V_DIM_TIEMPO[ID_FECHA])-7)&&V_DIM_TIEMPO[ID_FECHA]<=(MAX(V_DIM_TIEMPO[ID_FECHA]))
)
)
```

**Dependencias:**

- #Medidas[.Peso Tipo de Pago]

### .Peso Tipo de Pago S-1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
CALCULATE(
    [.Peso Tipo de Pago 1S],
    USERELATIONSHIP(V_DIM_TIEMPO[FECHA_SEMANA_ANTERIOR],PEDIDOS_DEVOS[ID_FECHA])
)
```

**Dependencias:**

- #Medidas[.Peso Tipo de Pago 1S]

### .Peso Tipo de Pago vs S-1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
[.Peso Tipo de Pago 1S]-[.Peso Tipo de Pago S-1]
```

**Dependencias:**

- #Medidas[.Peso Tipo de Pago 1S]
- #Medidas[.Peso Tipo de Pago S-1]

## 7. KPIs Operativos

Archivo de origen: `KPIs Operativos.Report/definition/reportExtensions.json`.

Índice de medidas:

- % SINT (tabla Medidas)
- Subpedidos_SINT (tabla Medidas)
- DCount_Subpedidos (tabla Medidas)
- %SINT acumulado año (tabla Medidas)
- .Cesta Media PVP (tabla #Medidas)
- .Cesta media Unidades (tabla #Medidas)
- .% Devolución (tabla #Medidas)
- .Ventas (Venta) € (tabla #Medidas)
- .Ventas (Devolución) € (tabla #Medidas)
- .PVP Medio (tabla #Medidas)
- .%SINT (uds) (tabla #Medidas)
- .% SINT (uds) A1 (tabla #Medidas)
- .%SINT (uds) YOY p.p. (tabla #Medidas)
- .YOY %FS p.p. (tabla #Medidas)
- .YOY Rotura % p.p. (tabla #Medidas)
- .Numero de Subpedidos Instant Delivery (tabla #Medidas)
- .% Instant Delivery (tabla #Medidas)
- .Numero de Subpedidos Instant Delivery A1 (tabla #Medidas)
- .% Instant Delivery A1 (tabla #Medidas)
- .% Instant Delivery YOY p.p. (tabla #Medidas)
- .Cesta Media Unidades A1 (tabla #Medidas)
- .YOY AOU (tabla #Medidas)
- .PVP Medio A1 (tabla #Medidas)
- .Cesta Media PVP A1 (tabla #Medidas)
- .YOY Cesta Media PVP (tabla #Medidas)
- .Numero de Subpedidos NO Instant Delivery (tabla #Medidas)
- .Saldo V2022 Venta € sin impuesto (tabla #Medidas)
- .Peso Saldo V2022 (tabla #Medidas)
- .Saldo V2021 Venta € sin impuesto (tabla #Medidas)
- .Peso Saldo V2021 (tabla #Medidas)
- .Numero de Pedidos Tienda (tabla #Medidas)
- .Numero de Pedidos Drop point (tabla #Medidas)
- .Numero de Pedidos Standard (tabla #Medidas)
- .Numero de Pedidos Express (tabla #Medidas)
- .Numero de Pedidos Otros (tabla #Medidas)
- .Numero de Pedidos SameDay (tabla #Medidas)
- .% Pedidos Drop point (tabla #Medidas)
- .% Pedidos Tienda (tabla #Medidas)
- .% Pedidos Standard (tabla #Medidas)
- .% Pedidos SameDay (tabla #Medidas)
- .% Pedidos Otros (tabla #Medidas)
- .% Pedidos Express (tabla #Medidas)
- .Venta Promo (tabla #Medidas)
- .Peso Venta Promo (EN PRUEBA) (tabla #Medidas)
- .Uds / SP (tabla #Medidas)
- .Numero de Pedidos sin FS (tabla #Medidas)
- .Ingreso/Pedido sin FS (tabla #Medidas)
- .Ingreso de Transporte (tabla #Medidas)
- .Excepción Filtro Tipo Origen UDS (tabla #Medidas)
- .Peso Tipo Origen UDS (tabla #Medidas)
- .Excepción Filtro Tipo Origen SP (tabla #Medidas)
- .Peso Tipo Origen SP (tabla #Medidas)
- .Numero de Subpedidos USA (tabla #Medidas)
- .Numero de Subpedidos LOGIS (tabla #Medidas)
- .%Subpedidos LOGIS (tabla #Medidas)
- .%Subpedidos USA (tabla #Medidas)
- .Numero de Unidades LOGIS (tabla #Medidas)
- .Numero de Unidades USA (tabla #Medidas)
- .%Unidades LOGIS (tabla #Medidas)
- .%Unidades USA (tabla #Medidas)
- .YOY uds/SP (tabla #Medidas)
- .Uds/SP A-1 (tabla #Medidas)
- .Unidades Trendyol (tabla #Medidas)
- .Numero de Unidades Trendyol (tabla #Medidas)
- .Numero de Unidades Web Propia (tabla #Medidas)
- .%Unidades Trendyol (tabla #Medidas)
- .%Unidades Web Propia (tabla #Medidas)
- .Venta Trendyol sin IVA (tabla #Medidas)
- .Venta Web Propia sin IVA (tabla #Medidas)
- .%Venta Trendyol sin IVA (tabla #Medidas)
- .%Venta Web Propia sin IVA (tabla #Medidas)
- .YOY PVP Medio (tabla #Medidas)
- .Excepción Filtro Tipo de Pago (tabla #Medidas)
- .Peso Tipo de Pago (tabla #Medidas)
- .Peso Tipo de Pago A-1 (tabla #Medidas)
- .Peso Tipo de Pago vs A-1 (tabla #Medidas)
- .% Devolución A-1 (tabla #Medidas)
- .Devolución Comercial (tabla #Medidas)
- .% Devolución Comercial (tabla #Medidas)
- .% Devolución Comercial A-1 (tabla #Medidas)
- .Devolución Comercial A-1 (tabla #Medidas)
- .YOY p.p. %Devolución (tabla #Medidas)
- .YOY p.p. %Devolución Comercial (tabla #Medidas)
- .Excepción Filtro Sección (tabla #Medidas)
- .Peso Sección (tabla #Medidas)
- .Peso Sección A-1 (tabla #Medidas)
- .YOY p.p. %Sección (tabla #Medidas)
- .Excepción Filtro Producto (tabla #Medidas)
- .Peso Producto (tabla #Medidas)
- .Peso Producto A-1 (tabla #Medidas)
- .YOY p.p. %Producto (tabla #Medidas)
- .Excepción Filtro Dispositivo (tabla #Medidas)
- .Peso Dispositivo (tabla #Medidas)
- .Peso Dispositivo A-1 (tabla #Medidas)
- .YOY p.p. %Dispositivo (tabla #Medidas)
- .Excepción Filtro Origen (tabla #Medidas)
- .Peso Origen (tabla #Medidas)
- .Peso Origen A-1 (tabla #Medidas)
- .YOY p.p. %Origen (tabla #Medidas)
- .Excepción Filtro Envío (tabla #Medidas)
- .Peso Envío (tabla #Medidas)
- .Peso Envío A-1 (tabla #Medidas)
- .YOY p.p. %Envío (tabla #Medidas)
- .Excepción Filtro Familia (tabla #Medidas)
- .Peso Familia (tabla #Medidas)
- .Unidades Instant Delivery (tabla #Medidas)
- .% Uds Instant Delivery / Uds SINT (tabla #Medidas)
- .Excepción Filtro Mercado (tabla #Medidas)
- .Peso Mercado (tabla #Medidas)
- .Peso Mercado A-1 (tabla #Medidas)
- .YOY p.p. %Mercado (tabla #Medidas)
- .Rangos PVP (tabla #Medidas)
- .Cantidad Saldo 140 (tabla #Medidas)
- .Cantidad Temporada 142 (tabla #Medidas)
- .Cantidad Saldo 143 (tabla #Medidas)
- .Cantidad Saldo (tabla #Medidas)
- .Cantidad Temporada 145 (tabla #Medidas)
- .Cantidad Temporada 148 (tabla #Medidas)
- .Cantidad Temporada (tabla #Medidas)
- .Cestas Clasificacion (tabla #Medidas)

### % SINT

| Campo | Valor |
|---|---|
| Tabla | Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
DIVIDE(Medidas[Subpedidos_SINT], [DCount_Subpedidos])
```

**Dependencias:**

- Medidas[Subpedidos_SINT]
- Medidas[DCount_Subpedidos]

### Subpedidos_SINT

| Campo | Valor |
|---|---|
| Tabla | Medidas |
| Tipo de dato | Double |

**Fórmula DAX**

```dax
CALCULATE(
    DISTINCTCOUNT(PEDIDOS_DEVOS[ID_SUBPEDIDO]),
    FILTER('TIPO_ORIGEN', TIPO_ORIGEN[TIPO_ORIGEN] = "SINT (TIENDA)")
)
```

### DCount_Subpedidos

| Campo | Valor |
|---|---|
| Tabla | Medidas |
| Tipo de dato | Double |

**Fórmula DAX**

```dax
DISTINCTCOUNT(PEDIDOS_DEVOS[ID_SUBPEDIDO])
```

### %SINT acumulado año

| Campo | Valor |
|---|---|
| Tabla | Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
CALCULATE(
    [% SINT],
    ALL(TIEMPO[NumeroSemana])
)
```

**Dependencias:**

- Medidas[% SINT]

### .Cesta Media PVP

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | #,0.00\ "€";-#,0.00\ "€";#,0.00\ "€" |

**Fórmula DAX**

```dax
DIVIDE([Ventas: Importe €], [Numero de Pedidos])
```

**Dependencias:**

- #Medidas[Ventas: Importe €]
- #Medidas[Numero de Pedidos]

### .Cesta media Unidades

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0 |

**Fórmula DAX**

```dax
DIVIDE(SUM('PEDIDOS_DEVOS'[UNIDADES]), [Numero de Pedidos])
```

**Dependencias:**

- #Medidas[Numero de Pedidos]

### .% Devolución

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
DIVIDE(
	-[.Ventas (Devolución) €],
	[.Ventas (Venta) €]
)
```

**Dependencias:**

- #Medidas[.Ventas (Devolución) €]
- #Medidas[.Ventas (Venta) €]

### .Ventas (Venta) €

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | #,0.00\ "€";-#,0.00\ "€";#,0.00\ "€" |

**Fórmula DAX**

```dax
CALCULATE(
	[Ventas: Importe €],
	'TIPO_MOVIMIENTO'[DESCRIPCION] IN { "VENTA" }
)
```

**Dependencias:**

- #Medidas[Ventas: Importe €]

### .Ventas (Devolución) €

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |

**Fórmula DAX**

```dax
CALCULATE(
	[Ventas: Importe €],
	'TIPO_MOVIMIENTO'[DESCRIPCION] IN { "DEVOLUCION" }
)
```

**Dependencias:**

- #Medidas[Ventas: Importe €]

### .PVP Medio

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | #,0.00\ "€";-#,0.00\ "€";#,0.00\ "€" |

**Fórmula DAX**

```dax
DIVIDE([Ventas: Importe €], [Ventas: Unidades])
```

**Dependencias:**

- #Medidas[Ventas: Importe €]
- #Medidas[Ventas: Unidades]

### .%SINT (uds)

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
DIVIDE([Ventas: Unidades Sint], [Ventas: Unidades])
```

**Dependencias:**

- #Medidas[Ventas: Unidades Sint]
- #Medidas[Ventas: Unidades]

### .% SINT (uds) A1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
DIVIDE(
	[Ventas: Unidades Sint mmdd com A1],
	[Ventas: Unidades mmdd com A1]
)
```

**Dependencias:**

- #Medidas[Ventas: Unidades Sint mmdd com A1]
- #Medidas[Ventas: Unidades mmdd com A1]

### .%SINT (uds) YOY p.p.

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0 |

**Fórmula DAX**

```dax
CALCULATE(
([.%SINT (uds)] - [.% SINT (uds) A1])*100)
```

**Dependencias:**

- #Medidas[.%SINT (uds)]
- #Medidas[.% SINT (uds) A1]

### .YOY %FS p.p.

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0 |

**Fórmula DAX**

```dax
CALCULATE(
([Porcentaje de Pedidos con Freeshiping %] - [Porcentaje de Pedidos con Freeshiping % mmdd com A1])*100)
```

**Dependencias:**

- #Medidas[Porcentaje de Pedidos con Freeshiping %]
- #Medidas[Porcentaje de Pedidos con Freeshiping % mmdd com A1]

### .YOY Rotura % p.p.

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0 |

**Fórmula DAX**

```dax
CALCULATE(
([Rotura %] - [Rotura % A1])*100)
```

**Dependencias:**

- #Medidas[Rotura %]
- #Medidas[Rotura % A1]

### .Numero de Subpedidos Instant Delivery

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |

**Fórmula DAX**

```dax
CALCULATE(
	[Numero de Subpedidos],
	'TIPO ENVIO'[TIPO_ENVIO_SUBPEDIDO] IN { "Instant Delivery" }
)
```

**Dependencias:**

- #Medidas[Numero de Subpedidos]

### .% Instant Delivery

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.00\ %;-0.00\ %;0.00\ % |

**Fórmula DAX**

```dax
DIVIDE([.Numero de Subpedidos Instant Delivery], [Numero de Subpedidos])
```

**Dependencias:**

- #Medidas[.Numero de Subpedidos Instant Delivery]
- #Medidas[Numero de Subpedidos]

### .Numero de Subpedidos Instant Delivery A1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |

**Fórmula DAX**

```dax
CALCULATE(
	[Numero de Subpedidos mmdd com A1],
	'TIPO ENVIO'[TIPO_ENVIO_SUBPEDIDO] IN { "Instant Delivery" }
)
```

**Dependencias:**

- #Medidas[Numero de Subpedidos mmdd com A1]

### .% Instant Delivery A1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.00\ %;-0.00\ %;0.00\ % |

**Fórmula DAX**

```dax
DIVIDE(
	[.Numero de Subpedidos Instant Delivery A1],
	[Numero de Subpedidos mmdd com A1]
)
```

**Dependencias:**

- #Medidas[.Numero de Subpedidos Instant Delivery A1]
- #Medidas[Numero de Subpedidos mmdd com A1]

### .% Instant Delivery YOY p.p.

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.00\ %;-0.00\ %;0.00\ % |

**Fórmula DAX**

```dax
[.% Instant Delivery] - [.% Instant Delivery A1]
```

**Dependencias:**

- #Medidas[.% Instant Delivery]
- #Medidas[.% Instant Delivery A1]

### .Cesta Media Unidades A1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.00 |

**Fórmula DAX**

```dax
DIVIDE([Ventas: Unidades mmdd com A1], [Numero de Pedidos A1])
```

**Dependencias:**

- #Medidas[Ventas: Unidades mmdd com A1]
- #Medidas[Numero de Pedidos A1]

### .YOY AOU

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0 |

**Fórmula DAX**

```dax
[.Cesta media Unidades] - [.Cesta Media Unidades A1]
```

**Dependencias:**

- #Medidas[.Cesta media Unidades]
- #Medidas[.Cesta Media Unidades A1]

### .PVP Medio A1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | #,0.00\ "€";-#,0.00\ "€";#,0.00\ "€" |

**Fórmula DAX**

```dax
DIVIDE([Ventas: Importe € mmdd com A1], [Ventas: Unidades mmdd com A1])
```

**Dependencias:**

- #Medidas[Ventas: Importe € mmdd com A1]
- #Medidas[Ventas: Unidades mmdd com A1]

### .Cesta Media PVP A1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | #,0.00\ "€";-#,0.00\ "€";#,0.00\ "€" |

**Fórmula DAX**

```dax
DIVIDE([Ventas: Importe € mmdd com A1], [Numero de Pedidos A1])
```

**Dependencias:**

- #Medidas[Ventas: Importe € mmdd com A1]
- #Medidas[Numero de Pedidos A1]

### .YOY Cesta Media PVP

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
VAR __BASELINE_VALUE = [.Cesta media PVP A1]
VAR __VALUE_TO_COMPARE = [.Cesta Media PVP]
RETURN
	IF(
		NOT ISBLANK(__VALUE_TO_COMPARE),
		DIVIDE(__VALUE_TO_COMPARE - __BASELINE_VALUE, __BASELINE_VALUE)
	)
```

**Dependencias:**

- #Medidas[.Cesta Media PVP A1]
- #Medidas[.Cesta Media PVP]

### .Numero de Subpedidos NO Instant Delivery

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |

**Fórmula DAX**

```dax
[Numero de Subpedidos] - [.Numero de Subpedidos Instant Delivery]
```

**Dependencias:**

- #Medidas[Numero de Subpedidos]
- #Medidas[.Numero de Subpedidos Instant Delivery]

### .Saldo V2022 Venta € sin impuesto

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |

**Fórmula DAX**

```dax
CALCULATE(
	[Ventas: Importe € sin impuesto],
	'ARTICULO_MCC'[CAMPAIGN] IN { "V2022" }
)
```

**Dependencias:**

- #Medidas[Ventas: Importe € sin impuesto]

### .Peso Saldo V2022

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.00\ %;-0.00\ %;0.00\ % |

**Fórmula DAX**

```dax
DIVIDE(
	[.Saldo V2022 Venta € sin impuesto],
	[Ventas: Importe € sin impuesto]
)
```

**Dependencias:**

- #Medidas[.Saldo V2022 Venta € sin impuesto]
- #Medidas[Ventas: Importe € sin impuesto]

### .Saldo V2021 Venta € sin impuesto

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |

**Fórmula DAX**

```dax
CALCULATE(
	[Ventas: Importe € sin impuesto],
	'ARTICULO_MCC'[CAMPAIGN] IN { "V2021" }
)
```

**Dependencias:**

- #Medidas[Ventas: Importe € sin impuesto]

### .Peso Saldo V2021

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.00\ %;-0.00\ %;0.00\ % |

**Fórmula DAX**

```dax
DIVIDE(
	[.Saldo V2021 Venta € sin impuesto],
	[Ventas: Importe € sin impuesto]
)
```

**Dependencias:**

- #Medidas[.Saldo V2021 Venta € sin impuesto]
- #Medidas[Ventas: Importe € sin impuesto]

### .Numero de Pedidos Tienda

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |

**Fórmula DAX**

```dax
CALCULATE(
	[Numero de Pedidos],
	'TIPO ENVIO'[TIPO_ENVIO_PEDIDO] IN { "Tienda" }
)
```

**Dependencias:**

- #Medidas[Numero de Pedidos]

### .Numero de Pedidos Drop point

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |

**Fórmula DAX**

```dax
CALCULATE(
	[Numero de Pedidos],
	'TIPO ENVIO'[TIPO_ENVIO_PEDIDO] IN { "Drop point" }
)
```

**Dependencias:**

- #Medidas[Numero de Pedidos]

### .Numero de Pedidos Standard

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |

**Fórmula DAX**

```dax
CALCULATE(
	[Numero de Pedidos],
	'TIPO ENVIO'[TIPO_ENVIO_PEDIDO] IN { "Standard" }
)
```

**Dependencias:**

- #Medidas[Numero de Pedidos]

### .Numero de Pedidos Express

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |

**Fórmula DAX**

```dax
CALCULATE(
	[Numero de Pedidos],
	'TIPO ENVIO'[TIPO_ENVIO_PEDIDO] IN { "Express" }
)
```

**Dependencias:**

- #Medidas[Numero de Pedidos]

### .Numero de Pedidos Otros

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |

**Fórmula DAX**

```dax
CALCULATE(
	[Numero de Pedidos],
	'TIPO ENVIO'[TIPO_ENVIO_PEDIDO] IN { "Otros" }
)
```

**Dependencias:**

- #Medidas[Numero de Pedidos]

### .Numero de Pedidos SameDay

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |

**Fórmula DAX**

```dax
CALCULATE(
	[Numero de Pedidos],
	'TIPO ENVIO'[TIPO_ENVIO_PEDIDO] IN { "SameDay" }
)
```

**Dependencias:**

- #Medidas[Numero de Pedidos]

### .% Pedidos Drop point

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.00\ %;-0.00\ %;0.00\ % |

**Fórmula DAX**

```dax
DIVIDE([.Numero de Pedidos Drop point], [Numero de Pedidos])
```

**Dependencias:**

- #Medidas[.Numero de Pedidos Drop point]
- #Medidas[Numero de Pedidos]

### .% Pedidos Tienda

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.00\ %;-0.00\ %;0.00\ % |

**Fórmula DAX**

```dax
DIVIDE([.Numero de Pedidos Tienda], [Numero de Pedidos])
```

**Dependencias:**

- #Medidas[.Numero de Pedidos Tienda]
- #Medidas[Numero de Pedidos]

### .% Pedidos Standard

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.00\ %;-0.00\ %;0.00\ % |

**Fórmula DAX**

```dax
DIVIDE([.Numero de Pedidos Standard], [Numero de Pedidos])
```

**Dependencias:**

- #Medidas[.Numero de Pedidos Standard]
- #Medidas[Numero de Pedidos]

### .% Pedidos SameDay

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.00\ %;-0.00\ %;0.00\ % |

**Fórmula DAX**

```dax
DIVIDE([.Numero de Pedidos SameDay], [Numero de Pedidos])
```

**Dependencias:**

- #Medidas[.Numero de Pedidos SameDay]
- #Medidas[Numero de Pedidos]

### .% Pedidos Otros

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.00\ %;-0.00\ %;0.00\ % |

**Fórmula DAX**

```dax
DIVIDE([.Numero de Pedidos Otros], [Numero de Pedidos])
```

**Dependencias:**

- #Medidas[.Numero de Pedidos Otros]
- #Medidas[Numero de Pedidos]

### .% Pedidos Express

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.00\ %;-0.00\ %;0.00\ % |

**Fórmula DAX**

```dax
DIVIDE([.Numero de Pedidos Express], [Numero de Pedidos])
```

**Dependencias:**

- #Medidas[.Numero de Pedidos Express]
- #Medidas[Numero de Pedidos]

### .Venta Promo

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |

**Fórmula DAX**

```dax
CALCULATE(
	[Ventas: Importe € sin impuesto],
	'PEDIDOS_DEVOS'[PROMOCION] IN { "Promocionado" }
)
```

**Dependencias:**

- #Medidas[Ventas: Importe € sin impuesto]

### .Peso Venta Promo (EN PRUEBA)

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.00\ %;-0.00\ %;0.00\ % |

**Fórmula DAX**

```dax
DIVIDE([.Venta Promo], [Ventas: Importe € sin impuesto])
```

**Dependencias:**

- #Medidas[.Venta Promo]
- #Medidas[Ventas: Importe € sin impuesto]

### .Uds / SP

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0 |

**Fórmula DAX**

```dax
DIVIDE([Ventas: Unidades], [Numero de Subpedidos])
```

**Dependencias:**

- #Medidas[Ventas: Unidades]
- #Medidas[Numero de Subpedidos]

### .Numero de Pedidos sin FS

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |

**Fórmula DAX**

```dax
[Numero de Pedidos]-[Numero de Pedidos con FreeShiping]
```

**Dependencias:**

- #Medidas[Numero de Pedidos]
- #Medidas[Numero de Pedidos con FreeShiping]

### .Ingreso/Pedido sin FS

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.00 |

**Fórmula DAX**

```dax
'#Medidas'[Ingreso Transporte €]/[.Numero de Pedidos sin FS]
```

**Dependencias:**

- #Medidas[Ingreso Transporte €]
- #Medidas[.Numero de Pedidos sin FS]

### .Ingreso de Transporte

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.00 |

**Fórmula DAX**

```dax
SUM(PEDIDOS_DEVOS[INGRESO_TRANSPORTE])
```

### .Excepción Filtro Tipo Origen UDS

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |

**Fórmula DAX**

```dax
CALCULATE(
    [Ventas: Unidades],
    ALL(TIPO_ORIGEN[NOMBRE_ALMACEN])
)
```

**Dependencias:**

- #Medidas[Ventas: Unidades]

### .Peso Tipo Origen UDS

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
DIVIDE([Ventas: Unidades],'#Medidas'[.Excepción Filtro Tipo Origen UDS],0)
```

**Dependencias:**

- #Medidas[Ventas: Unidades]
- #Medidas[.Excepción Filtro Tipo Origen UDS]

### .Excepción Filtro Tipo Origen SP

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |

**Fórmula DAX**

```dax
CALCULATE(
    [Numero de Subpedidos],
    ALL(TIPO_ORIGEN[NOMBRE_ALMACEN])
)
```

**Dependencias:**

- #Medidas[Numero de Subpedidos]

### .Peso Tipo Origen SP

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
DIVIDE([Numero de Subpedidos],'#Medidas'[.Excepción Filtro Tipo Origen SP],0)
```

**Dependencias:**

- #Medidas[Numero de Subpedidos]
- #Medidas[.Excepción Filtro Tipo Origen SP]

### .Numero de Subpedidos USA

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |

**Fórmula DAX**

```dax
CALCULATE(
	[Numero de Subpedidos],
	'TIPO_ORIGEN'[NOMBRE_ALMACEN] IN { "USA" }
)
```

**Dependencias:**

- #Medidas[Numero de Subpedidos]

### .Numero de Subpedidos LOGIS

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |

**Fórmula DAX**

```dax
CALCULATE(
	[Numero de Subpedidos],
	'TIPO_ORIGEN'[NOMBRE_ALMACEN] IN { "LOGIS" }
)
```

**Dependencias:**

- #Medidas[Numero de Subpedidos]

### .%Subpedidos LOGIS

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
DIVIDE([.Numero de Subpedidos LOGIS],[Numero de Subpedidos],0)
```

**Dependencias:**

- #Medidas[.Numero de Subpedidos LOGIS]
- #Medidas[Numero de Subpedidos]

### .%Subpedidos USA

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
DIVIDE([.Numero de Subpedidos USA],[Numero de Subpedidos],0)
```

**Dependencias:**

- #Medidas[.Numero de Subpedidos USA]
- #Medidas[Numero de Subpedidos]

### .Numero de Unidades LOGIS

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.00\ %;-0.00\ %;0.00\ % |

**Fórmula DAX**

```dax
CALCULATE(
	[Ventas: Unidades],
	'TIPO_ORIGEN'[NOMBRE_ALMACEN] IN { "LOGIS" }
)
```

**Dependencias:**

- #Medidas[Ventas: Unidades]

### .Numero de Unidades USA

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
CALCULATE(
	[Ventas: Unidades],
	'TIPO_ORIGEN'[NOMBRE_ALMACEN] IN { "USA" }
)
```

**Dependencias:**

- #Medidas[Ventas: Unidades]

### .%Unidades LOGIS

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
DIVIDE([.Numero de Unidades LOGIS],[Ventas: Unidades],0)
```

**Dependencias:**

- #Medidas[.Numero de Unidades LOGIS]
- #Medidas[Ventas: Unidades]

### .%Unidades USA

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
DIVIDE([.Numero de Unidades USA],[Ventas: Unidades],0)
```

**Dependencias:**

- #Medidas[.Numero de Unidades USA]
- #Medidas[Ventas: Unidades]

### .YOY uds/SP

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0 |

**Fórmula DAX**

```dax
[Unidades medias por Subpedido]-[.Uds/SP A-1]
```

**Dependencias:**

- #Medidas[Unidades medias por Subpedido]
- #Medidas[.Uds/SP A-1]

### .Uds/SP A-1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0 |

**Fórmula DAX**

```dax
[Ventas: Unidades mmdd com A1]/[Numero de Subpedidos mmdd com A1]
```

**Dependencias:**

- #Medidas[Ventas: Unidades mmdd com A1]
- #Medidas[Numero de Subpedidos mmdd com A1]

### .Unidades Trendyol

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |

**Fórmula DAX**

```dax
DIVIDE
```

### .Numero de Unidades Trendyol

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |

**Fórmula DAX**

```dax
CALCULATE(
	[Ventas: Unidades],
	'LOCALIZACION'[CANAL_VENTA] IN { "Trendyol" }
)
```

**Dependencias:**

- #Medidas[Ventas: Unidades]

### .Numero de Unidades Web Propia

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |

**Fórmula DAX**

```dax
CALCULATE(
	[Ventas: Unidades],
	'LOCALIZACION'[CANAL_VENTA] IN { "Web Propia" }
)
```

**Dependencias:**

- #Medidas[Ventas: Unidades]

### .%Unidades Trendyol

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
DIVIDE([.Numero de Unidades Trendyol],[Ventas: Unidades],0)
```

**Dependencias:**

- #Medidas[.Numero de Unidades Trendyol]
- #Medidas[Ventas: Unidades]

### .%Unidades Web Propia

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
DIVIDE([.Numero de Unidades Web Propia],[Ventas: Unidades],0)
```

**Dependencias:**

- #Medidas[.Numero de Unidades Web Propia]
- #Medidas[Ventas: Unidades]

### .Venta Trendyol sin IVA

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |

**Fórmula DAX**

```dax
CALCULATE(
	[Ventas: Importe € sin impuesto],
	'LOCALIZACION'[CANAL_VENTA] IN { "Trendyol" }
)
```

**Dependencias:**

- #Medidas[Ventas: Importe € sin impuesto]

### .Venta Web Propia sin IVA

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |

**Fórmula DAX**

```dax
CALCULATE(
	[Ventas: Importe € sin impuesto],
	'LOCALIZACION'[CANAL_VENTA] IN { "Web Propia" }
)
```

**Dependencias:**

- #Medidas[Ventas: Importe € sin impuesto]

### .%Venta Trendyol sin IVA

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
DIVIDE([.Venta Trendyol sin IVA],[Ventas: Importe € sin impuesto],0)
```

**Dependencias:**

- #Medidas[.Venta Trendyol sin IVA]
- #Medidas[Ventas: Importe € sin impuesto]

### .%Venta Web Propia sin IVA

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |

**Fórmula DAX**

```dax
DIVIDE([.Venta Web Propia sin IVA],[Ventas: Importe € sin impuesto],0)
```

**Dependencias:**

- #Medidas[.Venta Web Propia sin IVA]
- #Medidas[Ventas: Importe € sin impuesto]

### .YOY PVP Medio

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
VAR __BASELINE_VALUE = [.PVP Medio A1]
VAR __VALUE_TO_COMPARE = [.PVP Medio]
RETURN
	IF(
		NOT ISBLANK(__VALUE_TO_COMPARE),
		DIVIDE(__VALUE_TO_COMPARE - __BASELINE_VALUE, __BASELINE_VALUE)
	)
```

**Dependencias:**

- #Medidas[.PVP Medio A1]
- #Medidas[.PVP Medio]

### .Excepción Filtro Tipo de Pago

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |

**Fórmula DAX**

```dax
CALCULATE(
    [Ventas: Importe €],
    ALL(TIPO_PAGO[TIPO_PAGO])
)
```

**Dependencias:**

- #Medidas[Ventas: Importe €]

### .Peso Tipo de Pago

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
DIVIDE([Ventas: Importe €],'#Medidas'[.Excepción Filtro Tipo de Pago],0)
```

**Dependencias:**

- #Medidas[Ventas: Importe €]
- #Medidas[.Excepción Filtro Tipo de Pago]

### .Peso Tipo de Pago A-1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
CALCULATE([.Peso Tipo de Pago],
USERELATIONSHIP(V_DIM_TIEMPO[FECHA_MISMO_DIA_COMERCIAL],PEDIDOS_DEVOS[ID_FECHA]))
```

**Dependencias:**

- #Medidas[.Peso Tipo de Pago]

### .Peso Tipo de Pago vs A-1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0 |

**Fórmula DAX**

```dax
CALCULATE(
([.Peso Tipo de Pago]-[.Peso Tipo de Pago A-1])*100)
```

**Dependencias:**

- #Medidas[.Peso Tipo de Pago]
- #Medidas[.Peso Tipo de Pago A-1]

### .% Devolución A-1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
CALCULATE(
    '#Medidas'[.% Devolución],USERELATIONSHIP(V_DIM_TIEMPO[FECHA_MISMO_DIA_COMERCIAL],PEDIDOS_DEVOS[ID_FECHA]))
```

**Dependencias:**

- #Medidas[.% Devolución]

### .Devolución Comercial

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | #,0.00\ "€";-#,0.00\ "€";#,0.00\ "€" |

**Fórmula DAX**

```dax
CALCULATE(
    [.Ventas (Devolución) €],USERELATIONSHIP(PEDIDOS_DEVOS[ID_FECHA_DEVOL],V_DIM_TIEMPO[ID_FECHA]))
```

**Dependencias:**

- #Medidas[.Ventas (Devolución) €]

### .% Devolución Comercial

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
-DIVIDE('#Medidas'[.Devolución Comercial],[Ventas: Importe €])
```

**Dependencias:**

- #Medidas[.Devolución Comercial]
- #Medidas[Ventas: Importe €]

### .% Devolución Comercial A-1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
-DIVIDE(
    '#Medidas'[.Devolución Comercial A-1],
    [Ventas: Importe € mmdd com A1])
```

**Dependencias:**

- #Medidas[.Devolución Comercial A-1]
- #Medidas[Ventas: Importe € mmdd com A1]

### .Devolución Comercial A-1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | #,0.00\ "€";-#,0.00\ "€";#,0.00\ "€" |

**Fórmula DAX**

```dax
CALCULATE(
    [.Ventas (Devolución) €],USERELATIONSHIP(PEDIDOS_DEVOS[ID_FECHA_DEVOL],V_DIM_TIEMPO[FECHA_MISMO_DIA_COMERCIAL]))
```

**Dependencias:**

- #Medidas[.Ventas (Devolución) €]

### .YOY p.p. %Devolución

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0 |

**Fórmula DAX**

```dax
ROUND(CALCULATE(
    ('#Medidas'[.% Devolución]-'#Medidas'[.% Devolución A-1])*100),
1)
```

**Dependencias:**

- #Medidas[.% Devolución]
- #Medidas[.% Devolución A-1]

### .YOY p.p. %Devolución Comercial

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |

**Fórmula DAX**

```dax
ROUND(CALCULATE(
    ('#Medidas'[.% Devolución Comercial]-'#Medidas'[.% Devolución Comercial A-1])*100),
1)
```

**Dependencias:**

- #Medidas[.% Devolución Comercial]
- #Medidas[.% Devolución Comercial A-1]

### .Excepción Filtro Sección

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |

**Fórmula DAX**

```dax
CALCULATE(
    [Ventas: Importe €],
    ALL(ARTICULO_MCC[SECTION])
)
```

**Dependencias:**

- #Medidas[Ventas: Importe €]

### .Peso Sección

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
DIVIDE([Ventas: Importe €],'#Medidas'[.Excepción Filtro Sección],0)
```

**Dependencias:**

- #Medidas[Ventas: Importe €]
- #Medidas[.Excepción Filtro Sección]

### .Peso Sección A-1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
CALCULATE([.Peso Sección],
USERELATIONSHIP(V_DIM_TIEMPO[FECHA_MISMO_DIA_COMERCIAL],PEDIDOS_DEVOS[ID_FECHA]))
```

**Dependencias:**

- #Medidas[.Peso Sección]

### .YOY p.p. %Sección

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |

**Fórmula DAX**

```dax
ROUND(CALCULATE(
    ([.Peso Sección]-[.Peso Sección A-1])*100),
1)
&" p.p."
```

**Dependencias:**

- #Medidas[.Peso Sección]
- #Medidas[.Peso Sección A-1]

### .Excepción Filtro Producto

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |

**Fórmula DAX**

```dax
CALCULATE(
    [Ventas: Importe €],
    ALL(ARTICULO_MCC[PRODUCT])
)
```

**Dependencias:**

- #Medidas[Ventas: Importe €]

### .Peso Producto

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
DIVIDE([Ventas: Importe €],'#Medidas'[.Excepción Filtro Producto],0)
```

**Dependencias:**

- #Medidas[Ventas: Importe €]
- #Medidas[.Excepción Filtro Producto]

### .Peso Producto A-1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
CALCULATE([.Peso Producto],
USERELATIONSHIP(V_DIM_TIEMPO[FECHA_MISMO_DIA_COMERCIAL],PEDIDOS_DEVOS[ID_FECHA]))
```

**Dependencias:**

- #Medidas[.Peso Producto]

### .YOY p.p. %Producto

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |

**Fórmula DAX**

```dax
ROUND(CALCULATE(
    ([.Peso Producto]-[.Peso Producto A-1])*100),
1)
&" p.p."
```

**Dependencias:**

- #Medidas[.Peso Producto]
- #Medidas[.Peso Producto A-1]

### .Excepción Filtro Dispositivo

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |

**Fórmula DAX**

```dax
CALCULATE(
    [Ventas: Importe €],
    ALL(DISPOSITIVO[DESCRIPCION]))-CALCULATE(
    [Ventas: Importe €],DISPOSITIVO[DESCRIPCION]="Aplicación Tienda")
```

**Dependencias:**

- #Medidas[Ventas: Importe €]

### .Peso Dispositivo

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
DIVIDE([Ventas: Importe €],'#Medidas'[.Excepción Filtro Dispositivo],0)
```

**Dependencias:**

- #Medidas[Ventas: Importe €]
- #Medidas[.Excepción Filtro Dispositivo]

### .Peso Dispositivo A-1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
CALCULATE([.Peso Dispositivo],
USERELATIONSHIP(V_DIM_TIEMPO[FECHA_MISMO_DIA_COMERCIAL],PEDIDOS_DEVOS[ID_FECHA]))
```

**Dependencias:**

- #Medidas[.Peso Dispositivo]

### .YOY p.p. %Dispositivo

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |

**Fórmula DAX**

```dax
ROUND(CALCULATE(
    ([.Peso Dispositivo]-[.Peso Dispositivo A-1])*100),
1)
```

**Dependencias:**

- #Medidas[.Peso Dispositivo]
- #Medidas[.Peso Dispositivo A-1]

### .Excepción Filtro Origen

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |

**Fórmula DAX**

```dax
CALCULATE(
    [Ventas: Importe €],
    ALL(TIPO_ORIGEN[TIPO_ORIGEN])
)-CALCULATE([Ventas: Importe €],TIPO_ORIGEN[TIPO_ORIGEN]="SINT +")
```

**Dependencias:**

- #Medidas[Ventas: Importe €]

### .Peso Origen

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
DIVIDE([Ventas: Importe €],'#Medidas'[.Excepción Filtro Origen],0)
```

**Dependencias:**

- #Medidas[Ventas: Importe €]
- #Medidas[.Excepción Filtro Origen]

### .Peso Origen A-1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
CALCULATE([.Peso Origen],
USERELATIONSHIP(V_DIM_TIEMPO[FECHA_MISMO_DIA_COMERCIAL],PEDIDOS_DEVOS[ID_FECHA]))
```

**Dependencias:**

- #Medidas[.Peso Origen]

### .YOY p.p. %Origen

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |

**Fórmula DAX**

```dax
ROUND(CALCULATE(
    ([.Peso Origen]-[.Peso Origen A-1])*100),
1)
&" p.p."
```

**Dependencias:**

- #Medidas[.Peso Origen]
- #Medidas[.Peso Origen A-1]

### .Excepción Filtro Envío

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |

**Fórmula DAX**

```dax
CALCULATE(
    [Numero de Pedidos],
    ALL('TIPO ENVIO'[TIPO_ENVIO_PEDIDO])
)
```

**Dependencias:**

- #Medidas[Numero de Pedidos]

### .Peso Envío

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
DIVIDE([Numero de Pedidos],'#Medidas'[.Excepción Filtro Envío],0)
```

**Dependencias:**

- #Medidas[Numero de Pedidos]
- #Medidas[.Excepción Filtro Envío]

### .Peso Envío A-1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
CALCULATE([.Peso Envío],
USERELATIONSHIP(V_DIM_TIEMPO[FECHA_MISMO_DIA_COMERCIAL],PEDIDOS_DEVOS[ID_FECHA]))
```

**Dependencias:**

- #Medidas[.Peso Envío]

### .YOY p.p. %Envío

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |

**Fórmula DAX**

```dax
ROUND(CALCULATE(
    ([.Peso Envío]-[.Peso Envío A-1])*100),
1)
```

**Dependencias:**

- #Medidas[.Peso Envío]
- #Medidas[.Peso Envío A-1]

### .Excepción Filtro Familia

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |

**Fórmula DAX**

```dax
CALCULATE(
    [Ventas: Importe €],
    ALL(ARTICULO_MCC[FAMILY])
)
```

**Dependencias:**

- #Medidas[Ventas: Importe €]

### .Peso Familia

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
DIVIDE([Ventas: Importe €],'#Medidas'[.Excepción Filtro Familia],0)
```

**Dependencias:**

- #Medidas[Ventas: Importe €]
- #Medidas[.Excepción Filtro Familia]

### .Unidades Instant Delivery

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |

**Fórmula DAX**

```dax
CALCULATE([Ventas: Unidades],'TIPO ENVIO'[TIPO_ENVIO_SUBPEDIDO]="Instant Delivery")
```

**Dependencias:**

- #Medidas[Ventas: Unidades]

### .% Uds Instant Delivery / Uds SINT

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
[.Unidades Instant Delivery]/[Ventas: Unidades Sint]
```

**Dependencias:**

- #Medidas[.Unidades Instant Delivery]
- #Medidas[Ventas: Unidades Sint]

### .Excepción Filtro Mercado

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |

**Fórmula DAX**

```dax
CALCULATE(
    [Ventas: Importe €],
    ALL(PAIS[DESCRIPCION])
)
```

**Dependencias:**

- #Medidas[Ventas: Importe €]

### .Peso Mercado

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
DIVIDE([Ventas: Importe €],'#Medidas'[.Excepción Filtro Mercado],0)
```

**Dependencias:**

- #Medidas[Ventas: Importe €]
- #Medidas[.Excepción Filtro Mercado]

### .Peso Mercado A-1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |

**Fórmula DAX**

```dax
CALCULATE([.Peso Mercado],
USERELATIONSHIP(V_DIM_TIEMPO[FECHA_MISMO_DIA_COMERCIAL],PEDIDOS_DEVOS[ID_FECHA]))
```

**Dependencias:**

- #Medidas[.Peso Mercado]

### .YOY p.p. %Mercado

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0 |

**Fórmula DAX**

```dax
ROUND(CALCULATE(
    ([.Peso Mercado]-[.Peso Mercado A-1])*100),
1)
```

**Dependencias:**

- #Medidas[.Peso Mercado]
- #Medidas[.Peso Mercado A-1]

### .Rangos PVP

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |

**Fórmula DAX**

```dax
SWITCH(
TRUE(),
[.PVP Medio] <= 10,"0-10",
10 < [.PVP Medio] <= 20, "10-20",
"Más de 20")
```

**Dependencias:**

- #Medidas[.PVP Medio]

### .Cantidad Saldo 140

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |

**Fórmula DAX**

```dax
CALCULATE(
    SUM(PEDIDOS_DEVOS[UNIDADES]),
    PEDIDOS_DEVOS[ID_CAMPANA_PERIODO] = 140
)
```

### .Cantidad Temporada 142

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |

**Fórmula DAX**

```dax
CALCULATE(
    SUM(PEDIDOS_DEVOS[UNIDADES]),
    PEDIDOS_DEVOS[ID_CAMPANA_PERIODO] = 142
)
```

### .Cantidad Saldo 143

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |

**Fórmula DAX**

```dax
CALCULATE(
    SUM(PEDIDOS_DEVOS[UNIDADES]),
    PEDIDOS_DEVOS[ID_CAMPANA_PERIODO] = 143
)
```

### .Cantidad Saldo

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |

**Fórmula DAX**

```dax
[.Cantidad Saldo 140]+[.Cantidad Saldo 143]
```

**Dependencias:**

- #Medidas[.Cantidad Saldo 140]
- #Medidas[.Cantidad Saldo 143]

### .Cantidad Temporada 145

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |

**Fórmula DAX**

```dax
CALCULATE(
    SUM(PEDIDOS_DEVOS[UNIDADES]),
    PEDIDOS_DEVOS[ID_CAMPANA_PERIODO] = 145
)
```

### .Cantidad Temporada 148

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |

**Fórmula DAX**

```dax
CALCULATE(
    SUM(PEDIDOS_DEVOS[UNIDADES]),
    PEDIDOS_DEVOS[ID_CAMPANA_PERIODO] = 148
)
```

### .Cantidad Temporada

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |

**Fórmula DAX**

```dax
[.Cantidad Temporada 142]+[.Cantidad Temporada 145]+[.Cantidad Temporada 148]
```

**Dependencias:**

- #Medidas[.Cantidad Temporada 142]
- #Medidas[.Cantidad Temporada 145]
- #Medidas[.Cantidad Temporada 148]

### .Cestas Clasificacion

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |

**Fórmula DAX**

```dax
SWITCH(
    TRUE(),
    SUMX(
        ADDCOLUMNS(
            VALUES(PEDIDOS_DEVOS[ID_PEDIDO]),
            "TotalSaldo", CALCULATE(SUM(PEDIDOS_DEVOS[UNIDADES]),TEMPORADA[ID_CAMPANA_PERIODO]="Saldo"),
            "TotalTemporada", CALCULATE(SUM(PEDIDOS_DEVOS[UNIDADES]),TEMPORADA[ID_CAMPANA_PERIODO]="Temporada")
        ),
        [TotalSaldo] > 0 && [TotalTemporada] > 0
    ), "Mixta",
    SUMX(
        ADDCOLUMNS(
            VALUES(PEDIDOS_DEVOS[ID_PEDIDO]),
            "TotalSaldo", CALCULATE(SUM(PEDIDOS_DEVOS[UNIDADES]),TEMPORADA[ID_CAMPANA_PERIODO]="Saldo"),
            "TotalTemporada", CALCULATE(SUM(PEDIDOS_DEVOS[UNIDADES]),TEMPORADA[ID_CAMPANA_PERIODO]="Temporada")
        ),
        [TotalSaldo] > 0 && [TotalTemporada] = 0
    ), "Saldo",
    SUMX(
        ADDCOLUMNS(
            VALUES(PEDIDOS_DEVOS[ID_PEDIDO]),
            "TotalSaldo", CALCULATE(SUM(PEDIDOS_DEVOS[UNIDADES]),TEMPORADA[ID_CAMPANA_PERIODO]="Saldo"),
            "TotalTemporada", CALCULATE(SUM(PEDIDOS_DEVOS[UNIDADES]),TEMPORADA[ID_CAMPANA_PERIODO]="Temporada")
        ),
        [TotalSaldo] = 0 && [TotalTemporada] > 0
    ), "Temporada",
    "Error"
)
```

## 8. Online performance overview

Archivo de origen: `Online performance overview.Report/definition/reportExtensions.json`.

Índice de medidas:

- .Cesta media A1 (tabla #Medidas)
- .Variacion cesta media (tabla #Medidas)
- .Cesta media uds A1 (tabla #Medidas)
- .PVP Medio (tabla #Medidas)
- .PVP Medio A1 (tabla #Medidas)
- .Venta bruta € (tabla #Medidas)
- .Venta bruta € A1 (tabla #Medidas)
- .Var % venta bruta € vs A-1 (tabla #Medidas)
- .Devolucion € (tabla #Medidas)
- .Devolucion € A1 (tabla #Medidas)
- .% Devolucion € (tabla #Medidas)
- .% Devolucion € A1 (tabla #Medidas)
- .Var % Devolucion € (tabla #Medidas)
- .€ por visita (tabla #Medidas)
- .€ por vista A1 (tabla #Medidas)
- .€ por visita para Aplicación Android (tabla #Medidas)
- .€ por visita para Aplicación IOS (tabla #Medidas)
- .€ por visita para Desktop (tabla #Medidas)
- .€ por visita para Móvil (tabla #Medidas)
- .Venta bruta Uds (tabla #Medidas)
- .Venta bruta € para Pack (tabla #Medidas)
- .Venta bruta € A1 para Pack (tabla #Medidas)
- .Peso venta bruta € para Pack (tabla #Medidas)
- .Peso venta bruta € para Pack A1 (tabla #Medidas)
- .Venta bruta € para Licencia (tabla #Medidas)
- .Venta bruta € A1 para Licencia (tabla #Medidas)
- .Peso venta bruta € A1 Licencia (tabla #Medidas)
- .Peso venta bruta € Licencia (tabla #Medidas)
- .Venta bruta € para Exclusivo Online (tabla #Medidas)
- .Venta bruta € A1 para Exclusivo Online (tabla #Medidas)
- .Peso venta bruta € para Exclusivo Online (tabla #Medidas)
- .Peso venta bruta € para Exclusivo Online A1 (tabla #Medidas)
- .Venta € S-1 (tabla #Medidas)
- .Var% Venta € vs S-1 (tabla #Medidas)
- .Venta bruta € S-1 (tabla #Medidas)
- .Var % venta bruta € vs S-1 (tabla #Medidas)
- .Venta bruta Uds para Exclusivo Online (tabla #Medidas)
- .Var. Peso EO vs A1 (tabla #Medidas)
- Top3_Tipo_pago (tabla #Medidas)
- Medida 2 (tabla #Medidas)
- .Venta bruta € ok (tabla #Medidas)
- Venta bruta para tipo de pago (tabla #Medidas)
- % Venta Bruta Licencia Señora (tabla #Medidas)
- % Venta Bruta Licencia Caballero (tabla #Medidas)
- % Venta Bruta sobre el total Licencia (tabla #Medidas)
- % Venta Bruta sobre el total Exclusivos Online (tabla #Medidas)
- % Venta Bruta Exclusivos Online Caballero (tabla #Medidas)
- % Venta Bruta Exclusivos Online Señora (tabla #Medidas)
- .Grafico Ventas: Importe € mmdd com A1 (tabla #Medidas)
- Var. Peso EO vs A1 p.p (tabla #Medidas)
- Var. Peso EO WP Ropa vs A1 p.p (tabla #Medidas)
- Var. Peso EO MP Ropa vs A1 p.p. (tabla #Medidas)
- Var. Peso Licencia vs A1 p.p (tabla #Medidas)
- Var. Peso Licencia MP Ropa vs A1 p.p (tabla #Medidas)
- Var. Peso Licencia MP+WP Ropa vs A1 p.p (tabla #Medidas)
- Var. Peso Licencia WP Ropa vs A1 p.p (tabla #Medidas)
- Var. Peso Multipacks vs A1 p.p (tabla #Medidas)
- .Var Cesta media uds % (tabla #Medidas)
- Var PVP Medio vs A-1 (tabla #Medidas)
- Var. Rotura vs A1 p.p (tabla #Medidas)
- Var. Free Shipping vs A1 p.p (tabla #Medidas)
- Var. SINT (uds) vs A1 p.p (tabla #Medidas)
- Pedidos con Freeshiping % (tabla #Medidas)
- Num de Pedidos con FreeShiping mmdd com A1_ (tabla #Medidas)
- Pedidos con Freeshiping A-1 % (tabla #Medidas)
- .Venta bruta € para Petite Denim (tabla #Medidas)
- .Peso venta bruta € para Denim Petite (tabla #Medidas)
- .Venta bruta € para Pantalón Denim SRA (tabla #Medidas)
- .Venta bruta € para Pantalón Plana SRA (tabla #Medidas)
- .Venta bruta € para Petite Plana (tabla #Medidas)
- .Peso venta bruta € para Plana Petite (tabla #Medidas)
- .Venta bruta € para Tall Plana (tabla #Medidas)
- .Venta bruta € para Tall Denim (tabla #Medidas)
- .Peso venta bruta € para Plana Tall (tabla #Medidas)
- .Peso venta bruta € para Denim Tall (tabla #Medidas)
- .Ventas: Importe € Online (con ASOS y AY) (tabla #Medidas)
- .Compras M (tabla #Medidas)
- .Compras F (tabla #Medidas)
- .Genero Declarado (tabla #Medidas)
- .Genero Estimado (tabla #Medidas)
- .Genero Desconocido (tabla #Medidas)
- .Peso venta bruta € para STWD (tabla #Medidas)
- .Peso venta bruta € para STWD A1 (tabla #Medidas)
- .Venta bruta € A1 para STWD (tabla #Medidas)
- .Venta bruta € para STWD (tabla #Medidas)
- .Venta bruta Uds para STWD (tabla #Medidas)
- % Venta Bruta sobre el total STWD (tabla #Medidas)
- Measure (tabla #Medidas)
- % Peso Venta € STWD A1 (tabla #Medidas)
- Venta € STWD A1 (tabla #Medidas)
- % Peso Venta € STWD (tabla #Medidas)
- Venta € STWD (tabla #Medidas)
- .Var. Peso STWD vs A1 (tabla #Medidas)
- Venta € crea tu pack (tabla #Medidas)
- Venta € crea tu pack A1 (tabla #Medidas)
- % Venta Bruta sobre el total crea tu pack (tabla #Medidas)
- % Peso Venta € crea tu pack A1 (tabla #Medidas)
- % Peso Venta € crea tu pack (tabla #Medidas)
- .Venta bruta Uds para crea tu pack (tabla #Medidas)
- .Venta bruta € para crea tu pack (tabla #Medidas)
- .Peso venta bruta € para crea tu pack (tabla #Medidas)
- .Peso venta bruta € para crea tu pack A1 (tabla #Medidas)
- .Var. Peso crea tu pack vs A1 (tabla #Medidas)
- .Venta bruta € A1 para crea tu pack (tabla #Medidas)
- Var. Peso STWD vs A1 p.p (tabla #Medidas)
- Var. Peso crea tu pack vs A1 p.p (tabla #Medidas)
- % Venta Bruta Crea tu Pack Caballero (tabla #Medidas)
- % Venta Bruta Crea tu Pack Señora (tabla #Medidas)
- % Venta Bruta STWD Caballero (tabla #Medidas)
- % Venta Bruta STWD Señora (tabla #Medidas)
- Recuento distintivo sku para crea tu pack (tabla #Medidas)
- Recuento distintivo sku para STWD (tabla #Medidas)
- .Venta Bruta Crea tu Pack Señora (tabla #Medidas)
- .Venta Bruta Crea tu Pack Caballero (tabla #Medidas)
- .Venta Bruta STWD Señora (tabla #Medidas)
- .Venta Bruta STWD Caballero (tabla #Medidas)
- .Venta Bruta Licencia Caballero (tabla #Medidas)
- .Venta Bruta Licencia Señora (tabla #Medidas)
- .Venta Bruta EO Señora (tabla #Medidas)
- .Venta Bruta EO Caballero (tabla #Medidas)
- Medida (tabla #Medidas)
- % ventas general length (tabla #Medidas)
- % ventas general: fitting (tabla #Medidas)
- Ventas: general (tabla #Medidas)
- .Venta general para Petite Denim (tabla #Medidas)
- .Venta general para Petite Plana (tabla #Medidas)
- .Venta general para Pantalón Denim SRA (tabla #Medidas)
- .Venta general para Pantalón Plana SRA (tabla #Medidas)
- .Peso venta general para Denim Petite (tabla #Medidas)
- .Peso venta general para Plana Petite (tabla #Medidas)
- .Venta general para Tall Denim (tabla #Medidas)
- .Venta general para Tall Plana (tabla #Medidas)
- .Peso venta general para Plana Tall (tabla #Medidas)
- .Peso venta general para Denim Tall (tabla #Medidas)
- .Venta general para Petite (tabla #Medidas)
- .Venta general para Pantalón SRA (tabla #Medidas)
- .Peso venta general para Petite (tabla #Medidas)
- .Peso venta general para petite A1 (tabla #Medidas)
- .Venta general para Tall (tabla #Medidas)
- .Peso venta general para Tall (tabla #Medidas)
- .Peso venta general para tall A1 (tabla #Medidas)
- Ventas: crecimiento general mmdd com A1 (tabla #Medidas)
- Ventas: crecimiento general mmdd com A1 Petite Denim (tabla #Medidas)
- Ventas: YOY general mmdd com A1 Petite Plana (tabla #Medidas)
- Ventas: YOY general mmdd com A1 Tall Denim (tabla #Medidas)
- Ventas: YOY general mmdd com A1 Tall Plana (tabla #Medidas)
- Ventas: crecimiento Importe € mmdd com A1 (tabla #Medidas)
- Ventas: crecimiento Unidades mmdd com A1 (tabla #Medidas)
- .Venta bruta € mmdd com A1 para Petite Denim (tabla #Medidas)
- Ventas: crecimiento general mmdd com A1 Petite Plana (tabla #Medidas)
- Ventas: crecimiento general mmdd com A1 Tall Denim (tabla #Medidas)
- Ventas: crecimiento general mmdd com A1 Tall Plana (tabla #Medidas)
- .Venta € para Licencia (tabla #Medidas)
- % Venta sobre el total Licencia (tabla #Medidas)
- .Venta Licencia Caballero (tabla #Medidas)
- % Venta Licencia Caballero (tabla #Medidas)
- % Venta Licencia Señora (tabla #Medidas)
- .Venta € A1 para Licencia (tabla #Medidas)
- .Peso venta € A1 Licencia (tabla #Medidas)
- Var. Peso bruta/neta Licencia MP Ropa vs A1 p.p (tabla #Medidas)
- % ventas licencia por isla (tabla #Medidas)
- .Peso venta € Licencia (tabla #Medidas)
- .Venta Licencia Señora (tabla #Medidas)
- Var. Peso Licencia vs A1 p.p bruta/neta (tabla #Medidas)
- Ventas € con licencia (tabla #Medidas)
- Ventas unidades con licencia (tabla #Medidas)
- .Venta € con licencia S-1 (tabla #Medidas)
- .Var% Venta con licencia € vs S-1 (tabla #Medidas)
- % venta sobre el total licencia matriz (tabla #Medidas)
- .Venta € para Exclusivo Online (tabla #Medidas)
- .Venta EO Caballero (tabla #Medidas)
- .Venta EO Señora (tabla #Medidas)
- % Venta sobre el total Exclusivos Online (tabla #Medidas)
- % Venta Exclusivos Online Caballero (tabla #Medidas)
- % Venta Exclusivos Online Señora (tabla #Medidas)
- .Peso venta € para Exclusivo Online (tabla #Medidas)
- .Venta € A1 para Exclusivo Online (tabla #Medidas)
- .Peso bruta € para Exclusivo Online A1 (tabla #Medidas)
- .Venta Uds para Exclusivo Online (tabla #Medidas)
- .Var. Peso bruta/neta EO vs A1 (tabla #Medidas)
- .Peso venta € para Exclusivo Online A1 (tabla #Medidas)
- Var. Peso bruta/neta EO vs A1 p.p (tabla #Medidas)
- Tipo Promo (tabla PEDIDOS_DEVOS)

### .Cesta media A1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | #,0.00 |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
DIVIDE([Ventas: Importe € mmdd com A1], [Numero de Pedidos A1])
```

**Dependencias:**

- #Medidas[Ventas: Importe € mmdd com A1]
- #Medidas[Numero de Pedidos A1]

### .Variacion cesta media

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.00\ %;-0.00\ %;0.00\ % |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
[Cesta Media]/[.Cesta media A1]-1
```

**Dependencias:**

- #Medidas[Cesta Media]
- #Medidas[.Cesta media A1]

### .Cesta media uds A1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | #,0.0 |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
DIVIDE([Ventas: Unidades mmdd com A1], [Numero de Pedidos A1])
```

**Dependencias:**

- #Medidas[Ventas: Unidades mmdd com A1]
- #Medidas[Numero de Pedidos A1]

### .PVP Medio

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | #,0.00 |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
DIVIDE([Ventas: Importe €], [Ventas: Unidades])
```

**Dependencias:**

- #Medidas[Ventas: Importe €]
- #Medidas[Ventas: Unidades]

### .PVP Medio A1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | #,0.00 |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
DIVIDE([Ventas: Importe € mmdd com A1], [Ventas: Unidades mmdd com A1])
```

**Dependencias:**

- #Medidas[Ventas: Importe € mmdd com A1]
- #Medidas[Ventas: Unidades mmdd com A1]

### .Venta bruta €

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | #,0 |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
CALCULATE(
	[Ventas: Importe €],
	'TIPO_MOVIMIENTO'[DESCRIPCION] IN { "VENTA" }
)
```

**Dependencias:**

- #Medidas[Ventas: Importe €]

### .Venta bruta € A1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | #,0\ "€";-#,0\ "€";#,0\ "€" |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
CALCULATE(
	[Ventas: Importe € mmdd com A1],
	'TIPO_MOVIMIENTO'[DESCRIPCION] IN { "VENTA" }
)
```

**Dependencias:**

- #Medidas[Ventas: Importe € mmdd com A1]

### .Var % venta bruta € vs A-1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0\ %;-0\ %;0\ % |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
[.Venta bruta €]/[.Venta bruta € A1]-1
```

**Dependencias:**

- #Medidas[.Venta bruta €]
- #Medidas[.Venta bruta € A1]

### .Devolucion €

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
CALCULATE(
	[Ventas: Importe €],
	'TIPO_MOVIMIENTO'[DESCRIPCION] IN { "DEVOLUCION" }
)
```

**Dependencias:**

- #Medidas[Ventas: Importe €]

### .Devolucion € A1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
CALCULATE(
	[Ventas: Importe € mmdd com A1],
	'TIPO_MOVIMIENTO'[DESCRIPCION] IN { "DEVOLUCION" }
)
```

**Dependencias:**

- #Medidas[Ventas: Importe € mmdd com A1]

### .% Devolucion €

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0\ %;-0\ %;0\ % |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
-[.Devolucion €]/[.Venta bruta €]
```

**Dependencias:**

- #Medidas[.Devolucion €]
- #Medidas[.Venta bruta €]

### .% Devolucion € A1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
-[.Devolucion € A1]/[.Venta bruta € A1]
```

**Dependencias:**

- #Medidas[.Devolucion € A1]
- #Medidas[.Venta bruta € A1]

### .Var % Devolucion €

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.00\ %;-0.00\ %;0.00\ % |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
[.% Devolucion €] - [.% Devolucion € A1]
```

**Dependencias:**

- #Medidas[.% Devolucion €]
- #Medidas[.% Devolucion € A1]

### .€ por visita

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | "€"\ #,0.00;-"€"\ #,0.00;"€"\ #,0.00 |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
DIVIDE([Ventas: Importe €], [Trafico])
```

**Dependencias:**

- #Medidas[Ventas: Importe €]
- #Medidas[Trafico]

### .€ por vista A1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | "€"\ #,0.00;-"€"\ #,0.00;"€"\ #,0.00 |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
DIVIDE([Ventas: Importe € mmdd com A1], [Trafico A1])
```

**Dependencias:**

- #Medidas[Ventas: Importe € mmdd com A1]
- #Medidas[Trafico A1]

### .€ por visita para Aplicación Android

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
CALCULATE(
	[.€ por visita],
	'DISPOSITIVO'[DESCRIPCION] IN { "Aplicación Android" }
)
```

**Dependencias:**

- #Medidas[.€ por visita]

### .€ por visita para Aplicación IOS

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
CALCULATE(
	[.€ por visita],
	'DISPOSITIVO'[DESCRIPCION] IN { "Aplicación IOS" }
)
```

**Dependencias:**

- #Medidas[.€ por visita]

### .€ por visita para Desktop

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
CALCULATE([.€ por visita], 'DISPOSITIVO'[DESCRIPCION] IN { "Desktop" })
```

**Dependencias:**

- #Medidas[.€ por visita]

### .€ por visita para Móvil

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
CALCULATE([.€ por visita], 'DISPOSITIVO'[DESCRIPCION] IN { "Móvil" })
```

**Dependencias:**

- #Medidas[.€ por visita]

### .Venta bruta Uds

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | #,0 |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
CALCULATE(
	[Ventas: Unidades],
	'TIPO_MOVIMIENTO'[DESCRIPCION] IN { "VENTA" }
)
```

**Dependencias:**

- #Medidas[Ventas: Unidades]

### .Venta bruta € para Pack

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | #,0 |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
CALCULATE([.Venta bruta €], 'ARTICULO_MCC'[PACK] IN { "Pack" })
```

**Dependencias:**

- #Medidas[.Venta bruta €]

### .Venta bruta € A1 para Pack

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | \$#,0;(\$#,0);\$#,0 |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
CALCULATE([.Venta bruta € A1], 'ARTICULO_MCC'[PACK] IN { "Pack" })
```

**Dependencias:**

- #Medidas[.Venta bruta € A1]

### .Peso venta bruta € para Pack

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.00\ %;-0.00\ %;0.00\ % |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
DIVIDE([.Venta bruta € para Pack], [.Venta bruta €])
```

**Dependencias:**

- #Medidas[.Venta bruta € para Pack]
- #Medidas[.Venta bruta €]

### .Peso venta bruta € para Pack A1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | #,0.00\ %;-#,0.00\ %;#,0.00\ % |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
DIVIDE([.Venta bruta € A1 para Pack], [.Venta bruta € A1])
```

**Dependencias:**

- #Medidas[.Venta bruta € A1 para Pack]
- #Medidas[.Venta bruta € A1]

### .Venta bruta € para Licencia

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0 |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
CALCULATE([.Venta bruta €], 'ARTICULO_MCC'[LICENCIA] IN { "Licencia" })
```

**Dependencias:**

- #Medidas[.Venta bruta €]

### .Venta bruta € A1 para Licencia

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | \$#,0.0;(\$#,0.0);\$#,0.0 |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
CALCULATE([.Venta bruta € A1], 'ARTICULO_MCC'[LICENCIA] IN { "Licencia" })
```

**Dependencias:**

- #Medidas[.Venta bruta € A1]

### .Peso venta bruta € A1 Licencia

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | #,0.0\ %;-#,0.0\ %;#,0.0\ % |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
DIVIDE([.Venta bruta € A1 para Licencia], [.Venta bruta € A1])
```

**Dependencias:**

- #Medidas[.Venta bruta € A1 para Licencia]
- #Medidas[.Venta bruta € A1]

### .Peso venta bruta € Licencia

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.00\ %;-0.00\ %;0.00\ % |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
DIVIDE([.Venta bruta € para Licencia], [.Venta bruta €])
```

**Dependencias:**

- #Medidas[.Venta bruta € para Licencia]
- #Medidas[.Venta bruta €]

### .Venta bruta € para Exclusivo Online

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | #,0 |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
CALCULATE(
	[.Venta bruta €],
	'ARTICULO_MCC'[EXCLUSIVIDAD_ONLINE] IN { "Exclusivo Online" }
)
```

**Dependencias:**

- #Medidas[.Venta bruta €]

### .Venta bruta € A1 para Exclusivo Online

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | \$#,0;(\$#,0);\$#,0 |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
CALCULATE(
	[.Venta bruta € A1],
	'ARTICULO_MCC'[EXCLUSIVIDAD_ONLINE] IN { "Exclusivo Online" }
)
```

**Dependencias:**

- #Medidas[.Venta bruta € A1]

### .Peso venta bruta € para Exclusivo Online

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.00\ %;-0.00\ %;0.00\ % |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
DIVIDE([.Venta bruta € para Exclusivo Online], [.Venta bruta €])
```

**Dependencias:**

- #Medidas[.Venta bruta € para Exclusivo Online]
- #Medidas[.Venta bruta €]

### .Peso venta bruta € para Exclusivo Online A1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.00\ %;-0.00\ %;0.00\ % |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
DIVIDE([.Venta bruta € A1 para Exclusivo Online], [.Venta bruta € A1])
```

**Dependencias:**

- #Medidas[.Venta bruta € A1 para Exclusivo Online]
- #Medidas[.Venta bruta € A1]

### .Venta € S-1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | #,0 |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
CALCULATE(
    [Ventas: Importe €],
    USERELATIONSHIP(PEDIDOS_DEVOS[ID_FECHA],V_DIM_TIEMPO[FECHA_SEMANA_ANTERIOR])
)
```

**Dependencias:**

- #Medidas[Ventas: Importe €]

### .Var% Venta € vs S-1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0\ %;-0\ %;0\ % |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
[Ventas: Importe €]/[.Venta € S-1]-1
```

**Dependencias:**

- #Medidas[Ventas: Importe €]
- #Medidas[.Venta € S-1]

### .Venta bruta € S-1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | #,0.0 |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
CALCULATE([.Venta € S-1], 'TIPO_MOVIMIENTO'[DESCRIPCION] IN { "VENTA" })
```

**Dependencias:**

- #Medidas[.Venta € S-1]

### .Var % venta bruta € vs S-1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0\ %;-0\ %;0\ % |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
[.Venta bruta €]/[.Venta bruta € S-1]-1
```

**Dependencias:**

- #Medidas[.Venta bruta €]
- #Medidas[.Venta bruta € S-1]

### .Venta bruta Uds para Exclusivo Online

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | #,0 |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
CALCULATE(
	[.Venta bruta Uds],
	'ARTICULO_MCC'[EXCLUSIVIDAD_ONLINE] IN { "Exclusivo Online" }
)
```

**Dependencias:**

- #Medidas[.Venta bruta Uds]

### .Var. Peso EO vs A1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0\ %;-0\ %;0\ % |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
[.Peso venta bruta € para Exclusivo Online]-[.Peso venta bruta € para Exclusivo Online A1]
```

**Dependencias:**

- #Medidas[.Peso venta bruta € para Exclusivo Online]
- #Medidas[.Peso venta bruta € para Exclusivo Online A1]

### Top3_Tipo_pago

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
RANKX(
    ALL('Tabla'[TIPO_PAGO]), -- Elimina el contexto de filtro de TIPO_PAGO
    [.Venta bruta €],        -- Métrica base para el ranking
    ,                        -- Valor alternativo (opcional, aquí vacío)
    DESC                     -- Orden descendente
)
```

**Dependencias:**

- true
- #Medidas[.Venta bruta €]

### Medida 2

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
all()
```

### .Venta bruta € ok

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
CALCULATE(
	[Ventas: Importe €],
	'TIPO_MOVIMIENTO'[DESCRIPCION] IN { "VENTA" },all(TIPO_PAGO)
)
```

**Dependencias:**

- #Medidas[Ventas: Importe €]

### Venta bruta para tipo de pago

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
DIVIDE(
    SUM(PEDIDOS_DEVOS[IMPORTE_EUROS]),  -- Suma del importe actual
    CALCULATE(
        SUM(PEDIDOS_DEVOS[IMPORTE_EUROS]),  -- Total de importe ignorando el filtro
        ALL(TIPO_PAGO[TIPO_PAGO])      -- Elimina los filtros de TIPO_PAGO
    )
)
```

### % Venta Bruta Licencia Señora

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
DIVIDE(
    CALCULATE(
        [.Venta bruta € para Licencia],
        'ARTICULO_MCC'[SECTION] = "Señora"
    ),
    CALCULATE([.Venta bruta €],'ARTICULO_MCC'[SECTION] = "Señora"),
    0
)
```

**Dependencias:**

- #Medidas[.Venta bruta € para Licencia]
- #Medidas[.Venta bruta €]

### % Venta Bruta Licencia Caballero

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
DIVIDE(
    CALCULATE(
        [.Venta bruta € para Licencia],
        'ARTICULO_MCC'[SECTION] = "Caballero"
    ),
    CALCULATE([.Venta bruta €],'ARTICULO_MCC'[SECTION] = "Caballero"),
    0
)
```

**Dependencias:**

- #Medidas[.Venta bruta € para Licencia]
- #Medidas[.Venta bruta €]

### % Venta Bruta sobre el total Licencia

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
DIVIDE(
    [.Venta bruta € para Licencia],
    [.Venta bruta €],
    0
)
```

**Dependencias:**

- #Medidas[.Venta bruta € para Licencia]
- #Medidas[.Venta bruta €]

### % Venta Bruta sobre el total Exclusivos Online

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
DIVIDE(
    [.Venta bruta € para Exclusivo Online],
    [.Venta bruta €],
    0
)
```

**Dependencias:**

- #Medidas[.Venta bruta € para Exclusivo Online]
- #Medidas[.Venta bruta €]

### % Venta Bruta Exclusivos Online Caballero

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
DIVIDE(
    CALCULATE(
        [.Venta bruta € para Exclusivo Online],
        'ARTICULO_MCC'[SECTION] = "Caballero"
    ),
    CALCULATE([.Venta bruta €],'ARTICULO_MCC'[SECTION] = "Caballero"),
    0
)
```

**Dependencias:**

- #Medidas[.Venta bruta € para Exclusivo Online]
- #Medidas[.Venta bruta €]

### % Venta Bruta Exclusivos Online Señora

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
DIVIDE(
    CALCULATE(
        [.Venta bruta € para Exclusivo Online],
        'ARTICULO_MCC'[SECTION] = "Señora"
    ),
    CALCULATE([.Venta bruta €],'ARTICULO_MCC'[SECTION] = "Señora"),
    0
)
```

**Dependencias:**

- #Medidas[.Venta bruta € para Exclusivo Online]
- #Medidas[.Venta bruta €]

### .Grafico Ventas: Importe € mmdd com A1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
CALCULATE(
    '#Medidas'[Ventas: Importe €],
    USERELATIONSHIP(V_DIM_TIEMPO_COMPLETA[FECHA_MISMO_DIA_COMERCIAL],PEDIDOS_DEVOS[ID_FECHA])
)
```

**Dependencias:**

- #Medidas[Ventas: Importe €]

### Var. Peso EO vs A1 p.p

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0 |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
([.Peso venta bruta € para Exclusivo Online]-[.Peso venta bruta € para Exclusivo Online A1])*100
```

**Dependencias:**

- #Medidas[.Peso venta bruta € para Exclusivo Online]
- #Medidas[.Peso venta bruta € para Exclusivo Online A1]

### Var. Peso EO WP Ropa vs A1 p.p

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | #,0.0 |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
var EO_MP_Ropa = CALCULATE(
    [.Peso venta bruta € para Exclusivo Online],
    FILTER(DISPOSITIVO, 
        DISPOSITIVO[DESCRIPCION] <> "Marketplace" && 
        DISPOSITIVO[DESCRIPCION] <> "Aplicación Tienda"
    ),
    FILTER(ARTICULO_MCC, 
        ARTICULO_MCC[PRODUCT] = "ROPA"
    )
)
var EO_MP_Ropa_A1 = CALCULATE(
    [.Peso venta bruta € para Exclusivo Online A1], 
    FILTER(DISPOSITIVO,
        DISPOSITIVO[DESCRIPCION]<> "Marketplace" && 
        DISPOSITIVO[DESCRIPCION]<> "Aplicación Tienda"
    ),
    FILTER(ARTICULO_MCC, 
        ARTICULO_MCC[PRODUCT] = "ROPA"
    )
)
Return
(EO_MP_Ropa-EO_MP_Ropa_A1)*100
```

**Dependencias:**

- #Medidas[.Peso venta bruta € para Exclusivo Online]
- #Medidas[.Peso venta bruta € para Exclusivo Online A1]

### Var. Peso EO MP Ropa vs A1 p.p.

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | #,0.0 |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
var EO_MP_Ropa = CALCULATE(
    [.Peso venta bruta € para Exclusivo Online],
    FILTER(DISPOSITIVO, 
        DISPOSITIVO[DESCRIPCION]= "Marketplace"
    ),
    FILTER(ARTICULO_MCC, 
        ARTICULO_MCC[PRODUCT] = "ROPA"
    )
)
var EO_MP_Ropa_A1 = CALCULATE(
    [.Peso venta bruta € para Exclusivo Online A1], 
    FILTER(DISPOSITIVO,
        DISPOSITIVO[DESCRIPCION]= "Marketplace"
    ),
    FILTER(ARTICULO_MCC, 
        ARTICULO_MCC[PRODUCT] = "ROPA"
    )
)
Return
(EO_MP_Ropa-EO_MP_Ropa_A1)*100
```

**Dependencias:**

- #Medidas[.Peso venta bruta € para Exclusivo Online]
- #Medidas[.Peso venta bruta € para Exclusivo Online A1]

### Var. Peso Licencia vs A1 p.p

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | #,0.0 |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
([.Peso venta bruta € Licencia] - [.Peso venta bruta € A1 Licencia]) *100
```

**Dependencias:**

- #Medidas[.Peso venta bruta € Licencia]
- #Medidas[.Peso venta bruta € A1 Licencia]

### Var. Peso Licencia MP Ropa vs A1 p.p

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | #,0.0 |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
var Lic_MP_Ropa = CALCULATE(
    [.Peso venta bruta € Licencia],
    FILTER(DISPOSITIVO, 
        DISPOSITIVO[DESCRIPCION]= "Marketplace"
    ),
    FILTER(ARTICULO_MCC, 
        ARTICULO_MCC[PRODUCT] = "ROPA"
    )
)
var Lic_MP_Ropa_A1 = CALCULATE(
    [.Peso venta bruta € A1 Licencia], 
    FILTER(DISPOSITIVO,
        DISPOSITIVO[DESCRIPCION]= "Marketplace"
    ),
    FILTER(ARTICULO_MCC, 
        ARTICULO_MCC[PRODUCT] = "ROPA"
    )
)
Return
(Lic_MP_Ropa-Lic_MP_Ropa_A1)*100
```

**Dependencias:**

- #Medidas[.Peso venta bruta € Licencia]
- #Medidas[.Peso venta bruta € A1 Licencia]

### Var. Peso Licencia MP+WP Ropa vs A1 p.p

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | #,0.0 |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
var Lic_MP_WP_Ropa = CALCULATE(
    [.Peso venta bruta € Licencia],
    FILTER(DISPOSITIVO, 
        DISPOSITIVO[DESCRIPCION]<> "Aplicación Tienda"
    ),
    FILTER(ARTICULO_MCC, 
        ARTICULO_MCC[PRODUCT] = "ROPA"
    )
)
var Lic_MP_WP_Ropa_A1 = CALCULATE(
    [.Peso venta bruta € A1 Licencia], 
    FILTER(DISPOSITIVO,
        DISPOSITIVO[DESCRIPCION]<> "Aplicación Tienda"
    ),
    FILTER(ARTICULO_MCC, 
        ARTICULO_MCC[PRODUCT] = "ROPA"
    )
)
Return
(Lic_MP_WP_Ropa-Lic_MP_WP_Ropa_A1)*100
```

**Dependencias:**

- #Medidas[.Peso venta bruta € Licencia]
- #Medidas[.Peso venta bruta € A1 Licencia]

### Var. Peso Licencia WP Ropa vs A1 p.p

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | #,0.0 |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
var Lic_MP_Ropa = CALCULATE(
    [.Peso venta bruta € Licencia],
    FILTER(DISPOSITIVO, 
        DISPOSITIVO[DESCRIPCION] <> "Marketplace" &&
        DISPOSITIVO[DESCRIPCION] <> "Aplicación Tienda"
    ),
    FILTER(ARTICULO_MCC, 
        ARTICULO_MCC[PRODUCT] = "ROPA"
    )
)
var Lic_MP_Ropa_A1 = CALCULATE(
    [.Peso venta bruta € A1 Licencia], 
    FILTER(DISPOSITIVO,
        DISPOSITIVO[DESCRIPCION] <> "Marketplace" &&
        DISPOSITIVO[DESCRIPCION] <> "Aplicación Tienda"
    ),
    FILTER(ARTICULO_MCC, 
        ARTICULO_MCC[PRODUCT] = "ROPA"
    )
)
Return
(Lic_MP_Ropa-Lic_MP_Ropa_A1)*100
```

**Dependencias:**

- #Medidas[.Peso venta bruta € Licencia]
- #Medidas[.Peso venta bruta € A1 Licencia]

### Var. Peso Multipacks vs A1 p.p

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | #,0.0 |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
([.Peso venta bruta € para Pack]-[.Peso venta bruta € para Pack A1])*100
```

**Dependencias:**

- #Medidas[.Peso venta bruta € para Pack]
- #Medidas[.Peso venta bruta € para Pack A1]

### .Var Cesta media uds %

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | #,0.0\ %;-#,0.0\ %;#,0.0\ % |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
[Unidades medias por Pedido]/[.Cesta media uds A1]-1
```

**Dependencias:**

- #Medidas[Unidades medias por Pedido]
- #Medidas[.Cesta media uds A1]

### Var PVP Medio vs A-1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
[.PVP Medio]/[.PVP Medio A1]-1
```

**Dependencias:**

- #Medidas[.PVP Medio]
- #Medidas[.PVP Medio A1]

### Var. Rotura vs A1 p.p

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | #,0.0 |
| Carpeta | Pedidos\Rotura |

**Fórmula DAX**

```dax
([Rotura %] - [Rotura % A1])*100
```

**Dependencias:**

- #Medidas[Rotura %]
- #Medidas[Rotura % A1]

### Var. Free Shipping vs A1 p.p

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0 |
| Carpeta | Pedidos\FreeShiping |

**Fórmula DAX**

```dax
([Pedidos con Freeshiping %]-[Pedidos con Freeshiping A-1 %])*100
```

**Dependencias:**

- #Medidas[Pedidos con Freeshiping %]
- #Medidas[Pedidos con Freeshiping A-1 %]

### Var. SINT (uds) vs A1 p.p

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | #,0.0 |
| Carpeta | Pedidos\Sint |

**Fórmula DAX**

```dax
([% SINT (uds)]-[% SINT (uds) A1])*100
```

**Dependencias:**

- #Medidas[% SINT (uds)]
- #Medidas[% SINT (uds) A1]

### Pedidos con Freeshiping %

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |
| Carpeta | Pedidos\FreeShiping |

**Fórmula DAX**

```dax
DIVIDE([Numero de Pedidos con FreeShipping_], [Numero de Pedidos])
```

**Dependencias:**

- #Medidas[Numero de Pedidos con FreeShipping_]
- #Medidas[Numero de Pedidos]

### Num de Pedidos con FreeShiping mmdd com A1_

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Carpeta | Pedidos\FreeShiping |

**Fórmula DAX**

```dax
CALCULATE(
    [Numero de Pedidos con FreeShipping_],
    USERELATIONSHIP(V_DIM_TIEMPO[FECHA_MISMO_DIA_COMERCIAL],PEDIDOS_DEVOS[ID_FECHA])
)
```

**Dependencias:**

- #Medidas[Numero de Pedidos con FreeShipping_]

### Pedidos con Freeshiping A-1 %

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |
| Carpeta | Pedidos\FreeShiping |

**Fórmula DAX**

```dax
DIVIDE([Num de Pedidos con FreeShiping mmdd com A1_], [Numero de Pedidos A1])
```

**Dependencias:**

- #Medidas[Num de Pedidos con FreeShiping mmdd com A1_]
- #Medidas[Numero de Pedidos A1]

### .Venta bruta € para Petite Denim

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
CALCULATE(
    CALCULATE([Ventas: Importe €], ARTICULO_MCC[LENGTH]="Petite"),
    FILTER(
        'ARTICULO_MCC',
        'ARTICULO_MCC'[PURCHASE_GROUP] = "DENIM"
    )
)
```

**Dependencias:**

- #Medidas[Ventas: Importe €]

### .Peso venta bruta € para Denim Petite

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
DIVIDE([.Venta bruta € para Petite Denim], [.Venta bruta € para Pantalón Denim SRA])
```

**Dependencias:**

- #Medidas[.Venta bruta € para Petite Denim]
- #Medidas[.Venta bruta € para Pantalón Denim SRA]

### .Venta bruta € para Pantalón Denim SRA

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
CALCULATE(
    [Ventas: Importe €],
    FILTER(
        'ARTICULO_MCC',
        'ARTICULO_MCC'[FAMILY] = "PANTALON" && 
        'ARTICULO_MCC'[PURCHASE_GROUP] = "DENIM")
    )
```

**Dependencias:**

- #Medidas[Ventas: Importe €]

### .Venta bruta € para Pantalón Plana SRA

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
CALCULATE(
    [Ventas: Importe €],
    FILTER(
        'ARTICULO_MCC',
        'ARTICULO_MCC'[FAMILY] = "PANTALON" && 
        'ARTICULO_MCC'[PURCHASE_GROUP] = "PLANA")
    )
```

**Dependencias:**

- #Medidas[Ventas: Importe €]

### .Venta bruta € para Petite Plana

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
CALCULATE(
    CALCULATE([Ventas: Importe €], ARTICULO_MCC[LENGTH]="Petite"),
    FILTER(
        'ARTICULO_MCC',
        'ARTICULO_MCC'[PURCHASE_GROUP] = "PLANA"
    )
)
```

**Dependencias:**

- #Medidas[Ventas: Importe €]

### .Peso venta bruta € para Plana Petite

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
DIVIDE([.Venta bruta € para Petite Plana], [.Venta bruta € para Pantalón Plana SRA])
```

**Dependencias:**

- #Medidas[.Venta bruta € para Petite Plana]
- #Medidas[.Venta bruta € para Pantalón Plana SRA]

### .Venta bruta € para Tall Plana

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
CALCULATE(
    CALCULATE([Ventas: Importe €], ARTICULO_MCC[LENGTH]="Tall"),
    FILTER(
        'ARTICULO_MCC',
        'ARTICULO_MCC'[PURCHASE_GROUP] = "PLANA"
    )
)
```

**Dependencias:**

- #Medidas[Ventas: Importe €]

### .Venta bruta € para Tall Denim

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
CALCULATE(
    CALCULATE([Ventas: Importe €], ARTICULO_MCC[LENGTH]="Tall"),
    FILTER(
        'ARTICULO_MCC',
        'ARTICULO_MCC'[PURCHASE_GROUP] = "DENIM"
    )
)
```

**Dependencias:**

- #Medidas[Ventas: Importe €]

### .Peso venta bruta € para Plana Tall

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
DIVIDE([.Venta bruta € para Tall Plana], [.Venta bruta € para Pantalón Plana SRA])
```

**Dependencias:**

- #Medidas[.Venta bruta € para Tall Plana]
- #Medidas[.Venta bruta € para Pantalón Plana SRA]

### .Peso venta bruta € para Denim Tall

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
DIVIDE([.Venta bruta € para Tall Denim], [.Venta bruta € para Pantalón Denim SRA])
```

**Dependencias:**

- #Medidas[.Venta bruta € para Tall Denim]
- #Medidas[.Venta bruta € para Pantalón Denim SRA]

### .Ventas: Importe € Online (con ASOS y AY)

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | #,0.00 |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
CALCULATE(
    SUM(VENTA_GLOBAL[IMPORTE_EUROS]),
    FILTER(LOCALIZACION, NOT(LOCALIZACION[CANAL_VENTA] IN {"Física"}))
)
```

### .Compras M

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | #,0 |

**Fórmula DAX**

```dax
CALCULATE(([Ventas: Importe €]),FILTER(PEDIDOS_DEVOS,PEDIDOS_DEVOS[GENERO]="M"))
```

**Dependencias:**

- #Medidas[Ventas: Importe €]

### .Compras F

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0 |

**Fórmula DAX**

```dax
CALCULATE(([Ventas: Importe €]),FILTER(PEDIDOS_DEVOS,PEDIDOS_DEVOS[GENERO]="F"))
```

**Dependencias:**

- #Medidas[Ventas: Importe €]

### .Genero Declarado

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |

**Fórmula DAX**

```dax
CALCULATE(COUNT(PEDIDOS_DEVOS[GENERO]),FILTER(PEDIDOS_DEVOS,PEDIDOS_DEVOS[GENERO_ESTIMADO]=0))
```

### .Genero Estimado

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |

**Fórmula DAX**

```dax
CALCULATE(COUNT(PEDIDOS_DEVOS[GENERO]),FILTER(PEDIDOS_DEVOS,PEDIDOS_DEVOS[GENERO_ESTIMADO]=1))
```

### .Genero Desconocido

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |

**Fórmula DAX**

```dax
CALCULATE(COUNT(PEDIDOS_DEVOS[GENERO]),FILTER(PEDIDOS_DEVOS,PEDIDOS_DEVOS[GENERO_ESTIMADO]=-1))
```

### .Peso venta bruta € para STWD

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
DIVIDE([.Venta bruta € para STWD], [.Venta bruta €])
```

**Dependencias:**

- #Medidas[.Venta bruta € para STWD]
- #Medidas[.Venta bruta €]

### .Peso venta bruta € para STWD A1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
DIVIDE([.Venta bruta € A1 para STWD], [.Venta bruta € A1])
```

**Dependencias:**

- #Medidas[.Venta bruta € A1 para STWD]
- #Medidas[.Venta bruta € A1]

### .Venta bruta € A1 para STWD

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0 |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
CALCULATE(
	[.Venta bruta € A1],
	'ARTICULO_MCC'[STWD] IN { "Sí" }
)
```

**Dependencias:**

- #Medidas[.Venta bruta € A1]

### .Venta bruta € para STWD

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | #,0 |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
CALCULATE(
	[.Venta bruta €],
	'ARTICULO_MCC'[STWD] IN { "Sí" }
)
```

**Dependencias:**

- #Medidas[.Venta bruta €]

### .Venta bruta Uds para STWD

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | #,0 |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
CALCULATE(
	[.Venta bruta Uds],
	'ARTICULO_MCC'[STWD] IN { "Sí" }
)
```

**Dependencias:**

- #Medidas[.Venta bruta Uds]

### % Venta Bruta sobre el total STWD

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
DIVIDE(
    [.Venta bruta € para STWD],
    [.Venta bruta €],
    0
)
```

**Dependencias:**

- #Medidas[.Venta bruta € para STWD]
- #Medidas[.Venta bruta €]

### Measure

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax

```

### % Peso Venta € STWD A1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
DIVIDE([Venta € STWD A1], [Ventas: Importe € mmdd com A1])
```

**Dependencias:**

- #Medidas[Venta € STWD A1]
- #Medidas[Ventas: Importe € mmdd com A1]

### Venta € STWD A1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | #,0 |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
CALCULATE(
	[Ventas: Importe € mmdd com A1],
	'ARTICULO_MCC'[STWD] IN { "Sí" }
)
```

**Dependencias:**

- #Medidas[Ventas: Importe € mmdd com A1]

### % Peso Venta € STWD

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
DIVIDE([Venta € STWD], [Ventas: Importe €])
```

**Dependencias:**

- #Medidas[Venta € STWD]
- #Medidas[Ventas: Importe €]

### Venta € STWD

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | #,0 |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
CALCULATE(
	[Ventas: Importe €],
	'ARTICULO_MCC'[STWD] IN { "Sí" }
)
```

**Dependencias:**

- #Medidas[Ventas: Importe €]

### .Var. Peso STWD vs A1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
[.Peso venta bruta € para STWD]-[.Peso venta bruta € para STWD A1]
```

**Dependencias:**

- #Medidas[.Peso venta bruta € para STWD]
- #Medidas[.Peso venta bruta € para STWD A1]

### Venta € crea tu pack

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | #,0 |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
CALCULATE(
	[Ventas: Importe €],
	PEDIDOS_DEVOS[CREA_TU_PACK] IN { "Sí" }
)
```

**Dependencias:**

- #Medidas[Ventas: Importe €]

### Venta € crea tu pack A1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | #,0 |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
CALCULATE(
	[Ventas: Importe € mmdd com A1],
	PEDIDOS_DEVOS[CREA_TU_PACK] IN { "Sí" }
)
```

**Dependencias:**

- #Medidas[Ventas: Importe € mmdd com A1]

### % Venta Bruta sobre el total crea tu pack

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
DIVIDE(
    [.Venta bruta € para crea tu pack],
    [.Venta bruta €],
    0
)
```

**Dependencias:**

- #Medidas[.Venta bruta € para crea tu pack]
- #Medidas[.Venta bruta €]

### % Peso Venta € crea tu pack A1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
DIVIDE([Venta € crea tu pack A1], [Ventas: Importe € mmdd com A1])
```

**Dependencias:**

- #Medidas[Venta € crea tu pack A1]
- #Medidas[Ventas: Importe € mmdd com A1]

### % Peso Venta € crea tu pack

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
DIVIDE([Venta € crea tu pack], [Ventas: Importe €])
```

**Dependencias:**

- #Medidas[Venta € crea tu pack]
- #Medidas[Ventas: Importe €]

### .Venta bruta Uds para crea tu pack

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | #,0 |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
CALCULATE(
	[.Venta bruta Uds],
	PEDIDOS_DEVOS[CREA_TU_PACK] IN { "Sí" }
)
```

**Dependencias:**

- #Medidas[.Venta bruta Uds]

### .Venta bruta € para crea tu pack

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | #,0 |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
CALCULATE(
	[.Venta bruta €],
	PEDIDOS_DEVOS[CREA_TU_PACK] IN { "Sí" }
)
```

**Dependencias:**

- #Medidas[.Venta bruta €]

### .Peso venta bruta € para crea tu pack

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
DIVIDE([.Venta bruta € para crea tu pack], calculate([.Venta bruta €],LOCALIZACION[CANAL_VENTA]= "Web propia"))
```

**Dependencias:**

- #Medidas[.Venta bruta € para crea tu pack]
- #Medidas[.Venta bruta €]

### .Peso venta bruta € para crea tu pack A1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
DIVIDE([.Venta bruta € A1 para crea tu pack], calculate([.Venta bruta € A1],LOCALIZACION[CANAL_VENTA]= "Web propia"))
```

**Dependencias:**

- #Medidas[.Venta bruta € A1 para crea tu pack]
- #Medidas[.Venta bruta € A1]

### .Var. Peso crea tu pack vs A1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
[.Peso venta bruta € para crea tu pack]-[.Peso venta bruta € para crea tu pack A1]
```

**Dependencias:**

- #Medidas[.Peso venta bruta € para crea tu pack]
- #Medidas[.Peso venta bruta € para crea tu pack A1]

### .Venta bruta € A1 para crea tu pack

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | #,0 |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
CALCULATE(
	[.Venta bruta € A1],
	PEDIDOS_DEVOS[CREA_TU_PACK] IN { "Sí" }
)
```

**Dependencias:**

- #Medidas[.Venta bruta € A1]

### Var. Peso STWD vs A1 p.p

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0 |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
([.Peso venta bruta € para STWD]-[.Peso venta bruta € para STWD A1])*100
```

**Dependencias:**

- #Medidas[.Peso venta bruta € para STWD]
- #Medidas[.Peso venta bruta € para STWD A1]

### Var. Peso crea tu pack vs A1 p.p

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0 |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
([.Peso venta bruta € para crea tu pack]-[.Peso venta bruta € para crea tu pack A1])*100
```

**Dependencias:**

- #Medidas[.Peso venta bruta € para crea tu pack]
- #Medidas[.Peso venta bruta € para crea tu pack A1]

### % Venta Bruta Crea tu Pack Caballero

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
DIVIDE(
    CALCULATE(
        [.Venta bruta € para crea tu pack],
        'ARTICULO_MCC'[SECTION] = "Caballero"
    ),
    CALCULATE([.Venta bruta €],'ARTICULO_MCC'[SECTION] = "Caballero",LOCALIZACION[CANAL_VENTA]= "Web propia"),
    0
)
```

**Dependencias:**

- #Medidas[.Venta bruta € para crea tu pack]
- #Medidas[.Venta bruta €]

### % Venta Bruta Crea tu Pack Señora

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
DIVIDE(
    CALCULATE(
        [.Venta bruta € para crea tu pack],
        'ARTICULO_MCC'[SECTION] = "Señora"
    ),
    CALCULATE([.Venta bruta €],'ARTICULO_MCC'[SECTION] = "Señora",LOCALIZACION[CANAL_VENTA]= "Web propia"),
    0
)
```

**Dependencias:**

- #Medidas[.Venta bruta € para crea tu pack]
- #Medidas[.Venta bruta €]

### % Venta Bruta STWD Caballero

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
DIVIDE(
    CALCULATE(
        [.Venta bruta € para STWD],
        'ARTICULO_MCC'[SECTION] = "Caballero"
    ),
    CALCULATE([.Venta bruta €],'ARTICULO_MCC'[SECTION] = "Caballero"),
    0
)
```

**Dependencias:**

- #Medidas[.Venta bruta € para STWD]
- #Medidas[.Venta bruta €]

### % Venta Bruta STWD Señora

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
DIVIDE(
    CALCULATE(
        [.Venta bruta € para STWD],
        'ARTICULO_MCC'[SECTION] = "Señora"
    ),
    CALCULATE([.Venta bruta €],'ARTICULO_MCC'[SECTION] = "Señora"),
    0
)
```

**Dependencias:**

- #Medidas[.Venta bruta € para STWD]
- #Medidas[.Venta bruta €]

### Recuento distintivo sku para crea tu pack

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
CALCULATE(
    COUNTROWS(
        DISTINCT(
            SELECTCOLUMNS(
                PEDIDOS_DEVOS,
                "PARENT_PARTNUMBER",
                    LEFT(PEDIDOS_DEVOS[PARENT_SKU], 11) 
            )
        )
    ),
    PEDIDOS_DEVOS[CREA_TU_PACK] = "Sí"
)
```

### Recuento distintivo sku para STWD

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
CALCULATE(
    COUNTROWS(
        DISTINCT(
            SELECTCOLUMNS(
                PEDIDOS_DEVOS,
                "PARENT_PARTNUMBER",
                    LEFT(PEDIDOS_DEVOS[PARENT_SKU], 11) 
            )
        )
    ),
    ARTICULO_MCC[STWD] = "Sí"
)
```

### .Venta Bruta Crea tu Pack Señora

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
CALCULATE(
        [.Venta bruta € para crea tu pack],
        'ARTICULO_MCC'[SECTION] = "Señora"
    )
```

**Dependencias:**

- #Medidas[.Venta bruta € para crea tu pack]

### .Venta Bruta Crea tu Pack Caballero

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
CALCULATE(
        [.Venta bruta € para crea tu pack],
        'ARTICULO_MCC'[SECTION] = "Caballero"
    )
```

**Dependencias:**

- #Medidas[.Venta bruta € para crea tu pack]

### .Venta Bruta STWD Señora

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
CALCULATE(
        [.Venta bruta € para STWD],
        'ARTICULO_MCC'[SECTION] = "Señora"
    )
```

**Dependencias:**

- #Medidas[.Venta bruta € para STWD]

### .Venta Bruta STWD Caballero

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
CALCULATE(
        [.Venta bruta € para STWD],
        'ARTICULO_MCC'[SECTION] = "Caballero"
    )
```

**Dependencias:**

- #Medidas[.Venta bruta € para STWD]

### .Venta Bruta Licencia Caballero

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
CALCULATE(
        [.Venta bruta € para Licencia],
        'ARTICULO_MCC'[SECTION] = "Caballero"
    )
```

**Dependencias:**

- #Medidas[.Venta bruta € para Licencia]

### .Venta Bruta Licencia Señora

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
CALCULATE(
        [.Venta bruta € para Licencia],
        'ARTICULO_MCC'[SECTION] = "Señora"
    )
```

**Dependencias:**

- #Medidas[.Venta bruta € para Licencia]

### .Venta Bruta EO Señora

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
CALCULATE(
        [.Venta bruta € para Exclusivo Online],
        'ARTICULO_MCC'[SECTION] = "Señora"
    )
```

**Dependencias:**

- #Medidas[.Venta bruta € para Exclusivo Online]

### .Venta Bruta EO Caballero

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
CALCULATE(
        [.Venta bruta € para Exclusivo Online],
        'ARTICULO_MCC'[SECTION] = "Caballero"
    )
```

**Dependencias:**

- #Medidas[.Venta bruta € para Exclusivo Online]

### Medida

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax

```

### % ventas general length

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
if(ISINSCOPE(ARTICULO_MCC[PARENT_DISTRIBUCION_DESC_COMERCIAL]), blank(), divide([Ventas: general], CALCULATE([Ventas: general], all(ARTICULO_MCC[LENGTH]))))
```

**Dependencias:**

- #Medidas[Ventas: general]

### % ventas general: fitting

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
if(ISINSCOPE(ARTICULO_MCC[LENGTH]), blank(), divide([Ventas: general], CALCULATE([Ventas: general], all(ARTICULO_MCC[FITTING]))))
```

**Dependencias:**

- #Medidas[Ventas: general]

### Ventas: general

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | #,0 |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
if(SELECTEDVALUE(Tipo_KPI[Tipo_KPI]) = "Importe",[Ventas: Importe €],[Ventas: Unidades])
```

**Dependencias:**

- #Medidas[Ventas: Importe €]
- #Medidas[Ventas: Unidades]

### .Venta general para Petite Denim

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | #,0 |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
CALCULATE(
    CALCULATE([Ventas: general], ARTICULO_MCC[LENGTH]="Petite"),
    FILTER(
        'ARTICULO_MCC',
        'ARTICULO_MCC'[PURCHASE_GROUP] = "DENIM"
    )
)
```

**Dependencias:**

- #Medidas[Ventas: general]

### .Venta general para Petite Plana

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | #,0 |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
CALCULATE(
    CALCULATE([Ventas: general], ARTICULO_MCC[LENGTH]="Petite"),
    FILTER(
        'ARTICULO_MCC',
        'ARTICULO_MCC'[PURCHASE_GROUP] = "PLANA"
    )
)
```

**Dependencias:**

- #Medidas[Ventas: general]

### .Venta general para Pantalón Denim SRA

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | #,0 |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
CALCULATE(
    [Ventas: general],
    FILTER(
        'ARTICULO_MCC',
        'ARTICULO_MCC'[FAMILY] = "PANTALON" && 
        'ARTICULO_MCC'[PURCHASE_GROUP] = "DENIM")
    )
```

**Dependencias:**

- #Medidas[Ventas: general]

### .Venta general para Pantalón Plana SRA

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | #,0 |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
CALCULATE(
    [Ventas: general],
    FILTER(
        'ARTICULO_MCC',
        'ARTICULO_MCC'[FAMILY] = "PANTALON" && 
        'ARTICULO_MCC'[PURCHASE_GROUP] = "PLANA")
    )
```

**Dependencias:**

- #Medidas[Ventas: general]

### .Peso venta general para Denim Petite

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
DIVIDE([.Venta general para Petite Denim], [.Venta general para Pantalón Denim SRA])
```

**Dependencias:**

- #Medidas[.Venta general para Petite Denim]
- #Medidas[.Venta general para Pantalón Denim SRA]

### .Peso venta general para Plana Petite

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
DIVIDE([.Venta general para Petite Plana], [.Venta general para Pantalón Plana SRA])
```

**Dependencias:**

- #Medidas[.Venta general para Petite Plana]
- #Medidas[.Venta general para Pantalón Plana SRA]

### .Venta general para Tall Denim

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | #,0 |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
CALCULATE(
    CALCULATE([Ventas: general], ARTICULO_MCC[LENGTH]="Tall"),
    FILTER(
        'ARTICULO_MCC',
        'ARTICULO_MCC'[PURCHASE_GROUP] = "DENIM"
    )
)
```

**Dependencias:**

- #Medidas[Ventas: general]

### .Venta general para Tall Plana

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | #,0 |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
CALCULATE(
    CALCULATE([Ventas: general], ARTICULO_MCC[LENGTH]="Tall"),
    FILTER(
        'ARTICULO_MCC',
        'ARTICULO_MCC'[PURCHASE_GROUP] = "PLANA"
    )
)
```

**Dependencias:**

- #Medidas[Ventas: general]

### .Peso venta general para Plana Tall

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
DIVIDE([.Venta general para Tall Plana], [.Venta general para Pantalón Plana SRA])
```

**Dependencias:**

- #Medidas[.Venta general para Tall Plana]
- #Medidas[.Venta general para Pantalón Plana SRA]

### .Peso venta general para Denim Tall

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
DIVIDE([.Venta general para Tall Denim], [.Venta general para Pantalón Denim SRA])
```

**Dependencias:**

- #Medidas[.Venta general para Tall Denim]
- #Medidas[.Venta general para Pantalón Denim SRA]

### .Venta general para Petite

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
CALCULATE([Ventas: general], ARTICULO_MCC[LENGTH]="Petite")
```

**Dependencias:**

- #Medidas[Ventas: general]

### .Venta general para Pantalón SRA

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
CALCULATE(
    [Ventas: general],
    FILTER(
        'ARTICULO_MCC',
        'ARTICULO_MCC'[FAMILY] = "PANTALON")
    )
```

**Dependencias:**

- #Medidas[Ventas: general]

### .Peso venta general para Petite

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.00\ %;-0.00\ %;0.00\ % |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
DIVIDE([.Venta general para Petite], [.Venta general para Pantalón SRA])
```

**Dependencias:**

- #Medidas[.Venta general para Petite]
- #Medidas[.Venta general para Pantalón SRA]

### .Peso venta general para petite A1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.00\ %;-0.00\ %;0.00\ % |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
CALCULATE(
    [.Peso venta general para Petite],
    USERELATIONSHIP(V_DIM_TIEMPO[FECHA_MISMO_DIA_COMERCIAL],PEDIDOS_DEVOS[ID_FECHA])
)
```

**Dependencias:**

- #Medidas[.Peso venta general para Petite]

### .Venta general para Tall

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
CALCULATE([Ventas: general], ARTICULO_MCC[LENGTH]="Tall")
```

**Dependencias:**

- #Medidas[Ventas: general]

### .Peso venta general para Tall

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.00\ %;-0.00\ %;0.00\ % |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
DIVIDE([.Venta general para Tall], [.Venta general para Pantalón SRA])
```

**Dependencias:**

- #Medidas[.Venta general para Tall]
- #Medidas[.Venta general para Pantalón SRA]

### .Peso venta general para tall A1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.00\ %;-0.00\ %;0.00\ % |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
CALCULATE(
    [.Peso venta general para Tall],
    USERELATIONSHIP(V_DIM_TIEMPO[FECHA_MISMO_DIA_COMERCIAL],PEDIDOS_DEVOS[ID_FECHA])
)
```

**Dependencias:**

- #Medidas[.Peso venta general para Tall]

### Ventas: crecimiento general mmdd com A1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.00\ %;-0.00\ %;0.00\ % |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
if(SELECTEDVALUE(Tipo_KPI[Tipo_KPI]) = "Importe",[Ventas: crecimiento Importe € mmdd com A1],[Ventas: crecimiento Unidades mmdd com A1])
```

**Dependencias:**

- #Medidas[Ventas: crecimiento Importe € mmdd com A1]
- #Medidas[Ventas: crecimiento Unidades mmdd com A1]

### Ventas: crecimiento general mmdd com A1 Petite Denim

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.00\ %;-0.00\ %;0.00\ % |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
CALCULATE(
    CALCULATE([Ventas: crecimiento general mmdd com A1], ARTICULO_MCC[LENGTH]="Petite"),
    FILTER(
        'ARTICULO_MCC',
        'ARTICULO_MCC'[PURCHASE_GROUP] = "DENIM"
    )
)
```

**Dependencias:**

- #Medidas[Ventas: crecimiento general mmdd com A1]

### Ventas: YOY general mmdd com A1 Petite Plana

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
CALCULATE(
    CALCULATE([Ventas: crecimiento general mmdd com A1], ARTICULO_MCC[LENGTH]="Petite"),
    FILTER(
        'ARTICULO_MCC',
        'ARTICULO_MCC'[PURCHASE_GROUP] = "PLANA"
    )
)
```

**Dependencias:**

- #Medidas[Ventas: crecimiento general mmdd com A1]

### Ventas: YOY general mmdd com A1 Tall Denim

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
CALCULATE(
    CALCULATE([Ventas: crecimiento general mmdd com A1], ARTICULO_MCC[LENGTH]="Tall"),
    FILTER(
        'ARTICULO_MCC',
        'ARTICULO_MCC'[PURCHASE_GROUP] = "DENIM"
    )
)
```

**Dependencias:**

- #Medidas[Ventas: crecimiento general mmdd com A1]

### Ventas: YOY general mmdd com A1 Tall Plana

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
CALCULATE(
    CALCULATE([Ventas: crecimiento general mmdd com A1], ARTICULO_MCC[LENGTH]="Tall"),
    FILTER(
        'ARTICULO_MCC',
        'ARTICULO_MCC'[PURCHASE_GROUP] = "PLANA"
    )
)
```

**Dependencias:**

- #Medidas[Ventas: crecimiento general mmdd com A1]

### Ventas: crecimiento Importe € mmdd com A1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
var Div = DIVIDE('#Medidas'[Ventas: Importe €]-'#Medidas'[Ventas: Importe € mmdd com A1], '#Medidas'[Ventas: Importe € mmdd com A1])
RETURN
IF(
    NOT( ISBLANK( '#Medidas'[Ventas: Importe € mmdd com A1] )) ,  -- sólo si existe el año anterior
    Div,     -- divide
    BLANK()  --sino devuelve vacío
)
```

**Dependencias:**

- #Medidas[Ventas: Importe €]
- #Medidas[Ventas: Importe € mmdd com A1]

### Ventas: crecimiento Unidades mmdd com A1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
var Div = DIVIDE('#Medidas'[Ventas: Unidades]-'#Medidas'[Ventas: Unidades mmdd com A1], '#Medidas'[Ventas: Unidades mmdd com A1])
RETURN
IF(
    NOT( ISBLANK( '#Medidas'[Ventas: Unidades mmdd com A1] )) ,  -- sólo si existe el año anterior
    Div,     -- divide
    BLANK()  --sino devuelve vacío
)
```

**Dependencias:**

- #Medidas[Ventas: Unidades]
- #Medidas[Ventas: Unidades mmdd com A1]

### .Venta bruta € mmdd com A1 para Petite Denim

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
CALCULATE(
    CALCULATE([Ventas: Importe € mmdd com A1], ARTICULO_MCC[LENGTH]="Petite"),
    FILTER(
        'ARTICULO_MCC',
        'ARTICULO_MCC'[PURCHASE_GROUP] = "DENIM"
    )
)
```

**Dependencias:**

- #Medidas[Ventas: Importe € mmdd com A1]

### Ventas: crecimiento general mmdd com A1 Petite Plana

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.00\ %;-0.00\ %;0.00\ % |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
CALCULATE(
    CALCULATE([Ventas: crecimiento general mmdd com A1], ARTICULO_MCC[LENGTH]="Petite"),
    FILTER(
        'ARTICULO_MCC',
        'ARTICULO_MCC'[PURCHASE_GROUP] = "PLANA"
    )
)
```

**Dependencias:**

- #Medidas[Ventas: crecimiento general mmdd com A1]

### Ventas: crecimiento general mmdd com A1 Tall Denim

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.00\ %;-0.00\ %;0.00\ % |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
CALCULATE(
    CALCULATE([Ventas: crecimiento general mmdd com A1], ARTICULO_MCC[LENGTH]="Tall"),
    FILTER(
        'ARTICULO_MCC',
        'ARTICULO_MCC'[PURCHASE_GROUP] = "DENIM"
    )
)
```

**Dependencias:**

- #Medidas[Ventas: crecimiento general mmdd com A1]

### Ventas: crecimiento general mmdd com A1 Tall Plana

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.00\ %;-0.00\ %;0.00\ % |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
CALCULATE(
    CALCULATE([Ventas: crecimiento general mmdd com A1], ARTICULO_MCC[LENGTH]="Tall"),
    FILTER(
        'ARTICULO_MCC',
        'ARTICULO_MCC'[PURCHASE_GROUP] = "PLANA"
    )
)
```

**Dependencias:**

- #Medidas[Ventas: crecimiento general mmdd com A1]

### .Venta € para Licencia

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
CALCULATE([Ventas: Importe €], 'ARTICULO_MCC'[LICENCIA] IN { "Licencia" })
```

**Dependencias:**

- #Medidas[Ventas: Importe €]

### % Venta sobre el total Licencia

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
DIVIDE(
    [.Venta € para Licencia],
    [Ventas: Importe €],
    0
)
```

**Dependencias:**

- #Medidas[.Venta € para Licencia]
- #Medidas[Ventas: Importe €]

### .Venta Licencia Caballero

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
CALCULATE(
        [.Venta € para Licencia],
        'ARTICULO_MCC'[SECTION] = "Caballero"
    )
```

**Dependencias:**

- #Medidas[.Venta € para Licencia]

### % Venta Licencia Caballero

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
DIVIDE(
    CALCULATE(
        [.Venta € para Licencia],
        'ARTICULO_MCC'[SECTION] = "Caballero"
    ),
    CALCULATE([Ventas: Importe €],'ARTICULO_MCC'[SECTION] = "Caballero"),
    0
)
```

**Dependencias:**

- #Medidas[.Venta € para Licencia]
- #Medidas[Ventas: Importe €]

### % Venta Licencia Señora

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
DIVIDE(
    CALCULATE(
        [.Venta € para Licencia],
        'ARTICULO_MCC'[SECTION] = "Señora"
    ),
    CALCULATE([Ventas: Importe €],'ARTICULO_MCC'[SECTION] = "Señora"),
    0
)
```

**Dependencias:**

- #Medidas[.Venta € para Licencia]
- #Medidas[Ventas: Importe €]

### .Venta € A1 para Licencia

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
CALCULATE([Ventas: Importe € mmdd com A1], 'ARTICULO_MCC'[LICENCIA] IN { "Licencia" })
```

**Dependencias:**

- #Medidas[Ventas: Importe € mmdd com A1]

### .Peso venta € A1 Licencia

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
DIVIDE([.Venta € A1 para Licencia], [Ventas: Importe € mmdd com A1])
```

**Dependencias:**

- #Medidas[.Venta € A1 para Licencia]
- #Medidas[Ventas: Importe € mmdd com A1]

### Var. Peso bruta/neta Licencia MP Ropa vs A1 p.p

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | #,0.0 |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
var Lic_MP_Ropa = CALCULATE(
    [% Venta sobre el total Licencia],
    FILTER(DISPOSITIVO, 
        DISPOSITIVO[DESCRIPCION]= "Marketplace"
    ),
    FILTER(ARTICULO_MCC, 
        ARTICULO_MCC[PRODUCT] = "ROPA"
    )
)
var Lic_MP_Ropa_A1 = CALCULATE(
    [.Peso venta € A1 Licencia], 
    FILTER(DISPOSITIVO,
        DISPOSITIVO[DESCRIPCION]= "Marketplace"
    ),
    FILTER(ARTICULO_MCC, 
        ARTICULO_MCC[PRODUCT] = "ROPA"
    )
)
Return
(Lic_MP_Ropa-Lic_MP_Ropa_A1)*100
```

**Dependencias:**

- #Medidas[% Venta sobre el total Licencia]
- #Medidas[.Peso venta € A1 Licencia]

### % ventas licencia por isla

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
divide([.Venta € para Licencia], CALCULATE([.Venta € para Licencia], all(ARTICULO_MCC[MARCA_LICENCIA])))
```

**Dependencias:**

- #Medidas[.Venta € para Licencia]

### .Peso venta € Licencia

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
DIVIDE([.Venta € para Licencia], [Ventas: Importe €])
```

**Dependencias:**

- #Medidas[.Venta € para Licencia]
- #Medidas[Ventas: Importe €]

### .Venta Licencia Señora

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
CALCULATE(
        [.Venta € para Licencia],
        'ARTICULO_MCC'[SECTION] = "Señora"
    )
```

**Dependencias:**

- #Medidas[.Venta € para Licencia]

### Var. Peso Licencia vs A1 p.p bruta/neta

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | #,0.0 |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
([.Peso venta € Licencia] - [.Peso venta € A1 Licencia]) *100
```

**Dependencias:**

- #Medidas[.Peso venta € Licencia]
- #Medidas[.Peso venta € A1 Licencia]

### Ventas € con licencia

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | #,0 |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
calculate ([Ventas: Importe €], KEEPFILTERS(ARTICULO_MCC[MARCA_LICENCIA]<> "No Licencia"))
```

**Dependencias:**

- #Medidas[Ventas: Importe €]

### Ventas unidades con licencia

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | #,0 |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
calculate ([Ventas: Unidades], KEEPFILTERS(ARTICULO_MCC[MARCA_LICENCIA]<> "No Licencia"))
```

**Dependencias:**

- #Medidas[Ventas: Unidades]

### .Venta € con licencia S-1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
CALCULATE(
    [Ventas € con licencia],
    USERELATIONSHIP(PEDIDOS_DEVOS[ID_FECHA],V_DIM_TIEMPO[FECHA_SEMANA_ANTERIOR])
)
```

**Dependencias:**

- #Medidas[Ventas € con licencia]

### .Var% Venta con licencia € vs S-1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
[Ventas € con licencia]/[.Venta € con licencia S-1]-1
```

**Dependencias:**

- #Medidas[Ventas € con licencia]
- #Medidas[.Venta € con licencia S-1]

### % venta sobre el total licencia matriz

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
VAR VentasActuales = IF(
    SELECTEDVALUE(ARTICULO_MCC[MARCA_LICENCIA]) = "No Licencia",
    BLANK(),
    [Ventas: Importe €]
)
VAR TotalIslaConNoLicencia = 
    CALCULATE(
        [Ventas: Importe €], 
        REMOVEFILTERS(ARTICULO_MCC[MARCA_LICENCIA], ARTICULO_MCC[PRODUCT_LINE])
    )
RETURN
DIVIDE(VentasActuales, TotalIslaConNoLicencia)
```

**Dependencias:**

- #Medidas[Ventas: Importe €]

### .Venta € para Exclusivo Online

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | #,0 |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
CALCULATE(
	[Ventas: Importe €],
	'ARTICULO_MCC'[EXCLUSIVIDAD_ONLINE] IN { "Exclusivo Online" }
)
```

**Dependencias:**

- #Medidas[Ventas: Importe €]

### .Venta EO Caballero

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
CALCULATE(
        [.Venta € para Exclusivo Online],
        'ARTICULO_MCC'[SECTION] = "Caballero"
    )
```

**Dependencias:**

- #Medidas[.Venta € para Exclusivo Online]

### .Venta EO Señora

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
CALCULATE(
        [.Venta € para Exclusivo Online],
        'ARTICULO_MCC'[SECTION] = "Señora"
    )
```

**Dependencias:**

- #Medidas[.Venta € para Exclusivo Online]

### % Venta sobre el total Exclusivos Online

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0\ %;-0\ %;0\ % |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
DIVIDE(
    [.Venta € para Exclusivo Online],
    [Ventas: Importe €],
    0
)
```

**Dependencias:**

- #Medidas[.Venta € para Exclusivo Online]
- #Medidas[Ventas: Importe €]

### % Venta Exclusivos Online Caballero

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0\ %;-0\ %;0\ % |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
DIVIDE(
    CALCULATE(
        [.Venta € para Exclusivo Online],
        'ARTICULO_MCC'[SECTION] = "Caballero"
    ),
    CALCULATE([Ventas: Importe €],'ARTICULO_MCC'[SECTION] = "Caballero"),
    0
)
```

**Dependencias:**

- #Medidas[.Venta € para Exclusivo Online]
- #Medidas[Ventas: Importe €]

### % Venta Exclusivos Online Señora

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0\ %;-0\ %;0\ % |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
DIVIDE(
    CALCULATE(
        [.Venta € para Exclusivo Online],
        'ARTICULO_MCC'[SECTION] = "Señora"
    ),
    CALCULATE([Ventas: Importe €],'ARTICULO_MCC'[SECTION] = "Señora"),
    0
)
```

**Dependencias:**

- #Medidas[.Venta € para Exclusivo Online]
- #Medidas[Ventas: Importe €]

### .Peso venta € para Exclusivo Online

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
DIVIDE([.Venta € para Exclusivo Online], [Ventas: Importe €])
```

**Dependencias:**

- #Medidas[.Venta € para Exclusivo Online]
- #Medidas[Ventas: Importe €]

### .Venta € A1 para Exclusivo Online

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
CALCULATE(
	[Ventas: Importe € mmdd com A1],
	'ARTICULO_MCC'[EXCLUSIVIDAD_ONLINE] IN { "Exclusivo Online" }
)
```

**Dependencias:**

- #Medidas[Ventas: Importe € mmdd com A1]

### .Peso bruta € para Exclusivo Online A1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
DIVIDE([.Venta € A1 para Exclusivo Online], [Ventas: Importe € mmdd com A1])
```

**Dependencias:**

- #Medidas[.Venta € A1 para Exclusivo Online]
- #Medidas[Ventas: Importe € mmdd com A1]

### .Venta Uds para Exclusivo Online

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | #,0 |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
CALCULATE(
	[Ventas: Unidades],
	'ARTICULO_MCC'[EXCLUSIVIDAD_ONLINE] IN { "Exclusivo Online" }
)
```

**Dependencias:**

- #Medidas[Ventas: Unidades]

### .Var. Peso bruta/neta EO vs A1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
[.Peso venta € para Exclusivo Online]-[.Peso venta € para Exclusivo Online A1]
```

**Dependencias:**

- #Medidas[.Peso venta € para Exclusivo Online]
- #Medidas[.Peso venta € para Exclusivo Online A1]

### .Peso venta € para Exclusivo Online A1

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0\ %;-0.0\ %;0.0\ % |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
DIVIDE([.Venta € A1 para Exclusivo Online], [Ventas: Importe € mmdd com A1])
```

**Dependencias:**

- #Medidas[.Venta € A1 para Exclusivo Online]
- #Medidas[Ventas: Importe € mmdd com A1]

### Var. Peso bruta/neta EO vs A1 p.p

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.0 |
| Carpeta | Del Informe |

**Fórmula DAX**

```dax
([.Peso venta € para Exclusivo Online]-[.Peso venta € para Exclusivo Online A1])*100
```

**Dependencias:**

- #Medidas[.Peso venta € para Exclusivo Online]
- #Medidas[.Peso venta € para Exclusivo Online A1]

### Tipo Promo

| Campo | Valor |
|---|---|
| Tabla | PEDIDOS_DEVOS |
| Tipo de dato | Double |

**Fórmula DAX**

```dax
if(max(PEDIDOS_DEVOS[PORCENTAJE_DESCUENTO]) = 5, "Promo crea tu pack 2 artículos (5% descuento)",if(max(PEDIDOS_DEVOS[PORCENTAJE_DESCUENTO]) = 10, "Promo crea tu pack 3-40 artículos (10% descuento)",blank()))
```

## 9. Trafico

Archivo de origen: `Trafico.Report/definition/reportExtensions.json`.

Índice de medidas:

- Precio Medio Viz (tabla #Medidas)
- Viz Pedidos (tabla #Medidas)
- Var Conversion EAM (tabla #Medidas)
- Var Conversion Viz (tabla #Medidas)

### Precio Medio Viz

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
[Cesta Media]
```

**Dependencias:**

- #Medidas[Cesta Media]

### Viz Pedidos

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | General Number |

**Fórmula DAX**

```dax
[Numero de Pedidos]
```

**Dependencias:**

- #Medidas[Numero de Pedidos]

### Var Conversion EAM

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.00\ %;-0.00\ %;0.00\ % |

**Fórmula DAX**

```dax
([Conversion] - [Conversion A1])*100
```

**Dependencias:**

- #Medidas[Conversion]
- #Medidas[Conversion A1]

### Var Conversion Viz

| Campo | Valor |
|---|---|
| Tabla | #Medidas |
| Tipo de dato | Double |
| Formato | 0.00\ %;-0.00\ %;0.00\ % |

**Fórmula DAX**

```dax
[Conversion]
```

**Dependencias:**

- #Medidas[Conversion]


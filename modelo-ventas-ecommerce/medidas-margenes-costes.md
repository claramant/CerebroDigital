# Medidas de márgenes y costes

Aviso: casi todas las expresiones de esta carpeta están comentadas (`/* ... */`) en el modelo. Esas medidas no calculan nada hasta que se descomenten. Verificar en el modelo antes de usarlas en un informe.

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

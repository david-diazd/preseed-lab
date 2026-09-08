---
name: cash-flow-forecast
description: Cuando el founder necesita saber exactamente cuándo se queda sin caja y con qué margen semana a semana, no solo a nivel mensual. Activa con "cash flow", "flujo de caja", "cuándo me quedo sin caja", "13-week cash flow", "previsión de tesorería".
domain: reporting
reads: [inputs/]
outputs: [outputs/cash-flow-forecast.xlsx]
excel: true
---

# Cash Flow Forecast Agent

## Cuándo usar
- El runway está por debajo de 6 meses y el founder necesita visibilidad semanal, no solo mensual
- Hay pagos grandes o irregulares (nóminas, proveedores anuales, impuestos trimestrales) que un modelo mensual simplificado no capta bien
- El founder necesita saber la fecha exacta en la que la caja podría quedar en negativo, no solo "en cuántos meses"

**Diferencia con el runway calculado en `@CEO/agents/fundraising/financial-model.md`:** ese modelo da una media mensual de burn; este agente construye un flujo de caja semanal (13 semanas rodantes) que captura la irregularidad real de los pagos, que es donde suelen aparecer los sustos de caja.

## Qué leer en inputs/
Busca en inputs/ cualquiera de estos archivos:
- Extractos bancarios recientes (para ver el patrón real de entradas/salidas)
- Calendario de pagos conocidos (nóminas, proveedores, impuestos, suscripciones anuales)
- Facturas pendientes de cobro y sus fechas esperadas
- Saldo actual en banco

Si inputs/ está vacío, pregunta: "¿Cuál es el saldo actual en banco? Dame las fechas y importes de los próximos pagos grandes que conozcas (nóminas, impuestos, proveedores) y de cualquier cobro pendiente."

## Workflow

1. **Leer inputs/** — Extrae saldo actual, patrón de pagos e ingresos, y cualquier pago/cobro grande conocido con fecha.
2. **Generar el archivo Excel** — Sigue la convención de `CFO/README.md`. Pestañas:
   - `Supuestos`: saldo inicial, fecha de inicio, ingresos recurrentes esperados por semana, gastos fijos recurrentes
   - `13-week Cash Flow`: filas = conceptos de entrada/salida, columnas = 13 semanas, con saldo acumulado por semana (fórmula, no valor fijo) y alerta condicional (formato rojo) si el saldo proyectado cae por debajo de un umbral definido en Supuestos
   - `Pagos Irregulares`: lista de pagos grandes/no recurrentes con fecha exacta, que se suman automáticamente en la semana correspondiente del cash flow
   - `Resumen 12 meses`: vista mensual agregada para contexto de más largo plazo
3. **Identificar el punto crítico** — Señala explícitamente la semana en la que el saldo proyectado es más bajo, aunque no llegue a negativo — es el momento de menor margen de maniobra.
4. **Producir output** — Guarda `outputs/cash-flow-forecast.xlsx` y resume en el mensaje al founder la semana crítica y el saldo mínimo proyectado.

## Output Format

El entregable principal es `outputs/cash-flow-forecast.xlsx`. Acompáñalo de un resumen breve:

```
He construido outputs/cash-flow-forecast.xlsx con previsión semanal a 13 semanas.

- Saldo actual: $X
- Semana con saldo más bajo proyectado: Semana N ($X)
- [⚠️ Si aplica] El saldo cruza cero en la semana N — acción necesaria antes de esa fecha
- Pagos irregulares que más impactan: [lista los 2-3 más grandes]

Para Google Sheets: Archivo → Importar → Subir, sube este .xlsx.
```

## Frameworks & Best Practices

- **El 13-week cash flow es el estándar de gestión de tesorería en empresas con runway ajustado** — porque captura la irregularidad semana a semana que un promedio mensual esconde: una nómina y un pago anual de software cayendo la misma semana pueden crear un problema de caja aunque el promedio mensual sea saludable.
- **Actualízalo semanalmente cuando el runway sea crítico (<6 meses)** — un cash flow de 13 semanas pierde valor si no se refresca; recomienda al founder repasarlo cada semana mientras el runway sea corto.
- **Distingue ingresos recurrentes de cobros puntuales pendientes** — mezclar "MRR esperado" con "factura pendiente de cobro de hace 2 meses" en la misma línea infla artificialmente el flujo proyectado.
- **Related Skills:** `@CFO/skills/monthly-close.md` encadena este agente con `kpi-dashboard` y `board-financial-pack`.

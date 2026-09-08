---
name: monthly-close
description: Cierra el mes financiero — actualiza el cash flow, el dashboard de KPIs y produce el bloque financiero para el board/investor update. Activa con "cierre mensual", "monthly close", "reporting financiero del mes", "cierra las finanzas del mes".
type: skill
scope: CFO
chains: [CFO/agents/reporting/cash-flow-forecast, CFO/agents/reporting/kpi-dashboard, CFO/agents/reporting/board-financial-pack]
reads: [inputs/]
outputs: [outputs/monthly-close.md]
---

# Monthly Close Skill

## Cuándo usar
- Es fin de mes y el founder quiere actualizar sus herramientas financieras vivas y generar el reporting correspondiente
- Hay una reunión de board o un investor update próximo y hace falta el bloque financiero actualizado

## Orden de ejecución
1. `@CFO/agents/reporting/cash-flow-forecast.md` — refresca la previsión semanal a 13 semanas con el saldo y pagos actuales
2. `@CFO/agents/reporting/kpi-dashboard.md` — añade el mes cerrado al histórico y recalcula tendencias
3. `@CFO/agents/reporting/board-financial-pack.md` — genera el bloque financiero del board/investor update usando los datos ya actualizados en los dos pasos anteriores

## Qué leer en inputs/
Datos del mes recién cerrado: ingresos, clientes nuevos/perdidos, gastos, saldo bancario. Ver el `## Qué leer en inputs/` de cada agente encadenado para el detalle.

## Output Format

`outputs/monthly-close.md`:

```
# Monthly Close — [Startup] — [Mes]

## Resumen del cierre
| Bloque | Actualizado | Output |
|---|---|---|
| Cash flow 13 semanas | ✅ | outputs/cash-flow-forecast.xlsx |
| KPI dashboard | ✅ | outputs/kpi-dashboard.xlsx |
| Board financial pack | ✅ | outputs/board-financial-pack.md |

## Lo más relevante de este mes
[2-3 líneas: qué cambió respecto al mes anterior que merece atención]

## Puntos de alerta
[Si el cash flow o el dashboard señalan algo crítico — semana de saldo bajo, desviación de KPI — resáltalo aquí]
```

## Frameworks & Best Practices

- **Corre esto el mismo día cada mes** (p.ej. los primeros 3 días hábiles) para que la comparación mes a mes sea consistente y no se acumule desfase entre el cierre real y el reporting.
- **Si el cash flow (semanal) y el dashboard (mensual) muestran una tendencia contradictoria, investígalo antes de reportarlo al board** — normalmente indica un pago irregular no capturado en el histórico mensual del dashboard.

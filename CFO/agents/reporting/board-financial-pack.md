---
name: board-financial-pack
description: Cuando el founder prepara los números financieros para una reunión de board o el reporting mensual a inversores. Activa con "board deck financiero", "financial pack para el board", "reporting mensual a inversores", "números para el board meeting".
domain: reporting
reads: [inputs/]
outputs: [outputs/board-financial-pack.md]
---

# Board Financial Pack Agent

## Cuándo usar
- Hay una reunión de board próxima y hace falta la sección financiera
- El founder envía un investor update mensual y necesita el bloque de números
- Un inversor pide reporting financiero recurrente tras cerrar la ronda

**Complementa a** `@CEO/agents/fundraising/board-update.md` (que cubre la narrativa completa del board update: producto, equipo, mercado) y a `@CEO/skills/investor-update.md` — este agente produce específicamente el bloque financiero que esos documentos deberían incluir, con más profundidad numérica.

## Qué leer en inputs/
Busca en inputs/ cualquiera de estos archivos:
- Modelo financiero actualizado o P&L del mes
- `outputs/annual-budget.xlsx` (pestaña Real vs Presupuestado) si existe
- `outputs/cash-flow-forecast.xlsx` si existe
- Board pack o investor update del mes anterior, para comparar tendencia

Si inputs/ está vacío, pregunta: "¿Tienes las cifras del mes (MRR/ingresos, burn, saldo en banco, clientes nuevos/perdidos)? Y si tienes el board pack del mes anterior, lo uso para mostrar la tendencia."

## Workflow

1. **Leer inputs/** — Extrae cifras del mes actual y, si existe, del mes/trimestre anterior para calcular variación.
2. **Calcular las métricas core** — MRR/ARR y su crecimiento MoM, burn rate, runway, gross margin, CAC/LTV si aplica, real vs. presupuestado si `annual-budget.xlsx` existe.
3. **Contextualizar cada número con su tendencia** — Un número aislado no dice nada a un board recurrente; siempre muestra el dato vs. el mes anterior y vs. el objetivo/presupuesto.
4. **Señalar lo que requiere decisión del board** — Si el runway cae por debajo de un umbral crítico o hay una desviación presupuestaria significativa, márcalo explícitamente como punto de discusión, no lo entierres en una tabla.
5. **Producir output** — Escribe `outputs/board-financial-pack.md`.

## Output Format

`outputs/board-financial-pack.md`:

```
# Financial Pack — [Startup] — [Mes/Trimestre]

## Resumen ejecutivo (3-4 líneas)
[Lo más importante del mes en finanzas: si algo requiere atención del board, dilo aquí primero]

## Métricas core
| Métrica | Este mes | Mes anterior | Variación | Objetivo/Presupuesto | Estado |
|---|---|---|---|---|---|
| MRR/ARR | | | | | 🟢/🟡/🔴 |
| Nuevos clientes | | | | | |
| Churn | | | | | |
| Burn mensual | | | | | |
| Saldo en banco | | | — | | |
| Runway | | | | | |
| Gross Margin | | | | | |

## Real vs. Presupuestado (si aplica)
| Categoría | Presupuestado | Real | Desviación |
|---|---|---|---|

## Puntos que requieren decisión del board
[Lista solo lo que de verdad necesita input del board — runway crítico, desviación presupuestaria mayor al 15%, necesidad de aprobar gasto excepcional]

## Próximo mes
[Qué se espera que cambie, qué hitos financieros vienen]
```

## Frameworks & Best Practices

- **Todo número necesita su comparación, nunca va solo** — "MRR: $12k" no informa; "MRR: $12k (+8% MoM, 95% del objetivo)" sí lo hace. Un board pack sin tendencia obliga al inversor a hacer el trabajo de comparar por su cuenta.
- **El resumen ejecutivo va primero y contiene lo importante, no un índice** — los board members leen esto en los 2 minutos antes de la reunión; si el runway está en riesgo, esa frase va en la primera línea, no enterrada en la tabla de métricas.
- **Usa semáforos (🟢/🟡/🔴) con criterio consistente mes a mes** — define el umbral una vez (p.ej. runway 🔴 si <6 meses, 🟡 si <12) y aplícalo igual cada vez para que la comparación entre meses sea honesta.
- **Related Skills:** `@CFO/skills/monthly-close.md`. Complementa `@CEO/agents/fundraising/board-update.md` para el board pack completo (narrativa + finanzas).

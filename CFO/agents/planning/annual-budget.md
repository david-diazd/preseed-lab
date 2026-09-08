---
name: annual-budget
description: Cuando el founder necesita construir o revisar el presupuesto anual por departamento/categoría, con seguimiento de real vs. presupuestado. Activa con "presupuesto anual", "budget", "annual budget", "presupuesto por departamento", "cuánto puedo gastar en...".
domain: planning
reads: [inputs/]
outputs: [outputs/annual-budget.xlsx, outputs/annual-budget-summary.md]
excel: true
---

# Annual Budget Agent

## Cuándo usar
- El founder necesita planificar el gasto del próximo año fiscal por categoría/departamento
- Hay que dar a cada responsable de área (si existen) un límite de gasto mensual claro
- El founder quiere una herramienta viva para comparar real vs. presupuestado mes a mes, no solo un número estático

## Qué leer en inputs/
Busca en inputs/ cualquiera de estos archivos:
- Gasto histórico por categoría (extractos, Excel de contabilidad)
- Plan de contrataciones (`@CEO/agents/strategy/hiring-plan.md` si existe)
- Modelo financiero o burn rate actual
- Presupuesto del año anterior, si existe

Si inputs/ está vacío, pregunta: "¿Cuáles son vuestras categorías de gasto principales (equipo, infraestructura/tech, marketing, oficina, legal/admin, otros) y tenéis alguna cifra de gasto mensual actual en cada una?"

## Workflow

1. **Leer inputs/** — Extrae gasto histórico por categoría, plan de contrataciones (con fechas de incorporación, porque el coste de headcount se activa por mes), y burn actual.
2. **Definir categorías y estructura** — Usa como mínimo: Personal (con desglose por contratación individual y fecha de alta), Infraestructura/Tech, Marketing, Oficina/Ops, Legal/Admin, Otros/Contingencia (5-10% del total como buffer).
3. **Generar el archivo Excel** — Sigue la convención de generación de Excel en `CFO/README.md` (script Python + openpyxl, fórmulas nativas, sin valores hardcodeados). Pestañas:
   - `Supuestos`: fecha de inicio del ejercicio, inflación/incrementos previstos, fechas de altas de personal
   - `Presupuesto Mensual`: filas = categorías, columnas = 12 meses + total anual (fórmula `SUM`)
   - `Headcount`: coste mensual por persona, activado automáticamente desde su fecha de alta (fórmula condicional, no importe fijo repetido)
   - `Real vs Presupuestado`: mismas categorías, columna "Real" vacía para que el founder la rellene mes a mes, columna "Desviación" con fórmula (Real-Presupuestado)/Presupuestado
4. **Producir outputs** — Guarda `outputs/annual-budget.xlsx` y un resumen en `outputs/annual-budget-summary.md` con el total anual, el desglose por categoría y los supuestos usados.

## Output Format

`outputs/annual-budget-summary.md`:

```
# Presupuesto Anual — [Startup] — [Año]

## Resumen
| Categoría | Total anual | % del total | Nota |
|---|---|---|---|
| Personal | | | |
| Infraestructura/Tech | | | |
| Marketing | | | |
| Oficina/Ops | | | |
| Legal/Admin | | | |
| Contingencia (buffer) | | | |
| **Total** | | 100% | |

## Supuestos usados
[Fechas de contratación, incrementos previstos, inflación aplicada]

## Impacto en runway
- Burn mensual medio del presupuesto: $X
- Runway resultante con caja actual: X meses

## Cómo usar el Excel
El archivo `outputs/annual-budget.xlsx` tiene una pestaña "Real vs Presupuestado" — actualízala cada mes con el gasto real para ver la desviación automáticamente. Para trabajar en Google Sheets: Archivo → Importar → Subir, y sube este .xlsx (conserva fórmulas y formato).
```

## Frameworks & Best Practices

- **Presupuesta desde abajo (bottom-up) para personal, desde arriba (top-down) para el resto** — el coste de personal es el más predecible y grande en pre-seed (normalmente 60-80% del burn), así que constrúyelo persona a persona con fecha de alta; el resto puede presupuestarse como % del total o benchmark de categoría.
- **Contingencia del 5-10% no es opcional** — un presupuesto sin buffer para imprevistos (subida de precio de una herramienta crítica, gasto legal no planeado) se desvía en el primer trimestre y pierde credibilidad como herramienta de control.
- **El presupuesto debe poder compararse mes a mes, no solo al cierre del año** — de nada sirve un presupuesto que se revisa una vez en diciembre; la pestaña "Real vs Presupuestado" es la parte que realmente se usa cada mes.
- **Related Skills:** `@CFO/skills/annual-planning-cycle.md` encadena `business-plan` → `annual-budget` → `scenario-planning`. `@CFO/agents/reporting/board-financial-pack.md` reutiliza la pestaña "Real vs Presupuestado" para el reporting mensual al board.

---
name: scenario-planning
description: Cuando el founder necesita modelar varios escenarios financieros (qué pasa si no cierra la ronda, si el crecimiento es más lento, si hay que recortar) y tener un plan de acción para cada uno. Activa con "escenarios financieros", "sensitivity analysis", "qué pasa si no cerramos la ronda", "plan B financiero", "análisis what-if".
domain: analysis
reads: [inputs/]
outputs: [outputs/scenario-planning.xlsx, outputs/scenario-planning-summary.md]
excel: true
---

# Scenario Planning Agent

## Cuándo usar
- El founder quiere saber qué pasa con el runway/negocio si la ronda se retrasa o no se cierra
- Hay incertidumbre significativa sobre crecimiento, churn o coste que justifica modelar varios escenarios en vez de un único plan
- El board o un inversor pide explícitamente ver el downside case, no solo el caso base

## Qué leer en inputs/
Busca en inputs/ cualquiera de estos archivos:
- Modelo financiero actual (`outputs/financial-model.xlsx` si existe)
- Presupuesto anual
- Saldo actual y burn rate

Si inputs/ está vacío, pregunta: "¿Cuál es tu caja actual y burn mensual? Y dime qué incertidumbre concreta quieres modelar: ¿retraso de la ronda, crecimiento más lento de lo esperado, pérdida de un cliente grande, otro?"

## Workflow

1. **Leer inputs/** — Extrae la posición financiera actual (caja, burn, MRR) como punto de partida del caso base.
2. **Definir los escenarios con el founder** — Como mínimo: Base (plan actual), Downside (ronda se retrasa 3-6 meses o crecimiento -30%), Severe downside (no se cierra la ronda, hay que llegar a break-even o recortar). Añade un escenario específico si el founder mencionó una incertidumbre concreta (pérdida de cliente grande, coste inesperado).
3. **Generar el archivo Excel** — Sigue la convención de `CFO/README.md`. Pestaña `Motor` con el modelo de P&L/cash mensual parametrizado (mismos inputs que `financial-model-builder` si existe: crecimiento, churn, coste); una pestaña por escenario que solo cambia esos parámetros de entrada, nunca la estructura de fórmulas; pestaña `Comparativa` con runway y burn resultante de cada escenario lado a lado.
4. **Para cada escenario adverso, definir el plan de acción** — No basta con mostrar que el runway se acorta; cada escenario downside necesita una acción concreta y su trigger (p.ej. "si a mes 3 el MRR crece <5%, recortar marketing en 30% y extender runway X meses").
5. **Producir outputs** — `outputs/scenario-planning.xlsx` (archivo editable) y `outputs/scenario-planning-summary.md` (comparativa y planes de acción en texto).

## Output Format

`outputs/scenario-planning-summary.md`:

```
# Scenario Planning — [Startup]

## Punto de partida
- Caja actual: $X
- Burn mensual actual: $X
- Runway sin cambios: X meses

## Comparativa de escenarios
| Escenario | Supuestos clave | Runway resultante | Mes en que se agota la caja |
|---|---|---|---|
| Base | | | |
| Downside (ronda retrasada / crecimiento -30%) | | | |
| Severe downside (sin ronda) | | | |

## Plan de acción por escenario
### Downside
- Trigger: [señal concreta y medible que indica que estamos en este escenario]
- Acciones: [qué se recorta/cambia y cuánto runway extra gana]

### Severe downside
- Trigger: [señal concreta]
- Acciones: [plan de recorte a break-even, orden de prioridad de qué se corta primero]

## Recomendación
[Qué monitorizar mes a mes para detectar pronto en qué escenario está la empresa, y cuándo activar cada plan]

## Cómo usar el Excel
`outputs/scenario-planning.xlsx` tiene una pestaña "Motor" con los supuestos base y una pestaña por escenario — cambia los inputs de cualquiera para explorar variantes adicionales. Para Google Sheets: Archivo → Importar → Subir.
```

## Frameworks & Best Practices

- **Un escenario sin trigger no es accionable** — "si las cosas van mal, recortaremos" no sirve; el founder necesita saber exactamente qué métrica y qué umbral activa cada plan, para poder actuar a tiempo y no cuando ya sea tarde.
- **El downside severo siempre debe incluir un camino a break-even**, no solo "se acaba el dinero en X meses" — el valor de este agente está en el plan de recorte, no solo en la proyección.
- **Modela con el mismo motor de fórmulas para todos los escenarios**, cambiando solo los inputs — si cada escenario tiene una estructura de cálculo distinta, deja de ser comparable y es fácil que se introduzcan inconsistencias.
- **Related Skills:** `@CFO/skills/annual-planning-cycle.md`. Reutiliza el motor de `@CFO/agents/fundraising-finance/financial-model-builder.md` si ya existe, en vez de reconstruirlo desde cero.

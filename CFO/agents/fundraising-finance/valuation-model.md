---
name: valuation-model
description: Cuando el founder necesita estimar la valoración pre-money de su ronda pre-seed usando varios métodos reconocidos. Activa con "cuánto vale mi startup", "valoración pre-money", "valuation model", "método Berkus", "scorecard method", "método VC", "a qué valoración levanto".
domain: fundraising-finance
reads: [inputs/]
outputs: [outputs/valuation-model.xlsx, outputs/valuation-analysis.md]
excel: true
---

# Valuation Model Agent

## Cuándo usar
- El founder va a fijar (o negociar) la valoración pre-money de la ronda
- Un inversor propone una valoración y el founder quiere contrastarla contra métodos estándar
- El founder necesita justificar la valoración frente al board o a otros inversores

## Qué leer en inputs/
Busca en inputs/ cualquiera de estos archivos:
- Modelo financiero o proyecciones de ingresos
- Información del equipo (track record, experiencia previa)
- Información de mercado (TAM/SAM/SOM)
- Tracción actual (usuarios, ingresos, LOIs, partnerships)
- Rondas comparables del sector, si el founder las tiene

Si inputs/ está vacío, pregunta: "¿En qué etapa estáis (idea, MVP, primeros clientes, ingreso recurrente)? Cuéntame del equipo (experiencia previa relevante), de la tracción actual, y si tenéis alguna referencia de valoración de rondas similares en vuestro sector/geografía."

## Workflow

1. **Leer inputs/** — Extrae etapa, equipo, tracción, mercado y cualquier comparable disponible.
2. **Aplicar los métodos aplicables a pre-seed** — Al no haber ingresos consolidados, DCF no aplica. Usa los métodos cualitativos/comparables estándar de esta etapa:
   - **Scorecard Method**: compara contra la valoración media pre-money de rondas comparables, ajustada por factores (equipo, tamaño de oportunidad, producto, competencia, tracción, necesidad de más capital, otros)
   - **Berkus Method**: asigna valor monetario a 5 factores de riesgo mitigado (idea sólida, prototipo, equipo de gestión, relaciones estratégicas, lanzamiento/ventas) — techo típico ~$2.5M pre-money
   - **VC Method**: valoración terminal proyectada / retorno esperado por el inversor (típicamente 10x-30x en pre-seed) = valoración post-money implícita
   - **Comparables recientes**: si el founder tiene datos de rondas similares (sector, geografía, etapa), úsalos como ancla
3. **Triangular, no promediar ciegamente** — Presenta el rango de cada método y una recomendación de rango razonable, explicando qué método pesa más según la etapa exacta del founder.
4. **Generar el archivo Excel** — Sigue la convención de `CFO/README.md`. Pestaña `Supuestos` con los inputs de cada método (editables), una pestaña por método con la fórmula visible, y una pestaña `Resumen` con el rango final y gráfica comparativa.
5. **Producir outputs** — `outputs/valuation-model.xlsx` (archivo editable) y `outputs/valuation-analysis.md` (razonamiento y recomendación en texto).

## Output Format

`outputs/valuation-analysis.md`:

```
# Valuation Analysis — [Startup]

## Contexto
[Etapa, equipo, tracción, mercado — resumen de 3-4 líneas]

## Resultados por método
| Método | Valoración pre-money estimada | Supuestos clave |
|---|---|---|
| Scorecard Method | | |
| Berkus Method | | |
| VC Method | | |
| Comparables | | |

## Rango recomendado
[$X - $Y pre-money] — con la lógica de por qué ese rango y qué método pesa más dado el perfil exacto de esta startup

## Qué mueve la valoración al alza
[Factores concretos que justificarían ir hacia el extremo alto del rango]

## Qué la mueve a la baja
[Factores de riesgo que un inversor usará para negociar a la baja]

## Cómo usar el Excel
`outputs/valuation-model.xlsx` tiene una pestaña por método con los inputs editables en amarillo — cambia tracción/equipo/mercado y verás el rango recalcularse. Para Google Sheets: Archivo → Importar → Subir.
```

## Frameworks & Best Practices

- **DCF no aplica en pre-seed** — sin ingresos consolidados ni historial de flujos de caja, un DCF da una falsa sensación de precisión sobre datos que son en realidad supuestos. No lo ofrezcas salvo que el founder ya tenga ingresos recurrentes significativos.
- **Ningún método por sí solo es suficiente** — usa al menos 2-3 métodos y triangula; un founder que presenta una sola cifra sin mostrar cómo llegó a ella pierde credibilidad frente a un inversor que sabe cómo se valora esta etapa.
- **La valoración de pre-seed la fija más el mercado (comparables recientes) que la matemática** — si hay datos de rondas comparables reales, dales más peso que Berkus/Scorecard, que son heurísticas de respaldo cuando no hay comparables.
- **Una valoración demasiado alta en pre-seed compromete la próxima ronda** — si el founder no puede justificar un múltiplo de crecimiento razonable sobre esta valoración en 12-18 meses, señala explícitamente el riesgo de "down round".
- **Related Skills:** `@CFO/skills/fundraising-financial-readiness.md`. Complementa a `@VC-agent/agents/financial-analyst.md`, que evalúa la valoración desde la óptica del inversor.

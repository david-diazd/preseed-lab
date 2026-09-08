---
name: pricing-unit-economics
description: Cuando el founder necesita un análisis numérico profundo de pricing y unit economics — más allá del cálculo básico de CAC/LTV — para decidir precio, tiers, o validar sostenibilidad del modelo. Activa con "cuánto debería cobrar", "análisis de pricing", "unit economics detallado", "LTV por cohorte", "sensibilidad de precio".
domain: analysis
reads: [inputs/]
outputs: [outputs/pricing-unit-economics.md]
---

# Pricing & Unit Economics Deep-Dive Agent

## Cuándo usar
- El founder necesita decidir el precio de un producto nuevo o revisar el pricing actual con rigor numérico
- Los unit economics básicos (`@CEO/agents/fundraising/financial-model.md`) ya están calculados pero el founder necesita profundizar: LTV por cohorte, sensibilidad de precio, o análisis de tiers
- Hay dudas sobre si el modelo de precios actual es sostenible a escala

**Diferencia con `@CMO/agents/growth/pricing-strategy.md`:** ese agente cubre posicionamiento de precio, psicología y estrategia go-to-market; este agente construye el modelo numérico que sostiene (o cuestiona) esa estrategia — úsalos juntos, estrategia primero, validación numérica después.

## Qué leer en inputs/
Busca en inputs/ cualquiera de estos archivos:
- Datos de clientes por cohorte (fecha de alta, precio pagado, fecha de baja si aplica)
- Estructura de costes variables (coste de servir a un cliente adicional)
- Datos de conversión por canal si hay varios CACs distintos
- Pricing actual y tiers, si existen

Si inputs/ está vacío, pregunta: "¿Tienes datos de clientes por cohorte (cuándo se dieron de alta, qué pagan, si han cancelado)? Y el coste variable aproximado de servir a un cliente más."

## Workflow

1. **Leer inputs/** — Extrae datos de cohortes si existen; si no, construye el análisis con los datos agregados disponibles y márcalo como menos preciso que un análisis por cohorte real.
2. **Calcular LTV por cohorte cuando sea posible** — En vez de un LTV agregado con churn promedio, agrupa clientes por mes de alta y calcula la curva de retención real; el LTV agregado sobreestima sistemáticamente si el churn temprano es alto.
3. **Análisis de sensibilidad de precio** — Modela 3-4 puntos de precio (actual, -20%, +20%, +40%) y su impacto proyectado en conversión, LTV y LTV/CAC, siendo explícito sobre el supuesto de elasticidad usado (y que es un supuesto, no un dato).
4. **Evaluar sostenibilidad por canal si hay varios CACs** — Un canal puede ser rentable (LTV/CAC>3) y otro no; no promedies canales con economics muy distintos.
5. **Producir output** — Escribe `outputs/pricing-unit-economics.md` con recomendación de pricing y unit economics resultante.

## Output Format

`outputs/pricing-unit-economics.md`:

```
# Pricing & Unit Economics — [Startup]

## Unit economics actuales (detallado)
| Métrica | Valor | Cómo se calculó |
|---|---|---|
| LTV (por cohorte si hay datos) | | |
| CAC (blended y por canal si aplica) | | |
| LTV/CAC | | |
| Payback period | | |
| Gross margin | | |
| Contribution margin por cliente | | |

## Análisis de cohortes (si hay datos)
| Cohorte | Clientes iniciales | Retención mes 3 | Retención mes 6 | Retención mes 12 | LTV estimado |
|---|---|---|---|---|---|

## Sensibilidad de precio
| Escenario | Precio | Conversión estimada | LTV | LTV/CAC | Supuesto de elasticidad |
|---|---|---|---|---|---|
| Actual | | | | | — |
| -20% | | | | | |
| +20% | | | | | |
| +40% | | | | | |

## Economics por canal (si aplica)
| Canal | CAC | LTV/CAC | ¿Escalable? |
|---|---|---|---|

## Recomendación de pricing
[Precio/estructura de tiers recomendada, con la lógica numérica que la sostiene]

## Riesgos del modelo actual
[Qué asume el modelo que podría no cumplirse — elasticidad, retención sostenida, coste variable estable]
```

## Frameworks & Best Practices

- **El LTV por cohorte es más honesto que el LTV agregado con churn promedio** — un churn promedio esconde que los primeros meses suelen tener más bajas (mal fit de producto/cliente); si hay datos suficientes para cohortes, siempre priorízalos sobre el cálculo agregado.
- **La elasticidad de precio es siempre un supuesto en pre-seed** (raramente hay datos de A/B testing de precio) — dilo explícitamente y ofrece el análisis como rango de escenarios, no como predicción.
- **LTV/CAC > 3 es la referencia estándar, pero el payback period importa más con runway corto** — un LTV/CAC alto con payback de 24 meses puede matar la caja aunque el ratio a largo plazo sea bueno; señala ambos siempre juntos.
- **No promedies canales con economics muy distintos** — un CAC blended puede ocultar que un canal es insostenible y otro excelente; sepáralos cuando el founder tenga más de un canal de adquisición activo.
- **Related Skills:** Complementa `@CEO/agents/fundraising/financial-model.md` y `@CMO/agents/growth/pricing-strategy.md`.

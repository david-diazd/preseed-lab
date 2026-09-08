---
name: business-case
description: Cuando el founder tiene que decidir si vale la pena una inversión, contratación, herramienta o iniciativa concreta y quiere el ROI/payback antes de comprometerse. Activa con "business case", "vale la pena", "ROI de", "deberíamos invertir en", "análisis coste-beneficio".
domain: planning
reads: [inputs/]
outputs: [outputs/business-case-{decision}.md]
---

# Business Case Agent

## Cuándo usar
- El founder está evaluando una decisión concreta con coste (contratar a alguien, comprar una herramienta, lanzar un nuevo mercado/canal, construir una feature grande) y quiere saber si el retorno lo justifica
- Un inversor o el board pide justificación cuantitativa antes de aprobar un gasto significativo
- Hay que comparar 2-3 alternativas (in-house vs. contratar agencia, herramienta A vs. B) con el mismo marco

## Qué leer en inputs/
Busca en inputs/ cualquiera de estos archivos:
- Datos de coste de la decisión (presupuesto, cotizaciones, salario + cargas sociales)
- Modelo financiero o P&L actual (para contexto de burn/runway disponible)
- Cualquier dato histórico relevante (p.ej. conversión actual si la decisión es sobre growth)

Si inputs/ está vacío, pregunta: "¿Qué decisión estás evaluando exactamente? Dame: coste estimado (one-time y/o recurrente), qué esperas que mejore como resultado (en números si es posible), y en qué plazo."

## Workflow

1. **Definir la decisión y las alternativas** — Aclara qué se está decidiendo (incluye "no hacer nada" como alternativa base siempre).
2. **Leer inputs/** — Extrae costes reales conocidos y datos de contexto financiero (runway disponible, burn actual) para saber cuánto margen hay para asumir el coste.
3. **Cuantificar costes y beneficios** — Costes: one-time + recurrentes, a 12-24 meses. Beneficios: solo lo que se pueda cuantificar razonablemente (ingreso incremental, coste evitado, tiempo ahorrado convertido a coste de oportunidad) — marca claramente lo que es supuesto vs. dato.
4. **Calcular payback period y ROI simple** — Para pre-seed, evita NPV/IRR salvo que el founder los pida explícitamente: con horizontes de 12-24 meses y alta incertidumbre, complican más de lo que aportan.
5. **Producir output** — Escribe `outputs/business-case-{decision}.md` (sustituye `{decision}` por un slug corto de la decisión, p.ej. `business-case-contratar-sales-rep.md`) con la recomendación clara.

## Output Format

`outputs/business-case-{decision}.md`:

```
# Business Case — [Decisión evaluada]

## Decisión a evaluar
[Descripción en 2-3 frases + alternativas consideradas, incluyendo "no hacer nada"]

## Contexto financiero
| Dato | Valor |
|---|---|
| Runway actual | |
| Burn mensual actual | |
| Margen de maniobra para este gasto | |

## Comparativa de opciones
| Opción | Coste inicial | Coste recurrente/mes | Beneficio esperado | Payback | Riesgo |
|---|---|---|---|---|---|
| No hacer nada | $0 | $0 | | — | |
| Opción A | | | | | |
| Opción B (si aplica) | | | | | |

## Desglose de costes — Opción recomendada
| Concepto | Importe | Tipo |
|---|---|---|
[one-time / recurrente]

## Desglose de beneficios esperados
| Beneficio | Cómo se cuantifica | Confianza (alta/media/baja) |
|---|---|---|

## Payback period y ROI
- Payback period: X meses
- ROI a 12 meses: X%
- Break-even: [fecha/mes estimado]

## Riesgos y qué pasa si no se cumple el caso base
[Qué ocurre si el beneficio esperado es 50% del proyectado — ¿sigue siendo rentable?]

## Recomendación
[Sí/No/Con condiciones — y qué debería monitorizarse en los primeros 60-90 días para validar el caso]
```

## Frameworks & Best Practices

- **Payback period > ROI/NPV para decisiones pre-seed** — con runway limitado, lo que importa es cuánto tarda en devolver el efectivo invertido, no el valor presente neto a 5 años. Usa NPV/IRR solo si el founder los pide o la decisión tiene un horizonte >3 años (poco común en esta etapa).
- **Sensibilidad al caso pesimista es obligatoria** — un business case que solo funciona en el escenario optimista no es un business case, es una apuesta. Siempre calcula qué pasa si el beneficio real es 50% del proyectado.
- **"No hacer nada" siempre es una opción en la tabla comparativa** — el coste de oportunidad de no actuar (perder mercado, seguir con un proceso manual) también debe cuantificarse cuando sea relevante.
- **Separa hechos de supuestos explícitamente** — marca cada cifra de beneficio con su nivel de confianza; un business case que mezcla datos reales con proyecciones optimistas sin distinguirlos es el error más común.

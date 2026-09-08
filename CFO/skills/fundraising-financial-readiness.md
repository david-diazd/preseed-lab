---
name: fundraising-financial-readiness
description: Prepara el frente financiero completo antes de una ronda — modelo editable, valoración, use of funds y DD prep. Activa con "prepárame las finanzas para la ronda", "fundraising financial readiness", "checklist financiero antes de levantar".
type: skill
scope: CFO
chains: [CFO/agents/fundraising-finance/financial-model-builder, CFO/agents/fundraising-finance/valuation-model, CFO/agents/fundraising-finance/use-of-funds, CFO/agents/fundraising-finance/financial-due-diligence-prep]
reads: [inputs/]
outputs: [outputs/fundraising-financial-readiness.md]
---

# Fundraising Financial Readiness Skill

## Cuándo usar
- El founder va a empezar a levantar una ronda y quiere el frente financiero completo antes de hablar con inversores
- Quiere verificar que modelo, valoración, use of funds y documentación financiera son consistentes entre sí

## Orden de ejecución
1. `@CFO/agents/fundraising-finance/financial-model-builder.md` — construye el Excel editable del modelo (o actualízalo si ya existe)
2. `@CFO/agents/fundraising-finance/valuation-model.md` — estima el rango de valoración pre-money usando el modelo como input de tracción/proyección
3. `@CFO/agents/fundraising-finance/use-of-funds.md` — define el desglose de uso de fondos, verificando que el runway resultante coincide con el burn del modelo
4. `@CFO/agents/fundraising-finance/financial-due-diligence-prep.md` — audita la documentación y detecta red flags antes de que los vea un inversor

## Qué leer en inputs/
Los mismos inputs que cada agente individual necesita — ver sus respectivos `## Qué leer en inputs/`. Si `inputs/` está vacío, empieza por `financial-model-builder` y pregunta ahí; los siguientes agentes reutilizan lo que este produzca.

## Output Format

`outputs/fundraising-financial-readiness.md`:

```
# Fundraising Financial Readiness — [Startup]

## Resumen del estado financiero
| Bloque | Estado | Output |
|---|---|---|
| Modelo financiero editable | ✅/⚠️/❌ | outputs/financial-model.xlsx |
| Valoración estimada | | outputs/valuation-analysis.md |
| Use of funds | | outputs/use-of-funds.md |
| DD financiera | | outputs/financial-due-diligence-prep.md |

## Consistencia entre bloques
[Verifica que el burn del use-of-funds coincide con el modelo, que la valoración es coherente con la tracción del modelo, y que no hay red flags de la DD prep que contradigan las cifras mostradas en el modelo]

## Pendientes antes de hablar con inversores
[Lista priorizada de lo que falta o hay que corregir, en orden de urgencia]
```

## Frameworks & Best Practices

- **La consistencia entre los 4 outputs es lo que este skill verifica realmente** — cualquier persona puede correr los 4 agentes por separado; el valor de encadenarlos aquí es detectar cuando el burn del use-of-funds no cuadra con el modelo, o cuando la DD prep revela un red flag que invalida un supuesto de la valoración.
- **No re-preguntes datos que ya se dieron en un paso anterior** — reutiliza lo que cada agente fue produciendo en la cadena.

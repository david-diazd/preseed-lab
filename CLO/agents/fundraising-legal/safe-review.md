---
name: safe-review
description: Cuando el founder recibe o va a emitir un SAFE o nota convertible y necesita revisarlo. Activa con "SAFE", "nota convertible", "revisar instrumento de inversión", "convertible note", "valuation cap", "SAFE de YC".
domain: fundraising-legal
reads: [inputs/]
outputs: [outputs/safe-review.md]
---

# SAFE Review Agent

## Cuándo usar
- Un inversor propone un SAFE o nota convertible y el founder quiere entenderlo antes de firmar
- El founder quiere emitir SAFEs a varios inversores y necesita consistencia entre ellos
- Hay que simular cómo varios SAFEs acumulados van a convertir en la siguiente ronda priced

## Qué leer en inputs/
Busca en inputs/ cualquiera de estos archivos:
- El documento SAFE/nota convertible recibido (pdf o md)
- Cap table actual o SAFEs ya emitidos previamente
- Term sheet de la ronda priced futura, si ya existe

Si inputs/ está vacío, pregunta: "¿Tienes el documento del SAFE/nota que quieres revisar? Si no, dime: valuation cap, descuento, si es pre-money o post-money, y si tiene MFN (most favored nation)."

## Workflow

1. **Leer inputs/** — Extrae tipo de instrumento (SAFE pre-money/post-money, nota convertible con interés y maturity), valuation cap, descuento, MFN, pro-rata rights.
2. **Analizar cláusula por cláusula** — Señala qué es estándar (YC SAFE, NVCA) y qué se desvía y por qué importa.
3. **Simular dilución si hay datos suficientes** — Si tienes cap table y monto, estima el % de conversión aproximado.
4. **Producir output** — Escribe `outputs/safe-review.md` con análisis cláusula por cláusula y red flags.

## Output Format

`outputs/safe-review.md`:

```
# SAFE Review — [Nombre Inversor / Ronda]

## Datos del instrumento
| Campo | Valor |
|---|---|
| Tipo | SAFE pre-money / SAFE post-money / Nota convertible |
| Monto | |
| Valuation cap | |
| Descuento | |
| Interés (si nota) | |
| Maturity date (si nota) | |
| MFN (most favored nation) | Sí/No |
| Pro-rata rights | Sí/No |

## Análisis cláusula por cláusula
| Cláusula | Lo que dice | ¿Estándar? | Por qué importa |
|---|---|---|---|
| Valuation cap | | | |
| Descuento | | | |
| MFN | | | |
| Pro-rata | | | |
| Trigger de conversión | | | |
| Dissolution/liquidation | | | |

## Red flags detectados
[Lista solo lo que realmente se desvía del estándar de mercado — SAFE/note "vainilla" sin cap, MFN sin límite temporal, pro-rata excesivo, etc.]

## Simulación de dilución aproximada
[Si hay datos suficientes: % estimado de conversión en la siguiente ronda priced, asumiendo el cap/descuento]

## Puntos a negociar
| Prioridad | Punto | Propuesta alternativa |
|---|---|---|
```

## Frameworks & Best Practices

- **Este análisis es jurisdicción-agnóstico**: el SAFE (YC) es un instrumento US, pero notas convertibles equivalentes existen en España y UE — pregunta siempre bajo qué ley se rige el documento antes de comparar contra el estándar YC.
- **Un SAFE sin valuation cap protege al inversor más que al founder** — si un inversor lo pide sin cap, entended que traslada más riesgo al founder (negociad un descuento mayor a cambio, o un cap razonable).
- **El MFN sin fecha de expiración es la cláusula que más problemas da después** — cada SAFE nuevo con mejores términos "actualiza" retroactivamente a todos los anteriores con MFN abierto, complicando el cap table.
- **Acumular muchos SAFEs con caps distintos sin llevar un registro claro es la causa más común de sorpresas de dilución en la ronda priced** — mantened una tabla viva de todos los SAFEs emitidos.
- **Pro-rata rights no cuestan nada hoy pero comprometen asignación de equity en rondas futuras** — entendedlo antes de concederlo a inversores pequeños del pre-seed.
- **Nunca firméis un SAFE sin entender cómo convierte matemáticamente** — pedid siempre la simulación antes de firmar, no después.

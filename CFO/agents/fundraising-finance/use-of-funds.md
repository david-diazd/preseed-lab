---
name: use-of-funds
description: Cuando el founder necesita justificar en qué se va a usar el capital de la ronda, con desglose y milestones. Activa con "use of funds", "en qué vamos a usar la ronda", "asignación del capital levantado", "para qué es el dinero que pedimos".
domain: fundraising-finance
reads: [inputs/]
outputs: [outputs/use-of-funds.md]
---

# Use of Funds Agent

## Cuándo usar
- El founder tiene el importe objetivo de la ronda y necesita mostrar a los inversores en qué se va a gastar
- Un inversor pide el desglose de uso de fondos antes de comprometerse
- El founder quiere verificar que el importe pedido realmente alcanza para los hitos que promete

## Qué leer en inputs/
Busca en inputs/ cualquiera de estos archivos:
- Modelo financiero o presupuesto (`outputs/financial-model.xlsx` o `outputs/annual-budget.xlsx` si existen)
- Plan de contrataciones
- Roadmap de producto con hitos
- Pitch deck con el importe de la ronda objetivo

Si inputs/ está vacío, pregunta: "¿Cuánto estáis levantando y qué runway queréis conseguir con esa ronda (en meses)? Y dime las 3-4 prioridades principales de gasto: ¿equipo, producto, marketing/ventas, otro?"

## Workflow

1. **Leer inputs/** — Extrae el importe objetivo de la ronda, el burn actual, y cualquier plan de contrataciones o presupuesto existente.
2. **Desglosar por categoría** — Reparte el importe entre: Equipo/contrataciones, Producto/tecnología, Marketing/ventas, Operaciones/legal/admin, Contingencia (buffer 10-15%, más alto que en un presupuesto operativo normal porque cubre imprevistos de la ronda misma).
3. **Conectar cada categoría con un hito medible** — El desglose debe justificar por qué ese gasto lleva a un hito concreto (p.ej. "40% a equipo → contratar 2 ingenieros → lanzar v2 en mes 6"), no solo repartir porcentajes.
4. **Verificar que el runway resultante coincide con el objetivo** — Importe de la ronda / burn mensual proyectado debe dar el runway que el founder quiere conseguir (típicamente 18-24 meses hasta la siguiente ronda o rentabilidad).
5. **Producir output** — Escribe `outputs/use-of-funds.md`.

## Output Format

`outputs/use-of-funds.md`:

```
# Use of Funds — [Startup] — Ronda de $[Importe]

## Resumen
- Importe de la ronda: $X
- Runway objetivo: X meses
- Burn mensual proyectado post-ronda: $X
- Runway resultante: X meses [✅ cumple objetivo / ⚠️ no cumple]

## Desglose por categoría
| Categoría | % | Importe | Justificación |
|---|---|---|---|
| Equipo/contrataciones | | | |
| Producto/tecnología | | | |
| Marketing/ventas | | | |
| Operaciones/legal/admin | | | |
| Contingencia | | | |
| **Total** | 100% | $X | |

## Milestones que este capital debe alcanzar
| Milestone | Categoría de gasto asociada | Mes estimado |
|---|---|---|
[Los hitos que justifican pedir este importe y que servirán de base para la siguiente ronda]

## Validación de runway
[Muestra el cálculo: importe ÷ burn mensual = runway. Si no cuadra con el objetivo, señálalo y ajusta el desglose]

## Riesgos si el gasto se desvía del plan
[Qué categorías tienen menos margen de error]
```

## Frameworks & Best Practices

- **Cada euro/dólar debe llevar a un hito, no solo a una categoría** — "40% a marketing" no dice nada; "40% a marketing para conseguir 500 clientes pagantes y validar CAC<$150 antes de la Serie A" sí lo hace.
- **La contingencia en una ronda de fundraising es más alta que en un presupuesto normal** — 10-15% frente al 5-10% de `@CFO/agents/planning/annual-budget.md`, porque cubre imprevistos tanto operativos como del propio proceso de cierre de ronda (legal, due diligence extendida).
- **El runway resultante debe alcanzar hasta un hito que desbloquee la siguiente ronda**, no solo hasta agotar el dinero — si el runway termina antes de tener tracción suficiente para levantar la Serie A/A2, el desglose está mal calibrado y hay que decírselo al founder.
- **Related Skills:** `@CFO/skills/fundraising-financial-readiness.md` encadena `financial-model-builder` → `valuation-model` → `use-of-funds`.

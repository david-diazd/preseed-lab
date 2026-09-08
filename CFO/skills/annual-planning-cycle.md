---
name: annual-planning-cycle
description: Ciclo de planificación anual completo — business plan, presupuesto por categoría y escenarios de sensibilidad. Activa con "planificación anual", "annual planning", "ciclo de planning del año", "preparar el presupuesto y plan del año que viene".
type: skill
scope: CFO
chains: [CFO/agents/planning/business-plan, CFO/agents/planning/annual-budget, CFO/agents/analysis/scenario-planning]
reads: [inputs/]
outputs: [outputs/annual-planning-cycle.md]
---

# Annual Planning Cycle Skill

## Cuándo usar
- Empieza un nuevo ejercicio fiscal y el founder quiere planificar estrategia, presupuesto y escenarios de forma conjunta
- El board pide un plan anual completo, no solo cifras sueltas

## Orden de ejecución
1. `@CFO/agents/planning/business-plan.md` — fija la narrativa y los hitos estratégicos del año (o actualiza el existente)
2. `@CFO/agents/planning/annual-budget.md` — traduce esos hitos a presupuesto mensual por categoría, incluyendo el plan de contrataciones que el business plan implica
3. `@CFO/agents/analysis/scenario-planning.md` — estresa ese presupuesto contra escenarios downside, para tener un plan de acción si el año no va según lo previsto

## Qué leer en inputs/
Ver el `## Qué leer en inputs/` de cada agente encadenado. Si `inputs/` está vacío, empieza por `business-plan`, que establecerá el contexto estratégico que los otros dos agentes necesitan.

## Output Format

`outputs/annual-planning-cycle.md`:

```
# Annual Planning Cycle — [Startup] — [Año]

## Resumen del plan
| Bloque | Output | Resumen en una línea |
|---|---|---|
| Business plan | outputs/business-plan.md | |
| Presupuesto anual | outputs/annual-budget.xlsx | |
| Escenarios | outputs/scenario-planning.xlsx | |

## Coherencia entre bloques
[Verifica que el presupuesto refleja los hitos del business plan, y que el escenario downside de scenario-planning parte del mismo burn que el presupuesto — señala cualquier inconsistencia]

## Próximos pasos
[Qué falta decidir o aprobar antes de que el plan quede cerrado — p.ej. aprobación del board del presupuesto]
```

## Frameworks & Best Practices

- **El presupuesto debe derivarse del business plan, no construirse en paralelo** — si las contrataciones del `annual-budget` no coinciden con el plan de equipo descrito en el `business-plan`, hay una inconsistencia que debe resolverse antes de presentar el plan al board.
- **Repite este ciclo cada ejercicio fiscal**, y usa `@CFO/skills/monthly-close.md` durante el año para hacer seguimiento del presupuesto ya aprobado.

---
name: ceo
description: Router para los agentes de CEO (estrategia, fundraising, market, operations). Uso: /ceo para ver el menú, o /ceo <nombre-de-agente o descripción en lenguaje natural> para ejecutar directamente el que mejor encaje.
argument-hint: "[nombre de agente o descripción de lo que necesitas]"
---

# CEO Router

Este comando resuelve peticiones sobre los agentes de `CEO/agents/` (fundraising, strategy, market, operations) — ver `CEO/README.md` para la tabla completa y descripciones detalladas.

## Comportamiento

1. **Sin argumento:** lista los agentes de CEO agrupados por dominio (misma info que la tabla de `CEO/README.md`) y pregunta al usuario cuál quiere ejecutar.
2. **Con argumento que es un nombre exacto de agente** (p.ej. `pitch-deck`): resuelve directamente a `@CEO/agents/<dominio>/<nombre>.md` y ejecútalo con el resto del texto (si lo hay) como instrucción.
3. **Con argumento en lenguaje natural** (p.ej. "quiero mejorar mi pitch deck"): empareja semánticamente contra los triggers/descripción de los agentes de CEO listados abajo. Si hay un match claro, carga ese agente y ejecuta la tarea inmediatamente con el texto completo como instrucción — no muestres el menú.
4. **Redirección cross-role:** si el mejor match no está en CEO sino en CTO, CMO, CLO, CFO o VC-agent, léelo en `.claude/skills/_shared/agents-index.md`, ejecútalo igualmente, y avisa brevemente ("esto es un agente de CLO, lo ejecuto desde ahí").
5. **Ambiguo:** si no hay match claro dentro ni fuera de CEO, cae al menú del paso 1.

## Agentes de CEO

### Fundraising
pitch-deck, financial-model, data-room, investor-research, fundraising-email, accelerator-application, board-update, market-research, competitive-analysis

### Strategy
vision-mission, okr-planning, business-model-canvas, hiring-plan, cap-table

### Market
market-sizing, industry-analysis, customer-discovery, market-entry

### Operations
process-docs, proposal-generation

Para el índice completo cross-role (usado en el paso 4), lee `.claude/skills/_shared/agents-index.md`.

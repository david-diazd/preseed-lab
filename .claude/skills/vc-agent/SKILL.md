---
name: vc-agent
description: Router para los agentes de simulación de inversor en VC-agent. Uso: /vc-agent para ver el menú, o /vc-agent <nombre-de-agente o descripción en lenguaje natural> para ejecutar directamente el que mejor encaje.
argument-hint: "[nombre de agente o descripción de lo que necesitas]"
---

# VC-agent Router

Este comando resuelve peticiones sobre los agentes de `VC-agent/agents/` (simulación de inversor) — ver la sección "VC-agent — Investor Simulation" del `README.md` raíz para la tabla completa.

## Comportamiento

1. **Sin argumento:** lista los 12 agentes de VC-agent con una línea de qué analiza cada uno, y pregunta al usuario cuál quiere ejecutar. Menciona también los 3 perfiles de feedback en `VC-agent/profiles/` (friendly-mentor, brutal-vc, operator) por si quiere combinar uno.
2. **Con argumento que es un nombre exacto de agente** (p.ej. `financial-analyst`): resuelve directamente a `@VC-agent/agents/<nombre>.md` y ejecútalo con el resto del texto (si lo hay) como instrucción.
3. **Con argumento en lenguaje natural** (p.ej. "simula si esto es invertible" o "revisa mi exposición legal como inversor"): empareja semánticamente contra `## What you analyze` de los agentes listados abajo. Si hay un match claro, carga ese agente y ejecuta la tarea inmediatamente con el texto completo como instrucción — no muestres el menú.
4. **Redirección cross-role:** si el mejor match es en realidad un agente productor de documentos (CEO/CTO/CMO/CLO/CFO) en vez de un agente de simulación, léelo en `.claude/skills/_shared/agents-index.md`, ejecútalo igualmente, y avisa brevemente ("esto es un agente de CLO, lo ejecuto desde ahí").
5. **Ambiguo:** si no hay match claro dentro ni fuera de VC-agent, cae al menú del paso 1.

## Agentes de VC-agent

pitch-deck-analyst, market-analyst, financial-analyst, vc-partner, growth-expert, founder-validator, competitive-intelligence, market-validator, checklist-evaluator, global-scorer, vc-qa-simulator, legal-red-flags-analyst

Para el índice completo cross-role (usado en el paso 4), lee `.claude/skills/_shared/agents-index.md`.

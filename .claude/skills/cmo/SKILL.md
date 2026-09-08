---
name: cmo
description: Router para los agentes de CMO (marketing, growth, brand). Uso: /cmo para ver el menú, o /cmo <nombre-de-agente o descripción en lenguaje natural> para ejecutar directamente el que mejor encaje.
argument-hint: "[nombre de agente o descripción de lo que necesitas]"
---

# CMO Router

Este comando resuelve peticiones sobre los agentes de `CMO/agents/` (marketing, growth, brand) — ver `CMO/README.md` para la tabla completa y descripciones detalladas.

## Comportamiento

1. **Sin argumento:** lista los agentes de CMO agrupados por dominio (misma info que la tabla de `CMO/README.md`) y pregunta al usuario cuál quiere ejecutar.
2. **Con argumento que es un nombre exacto de agente** (p.ej. `landing-page`): resuelve directamente a `@CMO/agents/<dominio>/<nombre>.md` y ejecútalo con el resto del texto (si lo hay) como instrucción.
3. **Con argumento en lenguaje natural** (p.ej. "quiero planear el lanzamiento"): empareja semánticamente contra los triggers/descripción de los agentes de CMO listados abajo. Si hay un match claro, carga ese agente y ejecuta la tarea inmediatamente con el texto completo como instrucción — no muestres el menú.
4. **Redirección cross-role:** si el mejor match no está en CMO sino en CEO, CTO, CLO, CFO o VC-agent, léelo en `.claude/skills/_shared/agents-index.md`, ejecútalo igualmente, y avisa brevemente ("esto es un agente de CEO, lo ejecuto desde ahí").
5. **Ambiguo:** si no hay match claro dentro ni fuera de CMO, cae al menú del paso 1.

## Agentes de CMO

### Marketing
content-strategy, launch-strategy, launch-directory, landing-page, cold-outreach, sales-script, social-content, seo-technical

### Growth
growth-model, lead-research, analytics-setup, pricing-strategy, partnership-strategy

### Brand
brand-positioning, messaging-framework, paid-ads-plan

Para el índice completo cross-role (usado en el paso 4), lee `.claude/skills/_shared/agents-index.md`.

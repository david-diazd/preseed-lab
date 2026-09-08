---
name: cto
description: Router para los agentes de CTO (product, engineering). Uso: /cto para ver el menú, o /cto <nombre-de-agente o descripción en lenguaje natural> para ejecutar directamente el que mejor encaje.
argument-hint: "[nombre de agente o descripción de lo que necesitas]"
---

# CTO Router

Este comando resuelve peticiones sobre los agentes de `CTO/agents/` (product, engineering) — ver `CTO/README.md` para la tabla completa y descripciones detalladas.

## Comportamiento

1. **Sin argumento:** lista los agentes de CTO agrupados por dominio (misma info que la tabla de `CTO/README.md`) y pregunta al usuario cuál quiere ejecutar.
2. **Con argumento que es un nombre exacto de agente** (p.ej. `mvp-scoping`): resuelve directamente a `@CTO/agents/<dominio>/<nombre>.md` y ejecútalo con el resto del texto (si lo hay) como instrucción.
3. **Con argumento en lenguaje natural** (p.ej. "necesito definir el scope del MVP"): empareja semánticamente contra los triggers/descripción de los agentes de CTO listados abajo. Si hay un match claro, carga ese agente y ejecuta la tarea inmediatamente con el texto completo como instrucción — no muestres el menú.
4. **Redirección cross-role:** si el mejor match no está en CTO sino en CEO, CMO, CLO, CFO o VC-agent, léelo en `.claude/skills/_shared/agents-index.md`, ejecútalo igualmente, y avisa brevemente ("esto es un agente de CEO, lo ejecuto desde ahí").
5. **Ambiguo:** si no hay match claro dentro ni fuera de CTO, cae al menú del paso 1.

## Agentes de CTO

### Product
prd-writing, mvp-scoping, roadmap-planning, user-research-synthesis, feedback-synthesis

### Engineering
architecture-review, tech-stack-evaluation, technical-debt, api-design, security-checklist, devops-setup, scalability-plan, technical-due-diligence, awesome-cto

Para el índice completo cross-role (usado en el paso 4), lee `.claude/skills/_shared/agents-index.md`.

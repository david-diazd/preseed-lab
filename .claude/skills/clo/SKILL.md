---
name: clo
description: Router para los agentes de CLO (constitution, fundraising-legal, ip-contracts, compliance). Uso: /clo para ver el menú, o /clo <nombre-de-agente o descripción en lenguaje natural> para ejecutar directamente el que mejor encaje.
argument-hint: "[nombre de agente o descripción de lo que necesitas]"
---

# CLO Router

Este comando resuelve peticiones sobre los agentes de `CLO/agents/` (constitution, fundraising-legal, ip-contracts, compliance) — ver `CLO/README.md` para la tabla completa y descripciones detalladas.

## Comportamiento

1. **Sin argumento:** lista los agentes de CLO agrupados por dominio (misma info que la tabla de `CLO/README.md`) y pregunta al usuario cuál quiere ejecutar.
2. **Con argumento que es un nombre exacto de agente** (p.ej. `founder-agreement`): resuelve directamente a `@CLO/agents/<dominio>/<nombre>.md` y ejecútalo con el resto del texto (si lo hay) como instrucción.
3. **Con argumento en lenguaje natural** (p.ej. "revisa este contrato con un proveedor" o "qué jurisdicción elijo"): empareja semánticamente contra los triggers/descripción de los agentes de CLO listados abajo. Si hay un match claro, carga ese agente y ejecuta la tarea inmediatamente con el texto completo como instrucción — no muestres el menú.
4. **Redirección cross-role:** si el mejor match no está en CLO sino en CEO, CTO, CMO, CFO o VC-agent, léelo en `.claude/skills/_shared/agents-index.md`, ejecútalo igualmente, y avisa brevemente ("esto es un agente de CEO, lo ejecuto desde ahí").
5. **Ambiguo:** si no hay match claro dentro ni fuera de CLO, cae al menú del paso 1.

## Agentes de CLO

### Constitution
incorporation-checklist, jurisdiction-advisor, bylaws-cap-table-setup

### Fundraising Legal
safe-review, term-sheet-review, legal-due-diligence-prep

### IP & Contracts
contract-review, ip-assignment-review, founder-agreement, nda-generator

### Compliance
terms-of-service, privacy-policy, basic-compliance-checklist

Para el índice completo cross-role (usado en el paso 4), lee `.claude/skills/_shared/agents-index.md`.

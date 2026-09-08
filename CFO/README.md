# CFO — Finanzas

Suite de agentes y skills para el rol de CFO/Finance Cofounder. Cubre planificación (business plan, business case, presupuesto), finanzas de fundraising (modelo financiero editable, valoración, use of funds, DD financiera), reporting (cash flow, KPI dashboard, board financial pack) y análisis (pricing/unit economics, escenarios).

A diferencia de los agentes de `@CEO/agents/fundraising/financial-model.md` (que producen análisis en markdown), los agentes de CFO marcados con 📊 generan un **archivo `.xlsx` real y editable** — con fórmulas nativas, no valores fijos — que el founder puede tocar directamente o importar a Google Sheets.

## Cómo funciona

1. Pon tus documentos en `inputs/` (raíz del repo) — Excels de contabilidad, extractos bancarios, cap table, etc.
2. Invoca el agente con `@CFO/agents/<dominio>/<nombre>.md`, o usa `/cfo` para elegir desde un menú
3. Los resultados se guardan en `outputs/` — en markdown, o en `.xlsx` para los agentes que generan Excel

## Cómo se generan los archivos Excel

Los agentes marcados con 📊 (`excel: true` en su frontmatter) siguen siempre esta convención:

1. **Extrae los datos** de `inputs/` (nunca inventes cifras; si faltan, pregunta).
2. **Escribe y ejecuta un script Python** con `openpyxl` (ya disponible en el entorno) que construye el workbook. El script es una herramienta de trabajo, no un entregable — no lo commitees; puede vivir en el scratchpad de la sesión.
3. **Usa fórmulas nativas de Excel, nunca valores hardcodeados** — si un número aparece en varias pestañas, debe ser una referencia a la misma celda origen (normalmente en una pestaña `Supuestos`), no un valor calculado en Python y pegado como texto. Esto es lo que permite al founder cambiar un input y ver todo recalcularse.
4. **Formatea correctamente** — moneda (`$#,##0`), porcentaje (`0.0%`), encabezados en negrita, columna de "Supuestos"/inputs resaltada visualmente para que se distinga de las celdas calculadas.
5. **Guarda el resultado en `outputs/<nombre>.xlsx`.**
6. **Para Google Sheets**: el `.xlsx` generado se importa directamente — en Google Sheets, `Archivo → Importar → Subir`, conservando fórmulas, formato y gráficas. Si hay un conector de Google Drive activo en la sesión, ofrece subir el archivo directamente en vez de solo generarlo localmente.

## Agentes disponibles

### Planning (3 agentes)
| Agente | Cuándo usarlo |
|---|---|
| `@CFO/agents/planning/business-plan.md` | Business plan completo para banco, subvención, accelerator o uso interno |
| `@CFO/agents/planning/business-case.md` | ROI/payback de una decisión concreta (contratación, herramienta, iniciativa) |
| `@CFO/agents/planning/annual-budget.md` 📊 | Presupuesto anual por categoría con seguimiento real vs. presupuestado |

### Fundraising Finance (4 agentes)
| Agente | Cuándo usarlo |
|---|---|
| `@CFO/agents/fundraising-finance/financial-model-builder.md` 📊 | El Excel editable del modelo financiero (P&L, unit economics, escenarios, dashboard) |
| `@CFO/agents/fundraising-finance/valuation-model.md` 📊 | Valoración pre-money con Scorecard, Berkus, VC Method y comparables |
| `@CFO/agents/fundraising-finance/use-of-funds.md` | Desglose de uso de fondos de la ronda, ligado a milestones |
| `@CFO/agents/fundraising-finance/financial-due-diligence-prep.md` | Checklist y red flags antes de la due diligence financiera |

### Reporting (3 agentes)
| Agente | Cuándo usarlo |
|---|---|
| `@CFO/agents/reporting/cash-flow-forecast.md` 📊 | Previsión de tesorería semanal a 13 semanas |
| `@CFO/agents/reporting/board-financial-pack.md` | Bloque financiero para board meetings e investor updates |
| `@CFO/agents/reporting/kpi-dashboard.md` 📊 | Dashboard vivo con las métricas financieras clave y su tendencia |

### Analysis (2 agentes)
| Agente | Cuándo usarlo |
|---|---|
| `@CFO/agents/analysis/pricing-unit-economics.md` | Pricing y unit economics en profundidad (cohortes, sensibilidad, por canal) |
| `@CFO/agents/analysis/scenario-planning.md` 📊 | Escenarios base/downside/severe downside con plan de acción por trigger |

## Skills

| Skill | Cuándo usarlo |
|---|---|
| `@CFO/skills/fundraising-financial-readiness.md` | Prepara el frente financiero completo antes de una ronda |
| `@CFO/skills/monthly-close.md` | Cierre mensual: cash flow + dashboard + board pack |
| `@CFO/skills/annual-planning-cycle.md` | Ciclo de planificación anual: business plan → presupuesto → escenarios |

## Flujo recomendado antes de una ronda

1. `@CFO/agents/fundraising-finance/financial-model-builder.md` — construye el Excel del modelo
2. `@CFO/agents/fundraising-finance/valuation-model.md` — estima el rango de valoración
3. `@CFO/agents/fundraising-finance/use-of-funds.md` — define en qué se usa el capital
4. `@CFO/agents/fundraising-finance/financial-due-diligence-prep.md` — audita antes de que lo haga el inversor

O directamente: `@CFO/skills/fundraising-financial-readiness.md`

## Flujo recomendado mes a mes

`@CFO/skills/monthly-close.md` — actualiza cash flow, dashboard y genera el bloque financiero del board/investor update en un solo paso.

## Relación con otros roles

- **CEO** (`@CEO/agents/fundraising/financial-model.md`, `@CEO/agents/strategy/cap-table.md`) cubre el análisis narrativo de alto nivel y la simulación de dilución; CFO construye las herramientas numéricas editables y profundiza en pricing, escenarios y presupuesto operativo.
- **CLO** (`@CLO/agents/fundraising-legal/legal-due-diligence-prep.md`) cubre la DD legal; `@CFO/agents/fundraising-finance/financial-due-diligence-prep.md` cubre la DD financiera — ejecútalos juntos antes de una ronda.
- **CMO** (`@CMO/agents/growth/pricing-strategy.md`) cubre estrategia y posicionamiento de precio; `@CFO/agents/analysis/pricing-unit-economics.md` valida esa estrategia con el modelo numérico.

# preseed-lab — Claude Code Startup Assistant (Pre-Seed)

Herramienta para ayudar a founders a preparar su ronda Pre-Seed mediante agentes especializados en Claude Code.

---

## Estructura del repositorio

```
/inputs        → Documentos del usuario (ejemplos incluidos; PDFs y XLSXs gitignored)
/outputs       → Resultados generados por los agentes (gitignored)
/skills        → 5 skills comunes compartidas entre roles
/.claude/skills → Claude Code Agent Skills nativas (remove-ai-marks; routers /ceo /cto /cmo /clo /cfo /vc-agent)
/CEO           → 20 agentes + 4 skills (estrategia, fundraising, operaciones, mercado)
/CTO           → 13 agentes + 4 skills (producto, ingeniería, tecnología)
/CMO           → 14 agentes + 4 skills (marketing, growth, brand)
/CLO           → 13 agentes + 3 skills (constitución, legal de fundraising, IP y contratos, compliance)
/CFO           → 12 agentes + 3 skills (planning, finanzas de fundraising, reporting, análisis — genera Excel/Google Sheets editables)
/VC-agent      → 12 agentes de simulación VC + 3 perfiles de feedback
README.md      → Documentación principal
```

El usuario corre `claude` desde la raíz del repo. Las referencias a agentes usan `@CEO/agents/...`, `@CTO/agents/...`, `@CMO/agents/...`, `@CLO/agents/...`, `@CFO/agents/...` y `@VC-agent/agents/...`. Los paths `inputs/` y `outputs/` resuelven desde la raíz. Alternativamente, `/ceo`, `/cto`, `/cmo`, `/clo`, `/cfo` y `/vc-agent` invocan cualquier agente de su suite por nombre o por descripción en lenguaje natural, sin necesitar la ruta exacta.

---

## Instrucciones generales

- Al ejecutar un agente, lee primero el archivo `.md` del agente para entender su workflow, qué buscar en `inputs/` y qué formato de output producir.
- Los documentos del usuario están en `inputs/`. Nunca modifiques archivos en `inputs/`.
- Los resultados se escriben en `outputs/`. Usa el nombre de archivo indicado en el frontmatter `outputs:` de cada agente.
- Si `inputs/` está vacío, sigue la instrucción del agente (normalmente, preguntar al usuario qué necesita).
- Los agentes que tienen `web_search: true` en su frontmatter requieren buscar información actualizada en internet.
- Las skills encadenan varios agentes; sigue el campo `chains:` del frontmatter para el orden.

---

## Agentes por rol

### CEO (20 agentes)
| Dominio | Agentes |
|---|---|
| `CEO/agents/fundraising/` | pitch-deck, financial-model, data-room, investor-research, fundraising-email, accelerator-application, board-update, market-research, competitive-analysis |
| `CEO/agents/strategy/` | vision-mission, okr-planning, business-model-canvas, hiring-plan, cap-table |
| `CEO/agents/market/` | market-sizing, industry-analysis, customer-discovery, market-entry |
| `CEO/agents/operations/` | process-docs, proposal-generation |

### CTO (13 agentes)
| Dominio | Agentes |
|---|---|
| `CTO/agents/product/` | prd-writing, mvp-scoping, roadmap-planning, user-research-synthesis, feedback-synthesis |
| `CTO/agents/engineering/` | architecture-review, tech-stack-evaluation, technical-debt, api-design, security-checklist, devops-setup, scalability-plan, technical-due-diligence |

### CLO (13 agentes)
| Dominio | Agentes |
|---|---|
| `CLO/agents/constitution/` | incorporation-checklist, jurisdiction-advisor, bylaws-cap-table-setup |
| `CLO/agents/fundraising-legal/` | safe-review, term-sheet-review, legal-due-diligence-prep |
| `CLO/agents/ip-contracts/` | contract-review, ip-assignment-review, founder-agreement, nda-generator |
| `CLO/agents/compliance/` | terms-of-service, privacy-policy, basic-compliance-checklist |

### CMO (14 agentes)
| Dominio | Agentes |
|---|---|
| `CMO/agents/marketing/` | content-strategy, launch-strategy, landing-page, cold-outreach, sales-script, social-content, seo-technical |
| `CMO/agents/growth/` | growth-model, analytics-setup, pricing-strategy, partnership-strategy |
| `CMO/agents/brand/` | brand-positioning, messaging-framework, paid-ads-plan |

### CFO (12 agentes)
| Dominio | Agentes |
|---|---|
| `CFO/agents/planning/` | business-plan, business-case, annual-budget (📊 genera Excel) |
| `CFO/agents/fundraising-finance/` | financial-model-builder (📊 Excel), valuation-model (📊 Excel), use-of-funds, financial-due-diligence-prep |
| `CFO/agents/reporting/` | cash-flow-forecast (📊 Excel), board-financial-pack, kpi-dashboard (📊 Excel) |
| `CFO/agents/analysis/` | pricing-unit-economics, scenario-planning (📊 Excel) |

Los agentes marcados 📊 generan un `.xlsx` real y editable (fórmulas nativas, no valores fijos), no solo un análisis en markdown — ver la convención de generación de Excel en `CFO/README.md`. El `.xlsx` resultante se puede importar directamente a Google Sheets (Archivo → Importar → Subir).

### VC-agent (12 agentes)
| Archivo | Función |
|---|---|
| `VC-agent/agents/pitch-deck-analyst.md` | Narrativa, estructura, storytelling |
| `VC-agent/agents/market-analyst.md` | TAM/SAM/SOM, competencia, timing |
| `VC-agent/agents/financial-analyst.md` | Unit economics, proyecciones, burn rate |
| `VC-agent/agents/vc-partner.md` | Simulación de decisión inversora |
| `VC-agent/agents/growth-expert.md` | GTM, tracción, estrategias de crecimiento |
| `VC-agent/agents/founder-validator.md` | Validación del equipo (web search) |
| `VC-agent/agents/competitive-intelligence.md` | Landscape competitivo real (web search) |
| `VC-agent/agents/market-validator.md` | Fact-check de claims de mercado (web search) |
| `VC-agent/agents/checklist-evaluator.md` | Checklist de readiness Pre-Seed (10 criterios) |
| `VC-agent/agents/global-scorer.md` | Score global ponderado + detección de deal-breakers (9 deal-breakers, incluye exposición legal) |
| `VC-agent/agents/vc-qa-simulator.md` | Simulación de reunión con inversor |
| `VC-agent/agents/legal-red-flags-analyst.md` | Exposición legal desde la óptica del inversor (IP, founder agreement, cap table) |

---

## Skills

### Comunes (compartidas)
| Skill | Función |
|---|---|
| `skills/weekly-report.md` | Reporte semanal de progreso |
| `skills/swot-analysis.md` | Análisis SWOT completo |
| `skills/decision-framework.md` | Framework de decisión estructurada |
| `skills/meeting-notes.md` | Notas de reunión + action items |
| `skills/competitor-monitor.md` | Monitoreo de competidores (web search) |

### CEO
| Skill | Función |
|---|---|
| `CEO/skills/fundraising-pipeline.md` | Pipeline de fundraising end-to-end |
| `CEO/skills/board-meeting-prep.md` | Preparación de board meeting |
| `CEO/skills/investor-update.md` | Email de investor update mensual |
| `CEO/skills/strategic-review.md` | Revisión estratégica trimestral |

### CTO
| Skill | Función |
|---|---|
| `CTO/skills/sprint-planning.md` | Planificación de sprint |
| `CTO/skills/incident-postmortem.md` | Post-mortem de incidentes |
| `CTO/skills/tech-radar.md` | Radar tecnológico trimestral |
| `CTO/skills/architecture-decision-record.md` | ADRs formales |

### CMO
| Skill | Función |
|---|---|
| `CMO/skills/campaign-launch.md` | Checklist de lanzamiento de campaña |
| `CMO/skills/content-calendar.md` | Calendario de contenido mensual |
| `CMO/skills/performance-report.md` | Reporte de rendimiento de marketing |
| `CMO/skills/ab-test-analysis.md` | Análisis de A/B tests |

### CLO
| Skill | Función |
|---|---|
| `CLO/skills/incorporation-flow.md` | Flujo completo de constitución de la sociedad |
| `CLO/skills/fundraising-legal-readiness.md` | Preparación legal antes/durante una ronda |
| `CLO/skills/legal-health-check.md` | Auditoría legal periódica |

### CFO
| Skill | Función |
|---|---|
| `CFO/skills/fundraising-financial-readiness.md` | Preparación financiera completa antes de una ronda |
| `CFO/skills/monthly-close.md` | Cierre mensual: cash flow + dashboard + board pack |
| `CFO/skills/annual-planning-cycle.md` | Ciclo de planificación anual: business plan → presupuesto → escenarios |

### Claude Code Agent Skills (`.claude/skills/`)

A diferencia de las skills anteriores (prompt templates referenciados con `@skills/...`), esta carpeta contiene [Claude Code Agent Skills](https://docs.anthropic.com/claude-code) nativas — Claude las invoca automáticamente cuando son relevantes, sin necesidad de `@` referencia.

| Skill | Función |
|---|---|
| `.claude/skills/remove-ai-marks/SKILL.md` | Limpia marcas de procedencia IA (Unicode invisible, metadatos C2PA/EXIF/XMP) de documentos generados antes de compartirlos — p.ej. limpiar metadatos de un PDF de pitch deck antes de enviarlo a inversores. Requiere el servicio Docker [watermarks-remover](https://github.com/guillaumemeyer/watermarks-remover) corriendo localmente. Incluye una capa opcional de reescritura estadística — consulta `references/ethics.md` antes de usarla: es para higiene/privacidad de tu propio contenido, no para hacer pasar trabajo generado por IA como escrito por un humano. |

---

## Flujo de uso

1. El usuario sube sus documentos a `inputs/`
2. Abre Claude Code desde la raíz del repo
3. Referencia el agente deseado (e.g. `@CEO/agents/strategy/okr-planning.md`)
4. Los resultados se guardan en `outputs/`

---

## Convenciones

- Escribe outputs en español salvo que el usuario pida otro idioma.
- Usa el formato markdown especificado en cada agente — no inventes formatos propios.
- Si el agente tiene sección "Related Skills", menciónalas al usuario al final del output.
- Ante la duda, pregunta antes de asumir.

---

## Contexto

Parte de **Startup Canarias** — iniciativa para impulsar el ecosistema emprendedor en Canarias.

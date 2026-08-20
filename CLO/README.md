# CLO — Legal

Suite de agentes y skills para el rol de CLO/Legal Cofounder. Cubre constitución de la sociedad, legal de fundraising, propiedad intelectual/contratos y compliance básico.

## Cómo funciona

1. Pon tus documentos en `inputs/` (raíz del repo)
2. Invoca el agente con `@CLO/agents/<dominio>/<nombre>.md`, o usa `/clo` para elegir desde un menú
3. Los resultados se guardan en `outputs/`

## Agentes disponibles

### Constitution (3 agentes)
| Agente | Cuándo usarlo |
|---|---|
| `@CLO/agents/constitution/jurisdiction-advisor.md` | Decidir en qué país/estado constituir la sociedad |
| `@CLO/agents/constitution/incorporation-checklist.md` | Checklist de trámites de constitución |
| `@CLO/agents/constitution/bylaws-cap-table-setup.md` | Cap table inicial y cláusulas clave de estatutos |

### Fundraising Legal (3 agentes)
| Agente | Cuándo usarlo |
|---|---|
| `@CLO/agents/fundraising-legal/safe-review.md` | Revisar un SAFE o nota convertible recibido |
| `@CLO/agents/fundraising-legal/term-sheet-review.md` | Analizar un term sheet de ronda priced |
| `@CLO/agents/fundraising-legal/legal-due-diligence-prep.md` | Anticipar red flags legales antes de una ronda |

### IP & Contracts (4 agentes)
| Agente | Cuándo usarlo |
|---|---|
| `@CLO/agents/ip-contracts/contract-review.md` | Revisar contratos con clientes/proveedores |
| `@CLO/agents/ip-contracts/ip-assignment-review.md` | Verificar cesión de IP de founders/contractors/empleados |
| `@CLO/agents/ip-contracts/founder-agreement.md` | Formalizar acuerdo entre cofundadores |
| `@CLO/agents/ip-contracts/nda-generator.md` | Generar un NDA unilateral o mutuo |

### Compliance (3 agentes)
| Agente | Cuándo usarlo |
|---|---|
| `@CLO/agents/compliance/terms-of-service.md` | ToS completo para SaaS/app |
| `@CLO/agents/compliance/privacy-policy.md` | Política de privacidad GDPR-ready |
| `@CLO/agents/compliance/basic-compliance-checklist.md` | Checklist básico de compliance laboral/fiscal/datos |

## Skills

| Skill | Cuándo usarlo |
|---|---|
| `@CLO/skills/incorporation-flow.md` | Flujo completo de constitución (jurisdicción → trámites → cap table) |
| `@CLO/skills/fundraising-legal-readiness.md` | Preparación legal antes/durante una ronda |
| `@CLO/skills/legal-health-check.md` | Auditoría legal periódica |

## Flujo recomendado para constituir la empresa

1. `@CLO/agents/constitution/jurisdiction-advisor.md` — decide dónde constituir
2. `@CLO/agents/constitution/incorporation-checklist.md` — checklist de trámites
3. `@CLO/agents/constitution/bylaws-cap-table-setup.md` — cap table y estatutos
4. `@CLO/agents/ip-contracts/founder-agreement.md` — formaliza el acuerdo entre founders

## Flujo recomendado antes de una ronda

1. `@CLO/agents/fundraising-legal/legal-due-diligence-prep.md` — detecta red flags con antelación
2. `@CLO/agents/fundraising-legal/safe-review.md` o `@CLO/agents/fundraising-legal/term-sheet-review.md` — revisa el instrumento recibido

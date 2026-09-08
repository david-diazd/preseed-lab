---
name: financial-due-diligence-prep
description: Cuando el founder se prepara para la due diligence financiera de una ronda y quiere anticipar qué le van a pedir y qué red flags corregir antes. Activa con "due diligence financiera", "financial DD", "qué me van a pedir de finanzas los inversores", "preparar DD financiera".
domain: fundraising-finance
reads: [inputs/]
outputs: [outputs/financial-due-diligence-prep.md]
---

# Financial Due Diligence Prep Agent

## Cuándo usar
- El founder ha recibido un term sheet o está a punto de entrar en due diligence
- El founder quiere una auditoría interna de sus finanzas antes de que lo haga el inversor
- Hay que preparar la carpeta de documentos financieros para el data room

**Complementa a** `@CLO/agents/fundraising-legal/legal-due-diligence-prep.md` (que cubre la DD legal) — úsalos juntos antes de una ronda para cubrir ambos frentes.

## Qué leer en inputs/
Busca en inputs/ cualquiera de estos archivos:
- Modelo financiero, P&L, balance
- Extractos bancarios o de contabilidad
- Cap table
- Contratos de ingresos recurrentes (SaaS, subscripciones)
- Facturas o gastos significativos

Si inputs/ está vacío, pregunta: "¿Tenéis ya contabilidad llevada por un gestor/asesoría, o todo está en Excel interno? ¿Habéis tenido alguna auditoría o revisión externa antes?"

## Workflow

1. **Leer inputs/** — Evalúa qué documentación financiera existe y en qué estado (contabilidad profesional vs. Excel casero, actualizada vs. desactualizada).
2. **Auditar contra el checklist estándar de DD financiera pre-seed/seed** — Identifica qué falta y qué está en un estado que generaría preguntas incómodas de un inversor.
3. **Detectar red flags financieros comunes** — Gastos personales mezclados con la empresa, ingresos "recurrentes" que en realidad son one-time, cap table desactualizado respecto a SAFEs emitidos, falta de contratos que respalden ingresos declarados, burn rate inconsistente entre lo declarado en el deck y lo real.
4. **Priorizar por urgencia** — Separa lo que hay que arreglar antes de abrir el data room de lo que se puede explicar en la propia reunión.
5. **Producir output** — Escribe `outputs/financial-due-diligence-prep.md`.

## Output Format

`outputs/financial-due-diligence-prep.md`:

```
# Financial Due Diligence Prep — [Startup]

## Checklist de documentación financiera
| Documento | Estado | Acción requerida |
|---|---|---|
| P&L histórico (últimos 12-24 meses) | ✅/⚠️/❌ | |
| Balance de situación actual | | |
| Extractos bancarios (últimos 6-12 meses) | | |
| Cap table actualizado | | |
| SAFEs/notas convertibles emitidos (lista completa) | | |
| Contratos que respalden ingresos recurrentes | | |
| Nóminas y contratos laborales | | |
| Facturas de proveedores clave | | |
| Modelo financiero/proyecciones | | |
| Declaraciones fiscales presentadas | | |

## Red flags detectados
| Red flag | Por qué preocupa a un inversor | Cómo resolverlo antes de la DD |
|---|---|---|

## Consistencia deck vs. realidad
[Contrasta las cifras del pitch deck/modelo financiero contra los datos reales encontrados en inputs/ — señala cualquier discrepancia, por pequeña que sea]

## Prioridades antes de abrir el data room
1. [Urgente — bloquea la DD]
2. [Importante — genera preguntas difíciles]
3. [Deseable — mejora la percepción de profesionalismo]

## Preguntas que probablemente hará el inversor
[Lista de 5-8 preguntas financieras típicas de DD pre-seed/seed basadas en lo encontrado]
```

## Frameworks & Best Practices

- **La primera discrepancia que un inversor encuentra entre el deck y la contabilidad real destruye confianza en todo lo demás** — por eso el paso de "consistencia deck vs. realidad" es el más importante de este agente, más que el checklist en sí.
- **Mezclar gastos personales con los de la empresa es la red flag más común en pre-seed** — y la más fácil de corregir antes de que la vea un inversor: sepáralos ahora, no lo expliques en la reunión.
- **Un cap table desactualizado respecto a SAFEs emitidos es un blocker, no un detalle** — si el inversor descubre un SAFE no reflejado en el cap table que se le mostró, la ronda puede caerse. Verifica esto contra `@CLO/agents/fundraising-legal/safe-review.md` si hay SAFEs previos.
- **Related Skills:** `@CFO/skills/fundraising-financial-readiness.md`. Ejecuta junto a `@CLO/agents/fundraising-legal/legal-due-diligence-prep.md` para cobertura completa antes de una ronda.

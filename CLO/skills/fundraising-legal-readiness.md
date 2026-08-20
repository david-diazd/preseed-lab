---
name: fundraising-legal-readiness
description: Preparación legal antes o durante una ronda de fundraising — revisa instrumentos recibidos y detecta red flags antes de cerrar. Activa con "preparación legal para la ronda", "estamos levantando y quiero revisar lo legal", "legal readiness fundraising".
type: skill
scope: CLO
chains: [CLO/agents/fundraising-legal/safe-review, CLO/agents/fundraising-legal/term-sheet-review, CLO/agents/fundraising-legal/legal-due-diligence-prep]
reads: [inputs/]
outputs: [outputs/safe-review.md, outputs/term-sheet-review.md, outputs/legal-due-diligence-prep.md]
---

# Fundraising Legal Readiness Skill

## Cuándo usar
- El founder está en medio de una ronda y ha recibido un SAFE, nota convertible o term sheet
- El founder quiere anticipar qué va a revisar el abogado del inversor antes de que se lo pidan

## Qué leer en inputs/
El documento de inversión recibido (SAFE, nota o term sheet) si existe, más la documentación legal general de la empresa (founder agreement, cap table, cesiones de IP) para la parte de due diligence prep.

## Workflow

1. Si hay un SAFE o nota convertible sobre la mesa, ejecuta `@CLO/agents/fundraising-legal/safe-review.md`.
2. Si hay un term sheet de ronda priced, ejecuta `@CLO/agents/fundraising-legal/term-sheet-review.md` en su lugar (no ambos suelen aplicar a la vez).
3. Independientemente del instrumento, ejecuta `@CLO/agents/fundraising-legal/legal-due-diligence-prep.md` para anticipar red flags generales antes de que el inversor los encuentre.

## Output Format

Cada agente produce su propio output. Al terminar, resume en el chat los puntos a negociar del instrumento (de safe-review o term-sheet-review) junto con los red flags bloqueantes de legal-due-diligence-prep, priorizados por lo que hay que resolver antes de firmar.

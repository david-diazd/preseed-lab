---
name: incorporation-flow
description: Flujo completo para decidir jurisdicción, constituir la sociedad y fijar el cap table inicial. Activa con "quiero constituir la empresa", "flujo de constitución", "empezar a montar la sociedad".
type: skill
scope: CLO
chains: [CLO/agents/constitution/jurisdiction-advisor, CLO/agents/constitution/incorporation-checklist, CLO/agents/constitution/bylaws-cap-table-setup]
reads: [inputs/]
outputs: [outputs/jurisdiction-advisor.md, outputs/incorporation-checklist.md, outputs/bylaws-cap-table-setup.md]
---

# Incorporation Flow Skill

## Cuándo usar
- Los founders están a punto de constituir la sociedad y quieren un flujo guiado, no agentes sueltos
- Nadie del equipo tiene decidida ni la jurisdicción ni el cap table todavía

## Qué leer en inputs/
Los mismos datos que piden los tres agentes encadenados: ubicación de founders, mercado objetivo, perfil de inversores, aportaciones y dedicación de cada founder. Si falta algo, cada agente en la cadena lo pedirá en su paso.

## Workflow

1. Ejecuta `@CLO/agents/constitution/jurisdiction-advisor.md` — decide dónde constituir.
2. Con esa jurisdicción decidida, ejecuta `@CLO/agents/constitution/incorporation-checklist.md` — checklist de trámites.
3. En paralelo o justo después, ejecuta `@CLO/agents/constitution/bylaws-cap-table-setup.md` — cap table y cláusulas de estatutos.

## Output Format

Los tres outputs se generan por separado (`outputs/jurisdiction-advisor.md`, `outputs/incorporation-checklist.md`, `outputs/bylaws-cap-table-setup.md`). Al terminar los tres, resume en el chat: jurisdicción elegida, próximos trámites pendientes, y cap table inicial propuesto — para que el founder tenga una vista consolidada sin abrir los tres archivos.

---
name: legal-health-check
description: Auditoría legal periódica de la startup, fuera del contexto de una ronda concreta. Activa con "auditoría legal", "revisión legal trimestral", "chequeo legal", "legal health check".
type: skill
scope: CLO
chains: [CLO/agents/ip-contracts/ip-assignment-review, CLO/agents/compliance/basic-compliance-checklist, CLO/agents/ip-contracts/contract-review]
reads: [inputs/]
outputs: [outputs/ip-assignment-review.md, outputs/basic-compliance-checklist.md, outputs/contract-review.md]
---

# Legal Health Check Skill

## Cuándo usar
- El founder quiere revisar periódicamente (p.ej. trimestral) que no se han acumulado gaps legales
- Se han incorporado nuevos contractors, empleados o contratos desde la última revisión

## Qué leer en inputs/
Documentación de cesión de IP, contratos activos con clientes/proveedores, y contexto de jurisdicción/datos para el checklist de compliance. Si `inputs/` no se ha actualizado desde la última revisión, pregunta al founder qué ha cambiado (nuevas contrataciones, nuevos contratos, nuevo país de operación).

## Workflow

1. Ejecuta `@CLO/agents/ip-contracts/ip-assignment-review.md` — verifica que toda la IP nueva está cedida.
2. Ejecuta `@CLO/agents/compliance/basic-compliance-checklist.md` — revisa compliance básico actualizado.
3. Si hay contratos nuevos o pendientes de firmar, ejecuta `@CLO/agents/ip-contracts/contract-review.md` sobre cada uno.

## Output Format

Cada agente produce su propio output. Al terminar, resume en el chat solo lo que ha cambiado desde el último chequeo (nuevos gaps, gaps resueltos) para que la auditoría sea rápida de revisar en cada iteración.

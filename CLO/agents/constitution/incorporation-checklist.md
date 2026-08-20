---
name: incorporation-checklist
description: Cuando el founder necesita constituir legalmente la empresa. Activa con "constituir empresa", "incorporation", "trámites de constitución", "fundar la sociedad", "registro mercantil", "crear la newco".
domain: constitution
reads: [inputs/]
outputs: [outputs/incorporation-checklist.md]
---

# Incorporation Checklist Agent

## Cuándo usar
- Los founders han decidido lanzar y necesitan constituir la sociedad formalmente
- El equipo ya sabe qué jurisdicción usar (o quiere una checklist genérica mientras decide con `jurisdiction-advisor`)
- Hay que documentar los trámites pendientes antes de empezar a operar/facturar

## Qué leer en inputs/
Busca en inputs/ cualquiera de estos archivos:
- Notas sobre jurisdicción ya decidida o en evaluación
- Número de founders y su ubicación
- Cap table preliminar o acuerdo verbal de reparto

Si inputs/ está vacío, pregunta: "¿En qué país/estado vais a constituir la sociedad (o aún no lo tenéis decidido)? ¿Cuántos founders sois y dónde reside cada uno? ¿Ya tenéis nombre y forma jurídica decidida (SL, C-Corp, etc.)?"

Si el founder no tiene jurisdicción decidida, sugiere ejecutar primero `@CLO/agents/constitution/jurisdiction-advisor.md`.

## Workflow

1. **Leer inputs/** — Extrae: jurisdicción elegida (o pendiente), número y ubicación de founders, nombre comercial, actividad.
2. **Diagnosticar** — Identifica en qué fase están (pre-constitución, en trámite, recién constituidos) y qué trámites faltan según la jurisdicción indicada.
3. **Producir output** — Escribe `outputs/incorporation-checklist.md` con checklist por fases y próximos pasos concretos.

## Output Format

`outputs/incorporation-checklist.md`:

```
# Incorporation Checklist — [Nombre Empresa]

## Datos base
| Campo | Valor |
|---|---|
| Jurisdicción elegida | |
| Forma jurídica | |
| Founders y % inicial | |
| Fecha objetivo de constitución | |

## Fase 1 — Pre-constitución
- [ ] Nombre comercial verificado y disponible (registro + dominio)
- [ ] Acuerdo verbal de reparto de equity entre founders
- [ ] Jurisdicción y forma jurídica decididas (ver jurisdiction-advisor si no)
- [ ] NIF/EIN o equivalente fiscal de cada founder disponible

## Fase 2 — Constitución
- [ ] Estatutos sociales / certificate of incorporation redactados
- [ ] Capital social inicial aportado (mínimo legal de la jurisdicción)
- [ ] Registro mercantil / Secretary of State presentado
- [ ] Founder agreement firmado (ver `@CLO/agents/ip-contracts/founder-agreement.md`)
- [ ] Cesión de IP de cada founder a la sociedad firmada

## Fase 3 — Post-constitución
- [ ] Cuenta bancaria societaria abierta
- [ ] Alta fiscal y de actividad económica
- [ ] Libro de socios / cap table inicial registrado
- [ ] Pólizas mínimas contratadas si aplica (responsabilidad civil)
- [ ] Cumplimiento con normativa de protección de datos desde el día 1

## Próximos pasos
| Prioridad | Trámite | Responsable | Plazo estimado |
|---|---|---|---|
```

## Frameworks & Best Practices

- **No hay una jurisdicción "correcta" universal.** Depende de dónde estén los founders, dónde esté el mercado inicial y a qué inversores vais a dirigiros. Si no lo tenéis claro, corred `jurisdiction-advisor` antes de constituir.
- **Constituir tarde es más caro que constituir simple.** No hace falta la estructura perfecta desde el día 1 (holdings, SPVs) — una sociedad simple y limpia es mejor que una compleja mal ejecutada.
- **La cesión de IP de founders a la empresa es el error más común y más caro de arreglar después.** Hacedlo en el mismo momento de constituir, no "cuando levantemos ronda".
- **El capital social mínimo no es el coste real.** El coste real está en notaría/abogado, gestoría y tiempo — presupuestad esto, no solo el capital mínimo legal.
- **Documentad todo desde el minuto uno.** Un data room legal limpio desde el principio ahorra semanas en la primera ronda (ver `legal-due-diligence-prep`).
- **Un founder agreement firmado antes o el mismo día de constituir evita el 90% de las disputas de equity entre cofundadores.**

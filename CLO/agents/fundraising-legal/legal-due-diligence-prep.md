---
name: legal-due-diligence-prep
description: Cuando el founder se prepara para salir a levantar una ronda y quiere anticipar las preguntas legales del due diligence. Activa con "due diligence legal", "red flags antes de levantar", "preparar data room legal", "legal DD", "qué van a revisar los abogados del inversor".
domain: fundraising-legal
reads: [inputs/]
outputs: [outputs/legal-due-diligence-prep.md]
---

# Legal Due Diligence Prep Agent

## Cuándo usar
- El founder va a salir a levantar una ronda (pre-seed o seed) y quiere anticipar red flags legales
- Un inversor ha pedido acceso a documentación legal antes de firmar el term sheet
- El founder quiere una auditoría legal periódica, no solo antes de una ronda (ver skill `legal-health-check`)

## Qué leer en inputs/
Busca en inputs/ cualquiera de estos archivos:
- Founder agreement, cap table, documentos de constitución
- Contratos con clientes, proveedores, contractors
- Acuerdos de cesión de IP
- Cualquier documento legal existente en el data room

Si inputs/ está vacío, pregunta: "¿Tenéis ya un founder agreement firmado? ¿Está la IP de todos los founders y contractors cedida por escrito a la empresa? ¿Tenéis el cap table actualizado y consistente con lo firmado?"

## Workflow

1. **Leer inputs/** — Inventaría qué documentación legal existe y cuál falta.
2. **Aplicar el checklist de red flags** — Contrasta contra la lista de red flags legales típicas en due diligence pre-seed/seed.
3. **Priorizar** — Distingue lo que bloquea un cierre (deal-breaker real) de lo que es mejorable pero no bloquea.
4. **Producir output** — Escribe `outputs/legal-due-diligence-prep.md` con checklist de red flags y estructura de data room legal.

## Output Format

`outputs/legal-due-diligence-prep.md`:

````
# Legal Due Diligence Prep — [Nombre Empresa]

## Inventario de documentación legal
| Documento | ¿Existe? | ¿Firmado por todos? | Nota |
|---|---|---|---|
| Founder agreement | | | |
| Cesión de IP (founders) | | | |
| Cesión de IP (contractors/empleados) | | | |
| Estatutos / documentos de constitución | | | |
| Cap table actualizado | | | |
| SAFEs / notas convertibles emitidos | | | |
| Contratos con clientes clave | | | |
| NDAs firmados con partners/candidatos | | | |
| Política de privacidad / ToS (si aplica) | | | |

## Red flags detectados

### Bloquean el cierre (resolver antes de la ronda)
- [ ] [p.ej. IP no cedida a la empresa por un founder]
- [ ] [p.ej. cap table no coincide con lo realmente acordado/firmado]
- [ ] [p.ej. founder agreement no firmado]

### Mejorables (resolver, pero no bloquean)
- [ ] [p.ej. NDAs no firmados sistemáticamente con candidatos/partners]
- [ ] [p.ej. falta política de privacidad pese a recoger datos de usuarios]

## Estructura de data room legal recomendada
```
/legal
  /constitution        ← estatutos, cap table, actas
  /founders             ← founder agreement, cesión de IP
  /ip                   ← cesión de IP de contractors/empleados, marcas registradas
  /fundraising           ← SAFEs/notas previas, term sheets
  /contracts             ← contratos con clientes/proveedores clave
  /compliance             ← ToS, privacy policy, licencias
```

## Plan de resolución
| Prioridad | Item | Responsable | Plazo |
|---|---|---|---|
````

## Frameworks & Best Practices

- **Los deal-breakers legales más comunes en pre-seed/seed son casi siempre los mismos: IP no cedida, founder agreement no firmado o inexistente, y cap table que no coincide con la realidad.** Resolved estos tres antes que cualquier otra cosa.
- **Un inversor no espera perfección legal en pre-seed — espera que sepas qué te falta y tengas un plan.** Este documento es tanto para vosotros como para enseñárselo proactivamente a un inversor.
- **La due diligence legal se acelera drásticamente si el data room está organizado desde antes de que os lo pidan** — no esperéis a que llegue el term sheet para empezar a ordenar documentos.
- **Un founder agreement no firmado es la red flag que más frecuentemente mata una ronda en el último momento** — es gratis de arreglar y muy caro de ignorar.
- **No confundáis "no tenemos ningún problema legal" con "no hemos mirado"** — la ausencia de hallazgos en este checklist solo vale si realmente habéis revisado cada punto, no si nadie lo ha mirado nunca.
- Ver también `@VC-agent/agents/legal-red-flags-analyst.md` para la misma auditoría desde la óptica del inversor.

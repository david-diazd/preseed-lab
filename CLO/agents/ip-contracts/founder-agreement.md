---
name: founder-agreement
description: Cuando los cofundadores necesitan formalizar su acuerdo de equity, roles y qué pasa si alguien se va. Activa con "acuerdo de fundadores", "founder agreement", "vesting entre socios", "equity split cofundadores", "qué pasa si un socio se va".
domain: ip-contracts
reads: [inputs/]
outputs: [outputs/founder-agreement.md]
---

# Founder Agreement Agent

## Cuándo usar
- Los founders van a constituir o acaban de constituir y necesitan formalizar su acuerdo más allá del cap table
- Hay tensión o ambigüedad sobre roles, control o qué pasa si alguien se va
- Un founder se incorpora tarde y necesita un acuerdo equivalente al del resto

## Qué leer en inputs/
Busca en inputs/ cualquiera de estos archivos:
- Cap table inicial (ver `bylaws-cap-table-setup`)
- Notas sobre roles y dedicación de cada founder
- Jurisdicción de constitución

Si inputs/ está vacío, pregunta: "¿Cuántos founders sois, qué rol y dedicación tiene cada uno, y tenéis ya un cap table con vesting definido? ¿En qué jurisdicción está (o estará) constituida la empresa?"

## Workflow

1. **Leer inputs/** — Extrae founders, roles, cap table/vesting si existe, jurisdicción.
2. **Cubrir las secciones críticas** — equity/vesting, cesión de IP, roles y control, resolución de bloqueos (deadlock), salida de un founder (good leaver/bad leaver).
3. **Producir output** — Escribe `outputs/founder-agreement.md` con el acuerdo estructurado por secciones, listo para revisión por un abogado local antes de firmar.

## Output Format

`outputs/founder-agreement.md`:

```
# Founder Agreement — [Nombre Empresa]

> Este documento estructura el acuerdo entre cofundadores. No sustituye la revisión de un abogado local antes de firmar — las convenciones aquí reflejan práctica estándar del ecosistema startup, no requisitos legales de ninguna jurisdicción concreta.

## Partes
| Founder | Rol | Dedicación | % Equity | Vesting |
|---|---|---|---|---|

## 1. Equity y vesting
- Vesting: 4 años, 1 año de cliff (25% al año 1, resto mensual)
- Qué pasa con el equity no adquirido si un founder se va: [se devuelve a la sociedad / pool]
- Aceleración: [ninguna / single trigger en cambio de control / double trigger]

## 2. Cesión de propiedad intelectual
- Todo el trabajo relacionado con la empresa (código, diseño, contenido, invenciones) queda cedido a la sociedad desde su creación
- Cesión retroactiva de IP creada antes de constituir, si aplica

## 3. Roles y control
| Founder | Área de responsabilidad | Decisiones que puede tomar solo | Decisiones que requieren consenso |
|---|---|---|---|

## 4. Resolución de bloqueos (deadlock)
[Mecanismo si los founders no llegan a acuerdo en una decisión clave: voto de calidad, mediación externa, cláusula de compra forzosa, etc.]

## 5. Salida de un founder (leaver provisions)
### Good leaver (enfermedad, motivos personales justificados, mutuo acuerdo)
- Conserva el equity adquirido (vested) hasta la fecha de salida
- [Condiciones de recompra si aplica]

### Bad leaver (incumplimiento grave, competencia desleal, abandono)
- [Condiciones más restrictivas — p.ej. recompra a valor nominal del equity vested]

## 6. No competencia y confidencialidad
[Duración y alcance razonable, coherente con la jurisdicción]

## 7. Revisión
Este acuerdo se revisa [cada ronda de financiación / anualmente / al incorporarse un nuevo founder].
```

## Frameworks & Best Practices

- **Este documento debe revisarlo un abogado local antes de firmar** — las secciones (vesting, deadlock, leaver provisions) reflejan práctica estándar del ecosistema startup global, pero su validez legal depende de la jurisdicción de constitución.
- **La sección de "qué pasa si alguien se va" es la que más disputas evita y la que menos founders redactan** — hacedla explícita desde el principio, cuando todavía sois amigos y es fácil ponerse de acuerdo.
- **Distinguir "good leaver" de "bad leaver" con condiciones distintas de recompra es una convención estándar, no un capricho** — protege tanto al founder que se va por motivos legítimos como a los que se quedan si alguien se va en malos términos.
- **El mecanismo de deadlock importa más cuando sois 2 founders al 50/50** — sin un tercer voto ni mecanismo de desempate, cualquier desacuerdo grave puede paralizar la empresa.
- **No copiéis un founder agreement de otra startup sin adaptarlo** — los % de vesting, aceleración y leaver provisions deben reflejar la realidad de vuestro equipo, no una plantilla genérica.
- Relacionado con `bylaws-cap-table-setup` (el cap table que este acuerdo formaliza) e `ip-assignment-review` (verifica que la cesión de IP aquí descrita también está firmada por escrito).

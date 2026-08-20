---
name: bylaws-cap-table-setup
description: Cuando el founder necesita definir los estatutos sociales y el cap table inicial entre cofundadores. Activa con "estatutos", "bylaws", "cap table inicial", "reparto de equity fundadores", "vesting inicial", "socios fundadores".
domain: constitution
reads: [inputs/]
outputs: [outputs/bylaws-cap-table-setup.md]
---

# Bylaws & Initial Cap Table Setup Agent

## Cuándo usar
- Los founders están constituyendo la sociedad y necesitan definir el reparto inicial de equity
- Hay que decidir cláusulas clave de los estatutos (transmisión de participaciones, mayorías, consejo)
- Un founder se incorpora después del día 1 y hay que ajustar el cap table

## Qué leer en inputs/
Busca en inputs/ cualquiera de estos archivos:
- Acuerdo previo de reparto entre founders (aunque sea informal)
- Aportaciones de cada founder (capital, tiempo dedicado, activos previos aportados)
- Jurisdicción elegida (afecta a terminología y cláusulas obligatorias)

Si inputs/ está vacío, pregunta: "¿Cuántos founders sois, qué aporta cada uno (dinero, tiempo full-time/part-time, IP previa), y hay algún advisor o inversor que ya tenga equity comprometido?"

## Workflow

1. **Leer inputs/** — Extrae founders, aportaciones, dedicación de cada uno, compromisos de equity previos (advisors, friends & family).
2. **Calcular reparto y vesting** — Propón un split justificado (no automáticamente igualitario si la dedicación/aportación es desigual) y un calendario de vesting estándar.
3. **Producir output** — Escribe `outputs/bylaws-cap-table-setup.md` con cap table inicial, vesting, y cláusulas clave de estatutos a incluir.

## Output Format

`outputs/bylaws-cap-table-setup.md`:

```
# Bylaws & Cap Table Setup — [Nombre Empresa]

## Cap table inicial propuesto
| Founder | % Equity | Aportación | Dedicación | Vesting |
|---|---|---|---|---|
| | | | | 4 años, 1 año cliff |

## Pool de equity reservado
| Destino | % reservado | Motivo |
|---|---|---|
| Option pool / equity para contrataciones clave | | |
| Advisors | | |

## Vesting — términos propuestos
- Duración: 4 años
- Cliff: 1 año (0% adquirido antes del año 1; 25% al cumplir el año 1)
- Frecuencia tras el cliff: mensual
- Aceleración: [ninguna / single trigger / double trigger — a decidir]

## Cláusulas clave a incluir en estatutos
- [ ] Restricciones a la transmisión de participaciones (derecho de tanteo/preferencia)
- [ ] Drag-along (arrastre) a partir de qué mayoría
- [ ] Tag-along (acompañamiento) para minoritarios
- [ ] Mayorías reforzadas para decisiones clave (venta de la empresa, ampliaciones, endeudamiento relevante)
- [ ] Composición inicial del órgano de administración

## Riesgos detectados
[p.ej. reparto igualitario pese a dedicación desigual, falta de vesting, founder part-time con % alto]

## Siguiente paso
`incorporation-checklist` con este cap table, y `founder-agreement` para formalizar vesting y roles.
```

## Frameworks & Best Practices

- **Vesting desde el día 1, sin excepciones — incluso entre amigos o familia.** El escenario que hay que proteger es que un founder se vaya al mes 3 con el 25% de la empresa sin haber aportado nada más.
- **4 años con 1 año de cliff es la convención de facto del ecosistema startup** (viene de la práctica US, pero se usa globalmente incluso en SLs españolas) — no es un requisito legal de ninguna jurisdicción, es una convención de mercado.
- **Reparto igualitario no siempre es justo.** Si un founder dedica full-time y otro part-time, o uno aporta el producto ya construido, reflejadlo en el %, no forcéis 50/50 por comodidad social — es la fuente número uno de resentimiento entre cofundadores.
- **Reservad un option pool desde el principio (10-15% típico)** para las primeras contrataciones clave — evita diluir a los founders de forma desordenada más adelante.
- **Las cláusulas de transmisión de participaciones (tanteo, drag-along, tag-along) importan menos al principio y mucho en una venta o ronda futura** — no las paséis por alto solo porque "somos dos amigos".
- **Un founder que se incorpora tarde no debería recibir equity sin vesting propio** — trátalo como una nueva concesión con su propio calendario, no como parte retroactiva del split inicial.

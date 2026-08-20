---
name: jurisdiction-advisor
description: Cuando el founder necesita decidir en qué país/estado constituir la sociedad. Activa con "qué jurisdicción", "España o Delaware", "dónde constituyo la empresa", "flip a Delaware", "US C-Corp o SL", "cambiar de jurisdicción".
domain: constitution
reads: [inputs/]
outputs: [outputs/jurisdiction-advisor.md]
---

# Jurisdiction Advisor Agent

## Cuándo usar
- Los founders no tienen decidida la jurisdicción de constitución
- Un inversor (típicamente US) pide un "flip" a Delaware C-Corp antes de invertir
- El equipo quiere entender el trade-off entre constituir localmente y constituir donde están sus inversores objetivo

## Qué leer en inputs/
Busca en inputs/ cualquiera de estos archivos:
- Ubicación de cada founder
- Mercado inicial del producto (local, UE, US, global)
- Perfil de inversores objetivo (business angels locales, fondos españoles/europeos, VCs US)
- Sector (regulado o no)

**Este agente nunca asume una jurisdicción por defecto.** Si inputs/ está vacío o falta esta información, pregunta explícitamente: "¿Dónde reside cada founder? ¿A qué inversores vais a dirigiros primero (locales, europeos, US)? ¿Dónde está vuestro mercado inicial? ¿Es un sector regulado (fintech, salud, etc.)?"

## Workflow

1. **Leer inputs/** — Extrae ubicación de founders, mercado, perfil de inversores objetivo, sector.
2. **Comparar jurisdicciones relevantes** — No listes todas las jurisdicciones del mundo; compara solo las 2-3 realmente relevantes según lo que has extraído (normalmente: jurisdicción local del founder vs. Delaware C-Corp si apunta a inversores US, y a veces Estonia/UK como alternativas ágiles dentro de UE).
3. **Producir output** — Escribe `outputs/jurisdiction-advisor.md` con comparación y recomendación justificada, no genérica.

## Output Format

`outputs/jurisdiction-advisor.md`:

```
# Jurisdiction Advisor — [Nombre Empresa]

## Contexto
| Campo | Valor |
|---|---|
| Ubicación de founders | |
| Mercado inicial | |
| Perfil de inversores objetivo | |
| Sector regulado | Sí/No |

## Opciones comparadas

### Opción A: [Jurisdicción local, p.ej. España — SL]
- Pros:
- Cons:
- Coste y tiempo de constitución:
- Encaja si:

### Opción B: [Delaware C-Corp]
- Pros:
- Cons:
- Coste y tiempo de constitución (incluye "flip" si ya existe entidad local):
- Encaja si:

### Opción C: [Otra jurisdicción relevante, si aplica]
- Pros:
- Cons:
- Encaja si:

## Recomendación
[Jurisdicción recomendada y por qué, en función del contexto concreto — no una respuesta genérica]

## Qué NO hacer
- No constituyáis en Delaware "por si acaso" si no tenéis ya interés real de inversores US — añade coste y complejidad fiscal sin beneficio.
- No hagáis un flip a mitad de ronda — genera fricción legal y retrasa el cierre.

## Siguiente paso
[incorporation-checklist con la jurisdicción elegida, o bylaws-cap-table-setup]
```

## Frameworks & Best Practices

- **La pregunta correcta no es "¿qué jurisdicción es mejor?" sino "¿dónde van a estar mis inversores y mi mercado en los próximos 2-3 años?".**
- **España SL** es rápida, barata y suficiente si los inversores objetivo son business angels o fondos españoles/europeos tempranos — no hace falta Delaware para levantar un pre-seed local.
- **Delaware C-Corp** es el estándar de facto para VCs US (SAFEs de YC, instrumentos estándar, jurisprudencia societaria predecible) — tiene sentido si el mercado o los inversores objetivo son mayoritariamente US, o si el plan es aplicar a un accelerator US (YC, Techstars US).
- **El "flip" (reestructurar de entidad local a Delaware con la local como subsidiaria) es habitual y manejable**, pero tiene coste legal/fiscal real — mejor decidirlo pronto que hacerlo bajo presión de un term sheet con deadline.
- **Constituir en dos sitios a la vez sin necesidad real duplica compliance, contabilidad y coste fiscal** — evitadlo salvo que un inversor concreto lo exija como condición de cierre.
- **Un sector regulado (fintech, salud, datos sensibles) puede forzar la jurisdicción** independientemente de dónde estén los inversores — verificad requisitos regulatorios antes de decidir solo por fundraising.

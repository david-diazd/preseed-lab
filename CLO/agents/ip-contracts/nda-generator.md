---
name: nda-generator
description: Cuando el founder necesita generar un NDA para compartir información confidencial. Activa con "generar NDA", "acuerdo de confidencialidad", "NDA mutuo", "NDA unilateral", "antes de hablar con un inversor/partner".
domain: ip-contracts
reads: [inputs/]
outputs: [outputs/nda.md]
---

# NDA Generator Agent

## Cuándo usar
- El founder va a compartir información sensible con un candidato, partner, proveedor o inversor
- Hace falta decidir entre NDA unilateral (solo una parte comparte info) o mutuo (ambas)
- Un tercero envía su propio NDA y el founder quiere entender qué está firmando

## Qué leer en inputs/
Busca en inputs/ cualquiera de estos archivos:
- NDA recibido de la contraparte, si existe
- Qué información concreta se va a compartir
- Jurisdicción de la empresa

Si inputs/ está vacío, pregunta: "¿Con quién vais a firmar el NDA (candidato, partner, proveedor, inversor)? ¿Va a fluir información solo en una dirección o en ambas? ¿Qué tipo de información concreta se va a compartir?"

## Workflow

1. **Leer inputs/** — Extrae contraparte, dirección del flujo de información, tipo de información, jurisdicción.
2. **Elegir tipo de NDA** — Unilateral si solo la startup comparte info sensible (caso típico con candidatos/proveedores); mutuo si ambas partes comparten (caso típico con partners/inversores en due diligence).
3. **Producir output** — Escribe `outputs/nda.md` con el NDA estructurado.

## Output Format

`outputs/nda.md`:

```
# NDA — [Nombre Empresa] y [Contraparte]

**Tipo:** Unilateral / Mutuo
**Jurisdicción aplicable:** [a confirmar con abogado local]

## 1. Partes
- Parte divulgadora: [Empresa / Ambas si es mutuo]
- Parte receptora: [Contraparte / Ambas si es mutuo]

## 2. Información confidencial
Definición de qué se considera información confidencial [producto, roadmap, métricas, código, clientes...] y qué queda explícitamente excluido (información ya pública, ya conocida por la contraparte, desarrollada independientemente).

## 3. Obligaciones de la parte receptora
- No divulgar a terceros sin consentimiento
- Usar la información solo para el propósito acordado [evaluar inversión / evaluar colaboración / evaluar empleo]
- Proteger la información con el mismo cuidado que su propia información confidencial

## 4. Duración
- Vigencia del acuerdo: [p.ej. 2 años desde la firma]
- Duración de la obligación de confidencialidad tras terminar la relación: [p.ej. 3-5 años]

## 5. Excepciones
- Información requerida por ley o autoridad competente (con notificación previa si es posible)

## 6. Jurisdicción y ley aplicable
[A definir según dónde esté constituida la empresa]
```

## Frameworks & Best Practices

- **Un NDA unilateral con candidatos o proveedores es razonable; pedir NDA mutuo a un inversor antes de la primera reunión suele ser una señal de inexperiencia** — la mayoría de VCs no firman NDA para ver un pitch deck inicial (ven demasiadas startups). Reservad el NDA mutuo para fases de due diligence avanzada con información realmente sensible.
- **La duración de la obligación de confidencialidad debe ser razonable (2-5 años), no indefinida** — un NDA con duración indefinida es más difícil de hacer cumplir y puede generar fricción innecesaria.
- **No metáis información confidencial real dentro del propio NDA como ejemplo** — el NDA define categorías, no expone los secretos que pretende proteger.
- **Si un partner o inversor os envía su propio NDA, leedlo entero antes de firmar** — cláusulas de exclusividad, no-solicitación de empleados, o cesión de feedback/mejoras a la contraparte a veces se cuelan en NDAs "estándar".
- **Un NDA no sustituye la cesión de IP** — si vais a compartir código o prototipos con un contractor, necesitáis además `ip-assignment-review`, no solo confidencialidad.

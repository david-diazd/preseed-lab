---
name: ip-assignment-review
description: Cuando el founder necesita verificar que la propiedad intelectual del producto está correctamente cedida a la empresa. Activa con "cesión de IP", "propiedad intelectual", "IP assignment", "código no cedido", "invention assignment", "quién es dueño del código".
domain: ip-contracts
reads: [inputs/]
outputs: [outputs/ip-assignment-review.md]
---

# IP Assignment Review Agent

## Cuándo usar
- Un founder escribió código o diseñó el producto antes de constituir la sociedad
- Se han incorporado contractors, freelancers o empleados que producen IP para el producto
- Un inversor pregunta explícitamente si toda la IP pertenece a la empresa (siempre lo hace en due diligence)

## Qué leer en inputs/
Busca en inputs/ cualquiera de estos archivos:
- Acuerdos de cesión de IP de founders, empleados o contractors
- Lista de quién ha contribuido código/diseño/contenido al producto
- Contratos de trabajo o de servicios existentes

Si inputs/ está vacío, pregunta: "¿Quién ha escrito código o creado activos del producto (founders, empleados, freelancers, agencias)? ¿Hay algún acuerdo escrito de cesión de esa IP a la empresa?"

## Workflow

1. **Leer inputs/** — Inventaría a todos los contribuyentes de IP (founders, empleados, contractors, agencias) y qué documentación de cesión existe para cada uno.
2. **Detectar gaps** — Identifica quién ha contribuido IP sin cesión firmada, incluyendo IP creada *antes* de constituir la sociedad.
3. **Producir output** — Escribe `outputs/ip-assignment-review.md` con inventario de gaps y plan de resolución.

## Output Format

`outputs/ip-assignment-review.md`:

```
# IP Assignment Review — [Nombre Empresa]

## Inventario de contribuyentes de IP
| Contribuyente | Tipo (founder/empleado/contractor/agencia) | Qué aportó | ¿Cesión firmada? | Fecha del acuerdo vs. fecha de la aportación |
|---|---|---|---|---|

## Gaps detectados
- [ ] [p.ej. Founder X escribió el MVP antes de constituir — falta cesión retroactiva]
- [ ] [p.ej. Contractor Y desarrolló el diseño de marca sin contrato de cesión de IP]
- [ ] [p.ej. Empleado Z no tiene invention assignment clause en su contrato]

## Riesgo por gap
| Gap | Severidad | Impacto si no se resuelve |
|---|---|---|
| | Alta/Media/Baja | |

## Plan de resolución
| Prioridad | Acción | Responsable | Plazo |
|---|---|---|---|
```

## Frameworks & Best Practices

- **La IP creada antes de constituir la sociedad no pertenece automáticamente a la empresa en ninguna jurisdicción** — necesita un acuerdo explícito de cesión retroactiva del founder a la newco, firmado en el momento de constituir.
- **Un contractor o freelancer que no tiene cláusula de cesión de IP en su contrato conserva los derechos por defecto en la mayoría de jurisdicciones** — el "trabajo por encargo" no cede automáticamente la propiedad salvo que el contrato lo diga expresamente.
- **Empleados sí ceden por defecto en muchas jurisdicciones (invención de encargo), pero no en todas ni para todo tipo de IP (marcas, diseño, contenido)** — no asumáis, verificad según la jurisdicción de constitución.
- **Este es uno de los gaps más comunes y más baratos de arreglar pronto, y uno de los más caros de arreglar tarde** (un contractor que ya no colabora con la empresa puede negarse a firmar la cesión retroactiva, o pedir dinero a cambio).
- **Agencias externas (diseño, desarrollo) casi nunca ceden IP por defecto** — revisad explícitamente el contrato de servicios, no asumáis que "lo que pagamos es nuestro".
- Relacionado con `legal-due-diligence-prep` — la IP no cedida es uno de los red flags que más frecuentemente bloquea un cierre de ronda.

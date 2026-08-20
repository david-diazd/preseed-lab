---
name: basic-compliance-checklist
description: Cuando el founder quiere una checklist básica de cumplimiento normativo para una startup pre-seed. Activa con "compliance básico", "checklist regulatorio", "cumplimiento laboral/fiscal", "qué normativa tengo que cumplir".
domain: compliance
reads: [inputs/]
outputs: [outputs/basic-compliance-checklist.md]
---

# Basic Compliance Checklist Agent

## Cuándo usar
- El founder quiere saber qué obligaciones de compliance mínimas tiene una startup en su etapa
- Se va a contratar al primer empleado y hay que revisar compliance laboral
- El producto empieza a recoger datos de usuarios y hay que revisar compliance de protección de datos

## Qué leer en inputs/
Busca en inputs/ cualquiera de estos archivos:
- Jurisdicción de constitución y de operación
- Tipo de datos que recoge el producto (personales, financieros, salud, ninguno)
- Si hay empleados o solo founders/contractors
- Sector (regulado o no)

Si inputs/ está vacío, pregunta: "¿En qué jurisdicción operáis? ¿Recogéis datos personales de usuarios? ¿Tenéis o vais a tener empleados (no solo founders/contractors)? ¿Es un sector regulado (fintech, salud, etc.)?"

## Workflow

1. **Leer inputs/** — Extrae jurisdicción, tipo de datos manejados, situación laboral del equipo, sector.
2. **Aplicar checklist por área** — Protección de datos, laboral, fiscal básico, y sector-específico si aplica.
3. **Producir output** — Escribe `outputs/basic-compliance-checklist.md` priorizado por urgencia real en pre-seed (no todo lo posible, solo lo que aplica ahora).

## Output Format

`outputs/basic-compliance-checklist.md`:

```
# Basic Compliance Checklist — [Nombre Empresa]

## Contexto
| Campo | Valor |
|---|---|
| Jurisdicción de operación | |
| Recoge datos personales | Sí/No |
| Tiene empleados (no solo founders) | Sí/No |
| Sector regulado | Sí/No — cuál |

## Protección de datos
- [ ] Política de privacidad publicada y actualizada (ver `privacy-policy`)
- [ ] Base legal identificada para cada tratamiento de datos personales
- [ ] Proveedores externos con acceso a datos personales tienen contrato de encargado de tratamiento (o equivalente)
- [ ] Procedimiento mínimo ante una brecha de datos definido

## Laboral (si hay empleados)
- [ ] Contratos de trabajo formalizados y dados de alta según la jurisdicción
- [ ] Cláusula de invention assignment / cesión de IP en cada contrato
- [ ] Cumplimiento de salario mínimo y jornada aplicable
- [ ] Prevención de riesgos laborales mínima (si aplica presencialmente)

## Fiscal básico
- [ ] Alta de actividad económica realizada
- [ ] Calendario de obligaciones fiscales periódicas identificado (IVA/VAT, retenciones, impuesto de sociedades)
- [ ] Facturación cumple requisitos formales de la jurisdicción

## Sector-específico (solo si aplica)
- [ ] [p.ej. licencia fintech, autorización sanitaria — a rellenar según sector]

## Prioridad ahora vs. más adelante
| Item | Urgencia (ahora / próximos 3 meses / cuando escale) |
|---|---|
```

## Frameworks & Best Practices

- **En pre-seed, compliance no significa "cumplirlo todo perfecto" — significa saber qué se aplica ahora y qué se puede posponer sin riesgo real.** No tratéis esto como una auditoría enterprise.
- **Protección de datos es lo primero que revisa cualquier inversor o cliente enterprise, incluso en pre-seed** — si el producto recoge datos personales, la política de privacidad y la base legal de tratamiento no son opcionales desde el día 1.
- **El primer contrato laboral es el momento de meter la cláusula de cesión de IP** — no lo dejéis para "cuando crezcamos", es gratis hacerlo bien desde el principio y caro arreglarlo después.
- **Este checklist es genérico por diseño — no sustituye asesoría fiscal/laboral local**, que varía significativamente por jurisdicción y sector.
- **No sobre-invirtáis en compliance sectorial antes de validar el modelo de negocio**, salvo que el sector lo exija legalmente para operar en absoluto (fintech, salud) — en ese caso no es opcional ni pre-seed lo pospone.

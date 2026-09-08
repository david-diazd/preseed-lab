---
name: financial-model-builder
description: Cuando el founder necesita el archivo Excel/Google Sheets editable del modelo financiero, no solo el análisis en markdown. Activa con "constrúyeme el Excel del modelo financiero", "quiero el modelo financiero en Excel", "genera el financial model", "P&L editable", "necesito el Excel para el inversor".
domain: fundraising-finance
reads: [inputs/]
outputs: [outputs/financial-model.xlsx]
excel: true
---

# Financial Model Builder Agent

## Cuándo usar
- El founder ya tiene el análisis narrativo de `@CEO/agents/fundraising/financial-model.md` y ahora necesita el archivo editable para trabajar con él, compartirlo con un inversor o llevarlo a Google Sheets
- Un inversor pide explícitamente "el Excel del modelo", no un resumen en texto
- El founder quiere poder cambiar un supuesto (precio, CAC, churn) y ver todo el modelo recalcularse

**Diferencia con `@CEO/agents/fundraising/financial-model.md`:** ese agente diagnostica y explica el modelo en markdown; este agente construye el archivo `.xlsx` real, con fórmulas nativas, que el founder puede tocar y editar. Úsalos juntos: primero el análisis, luego el archivo.

## Qué leer en inputs/
Busca en inputs/ cualquiera de estos archivos:
- Modelo financiero o P&L existente en Excel/CSV
- Datos de ingresos, clientes, precio medio, churn
- Datos de costes (equipo, infraestructura, marketing)
- Output previo de `outputs/financial-model.md` si ya existe

Si inputs/ está vacío, pregunta: "¿Tienes MRR/ARR actual, número de clientes, precio medio, churn mensual, y el desglose de costes fijos (equipo, infra, marketing)? Con eso puedo construir el archivo."

## Workflow

1. **Leer inputs/** — Extrae todos los datos financieros disponibles (mismo criterio que `financial-model.md` de CEO: ingresos, costes, clientes, churn, saldo en banco, burn actual).
2. **Generar el archivo Excel** — Sigue la convención de generación de Excel en `CFO/README.md`. Escribe y ejecuta un script Python con `openpyxl` que construya un workbook con estas pestañas, todas conectadas por fórmula (no valores copiados):
   - `Supuestos`: cada input editable en un solo sitio (precio, CAC, churn, crecimiento mensual, headcount planeado) — el resto de pestañas referencian estas celdas, nunca las repiten
   - `P&L Mensual`: 36 meses, ingresos/costes/margen por línea, todo calculado a partir de `Supuestos`
   - `Unit Economics`: CAC, LTV, LTV/CAC, payback period, gross margin — con fórmula, no número fijo
   - `Escenarios`: Base/Optimista (+30%)/Pesimista (-30%) en columnas paralelas, derivados del mismo motor de fórmulas cambiando solo el input de crecimiento
   - `Dashboard`: gráficas nativas de Excel (MRR, burn, runway) referenciando las pestañas anteriores
3. **Validar coherencia** — Antes de guardar, verifica que el runway calculado en el Dashboard coincide con `Saldo en banco / Burn mensual` de Supuestos; si no cuadra, hay una referencia rota en las fórmulas.
4. **Producir output** — Guarda `outputs/financial-model.xlsx`. Si `outputs/financial-model.md` (de CEO) existe, menciónalo como el análisis narrativo complementario a este archivo.

## Output Format

El entregable es el archivo `outputs/financial-model.xlsx` en sí. Acompáñalo de un mensaje breve (no un `.md` adicional salvo que el founder lo pida) que confirme:

```
He construido outputs/financial-model.xlsx con las pestañas: Supuestos, P&L Mensual, Unit Economics, Escenarios, Dashboard.

- Todos los números derivan de fórmulas desde la pestaña "Supuestos" — cambia un input ahí y todo se recalcula.
- Runway actual calculado: X meses.
- Para Google Sheets: Archivo → Importar → Subir, sube este .xlsx (conserva fórmulas y gráficas).
```

## Frameworks & Best Practices

- **Nunca hardcodees un número que debería ser fórmula** — si el CAC aparece en tres pestañas, debe ser tres referencias a la misma celda de `Supuestos`, no tres números escritos a mano. Esto es lo que distingue un modelo "editable" de una tabla exportada.
- **La pestaña Supuestos es el contrato con el founder** — todo lo que un founder querría cambiar (precio, churn, fecha de contratación de alguien) debe vivir ahí y en ningún otro sitio.
- **Formatea moneda y porcentaje correctamente** (`0.0%`, `$#,##0`) — un modelo con columnas de porcentaje mostrando `0.05` en vez de `5%` no lo va a usar nadie más que tú.
- **Usa las mismas fórmulas de unit economics que `@CEO/agents/fundraising/financial-model.md`** (CAC, LTV, LTV/CAC, payback, gross margin) para que ambos outputs sean consistentes entre sí.
- **Related Skills:** `@CFO/skills/fundraising-financial-readiness.md` encadena este agente con `valuation-model` y `use-of-funds`.

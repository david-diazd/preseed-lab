---
name: kpi-dashboard
description: Cuando el founder quiere todas sus métricas financieras clave en un único dashboard vivo, con gráficas, en vez de repartidas en varios documentos. Activa con "dashboard financiero", "kpi dashboard", "métricas financieras en un solo sitio", "necesito un dashboard para ver todo de un vistazo".
domain: reporting
reads: [inputs/]
outputs: [outputs/kpi-dashboard.xlsx]
excel: true
---

# KPI Dashboard Agent

## Cuándo usar
- El founder tiene datos financieros repartidos en varios Excels/documentos y quiere un único punto de referencia
- Hace falta una herramienta que se actualice mes a mes (pegar datos nuevos) y recalcule todo automáticamente, en vez de rehacer el análisis cada vez
- El founder quiere ver visualmente la tendencia de sus métricas clave (MRR, burn, runway, CAC/LTV) en vez de solo tablas

## Qué leer en inputs/
Busca en inputs/ cualquiera de estos archivos:
- Histórico de MRR/ingresos por mes
- Histórico de clientes (altas/bajas) por mes
- Histórico de gastos/burn por mes
- Cualquier output previo de CFO (`financial-model.xlsx`, `annual-budget.xlsx`)

Si inputs/ está vacío, pregunta: "¿Tienes datos mes a mes de al menos los últimos 3-6 meses (ingresos, clientes, gastos)? Cuantos más meses de histórico, mejor la vista de tendencia."

## Workflow

1. **Leer inputs/** — Extrae el histórico mensual disponible de ingresos, clientes, gastos y cualquier otra métrica relevante al negocio (usuarios activos, NPS, etc. si el founder los menciona).
2. **Generar el archivo Excel** — Sigue la convención de `CFO/README.md`. Pestañas:
   - `Datos Brutos`: una fila por mes con todas las métricas en crudo — es la única pestaña donde el founder pega/escribe datos nuevos cada mes
   - `Métricas Calculadas`: MRR growth %, burn rate, runway, CAC, LTV, LTV/CAC, gross margin — todo con fórmula referenciando `Datos Brutos`, se recalcula solo al añadir una fila nueva
   - `Dashboard`: gráficas nativas de Excel (líneas para MRR y burn, barras para clientes nuevos/perdidos, indicador de runway) que se actualizan automáticamente
3. **Diseñar para actualización mensual sin fricción** — La única acción que el founder debería tener que hacer cada mes es añadir una fila en `Datos Brutos`; todo lo demás debe recalcularse solo.
4. **Producir output** — Guarda `outputs/kpi-dashboard.xlsx` y resume las 3-4 métricas que más han cambiado respecto al mes anterior si hay histórico suficiente.

## Output Format

El entregable principal es `outputs/kpi-dashboard.xlsx`. Acompáñalo de un resumen breve:

```
He construido outputs/kpi-dashboard.xlsx con 3 pestañas: Datos Brutos, Métricas Calculadas, Dashboard.

- Para actualizarlo cada mes: añade una fila en "Datos Brutos" — el resto se recalcula solo.
- [Si hay histórico] Lo más destacado este período: [2-3 cambios relevantes en las métricas]

Para Google Sheets: Archivo → Importar → Subir, sube este .xlsx (conserva fórmulas y gráficas).
```

## Frameworks & Best Practices

- **Separa siempre "datos crudos" de "métricas calculadas"** — si mezclas fórmulas con celdas de entrada de datos en la misma pestaña, el founder acaba sobrescribiendo una fórmula por error al actualizar un dato. `Datos Brutos` debe ser la única pestaña editable a mano.
- **Menos métricas pero bien elegidas** — un dashboard con 20 KPIs no se mira nunca; prioriza 5-8 métricas que realmente muevan decisiones (MRR, growth %, burn, runway, CAC/LTV, churn) sobre una lista exhaustiva.
- **Las gráficas deben poder leerse en 5 segundos** — usa gráficas de línea simple para tendencias temporales, evita gráficas de tarta o combinadas que compliquen la lectura rápida.
- **Related Skills:** `@CFO/skills/monthly-close.md` encadena `cash-flow-forecast` → `kpi-dashboard` → `board-financial-pack`, reutilizando los mismos datos del mes.

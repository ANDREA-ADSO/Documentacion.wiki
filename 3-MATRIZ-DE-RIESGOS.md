#  MATRIZ DE RIESGO - PROYECTO DE IMPLEMENTACIÓN

**Empresa:** Megalavado SAS  
**Fecha:** 24 de octubre 2025  
**Elaborado por:** Andrea Osorio  



## Propósito del Documento

Documentar los riesgos potenciales identificados en la implementación del proyecto y establecer las estrategias de mitigación que Megalavado SAS aplicará para garantizar el éxito del mismo.


## Leyenda de Calificación

### PROBABILIDAD (P)

| Nivel | Descripción | Valor | Frecuencia esperada |
|-------|-------------|--------|----------------------|
| Baja  | Muy improbable que ocurra | 1 | < 25% |
| Media | Podría ocurrir ocasionalmente | 2 | 26% - 60% |
| Alta  | Muy probable que ocurra | 3 | > 60% |

### IMPACTO (I)

| Nivel | Descripción | Valor | Impacto en Proyecto |
|-------|-------------|--------|----------------------|
| Bajo  | Impacto menor, manejable con recursos normales | 1 | Aumento de costo < 5%, desviación < 1 semana |
| Medio | Impacto significativo, requiere atención de gerencia | 2 | Aumento de costo 5–15%, desviación 1–3 semanas |
| Alto  | Impacto crítico, puede comprometer el éxito | 3 | Aumento de costo > 15%, desviación > 3 semanas |

### NIVEL DE RIESGO (NR = P × I)

| Resultado | Nivel de Riesgo | Color | Acción Requerida |
|-----------|------------------|--------|-------------------|
| 1–3       | Bajo             | 🟢 Verde | Monitoreo rutinario |
| 4–6       | Medio            | 🟡 Amarillo | Plan de mitigación |
| 7–9       | Alto             | 🔴 Rojo | Atención inmediata |


##  Matriz de Riesgos Detallada

| ID   | Riesgo Identificado | Causa/Fuente Potencial | P | I | NR | Estrategia | Plan de Mitigación | Responsable | Estado |
|------|----------------------|-------------------------|---|---|----|------------|---------------------|-------------|--------|
| R01 | Retraso en migración de datos | Limpieza deficiente o incompatibilidad de formatos | 3 | 3 | 9 🔴 | Mitigar | Simulaciones, scripts de limpieza, validación semanal | Líder de IT | Abierto |
| R02 | Resistencia al cambio del personal clave | Miedo al cambio, pérdida de control | 3 | 2 | 6 🟡 | Mitigar | Súper usuarios, incentivos, comunicación | RR.HH./GP | Abierto |
| R03 | Falla en integración con ERP financiero | Cambios no documentados en API | 2 | 3 | 6 🟡 | Mitigar | Pruebas de carga, módulo offline, revisión técnica | Desarrollador Líder | Abierto |
| R04 | Falta de disponibilidad para capacitación | Alta carga operativa | 3 | 1 | 3 🟢 | Aceptar | Capacitaciones fuera de pico, grabaciones | Coordinador Capacitación | Abierto |
| R05 | Fallo del proveedor en entregas | Sobrecarga o problemas internos | 1 | 3 | 3 🟢 | Transferir | Cláusulas contractuales, proveedor alterno | Gerente de Proyecto | Abierto |
| R06 | Hardware insuficiente | Subestimación técnica inicial | 2 | 2 | 4 🟡 | Mitigar | Auditoría, dimensionamiento, escalamiento | IT Infraestructura | Abierto |
| R07 | Pérdida de datos de clientes | Error en migración o corrupción | 2 | 3 | 6 🟡 | Mitigar | Backup, migración por lotes, rollback | Líder de IT | Abierto |
| R08 | Incumplimiento normativo | Desconocimiento de normas sanitarias | 2 | 3 | 6 🟡 | Mitigar | Auditoría, capacitación, certificación | Consultor Legal | Abierto |
| R09 | Aumento no presupuestado | Cambios de alcance o imprevistos | 2 | 3 | 6 🟡 | Mitigar | Control de cambios, contingencia 15% | Gerente Financiero | Abierto |
| R10 | Falta de aprobación de hitos | Agenda conflictiva | 2 | 2 | 4 🟡 | Mitigar | Reuniones fijas, reportes, aprobador suplente | Director Comercial | Abierto |


## Resumen Ejecutivo de Riesgos

| Nivel de Riesgo | Cantidad | Porcentaje | Acción |
|------------------|----------|------------|--------|
| 🔴 Alto          | 1        | 10%        | Revisión semanal |
| 🟡 Medio         | 6        | 60%        | Revisión quincenal |
| 🟢 Bajo          | 3        | 30%        | Revisión mensual |



## Registro de Incidencias / Planes de Contingencia

| ID   | Incidencia Materializada (Fecha) | Plan de Contingencia | Costo/Impacto Real | Fecha de Resolución | Estado |
|------|----------------------------------|------------------------|---------------------|----------------------|--------|
| R01 | 15/09/2025: 10% de registros inconsistentes | Limpieza de datos, scripts, validación 48h | $2,400 / 1 semana de retraso | 22/09/2025 | Cerrado |
| R03 | 01/09/2025: 2% de transacciones perdidas en prueba de estrés | Reintentos automáticos, aumento de capacidad | $1,500 / 3 días de retraso | 22/09/2025 | Cerrado |
| R02 | 01/10/2025: Resistencia de 3 supervisores | Coaching, embajadores, incentivos | $800 / 5 días de retraso | 10/10/2025 | En Progreso |
| R06 | 10/09/2025: Cuellos de botella en servidor | Upgrade temporal, optimización de BD | $2,000 / 1 semana de retraso | 22/10/2025 | En Progreso |
| R08 | 30/09/2025: Cambio normativo no comunicado | Ajustes, capacitación express, actualización técnica | $1,200 / 2 días de retraso | 10/10/2025 | En Progreso |
| R10 | 05/09/2025: Gerente ausente para aprobación | Aprobador suplente, reunión virtual | $0 / 2 días de retraso | 10/10/2025 | Cerrado |
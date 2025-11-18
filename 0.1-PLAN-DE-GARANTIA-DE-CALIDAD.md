 **Sistema de Agendamiento Web y Móvil – Megalavado SAS**

## 1. Proyecto

- **Nombre:** Sistema de Agendamiento Web y Móvil – Megalavado SAS  
- **Versión:** 1.0  
- **Fecha:** 18 de noviembre 2025  
- **Responsable QA:** Andrea Osorio  y Yeison Goonzalez

**Stakeholders:**
- Gerente General Megalavado SAS  
- Coordinador de Operaciones  
- Equipo de Lavado  
- Clientes finales  

## 2.Objetivos de Calidad

- **Objetivo 1:** Garantizar que el 100% de los flujos de agendamiento web (TC-001 a TC-032) y móvil (TC-M001 a TC-M016) funcionen correctamente.  
- **Objetivo 2:** Asegurar una tasa de conversión del 75% en completitud de reservas online.  
- **Objetivo 3:** Mantener una disponibilidad del sistema del 99.5% para agendamiento 24/7.  

## 3. Estándares y Referencias

- **ISO 25010:** Evaluación de características de calidad del software  
- **WCAG 2.1:** Accesibilidad web y móvil  
- **OWASP Top 10:** Seguridad de aplicaciones web  
- **CMMI Nivel 2:** Procesos de desarrollo repetibles  

## 4. Métricas de Calidad

| Métrica                         | Objetivo   | Frecuencia | Responsable     | Herramienta         |
|---------------------------------|------------|------------|------------------|----------------------|
| Tasa de defectos en agendamiento | < 1%       | Semanal    | QA Lead          | Trello               |
| Code coverage módulos críticos  | > 80%      | Por release| Dev Lead         | Jest, SonarQube      |
| Tiempo de respuesta móvil       | < 3 seg    | Continuo   | DevOps           | New Relic            |
| Tasa de éxito en reservas       | > 98%      | Diaria     | Product Owner    | Google Analytics     |
| Tasa de abandono de carrito     | < 25%      | Semanal    | Product Owner    | Hotjar               |
| Satisfacción cliente (CSAT)     | > 4.5 / 5  | Mensual    | QA Manager       | Encuestas            |

##  5. Procesos de Verificación  
**Sistema de Agendamiento Web y Móvil – Megalavado SAS**

### 5.1 Revisiones de Código

- **Frecuencia:** Por cada Pull Request / Semanalmente  
- **Herramienta:** GitHub / GitLab  

**Checklist de Revisión:**
- Código sigue estándares de Megalavado SAS  
- Pruebas unitarias para funciones de agendamiento  
- Validaciones de horarios y disponibilidad implementadas  
- Compatibilidad móvil verificada  
- Protección contra doble agendamiento  

### 5.2 Testing

### Unit Testing

- **Coverage esperado:** > 80% en módulos críticos de agendamiento  
- **Módulos críticos:**
  - Lógica de reservas y horarios (TC-027 a TC-032)  
  - Validación de registro (TC-010 a TC-021)  
  - Procesos de autenticación (TC-007, TC-022)  

### Integration Testing

- **Enfoque:** Pruebas de flujos completos entre componentes  
- **Integraciones críticas:**
  - Frontend ↔ Backend de agendamiento  
  - Sistema ↔ Base de datos de citas  
  - APIs de notificaciones (SMS/Email)  
  - Módulo móvil ↔ Servicios web  

### System Testing

**Criterios:**
- Flujo completo de agendamiento funcional (TC-001 a TC-032)  
- Performance bajo carga (100 usuarios simultáneos)  
- Seguridad de datos validada  
- Compatibilidad multi-dispositivo (TC-M001 a TC-M004)  

### Acceptance Testing

**Proceso:**
- Pruebas con clientes reales de Megalavado SAS  
- Validación con equipo de lavado  
- Aprobación final del Gerente de Operaciones  

**Criterios:**
- 100% de casos de uso críticos aprobados  


## 6. Roles y Responsabilidades

| Rol              | Responsabilidades                                                  | Persona Asignada     |
|------------------|---------------------------------------------------------------------|----------------------|
| QA Manager       | Definir estrategia QA, reportar métricas, gestión de riesgos        | Andrea, Yesion       |
| QA Engineer      | Ejecutar pruebas TC-001 a TC-M016, reportar defectos, crear casos   | Andrea, Yesion       |
| Dev Lead         | Garantizar calidad de código, revisiones, métricas técnicas         | Andrea, Yesion       |
| Product Owner    | Validar criterios de aceptación, pruebas de usabilidad              | Andrea, Yesion       |
| DevOps           | Monitoreo, performance, disponibilidad                              | Andrea, Yesion       |

## 7. Cronograma de Actividades

| Actividad                      | Fecha Inicio | Fecha Fin    | Estado     | Casos de Prueba         |
|-------------------------------|--------------|--------------|------------|--------------------------|
| Definición métricas           | 01-10-2025   | 01-11-2025   | Completo   | N/A                      |
| Pruebas registro y autenticación | 01-10-2025   | 01-11-2025   | Completo   | TC-007 a TC-021          |
| Pruebas agendamiento web      | 01-10-2025   | 01-11-2025   | Completo   | TC-027 a TC-032          |
| Pruebas móvil básicas         | 01-10-2025   | Pendiente    | Pendiente  | TC-M001 a TC-M004        |
| Pruebas agendamiento móvil    | 01-10-2025   | Pendiente    | Pendiente  | TC-M010 a TC-M016        |
| Pruebas integración           | 01-10-2025   | Pendiente    | Pendiente  | TC-044 a TC-047          |
| Pruebas usabilidad clientes   | 01-01-2025   | Pendiente    | Pendiente  | Todos los casos          |
| Pruebas regresión final       | 01-10-2025   | Pendiente    | Pendiente  | Suite completa           |

---

## 8. Gestión de Riesgos

| Riesgo                                | Probabilidad | Impacto | Mitigación                                                                 | Responsable     |
|--------------------------------------|--------------|---------|----------------------------------------------------------------------------|-----------------|
| Caída sistema durante horario pico   | Media        | Alto    | Auto-scaling, monitoreo 24/7, modo offline temporal                        | DevOps          |
| Error en asignación de horarios      | Alta         | Alto    | Validación doble, notificaciones de confirmación, panel de control        | Dev Lead        |
| Vulnerabilidades en seguridad de datos | Media        | Crítico | Scans automáticos, encriptación de datos, pentesting regular              | Security Lead   |
| Incompatibilidad con dispositivos móviles | Alta         | Medio   | Testing multi-dispositivo, progressive enhancement                         | QA Engineer      |
| Pérdida de datos de reservas         | Baja         | Crítico | Backup automático, replicación en tiempo real                             | DevOps          |
| Doble agendamiento en mismo horario  | Media        | Alto    | Locks en base de datos, validación en tiempo real                         | Dev Lead        |

---

### Plan de Contingencia

- Monitoreo continuo con alertas automáticas  
- Modo offline para tomar reservas telefónicas  
- Backup manual del sistema de citas  
- Comunicación proactiva con clientes afectados  
- Rollback automático en despliegues problemáticos  

---

### Indicadores de Alerta Temprana

- Tiempo de respuesta > 3 segundos  
- Tasa de error en reservas > 1%  
- Disponibilidad del sistema < 50%  
- Coverage de tests < 60%

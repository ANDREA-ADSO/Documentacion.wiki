**MEGALAVADO SAS**


## 1. Objetivos de Calidad

- Garantizar que el **100% del flujo de agendamiento web y móvil** funcione sin errores.
- Asegurar una **tasa de conversión del 75%** en completitud de reservas online.
- Mantener una **disponibilidad del sistema del 99.5%** para agendamiento 24/7.
- Garantizar que el **95% de los clientes puedan agendar en menos de 4 minutos**.
- Asegurar **compatibilidad con los principales navegadores y dispositivos móviles**.

## 2.Métricas a Medir

### 2.1. Métricas de Calidad Funcional

| Métrica                         | Objetivo | Frecuencia | Responsable        |
|--------------------------------|----------|------------|--------------------|
| Tasa de defectos en agendamiento | < 1%     | Semanal    | Líder de Calidad   |
| Coverage de testing módulos críticos | > 80%    | Por release | Líder de Desarrollo |
| Tasa de éxito en reservas      | > 98%    | Diaria     | Product Owner      |


### 2.2. Métricas de Rendimiento

| Métrica                      | Objetivo  | Frecuencia | Responsable |
|-----------------------------|-----------|------------|-------------|
| Tiempo de respuesta móvil   | < 3 seg   | Continuo   | DevOps      |
| Tasa de disponibilidad sistema | > 99.5% | Mensual    | DevOps      |
| Tasa de abandono de carrito | < 25%     | Semanal    | Product Owner |


### 2.3. Métricas de Usabilidad

| Métrica                     | Objetivo | Frecuencia | Responsable      |
|----------------------------|----------|------------|------------------|
| Tiempo promedio agendamiento | < 4 min | Mensual    | UX Designer      |
| Satisfacción cliente (CSAT) | > 4.5/5 | Mensual    | Líder de Calidad |

## 3. Procesos de Verificación

Los procesos de verificación de calidad incluyen:

- Validación de flujos críticos mediante pruebas funcionales automatizadas y manuales.
- Revisión de métricas clave en dashboards semanales.
- Auditorías de usabilidad y experiencia de usuario.
- Simulación de escenarios de carga y estrés.
- Revisión de tickets e incidencias por categoría y severidad.
- Retroalimentación continua de usuarios y técnicos.

## Diagrama de Flujo – Proceso de Calidad Megalavado SAS
<img width="633" height="864" alt="Diagrama" src="https://github.com/user-attachments/assets/6be3cdf1-7951-4d37-8961-68e450e85eef" />

### Documentación de Calidad – Sistema de Agendamiento Web y Móvil  
**MEGALAVADO SAS**

### 3.1  Revisiones de Código

- **Frecuencia:** Por cada Pull Request / Semanalmente  
- **Herramientas:** GitHub/GitLab, SonarQube  

**Checklist de Revisión:**
- Código sigue estándares de Megalavado SAS  
- Pruebas unitarias para funciones de agendamiento  
- Validaciones de horarios y disponibilidad  
- Compatibilidad móvil verificada  
- Protección contra doble agendamiento  

**Criterios de Aprobación:**
- 0 errores en lógica de reservas  
- Coverage > 75% para módulos de agendamiento  
- Aprobación de 2 desarrolladores  

### 3.2  Testing Automatizado

### 3.2.1 Pruebas Funcionales – Agendamiento

**Flujos Críticos a Validar:**
- Selección de tipo de vehículo (Sedan, SUV, Camioneta)  
- Selección de servicio (Básico, Premium, Golden)  
- Calendario y horarios disponibles  
- Proceso de confirmación y notificación  

**Casos de Prueba Específicos:**
- TC-001: Acceso a URL del sistema  
- TC-027: Selección tipo servicio y ubicación  
- TC-M010: Inicio sesión para agendamiento móvil  
- TC-M014: Confirmación final de reserva  

### 3.2.2 Pruebas de Integración

**Integraciones Críticas:**
- Frontend ↔ Backend de agendamiento  
- Sistema ↔ Base de datos de citas  
- APIs de notificaciones (SMS/Email)  
- Integración con calendario  

**Herramientas:** Postman, Cypress, Appium  
**Criterio de Aceptación:** 100% de integraciones funcionando  

### 3.2.3 Pruebas de Regresión

**Focus en:**
- Flujo completo de agendamiento  
- Validación de horarios no superpuestos  
- Sistema de notificaciones  
- Experiencia móvil responsive  

**Frecuencia:** Antes de cada despliegue a producción  
**Criterio de Aceptación:** 0 regresiones en funcionalidades existentes  


### 3.3  Pruebas con Usuarios

### 3.3.1 Pruebas con Clientes Reales

**Participantes:** Clientes frecuentes de Megalavado SAS  
**Escenarios a Validar:**
- Agendamiento rápido desde móvil  
- Selección intuitiva de servicios  
- Proceso de registro simplificado  
- Confirmación clara de cita  

**Métricas de Usabilidad:**
- Tiempo de agendamiento < 4 minutos  
- Tasa de éxito en primer intento > 90%  
- Satisfacción > 4.5/5 estrellas  

### 3.3.2 Pruebas Multi-dispositivo

**Dispositivos a Validar:**
- Android Samsung A32  
- iPhone 12  
- Tablets iOS y Android  

**Navegadores:** Chrome, Safari, Firefox  


## 4. Criterios de Aceptación por Fase

### 4.1 Para Progresar a Integración
- 95% de pruebas funcionales exitosas  
- 0 defectos críticos en flujo de agendamiento  
- Validación de horarios y disponibilidad funcionando  

### 4.2 Para Progresar a Regresión
- 100% de integraciones móvil/web validadas  
- Notificaciones SMS/Email operativas  
- Base de datos de citas sincronizada  
- Performance móvil dentro de parámetros  

### 4.3 Para Despliegue a Producción
- Suite completa de regresión ejecutada  
- 0 regresiones en agendamiento existente  
- Pruebas de usabilidad con clientes aprobadas  
- Validación de seguridad completada  
- Aprobación del Gerente de Operaciones  



## 5. Roles y Responsabilidades

| Rol                | Responsabilidades                        | Asignado           |
|--------------------|------------------------------------------|--------------------|
| Líder de Calidad   | Estrategia QA, métricas, reportes        | Yeison, Andrea     |
| Desarrolladores    | Pruebas unitarias, revisiones de código  | Equipo desarrollo  |
| QA Engineer        | Ejecutar pruebas, reportar defectos      | Yeison, Andrea     |
| Product Owner      | Validar criterios de aceptación           | Yeison, Andrea     |
| Gerente Operaciones| Aprobación final para producción         | Yeison, Andrea     |



## 6. Plan de Ejecución

### 6.1 Sprint 1: Funcionalidades Core (Semanas 1–2)
- Pruebas de registro y autenticación  
- Validación del flujo de agendamiento web  
- Pruebas móviles básicas  

### 6.2 Sprint 2: Integraciones (Semana 3)
- Pruebas de integración de notificaciones  
- Validación de base de datos de citas  
- Pruebas multi-dispositivo  

### 6.3 Sprint 3: Regresión y Validación (Semana 4)
- Suite completa de regresión  
- Pruebas de usabilidad con clientes reales  
- Reporte final de calidad  



## 7. Gestión de Defectos

**Clasificación por Severidad:**
- Crítico: Agendamiento no funciona, pérdida de citas  
- Alto: Error en cálculo de horarios, notificaciones fallidas  
- Medio: Issues de UI/UX que no bloquean agendamiento  
- Bajo: Mejoras cosméticas  

**SLA para Resolución:**
- Crítico: 24 horas  
- Alto: 48 horas  
- Medio: 1 sprint  
- Bajo: 2 sprints  



## 8. Herramientas Específicas Megalavado

| Área               | Herramientas                            |
|--------------------|------------------------------------------|
| Gestión de Pruebas | Trello                                   |
| Automatización Web | Selenium, Cypress                        |
| Testing Móvil      | Appium, BrowserStack                     |
| Monitoreo          | Google Analytics, Hotjar                 |

---

## 9.Métricas de Éxito para Megalavado

- Conversión de agendamientos: > 75%  
- Tasa de error en reservas: < 0.5%  
- Satisfacción del cliente: > 4.5 / 5  
- Reducción de tiempo en agendamiento telefónico: 50%
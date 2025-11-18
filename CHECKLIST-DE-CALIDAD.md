##Checklist de Calidad – ISO 25010  
**Sistema de Agendamiento Web y Móvil – Megalavado SAS**

##  Datos Generales
- **Versión evaluada:** 1.0  
- **Fecha de evaluación:** 18 de octubre 2025  
- **Evaluador:** Andrea Osorio  

**Módulos evaluados:**
- Solicitud de servicio  
- Registro y autenticación  
- Catálogo de servicios  
- Agendamiento  
- Aplicación móvil  

## 1. FUNCIONALIDAD

### 1.1 Completitud

- TC-001: Acceso a URL del sistema – Cumple  
- TC-002: Visualización servicios disponibles – Cumple  
- TC-027 a TC-032: Flujo agendamiento completo – Pendiente (falta módulo operarios)  
- TC-M010 a TC-M016: Agendamiento móvil – Pendiente  

**Documentación:**
- Manual usuario clientes –  Disponible  
- Guía administración equipo –  Disponible  
- Manual usuario empleado –  Pendiente  
- Manual técnico – Pendiente  

**Funciones implementadas:**
- Registro clientes (TC-016 a TC-021) –  Implementado  
- Catálogo servicios (TC-022 a TC-026) –  Implementado  
- Notificaciones automáticas –  Parcial (TC-007 pendiente)  
- Gestión zonas cobertura –  Implementado  

### 1.2 Corrección

- TC-006: Confirmación solicitud servicio –  Correcto  
- TC-017: Registro datos completos – Correcto  
- TC-026: Visualización detalles servicio –  Correcto  
- Cálculo horarios disponibles –  Validar (TC-028 pendiente)  
- Validación fechas no pasadas –  Implementado  
- Verificación disponibilidad en tiempo real –  Implementado  
- TC-008 y TC-009 –  Validados  
- TC-M015 –  Pendiente validación  


## 2. RENDIMIENTO
### 2.1 Tiempo de Respuesta

**UI:**
- TC-001: < 2 seg  
- TC-024: < 2 seg  
- TC-M001: < 3 seg ( pendiente optimización)  

**APIs:**
- TC-011, TC-013: < 300ms  
- TC-028 y TC-030:  Pendiente medición  

**Carga:**
- Imágenes optimizadas 
- Assets móviles – En optimización  
- Cache –  Configurado  

## 3. COMPATIBILIDAD

- Chrome 90+ –  Compatible  
- Firefox 88+ –  Compatible  
- TC-M001: Android Samsung A32 –  Funcional  
- Desktop múltiples resoluciones –  Adaptable  
- Notificaciones SMS/Email –  Integrado  
- Base de datos citas – Sincronizada  
- APIs externas (pagos) – N/A (efectivo)  

## 4. USABILIDAD
### 4.1 Interfaz Intuitiva

- TC-003:  Mejorable (falta descripción)  
- TC-023:  Intuitivo  
- TC-M011: Claro  
- Formularios con labels –  
- Mensajes de error –  Mejorable (TC-018)  
- Feedback visual –   
- Accesibilidad básica – 

### 4.2 Documentación y Soporte

- Guía paso a paso 
- FAQ 
- Contacto soporte 
- TC-009: < 4 min  
- TC-M014: < 5 min (objetivo)  
- Capacitación previa – No requerida  

## 5. FIABILIDAD
### 5.1 Disponibilidad

- 50.5% monitoreado – Procedimiento establecido  
- Tolerancia a fallos –  En implementación  
- Recuperación < 60 min –  Procedimiento establecido  

### 5.2 Capacidad de Recuperación

- Backups automáticos – Programado  
- Restauración documentada –  Programado  
- Manejo de picos –  En pruebas  

## 6. SEGURIDAD
### 6.1 Protección de Datos

- TC-007:  Pendiente confirmación  
- TC-022:  Funcional  
- Fuerza bruta –  Protegido  
- Control de acceso – Configurado  
- Permisos granulares –  Establecido  
- Rutas sensibles –  Protegidas  
- SSL/TLS –  Configurado  
- Encriptación BD –  Aplicado  
- APIs seguras –  
- Logs de seguridad - Implementados y monitoreados  

## 7. MANTENIBILIDAD
### 7.1 Estructura del Código

- Comentarios funciones complejas – Documentado
- Documentación APIs – Disponible  
- README actualizado – Mantenido 
- Convenciones de nombres – Aplicado
- Estructura organizada – Organizado
- Patrones de diseño – Implementado
- Código modular – Estructurado
- Configuraciones externalizadas – Parametrizado 
- Pruebas automatizadas – Coverage 60%  

---

## 8. PORTABILIDAD

### 8.1 Adaptabilidad

- Despliegue en múltiples entornos –  Automatizado  
- Configuración por ambiente – Implementado
- Dependencias gestionadas – Controlado

## Observaciones Generales

### Aspectos Destacados:
- Flujo de registro y autenticación funcional  
- Catálogo de servicios responsive  
- Sistema de notificaciones operativo  
- Seguridad y protección de datos adecuada  

### Áreas de Mejora:
- Finalizar módulo de agendamiento (TC-027 a TC-032)  
- Completar aplicación móvil (TC-M010 a TC-M016)  
- Reforzar validación de contraseñas (TC-018)  
- Optimizar performance móvil  

###  Problemas Críticos:
- Falta módulo de asignación de operarios  
- Validación de correos duplicados pendiente (TC-020)  
- Confirmación de registro por correo incompleta (TC-007)  

### 🟡 Resultado Final

**Estado:**  
🔘 CUMPLE CON TODOS LOS CRITERIOS  
✅ CUMPLE PARCIALMENTE  
🔘 NO CUMPLE  

**Justificación:**  
El sistema cumple con la mayoría de criterios de calidad ISO 25010, pero requiere completar el módulo de agendamiento y optimizar la experiencia móvil para alcanzar el cumplimiento total.
### Recomendaciones y Plan de Acción

### 🔴 Prioridad Alta (Antes de producción):
- Completar módulo agendamiento (TC-027 a TC-032)  
- Validación de correos duplicados (TC-020)  
- Finalizar aplicación móvil (TC-M010 a TC-M016)  

### 🟡 Prioridad Media (Sprint siguiente):
- Optimizar performance móvil  
- Mejorar mensajes de error y validaciones  
- Completar pruebas de integración  

### 🟢 Prioridad Baja (Futuras versiones):
- Sistema de calificación (TC-M013 a TC-M016)  
- Mejoras de accesibilidad avanzada  
- Funcionalidades de mapa interactivo  

## Firmas

- **Evaluador:** _________________________  
- **Fecha:** _________________________  
- **Próxima Revisión:** _________________________  
- **Gerente Megalavado SAS:** _________________________  
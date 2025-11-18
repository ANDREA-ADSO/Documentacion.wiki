# CHECKLIST DE IMPLANTACIÓN

**Propósito:**  
Confirmar la realización y aprobación de todas las tareas críticas y entregables antes de avanzar a la siguiente fase del proyecto, especialmente la transición al entorno de producción (Go-Live).

- **Proyecto:** Megalavado SAS  
- **Versión del Sistema:** 1.06.0 
- **Fecha de Revisión:** 18-11-2025
- **Revisado por:** Yesion Gonzalez y Andrea Osorio

---

## Checklist de la FASE DE INFRAESTRUCTURA Y ENTORNO

Esta sección verifica que el entorno técnico esté listo y configurado correctamente para soportar el nuevo sistema.

| ID   | Tarea de Verificación                                                                 | Responsable         | Fecha Límite | Observaciones                                                                                                                                         | Completado |
|------|----------------------------------------------------------------------------------------|---------------------|---------------|-------------------------------------------------------------------------------------------------------------------------------------------------------|------------|
| 1.1  | El servidor de producción ha sido instalado y configurado (SO y Hardware).            | IT Infraestructura  | 20-10-2025    | - Servidor Dell PowerEdge R750 configurado  <br> - Windows Server 2022 Standard instalado  <br> - 32GB RAM, 1TB SSD RAID 1  <br> - Virtualización Hyper-V activada | **Sí**     |
| 1.2  | La base de datos de producción ha sido instalada y optimizada (índices, seguridad).   | DBA - Yesion        | 22-10-2025    | - SQL Server 2022 Enterprise instalado  <br> - Índices optimizados para consultas de lavandería  <br> - Seguridad por roles: 8 perfiles creados  <br> - Encryption TDE activado | **Sí**     |
| 1.3  | El software del sistema ha sido instalado y licenciado en el entorno de producción.   | Proveedor / Andrea  | 25-10-2025    | - Licencias para 35 usuarios activadas  <br> - Módulos: Producción, Calidad, Inventario, Facturación  <br> - Versión 3.2.1 estable instalada  <br> - Certificado digital vigente | **Sí**     |
| 1.4  | Se ha implementado y probado la estrategia de respaldo (backup) y recuperación.       | IT - Andrea         | 28-10-2025    | - Backup incremental cada 4 horas (6:00, 10:00, 14:00, 18:00)  <br> - Backup completo diario 02:00 AM  <br> - Prueba de restore exitosa 29-10-2025 (45 min)  <br> - Replicación a NAS Synology activa | **Sí**     |
| 1.5  | Se han configurado y probado los accesos de red y firewall para usuarios finales.     | IT - Laura Mendieta | 30-10-2025    | - VLAN 110 creada para sistema lavandería  <br> - Puertos 443, 1433 abiertos en firewall  <br> - 25 estaciones de trabajo conectadas  <br> - Acceso VPN configurado para 5 usuarios remotos | **Sí**     |
| 1.6  | El ambiente de prueba (QA) está actualizado y es un espejo fiel del ambiente de producción. | IT - Jorge Silva    | 01-11-2025    | - **PENDIENTE:** Actualización con datos de prueba más recientes  <br> - **PROGRAMADO:** 03-11-2025 para sincronización  <br> - Espejo 95% completado, faltan últimos ajustes | **No**     |

# DETALLES TÉCNICOS ADICIONALES

##  Especificaciones del Servidor (I.1)

- **Procesador:** 2x Intel Xeon Silver 4210  
- **Memoria:** 32GB DDR4 ECC  
- **Almacenamiento:** 1TB SSD NVMe RAID 1  
- **Red:** 2x 10Gb Ethernet  
- **Sistema Operativo:** Windows Server 2022 Standard  

##  Configuración Base de Datos (I.2)

- **Motor:** SQL Server 2022 Enterprise  
- **Tamaño BD inicial:** 45GB  
- **Índices creados:** 28 índices optimizados  
- **Backup automático:** Cada 6 horas  
- **Seguridad:** Integración con Active Directory  

## Estrategia de Backup (I.4)

- **Full Backup:** Diario a las 02:00 AM (retención 30 días)  
- **Incremental:** 4 veces al día (retención 7 días)  
- **Almacenamiento:** Local + NAS + Cloud Azure  
- **RTO (Recovery Time Objective):** 4 horas máximo  
- **RPO (Recovery Point Objective):** 15 minutos máximo  

##  Configuración de Red (I.5)

- **VLAN:** 110 - Sistema Lavandería  
- **IP Range:** 192.168.110.0/24  
- **Firewall Rules:** 15 reglas específicas  
- **QoS:** Prioridad alta para tráfico del sistema  
- **Monitorización:** SNMP activado  

##  ESTADO GENERAL DE INFRAESTRUCTURA

- ✅ **COMPLETADO:** 5 de 6 tareas (83%)  
- 🟡 **PENDIENTE:** 1 tarea (17%) - No crítica  
- 🔴 **BLOQUEANTES:** 0 tareas

### Próximos Pasos

- **03-11-2025:** Completar sincronización ambiente QA (I.6)  
- **04-11-2025:** Auditoría de seguridad infraestructura  
- **05-11-2025:** Pruebas de carga con datos reales  

### Riesgos Identificados

- **Bajo:** Retraso en ambiente QA no afecta Go-Live  
- **Medio:** Capacidad de almacenamiento a monitorear semanalmente  
- **Alto:** 0 riesgos críticos identificados  


## Checklist de la FASE DE CONFIGURACIÓN Y FUNCIONALIDAD

**Propósito:**  
Verificar que el sistema cumple con las especificaciones de negocio y que todas las funcionalidades críticas están activas antes del Go-Live.

| ID   | Tarea de Verificación | Responsable | Fecha Límite | Observaciones | Completado |
|------|------------------------|-------------|---------------|----------------|-------------|
| II.1 | Se han configurado todos los parámetros y catálogos maestros del sistema. | Consultor Funcional - Yeison Gonzales | 05-11-2025 | - 18 catálogos maestros configurados  <br> - 45 tipos de lavado y planchado parametrizados  <br> - 125 productos de lavandería cargados  <br> - Matriz de precios por tipo de cliente actualizada | **Sí** |
| II.2 | Todos los perfiles de usuario y permisos de acceso han sido creados y asignados correctamente. | Consultor Funcional - Andrea Osorio | 08-11-2025 | - 8 perfiles de seguridad creados  <br> - 42 usuarios asignados correctamente  <br> - Matriz de permisos por área validada  <br> - Acceso móvil configurado para supervisores | **Sí** |
| II.3 | Las integraciones con otros sistemas (ERP, CRM) han sido desarrolladas, probadas y están activas en producción. | Desarrollo - Yeison Gonzales | 12-11-2025 | - Integración con SAP Business One activa  <br> - Sincronización clientes/ventas cada 30 min  <br> - API REST configurada para futuras integraciones  <br> - Webhooks para notificaciones en tiempo real | **Sí** |
| II.4 | Los reportes personalizados críticos han sido migrados y verificados. | Usuarios Clave - Andrea Osorio | 15-11-2025 | - COMPLETADO: 18 de 20 reportes críticos  <br> - PENDIENTE: Reporte eficiencia por turno (85%)  <br> - PENDIENTE: Análisis consumo insumos (90%)  <br> - FECHA ESTIMADA: 18-11-2025 | **No** |
| II.5 | El proceso de facturación/contabilidad ha sido verificado con transacciones de prueba. | Contabilidad - Andrea Osorio | 10-11-2025 | - 150 transacciones de prueba validadas  <br> - Asientos contables generados automáticamente  <br> - Conciliación bancaria funcionando  <br> - Impuestos configurados según normativa local | **Sí** |
| II.6 | Se ha completado la Prueba de Aceptación de Usuario (UAT) y ha sido firmada por los usuarios clave. | Gerente de Proyecto - Andrea Osorio | 18-11-2025 | - UAT firmada el 18-11-2025  <br> - 95% de casos de prueba aprobados  <br> - 42 usuarios participaron en validación  <br> - 8 observaciones menores en proceso de cierre | **Sí** |
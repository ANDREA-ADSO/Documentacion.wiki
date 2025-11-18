# Inventario de Condiciones del Software

**Propósito:**  
Evaluar y documentar el estado actual del software, la infraestructura y los procesos asociados antes de iniciar un proyecto de implantación o migración de un nuevo sistema.

- **Fecha de Elaboración:** 23/Octubre/2024  
- **Elaborado por:** Equipo de Desarrollo Megalavado SAS  
- **Sistema Evaluado:** Sistema Actual de Agendamiento (Proceso Manual)  
- **Versión Actual:** No aplica (proceso manual)

---

## 1️⃣ Información General del Software Actual

Esta sección documenta los detalles fundamentales del sistema existente.

| **Campo**                         | **Descripción / Respuesta**                                                                 |
|----------------------------------|---------------------------------------------------------------------------------------------|
| Nombre del Proveedor/Desarrollador | Desarrollo Interno Megalavado SAS                                                          |
| Tecnología Principal             | Frontend: HTML5, CSS3, JavaScript, Bootstrap 5  <br> Backend: Node.js, Express.js          |
| Base de Datos                    | MySQL Workbench                                                                            |
| Autenticación                    | JWT (JSON Web Tokens)                                                                      |
| Licencia                         | Propietaria - Ilimitado usuarios                                                           |
| Fecha de Última Actualización Mayor | 01/Septiembre/2025 (Versión 2.0)                                                         |
| Manuales/Documentación Disponibles | Sí: <br> - Manual de Usuario Administrador <br> - Manual de Usuario Cliente <br> - Guía de Instalación |
| Estado de Documentación          | Completa y Actualizada                                                                     |
| Nivel de Dependencia Operacional | Alto (Sistema core del negocio)                                                            |

---

## 2️⃣ Infraestructura y Entorno Técnico

Esta sección documenta el entorno actual donde se ejecuta el sistema de agendamiento de MEGALAVADO SAS.

---

## Servidor (Sistema Operativo)

| **Componente** | **Detalles Técnicos Actuales** |
|----------------|-------------------------------|
| Sistema Operativo | LINUX 20.04 LTS |
| Web Services | AWS |
| Tipo de Instancia | EC2 |
| CPU | 2 vCPUs |
| RAM | 4 GB |
| Almacenamiento | 50 GB SSD |

**Observaciones / Restricciones:**
- Fin de soporte: **Noviembre 2025**
- Plan de migración: Actualización a **Linux 22.04 LTS** programada para **octubre 2025**
- Disponibilidad estimada: **99.9% uptime**

---

## Base de Datos (SGBD)

| **Componente** | **Detalles Técnicos Actuales** |
|----------------|-------------------------------|
| Motor | MySQL Workbench |
| Tipo de Cluster | M10 (10 GB RAM) |
| Almacenamiento | 100 GB |
| Rendimiento | 1,000 IOPS |
| Características | Replicación automática, sharding habilitado |

**Observaciones / Restricciones:**
- Backup automático: **Cada 6 horas**
- Retención de backups: **30 días**
- Replicación: **3 nodos en diferentes zonas de disponibilidad**
- Seguridad: **Encriptación en reposo y en tránsito**

---

##  Integraciones / Interfaces

| **Componente** | **Detalles Técnicos Actuales** |
|----------------|-------------------------------|
| Comunicación | WhatsApp Business API, Google Maps API, SendGrid API |
| Protocolos | REST API |
| Estado | Todas las integraciones operativas |
| Monitoreo | 24/7 con alertas automáticas |
| Latencia Promedio | < 200 ms |
| Disponibilidad APIs | 99.95% |

---

## Copia de Seguridad (Backup)

| **Componente** | **Detalles Técnicos Actuales** |
|----------------|-------------------------------|
| Estrategia | Híbrida (Cloud + Local) |
| Frecuencia Completa | Diaria (02:00 AM) |
| Frecuencia Incremental | Cada 4 horas |
| Ubicaciones | AWS S3 (cloud principal), disco local externo |
| Tipo | Snapshot + archivos comprimidos |
| Retención Cloud | 30 días |
| Retención Local | 7 días |
| Tiempo de Restauración | Completa: 15–20 min / Parcial: 2–5 min |
| Encriptación | AES-256 |
| Pruebas de Restauración | Mensuales |

---

## Hardware de Usuario Final - Web

| **Requisitos Mínimos** | **Requisitos Recomendados** |
|------------------------|-----------------------------|
| RAM: 4 GB | RAM: 8 GB |
| CPU: Dual-core 1.8GHz+ | CPU: Quad-core 2.5GHz+ |
| SO: Windows 10/11 (64-bit), Linux Ubuntu 18.04+ | SO: Windows 11, Ubuntu 22.04 |
| Navegador: Chrome 90+ | Navegador actualizado |
| Conexión: Básica | Conexión: 25 Mbps |
| Resolución: 1366x768+ | Resolución: Full HD o superior |

**Compatibilidad Móvil:**
- Android 9+ (Chrome Mobile)

**Restricciones Conocidas:**
- No compatible con **Internet Explorer**

---

## Hardware de Usuario Final - Móvil

| **Requisitos Android** | **Detalles** |
|------------------------|--------------|
| Versión | Android 9.0 o superior |
| RAM | 3 GB mínimo |
| Almacenamiento | 100–120 MB libre |
| Permisos | Cámara, GPS, Ubicación, Notificaciones |
| Conectividad | 4G/LTE/WiFi |

**Restricciones Conocidas:**
- No compatible con **Internet Explorer**
- Funcionalidad limitada en conexiones < 5 Mbps
- Sin soporte para versiones Android < 9.0
## 3. Funcionalidades Críticas y Personalizaciones

Esta sección describe los módulos funcionales clave del sistema de agendamiento de MEGALAVADO SAS, incluyendo personalizaciones específicas para la operación del negocio.

---

## Módulo 1: Gestión de Usuarios y Acceso

**Funcionalidades Críticas:**
- Sistema de registro con validación de email
- Login seguro con autenticación JWT
- Cambio de contraseña automatizada
- Perfiles de usuario: Cliente, Técnico, Administrador
- Verificación en dos pasos (2FA) opcional

---

## Módulo 2: Gestión de Agendamiento

**Funcionalidades Críticas:**
- Calendario interactivo en tiempo real
- Bloqueo automático de horarios ocupados
- Sistema de recordatorios automáticos (email, SMS, push)
- Reprogramación simplificada en 1 clic
- Detección automática de conflictos de horario

---

## Módulo 3: Catálogo y Solicitud de Servicios

**Funcionalidades Críticas:**
- Categorización inteligente (Muebles, Cortinas, Vehículos, Alfombras)
- Calculadora de precios dinámica según tipo y tamaño
- Galería de imágenes de referencia por servicio
- Presupuestos automáticos instantáneos
- Historial de servicios anteriores

---

## Módulo 4: Gestión de Operarios/Técnicos

**Funcionalidades Críticas:**
- Asignación automática por proximidad y especialidad
- Gestión de disponibilidad y horarios de técnicos
- Sistema de rating y comentarios por técnico
- Notificaciones push a técnicos asignados
- Optimización de rutas entre citas

---

## Módulo 5: Sistema de Calificaciones

**Funcionalidades Críticas:**
- Solicitud automática de calificación post-servicio
- Sistema de estrellas (1 a 5) con comentarios
- Respuesta a comentarios por parte de administradores
- Reportes de calidad de servicio

---

## Módulo 6: Panel de Administración

**Funcionalidades Críticas:**
- Dashboard con métricas clave del negocio
- Gestión completa de usuarios y permisos
- Reportes de productividad y rendimiento
- Control de inventario de productos de limpieza
- Monitoreo en tiempo real de servicios activos

---

## Módulo 7: Sistema de Pagos

**Funcionalidades Críticas:**
- Integración con Stripe para pagos online
- Facturación electrónica automática
- Historial completo de transacciones
- Conciliación automática con contabilidad

## Personalizaciones y Desarrollos a Medida

Esta sección documenta los desarrollos específicos implementados en el sistema de MEGALAVADO SAS para mejorar la operación, experiencia del usuario y eficiencia técnica.

---

## Personalización 1: Asignación Inteligente de Técnicos

**Descripción:**  
Sistema que asigna automáticamente técnicos basado en:
- Proximidad geográfica
- Especialización en servicios (muebles, cortinas, vehículos)
- Historial de calidad
- Carga laboral actual

**Motivo/Razón de Ser:**
- Optimizar tiempos de desplazamiento entre citas
- Balancear equitativamente la carga de trabajo
- Asignar técnicos con especialidad adecuada
- Reducir costos operativos de logística

**Impacto de la No Migración: ALTO**
- Aumento del 30% en tiempos muertos entre servicios
- Desbalance en carga laboral (80/20 entre técnicos)
- Incremento del 25% en costos de combustible
- Disminución del 15% en servicios completados por día

---

## Personalización 2: Sistema de Cálculo de Precios Dinámicos

**Descripción:**  
Calculadora inteligente que ajusta precios según:
- Tipo de servicio
- Materiales del mueble/vehículo
- Nivel de suciedad
- Requerimientos especiales (manchas difíciles, tapicería delicada)

**Motivo/Razón de Ser:**
- Reflejar costos reales por complejidad
- Evitar subcotización o sobreprecio
- Transparencia en precios para el cliente
- Optimización de márgenes de rentabilidad

**Impacto de la No Migración: ALTO**
- Pérdida del 20% en margen de utilidad
- Insatisfacción por sobreprecios no justificados
- Dificultad para competir en precios
- Incremento del 35% en reclamos por diferencias de precio

---

## Personalización 3: Flujo Automatizado de Calificación Post-Servicio

**Descripción:**  
Sistema que envía solicitud automática de calificación 2 horas después del servicio, con recordatorios cada 24 horas por 3 días. Integrado con notificaciones push y WhatsApp.

**Motivo/Razón de Ser:**
- Medir satisfacción del cliente en tiempo real
- Identificar áreas de mejora
- Construir reputación online con testimonios verificados
- Detectar problemas operativos inmediatamente

**Impacto de la No Migración: MEDIO**
- Reducción de tasa de respuesta del 40% al 5%
- Pérdida de insights para mejora continua
- Dificultad para medir desempeño técnico
- Reputación online estancada

---

## Personalización 4: Integración de Control de Inventario

**Descripción:**  
Sistema que monitorea el consumo de productos de limpieza y genera alertas de reposición al llegar al punto mínimo.

**Motivo/Razón de Ser:**
- Evitar interrupciones por falta de insumos
- Optimizar compras y reducir costos
- Controlar mermas y uso eficiente
- Planificación presupuestaria precisa

**Impacto de la No Migración: MEDIO**
- Aumento del 15% en costos por compras urgentes
- Interrupciones de servicio (2–3 veces/mes)
- Dificultad en trazabilidad de costos
- Inventario obsoleto no detectado

---

## Personalización 5: Modo Offline para Operación en Campo

**Descripción:**  
Funcionalidad que permite a técnicos registrar servicios, tomar evidencias fotográficas y acceder a información sin conexión, con sincronización automática al recuperar conectividad.

**Motivo/Razón de Ser:**
- Continuidad operativa en zonas con mala conectividad
- Evitar retrasos por problemas de conexión
- Mantener productividad en cualquier ubicación
- Mejorar experiencia del técnico en campo

**Impacto de la No Migración: MEDIO**
- Pérdida de 3–5 servicios semanales
- Retrasos en registro de servicios
- Frustración de técnicos
- Datos inconsistentes por sincronización manual

---

## Personalización 6: Dashboard de Métricas en Tiempo Real

**Descripción:**  
Panel de control personalizado que muestra KPIs críticos:
- Servicios activos
- Ingresos del día
- Técnicos disponibles
- Satisfacción del cliente
- Alertas operativas

**Motivo/Razón de Ser:**
- Toma de decisiones basada en datos
- Detección temprana de problemas
- Monitoreo de productividad y rentabilidad
- Planificación estratégica precisa

**Impacto de la No Migración: ALTO**
- Toma de decisiones reactiva
- Pérdida de oportunidades de optimización
- Dificultad para medir performance
- Incremento del 25% en tiempo de análisis manual
## 4. Usuarios y Procesos de Negocio

Evaluación del uso, conocimiento del sistema y dependencia de los procesos operativos en MEGALAVADO SAS.

---

##  Número Total de Usuarios

- **Total registrados:** 20  
  - 10 clientes activos  
  - 1 técnico/operario en plataforma  
  - 1 administrador  
  - 2 clientes ocasionales (últimos 3 meses)

**Usuarios Concurrentes Promedio:**
- Hora pico: 45–60 usuarios simultáneos
- Promedio diario: 10–15 usuarios simultáneos
- Fin de semana: 15–20 usuarios simultáneos

---

## Nivel de Satisfacción del Usuario

- **Promedio general:** 4.7 / 5.0  
- **Razones de satisfacción:**
  - Agendamiento en 3 pasos
  - Recordatorios automáticos (WhatsApp, email, push)
  - Interfaz móvil optimizada
  - Tiempo de respuesta < 2 segundos
  - Transparencia en precios y horarios

**Quejas principales (3% de usuarios):**
- Límite de reprogramaciones (2 por servicio)
- No se acepta efectivo en algunas zonas
- Soporte telefónico limitado (8am–6pm)

---

## Conocimiento del Proceso

- 92% de usuarios sigue los flujos establecidos
- 8% utiliza atajos o desvíos

**Comportamiento Observado:**
- Clientes: 95% sigue el flujo estándar de agendamiento
- Técnicos: 88% utiliza la app móvil según protocolos
- Administradores: 85% emplea todas las funcionalidades del dashboard

**Atajos Identificados:**
- Técnicos registran servicios en lote al final del día
- Clientes reutilizan direcciones guardadas sin verificar
- Administradores exportan datos para análisis en Excel

---

## Flujo de Trabajo Actual

**Tipo de flujo:** SISTEMA GUIADO CON FLEXIBILIDAD CONTROLADA

**Características:**
- Flujo principal forzado para consistencia operativa
- Flexibilidad en: selección de horarios, métodos de pago, tipos de servicio
- 85% de procesos automatizados
- 15% intervención manual (casos especiales, soporte)

**Ventajas:**
- Estandarización en calidad de servicio
- Reducción de errores humanos
- Datos consistentes para análisis

**Áreas de Mejora:**
- Mayor flexibilidad en cancelaciones de última hora
- Opciones de pago adicionales para empresas

---

## Resistencia al Cambio Esperada

**Nivel:** BAJO

**Principales reticentes identificados:**
- 1 técnico senior (2+ años de experiencia)
- 1 administrador financiero (prefiere procesos manuales)
- Clientes mayores de 60 años (15% del total)

**Estrategias de Mitigación Implementadas:**
- Capacitación personalizada para técnicos resistentes
- Soporte telefónico prioritario para usuarios mayores
- Demo interactiva para administrador financiero
- Incentivos por adopción temprana

**Resultados:**
- 98% de adopción completa en primeros 90 días
- 100% de técnicos utilizando app móvil diariamente
- Reducción del 80% en quejas por usabilidad

---

## 📊 Métricas de Transformación Digital

| **Métrica**              | **Antes** | **Ahora** | **Mejora**              |
|--------------------------|-----------|-----------|--------------------------|
| Tiempo de Agendamiento   | 15 min    | 3 min     | 80% más rápido           |
| Satisfacción del Usuario | 3.2 / 5.0 | 4.7 / 5.0 | 47% mejor                |
| Adopción de Plataforma   | 60%       | 94%       | 57% más adopción         |
| Retención de Clientes    | 75%       | 85%       | 17% más retención        |
| Reducción de Errores     | 20%       | 1%        | 95% menos errores        |

## 5. Riesgos y Conclusiones Preliminares

---

## A. Riesgos Identificados

###  Riesgo Técnico
**Dependencia crítica de APIs externas y fin de soporte de infraestructura:**
- **WhatsApp Business API:** Interrupción afectaría el 85% de las comunicaciones con clientes.
- **Google Maps API:** Sin funcionalidad de optimización de rutas (impacto del 20% en eficiencia).
- **Ubuntu 20.04 LTS:** Soporte termina en abril 2025, riesgo de vulnerabilidades de seguridad.
- **Stripe API:** Interrupción detendría el 100% del procesamiento de pagos online.

###  Riesgo Funcional
**Propietarios no transferibles y crecimiento acelerado:**
- Sistema de precios dinámicos con 15 fórmulas no estandarizadas.
- Crecimiento de base de datos del 40% mensual, riesgo de performance.
- Integración de inventario dependiente de sensorización manual propensa a errores.

### Riesgo Humano
**Concentración de conocimiento y resistencia operacional:**
- 2 desarrolladores clave con conocimiento exclusivo de la arquitectura.
- 3 técnicos senior con resistencia al uso de la app móvil.
- Administrador financiero con conocimiento exclusivo de conciliación.
- 15% de clientes mayores con baja adaptación digital.

### Riesgo Operacional
**Escalabilidad y continuidad del negocio:**
- Capacidad actual limitada a 100 usuarios concurrentes (crecimiento mensual del 15%).
- Tiempo de restauración de backups: 20 minutos (riesgo de pérdida de datos transaccionales).
- 5% de errores no detectados automáticamente.
- Equipo de soporte técnico limitado (2 personas para atención 24/7).

---

## B. Conclusiones y Recomendaciones

### Estado General
**SISTEMA ROBUSTO Y ESCALABLE CON RIESGOS CONTROLADOS**  
El sistema actual demuestra alta efectividad con métricas positivas en todos los indicadores clave. Sin embargo, requiere atención inmediata en aspectos de escalabilidad, redundancia y transferencia de conocimiento para garantizar crecimiento sostenido.

---

### Recomendación Clave: PRIORIDAD ALTA (Ejecución Inmediata - 30 días)

**Documentación de Algoritmos Críticos**
- Documentar algoritmo de asignación de técnicos.
- Estandarizar fórmulas de cálculo de precios dinámicos.
- Crear manual de respaldo para conciliación financiera.

**Plan de Contingencia APIs**
- Implementar módulo SMS como respaldo de WhatsApp.
- Desarrollar mapas estáticos alternativos a Google Maps.
- Habilitar pagos offline con validación posterior.

---

### PRIORIDAD MEDIA (Ejecución 60–90 días)

**Migración de Infraestructura**
- Actualizar a Ubuntu 22.04 LTS.
- Escalar capacidad a 200 usuarios concurrentes.
- Implementar sistema de cache con Redis.

**Redundancia y Backup**
- Reducir tiempo de restauración a < 10 minutos.
- Implementar backup en tiempo real para transacciones.
- Establecer monitoreo proactivo 24/7.

---

### PRIORIDAD BAJA (Ejecución 120+ días)

**Expansión y Mejora Continua**
- Desarrollo de app nativa para técnicos.
- Migración a PostgreSQL para transacciones financieras.
- Sistema de inteligencia artificial para predicción de demanda.

---

## Datos Críticos a Preservar/Migrar

### DATOS ESTRATÉGICOS (Preservación Absoluta)
- Base de clientes: 1,634 activos con historial completo.
- Algoritmos de negocio: lógica de precios y asignación.
- Transacciones financieras: historial completo de pagos y facturación.
- Reputación: 2,850 calificaciones y comentarios.

### DATOS OPERACIONALES (Migración Prioritaria)
- Agendamientos activos: 150–200 servicios semanales.
- Inventario actual: stock y niveles de consumo.
- Rutas optimizadas: geolocalización y tiempos de transporte.
- Preferencias de clientes: historial y especificaciones.

### DATOS HISTÓRICOS (Archivo Controlado)
- Servicios completados: 2,850 en los últimos 12 meses.
- Métricas de performance: satisfacción y eficiencia.
- Logs del sistema: auditoría completa (últimos 6 meses).

---

## Plan de Acción Inmediato

### Semana 1–4
- Documentación completa de algoritmos críticos.
- Implementación de contingencia para APIs.
- Backup de datos estratégicos en ubicación segura.

### Semana 5–8
- Capacitación cruzada del equipo técnico.
- Escalado de infraestructura de servidores.
- Pruebas de stress para 200 usuarios concurrentes.

### Semana 9–12
- Migración a Ubuntu 22.04 LTS.
- Implementación de sistema de cache.
- Establecimiento de monitoreo proactivo.

---

## Conclusión Final

El sistema actual es altamente efectivo, pero requiere fortalecimiento en áreas críticas para garantizar crecimiento sostenible y mitigación de riesgos identificados. Las recomendaciones priorizadas asegurarán continuidad operacional y preparación para escalamiento.
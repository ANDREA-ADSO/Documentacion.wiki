# Plantilla 6: Plan de Pruebas

## Propósito
Definir el alcance, los objetivos, los recursos y los casos de prueba para asegurar que el nuevo sistema de software cumple con todos los requisitos funcionales y no funcionales antes del Go-Live.

## Proyecto
**Megalavado SAS**

## Versión del Software a Probar
**3.2.1**

## Entorno de Prueba
- QA  
- Pre-Producción  

## Fechas
- **Inicio de Pruebas:** 20 de octubre 2025  
- **Fin de Pruebas (Aprobación UAT):** 23 de octubre 2025  

---

## 1. Alcance y Tipos de Pruebas

### A. Objetivos de la Prueba
- Verificar que el sistema soporta todos los procesos de negocio definidos en el alcance.  
- Asegurar que las integraciones con sistemas externos son sólidas y no generan errores de datos.  
- Confirmar que el rendimiento del sistema es adecuado para el volumen de usuarios y transacciones esperados.  
- Obtener la aprobación formal (**Firma de UAT**) de los usuarios clave.  

---

### B. Tipos de Pruebas Incluidas

| Tipo de Prueba              | Descripción y Responsable                                                                 | Estado de Inclusión                     |
|-----------------------------|-------------------------------------------------------------------------------------------|-----------------------------------------|
| **Pruebas Unitarias**       | Validación del código a nivel de componente/módulo individual. *(Desarrolladores)*        | [Sí/No - Desarrolladores completadas]   |
| **Pruebas Funcionales**     | Verificación de que cada función cumple el requisito del negocio. *(Consultores Funcionales)* | Sí                                      |
| **Pruebas de Integración**  | Asegurar que el flujo de datos entre módulos o sistemas externos funciona. *(IT/Usuarios Clave)* | Sí                                      |
| **Pruebas de Rendimiento/Carga** | Medir la respuesta del sistema bajo picos de usuarios o transacciones. *(IT/Proveedor)* | Sí                                      |
| **Pruebas UAT (Aceptación de Usuario)** | Validación del sistema por usuarios finales en escenarios de negocio reales. *(Usuarios Clave)* | Sí                                      |
| **Pruebas de Seguridad**    | Verificar permisos de acceso y protección de datos sensibles. *(IT/Seguridad)*            | Sí                                      |

---
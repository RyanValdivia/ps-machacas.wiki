### 📅 Cronograma Detallado de Pruebas - Proyecto REGISTRA-ME

| Fase / Actividad | Fechas | Duración | Descripción de la Actividad | Entregable (Output) |
| :--- | :--- | :--- | :--- | :--- |
| **1. Análisis** | 28/05/26 - 29/05/26 | 2 días | Definición de la estructura general de pruebas, alcance y revisión de la Especificación de Requisitos (Módulos CL, SU, US). | **Plan de Pruebas** |
| **2. Diseño** | 30/05/26 - 01/06/26 | 3 días | Especificación detallada de casos de prueba (Caja Negra, Valores Límite, Partición de Equivalencia). | **Catálogo de Pruebas y Matriz de Trazabilidad** |
| **3. Entorno de Pruebas** | 02/06/26 - 03/06/26 | 2 días | Configuración del entorno de pruebas (Frontend React, Backend Django) y herramientas de registro. | Entorno configurado y listo para QA. |
| **4. Ejecución (Ciclo 1)** | 04/06/26 - 05/06/26 | 2 días | Ejecución del primer ciclo: Pruebas funcionales básicas y validación de reglas de negocio en el módulo de Clientes (CL). | **Registro de Defectos (Bugs encontrados)** |
| **5. Ejecución (Ciclo 2)** | 06/06/26 - 08/06/26 | 3 días | Ejecución del segundo ciclo: Pruebas del módulo de Reportes (SU) y Control de Usuarios (US). Detección de funcionalidades no implementadas (Missing Features). | Actualización del Registro de Defectos. |
| **6. Ejecución (Ciclo 3)** | 09/06/26 - 10/06/26 | 2 días | Tercer ciclo: Pruebas de regresión tras correcciones, pruebas de control de acceso por roles (RBAC) y UAT simulada. | Casos de Prueba con estado final (✅ / ❌). |
| **7. Finalización e Informes** | 10/06/26 - 11/06/26 | 2 días | Generación de informes de cobertura, análisis de hallazgos (como el error del botón inactivo o los reportes faltantes) y recomendaciones finales. | **Informe de Ejecución de Casos de Prueba** |

## Fases sugeridas para el proyecto

1. Setup técnico (entorno, DB, ejecución local)
2. Estabilización backend (auth, módulos críticos, migraciones)
3. Integración frontend + API
4. Validación desktop Tauri
5. Pruebas funcionales y regresión
6. Cierre de incidencias y documentación

## Entregables por fase

- Guías de instalación/ejecución actualizadas
- Evidencias de pruebas de endpoints críticos
- Validación de flujos de venta y caja
- Build desktop verificable
- Wiki y README alineados

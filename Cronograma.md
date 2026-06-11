### 📅 Cronograma General de Pruebas - Proyecto REGISTRA-ME

| Fecha | Fase de Pruebas | Tickets (Kanban) | Descripción de Actividades y Entregables |
| :--- | :--- | :--- | :--- |
| **28/05/26 - 29/05/26** | **1. Planificación y Entorno** | TSK-01, TSK-03 | Elaboración del Plan de Pruebas Unitarias (Fase Inicial) y configuración del entorno de pruebas (Python/Django, React, base de datos y Pytest). |
| **30/05/26 - 02/06/26** | **2. Ejecución de Pruebas Unitarias (Caja Blanca)** | TSK-04, TSK-05, TSK-06, TSK-07, TSK-08 | Desarrollo de scripts de pruebas. Validación de código para módulos de Autenticación JWT, Usuarios, Categorías, Inventario, Lunas y Clientes. |
| **03/06/26 - 05/06/26** | **3. Finalización PU y Cobertura** | TSK-09, TSK-10, TSK-11, TSK-12, TSK-13, TSK-02 | PU para Proveedores, Ventas, Caja y consultas RENIEC. Refactorización de código para cumplir la métrica de **Optimización de Cobertura ≥ 85%**. Entrega del Plan PU (Fase Final). |
| **06/06/26 - 08/06/26** | **4. Ejecución QA Funcional (Caja Negra)** | TSK-14, TSK-15, TSK-16, TSK-17 | Pruebas de interfaz y usabilidad. Validación estricta de Roles, Inventario, Flujo de Ventas, Consulta RENIEC y generación de comprobantes. |
| **09/06/26 - 10/06/26** | **5. QA Extendido y Multiplataforma** | TSK-18, TSK-19 | Pruebas funcionales del módulo de Caja. Validación del empaquetado y correcto funcionamiento de la aplicación en su versión **Desktop y Tauri** (Windows). |
| **10/06/26 - 11/06/26** | **6. Integración y Cierre** | TSK-20, TSK-21 | Elaboración del Plan de Integración (Fase Inicial y Final) validando la comunicación entre el Backend (Django) y el Frontend/Desktop. Cierre formal del ciclo de pruebas. |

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

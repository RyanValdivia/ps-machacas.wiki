# Cronograma General de Pruebas - Proyecto REGISTRA-ME

## Objetivo

Garantizar la calidad funcional y técnica del sistema REGISTRA-ME mediante la planificación, ejecución y documentación de pruebas unitarias, funcionales y de integración documental.

---

## Fases del Proyecto

| Fase | Objetivo |
|--------|--------|
| Fase 1 | Planificación de pruebas |
| Fase 2 | Preparación del entorno de pruebas |
| Fase 3 | Ejecución de pruebas unitarias |
| Fase 4 | Cobertura y estabilización |
| Fase 5 | Pruebas funcionales (Caja Negra) |
| Fase 6 | Validación Desktop (Tauri) |
| Fase 7 | Cierre y documentación |

---

## Cronograma Detallado

| Fecha | Fase | Tickets Asociados | Actividades |
|---------|---------|---------|---------|
| 28/05/26 | Planificación Inicial | TSK-01, TSK-20 | Elaboración del Plan de Pruebas Unitarias y del Plan de Integración (Secciones 1-4). Identificación de riesgos, alcance, dependencias y estrategia general de pruebas. |
| 29/05/26 | Preparación del Entorno | TSK-03 | Configuración de Django Test Framework, Coverage, Vitest/Jest, SQLite en memoria y scripts automatizados de ejecución. |
| 30/05/26 - 02/06/26 | Pruebas Unitarias del Núcleo | TSK-04, TSK-05, TSK-06, TSK-08 | Desarrollo y ejecución de pruebas unitarias para Autenticación JWT, Usuarios, Categorías, Inventario y Clientes. |
| 03/06/26 - 04/06/26 | Pruebas Unitarias de Procesos de Negocio | TSK-07, TSK-09, TSK-10 | Desarrollo y ejecución de pruebas para Lunas Personalizadas, Proveedores y Transacciones de Venta. |
| 05/06/26 | Pruebas Unitarias de Servicios Complementarios | TSK-11, TSK-12 | Validación de Caja, Configuración Óptica y consultas RENIEC mediante mocks y simulaciones controladas. |
| 06/06/26 | Cobertura y Estabilización | TSK-13, TSK-02 | Optimización de pruebas, análisis de cobertura, corrección de defectos y finalización del Plan de Pruebas Unitarias. |
| 07/06/26 - 08/06/26 | Pruebas Funcionales QA | TSK-14, TSK-15 | Ejecución manual de casos de prueba para autenticación, roles, inventario, categorías y configuración de lunas. |
| 09/06/26 | Pruebas Funcionales de Ventas | TSK-16, TSK-17 | Validación del flujo de ventas, historial, comprobantes y consulta RENIEC. |
| 10/06/26 | Validación Multiplataforma | TSK-18, TSK-19 | Validación de caja, configuraciones del sistema y ejecución de la aplicación Desktop mediante Tauri. |
| 11/06/26 | Cierre del Hito | TSK-21 | Finalización del Plan de Integración, consolidación de evidencias, métricas de cobertura, incidencias y cierre formal del Hito 2. |

---

## Entregables por Fase

### Fase 1 - Planificación

- Plan de Pruebas Unitarias (Secciones 1-4)
- Plan de Pruebas de Integración (Secciones 1-4)
- Registro de Riesgos
- Estrategia General de Pruebas

### Fase 2 - Preparación del Entorno

- Entorno de pruebas configurado
- Frameworks de testing operativos
- Scripts automatizados de ejecución

### Fase 3 - Pruebas Unitarias

- Casos de prueba implementados
- Evidencias de ejecución
- Resultados por módulo

### Fase 4 - Cobertura y Estabilización

- Reportes de cobertura Backend
- Reportes de cobertura Frontend
- Corrección de defectos detectados

### Fase 5 - Pruebas Funcionales

- Casos de prueba de Caja Negra
- Registro de defectos
- Evidencias de ejecución manual
- Matriz de trazabilidad actualizada

### Fase 6 - Validación Desktop

- Build Desktop validado
- Evidencias de instalación
- Validación de persistencia de sesión
- Verificación de funcionamiento nativo

### Fase 7 - Cierre

- Plan de Integración completado
- Informe consolidado de pruebas
- Métricas finales de calidad
- Evidencias organizadas en repositorio
- Aprobación formal del Hito 2

---

## Criterios de Aceptación

- Cobertura Backend >= 85%
- Cobertura Frontend >= 85%
- Casos de prueba funcionales ejecutados al 100%
- Sin defectos críticos abiertos
- Aplicación Desktop validada correctamente
- Documentación aprobada por el equipo
- Evidencias almacenadas en el repositorio del proyecto
# Plan de Pruebas de Integración

---

# Índice

1. [Introducción](#1-introducción)
   - [1.1 Alcance](#11-alcance)
   - [1.2 Referencias](#12-referencias)
   - [1.3 Glosario](#13-glosario)

2. [Contexto de las Pruebas de Integración](#2-contexto-de-las-pruebas-de-integración)
   - [2.1 Proyecto / Interfaces bajo prueba](#21-proyecto--interfaces-bajo-prueba)
   - [2.2 Elementos de Prueba](#22-elementos-de-prueba)
   - [2.3 Alcance de la Prueba](#23-alcance-de-la-prueba)
   - [2.4 Suposiciones y Restricciones](#24-suposiciones-y-restricciones)
   - [2.5 Partes Interesadas](#25-partes-interesadas)

3. [Comunicación de las Pruebas](#3-comunicación-de-las-pruebas)

4. [Registro de Riesgos](#4-registro-de-riesgos)

5. [Estrategia de Prueba](#5-estrategia-de-prueba)
   - [5.1 Enfoque de Integración](#51-enfoque-de-integración)
   - [5.2 Entregables de Prueba](#52-entregables-de-prueba)
   - [5.3 Técnicas de Diseño de Prueba](#53-técnicas-de-diseño-de-prueba)
   - [5.4 Criterios de Finalización](#54-criterios-de-finalización)
   - [5.5 Métricas](#55-métricas)
   - [5.6 Requisitos del Entorno de Pruebas](#56-requisitos-del-entorno-de-pruebas)
   - [5.7 Re-testing y Regresión](#57-re-testing-y-regresión)
   - [5.8 Criterios de Suspensión y Reanudación](#58-criterios-de-suspensión-y-reanudación)

6. [Actividades y Estimados de Prueba](#6-actividades-y-estimados-de-prueba)
   - [6.1 Definición de la Estructura General de Pruebas](#61-definición-de-la-estructura-general-de-pruebas)

7. [Personal](#7-personal)
   - [7.1 Roles, Actividades y Responsabilidades](#71-roles-actividades-y-responsabilidades)
   - [7.2 Necesidades de Contratación](#72-necesidades-de-contratación)
   - [7.3 Necesidades de Entrenamiento](#73-necesidades-de-entrenamiento)

8. [Cronograma](#8-cronograma)

---

# 1. Introducción

El presente documento define la planificación de las Pruebas de Integración para el sistema REGISTRAME. Estas pruebas tienen como finalidad verificar la correcta interacción entre los distintos módulos del sistema, asegurando que el intercambio de información y los flujos de negocio funcionen adecuadamente antes de realizar las pruebas funcionales completas y la liberación del producto.

## 1.1 Alcance

Las pruebas de integración cubrirán las interacciones entre los módulos principales del sistema:

- Gestión de Clientes
- Punto de Venta y Caja
- Gestión de Ventas
- Logística e Inventario
- Reportes y Estadísticas
- Control de Usuarios y Seguridad
- Dashboard

No se consideran pruebas unitarias ni pruebas de rendimiento.

## 1.2 Referencias

- Documento de Requisitos Funcionales.
- Diseño de Pruebas Funcionales.
- Manual de Usuario.
- Wiki del Proyecto.

## 1.3 Glosario

| Término | Definición |
|----------|------------|
| PI | Prueba de Integración |
| RF | Requisito Funcional |
| QA | Quality Assurance |
| API | Interfaz de Programación de Aplicaciones |
| BD | Base de Datos |

---

# 2. Contexto de las Pruebas de Integración

## 2.1 Proyecto / Interfaces bajo prueba

### Descripción general del sistema

REGISTRAME es una plataforma de gestión para ópticas que permite administrar clientes, ventas, inventario, caja, usuarios, reportes y dashboard administrativo.

Las pruebas se enfocarán en validar la comunicación e intercambio de datos entre estos módulos.

## 2.2 Elementos de Prueba

Se probarán las siguientes integraciones:

| Integración | Descripción |
|------------|-------------|
| Cliente ↔ Venta | Asociación automática de clientes a ventas |
| Venta ↔ Caja | Registro de movimientos económicos |
| Venta ↔ Inventario | Descuento automático de stock |
| Inventario ↔ Reportes | Actualización de estadísticas |
| Venta ↔ Dashboard | Actualización de pedidos pendientes |
| Usuarios ↔ Dashboard | Visualización según permisos |
| Caja ↔ Reportes | Generación de métricas financieras |

## 2.3 Alcance de la Prueba

Se validarán:

- Flujo correcto de información entre módulos.
- Persistencia de datos en la base de datos.
- Actualización automática de información relacionada.
- Consistencia de estados y saldos.

No se validará:

- Diseño visual.
- Rendimiento.
- Pruebas de seguridad avanzadas.

## 2.4 Suposiciones y Restricciones

### Suposiciones

- La base de datos se encuentra operativa.
- Los módulos individuales ya pasaron pruebas unitarias.
- Los usuarios de prueba se encuentran creados.

### Restricciones

- Las pruebas se ejecutarán en ambiente QA.
- Se utilizarán datos de prueba controlados.

## 2.5 Partes Interesadas

| Rol | Responsabilidad |
|------|-----------------|
| Equipo de Desarrollo | Corrección de defectos |
| Equipo QA | Ejecución de pruebas |
| Product Owner | Validación funcional |
| Docente | Supervisión y evaluación |

---

# 3. Comunicación de las Pruebas

Los resultados de ejecución serán registrados en la documentación del proyecto y compartidos con el equipo mediante GitHub.

### Reporte de estado

Cada reporte incluirá:

- Casos ejecutados
- Casos aprobados
- Casos fallidos
- Defectos encontrados
- Estado general de la integración

### Gestión de defectos

Los defectos encontrados serán registrados mediante Issues de GitHub indicando:

- Descripción
- Severidad
- Módulo afectado
- Evidencia
- Estado

---

# 4. Registro de Riesgos

| Riesgo | Impacto | Mitigación |
|----------|---------|------------|
| Datos inconsistentes entre módulos | Alto | Validación previa de BD |
| Cambios de requisitos | Medio | Actualización continua de pruebas |
| Errores de integración API | Alto | Verificación temprana |
| Datos de prueba insuficientes | Medio | Preparación de escenarios previos |

---

# 5. Estrategia de Prueba

## 5.1 Enfoque de Integración

**Estrategia seleccionada: Incremental Ascendente (Bottom-Up)**

Se validarán primero los módulos base que interactúan directamente con la base de datos y posteriormente los módulos que consumen dicha información.

Orden de integración:

1. Clientes
2. Inventario
3. Ventas
4. Caja
5. Reportes
6. Dashboard
7. Seguridad y Usuarios

## 5.2 Entregables de Prueba

- Plan de Pruebas de Integración
- Casos de Prueba de Integración
- Evidencias de ejecución
- Registro de defectos
- Informe Final de Pruebas

## 5.3 Técnicas de Diseño de Prueba

Se emplearán:

- Casos basados en flujos de negocio.
- Integración de interfaces.
- Pruebas de intercambio de datos.
- Validación de estados compartidos.

## 5.4 Criterios de Finalización

Las pruebas concluirán cuando:

- El 100% de los casos planificados hayan sido ejecutados.
- No existan defectos críticos abiertos.
- Los flujos principales funcionen correctamente.

## 5.5 Métricas

Se registrarán:

- Casos ejecutados.
- Casos aprobados.
- Casos fallidos.
- Porcentaje de éxito.
- Defectos encontrados.
- Defectos corregidos.

## 5.6 Requisitos del Entorno de Pruebas

### 5.6.1 Ambiente de pruebas

| Elemento | Descripción |
|-----------|------------|
| Frontend | Angular |
| Backend | Django |
| Base de Datos | PostgreSQL |
| Ambiente | QA |

### 5.6.2 Herramientas de Pruebas

- GitHub
- Postman
- Navegador Web
- pgAdmin

## 5.7 Re-testing y Regresión

Cuando un defecto sea corregido:

1. Se ejecutará nuevamente el caso afectado.
2. Se verificará que la corrección no genere errores adicionales.
3. Se realizarán pruebas de regresión sobre los módulos relacionados.

## 5.8 Criterios de Suspensión y Reanudación

### 5.8.1 Criterios de suspensión

Las pruebas podrán suspenderse cuando:

- El entorno de pruebas no esté disponible.
- Existan defectos críticos bloqueantes.
- La base de datos presente fallas.

### 5.8.2 Criterios de reanudación

Las pruebas continuarán cuando:

- El entorno esté operativo.
- Los defectos bloqueantes hayan sido corregidos.
- Los datos de prueba estén disponibles.

---

# 6. Actividades y Estimados de Prueba

## 6.1 Definición de la Estructura General de Pruebas

| Actividad | Responsable |
|------------|------------|
| Diseño de casos de integración | QA |
| Preparación de datos | QA / Desarrollo |
| Ejecución de pruebas | QA |
| Registro de defectos | QA |
| Corrección de defectos | Desarrollo |
| Re-ejecución | QA |
| Informe final | QA |

---

# 7. Personal

## 7.1 Roles, Actividades y Responsabilidades

| Rol | Responsabilidad |
|------|----------------|
| Tester | Diseñar y ejecutar pruebas |
| Desarrollador | Corregir defectos |
| Product Owner | Validar resultados |
| Docente | Evaluación académica |

## 7.2 Necesidades de Contratación

No aplica para el contexto académico del proyecto.

## 7.3 Necesidades de Entrenamiento

El equipo debe conocer:

- Flujo funcional del sistema.
- Uso de GitHub.
- Uso de Postman.
- Gestión de incidencias.

---

# 8. Cronograma

| Actividad | Semana 1 | Semana 2 |
|------------|----------|----------|
| Diseño de pruebas | X | |
| Preparación de entorno | X | |
| Ejecución de pruebas | | X |
| Informe final | | X |

---
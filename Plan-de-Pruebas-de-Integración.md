# Plan de Pruebas de Integración

---

## Índice

1. [Introducción](#1-introducción)
   - 1.1. [Alcance](#11-alcance)
   - 1.2. [Referencias](#12-referencias)
   - 1.3. [Glosario](#13-glosario)
2. [Contexto de las Pruebas de Integración](#2-contexto-de-las-pruebas-de-integración)
   - 2.1. [Proyecto / Interfaces bajo prueba](#21-proyecto--interfaces-bajo-prueba)
   - 2.2. [Elementos de Prueba](#22-elementos-de-prueba)
   - 2.3. [Alcance de la Prueba](#23-alcance-de-la-prueba)
   - 2.4. [Suposiciones y Restricciones](#24-suposiciones-y-restricciones)
   - 2.5. [Partes Interesadas](#25-partes-interesadas)
3. [Comunicación de las Pruebas](#3-comunicación-de-las-pruebas)
4. [Registro de Riesgos](#4-registro-de-riesgos)
5. [Estrategia de Prueba](#5-estrategia-de-prueba)
   - 5.1. [Enfoque de integración](#51-enfoque-de-integración)
   - 5.2. [Entregables de Prueba](#52-entregables-de-prueba)
   - 5.3. [Técnicas de diseño de Prueba](#53-técnicas-de-diseño-de-prueba)
   - 5.4. [Criterios de Finalización y Prueba](#54-criterios-de-finalización-y-prueba)
   - 5.5. [Métricas](#55-métricas)
   - 5.6. [Requisitos del entorno de Pruebas](#56-requisitos-del-entorno-de-pruebas)
     - 5.6.1. [Ambiente de pruebas](#561-ambiente-de-pruebas)
     - 5.6.2. [Herramientas de Pruebas](#562-herramientas-de-pruebas)
   - 5.7. [Re-testing y regresión de las Pruebas](#57-re-testing-y-regresión-de-las-pruebas)
   - 5.8. [Criterios de Suspensión y Reanudación](#58-criterios-de-suspensión-y-reanudación)
     - 5.8.1. [Criterios de suspensión](#581-criterios-de-suspensión)
     - 5.8.2. [Criterios de reanudación](#582-criterios-de-reanudación)
6. [Actividades y Estimados de Prueba](#6-actividades-y-estimados-de-prueba)
   - 6.1. [Definición de la Estructura General de Pruebas](#61-definición-de-la-estructura-general-de-pruebas)
7. [Personal](#7-personal)
   - 7.1. [Roles, Actividades y Responsabilidades](#71-roles-actividades-y-responsabilidades)
   - 7.2. [Necesidades de Contratación](#72-necesidades-de-contratación)
   - 7.3. [Necesidades de Entrenamiento](#73-necesidades-de-entrenamiento)
8. [Cronograma](#8-cronograma)

---

## 1. Introducción

> 📝 *Presenta el documento: nombre del proyecto, versión del sistema, quién lo elaboró y en qué fecha. Explica brevemente por qué se realizan pruebas de integración y qué problema buscan prevenir (fallos en la comunicación entre módulos o servicios). Eliminar esta nota al completar.*

**Proyecto:** [Nombre del proyecto]  
**Versión:** [X.X.X]  
**Fecha:** [DD/MM/AAAA]  
**Elaborado por:** [Nombre / equipo]  

### 1.1. Alcance

> 📝 *Define qué interfaces, integraciones o flujos entre componentes cubre este plan. Especifica qué queda fuera: por ejemplo, pruebas unitarias ya realizadas, integraciones con sistemas de terceros no disponibles, o módulos aún en desarrollo. Eliminar esta nota al completar.*

**Dentro del alcance:**
-

**Fuera del alcance:**
-

### 1.2. Referencias

> 📝 *Lista los documentos de los que se extrajo información para este plan: arquitectura del sistema, diagramas de componentes, contratos de API, plan de pruebas unitarias, historias de usuario. Eliminar esta nota al completar.*

| # | Documento | Versión | Enlace |
|---|-----------|:-------:|--------|
| 1 | Arquitectura del sistema | | |
| 2 | Diagrama de componentes / servicios | | |
| 3 | Contrato de APIs / interfaces | | |
| 4 | Plan de pruebas unitarias | | |
| 5 | Especificación de requisitos funcionales | | |

### 1.3. Glosario

> 📝 *Define los términos específicos de integración para asegurar un lenguaje común en el equipo. Eliminar esta nota al completar.*

| Término | Definición |
|---------|------------|
| Prueba de integración | Verificación de la interacción correcta entre dos o más componentes o servicios |
| Interfaz | Punto de comunicación entre dos módulos (API REST, eventos, base de datos compartida, etc.) |
| SUT | System Under Test — el sistema o conjunto de componentes bajo prueba |
| Stub | Componente simulado que reemplaza a uno real aún no disponible |
| Mock | Componente simulado que además verifica interacciones específicas |
| Driver | Módulo de prueba que invoca al componente bajo prueba cuando el llamante real no está disponible |
| Top-down | Enfoque de integración que prueba desde los módulos superiores hacia los inferiores |
| Bottom-up | Enfoque de integración que prueba desde los módulos inferiores hacia los superiores |
| Big Bang | Integración de todos los componentes a la vez antes de probar |
| Incremental | Integración y prueba componente a componente de forma progresiva |
| Contrato de API | Especificación formal de los endpoints, parámetros y respuestas de una interfaz |

---

## 2. Contexto de las Pruebas de Integración

> 📝 *Ubica al lector en el contexto del proyecto desde la perspectiva de integración: qué componentes existen, cómo se comunican entre sí y cuáles son los puntos de mayor riesgo de fallo. Eliminar esta nota al completar.*

### 2.1. Proyecto / Interfaces bajo prueba

> 📝 *Describe el sistema desde el punto de vista de sus componentes e integraciones. Incluir un mapa o lista de los módulos que interactúan entre sí. Si hay un diagrama de arquitectura, referenciarlo aquí. Eliminar esta nota al completar.*

**Descripción general del sistema:**

> 📝 *Descripción breve de la arquitectura: monolito, microservicios, capas, etc. Eliminar esta nota al completar.*

**Interfaces identificadas:**

| ID Interfaz | Componente origen | Componente destino | Tipo de comunicación | Protocolo / Tecnología |
|:-----------:|------------------|--------------------|:--------------------:|----------------------|
| INT-001 | | | API REST / Evento / BD | HTTP / AMQP / SQL |
| INT-002 | | | | |
| INT-003 | | | | |

### 2.2. Elementos de Prueba

> 📝 *Lista las integraciones concretas que serán evaluadas: qué endpoints, qué flujos de datos entre módulos, qué eventos o mensajes. Es el inventario detallado de lo que se va a probar. Eliminar esta nota al completar.*

| ID | Integración | Componentes involucrados | Flujo de datos | Prioridad |
|:--:|-------------|------------------------|----------------|:---------:|
| INT-001 | | | Módulo A → Módulo B | Alta |
| INT-002 | | | | Media |
| INT-003 | | | | Baja |

**Dependencias entre integraciones:**

> 📝 *Indica si alguna prueba de integración depende de que otra haya pasado primero. Esto es clave para definir el orden de ejecución. Eliminar esta nota al completar.*

| Integración | Depende de | Motivo |
|-------------|-----------|--------|
| INT-002 | INT-001 | |

### 2.3. Alcance de la Prueba

> 📝 *Especifica qué se va a verificar en cada integración: transferencia correcta de datos, manejo de errores en la frontera, comportamiento ante fallos del componente externo, consistencia de estados, tiempos de respuesta. Eliminar esta nota al completar.*

**Qué se verificará en las pruebas de integración:**
- Correctitud en el intercambio de datos entre componentes
- Manejo de errores y excepciones en los puntos de integración
- Consistencia de datos tras flujos que atraviesan múltiples módulos
- Comportamiento ante componentes externos no disponibles o lentos
- Cumplimiento del contrato de API (formato, códigos HTTP, esquemas)

**Qué NO se verificará en este plan:**
- Lógica interna de cada módulo (cubierta por pruebas unitarias)
- Flujos de extremo a extremo con interfaz gráfica (cubiertos por pruebas E2E)
- Rendimiento bajo carga (cubierto por pruebas de performance)

### 2.4. Suposiciones y Restricciones

> 📝 *Lista los supuestos bajo los que fue diseñado el plan y las restricciones que condicionan su ejecución. Ser explícito aquí protege al equipo de expectativas incorrectas. Eliminar esta nota al completar.*

**Suposiciones:**
- Las pruebas unitarias de cada módulo han sido completadas y aprobadas
- Los contratos de API están documentados y acordados entre equipos
- Los ambientes de integración están disponibles durante el periodo de pruebas

**Restricciones:**
- Acceso limitado a sistemas de terceros (usar stubs/mocks en su lugar)
- Datos de prueba deben ser anonimizados si provienen de producción
- Ventanas de tiempo limitadas para el ambiente de integración compartido

### 2.5. Partes Interesadas

> 📝 *Identifica a todos los involucrados: quiénes deben ser informados de los resultados, quiénes autorizan el avance y quiénes son responsables de corregir defectos de integración. Eliminar esta nota al completar.*

| Nombre | Rol | Interés / Responsabilidad |
|--------|-----|--------------------------|
| | Líder Técnico / Arquitecto | Validar que las interfaces cumplen el diseño |
| | QA / Tester de integración | Diseñar y ejecutar los casos de prueba |
| | Desarrollador responsable de cada módulo | Corregir defectos encontrados |
| | Product Owner / PM | Monitorear avance y aprobar pase a siguiente etapa |
| | DevOps | Mantener el ambiente de integración disponible |

---

## 3. Comunicación de las Pruebas

> 📝 *Define cómo y con qué frecuencia se comunicarán los avances, resultados y bloqueos del proceso de pruebas de integración. Una comunicación clara evita malentendidos entre equipos. Eliminar esta nota al completar.*

### Canales de comunicación

| Canal | Propósito | Frecuencia | Participantes |
|-------|-----------|:----------:|---------------|
| Reunión de sincronización | Revisar avance y bloqueos | Diaria | Equipo QA + Dev |
| Reporte de estado | Resumen de ejecución y defectos | Semanal | Todo el equipo |
| Ticket de defecto | Reporte individual de fallo | Por evento | QA → Dev responsable |
| Reunión de revisión de resultados | Evaluación de criterios de salida | Al finalizar ciclo | Equipo + PM + Arquitecto |

### Reporte de estado — Estructura

> 📝 *Define qué información debe incluir el reporte periódico de avance de las pruebas de integración. Eliminar esta nota al completar.*

| Campo | Descripción |
|-------|-------------|
| Fecha | Período reportado |
| Integraciones probadas | Lista de interfaces ejecutadas en el período |
| Estado general | % de avance, CPs ejecutados, pasados, fallidos |
| Defectos nuevos | Resumen de bugs abiertos en el período |
| Defectos resueltos | Bugs cerrados o verificados |
| Bloqueos activos | Impedimentos que detienen la ejecución |
| Próximas actividades | Qué se ejecutará en el siguiente período |

### Gestión de defectos

> 📝 *Define el flujo de vida de un defecto encontrado en pruebas de integración, la herramienta utilizada y los criterios de severidad. Eliminar esta nota al completar.*

**Herramienta de seguimiento:** [Jira / GitHub Issues / Azure DevOps / otra]

**Flujo de estados del defecto:**

```
Nuevo → Asignado → En corrección → Listo para re-test → Verificado → Cerrado
                                                       ↘ Reabierto →
```

**Clasificación de severidad:**

| Severidad | Descripción |
|:---------:|-------------|
| Crítica | El fallo bloquea completamente la integración; no hay flujo alternativo |
| Alta | La integración falla en el flujo principal pero tiene workaround |
| Media | La integración falla en flujos secundarios o casos borde |
| Baja | Inconsistencias menores que no impiden el flujo de datos |

---

## 4. Registro de Riesgos

> 📝 *Identifica los riesgos específicos de las pruebas de integración: dependencias entre equipos, inestabilidad de ambientes, interfaces no finalizadas, etc. Cuanto antes se identifiquen, más fácil es mitigarlos. Eliminar esta nota al completar.*

### Riesgos identificados

| ID | Riesgo | Categoría | Probabilidad | Impacto | Nivel de riesgo |
|:--:|--------|-----------|:------------:|:-------:|:---------------:|
| R-01 | Ambiente de integración inestable o no disponible | Infraestructura | Alta / Media / Baja | Alto / Medio / Bajo | Alto / Medio / Bajo |
| R-02 | Contrato de API modificado sin comunicación previa | Comunicación | | | |
| R-03 | Módulo dependiente no entregado a tiempo | Planificación | | | |
| R-04 | Datos de prueba insuficientes o inconsistentes | Datos | | | |
| R-05 | Falta de disponibilidad del equipo de desarrollo para correcciones | Recursos | | | |
| R-06 | Servicios de terceros no disponibles en el ambiente de integración | Externo | | | |

### Plan de mitigación

| ID Riesgo | Acción de mitigación | Contingencia | Responsable | Fecha límite |
|:---------:|---------------------|-------------|-------------|:------------:|
| R-01 | Establecer SLA de disponibilidad del ambiente con DevOps | Usar ambiente local con docker-compose | DevOps | |
| R-02 | Versionar contratos de API y notificar cambios con anticipación | Actualizar stubs y re-diseñar CPs afectados | Arquitecto / Dev | |
| R-03 | Usar stubs o mocks del módulo pendiente | Posponer pruebas dependientes | QA Lead | |
| R-04 | Preparar datasets de prueba con anticipación | Generar datos sintéticos | QA | |
| R-05 | Acordar ventanas de corrección en el sprint con el equipo Dev | Escalar a PM para repriorización | QA Lead / PM | |
| R-06 | Implementar stubs de servicios externos | | QA / Dev | |

---

## 5. Estrategia de Prueba

> 📝 *Corazón del plan. Define cómo se abordarán las pruebas de integración: qué enfoque se sigue, qué técnicas se aplican y bajo qué criterios se considera que las pruebas son suficientes. Eliminar esta nota al completar.*

### 5.1. Enfoque de integración

> 📝 *Define la estrategia de integración elegida y justifica la decisión. Las principales opciones son las siguientes — marcar la que aplica. Eliminar esta nota al completar.*

**Estrategia seleccionada:**

- [ ] **Incremental Top-Down** — Se integran primero los módulos de mayor nivel (controladores, fachadas) y se simulan los de menor nivel con stubs. Se avanza hacia abajo progresivamente.
- [ ] **Incremental Bottom-Up** — Se integran primero los módulos de menor nivel (repositorios, servicios base) usando drivers para invocarlos. Se avanza hacia arriba.
- [ ] **Sandwich / Mixta** — Combina top-down y bottom-up; se prueban simultáneamente los módulos superiores e inferiores convergiendo hacia el centro.
- [ ] **Big Bang** — Todos los módulos se integran a la vez. Solo recomendable para sistemas pequeños o con baja complejidad de integración.

**Justificación de la elección:**

> 📝 *Explica por qué se eligió este enfoque sobre los otros, considerando la arquitectura del sistema, el estado de desarrollo de los módulos y el riesgo. Eliminar esta nota al completar.*

**Orden de integración:**

| Etapa | Componentes a integrar | Dependencias requeridas | Dobles necesarios |
|:-----:|----------------------|------------------------|-------------------|
| 1 | | | |
| 2 | | | |
| 3 | | | |

### 5.2. Entregables de Prueba

> 📝 *Lista todos los artefactos que se producirán como resultado del proceso de pruebas de integración. Eliminar esta nota al completar.*

| Entregable | Descripción | Responsable | Fecha estimada |
|------------|-------------|-------------|:--------------:|
| Plan de pruebas de integración | Este documento | QA Lead | |
| Casos de prueba de integración | Diseño detallado de cada escenario por interfaz | QA | |
| Stubs y mocks | Implementación de componentes simulados | Dev / QA | |
| Reporte de ejecución | Resultado de cada ciclo de pruebas | QA | |
| Reporte de defectos | Tickets de bugs encontrados | QA | |
| Reporte final de integración | Resumen ejecutivo con métricas y conclusiones | QA Lead | |

### 5.3. Técnicas de diseño de Prueba

> 📝 *Describe las técnicas que se usarán para diseñar los casos de prueba de integración. A diferencia de las pruebas unitarias, el foco está en los contratos entre componentes y los flujos de datos. Eliminar esta nota al completar.*

| Técnica | Descripción | Aplicación en este proyecto |
|---------|-------------|----------------------------|
| **Prueba de contrato de API** | Verifica que request y response cumplen el esquema acordado (campos, tipos, códigos HTTP) | Todas las interfaces REST del sistema |
| **Prueba de flujo de datos** | Verifica que los datos se transforman y transfieren correctamente entre módulos | Flujos que atraviesan 2 o más componentes |
| **Prueba de manejo de errores** | Verifica el comportamiento cuando un componente falla, responde lento o devuelve error | Todos los puntos de integración críticos |
| **Prueba de estado compartido** | Verifica consistencia de datos en BD o caché compartida entre módulos | Módulos que comparten almacenamiento |
| **Prueba de escenario de integración** | Simula un flujo de negocio completo a través de múltiples componentes | Flujos críticos de negocio |
| **Prueba de idempotencia** | Verifica que llamadas repetidas producen el mismo resultado sin efectos secundarios | APIs que pueden ser llamadas más de una vez |

### 5.4. Criterios de Finalización y Prueba

> 📝 *Define cuándo se puede iniciar la ejecución (criterios de entrada) y cuándo las pruebas de integración están suficientemente completas para avanzar a la siguiente etapa. Eliminar esta nota al completar.*

**Criterios de entrada (para iniciar pruebas de integración):**
- Las pruebas unitarias de todos los módulos involucrados han pasado
- Los contratos de API están documentados y acordados
- El ambiente de integración está disponible y configurado
- Los stubs/mocks de componentes no disponibles están implementados
- Los datos de prueba están preparados

**Criterios de salida (para cerrar las pruebas de integración):**
- ≥ % de casos de prueba ejecutados
- ≥ % de casos de prueba pasados
- 0 defectos de severidad Crítica abiertos
- ≤ defectos de severidad Alta abiertos (con plan de mitigación)
- Todas las interfaces de alta prioridad cubiertas con al menos un caso positivo y uno negativo
- Reporte final de integración aprobado por el arquitecto o líder técnico

### 5.5. Métricas

> 📝 *Define los indicadores que se medirán para evaluar el avance y la calidad de las pruebas de integración. Sirven para tomar decisiones objetivas. Eliminar esta nota al completar.*

| Métrica | Descripción | Objetivo |
|---------|-------------|:--------:|
| % de interfaces cubiertas | Interfaces con al menos un CP ejecutado / total | ≥ % |
| % de casos ejecutados | CPs ejecutados / CPs diseñados | ≥ % |
| % de casos que pasan | CPs pasados / CPs ejecutados | ≥ % |
| Densidad de defectos | Defectos por interfaz | |
| Defectos críticos abiertos | Bugs de severidad crítica sin resolver | 0 |
| Tiempo medio de corrección | Tiempo promedio desde reporte hasta cierre | ≤ días |
| % de re-testing exitoso | Defectos verificados / defectos resueltos | ≥ % |

### 5.6. Requisitos del entorno de Pruebas

#### 5.6.1. Ambiente de pruebas

> 📝 *Describe el ambiente dedicado a pruebas de integración: debe ser un ambiente aislado de producción y desarrollo, con versiones estables de todos los componentes. Eliminar esta nota al completar.*

| Elemento | Detalle |
|----------|---------|
| Nombre del ambiente | INT / Staging / QA |
| URL base | |
| Versión del sistema | |
| Componentes desplegados | |
| Base de datos | Motor, versión, datos de prueba cargados |
| Servicios externos | Stubs / reales / sandbox |
| Responsable del ambiente | |
| Disponibilidad | |

**Topología del ambiente:**

> 📝 *Describir o adjuntar diagrama de cómo están conectados los componentes en el ambiente de integración. Indicar qué es real y qué es simulado. Eliminar esta nota al completar.*

#### 5.6.2. Herramientas de Pruebas

> 📝 *Lista las herramientas utilizadas para ejecutar, gestionar y reportar las pruebas de integración. Eliminar esta nota al completar.*

| Herramienta | Propósito | Versión |
|-------------|-----------|:-------:|
| | Ejecución de pruebas de API (ej: Postman, RestAssured, pytest) | |
| | Gestión de casos de prueba (ej: TestRail, Xray, Zephyr) | |
| | Seguimiento de defectos (ej: Jira, GitHub Issues) | |
| | Implementación de stubs/mocks (ej: WireMock, MockServer) | |
| | Reporte de resultados (ej: Allure, ReportPortal) | |
| | CI/CD para automatización (ej: GitHub Actions, Jenkins) | |

### 5.7. Re-testing y regresión de las Pruebas

> 📝 *Define la política de re-ejecución de pruebas tras corregir defectos y cómo se gestiona la regresión en el contexto de integración. Eliminar esta nota al completar.*

**Re-testing:**

Cuando un defecto es marcado como resuelto por el equipo de desarrollo, el tester responsable deberá:

1. Verificar que el fix fue desplegado en el ambiente de integración
2. Re-ejecutar el caso de prueba que originó el defecto
3. Ejecutar los casos relacionados a la misma interfaz
4. Actualizar el estado del ticket de defecto

**Regresión:**

Ante cambios en una interfaz o componente, se ejecutará regresión sobre:

| Evento desencadenante | Alcance de regresión |
|-----------------------|---------------------|
| Cambio en contrato de API | Todos los CPs de esa interfaz + interfaces consumidoras |
| Cambio en módulo compartido (ej: BD, caché) | Todos los CPs de módulos que lo usen |
| Corrección de defecto crítico o alto | CPs de la interfaz afectada + smoke test general |
| Nuevo despliegue al ambiente de integración | Smoke test de interfaces de alta prioridad |

### 5.8. Criterios de Suspensión y Reanudación

#### 5.8.1. Criterios de suspensión

> 📝 *Condiciones bajo las cuales se debe detener la ejecución de pruebas de integración. Continuar ejecutando en estas condiciones produce resultados inválidos y desperdicia recursos. Eliminar esta nota al completar.*

| # | Criterio de suspensión |
|:-:|------------------------|
| S-01 | El ambiente de integración no está disponible o es inestable |
| S-02 | Se detecta un defecto crítico que bloquea múltiples interfaces |
| S-03 | Los datos de prueba están corruptos o incompletos |
| S-04 | Un componente esencial fue modificado sin despliegue al ambiente |
| S-05 | Más del % de los casos ejecutados en el día fallan por el mismo defecto de infraestructura |

#### 5.8.2. Criterios de reanudación

> 📝 *Condiciones que deben cumplirse para que las pruebas puedan retomarse tras una suspensión. Eliminar esta nota al completar.*

| # | Criterio de reanudación | Evidencia requerida |
|:-:|------------------------|---------------------|
| R-01 | Ambiente restaurado y estable | Confirmación de DevOps + smoke test exitoso |
| R-02 | Defecto crítico bloqueante corregido y desplegado | Ticket cerrado + verificación del fix |
| R-03 | Datos de prueba restaurados o regenerados | Validación del dataset por QA |
| R-04 | Componente modificado desplegado correctamente | Confirmación de Dev + smoke test |
| R-05 | Defecto de infraestructura resuelto | Informe de resolución de DevOps |

---

## 6. Actividades y Estimados de Prueba

> 📝 *Planificación del trabajo: qué actividades se realizan, en qué orden, con cuánto esfuerzo y quién las ejecuta. Eliminar esta nota al completar.*

### 6.1. Definición de la Estructura General de Pruebas

> 📝 *Desglosa el proceso de pruebas de integración en fases y actividades concretas. Las fases suelen ser: preparación, diseño, ejecución, cierre. Eliminar esta nota al completar.*

**Fases del proceso:**

| Fase | Actividades | Responsable | Estimado (horas) | Dependencias |
|:----:|-------------|-------------|:----------------:|-------------|
| **1. Preparación** | Análisis de arquitectura e interfaces | QA Lead / Arquitecto | | |
| | Definición de orden de integración | QA Lead | | |
| | Configuración del ambiente | DevOps | | |
| | Implementación de stubs y mocks | Dev / QA | | |
| | Preparación de datos de prueba | QA | | |
| **2. Diseño** | Diseño de casos de prueba por interfaz | QA | | Fase 1 |
| | Revisión de casos con el equipo técnico | QA + Dev | | |
| **3. Ejecución** | Ejecución de pruebas por etapa de integración | QA | | Fase 2 |
| | Reporte y seguimiento de defectos | QA | | |
| | Re-testing de defectos corregidos | QA | | |
| | Pruebas de regresión | QA | | |
| **4. Cierre** | Análisis de métricas y cobertura | QA Lead | | Fase 3 |
| | Elaboración del reporte final | QA Lead | | |
| | Reunión de revisión y aprobación | Equipo completo | | |
| | **Total estimado** | | | |

---

## 7. Personal

> 📝 *Define quiénes participan en las pruebas de integración, sus responsabilidades y si requieren capacitación específica. Eliminar esta nota al completar.*

### 7.1. Roles, Actividades y Responsabilidades

> 📝 *En pruebas de integración es especialmente importante la coordinación entre QA y los distintos equipos de desarrollo responsables de cada componente. Eliminar esta nota al completar.*

| Rol | Nombre | Responsabilidades |
|-----|--------|-------------------|
| QA Lead | | Definir estrategia, coordinar equipo, aprobar casos, elaborar reporte final |
| QA / Tester | | Diseñar y ejecutar casos de prueba, reportar defectos, hacer re-testing |
| Arquitecto / Líder Técnico | | Validar orden de integración, revisar contratos de API, aprobar resultados |
| Desarrollador (por módulo) | | Corregir defectos, implementar stubs si corresponde, notificar despliegues |
| DevOps | | Mantener ambiente de integración, gestionar despliegues, dar soporte de infraestructura |
| Product Owner / PM | | Monitorear avance, aprobar criterios de salida, gestionar bloqueos con stakeholders |

### 7.2. Necesidades de Contratación

> 📝 *Indica si se requiere incorporar personal adicional para cubrir las pruebas de integración: por ejemplo, un QA especialista en automatización de APIs o un ingeniero con conocimiento del sistema legado. Eliminar esta nota al completar.*

| Perfil requerido | Justificación | Cantidad | Fecha requerida |
|-----------------|---------------|:--------:|:---------------:|
| | | | |

### 7.3. Necesidades de Entrenamiento

> 📝 *Identifica si algún miembro del equipo necesita capacitación específica para pruebas de integración: uso de Postman/RestAssured, manejo de WireMock, lectura de logs de integración, etc. Eliminar esta nota al completar.*

| Persona / Rol | Tema de entrenamiento | Modalidad | Fecha estimada |
|---------------|-----------------------|:---------:|:--------------:|
| | Pruebas de API con [herramienta] | Taller / Curso / Autoaprendizaje | |
| | Implementación de stubs con [herramienta] | | |
| | Lectura e interpretación de logs de integración | | |

---

## 8. Cronograma

> 📝 *Fechas concretas para cada fase y actividad del plan. Debe estar alineado con el cronograma general del proyecto y los sprints de desarrollo. Eliminar esta nota al completar.*

| Fase | Actividad | Fecha inicio | Fecha fin | Responsable | Estado |
|:----:|-----------|:------------:|:---------:|-------------|:------:|
| Preparación | Análisis de interfaces | | | | ⬜ Pendiente |
| Preparación | Configuración del ambiente | | | | ⬜ Pendiente |
| Preparación | Implementación de stubs | | | | ⬜ Pendiente |
| Diseño | Diseño de casos de prueba | | | | ⬜ Pendiente |
| Diseño | Revisión de casos | | | | ⬜ Pendiente |
| Ejecución | Etapa 1 de integración | | | | ⬜ Pendiente |
| Ejecución | Etapa 2 de integración | | | | ⬜ Pendiente |
| Ejecución | Etapa N de integración | | | | ⬜ Pendiente |
| Ejecución | Re-testing y regresión | | | | ⬜ Pendiente |
| Cierre | Reporte final | | | | ⬜ Pendiente |
| Cierre | Reunión de aprobación | | | | ⬜ Pendiente |

**Hitos clave:**

| Hito | Fecha estimada | Criterio de cumplimiento |
|------|:--------------:|--------------------------|
| Ambiente de integración listo | | Smoke test exitoso en todas las interfaces |
| Diseño de casos completado | | Revisión aprobada por líder técnico |
| Primera etapa de integración completada | | ≥ % de CPs pasados en etapa 1 |
| Todas las etapas ejecutadas | | 100% de CPs ejecutados |
| Criterios de salida cumplidos | | Aprobación del arquitecto y PM |

---

*Documento generado como plantilla base — completar cada sección y eliminar las notas en itálica antes de publicar.*
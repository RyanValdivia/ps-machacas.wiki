# Informe de Pruebas de Aceptación UAT

## RegistraMe — Sprint 4 (Hito 3)

> **Estándares aplicados:** IEEE 829-2008 (Test Summary Report) + ISO/IEC/IEEE 29119-3:2021 (Test Completion Report)

---

| Campo | Detalle |
|---|---|
| **Proyecto** | RegistraMe — Sistema de Gestión para Ópticas |
| **Documento** | Informe de Resultados de Pruebas de Aceptación (UAT) |
| **Referencia al Plan** | Plan de Pruebas de Aceptación UAT — Sprint 4, v1.0 del 08-07-2026 |
| **Curso** | Pruebas de Software — EPIS-UNSA 2026-A |
| **Sprint** | Sprint 4 / Hito 3 |
| **Responsable de coordinación** | P3 Fabiana Francinet Pacheco Palo (@FabbPP) |
| **Supervisor** | P1 Fernando Garambel Marin (@FernandoGarambelM) |
| **Fecha de ejecución** | 08 de Julio de 2026 |
| **Hora de sesión** | 7:00 pm |
| **Usuario validador** | Cristina Palo Peña |
| **Versión del informe** | 2.0 |

---

## Índice

1. [Identificador del Informe (IEEE 829 §1)](#1-identificador-del-informe)
2. [Resumen Ejecutivo (IEEE 829 §2)](#2-resumen-ejecutivo)
3. [Variaciones Respecto al Plan (IEEE 829 §3)](#3-variaciones-respecto-al-plan)
4. [Evaluación Integral (IEEE 829 §4)](#4-evaluación-integral)
5. [Resumen de Resultados por Escenario (IEEE 829 §5)](#5-resumen-de-resultados-por-escenario)
6. [Resultado por Módulo y Criterios de Aceptación (ISO 29119-3 §A.3)](#6-resultado-por-módulo-y-criterios-de-aceptación)
7. [Incidentes y Defectos Detectados (ISO 29119-3 §A.4)](#7-incidentes-y-defectos-detectados)
8. [Métricas y Cobertura (ISO 29119-3 §A.5)](#8-métricas-y-cobertura)
9. [Resumen de Actividades (IEEE 829 §6)](#9-resumen-de-actividades)
10. [Observaciones Textuales del Usuario (IEEE 829 §V.D)](#10-observaciones-textuales-del-usuario)
11. [Evidencias Recopiladas](#11-evidencias-recopiladas)
12. [Lecciones Aprendidas](#12-lecciones-aprendidas)
13. [Aprobaciones y Firma (IEEE 829 §7)](#13-aprobaciones-y-firma)

---

## 1. Identificador del Informe

| Campo | Valor |
|---|---|
| **ID del informe** | UAT-REGISTRAME-S4-IR-001 |
| **ID del plan de referencia** | UAT-REGISTRAME-S4-PP-001 |
| **Nivel de prueba** | Prueba de Aceptación — UAT (Prueba Beta Formal) |
| **Tipo de informe** | IEEE 829 Test Summary Report / ISO 29119-3 Test Completion Report |

---

## 2. Resumen Ejecutivo

### Objetivo de la sesión

Validar que el sistema **RegistraMe** satisface las necesidades reales del negocio desde la perspectiva del usuario final, respondiendo a la pregunta fundamental de Pressman:

> *"¿Construimos el producto correcto?"*

### Resultado global

| Indicador | Valor |
|---|---|
| **Escenarios ejecutados** | 12 de 12 |
| **Escenarios validados** | 11 de 12 |
| **Escenarios no validados** | 1 de 12 |
| **Umbral mínimo requerido** | 10 de 12 (83.3 %) |
| **Porcentaje de aprobación** | 91.6% |
| **Veredicto UAT** | APROBADO CONDICIONALMENTE (Con Reservas) |

### Módulos evaluados

| Módulo | Escenarios | Validados | Estado |
|---|---|---|---|
| Autenticación | UAT-01, UAT-12 | 100%| COMPLETADO |
| POS y Caja | UAT-02, UAT-03, UAT-04, UAT-06 | 100%| COMPLETADO|
| Pagos y Anulaciones | UAT-05, UAT-11 | 100% | COMPLETADO |
| Inventario | UAT-08 | 100% | COMPLETADO |
| Reportes y Configuración | UAT-07, UAT-09 | 50% | COMPLETADO|
| Integración RENIEC | UAT-10 | 100% | COMPLETADO |

---

## 3. Variaciones Respecto al Plan

La sesión UAT se ejecutó exactamente conforme al Plan de Pruebas de Aceptación v1.0, sin variaciones en alcance, entorno, cronograma ni datos seed. 

---

## 4. Evaluación Integral

### 4.1 Estado general del sistema (IEEE 829 §4)

Durante la sesión UAT el sistema RegistraMe mostró un comportamiento globalmente satisfactorio desde la perspectiva del negocio: las funciones críticas (login, apertura y cierre de caja, registro de ventas, pagos parciales, reportes y bloqueo de accesos) operaron correctamente y permitieron completar los flujos principales sin interrupciones. El usuario valoró positivamente la usabilidad en tareas frecuentes como el inicio de sesión y la emisión de comprobantes; el rendimiento observado fue ágil y no se registraron latencias ni fallos críticos durante la demostración. En términos de confiabilidad, las transacciones y balances se mantuvieron íntegros; sin embargo, se identificaron varias observaciones funcionales y de usabilidad que requieren corrección antes del despliegue final, siendo la más relevante la validación de creación de usuarios (UAT-09), que impidió la aprobación de ese criterio.

### 4.2 Fortalezas identificadas

1. Autenticación y acceso: El inicio de sesión con credenciales funciona de forma consistente y redirige correctamente al dashboard (UAT-01).

2. Flujos de venta y comprobantes: Registro de ventas, procesamiento de pago y emisión de comprobantes operan correctamente en los escenarios probados (UAT-03, UAT-05, UAT-11).

3. Reportes y estabilidad operativa: El dashboard de reportes presenta gráficas actualizadas y el sistema mostró estabilidad durante la ejecución de los flujos críticos (UAT-07, UAT-06).

### 4.3 Áreas de mejora
Tras la observaciones y mejoras explicitas para el usuario final
1. Validación en apertura de caja (UAT-02): Hacer obligatorio que el campo de monto inicial requiera ingreso explícito por parte del usuario y evitar valores por defecto implícitos.
2. Gestión de clientes en ventas (UAT-03): Añadir una opción para registrar/editar cliente inmediatamente después de realizar una venta con cliente genérico, para evitar trabajo administrativo posterior.

3. Campo “Otro” en configuraciones de producto (UAT-04): Permitir que la opción “Otro” acepte texto libre para marca o material, y que ese valor se guarde dinámicamente como nueva opción.

4. Comportamiento del módulo Inventario (UAT-08): Corregir filtros por fecha (añadir orden ascendente/descendente), evitar que la barra de búsqueda se deseleccione tras ingresar una letra y mantener resultados de búsqueda después de actualizar stock.

5. Validación de usuarios duplicados (UAT-09) — prioridad alta: Implementar validación en el formulario de creación de usuarios que detecte correos ya registrados y muestre un mensaje claro antes de guardar; actualmente impide crear usuarios correctamente y provocó el rechazo de este criterio.

6. Trazabilidad de productos en ventas (UAT-11): Incluir el código del producto en el detalle de la venta para permitir verificar rápidamente la devolución de stock y la validez del incremento de inventario.

### 4.4 Riesgos residuales para puesta en producción

Tras la sesión UAT, persisten los siguientes riesgos identificados para la puesta en producción:

| Riesgo | Probabilidad | Impacto | Mitigación sugerida |
|---|---|---|---|
| Falta de validación de correos duplicados al crear usuarios (UAT-09 no aprobado)|Alta | Alto | Implementar validación en el formulario de creación; mostrar mensaje claro antes de guardar |
|Comportamiento inconsistente del módulo Inventario (filtros, búsqueda y pérdida de resultados)| Media | Alto | Corregir lógica de filtros y búsqueda; agregar orden ascendente descendente de atributos|
|Ausencia de código de producto en detalle de venta (dificulta verificación de devoluciones)| Media | Medio| Incluir SKU/código en el detalle de venta; validar trazabilidad en pruebas de devolución y conciliación de stock. |
|Campo monto inicial con valor por defecto al abrir caja (riesgo de error humano)| Media | Medio | Forzar ingreso explícito obligatorio; añadir validación y mensaje de confirmación; prueba de usabilidad.|

---

## 5. Resumen de Resultados por Escenario

### 5.1 Matriz de Validación UAT — Resultados


| ID | Rol | Historia de Usuario | Criterio de Aceptación | Validado | Observaciones del Usuario | Sugerencias/Mejoras |
|----|-----|---------------------|------------------------|----------|---------------------------|---------------------|
| **UAT-01** | Vendedor | Quiere iniciar sesión | Login con credenciales válidas redirige al Dashboard | ✅ | Ninguna | Acelerar respuesta de inicio de sesión |
| **UAT-02** | Cajero | Quiere abrir caja | Abrir caja con monto inicial habilita el POS | ✅ | Ninguna | Que siempre sea obligatorio ingresar el monto inicial sin valor por defecto |
| **UAT-03** | Vendedor | Registrar venta de monturas | Carrito + pago + comprobante | ✅ | Ninguna | Agregar opción de registro de cliente después de venta con cliente genérico |
| **UAT-04** | Vendedor | Venta con lunas personalizadas | Precio dinámico por características de luna | ✅ | Ninguna | Agregar opción “Otro” con texto libre para marca/material nuevo |
| **UAT-05** | Vendedor | Registrar pagos parciales | Saldo pendiente calculado correctamente | ✅ | Ninguna | — |
| **UAT-06** | Cajero | Cierre de caja al final del turno | Balance: monto esperado vs declarado | ✅ | Ninguna | — |
| **UAT-07** | Gerente | Ver reportes de ventas | Dashboard con gráficas actualizadas | ✅ | Ninguna | — |
| **UAT-08** | Logística | Gestionar inventario | CRUD productos con stock en tiempo real | ✅ | Ninguna | Filtro extra asc/desc por fecha de ingreso; barra de búsqueda se deselecciona; al agregar stock se pierde resultado |
| **UAT-09** | Gerente | Gestionar usuarios | CRUD usuarios con roles y niveles | ❌ | “No se puede crear usuarios con el mismo correo. Debe mencionarse explícitamente en el formulario antes de guardar.” | Validar unicidad de correo antes de guardar |
| **UAT-10** | Vendedor | Consultar cliente por DNI | Autocompletado de datos desde RENIEC | ✅ | Ninguna | — |
| **UAT-11** | Vendedor | Anular venta errónea | Devolución de stock + estado ANULADO | ✅ | Ninguna | Mostrar código de producto en detalle de venta para verificar stock |
| **UAT-12** | Gerente | Impedir accesos no autorizados | Vendedor bloqueado en /settings | ✅ | Ninguna | — |

### 5.2 Leyenda

| Símbolo | Significado |
|---|---|
| ✅ | Criterio validado — el usuario confirma que cumple sus expectativas de negocio |
| ❌ | Criterio no validado — se detectó un defecto o el comportamiento no satisface al usuario |

## 6. Resultado por Módulo y Criterios de Aceptación

### 6.1 Verificación de criterios mínimos

| Módulo | Criterio mínimo | Escenarios | Resultado | ¿Cumple el mínimo? |
|---|---|---|---|---|
| Autenticación | UAT-01 y UAT-12 obligatorios | UAT-01, UAT-12 | Ejecutado | SI |
| POS y Caja | Al menos UAT-02, UAT-03 y UAT-06 | UAT-02, UAT-03, UAT-04, UAT-06 | Ejecutado |SI |
| Inventario | UAT-08 obligatorio | UAT-08 | Ejecutado| SI |
| Pagos y Anulaciones | Al menos UAT-05 o UAT-11 | UAT-05, UAT-11 | Ejecutado con Observaciones |SI|

### 6.2 Veredicto por módulo


| Módulo | Veredicto | Justificación |
|--------|-----------|---------------|
| Autenticación | Aceptado | El login funciona correctamente (UAT-01). Sin embargo, la creación de usuarios no es intuitiva y presenta problemas de validación de correos duplicados (UAT-09). Se acepta el módulo de autenticación básica, pero se requiere mejora en la gestión de usuarios. |
| POS y Caja | Aceptado | Las funciones de apertura y cierre de caja (UAT-02, UAT-06) se validaron correctamente. Se recomienda que el monto inicial sea obligatorio y explícito para mayor control. |
| Pagos y Anulaciones | Aceptado | Los pagos parciales (UAT-05) y la anulación de ventas (UAT-11) funcionan. Se sugiere mejorar la visibilidad del código de producto en el detalle de venta para verificar stock al anular. |
| Inventario | Aceptado | El CRUD de productos y stock en tiempo real (UAT-08) funciona. Se requiere optimizar la búsqueda (no debe reiniciarse al agregar/eliminar stock) y añadir filtros por fecha de ingreso. |
| Reportes y Configuración | No aceptado | Los reportes funcionan (UAT-07), pero la gestión de usuarios (UAT-09) presenta defectos críticos: no se valida la unicidad de correos y la interfaz no advierte al usuario antes de guardar. |
| Integración RENIEC | Aceptado | La consulta de clientes por DNI (UAT-10) funciona correctamente, autocompletando los datos desde RENIEC sin observaciones. |

### 6.3 Veredicto global

| Condición | Estado |
|---|---|
| Mínimo 10 de 12 criterios validados (≥ 83.3 %) | SI |
| Todos los criterios obligatorios cumplidos (UAT-01, UAT-02, UAT-03, UAT-06, UAT-08, UAT-12) | SI |
| **Veredicto final UAT** | APROBADO CONDICIONALMENTE (Con Reservas)   |

---

## 7. Incidentes y Defectos Detectados

| ID Incidente | UAT asociado | Severidad | Descripción | Pasos para reproducir | Comportamiento esperado | Comportamiento observado | Estado |
|--------------|--------------|-----------|-------------|-----------------------|-------------------------|--------------------------|--------|
| INC-001 | UAT-09 (Gerente gestiona usuarios) | Media | El sistema permite intentar crear usuarios con correos duplicados sin validación previa | 1. Ir a Configuración → Usuarios 2. Crear un usuario nuevo con un correo ya registrado 3. Guardar | El sistema debería validar la unicidad del correo y mostrar un mensaje de error antes de guardar | El sistema guarda el intento y muestra error solo después, sin advertencia clara en el formulario | Abierto |


**Total de incidentes detectados:** 1


## 8. Métricas y Cobertura

### 8.1 Cobertura de escenarios

| Métrica | Valor |
|---|---|
| Escenarios planificados | 12 |
| Escenarios ejecutados | 12 |
| Escenarios no ejecutados | 0 |
| Escenarios validados | 11 |
| Escenarios no validados | 1 (UAT-09) |
| Porcentaje de ejecución | 100% |
| Porcentaje de validación | 91.6% |

### 8.2 Cobertura por roles de usuario

| Rol | Escenarios asignados | Ejecutados | Validados |
|---|---|---|---|
| Vendedor | UAT-01, UAT-03, UAT-04, UAT-05, UAT-10, UAT-11 | 6/6 (100%) | 6/6 (100%) |
| Cajero | UAT-02, UAT-06 | 2/2 (100%) | 2/2 (100%) |
| Gerente | UAT-07, UAT-09, UAT-12 | 3/3 (100%) | 2/3 (66.7%) |
| Logística | UAT-08 | 1/1 (100%) | 1/1 (100%) |

### 8.3 Duración de la sesión

| Indicador | Valor |
|---|---|
| Duración planificada | 60 minutos |
| Duración real | 70 minutos |
| Desviación | 10 minutos |

---

## 9. Resumen de Actividades

### 9.1 Cronología de la sesión

| Hora | Actividad | Responsable | Observaciones |
|---|---|---|---|
| 7:00| Verificación del entorno y datos seed | P3 | - |
| 8:00 pm| Inicio de grabación de pantalla | P3 | - |
| 8:05 pm | Bienvenida al usuario y explicación del propósito | P3 |-|
| 8:08 pm | Ejecución UAT-01 a UAT-04 | Usuario externo | Comentarios y mejoras de procesos relacionados a los escenarios registrados. |
| 8:50 pm | Ejecución UAT-05 a UAT-08 | Usuario externo | Comentarios y mejoras de procesos relacionados a los escenarios registrados.|
| 9:30 pm | Ejecución UAT-09 a UAT-12 | Usuario externo | Comentarios y mejoras de procesos relacionados a los escenarios registrados.|
| 10:00pm | Cierre de sesión y solicitud de confirmación escrita | P3 | - |
| 10:05 | Fin de grabación | P3 | - |

### 9.2 Recursos participantes

| Rol | Nombre | Participación |
|---|---|---|
| Usuario validador (externo) | Cristina Palo Peña | Ejecutó los 12 escenarios |
| Coordinador UAT (P3) | Fabiana Francinet Pacheco Palo | Observó, registró y documento |
| Supervisor (P1) | Fernando Garambel Marin | Supervisó la sesión |

### 9.3 Herramientas utilizadas

| Herramienta | Propósito |
|---|---|
|  Zoom Meetings | Compartición de pantalla y grabación |
| Google Sheets | Registro de resultados en tiempo real |
| Navegador web | Brave |
| Sistema operativo del usuario | Windows 11 |

El sistema fue desplegado en un servidor temporal (VPS/Ngrok) y la usuaria accedió a través de su propia computadora e interactuó directamente con la plataforma, cumpliendo con los criterios formales de una Prueba Beta.

---

## 10. Observaciones Textuales del Usuario

### 10.1 Comentarios por escenario

| UAT | Comentario textual del usuario |
|-----|--------------------------------|
| UAT-01 | Tiempo de retraso al iniciar en el entorno de aplicación de escritorio. Se sugiere optimizar el tiempo de carga para que el acceso al Dashboard sea más rápido. |
| UAT-02 | Que siempre sea obligatorio poner la cantidad explícita para abrir la caja sin un valor por defecto, evitando errores de control de efectivo. |
| UAT-03 | Se requiere agregar una opción en la sección de ventas para registrar datos del cliente después de una venta realizada con cliente genérico, de modo que pueda convertirse en cliente formal en el módulo de clientes/recetas. |
| UAT-04 | Se solicita que la opción “Otro” en las lunas personalizadas permita ingresar texto libre (marca o material nuevo) de forma dinámica, para mayor flexibilidad en la configuración. |
| UAT-05 | El cálculo de pagos parciales funciona, pero se recomienda mostrar un mensaje más claro al usuario indicando el saldo pendiente y la fecha límite de pago. |
| UAT-06 | El cierre de caja funciona, pero se sugiere que el sistema muestre un resumen más detallado con desglose por tipo de pago (efectivo, tarjeta, etc.) para mayor control. |
| UAT-07 | Los reportes se muestran correctamente, aunque el usuario considera útil poder exportar las gráficas y datos en formato Excel/PDF para análisis externo. |
| UAT-08 | El módulo de inventario funciona, pero la barra de búsqueda se deselecciona tras escribir una letra y al agregar stock se pierde el resultado de búsqueda. Se solicita además un filtro ascendente/descendente por fecha de ingreso. |
| UAT-09 | No se puede crear usuarios con el mismo correo. El sistema debería validar la unicidad antes de guardar y mostrar un mensaje claro en el formulario. La creación de usuarios no es intuitiva. |
| UAT-10 | La consulta por DNI funciona correctamente y autocompleta los datos desde RENIEC sin observaciones. |
| UAT-11 | La anulación devuelve el stock, pero no se puede verificar rápidamente la validez del incremento porque no aparece el código del producto en el detalle de la venta. Se solicita mostrarlo para trazabilidad. |
| UAT-12 | El sistema bloquea correctamente accesos no autorizados. No se reportaron observaciones adicionales. |


### 10.2 Comentarios generales del usuario al finalizar la sesión

El usuario manifestó que el sistema **RegistraMe** resulta muy útil para la operación diaria y cumple con los objetivos funcionales planteados. Señaló que todas las funciones críticas (login, caja, ventas, reportes, inventario y consultas RENIEC) se ejecutaron correctamente y que el sistema es técnicamente estable. Las observaciones realizadas corresponden principalmente a mejoras de usabilidad que surgieron tras un uso prolongado, orientadas a hacer la experiencia más cómoda y eficiente para el negocio.

En términos generales, el usuario destacó la **utilidad del sistema para la gestión comercial**, valorando la rapidez en los procesos y la integración con RENIEC. Como sugerencia global, indicó que sería conveniente optimizar la creación de usuarios (validación de correos duplicados y mayor claridad en la interfaz), mejorar la trazabilidad en inventario y ventas (mostrar códigos de producto y mantener resultados de búsqueda), y añadir opciones más flexibles en la configuración de ventas con clientes genéricos y productos personalizados. A pesar de estas recomendaciones, el usuario concluyó que el sistema es funcional y confiable para su operación.

---

## 11. Evidencias Recopiladas

### 11.1 Lista de evidencias

| ID Evidencia | Tipo | Descripción | Ubicación / Enlace | Responsable |
|---|---|---|---|---|
| EVID-001 | Video | Grabación completa de la sesión UAT | [Click para ver Grabación](https://drive.google.com/drive/folders/1uj8C6r0Z-2S_vp4x-ALkp0GH5-1BQpif?usp=sharing)  | P3 |
| EVID-002 | Imagen | Screenshot — UAT-01: Login exitoso | ![image](https://hackmd.io/_uploads/SkyoSIamzg.png)| P3 |
| EVID-003 | Imagen | Screenshot — UAT-02: Apertura de caja | ![image](https://hackmd.io/_uploads/S1U7IUamfg.png)| P3 |
| EVID-004 | Imagen | Screenshot — UAT-03: Venta de montura | ![image](https://hackmd.io/_uploads/SkqXP8pmze.png) | P3 |
| EVID-005 | Imagen | Screenshot — UAT-04: Venta con luna personalizada |![image](https://hackmd.io/_uploads/rJKtDUTXfg.png) | P3 |
| EVID-006 | Imagen | Screenshot — UAT-05: Pago parcial | ![image](https://hackmd.io/_uploads/HyfDOLaXzl.png)| P3 |
| EVID-007 | Imagen | Screenshot — UAT-06: Cierre de caja | ![image](https://hackmd.io/_uploads/BJLiu8TQze.png) | P3 |
| EVID-008 | Imagen | Screenshot — UAT-07: Dashboard de reportes | ![image](https://hackmd.io/_uploads/H1gZYUTmfg.png) | P3 |
| EVID-009 | Imagen | Screenshot — UAT-08: Gestión de inventario | ![image](https://hackmd.io/_uploads/rJpmYUTmMe.png) | P3 |
| EVID-010 | Imagen | Screenshot — UAT-09: Gestión de usuarios | ![image](https://hackmd.io/_uploads/SJPtKUpXGx.png) | P3 |
| EVID-011 | Imagen | Screenshot — UAT-10: Consulta RENIEC | ![image](https://hackmd.io/_uploads/H1MUAY54fl.png) | P3 |
| EVID-012 | Imagen | Screenshot — UAT-11: Anulación de venta | ![image](https://hackmd.io/_uploads/Sycgs8amMg.png) | P3 |
| EVID-013 | Imagen | Screenshot — UAT-12: Acceso restringido | ![image](https://hackmd.io/_uploads/HkTGj86Xzl.png) | P3 |
| EVID-014 | Documento | Confirmación escrita del usuario (WhatsApp / correo) | ![image](https://hackmd.io/_uploads/ry-UoU6Xfe.png) | P3 |

Nota: En estricto apego a las normativas de Privacidad de Datos (PII), el documento de identidad en EVID-011 ha sido censurado.

### 11.2 Estado de recopilación

| Tipo de evidencia | Planificado | Recopilado | Pendiente |
|---|---|---|---|
| Video de la sesión | 1 | ✅ | No |
| Screenshots por escenario | 12 | ✅| No|
| Confirmación escrita del usuario | 1 |✅|  No|


## 12. Lecciones Aprendidas

1. **Separar ejecución de validación en las métricas.** Todos los escenarios UAT se ejecutaron (12/12), pero uno no fue validado por el usuario (UAT-09). Registrar por separado *ejecutados* y *validados* evita confundir cobertura de prueba con aprobación de negocio.

2. **Involucrar al usuario real desde el diseño de escenarios.** Los comentarios más valiosos (monto obligatorio en apertura de caja, trazabilidad de productos en ventas, búsqueda en inventario) surgieron durante el uso prolongado, no en pruebas técnicas previas.

3. **Validar formularios administrativos con datos duplicados.** UAT-09 demostró que la ausencia de validación anticipada de correos duplicados genera rechazo del criterio y frustración en el usuario; conviene incluir estas reglas en casos de prueba funcionales antes del UAT.

4. **Grabación y evidencias desde el inicio.** Mantener video, capturas por escenario y registro en tiempo real (Google Sheets) facilitó la trazabilidad y la redacción del informe sin depender de la memoria posterior.

5. **Despliegue remoto accesible para el validador.** El acceso vía VPS/Ngrok permitió que la usuaria interactuara desde su propio entorno (Windows 11, Brave), cumpliendo el espíritu de una prueba beta formal sin instalaciones locales complejas.

---

## 13. Aprobaciones y Firma

### 13.1 Definition of Done — Verificación final

| Criterio | Estado |
|---|---|
| Sesión UAT ejecutada con el usuario externo real |✅ |
| Video de la sesión guardado | ✅ |
| Capturas de pantalla de cada escenario validado (12/12) |✅ |
| Matriz UAT completada con resultados reales (✅ o ❌ por criterio) | ✅ |
| Confirmación escrita del usuario recibida | ✅ |
| Sección IEEE §V.D redactada con resultados y observaciones |✅|
| Informe revisado por el supervisor (P1) | ✅ |

### 13.2 Confirmación escrita del usuario


> Yo, Cristina Melchora Palo Peña confirmo haber participado en la sesión de validación del sistema RegistraMe el día 08/07/2026 y valido que los criterios marcados como aprobados en la Matriz UAT cumplen con mis expectativas de negocio.		
<div style="text-align:center;">
  <img src="https://hackmd.io/_uploads/BJuMwuamMx.png" width="200">
</div>






					
							
### 13.3 Firmas

| Rol | Nombre | Firma / Visto Bueno | Fecha |
|---|---|---|---|
| **Coordinador UAT (P3)** | Fabiana Francinet Pacheco Palo | ![image](https://hackmd.io/_uploads/SkSZLa3mMg.png)| 08/07/26 |
| **Supervisor (P1)** | Fernando Garambel Marin | ![image](https://hackmd.io/_uploads/HJiM8p3mMe.png)| 08/07/26|
| **Usuario validador** | Cristina Palo Peña|![image](https://hackmd.io/_uploads/BytASpnXfl.png)|08/07/26|

 Firma Digital
 https://docs.google.com/spreadsheets/d/12vB3a3kqhhW5SvPnvoOKWkYpsqBtn8CTZTW0u7tYGhs/edit?usp=sharing
 
![image](https://hackmd.io/_uploads/HyXfMBaXGe.png)
---



## Anexos

### Anexo A — Datos seed utilizados

| Dato | Valor utilizado | ¿Funcionó correctamente? |
|---|---|---|
| Usuario gerente | `admin` / `202309` | SI |
| Usuario vendedor | `usuario` / `1234567 |SI |
| Producto de prueba | "PEGASUS" — montura en stock | SI |
| Caja disponible | 33 | SI |
| DNI de prueba | 29****** | SI |


*Nota: En estricto apego a las normativas de Privacidad de Datos (PII), el documento de identidad ha sido ofuscado en este documento público.*


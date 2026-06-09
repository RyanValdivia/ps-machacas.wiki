# Informe de Ejecución de Casos de Prueba Funcionales

---

## Índice

1. [Introducción](#1-introducción)
   - 1.1. [Propósito](#11-propósito)
   - 1.2. [Alcance](#12-alcance)
   - 1.3. [Referencias](#13-referencias)
   - 1.4. [Glosario](#14-glosario)
2. [Entorno de Pruebas](#2-entorno-de-pruebas)
   - 2.1. [Configuración](#21-configuración)
   - 2.2. [Limitaciones](#22-limitaciones)
3. [Resultados de Ejecución](#3-resultados-de-ejecución)
   - 3.1. [Resumen General](#31-resumen-general)
   - 3.2. [Detalles de Ejecución](#32-detalles-de-ejecución)
     - 3.2.1. [Solicitud de una cuenta de instructor](#321-solicitud-de-una-cuenta-de-instructor)
     - 3.2.2. [Recuperación de enlaces de sesiones para estudiantes](#322-recuperación-de-enlaces-de-sesiones-para-estudiantes)
     - 3.2.3. [Añadir múltiples instructores](#323-añadir-múltiples-instructores)
     - 3.2.4. [Añadir un nuevo instructor individual](#324-añadir-un-nuevo-instructor-individual)
     - 3.2.5. [Editar solicitud de cuenta](#325-editar-solicitud-de-cuenta)
     - 3.2.6. [Búsqueda](#326-búsqueda)
     - 3.2.7. [Añadir nueva notificación](#327-añadir-nueva-notificación)
     - 3.2.8. [Editar una notificación](#328-editar-una-notificación)
     - 3.2.9. [Consulta de logs](#329-consulta-de-logs)
     - 3.2.10. [Consulta de filtros avanzados de logs](#3210-consulta-de-filtros-avanzados-de-logs)
     - 3.2.11. [Consulta de estadísticas de uso](#3211-consulta-de-estadísticas-de-uso)
     - 3.2.12. [Buscar estudiantes](#3212-buscar-estudiantes)
     - 3.2.13. [Añadir nuevo curso](#3213-añadir-nuevo-curso)
     - 3.2.14. [Añadir sesiones de retroalimentación](#3214-añadir-sesiones-de-retroalimentación)
     - 3.2.15. [Editar sesiones de retroalimentación](#3215-editar-sesiones-de-retroalimentación)
     - 3.2.16. [Añadir pregunta a sesión de retroalimentación](#3216-añadir-pregunta-a-sesión-de-retroalimentación)
     - 3.2.17. [Suscribir estudiantes a sesión de retroalimentación](#3217-suscribir-estudiantes-a-sesión-de-retroalimentación)
     - 3.2.18. [Editar estudiantes — modo Instructor](#3218-editar-estudiantes--modo-instructor)
     - 3.2.19. [Editar masivamente estudiantes](#3219-editar-masivamente-estudiantes)
     - 3.2.20. [Enviar respuesta — modo Estudiante](#3220-enviar-respuesta--modo-estudiante)
     - 3.2.21. [Editar respuesta — modo Estudiante](#3221-editar-respuesta--modo-estudiante)
4. [Cobertura](#4-cobertura)
   - 4.1. [Ejecuciones Manuales](#41-ejecuciones-manuales)
   - 4.2. [Matriz de Trazabilidad](#42-matriz-de-trazabilidad)
5. [Conclusiones y Recomendaciones](#5-conclusiones-y-recomendaciones)
   - 5.1. [Conclusiones](#51-conclusiones)
   - 5.2. [Recomendaciones](#52-recomendaciones)
6. [Anexos](#6-anexos)

---

## 1. Introducción

> 📝 *Presenta el documento: proyecto al que pertenece, versión del sistema evaluado, quién lo elaboró y en qué fecha. Eliminar esta nota al completar.*

**Proyecto:** [Nombre del proyecto]  
**Versión evaluada:** [X.X.X]  
**Fecha de elaboración:** [DD/MM/AAAA]  
**Elaborado por:** [Nombre / equipo]  

### 1.1. Propósito

> 📝 *Explica que este informe documenta los resultados de la ejecución de los casos de prueba funcionales definidos en el informe de diseño. Su objetivo es evidenciar el comportamiento real del sistema frente a los requisitos funcionales y registrar los defectos encontrados. Eliminar esta nota al completar.*

### 1.2. Alcance

> 📝 *Indica qué módulos y funcionalidades fueron evaluadas en esta iteración de pruebas, el rol de usuario bajo el que se ejecutaron (administrador, instructor, estudiante) y qué queda fuera de este informe. Eliminar esta nota al completar.*

**Dentro del alcance:**
-

**Fuera del alcance:**
-

### 1.3. Referencias

> 📝 *Lista los documentos relacionados con este informe: informe de diseño de casos de prueba, plan de pruebas, especificación de requisitos, etc. Eliminar esta nota al completar.*

| # | Documento | Versión | Enlace |
|---|-----------|:-------:|--------|
| 1 | Informe de Diseño de Casos de Prueba Funcionales | | |
| 2 | Plan de Pruebas | | |
| 3 | Especificación de Requisitos Funcionales | | |

### 1.4. Glosario

> 📝 *Define los términos usados en el informe para garantizar un lenguaje común. Eliminar esta nota al completar.*

| Término | Definición |
|---------|------------|
| CP | Caso de Prueba |
| RF | Requisito Funcional |
| ✅ Pasa | El resultado obtenido coincide con el resultado esperado |
| ❌ Falla | El resultado obtenido difiere del resultado esperado |
| ⏸️ Bloqueado | No se puede ejecutar por una dependencia o defecto previo |
| ⬜ Pendiente | Aún no ejecutado |
| Defecto | Desviación del comportamiento esperado del sistema |

---

## 2. Entorno de Pruebas

> 📝 *Describe las condiciones técnicas bajo las que se ejecutaron las pruebas. Es importante para que los resultados sean reproducibles y para contextualizar las limitaciones encontradas. Eliminar esta nota al completar.*

### 2.1. Configuración

> 📝 *Detalla el hardware, sistema operativo, navegador, versión del sistema bajo prueba y cualquier dato de configuración relevante. Eliminar esta nota al completar.*

**Sistema bajo prueba:**

| Elemento | Detalle |
|----------|---------|
| Nombre del sistema | |
| Versión / Build | |
| URL de acceso | |
| Rama / Commit | |

**Equipo de pruebas:**

| Elemento | Detalle |
|----------|---------|
| Sistema operativo | |
| Navegador y versión | |
| Resolución de pantalla | |
| Dispositivo | |

**Usuarios de prueba utilizados:**

| Rol | Usuario | Observaciones |
|-----|---------|---------------|
| Administrador | | |
| Instructor | | |
| Estudiante | | |

### 2.2. Limitaciones

> 📝 *Registra cualquier restricción que haya condicionado la ejecución: ambiente inestable, datos incompletos, funcionalidades aún en desarrollo, accesos no disponibles, etc. Estas limitaciones justifican casos bloqueados o pendientes. Eliminar esta nota al completar.*

| # | Limitación | Impacto | Casos afectados |
|---|------------|---------|-----------------|
| L-01 | | | |
| L-02 | | | |

---

## 3. Resultados de Ejecución

### 3.1. Resumen General

> 📝 *Tabla consolidada de resultados. Completar una vez ejecutados todos los casos. Puede usarse para reportar avance parcial en cada ciclo de pruebas. Eliminar esta nota al completar.*

**Resumen por estado:**

| Estado | Cantidad | % del total |
|--------|:--------:|:-----------:|
| ✅ Pasa | | |
| ❌ Falla | | |
| ⏸️ Bloqueado | | |
| ⬜ Pendiente | | |
| **Total** | | 100% |

**Resumen por funcionalidad:**

| # | Funcionalidad | Total CPs | ✅ Pasa | ❌ Falla | ⏸️ Bloq. | ⬜ Pend. | % Éxito |
|:-:|---------------|:---------:|:------:|:-------:|:-------:|:-------:|:-------:|
| 1 | Solicitud de cuenta de instructor | | | | | | |
| 2 | Recuperación de enlaces de sesiones | | | | | | |
| 3 | Añadir múltiples instructores | | | | | | |
| 4 | Añadir instructor individual | | | | | | |
| 5 | Editar solicitud de cuenta | | | | | | |
| 6 | Búsqueda | | | | | | |
| 7 | Añadir nueva notificación | | | | | | |
| 8 | Editar una notificación | | | | | | |
| 9 | Consulta de logs | | | | | | |
| 10 | Filtros avanzados de logs | | | | | | |
| 11 | Estadísticas de uso | | | | | | |
| 12 | Buscar estudiantes | | | | | | |
| 13 | Añadir nuevo curso | | | | | | |
| 14 | Añadir sesiones de retroalimentación | | | | | | |
| 15 | Editar sesiones de retroalimentación | | | | | | |
| 16 | Añadir pregunta a sesión | | | | | | |
| 17 | Suscribir estudiantes a sesión | | | | | | |
| 18 | Editar estudiantes (Instructor) | | | | | | |
| 19 | Editar masivamente estudiantes | | | | | | |
| 20 | Enviar respuesta (Estudiante) | | | | | | |
| 21 | Editar respuesta (Estudiante) | | | | | | |
| | **TOTAL** | | | | | | |

---

### 3.2. Detalles de Ejecución

> 📝 *Cada subsección corresponde a una funcionalidad. Registra el resultado real obtenido en cada caso de prueba. Las columnas "Resultado obtenido", "Estado" y "Defecto" se completan durante/después de la ejecución. Eliminar esta nota al completar.*

**Estructura de la tabla de ejecución:**

| Campo | Descripción |
|-------|-------------|
| **ID CP** | Identificador del caso (del informe de diseño) |
| **Nombre** | Descripción breve del escenario |
| **Precondiciones** | Estado requerido antes de ejecutar |
| **Datos de entrada** | Valores usados durante la ejecución |
| **Resultado esperado** | Comportamiento correcto definido en el diseño |
| **Resultado obtenido** | Comportamiento real observado al ejecutar |
| **Estado** | ✅ / ❌ / ⏸️ / ⬜ |
| **ID Defecto** | Referencia al ticket de bug (si aplica) |
| **Ejecutado por** | Nombre del tester |
| **Fecha** | Fecha de ejecución |

---

#### 3.2.1. Solicitud de una cuenta de instructor

> 📝 *Cubre el flujo de solicitud de registro de un nuevo instructor: formulario, validaciones, envío y confirmación. Incluir casos válidos, inválidos y límite. Eliminar esta nota al completar.*

**Requisito(s) asociado(s):** RF-XXX  
**Rol de usuario:** Público / No autenticado

| ID CP | Nombre | Precondiciones | Datos de entrada | Resultado esperado | Resultado obtenido | Estado | ID Defecto | Ejecutado por | Fecha |
|:-----:|--------|----------------|-----------------|-------------------|-------------------|:------:|:----------:|:-------------:|:-----:|
| CP-XXX-01 | | | | | | ⬜ | | | |
| CP-XXX-02 | | | | | | ⬜ | | | |

**Defectos encontrados:**

| ID Defecto | Descripción | Severidad | Estado |
|:----------:|-------------|:---------:|:------:|
| | | Alta / Media / Baja | Abierto / Cerrado |

---

#### 3.2.2. Recuperación de enlaces de sesiones para estudiantes

> 📝 *Cubre el flujo mediante el cual un estudiante recupera el enlace de acceso a una sesión de retroalimentación. Eliminar esta nota al completar.*

**Requisito(s) asociado(s):** RF-XXX  
**Rol de usuario:** Estudiante

| ID CP | Nombre | Precondiciones | Datos de entrada | Resultado esperado | Resultado obtenido | Estado | ID Defecto | Ejecutado por | Fecha |
|:-----:|--------|----------------|-----------------|-------------------|-------------------|:------:|:----------:|:-------------:|:-----:|
| CP-XXX-01 | | | | | | ⬜ | | | |

**Defectos encontrados:**

| ID Defecto | Descripción | Severidad | Estado |
|:----------:|-------------|:---------:|:------:|
| | | | |

---

#### 3.2.3. Añadir múltiples instructores

> 📝 *Cubre la carga masiva de instructores (por archivo o importación). Incluir validaciones de formato, duplicados y límites de carga. Eliminar esta nota al completar.*

**Requisito(s) asociado(s):** RF-XXX  
**Rol de usuario:** Administrador

| ID CP | Nombre | Precondiciones | Datos de entrada | Resultado esperado | Resultado obtenido | Estado | ID Defecto | Ejecutado por | Fecha |
|:-----:|--------|----------------|-----------------|-------------------|-------------------|:------:|:----------:|:-------------:|:-----:|
| CP-XXX-01 | | | | | | ⬜ | | | |

**Defectos encontrados:**

| ID Defecto | Descripción | Severidad | Estado |
|:----------:|-------------|:---------:|:------:|
| | | | |

---

#### 3.2.4. Añadir un nuevo instructor individual

> 📝 *Cubre el registro manual de un único instructor: validaciones de campos obligatorios, formato de correo, duplicados y confirmación de creación. Eliminar esta nota al completar.*

**Requisito(s) asociado(s):** RF-XXX  
**Rol de usuario:** Administrador

| ID CP | Nombre | Precondiciones | Datos de entrada | Resultado esperado | Resultado obtenido | Estado | ID Defecto | Ejecutado por | Fecha |
|:-----:|--------|----------------|-----------------|-------------------|-------------------|:------:|:----------:|:-------------:|:-----:|
| CP-XXX-01 | | | | | | ⬜ | | | |

**Defectos encontrados:**

| ID Defecto | Descripción | Severidad | Estado |
|:----------:|-------------|:---------:|:------:|
| | | | |

---

#### 3.2.5. Editar solicitud de cuenta

> 📝 *Cubre la modificación de una solicitud de cuenta existente: qué campos son editables, validaciones al actualizar y confirmación de cambios. Eliminar esta nota al completar.*

**Requisito(s) asociado(s):** RF-XXX  
**Rol de usuario:** Administrador / Instructor

| ID CP | Nombre | Precondiciones | Datos de entrada | Resultado esperado | Resultado obtenido | Estado | ID Defecto | Ejecutado por | Fecha |
|:-----:|--------|----------------|-----------------|-------------------|-------------------|:------:|:----------:|:-------------:|:-----:|
| CP-XXX-01 | | | | | | ⬜ | | | |

**Defectos encontrados:**

| ID Defecto | Descripción | Severidad | Estado |
|:----------:|-------------|:---------:|:------:|
| | | | |

---

#### 3.2.6. Búsqueda

> 📝 *Cubre la funcionalidad de búsqueda general del sistema: búsqueda por distintos criterios, resultados vacíos, caracteres especiales, sensibilidad a mayúsculas, etc. Eliminar esta nota al completar.*

**Requisito(s) asociado(s):** RF-XXX  
**Rol de usuario:** Administrador / Instructor

| ID CP | Nombre | Precondiciones | Datos de entrada | Resultado esperado | Resultado obtenido | Estado | ID Defecto | Ejecutado por | Fecha |
|:-----:|--------|----------------|-----------------|-------------------|-------------------|:------:|:----------:|:-------------:|:-----:|
| CP-XXX-01 | | | | | | ⬜ | | | |

**Defectos encontrados:**

| ID Defecto | Descripción | Severidad | Estado |
|:----------:|-------------|:---------:|:------:|
| | | | |

---

#### 3.2.7. Añadir nueva notificación

> 📝 *Cubre la creación de notificaciones: campos obligatorios, tipos de notificación disponibles, programación de envío y validaciones. Eliminar esta nota al completar.*

**Requisito(s) asociado(s):** RF-XXX  
**Rol de usuario:** Administrador

| ID CP | Nombre | Precondiciones | Datos de entrada | Resultado esperado | Resultado obtenido | Estado | ID Defecto | Ejecutado por | Fecha |
|:-----:|--------|----------------|-----------------|-------------------|-------------------|:------:|:----------:|:-------------:|:-----:|
| CP-XXX-01 | | | | | | ⬜ | | | |

**Defectos encontrados:**

| ID Defecto | Descripción | Severidad | Estado |
|:----------:|-------------|:---------:|:------:|
| | | | |

---

#### 3.2.8. Editar una notificación

> 📝 *Cubre la modificación de una notificación existente: restricciones de edición según estado (enviada, programada, borrador) y validaciones al guardar. Eliminar esta nota al completar.*

**Requisito(s) asociado(s):** RF-XXX  
**Rol de usuario:** Administrador

| ID CP | Nombre | Precondiciones | Datos de entrada | Resultado esperado | Resultado obtenido | Estado | ID Defecto | Ejecutado por | Fecha |
|:-----:|--------|----------------|-----------------|-------------------|-------------------|:------:|:----------:|:-------------:|:-----:|
| CP-XXX-01 | | | | | | ⬜ | | | |

**Defectos encontrados:**

| ID Defecto | Descripción | Severidad | Estado |
|:----------:|-------------|:---------:|:------:|
| | | | |

---

#### 3.2.9. Consulta de logs

> 📝 *Cubre la visualización del registro de actividad del sistema: paginación, ordenamiento, acceso según rol y consistencia de los datos mostrados. Eliminar esta nota al completar.*

**Requisito(s) asociado(s):** RF-XXX  
**Rol de usuario:** Administrador

| ID CP | Nombre | Precondiciones | Datos de entrada | Resultado esperado | Resultado obtenido | Estado | ID Defecto | Ejecutado por | Fecha |
|:-----:|--------|----------------|-----------------|-------------------|-------------------|:------:|:----------:|:-------------:|:-----:|
| CP-XXX-01 | | | | | | ⬜ | | | |

**Defectos encontrados:**

| ID Defecto | Descripción | Severidad | Estado |
|:----------:|-------------|:---------:|:------:|
| | | | |

---

#### 3.2.10. Consulta de filtros avanzados de logs

> 📝 *Cubre la aplicación de filtros combinados sobre los logs: por fecha, usuario, tipo de acción, módulo, etc. Incluir combinaciones válidas e inválidas. Eliminar esta nota al completar.*

**Requisito(s) asociado(s):** RF-XXX  
**Rol de usuario:** Administrador

| ID CP | Nombre | Precondiciones | Datos de entrada | Resultado esperado | Resultado obtenido | Estado | ID Defecto | Ejecutado por | Fecha |
|:-----:|--------|----------------|-----------------|-------------------|-------------------|:------:|:----------:|:-------------:|:-----:|
| CP-XXX-01 | | | | | | ⬜ | | | |

**Defectos encontrados:**

| ID Defecto | Descripción | Severidad | Estado |
|:----------:|-------------|:---------:|:------:|
| | | | |

---

#### 3.2.11. Consulta de estadísticas de uso

> 📝 *Cubre la visualización de métricas y estadísticas del sistema: exactitud de los datos, filtros por período, acceso según rol. Eliminar esta nota al completar.*

**Requisito(s) asociado(s):** RF-XXX  
**Rol de usuario:** Administrador

| ID CP | Nombre | Precondiciones | Datos de entrada | Resultado esperado | Resultado obtenido | Estado | ID Defecto | Ejecutado por | Fecha |
|:-----:|--------|----------------|-----------------|-------------------|-------------------|:------:|:----------:|:-------------:|:-----:|
| CP-XXX-01 | | | | | | ⬜ | | | |

**Defectos encontrados:**

| ID Defecto | Descripción | Severidad | Estado |
|:----------:|-------------|:---------:|:------:|
| | | | |

---

#### 3.2.12. Buscar estudiantes

> 📝 *Cubre la búsqueda de estudiantes dentro del sistema: por nombre, correo, curso; resultados parciales, sin resultados y combinación de filtros. Eliminar esta nota al completar.*

**Requisito(s) asociado(s):** RF-XXX  
**Rol de usuario:** Administrador / Instructor

| ID CP | Nombre | Precondiciones | Datos de entrada | Resultado esperado | Resultado obtenido | Estado | ID Defecto | Ejecutado por | Fecha |
|:-----:|--------|----------------|-----------------|-------------------|-------------------|:------:|:----------:|:-------------:|:-----:|
| CP-XXX-01 | | | | | | ⬜ | | | |

**Defectos encontrados:**

| ID Defecto | Descripción | Severidad | Estado |
|:----------:|-------------|:---------:|:------:|
| | | | |

---

#### 3.2.13. Añadir nuevo curso

> 📝 *Cubre la creación de un curso: campos obligatorios, formatos válidos, fechas, asignación de instructor y límites de caracteres. Eliminar esta nota al completar.*

**Requisito(s) asociado(s):** RF-XXX  
**Rol de usuario:** Administrador / Instructor

| ID CP | Nombre | Precondiciones | Datos de entrada | Resultado esperado | Resultado obtenido | Estado | ID Defecto | Ejecutado por | Fecha |
|:-----:|--------|----------------|-----------------|-------------------|-------------------|:------:|:----------:|:-------------:|:-----:|
| CP-XXX-01 | | | | | | ⬜ | | | |

**Defectos encontrados:**

| ID Defecto | Descripción | Severidad | Estado |
|:----------:|-------------|:---------:|:------:|
| | | | |

---

#### 3.2.14. Añadir sesiones de retroalimentación

> 📝 *Cubre la creación de una sesión de retroalimentación: nombre, fechas de apertura/cierre, visibilidad de respuestas y validaciones. Eliminar esta nota al completar.*

**Requisito(s) asociado(s):** RF-XXX  
**Rol de usuario:** Instructor

| ID CP | Nombre | Precondiciones | Datos de entrada | Resultado esperado | Resultado obtenido | Estado | ID Defecto | Ejecutado por | Fecha |
|:-----:|--------|----------------|-----------------|-------------------|-------------------|:------:|:----------:|:-------------:|:-----:|
| CP-XXX-01 | | | | | | ⬜ | | | |

**Defectos encontrados:**

| ID Defecto | Descripción | Severidad | Estado |
|:----------:|-------------|:---------:|:------:|
| | | | |

---

#### 3.2.15. Editar sesiones de retroalimentación

> 📝 *Cubre la modificación de una sesión existente: qué campos son editables según el estado de la sesión (abierta, cerrada, publicada) y validaciones al guardar. Eliminar esta nota al completar.*

**Requisito(s) asociado(s):** RF-XXX  
**Rol de usuario:** Instructor

| ID CP | Nombre | Precondiciones | Datos de entrada | Resultado esperado | Resultado obtenido | Estado | ID Defecto | Ejecutado por | Fecha |
|:-----:|--------|----------------|-----------------|-------------------|-------------------|:------:|:----------:|:-------------:|:-----:|
| CP-XXX-01 | | | | | | ⬜ | | | |

**Defectos encontrados:**

| ID Defecto | Descripción | Severidad | Estado |
|:----------:|-------------|:---------:|:------:|
| | | | |

---

#### 3.2.16. Añadir pregunta a sesión de retroalimentación

> 📝 *Cubre la adición de distintos tipos de preguntas a una sesión. Cada subtipo tiene su propia lógica de validación y configuración. Eliminar esta nota al completar.*

**Requisito(s) asociado(s):** RF-XXX  
**Rol de usuario:** Instructor

##### 3.2.16.1. Essay question

> 📝 *Pregunta de respuesta abierta. Validar límite de caracteres, campo obligatorio, y que se guarda correctamente. Eliminar esta nota al completar.*

| ID CP | Nombre | Precondiciones | Datos de entrada | Resultado esperado | Resultado obtenido | Estado | ID Defecto | Ejecutado por | Fecha |
|:-----:|--------|----------------|-----------------|-------------------|-------------------|:------:|:----------:|:-------------:|:-----:|
| CP-XXX-01 | | | | | | ⬜ | | | |

##### 3.2.16.2. Multiple-choice (single answer)

> 📝 *Pregunta de selección única. Validar mínimo de opciones, opción correcta, y comportamiento al no seleccionar ninguna. Eliminar esta nota al completar.*

| ID CP | Nombre | Precondiciones | Datos de entrada | Resultado esperado | Resultado obtenido | Estado | ID Defecto | Ejecutado por | Fecha |
|:-----:|--------|----------------|-----------------|-------------------|-------------------|:------:|:----------:|:-------------:|:-----:|
| CP-XXX-01 | | | | | | ⬜ | | | |

##### 3.2.16.3. Multiple-choice (multiple answers)

> 📝 *Variante de selección múltiple. Validar selección de más de una opción y comportamiento con ninguna seleccionada. Eliminar esta nota al completar.*

| ID CP | Nombre | Precondiciones | Datos de entrada | Resultado esperado | Resultado obtenido | Estado | ID Defecto | Ejecutado por | Fecha |
|:-----:|--------|----------------|-----------------|-------------------|-------------------|:------:|:----------:|:-------------:|:-----:|
| CP-XXX-01 | | | | | | ⬜ | | | |

##### 3.2.16.4. Numerical scale question

> 📝 *Pregunta de escala numérica. Validar rango mínimo/máximo, incrementos y etiquetas opcionales de los extremos. Eliminar esta nota al completar.*

| ID CP | Nombre | Precondiciones | Datos de entrada | Resultado esperado | Resultado obtenido | Estado | ID Defecto | Ejecutado por | Fecha |
|:-----:|--------|----------------|-----------------|-------------------|-------------------|:------:|:----------:|:-------------:|:-----:|
| CP-XXX-01 | | | | | | ⬜ | | | |

##### 3.2.16.5. Distribute points (among options)

> 📝 *Distribución de puntos entre opciones. Validar que el total distribuido sea exactamente el máximo permitido y el comportamiento al excederlo. Eliminar esta nota al completar.*

| ID CP | Nombre | Precondiciones | Datos de entrada | Resultado esperado | Resultado obtenido | Estado | ID Defecto | Ejecutado por | Fecha |
|:-----:|--------|----------------|-----------------|-------------------|-------------------|:------:|:----------:|:-------------:|:-----:|
| CP-XXX-01 | | | | | | ⬜ | | | |

##### 3.2.16.6. Distribute points (among recipients)

> 📝 *Distribución de puntos entre destinatarios. Similar a la anterior pero orientada a evaluar personas. Validar límites por destinatario y total. Eliminar esta nota al completar.*

| ID CP | Nombre | Precondiciones | Datos de entrada | Resultado esperado | Resultado obtenido | Estado | ID Defecto | Ejecutado por | Fecha |
|:-----:|--------|----------------|-----------------|-------------------|-------------------|:------:|:----------:|:-------------:|:-----:|
| CP-XXX-01 | | | | | | ⬜ | | | |

##### 3.2.16.7. Team contribution question

> 📝 *Pregunta de contribución de equipo. Valida la distribución de contribuciones entre miembros y que el total sea 100% o el valor configurado. Eliminar esta nota al completar.*

| ID CP | Nombre | Precondiciones | Datos de entrada | Resultado esperado | Resultado obtenido | Estado | ID Defecto | Ejecutado por | Fecha |
|:-----:|--------|----------------|-----------------|-------------------|-------------------|:------:|:----------:|:-------------:|:-----:|
| CP-XXX-01 | | | | | | ⬜ | | | |

##### 3.2.16.8. Rubric question

> 📝 *Pregunta tipo rúbrica. Validar la configuración de criterios, niveles de desempeño y pesos de cada celda. Eliminar esta nota al completar.*

| ID CP | Nombre | Precondiciones | Datos de entrada | Resultado esperado | Resultado obtenido | Estado | ID Defecto | Ejecutado por | Fecha |
|:-----:|--------|----------------|-----------------|-------------------|-------------------|:------:|:----------:|:-------------:|:-----:|
| CP-XXX-01 | | | | | | ⬜ | | | |

##### 3.2.16.9. Rank (options) question

> 📝 *Pregunta de clasificación de opciones. Validar que todas las opciones deben ser ordenadas y el comportamiento con empates o posiciones duplicadas. Eliminar esta nota al completar.*

| ID CP | Nombre | Precondiciones | Datos de entrada | Resultado esperado | Resultado obtenido | Estado | ID Defecto | Ejecutado por | Fecha |
|:-----:|--------|----------------|-----------------|-------------------|-------------------|:------:|:----------:|:-------------:|:-----:|
| CP-XXX-01 | | | | | | ⬜ | | | |

##### 3.2.16.10. Rank (recipients) question

> 📝 *Pregunta de clasificación de destinatarios (compañeros). Validar que todos los destinatarios sean clasificados y que no se permita auto-evaluación si está configurado así. Eliminar esta nota al completar.*

| ID CP | Nombre | Precondiciones | Datos de entrada | Resultado esperado | Resultado obtenido | Estado | ID Defecto | Ejecutado por | Fecha |
|:-----:|--------|----------------|-----------------|-------------------|-------------------|:------:|:----------:|:-------------:|:-----:|
| CP-XXX-01 | | | | | | ⬜ | | | |

**Defectos encontrados (sección 3.2.16):**

| ID Defecto | Tipo de pregunta | Descripción | Severidad | Estado |
|:----------:|-----------------|-------------|:---------:|:------:|
| | | | | |

---

#### 3.2.17. Suscribir estudiantes a sesión de retroalimentación

> 📝 *Cubre la inscripción de estudiantes a una sesión: suscripción individual, masiva, validaciones de duplicados y comportamiento al suscribir a sesiones cerradas. Eliminar esta nota al completar.*

**Requisito(s) asociado(s):** RF-XXX  
**Rol de usuario:** Instructor

| ID CP | Nombre | Precondiciones | Datos de entrada | Resultado esperado | Resultado obtenido | Estado | ID Defecto | Ejecutado por | Fecha |
|:-----:|--------|----------------|-----------------|-------------------|-------------------|:------:|:----------:|:-------------:|:-----:|
| CP-XXX-01 | | | | | | ⬜ | | | |

**Defectos encontrados:**

| ID Defecto | Descripción | Severidad | Estado |
|:----------:|-------------|:---------:|:------:|
| | | | |

---

#### 3.2.18. Editar estudiantes — modo Instructor

> 📝 *Cubre la modificación de datos de un estudiante desde el perfil de instructor: campos editables, validaciones y confirmación de cambios. Eliminar esta nota al completar.*

**Requisito(s) asociado(s):** RF-XXX  
**Rol de usuario:** Instructor

| ID CP | Nombre | Precondiciones | Datos de entrada | Resultado esperado | Resultado obtenido | Estado | ID Defecto | Ejecutado por | Fecha |
|:-----:|--------|----------------|-----------------|-------------------|-------------------|:------:|:----------:|:-------------:|:-----:|
| CP-XXX-01 | | | | | | ⬜ | | | |

**Defectos encontrados:**

| ID Defecto | Descripción | Severidad | Estado |
|:----------:|-------------|:---------:|:------:|
| | | | |

---

#### 3.2.19. Editar masivamente estudiantes

> 📝 *Cubre la edición en lote de estudiantes: carga por archivo, validaciones de formato, manejo de errores parciales y confirmación de cambios aplicados. Eliminar esta nota al completar.*

**Requisito(s) asociado(s):** RF-XXX  
**Rol de usuario:** Instructor / Administrador

> 📝 *Incluir tabla de valores límite para campos numéricos o de longitud identificados en esta funcionalidad. Eliminar esta nota al completar.*

**Valores límite identificados:**

| Campo | Valor mínimo | Mínimo+1 | Máximo-1 | Valor máximo | Fuera de rango |
|-------|:------------:|:--------:|:--------:|:------------:|:--------------:|
| | | | | | |

| ID CP | Nombre | Precondiciones | Datos de entrada | Resultado esperado | Resultado obtenido | Estado | ID Defecto | Ejecutado por | Fecha |
|:-----:|--------|----------------|-----------------|-------------------|-------------------|:------:|:----------:|:-------------:|:-----:|
| CP-XXX-01 | | | | | | ⬜ | | | |

**Defectos encontrados:**

| ID Defecto | Descripción | Severidad | Estado |
|:----------:|-------------|:---------:|:------:|
| | | | |

---

#### 3.2.20. Enviar respuesta — modo Estudiante

> 📝 *Cubre el flujo de envío de respuestas a una sesión de retroalimentación: responder todos los tipos de pregunta, validaciones de campos obligatorios, confirmación de envío y restricción de reenvío. Eliminar esta nota al completar.*

**Requisito(s) asociado(s):** RF-XXX  
**Rol de usuario:** Estudiante

| ID CP | Nombre | Precondiciones | Datos de entrada | Resultado esperado | Resultado obtenido | Estado | ID Defecto | Ejecutado por | Fecha |
|:-----:|--------|----------------|-----------------|-------------------|-------------------|:------:|:----------:|:-------------:|:-----:|
| CP-XXX-01 | | | | | | ⬜ | | | |

**Defectos encontrados:**

| ID Defecto | Descripción | Severidad | Estado |
|:----------:|-------------|:---------:|:------:|
| | | | |

---

#### 3.2.21. Editar respuesta — modo Estudiante

> 📝 *Cubre la modificación de una respuesta ya enviada: ventana de edición permitida, campos modificables, validaciones y confirmación. Incluir caso de intento de edición fuera de plazo. Eliminar esta nota al completar.*

**Requisito(s) asociado(s):** RF-XXX  
**Rol de usuario:** Estudiante

| ID CP | Nombre | Precondiciones | Datos de entrada | Resultado esperado | Resultado obtenido | Estado | ID Defecto | Ejecutado por | Fecha |
|:-----:|--------|----------------|-----------------|-------------------|-------------------|:------:|:----------:|:-------------:|:-----:|
| CP-XXX-01 | | | | | | ⬜ | | | |

**Defectos encontrados:**

| ID Defecto | Descripción | Severidad | Estado |
|:----------:|-------------|:---------:|:------:|
| | | | |

---

## 4. Cobertura

### 4.1. Ejecuciones Manuales

> 📝 *Detalla el porcentaje de cobertura alcanzado por las pruebas manuales en cada funcionalidad. Se puede complementar con capturas de pantalla o evidencia exportada de herramienta de gestión de pruebas. Eliminar esta nota al completar.*

| Funcionalidad | CPs Diseñados | CPs Ejecutados | % Ejecución | CPs que Pasan | % Éxito |
|---------------|:-------------:|:--------------:|:-----------:|:-------------:|:-------:|
| Solicitud de cuenta de instructor | | | | | |
| Recuperación de enlaces de sesiones | | | | | |
| Añadir múltiples instructores | | | | | |
| Añadir instructor individual | | | | | |
| Editar solicitud de cuenta | | | | | |
| Búsqueda | | | | | |
| Añadir nueva notificación | | | | | |
| Editar una notificación | | | | | |
| Consulta de logs | | | | | |
| Filtros avanzados de logs | | | | | |
| Estadísticas de uso | | | | | |
| Buscar estudiantes | | | | | |
| Añadir nuevo curso | | | | | |
| Añadir sesiones de retroalimentación | | | | | |
| Editar sesiones de retroalimentación | | | | | |
| Añadir pregunta a sesión | | | | | |
| Suscribir estudiantes a sesión | | | | | |
| Editar estudiantes (Instructor) | | | | | |
| Editar masivamente estudiantes | | | | | |
| Enviar respuesta (Estudiante) | | | | | |
| Editar respuesta (Estudiante) | | | | | |
| **TOTAL** | | | | | |

### 4.2. Matriz de Trazabilidad

> 📝 *Relaciona cada requisito funcional con los casos de prueba que lo validan y el estado de cobertura. Permite identificar requisitos sin cobertura de forma inmediata. Eliminar esta nota al completar.*

| ID Requisito | Descripción | CPs asociados | Estado de cobertura |
|:------------:|-------------|---------------|:-------------------:|
| RF-001 | | CP-XXX-01, CP-XXX-02 | ✅ Cubierto |
| RF-002 | | — | ❌ Sin cubrir |

---

## 5. Conclusiones y Recomendaciones

### 5.1. Conclusiones

> 📝 *Resume los hallazgos más relevantes de la ejecución: nivel de calidad del sistema, funcionalidades con mayor densidad de defectos, requisitos sin cobertura y cumplimiento de los criterios de salida definidos en el plan de pruebas. Eliminar esta nota al completar.*

### 5.2. Recomendaciones

> 📝 *Propone acciones concretas para el equipo de desarrollo y para futuras iteraciones de prueba: defectos prioritarios a corregir, áreas de mayor riesgo, mejoras al proceso de pruebas y sugerencias para automatización. Eliminar esta nota al completar.*

| # | Recomendación | Prioridad | Dirigida a |
|---|---------------|:---------:|-----------|
| 1 | | Alta / Media / Baja | Desarrollo / QA / PM |
| 2 | | | |

---

## 6. Anexos

> 📝 *Incluye evidencia de soporte referenciada en el informe: capturas de pantalla de defectos, exportaciones de herramientas, diagramas de flujo, archivos de datos de prueba, etc. Numerar cada anexo y referenciarlo desde la sección correspondiente. Eliminar esta nota al completar.*

### Anexo A — Evidencia de defectos

> 📝 *Capturas de pantalla o grabaciones de los defectos reportados. Organizar por ID de defecto. Eliminar esta nota al completar.*

### Anexo B — Archivos de datos de prueba

> 📝 *Archivos CSV, JSON u otros usados como datos de entrada en los casos de prueba (ej: carga masiva de instructores o estudiantes). Eliminar esta nota al completar.*

### Anexo C — *[Título adicional]*

---

*Documento generado como plantilla base — completar cada sección y eliminar las notas en itálica antes de publicar.*
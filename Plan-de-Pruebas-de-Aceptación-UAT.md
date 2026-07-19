# Plan de Pruebas de Aceptación — UAT (User Acceptance Testing)
## RegistraMe — Sprint 4 (Hito 3)

---

| Campo | Detalle |
|---|---|
| **Proyecto** | RegistraMe — Sistema de Gestión para Ópticas |
| **Curso** | Pruebas de Software — EPIS-UNSA 2026-A |
| **Sprint** | Sprint 4 / Hito 3 |
| **Tipo de Prueba** | Pruebas de Aceptación — UAT (Prueba Beta Híbrida / Alpha Extendida) |
| **Responsable de coordinación** | P3 Fabiana Francinet Pacheco Palo (@FabbPP) |
| **Supervisor** | P1 Fernando Garambel Marin (@FernandoGarambelM) |
| **Fecha de creación** | 08 de Julio de 2026 |
| **Versión** | 1.0 |

---

## Índice

1. [Introducción y Alcance](#1-introducción-y-alcance)
2. [Base Teórica — Pressman y la Prueba Beta](#2-base-teórica--pressman-y-la-prueba-beta)
3. [Procedimiento de la Sesión UAT](#3-procedimiento-de-la-sesión-uat)
4. [Matriz de Validación UAT](#4-matriz-de-validación-uat)
5. [Criterios de Aceptación por Módulo](#5-criterios-de-aceptación-por-módulo)
6. [Entorno y Preparación](#6-entorno-y-preparación)
7. [Registro de Evidencias](#7-registro-de-evidencias)
8. [Criterios de Salida y Firma](#8-criterios-de-salida-y-firma)

---

## 1. Introducción y Alcance

El presente documento establece el **Plan Formal de Pruebas de Aceptación (UAT)** para el proyecto **RegistraMe** en el Sprint 4 (Tercer Hito). Las pruebas de aceptación constituyen la validación definitiva del software, respondiendo a la pregunta fundamental de la calidad:

> *"¿Construimos el producto correcto?"*

A diferencia de las pruebas de sistema (que verifican si el software funciona según los requisitos técnicos), las pruebas de aceptación verifican si el software satisface las **necesidades reales del negocio** desde la perspectiva del usuario final.

### Alcance

La sesión UAT cubre los 15 escenarios de negocio más críticos del sistema RegistraMe, agrupados en los módulos:
- **Autenticación:** Login y control de acceso
- **POS y Caja:** Apertura, ventas, pagos, cierre y anulación
- **Inventario:** Gestión de productos y stock
- **Reportes y Configuración:** Dashboard, usuarios, restricciones de acceso
- **Aceptación Extendida (Spillner §2.4):** Gestión operativa de accesos, validación de ciclo de negocio, usabilidad

---

## 2. Base Teórica — Pressman y la Prueba Beta

### 2.1 Justificación de la Prueba de Aceptación (Basado en R. Pressman)
A diferencia de las pruebas de sistema que realizan la "Verificación" (¿construimos bien el producto?), las Pruebas de Aceptación documentadas en este plan ejecutan la "Validación": es decir, responden a la pregunta de si construimos el producto correcto que satisface las necesidades reales del cliente.

Siguiendo los principios de Ingeniería de Software de Roger Pressman, esta sesión se ejecuta bajo la modalidad de Prueba Beta Híbrida (Alpha Extendida) para adaptarse a las restricciones de entorno. Asimismo, se aplica el principio de Aceptación Condicional (Triaje); esto significa que si el sistema presenta problemas menores pero cumple con la operatividad crítica del negocio (11/12 criterios), el usuario puede aceptarlo bajo la condición de que el equipo desarrolle un parche correctivo (hotfix), garantizando que el software pueda entrar en operación sin demoras injustificadas.

Las pruebas de aceptación del presente plan se fundamentan en **Roger Pressman (2010)**:

> *"La validación responde a la pregunta: ¿construimos el producto correcto? La prueba beta debe realizarse por los usuarios finales en su propio entorno, no por los desarrolladores."*

### Principios aplicados

| Principio | Aplicación en este plan |
|---|---|
| **Ejecución por el usuario final** | El usuario externo ejecuta los escenarios. El equipo solo observa y registra, sin intervenir |
| **Entorno real del usuario** | La sesión se manejará como una **Beta Híbrida**: idealmente en entorno Staging/QA (VPS) accedido por el usuario. De usarse pantalla compartida localmente por limitación de infraestructura, se asume como una prueba Alpha guiada aceptada |
| **Entregable obligatorio: firma** | El resultado no puede ser "el usuario dijo que estaba bien". Debe existir la **Matriz UAT firmada** digitalmente |
| **Validación del negocio, no del código** | Los criterios de aceptación están redactados en lenguaje de negocio, no técnico |

### Diferencia entre Prueba Alpha y Beta (Pressman)

| | Prueba Alpha | Prueba Beta |
|---|---|---|
| **¿Quién la hace?** | El equipo de desarrollo | El usuario final real |
| **¿Dónde?** | En el entorno del desarrollador | En el entorno del usuario |
| **¿Qué busca?** | Defectos antes de liberar al usuario | Validar que el software cumple las expectativas del negocio |
| **En este proyecto** | Las pruebas E2E y de integración | **Prueba Beta Híbrida (Alpha Extendida)**: Se realizará en el VPS (Producción). Si por fuerza mayor se usa localhost por Google Meet, se asume teóricamente como Alpha Extendida guiada. |

---

## 3. Procedimiento de la Sesión UAT

### Paso 1: Coordinación previa (P3 — antes de la sesión)

1. Contacto al usuario externo y confirmación de fecha y hora ([DD-MM-AA, HH:MM])
2. Comunicar al usuario que la sesión dura aproximadamente **60–75 minutos**
3. Confirmar que el usuario tiene: dispositivo con navegador web y conexión a internet
4. Coordinar previamente la herramienta de compartición pantalla compartida

### Paso 2: Preparación del entorno (P3 — 1 hora antes)

1. Verificar la correcta instalacion del sistema de manera local
2. Cargar los datos seed: usuarios de prueba, productos, caja disponible
3. Preparar esta Matriz UAT en formato digital (Google Sheets o similar)
4. Configurar grabación de pantalla (Google Meet u OBS)
5. Tener una copia digital de los 15 escenarios para guiar al usuario

### Paso 3: Ejecución de la sesión

1. Iniciar la grabación de pantalla
2. Dar la bienvenida al usuario y explicar el propósito (validar que el sistema cumple sus necesidades)
3. Aclarar que el usuario **no puede equivocarse** — si algo no funciona como espera, eso es información valiosa
4. Presentación de pantalla con la matriz, ir escenario por escenario (UAT-01 a UAT-15) siguiendo el orden de la matriz
5. Por cada escenario:
   - Leer el criterio en voz alta al usuario
   - Dejarlo a un lado de la pantalla para que se ayude.
   - Dejar que el usuario ejecute los pasos sin ayuda del equipo (observar, no intervenir)
   - Preguntar: *"¿Esto cumple con lo que esperaba para esta situación?"*
   - Anotar la respuesta y observaciones en la columna correspondiente
5. Para los escenarios UAT-13, UAT-14 y UAT-15 (aceptación extendida), seguir las instrucciones específicas de cada criterio (ver §4)
6. Al finalizar, solicitar confirmación escrita (ver §8)

### Paso 4: Post-sesión
1. Guardar el video de la sesión
2. Completar la columna "Observaciones" con las notas tomadas
3. Redactar la sección IEEE §V.D con los resultados

---

## 4. Matriz de Validación UAT

> **Instrucciones para completar:** La columna "Validado" se marca ✅ si el usuario confirma que el criterio se cumple, ❌ si no se cumple (anotar el defecto en "Observaciones").

##### Justificación de los Criterios Seleccionados
La selección de estos escenarios se fundamenta en la teoría de validación de negocio de *Roger Pressman*. Representan estrictamente la "Ruta Crítica del Negocio"; si estos flujos fallan, la óptica es inoperable. Se priorizó el valor comercial y financiero por encima de configuraciones secundarias.

| ID | Rol del Usuario | Historia de Usuario | Criterio de Aceptación | Pasos a ejecutar por el usuario | Validado | Observaciones del Usuario |
|---|---|---|---|---|---|---|
| **UAT-01** | Vendedor | Como **vendedor**, quiero iniciar sesión para acceder al sistema | El sistema permite login con credenciales válidas y redirige al Dashboard en menos de 5 segundos | 1. Abrir el sistema 2. Ingresar usuario y contraseña 3. Clic en "Entrar" | ⬜ | |
| **UAT-02** | Cajero | Como **cajero**, quiero abrir caja para comenzar a registrar ventas | Al abrir caja con monto inicial, el sistema habilita el Punto de Venta y muestra confirmación | 1. Ir a Punto de Venta 2. Ingresar monto inicial S/100 3. Clic "Abrir Caja" | ⬜ | |
| **UAT-03** | Vendedor | Como **vendedor**, quiero registrar una venta de monturas | El carrito muestra productos, precio y total; genera comprobante al confirmar el pago | 1. Buscar una montura 2. Agregarla al carrito 3. Seleccionar forma de pago 4. Confirmar | ⬜ | |
| **UAT-04** | Vendedor | Como **vendedor**, quiero registrar una venta con lunas personalizadas | El sistema permite configurar tipo y material de luna con actualización dinámica del precio | 1. Agregar montura al carrito 2. Activar opción de luna personalizada 3. Seleccionar características 4. Verificar precio | ⬜ | |
| **UAT-05** | Vendedor | Como **vendedor**, quiero registrar pagos parciales (adelantos) | El sistema calcula el saldo pendiente y permite completar el pago en otro momento | 1. Crear venta 2. Pagar solo una parte del total 3. Verificar que el estado muestra saldo pendiente | ⬜ | |
| **UAT-06** | Cajero | Como **cajero**, quiero cerrar caja al final del turno | El cierre muestra el balance del turno: ventas registradas, monto esperado y diferencia con lo declarado | 1. Ir a Cierre de Caja 2. Ver el resumen de ventas 3. Ingresar el monto real en caja 4. Confirmar cierre | ⬜ | |
| **UAT-07** | Gerente | Como **gerente**, quiero ver reportes de ventas del día | El dashboard muestra gráficas de ventas por día, por vendedor y por caja con datos actualizados | 1. Ir a Reportes / Dashboard 2. Revisar las gráficas y datos del día | ⬜ | |
| **UAT-08** | Logística | Como **logística**, quiero gestionar el inventario de productos | El sistema permite agregar, buscar y filtrar productos mostrando el stock en tiempo real | 1. Ir a Inventario 2. Crear un nuevo producto 3. Buscarlo por nombre 4. Verificar stock | ⬜ | |
| **UAT-09** | Gerente | Como **gerente**, quiero gestionar los usuarios del sistema | El sistema permite crear, editar y asignar roles a usuarios; cada rol restringe el acceso correctamente | 1. Ir a Configuración → Usuarios 2. Crear un usuario nuevo con rol Vendedor 3. Verificar que aparece en la lista | ⬜ | |
| **UAT-10** | Vendedor | Como **vendedor**, quiero consultar los datos del cliente por DNI | Al ingresar un DNI, el sistema consulta RENIEC y autocompleta los nombres automáticamente | 1. En el formulario de cliente, ingresar un DNI 2. Verificar que los nombres se autocompletan | ⬜ | |
| **UAT-11** | Vendedor | Como **vendedor**, quiero anular una venta registrada por error | La anulación devuelve el stock del producto y marca la venta como ANULADA con un motivo registrado | 1. Ir a la lista de ventas 2. Seleccionar una venta 3. Clic en "Anular" 4. Ingresar motivo 5. Confirmar | ⬜ | |
| **UAT-12** | Gerente | Como **gerente**, quiero que el sistema impida el acceso no autorizado | Un usuario con rol Vendedor no puede acceder a la sección de Reportes ni Configuración | 1. Iniciar sesión como vendedor 2. Intentar navegar a Reportes 3. Intentar navegar a Configuración | ⬜ | |

**Criterios de Aceptación Extendidos — Variantes de Spillner (§2.4)**

Spillner (2014, §2.4) establece que las pruebas de aceptación admiten variantes complementarias a la validación funcional del usuario final: aceptación operativa, validación de ciclos de negocio y evaluación de requisitos asumidos de usabilidad.

| ID | Rol del Usuario | Variante de Aceptación (Spillner) | Criterio de Aceptación | Pasos a ejecutar / Método | Validado | Observaciones del Usuario |
|---|---|---|---|---|---|---|
| **UAT-13** | Gerente | **Aceptación Operativa** | El administrador puede desactivar un usuario y verificar que este ya no puede autenticarse. Valida el ciclo completo: creación → desactivación → verificación de bloqueo | 1. Ir a Configuración → Usuarios 2. Seleccionar usuario creado en UAT-09 3. Desactivar/suspender usuario 4. Intentar login con ese usuario | ⬜ | |
| **UAT-14** | Gerente | **Validación de Ciclo de Negocio** | Tras la ejecución de UAT-02 a UAT-06, el Dashboard refleja correctamente las ventas registradas durante la sesión. Validación cruzada de consistencia del sistema | 1. Ir a Dashboard 2. Verificar que las ventas registradas en la sesión aparecen en las gráficas 3. Comparar totales | ⬜ | |
| **UAT-15** | Todos | **Usabilidad (Spillner e ISO/IEC 25010)**<br>*Atributo normativo:* Facilidad de aprendizaje, operabilidad y estética de la interfaz. | El usuario evalúa la facilidad de uso del sistema tras la sesión completa | Al finalizar la sesión, responder: (1) Facilidad de aprendizaje (1–5), (2) Esfuerzo operativo (1–5), (3) Comodidad visual: tipografía, colores, contraste (1–5). Comentarios libres | ⬜ | |

---

## 5. Criterios de Aceptación por Módulo

| Módulo | Criterio mínimo de aceptación |
|---|---|
| Autenticación | UAT-01 y UAT-12 deben validarse obligatoriamente |
| POS y Caja | Al menos UAT-02, UAT-03 y UAT-06 deben validarse |
| Inventario | UAT-08 debe validarse |
| Pagos y Anulaciones | UAT-05 o UAT-11 deben validarse (al menos uno) |
| Aceptación Extendida | UAT-13, UAT-14 y UAT-15 son complementarios; su validación refuerza la calidad del proceso |
| **Resultado global** | Mínimo 10 de 12 criterios funcionales (UAT-01 a UAT-12) para considerar el UAT aprobado. Los criterios extendidos (UAT-13 a UAT-15) se documentan independientemente del resultado global |

##### Estados de Aceptación del Sistema (Basado en Pressman)
Según la teoría de Ingeniería de Software de Roger Pressman, el resultado final de la sesión UAT se clasificará en uno de los siguientes tres estados formales:
* **Aceptación Total:** Se cumplen los criterios mínimos, sin defectos o con observaciones menores.
* **Aceptación Condicional (Triaje de Defectos):** Se cumplen los criterios mínimos, pero se detectan defectos que se clasificarán mediante triaje:
  * *Defectos Bloqueantes:* Impiden el flujo crítico de negocio. Se requiere un *Hotfix* inmediato.
  * *Defectos Cosméticos/Medios:* Errores visuales o administrativos. Se envían al Backlog del próximo sprint y el software se acepta con reservas.
* **Rechazo:** No se alcanza el mínimo de criterios funcionales, impidiendo la operatividad del negocio.

---

## 6. Entorno y Preparación

### Datos seed necesarios para la sesión

| Dato | Descripción |
|---|---|
| Usuario gerente | gerente1 / Admin123! (disponible en seed) |
| Usuario vendedor | vendedor1 / Admin123! (disponible en seed) |
| Producto de prueba | "PEGASUS" — montura en stock (disponible en seed) |
| Caja disponible | Verificar que exista al menos una caja en el sistema |
| Cliente con DNI | Tener un DNI real disponible para probar UAT-10 |

### URL del sistema y Herramientas

- **URL de prueba:** Sistema desplegado en VPS o corriendo localmente en máquina de P3 compartida por Google Meet.
- **Herramienta de Grabación:** Google Meet, Zoom u OBS Studio configurado para grabar toda la sesión de validación.

##### ⚠️ Protocolo de Privacidad y Manejo de PII (Personally Identifiable Information)
Para la ejecución del caso **UAT-10 (Consulta RENIEC)** durante la sesión grabada, queda estrictamente prohibido el uso de un documento de identidad real del usuario u otra persona sin su consentimiento expreso. 
* **Mitigación:** El usuario deberá utilizar un "DNI de prueba". Si el usuario ingresa un DNI real propio, el equipo se compromete a censurar/difuminar ese fragmento de pantalla en el Anexo y grabaciones.

---

## 7. Registro de Evidencias

Las siguientes evidencias deben recopilarse durante la sesión:

| Evidencia | Descripción | Responsable |
|---|---|---|
| Video de la sesión | Grabación completa de Google Meet u OBS | P3 |
| Screenshots por escenario | Captura de pantalla del resultado de cada UAT | P3 |
| Observaciones del usuario | Notas textuales de los comentarios del usuario | P3 |
| Confirmación escrita | Mensaje de WhatsApp/correo del usuario confirmando su validación | P3 |

---

## 8. Criterios de Entrada (Definition of Ready)
La sesión de UAT con el usuario externo está estrictamente condicionada a:
1. **Entorno Estable:** El sistema debe estar desplegado en el servidor Beta/VPS y sin errores bloqueantes (P1/P2).
2. **Datos Semilla (Seed):** La base de datos debe contener los usuarios de prueba activos (`gerente1`, `vendedor1`).
3. **Disponibilidad:** Confirmación de asistencia del usuario externo para una sesión ininterrumpida.

---

## 9. Criterios de Salida y Firma

### Definition of Done para este plan

- [ ] Sesión UAT ejecutada con el usuario externo real
- [ ] Video de la sesión guardado
- [ ] Capturas de pantalla de cada escenario validado
- [ ] Matriz UAT completada con resultados reales (✅ o ❌ por criterio) — 15 criterios
- [ ] **Confirmación escrita del usuario** (mensaje o correo) — equivale a firma digital
- [ ] Criterios extendidos (UAT-13, 14, 15) documentados con resultados
- [ ] Sección IEEE §V.D redactada con:
  - Descripción del proceso UAT seguido
  - Resultados por criterio (tabla de la Matriz)
  - Observaciones textuales del usuario
  - Screenshots representativos embebidos

### Formato sugerido para la confirmación escrita del usuario

> *"Yo, [Nombre del usuario], confirmo haber participado en la sesión de validación del sistema RegistraMe el día [fecha], y valido que los criterios marcados como aprobados en la Matriz UAT cumplen con mis expectativas de negocio."*

Esta confirmación puede recibirse por mensaje de WhatsApp, correo electrónico o firma en documento digital. **Adjuntarla como evidencia al informe.**

---

## 10. Gestión de Riesgos de Pruebas UAT (IEEE 29119-3)
| Riesgo del Proceso | Probabilidad | Impacto | Estrategia de Mitigación |
| :--- | :--- | :--- | :--- |
| **R1. Caída del Entorno Beta:** El servidor VPS colapsa durante la sesión. | Baja | Crítico | Mantener un entorno localhost de contingencia levantado con la misma data seed. |
| **R2. Datos Contaminados:** Pruebas previas ensuciaron el inventario. | Alta | Medio | Ejecutar el script `database_seed.sql` para limpiar la BD exactamente 1 hora antes de la sesión. |


# Informe de Diseño de Casos de Prueba Funcionales
---

## Índice

1. [Introducción](#1-introducción)
   - 1.1. [Propósito](#11-propósito)
   - 1.2. [Alcance](#12-alcance)
   - 1.3. [Glosario](#14-glosario)
2. [Requisitos Funcionales a Cubrir](#2-requisitos-funcionales-a-cubrir)
   - 2.1. [Lista de Requisitos](#21-lista-de-requisitos)
   - 2.2. [Funcionalidades Fuera del Alcance](#22-funcionalidades-fuera-del-alcance)
3. [Metodología de Diseño](#3-metodología-de-diseño)
   - 3.1. [Técnicas de Caja Negra utilizadas](#31-técnicas-de-caja-negra-utilizadas)
     - 3.1.1. [Partición de Equivalencia](#311-partición-de-equivalencia)
     - 3.1.2. [Análisis de Valores Límite](#312-análisis-de-valores-límite)
     - 3.1.3. [Tabla de Decisión](#313-tabla-de-decisión)
     - 3.1.4. [Transición de Estados](#314-transición-de-estados)
   - 3.2. [Criterios de Priorización](#32-criterios-de-priorización)
   - 3.3. [Convenciones de Nomenclatura](#33-convenciones-de-nomenclatura)
4. [Casos de Prueba](#4-casos-de-prueba)
   - 4.1. [Estructura de Casos de Prueba](#41-estructura-de-casos-de-prueba)
   - 4.2. [Desarrollo de los Casos de Prueba](#42-desarrollo-de-los-casos-de-prueba)
---

## 1. Introducción

### 1.1. Propósito

> Este documento tiene como propósito definir y estructurar el diseño de casos de prueba previos para la plataforma REGISTRAME, con el fin de asegurar la calidad funcional del sistema mediante la aplicación de técnicas de pruebas Black Box. Se busca validar que las funcionalidades críticas por modulo operen conforme a los requerimientos establecidos desde la perspectiva del usuario final.
> 
> Entre los objetivos específicos se incluyen: Establecer casos de prueba analizados en base a cada requerimiento funcional. Para estos casos de prueba aplicamos técnicas de caja negra enseñados en el curso como Partición de Equivalencia (PE), análisis de valores límite(AVL), tablas de decisión(TD) y transición de estados(TE), desarrollar una matriz de trazabilidad entre requisitos y pruebas, planificar el esfuerzo de testing, y proporcionar una guía de referencia para la ejecución, seguimiento y mejora continua del proceso de pruebas.

### 1.2. Alcance

El presente documento se limita al diseño devamente técnicas de prueba de caja negra, enfocadas en la validación de entradas, salidas y comportamiento del sistema sin considerar su implementación interna.

Se contemplan únicamente cuatro tipos de pruebas:

- Partición de Equivalencia (PE)
- Análisis de Valores Límite (AVL)
- Tablas de Decisión (TD)
- Transición de Estados (TE)

**Fuera del alcance:**
- No se incluyen pruebas de caja blanca, pruebas de rendimiento ni validaciones internas del código fuente

### 1.3. Glosario


| Término | Definición |
|---------|------------|
| CP | Caso de Prueba |
| RF | Requisito Funcional |
| PE | Partición de Equivalencia |
| AVL | Análisis de Valores Límite |
| TD | Tabla de Decisión |
| TE | Transición de Estados |

---

## 2. Requisitos Funcionales a Cubrir
### 2.1. Lista de Requisitos

| ID Requisito | Descripción | Módulo | Prioridad | Técnica aplicada |
|:------------:|-------------|--------|:---------:|:----------------:|
| RF-001 | Registrar y actualizar clientes manualmente con datos obligatorios (tipo doc., nro., nombre, celular, fecha nac.) | Gestión de Clientes | Alta | PE / TD |
| RF-002 | Crear automáticamente un cliente al realizar una compra nueva, validando DNI y recuperando cliente existente | Gestión de Clientes | Alta | AVL / TD |
| RF-003 | Recuperar historial de compras mostrando fecha, productos, estado, total y medios de pago | Gestión de Clientes | Alta | TE |
| RF-004 | Registrar y recuperar historial de recetas asociadas a cada cliente con detalles y observaciones | Gestión de Clientes | Alta | TE |
| RF-005 | Apertura de caja registrando monto inicial, fecha y hora exacta, almacenando historial para auditoría | Punto de Venta - Caja | Alta | PE |
| RF-006 | Recuperar productos del inventario por código y aplicar descuentos en la venta | Punto de Venta - Caja | Alta | TD |
| RF-007 | Registrar ventas asociadas a la caja vinculando cliente y vendedor | Punto de Venta - Caja | Alta | TE |
| RF-008 | Enviar información de venta confirmada a impresora térmica, generando comprobante con datos completos | Punto de Venta - Caja | Alta | TE |
| RF-009 | Registrar ingresos y egresos no vinculados a ventas (pagos proveedores, gastos, abonos) | Punto de Venta - Caja | Alta | PE |
| RF-010 | Calcular automáticamente cierre de caja mostrando conteo físico y entradas por Yape, con diferencias | Punto de Venta - Caja | Alta | AVL |
| RF-011 | Realizar cierre de caja almacenando ingresos y egresos clasificados por medio de pago | Punto de Venta - Caja | Alta | TE |
| RF-012 | Consultar todas las ventas registradas mostrando resumen detallado (cliente, productos, precios, descuentos, saldo, estado) | Gestión de Ventas | Alta | TE |
| RF-013 | Cambiar estado de un pedido (“Listo”, “Entregado”, “Pendiente”) registrando fecha y usuario responsable | Gestión de Ventas | Alta | PE |
| RF-014 | Registrar pagos completos o parciales asociados a una venta, actualizando saldo pendiente y estado | Gestión de Ventas | Alta | TD |
| RF-015 | Registrar nuevos productos en inventario con categoría, proveedor, características, costo, precio, stock inicial y mínimo | Logística e Inventario | Alta | PE |
| RF-016 | Guardar y mostrar stock actual de cada producto, aplicando filtros para stock mínimo | Logística e Inventario | Alta | AVL |
| RF-017 | Formularios personalizados según categoría (monturas, accesorios) | Logística e Inventario | Alta | TE |
| RF-018 | Generar reportes de ventas filtrados por periodo y agrupados por vendedor | Reportes y Estadísticas | Media | TE |
| RF-019 | Mostrar métricas: ingresos, costos, ganancias y distribución de ventas por caja | Reportes y Estadísticas | Media | AVL |
| RF-020 | Mostrar estadísticas de productos vendidos (cantidades, categorías, rotación, ventas por vendedor) | Reportes y Estadísticas | Media | TE |
| RF-021 | Consultar reportes filtrados por día, mes, año con gráficas de ventas por vendedor y caja | Reportes y Estadísticas | Media | TE |
| RF-022 | Registrar y actualizar información de la empresa (nombre, logo, RUC, dirección, contacto) | Control de Usuarios y Seguridad | Alta | PE |
| RF-023 | Crear, editar, desactivar y eliminar cuentas de usuario con roles y permisos | Control de Usuarios y Seguridad | Alta | AVL |
| RF-024 | Configurar y administrar cajas registradoras (nombre, descripción, estado, permisos) | Control de Usuarios y Seguridad | Alta | PE |
| RF-025 | Crear y administrar proveedores dentro del módulo | Control de Usuarios y Seguridad | Alta | TD |
| RF-026 | Mostrar en dashboard pedidos pendientes (falta recojo, pendiente pago, no listos) con acceso rápido | Dashboard | Alta | TE |
| RF-027 | Mostrar en dashboard resumen de movimientos de caja abierta (aperturas, ingresos, egresos, saldo actual) | Dashboard | Alta | AVL |
| RF-028 | Controlar información visible en dashboard según rol (ganancias solo gerente, caja para cajero/gerente, pedidos para todos) | Dashboard | Alta | PE |

### 2.2. Funcionalidades Fuera del Alcance

> *Funcionalidades del sistema que existen pero que no serán cubiertas en este informe*

| Funcionalidad | Motivo de exclusión |
|---------------|---------------------|
| API externa de validación DNI| Funcionamiento fuera del alcance del código |

---

## 3. Metodología de Diseño

### 3.1. Técnicas de Caja Negra utilizadas

#### 3.1.1. Partición de Equivalencia

> *Reducción el número de casos de prueba sin perder cobertura. Se identifican clases válidas e inválidas.*

**Aplicación en este proyecto:**

Se utiliza la técnica de Partición de Equivalencia para validar las funcionalidades que involucran entradas estructuradas. En el proyecto se evidencia este uso en  los siguientes módulos. (No se contempla Dashboard ni reportes).

- **Gestión de Punto de Venta – Caja**
  - Registro de ingresos y egresos no vinculados a ventas.
  - Registro de monto inicial de apertura de caja.
  - Aplicación de descuentos en compras.
  - Registro de cierre de caja con clasificación de medios de pago.

- **Gestión de Ventas**
  - Registro de pagos completos y parciales.
  - Validación de estados de pedidos (Listo, Entregado, Pendiente).

- **Gestión de Inventario**
  - Registro de productos con categorías y stock inicial.
  - Validación de stock mínimo y filtros de inventario.

- **Gestión de Clientes**
  - Registro de clientes con datos obligatorios (DNI, nombre, celular).
  - Validación de duplicados en creación automática de clientes.

- **Control de Usuarios y Ajustes**
  - Creación y edición de cuentas de usuario con roles y permisos.
  - Configuración de cajas registradoras con parámetros obligatorios.


#### 3.1.2. Análisis de Valores Límite

> *Se centra en probar los extremos de los rangos de entrada, ya que es en estos puntos donde suelen aparecer errores.*

**Aplicación en este proyecto:**


- **Gestión de Punto de Venta – Caja**
  - Validación del monto inicial de apertura (mínimo > 0).
  - Conteo físico de dinero en cierre de caja (comparación con saldo calculado).
  - Validación de descuentos (0% – 100%).

- **Gestión de Ventas**
  - Registro de pagos parciales (mínimo 1 unidad monetaria, máximo = saldo pendiente).
  - Cantidad de productos en una venta (mínimo 1, máximo definido por stock).

- **Gestión de Inventario**
  - Stock inicial y stock mínimo (mínimo ≥ 0).
  - Precio de venta y costo de inversión (mínimo > 0).

- **Gestión de Clientes**
  - Validación de longitud de DNI (8 dígitos en Perú).
  - Validación de número de celular (9 dígitos).
  - Fecha de nacimiento (rango válido: mayor de edad).

- **Control de Usuarios y Seguridad**
  - Validación de longitud de contraseñas.
  - Restricciones en número de caracteres para nombre de empresa y RUC.

#### 3.1.3. Tabla de Decisión

>*Modela la lógica de negocio con múltiples condiciones combinadas. Cada columna representa una combinación de condiciones y su acción resultante*

**Aplicación en este proyecto:**
Se utiliza en funcionalidades donde existen **reglas de negocio con múltiples condiciones** que deben evaluarse de manera conjunta para determinar la acción correcta.

- **Gestión de Clientes**
  - Combinación en la validación de creación automática de clientes con DNI único: sin DNI, sin datos, sin nombre.
  - Combinación en el ingreso de datos al enlazar una receta al cliente: sin observaciones, sin optometra, sin fecha.

- **Gestión de Punto de Venta – Caja**
  - Combinación en la venta aplicación de descuentos según tipo de producto, cliente:  Sin cliente, sin adelanto, sin medio de pago, sin caja, sin dni, dni registrado con diferentes nombres.
  - Combinaciones en Registro de ingresos y egresos con clasificación por concepto: Sin concepto, sin numero de dinero.
  - Combinaciones en acciones de cierre de caja según diferencias detectadas (sobrante, faltante, cuadrado): Sin dinero, con decimales no existentes en efectivo, sobrando, faltando.

- **Gestión de Ventas**
  - Combinaciones en Cambio de estado de pedidos (Pendiente, Listo, Entregado) según condiciones de pago y recojo: Venta entregada sin cancelación de pago completo. Entregado sin productos, listo con productos sin stock.
  - Combinaciones en Registro de pagos parciales o completos con actualización automática del saldo pendiente: Pagos mas grandes que la venta completa, pago completo y luego pago parcial.

- **Gestión de Inventario**
  - Combinaciones en Registro de productos con condiciones específicas según categoría (monturas, accesorios): Datos sin llenar.

- **Control de Usuarios y Seguridad**
  - Combinación en acceso al sistema por diferente combinación de roles.
  - Configuración de acceso a cajas registradoras según estado y usuario asignado: acceder a caja no asignada.

#### 3.1.4. Transición de Estados

> *Se modelan los estados posibles, los eventos que provocan transiciones y las acciones resultantes. Sera útil para asegurar cobertura en cubrimiento de estados y transiciones.*

**Aplicación en este proyecto:**
Se aplica principalmente en módulos donde existen flujos secuenciales o dependientes de condiciones previas, asegurando cobertura con que cada transición sea probada.

- **Gestión de Punto de Venta – Caja**
  - Apertura de caja → Estado inicial con monto registrado.
  - Registro de ventas → Estado activo con movimientos de venta y externos asociados.
  - Registro de ingresos/egresos → Estado intermedio con variaciones de saldo. 
  - Cierre de caja → Estado final con consolidación de movimientos y validación de diferencias. 

- **Gestión de Ventas**
  - Pedido creado → Estado **“Pendiente”**. 
  - Pedido procesado o ensamblado → Estado **“Listo”**. 
  - Pedido entregado → Estado **“Entregado”**. 
  - Pedido con pago parcial → Estado **“Pendiente de pago”**.
  - Pedido pagado completamente → Estado **“Cancelado”** (entendido como **“Completamente pagado / Concluido”**). 
  - Pedido finalizado → Estado **“Concluido”**, cuando se registra tanto el pago completo como la entrega. 

- **Gestión de Inventario**
  - Producto registrado → Estado “Activo”. 
  - Producto con stock mínimo → Estado “Alerta”. 
  - Producto agotado → Estado “Sin stock”.
  - Producto deshabilitado → Estado “Inactivo”. 

- **Gestión de Clientes**
  - Cliente registrado → Estado “Activo”. 
  - Cliente con compras → Estado “Frecuente”. 
  - Cliente sin actividad prolongada → Estado “Inactivo”. 

- **Control de Usuarios y Seguridad**
  - Usuario creado → Estado “Activo”. 
  - Usuario desactivado → Estado “Inactivo”. 
  - Usuario con permisos modificados → Estado “Actualizado"

- **Gestión Financiera y Reportes**
  - Cada venta registra el **costo del proveedor** para calcular la **ganancia neta** en el módulo de reportes. 
  - En el **módulo de reportes diarios** se visualizan: 
    - Ventas concluidas (pagadas y entregadas). 
    - Ventas pendientes de entrega. 
    - Ventas con pagos parciales. 
    - Ventas completamente pagadas pero aún no entregadas. 

### 3.2. Criterios de Priorización

La priorización de los casos de prueba se realizó considerando la **criticidad del requisito**, la **frecuencia de uso en el sistema**, el **riesgo de fallo** y el **impacto en la operación del negocio**. 
De esta manera, se asegura que las funcionalidades más críticas y sensibles tengan mayor cobertura y atención durante el proceso de pruebas.

|   Nivel   | Criterio                                                                                                                            |
|:---------:|----------|
| **Alta** | Flujos críticos de negocio (ventas, caja, clientes), manejo de datos sensibles (DNI, pagos), funcionalidades de acceso y seguridad. |
| **Media** | Funcionalidades de uso frecuente con impacto moderado en la operación (reportes, inventario, consultas). |
| **Baja** | Casos borde, funcionalidades auxiliares o de bajo riesgo (visualizaciones secundarias, validaciones menores, filtros adicionales). |

**Justificación aplicada en este proyecto:**
- Los módulos de **Gestión de Clientes, Punto de Venta – Caja y Ventas** se clasifican como **Alta prioridad**, ya que representan el núcleo del negocio y contienen datos sensibles.
- Los módulos de **Logística e Inventario y Reportes/Estadísticas** se consideran de **prioridad Media**, dado que son de uso frecuente pero no afectan directamente la operación inmediata de venta. 
- Funcionalidades como **Dashboard y configuraciones auxiliares** se clasifican como **Baja prioridad**, al ser complementarias y de menor riesgo operativo.

### 3.3. Convenciones de Nomenclatura

#### Identificadores de Módulo

| ID Módulo | Nombre del Módulo |
|:---------:|-------------------|
| CL | Gestión de Clientes (Recetas, compras) |
| CA | Gestión de Punto de Venta – Cajas |
| VE | Gestión de Ventas |
| LO | Gestión de Logística, Inventario y Proveedores |
| SU | Generación de Reportes y Estadísticas |
| US | Control de Usuarios, Permisos y Seguridad |
| DB | Dashboard |

#### Identificadores 
- FN : Funcionalidad
- CP : Caso Prueba
- RF : Requerimiento Funcional

Los casos de prueba siguen el formato:

- **[ID_MOD]** → Código del módulo.
- **[ID_FUN]** → Código del Funcionalidad 
- **CP[NÚMERO_SECUENCIAL]** → Número incremental del caso de prueba para ese requisito.

**Ejemplo:** 
`CL-FN01.CP1` → Primer caso de prueba de funcionalidad en el módulo de Gestión de Clientes. 

---

## 4. Casos de Prueba

### 4.1. Estructura de Casos de Prueba

Cada caso de prueba contiene los siguientes campos:

| Campo | Descripción |
|-------|-------------|
| **ID** | Identificador único del caso de prueba |
| **Requisito** | ID del requisito funcional que valida |
| **Nombre** | Breve título que indique el propósito de la prueba. |
| **Técnica** | Técnica de caja negra utilizada para diseñar el caso. |
| **Precondiciones** | Condiciones que deben cumplirse antes de ejecutar la prueba (estado del sistema, usuario autenticado, datos necesarios, etc.). |
| **Datos de entrada** | Valores o acciones que se ingresan |
| **Pasos** |Secuencia detallada de acciones que debe seguir el evaluador para llevar a cabo la prueba. |
| **Resultado esperado** | Comportamiento correcto del sistema |
| **Resultado obtenido** | Comportamiento real (se completa al ejecutar) |
| **Estado** |  Pasa /  Falla / Bloqueado / Pendiente |
| **Prioridad** | Nivel de importancia del caso (Alta, Media, Baja) según impacto y probabilidad. |
| **Observaciones** | Notas adicionales o defectos encontrados |

---

### 4.2. Desarrollo de los Casos de Prueba

En esta sección se documentarán los casos de prueba específicos organizados por módulo, empleando la estructura definida. Cada conjunto de pruebas se realiza encima de una misma base de datos en el entorno QA. Se utilizarán la técnicas de caja negra más apropiadas según la naturaleza del módulo y sus funcionalidades:
>*CATALOGO DE PRUEBAS: [Link](https://docs.google.com/spreadsheets/d/1HXnoMWt0sbGWXl5WDc8nUDHpvwH671bN-JVde19SBXQ/edit?usp=sharing)*

---

#### 4.2.1.	CL - Gestión de Clientes (Recetas, compras)
<p style="text-align:center; font-weight:bold;">FN-01: Obtencion de producto por código </p>

### CL-FN01.CP1

###### Funcionalidad
| Campo | Detalle |
| ------ | ------ |
| **ID** | CL-FN01.CP1 |
| **Requisito Asociado** | RF-001 |
| **Nombre** | Registro manual de cliente válido |
| **Técnicas** | PE |
| **Precondiciones** | Módulo clientes habilitado, usuario autenticado |
| **Datos de entrada** | DNI: 8 dígitos válidos, Nombre, Celular: 9 dígitos |
| **Pasos de Ejecución** | 1. Ingresar datos obligatorios <br> 2. Guardar cliente <br> 3. Consultar cliente |
| **Resultado esperado** | Cliente registrado correctamente y visible en listado |
| **Resultado obtenido** | [Por completar] |
| **Estado** | ⬜ |
| **Prioridad** | Alta |
| **Observaciones** | Flujo básico exitoso |

--------------------------------------------------------------------------------
### CL-FN01.CP2
###### Funcionalidad
| Campo | Detalle |
| ------ | ------ |
| **ID** | CL-FN01.CP2 |
| **Requisito Asociado** | RF-001 |
| **Nombre** | Validación de longitud límite de DNI |
| **Técnicas** | AVL |
| **Precondiciones** | Módulo clientes habilitado |
| **Datos de entrada** | DNI con 7 dígitos (Límite inferior) |
| **Pasos de Ejecución** | 1. Ingresar DNI inválido <br> 2. Llenar resto de datos <br> 3. Guardar cliente |
| **Resultado esperado** | Error de validación en pantalla, no permite guardar |
| **Resultado obtenido** | [Por completar] |
| **Estado** | ⬜ |
| **Prioridad** | Alta |
| **Observaciones** | Límite inferior de validación. |

--------------------------------------------------------------------------------
### CL-FN01.CP3
###### Funcionalidad
| Campo | Detalle |
| ------ | ------ |
| **ID** | CL-FN01.CP3 |
| **Requisito Asociado** | RF-001 |
| **Nombre** | Registro con campos obligatorios vacíos |
| **Técnicas** | TD |
| **Precondiciones** | Módulo clientes habilitado |
| **Datos de entrada** | Se ingresa DNI, pero se deja "Nombre completo" y "Celular" en blanco |
| **Pasos de Ejecución** | 1. Ingresar solo DNI <br> 2. Intentar guardar cliente |
| **Resultado esperado** | El sistema impide el guardado y resalta en rojo los campos nombre y celular indicando que son obligatorios |
| **Resultado obtenido** | [Por completar] |
| **Estado** | ⬜ |
| **Prioridad** | Alta |
| **Observaciones** | Validación de integridad. |

--------------------------------------------------------------------------------
### CL-FN01.CP4
###### Funcionalidad
| Campo | Detalle |
| ------ | ------ |
| **ID** | CL-FN01.CP4 |
| **Requisito Asociado** | RF-001 |
| **Nombre** | Validación de longitud de celular |
| **Técnicas** | AVL |
| **Precondiciones** | Módulo clientes habilitado |
| **Datos de entrada** | Celular con 8 dígitos (ej. 98765432) |
| **Pasos de Ejecución** | 1. Ingresar datos de cliente <br> 2. Ingresar número de 8 dígitos <br> 3. Guardar |
| **Resultado esperado** | Error de validación, el sistema exige exactamente 9 dígitos para el celular peruano |
| **Resultado obtenido** | [Por completar] |
| **Estado** | ⬜ |
| **Prioridad** | Media |
| **Observaciones** | Validar longitud inferior límite. |

###### Prueba de Equivalencia



### CL-FN02.CP1
###### Funcionalidad
| Campo | Detalle |
| ------ | ------ |
| **ID** | CL-FN02.CP1 |
| **Requisito Asociado** | RF-002 |
| **Nombre** | Creación automática con DNI existente |
| **Técnicas** | TD |
| **Precondiciones** | Caja abierta, compra en curso, DNI ya existe en BD |
| **Datos de entrada** | DNI: "12345678" (Previamente registrado) |
| **Pasos de Ejecución** | 1. Generar orden de venta <br> 2. Ingresar DNI <br> 3. Confirmar venta |
| **Resultado esperado** | El sistema recupera el cliente existente, no crea duplicado y asocia la compra |
| **Resultado obtenido** | [Por completar] |
| **Estado** | ⬜ |
| **Prioridad** | Alta |
| **Observaciones** | Evita duplicidad de datos en la base de datos. |

--------------------------------------------------------------------------------
### CL-FN02.CP2
###### Funcionalidad
| Campo | Detalle |
| ------ | ------ |
| **ID** | CL-FN02.CP2 |
| **Requisito Asociado** | RF-002 |
| **Nombre** | Creación automática de cliente nuevo en compra |
| **Técnicas** | PE |
| **Precondiciones** | Caja abierta, DNI NO existe en el sistema |
| **Datos de entrada** | DNI: "87654321", Nombre: "Juan Perez" |
| **Pasos de Ejecución** | 1. Generar orden de venta <br> 2. Ingresar DNI nuevo y Nombre <br> 3. Confirmar venta |
| **Resultado esperado** | El sistema crea un cliente nuevo automáticamente y lo asocia a la orden de venta actual |
| **Resultado obtenido** | [Por completar] |
| **Estado** | ⬜ |
| **Prioridad** | Alta |
| **Observaciones** | Integración exitosa entre Punto de Venta y Clientes. |

### CL-FN03.CP1 

###### Funcionalidad
| Campo | Detalle |
| ------ | ------ |
| **ID** | CL-FN03.CP1 |
| **Requisito Asociado** | RF-003 |
| **Nombre** | Recuperación de historial de compras |
| **Técnicas** | TE |
| **Precondiciones** | Cliente "Activo" con al menos 1 venta concluida |
| **Datos de entrada** | Buscar por DNI del cliente |
| **Pasos de Ejecución** | 1. Buscar cliente <br> 2. Acceder a historial de compras |
| **Resultado esperado** | Muestra fecha, productos, estado del pedido, total y métodos de pago |
| **Resultado obtenido** | [Por completar] |
| **Estado** | ⬜ |
| **Prioridad** | Alta |
| **Observaciones** | Consulta de históricos correcta. |

### CL-FN04.CP1
###### Funcionalidad
| Campo | Detalle |
| ------ | ------ |
| **ID** | CL-FN04.CP1 |
| **Requisito Asociado** | RF-004 |
| **Nombre** | Registro de nueva receta médica |
| **Técnicas** | TE |
| **Precondiciones** | Usuario Optómetra autenticado, cliente registrado |
| **Datos de entrada** | Esfera, cilindro, eje, DIP, Tipo de lente |
| **Pasos de Ejecución** | 1. Seleccionar cliente <br> 2. Registrar parámetros ópticos <br> 3. Guardar receta |
| **Resultado esperado** | Historial clínico actualizado cronológicamente con la nueva receta |
| **Resultado obtenido** | [Por completar] |
| **Estado** | ⬜ |
| **Prioridad** | Alta |
| **Observaciones** | Validación de flujo clínico. |




<p style="text-align:center; font-weight:bold;">FN-02: Obtencion de producto por código </p>

#### 4.2.2.	CA - Gestión de Punto de Venta – Cajas
<p style="text-align:center; font-weight:bold;">FN-05: Apertura de Caja </p>

##### CA-FN05.CP1: PE
| Cod. | Campo | Clase Válida | Clases No Válidas |
|------|-------|--------------|-------------------|
| **CA-PE01** | Monto Inicial | Monto numérico positivo (ej. S/ 100). | Monto vacío o no numérico. |

##### CA-FN05.CP2: PE
| Cod. | Campo | Clase Válida | Clases No Válidas |
|------|-------|--------------|-------------------|
| **CA-PE02** | Validación de Monto | S/ 100 (Monto válido). | S/ -10 (Monto negativo). |

##### CA-FN05.CP3: AVL
| Cod. | Campo | Límite Inferior Válido | Límite Inferior No Válido | Límite Superior Válido | Límite Superior No Válido |
|------|-------|-------------------------|---------------------------|------------------------|---------------------------|
| **CA-VL01** | Monto Inicial | S/ 0.01. | S/ 0.00. | S/ 1,000,000. | S/ 1,000,001. |


<p style="text-align:center; font-weight:bold;">FN-06: Obtención de producto por código </p>

##### CA-FN06.CP1: PE
| Cod. | Campo | Clase Válida | Clases No Válidas |
|------|-------|--------------|-------------------|
| **CA-PE03** | Código de Producto | Código existente en inventario. | Código no registrado. |

##### CA-FN06.CP2: PE
| Cod. | Campo | Clase Válida | Clases No Válidas |
|------|-------|--------------|-------------------|
| **CA-PE04** | Existencia de Producto | Producto con stock > 0. | Producto con stock 0. |

##### CA-FN06.CP3: PE
| Cod. | Campo | Clase Válida | Clases No Válidas |
|------|-------|--------------|-------------------|
| **CA-PE05** | Formato de Código | Alfanumérico (SKU). | Caracteres especiales no permitidos. |

<p style="text-align:center; font-weight:bold;">FN-07: Aplicación de descuentos a productos </p>

##### CA-FN07.CP1: AVL
| Cod. | Campo | Límite Inferior Válido | Límite Inferior No Válido | Límite Superior Válido | Límite Superior No Válido |
|------|-------|-------------------------|---------------------------|------------------------|---------------------------|
| **CA-VL02** | Monto de Descuento | S/ 1.00. | S/ 0.00. | S/ [Precio Total]. | > S/ [Precio Total]. |

##### CA-FN07.CP2: TD
| Condición | Caso 1 | Caso 2 | Acción Sistema |
|-----------|:---:|:---:|----------------|
| Código Válido | SÍ | SÍ | **Caso 1:** Descuento aplicado. |
| Descuento $\le$ Precio | SÍ | NO | **Caso 2:** Error: Descuento inválido. |

<p style="text-align:center; font-weight:bold;">FN-08: Registro de ventas a la caja </p>

##### CA-FN08.CP1: PE
| Cod. | Campo | Clase Válida | Clases No Válidas |
|------|-------|--------------|-------------------|
| **CA-PE06** | Producto de compra | Producto enlazado | Ningun producto enlazado en la compra |

##### CA-FN08.CP2: AVL
| Cod. | Campo | Límite Inferior Válido | Límite Inferior No Válido | Límite Superior Válido | Límite Superior No Válido |
|------|-------|-------------------------|---------------------------|------------------------|---------------------------|
| **CA-VL03** | Cantidad de Venta | 1 unidad. | 0 unidades. | [Stock Actual]. | > [Stock Actual]. |

##### CA-FN08.CP3: TE
```mermaid
stateDiagram-v2
    Abierta --> Con_Movimiento : Registrar Venta
    Con_Movimiento --> Con_Movimiento : Venta Adicional
```



<p style="text-align:center; font-weight:bold;">FN-09: Asociación de un vendedor a la venta </p>

##### CA-FN09.CP1: PE/TD
| Cod. | Condición | Vendedor Registrado | Acción Sistema |
|------|-----------|:---:|----------------|
| **CA-TD01** | Asociación | SÍ | Venta registrada correctamente vinculada al vendedor. |

<p style="text-align:center; font-weight:bold;">FN-10: Asociación de un cliente a la venta </p>

##### CA-FN10.CP1: PE/TD
| Cod. | Condición | Cliente Nuevo (No registrado) | Acción Sistema |
|------|-----------|:---:|----------------|
| **CA-TD02** | Registro Auto | SÍ | Cliente creado automáticamente y vinculado a la venta actual. |

<p style="text-align:center; font-weight:bold;">FN-11: Generación visual de comprobante de venta </p>

##### CA-FN11.CP1: PE/TD
| Cod. | Condición | Datos (Cliente, Total, Pago) | Acción Sistema |
|------|-----------|:---:|----------------|
| **CA-TD03** | Visualización | COMPLETOS | Genera comprobante visual con desglose de productos y totales. |

<p style="text-align:center; font-weight:bold;">FN-12: Generación de ingresos y egresos de caja </p>

##### CA-FN12.CP1: PE
| Cod. | Campo | Clase Válida | Clases No Válidas |
|------|-------|--------------|-------------------|
| **CA-PE07** | Registro de Ingreso | Datos completos (Monto: 200, Concepto: Abono). | Monto vacío o concepto no definido. |

##### CA-FN12.CP2: AVL
| Cod. | Campo | Límite Inferior Válido | Límite Inferior No Válido | Límite Superior Válido | Límite Superior No Válido |
|------|-------|-------------------------|---------------------------|------------------------|---------------------------|
| **CA-VL04** | Monto de Movimiento | S/ 0.01 | S/ 0.00 | S/ 10,000.00 | S/ -50.00 (Negativo). |

##### CA-FN12.CP3: TE
```mermaid
stateDiagram-v2
    Abierta --> Con_Movimiento : Registrar Ingreso/Egreso
    Con_Movimiento --> Con_Movimiento : Movimientos adicionales
    note right of Con_Movimiento : Estado actualizado en historial
```

##### CA-FN12.CP4: AVL/PE
| Cod. | Campo | Clase Válida | Clases No Válidas |
|------|-------|--------------|-------------------|
| **CA-PE08** | Campo Concepto | Texto alfanumérico. | Campo vacío o solo caracteres especiales. |

<p style="text-align:center; font-weight:bold;">FN-13: Cálculo automático de dinero en la caja </p>

##### CA-FN13.CP1: PE
| Cod. | Campo | Clase Válida | Clases No Válidas |
|------|-------|--------------|-------------------|
| **CA-PE09** | Cuadre de Caja | Conteo físico == Saldo sistema. | Monto físico no numérico. |

##### CA-FN13.CP2: AVL
| Cod. | Campo | Límite Válido (Diferencia) | Límite No Válido | Resultado Esperado |
|------|-------|----------------------------|------------------|--------------------|
| **CA-VL05** | Arqueo Físico | S/ 1000.00 (Exacto) | S/ 950.00 (Faltante) | Muestra Diferencia: -50. |

<p style="text-align:center; font-weight:bold;">FN-14: Recuperación de historial de caja al ser cerrada </p>

##### CA-FN14.CP1: TD
| Condición | Caja Cerrada | Movimientos Registrados | Acción Sistema |
|-----------|:---:|:---:|----------------|
| Reporte Consolidado | SÍ | SÍ | Reporte muestra ingresos/egresos clasificados por medio de pago (Yape/Efectivo). |

#### Tecnicas de pruebas utilizadas: (PE,AVL,TE,TD)
#### Partición de equivalencia
| Cod.       | Campo                  | Clase Válida | Clases No Válidas |
|------------|------------------------|--------------|-------------------|
|            |                        |              |                   |
|            |                        |              |                   |
|            |                        |              |                   |
|            |                        |              |                   |
|            |                        |              |                   |

#### Valores Límite
| Cod.       | Campo                  | Límite Inferior Válido | Límite Inferior No Válido | Límite Superior Válido | Límite Superior No Válido |
|------------|------------------------|-------------------------|---------------------------|------------------------|---------------------------|
|            |                        |                         |                           |                        |                           |
|            |                        |                         |                           |                        |                           |
|            |                        |                         |                           |                        |                           |
|            |                        |                         |                           |                        |                           |

#### Transición de estados
@startuml
[*] --> Caja_Cerrada

Caja_Cerrada --> Caja_Abierta : Registrar apertura con monto válido
Caja_Abierta --> Caja_Cerrada : Cierre de caja

@enduml

#### Tablas de Decisión
| Cod.       | Nombre Completo | Institución | País | Correo Inst. | Acción Sistema |
|------------|-----------------|-------------|------|--------------|----------------|
|            |                 |             |      |              |                |
|            |                 |             |      |              |                |
|            |                 |             |      |              |                |
|            |                 |             |      |              |                |
|            |                 |             |      |              |                |





<p style="text-align:center; font-weight:bold;">FN-06: Obtencion de producto por código </p>
<p style="text-align:center; font-weight:bold;">FN-07: Registro de ventas a la caja </p>

#### Funcionalidad

| Campo               | Detalle |
|---------------------|---------|
| **ID**              | CPF-CA-05.1 |
| **Requisito Asociado** | RF-005 |
| **Nombre**          | Registro manual de cliente válido |
| **Técnicas**        | PE |
| **Precondiciones**  | Sistema operativo activo, módulo clientes habilitado |
| **Datos de entrada**| DNI válido, nombre completo, celular |
| **Pasos de Ejecución** | 1. Ingresar datos obligatorios <br> 2. Guardar cliente <br> 3. Consultar cliente |
| **Resultado esperado** | Cliente registrado correctamente |
| **Resultado obtenido** | [Por completar] |
| **Estado**          | ⬜ |
| **Prioridad**       | Alta |
| **Observaciones**   | Validar duplicados |

---

#### Funcionalidad
| Campo               | Detalle |
|---------------------|---------|
| **ID**              | CPF-CL-RF001-02 |
| **Requisito Asociado** | RF-001 |
| **Nombre**          | Registro manual con datos inválidos |
| **Técnicas**        | PE |
| **Precondiciones**  | Módulo clientes habilitado |
| **Datos de entrada**| DNI vacío, nombre incompleto |
| **Pasos de Ejecución** | 1. Ingresar datos inválidos <br> 2. Guardar cliente <br> 3. Consultar cliente |
| **Resultado esperado** | Error de validación mostrado |
| **Resultado obtenido** | [Por completar] |
| **Estado**          | ⬜ |
| **Prioridad**       | Alta |
| **Observaciones**   | Verificar mensajes de error |

---

#### Funcionalidad

| Campo               | Detalle |
|---------------------|---------|
| **ID**              | CPF-CL-RF001-03 |
| **Requisito Asociado** | RF-001 |
| **Nombre**          | Validación de longitud de DNI |
| **Técnicas**        | AVL |
| **Precondiciones**  | Módulo clientes habilitado |
| **Datos de entrada**| DNI con menos de 8 dígitos |
| **Pasos de Ejecución** | 1. Ingresar DNI inválido <br> 2. Guardar cliente <br> 3. Consultar cliente |
| **Resultado esperado** | Error de validación mostrado |
| **Resultado obtenido** | [Por completar] |
| **Estado**          | ⬜ |
| **Prioridad**       | Media |
| **Observaciones**   | Validar extremos de longitud |


#### 4.2.3.	VE - Gestión de Ventas
<p style="text-align:center; font-weight:bold;">FN-12: Consulta de Ventas y Resumen Detallado</p>

##### VE-FN12.CP1 : PE

| Cod. | Campo | Clase Válida | Clases No Válidas |
|------|-------|--------------|-------------------|
| **VE-PE01** | Visualización de Descuento | Venta guardada con un descuento válido del 10% en el historial. | Detalle de venta con valores de descuento negativos o inconsistentes. |

#### Funcionalidad

| Campo | Detalle |
|-------|---------|
| **ID** | VE-FN12.CP1 |
| **Requisito Asociado** | RF-012 |
| **Nombre** | Visualización histórica de descuento |
| **Técnica** | PE |
| **Precondiciones** | Existe una venta previa registrada con un descuento del 10% en caja. |
| **Datos de entrada** | ID Orden: 1045 |
| **Pasos de Ejecución** | 1. Ingresar al módulo de Gestión de Ventas.<br>2. Buscar la orden por su identificador único.<br>3. Abrir el resumen detallado de la venta. |
| **Resultado esperado** | El panel muestra correctamente reflejado el campo "Descuento" con el valor exacto deducido en caja. |
| **Resultado obtenido** | [Por completar] |
| **Estado** | ⬜ |
| **Prioridad** | Alta |
| **Observaciones** | Reorientado a consulta histórica para evitar duplicidad con el módulo de Caja. |

---

##### VE-FN12.CP2 : TD

| ¿La venta incluye descuento registrado? | SÍ | NO | SÍ |
|---|:---:|:---:|:---:|
| ¿El total guardado coincide con: Subtotal - Descuento? | SÍ | SÍ | NO |
| **Acción / Resultado esperado en Interfaz** | | | |
| Mostrar resumen con datos íntegros y correctos | **X** | **X** | |
| Desplegar alerta de inconsistencia o error de lectura | | | **X** |

#### Funcionalidad

| Campo | Detalle |
|-------|---------|
| **ID** | VE-FN12.CP2 |
| **Requisito Asociado** | RF-012 |
| **Nombre** | Sincronización matemática de totales |
| **Técnica** | TD |
| **Precondiciones** | Venta guardada con múltiples ítems y un descuento global del 10%. |
| **Datos de entrada** | Comprobante: V-099, Subtotal: S/ 200.00 |
| **Pasos de Ejecución** | 1. Consultar el detalle del comprobante histórico en el visor de ventas. |
| **Resultado esperado** | El sistema calcula e imprime en pantalla de forma exacta: Total = Subtotal - Descuento (S/ 180.00). |
| **Resultado obtenido** | [Por completar] |
| **Estado** | ⬜ |
| **Prioridad** | Alta |
| **Observaciones** | Validación de consistencia matemática basada en la Tabla de Decisión de auditoría. |

---

##### VE-FN12.CP3 : PE

| Cod. | Campo | Clase Válida | Clases No Válidas |
|------|-------|--------------|-------------------|
| **VE-PE02** | Filtro por Estado | Selección de estados parametrizados ("Pendiente", "Listo", "Entregado"). | Valores nulos, vacíos o strings alterados directamente en la URL. |

#### Funcionalidad

| Campo | Detalle |
|-------|---------|
| **ID** | VE-FN12.CP3 |
| **Requisito Asociado** | RF-012 |
| **Nombre** | Filtro por estado de pedido |
| **Técnica** | PE |
| **Precondiciones** | Base de datos cargada con órdenes en estados combinados en el entorno QA. |
| **Datos de entrada** | Criterio de búsqueda: "Pendiente" |
| **Pasos de Ejecución** | 1. Acceder al módulo de consultas de ventas.<br>2. Desplegar filtros y seleccionar estado "Pendiente". |
| **Resultado esperado** | La lista se actualiza mostrando de forma exclusiva las órdenes que no han sido concluidas. |
| **Resultado obtenido** | [Por completar] |
| **Estado** | ⬜ |
| **Prioridad** | Media |
| **Observaciones** | Filtro avanzado de auditoría del flujo comercial. |

---

<p style="text-align:center; font-weight:bold;">FN-13: Cambio de Estado de Pedidos</p>

##### VE-FN13.CP1 : TE

```plantuml
@startuml
[*] --> Pedido_Pendiente
Pedido_Pendiente --> Pedido_Listo : Laboratorio confirma ensamblado
Pedido_Listo --> Pedido_Entregado : Entrega física y cobro
@enduml

```

#### Funcionalidad

| Campo | Detalle |
| --- | --- |
| **ID** | VE-FN13.CP1 |
| **Requisito Asociado** | RF-013 |
| **Nombre** | Transición de estado válida |
| **Técnica** | TE |
| **Precondiciones** | El pedido existe previamente guardado en el estado inicial "Pendiente". |
| **Datos de entrada** | ID Orden: 1045, Acción: "Marcar como Listo" |
| **Pasos de Ejecución** | 1. Buscar el pedido pendiente en el listado general.<br><br>2. Hacer clic en el botón de acción "Listo". |
| **Resultado esperado** | El estado cambia a "LISTO", guardando de forma automática la fecha, hora y el usuario logueado. |
| **Resultado obtenido** | [Por completar] |
| **Estado** | ⬜ |
| **Prioridad** | Alta |
| **Observaciones** | Registro de auditoría interna del ciclo de vida de la orden. |

---

##### VE-FN13.CP2 : TE

```plantuml
@startuml
Pedido_Listo --> Pedido_Entregado : Acción de entrega terminada
Pedido_Entregado --> [*] : Estado cerrado bloqueado
@enduml

```

#### Funcionalidad

| Campo | Detalle |
| --- | --- |
| **ID** | VE-FN13.CP2 |
| **Requisito Asociado** | RF-013 |
| **Nombre** | Bloqueo de cambio ilegal en estado final |
| **Técnica** | TE |
| **Precondiciones** | El pedido se encuentra guardado en su estado final de cierre "Entregado". |
| **Datos de entrada** | ID Orden: 1020, Acción: Intentar modificar estado |
| **Pasos de Ejecución** | 1. Consultar el detalle del pedido ya entregado en la plataforma.<br><br>2. Intentar alterar su estado. |
| **Resultado esperado** | Los controles de cambio de estado se muestran completamente inactivos (propiedad disabled). |
| **Resultado obtenido** | [Por completar] |
| **Estado** | ⬜ |
| **Prioridad** | Alta |
| **Observaciones** | Restricción de seguridad del estado final concluido de la óptica. |

---
<p style="text-align:center; font-weight:bold;">FN14: Registro de Pagos Completos o Parciales</p>

##### VE-FN14.CP1 : AVL

| Cod. | Campo | Límite Inferior Válido | Límite Inferior No Válido | Límite Superior Válido | Límite Superior No Válido |
| --- | --- | --- | --- | --- | --- |
| **VE-VL01** | Monto de Abono Parcial | S/ 0.01 | S/ 0.00 | S/ 199.99 | S/ 200.01 *(Excede saldo)* |

#### Funcionalidad

| Campo | Detalle |
| --- | --- |
| **ID** | VE-FN14.CP1 |
| **Requisito Asociado** | RF-014 |
| **Nombre** | Registro de pago parcial (Abono) |
| **Técnica** | AVL |
| **Precondiciones** | Venta registrada previamente con un Total = S/ 200.00 y Saldo = S/ 200.00. |
| **Datos de entrada** | Monto abono: S/ 50.00, Medio: "Yape" |
| **Pasos de Ejecución** | 1. Seleccionar la venta en la interfaz.<br><br>2. Registrar pago parcial de S/ 50.00.<br><br>3. Confirmar transacción. |
| **Resultado esperado** | El saldo pendiente se actualiza automáticamente a S/ 150.00 y el estado cambia a Parcial. |
| **Resultado obtenido** | [Por completar] |
| **Estado** | ⬜ |
| **Prioridad** | Alta |
| **Observaciones** | Validar que la operación genere un registro automático en el log de trazabilidad (RN-002), detallando usuario, fecha/hora, monto del abono y saldo resultante, además de impactar el historial de movimientos de la caja abierta. |

---

##### VE-FN14.CP2 : AVL

| Cod. | Campo | Límite Inferior Válido | Límite Inferior No Válido | Límite Superior Válido | Límite Superior No Válido |
| --- | --- | --- | --- | --- | --- |
| **VE-VL01** | Límite de deudor exacto | S/ 0.01 | S/ 0.00 | S/ 100.00 | S/ 100.01 *(Invalido)* |

#### Funcionalidad

| Campo | Detalle |
| --- | --- |
| **ID** | VE-FN14.CP2 |
| **Requisito Asociado** | RF-014 |
| **Nombre** | Error por sobrepago de saldo pendiente |
| **Técnica** | AVL |
| **Precondiciones** | Venta registrada con un saldo deudor exacto remanente de S/ 100.00. |
| **Datos de entrada** | Monto abono: S/ 105.00 |
| **Pasos de Ejecución** | 1. Intentar registrar un pago mayor al saldo pendiente de la venta.<br><br>2. Hacer clic en Guardar. |
| **Resultado esperado** | El sistema bloquea el guardado e indica en pantalla: "El monto no puede superar el saldo". |
| **Resultado obtenido** | [Por completar] |
| **Estado** | ⬜ |
| **Prioridad** | Alta |
| **Observaciones** | Control de excedentes financieros e integridad del flujo de cobro. |

---

##### VE-FN14.CP3 : AVL

| Cod. | Campo | Límite Inferior Válido | Límite Inferior No Válido | Límite Superior Válido | Límite Superior No Válido |
| --- | --- | --- | --- | --- | --- |
| **VE-VL01** | Cierre total de cuenta | S/ 0.01 | S/ 0.00 | S/ 150.00 *(Exacto)* | S/ 150.01 |

#### Funcionalidad

| Campo | Detalle |
| --- | --- |
| **ID** | VE-FN14.CP3 |
| **Requisito Asociado** | RF-014 |
| **Nombre** | Pago exacto (Saldar cuenta) |
| **Técnica** | AVL |
| **Precondiciones** | Venta registrada con un saldo deudor remanente de S/ 150.00. |
| **Datos de entrada** | Monto abono: S/ 150.00, Medio: "Efectivo" |
| **Pasos de Ejecución** | 1. Seleccionar la orden.<br><br>2. Registrar un abono por el valor idéntico a la deuda total.<br><br>3. Guardar. |
| **Resultado esperado** | El saldo de la deuda se reduce a S/ 0.00 y el estado cambia automáticamente a "Cancelado" (Pagado). |
| **Resultado obtenido** | [Por completar] |
| **Estado** | ⬜ |
| **Prioridad** | Alta |
| **Observaciones** | Cierre total del saldo deudor y conclusión automática de la transacción. |

---

#### 4.2.4.	LO - Gestión de Logística, Inventario y Proveedores

<p style="text-align:center; font-weight:bold;">FN-15: Registro y Edición de Productos</p>

##### LO-FN15.CP1 : PE

| Cod. | Campo Analizado | Clase Válida | Clases No Válidas |
|------|-----------------|--------------|-------------------|
| **LO-PE01** | Categoría vs Características | Selección de "Monturas" habilitando de forma obligatoria campos Marca, Material, Género y Modelo-Talla. | Envío de datos de Montura seleccionando la categoría "Accesorios" o "Lunas". |

#### Funcionalidad

| Campo | Detalle |
|-------|---------|
| **ID** | LO-FN15.CP1 |
| **Requisito Asociado** | RF-015 |
| **Nombre** | Adaptación y registro válido de producto tipo Montura |
| **Técnicas** | PE |
| **Precondiciones** | Sesión activa con rol autorizado; pantalla "Nuevo Producto" desplegada. |
| **Datos de entrada** | Categoría: "Monturas", Proveedor: "Proveedor Genérico", Marca: "Ray-Ban", Material: "TR", Género: "Unisex", Modelo - Talla: "54-20-80", Costo: 50.00, Precio Venta: 120.00, Stock Actual: 20, Stock Mínimo: 5 |
| **Pasos de Ejecución** | 1. Seleccionar categoría "Monturas" en el formulario.<br>2. Diligenciar los campos obligatorios clínicos inyectados en la sección de características.<br>3. Ingresar precios y existencias iniciales.<br>4. Hacer clic en "Actualizar" o "Guardar". |
| **Resultado esperado** | El producto se registra con éxito en la base de datos PostgreSQL, se cierra el formulario y se visualiza en el inventario general de la sucursal. |
| **Resultado obtenido** | [Por completar] |
| **Estado** | ⬜ |
| **Prioridad** | Alta |
| **Observaciones** | Valida la adaptabilidad de la UI ante el flujo nativo de productos ópticos. |

---
##### LO-FN15.CP2 : PE

| Cod. | Campo Analizado | Clase Válida | Clases No Válidas |
|------|-----------------|--------------|-------------------|
| **LO-PE02** | Flexibilidad de Margen Comercial | Registro de productos con Precio de Venta menor o igual al Costo para estrategias de liquidación u ofertas (Valores $> 0.00$). | Registro de precios o costos menores o iguales a cero ($\le 0.00$). |

#### Funcionalidad

| Campo | Detalle |
|-------|---------|
| **ID** | LO-FN15.CP2 |
| **Requisito Asociado** | RF-015 |
| **Nombre** | Registro válido de producto con precio menor al costo por estrategia de oferta/liquidación |
| **Técnicas** | PE |
| **Precondiciones** | Formulario "Nuevo Producto" o "Editar Producto" abierto en el sistema. |
| **Datos de entrada** | Categoría: "Lunas", Proveedor: "Proveedor Genérico", Costo (S/.): 100.00, Precio Venta (S/.): 85.00, Stock Actual: 10 |
| **Pasos de Ejecución** | 1. Completar los datos de información general.<br>2. En la sección Precios y Stock, digitar un precio de venta inferior al costo base (simulando un remate).<br>3. Hacer clic en el botón de confirmación. |
| **Resultado esperado** | El sistema procesa el guardado exitosamente, permitiendo el margen negativo para campañas comerciales y mostrando el producto en la tabla de inventario. |
| **Resultado obtenido** | [Por completar] |
| **Estado** | ⬜ |
| **Prioridad** | Alta |
| **Observaciones** | Verifica que el sistema no restrinja los flujos de ofertas o liquidaciones de la sucursal. |

---

##### LO-FN15.CP3 : PE

| Cod. | Campo Analizado | Clase Válida | Clases No Válidas |
|------|-----------------|--------------|-------------------|
| **LO-PE03** | Validación de Atributos Requeridos | Envío de formulario con campos marcados con asterisco (*) totalmente diligenciados. | Intento de guardado dejando vacíos los inputs obligatorios ("Marca", "Modelo - Talla"). |

#### Funcionalidad

| Campo | Detalle |
|-------|---------|
| **ID** | LO-FN15.CP3 |
| **Requisito Asociado** | RF-015 |
| **Nombre** | Rechazo de guardado por omisión de campos obligatorios vacíos |
| **Técnicas** | PE |
| **Precondiciones** | Formulario de alta o edición desplegado en la interfaz. |
| **Datos de entrada** | Categoría: "Monturas", Marca: "", Modelo - Talla: "", Costo: 40.00, Precio Venta: 90.00 |
| **Pasos de Ejecución** | 1. Seleccionar la categoría de Monturas.<br>2. Omitir el ingreso de texto en las casillas requeridas de Marca y Modelo - Talla.<br>3. Intentar procesar la transacción presionando "Actualizar/Guardar". |
| **Resultado esperado** | El formulario no se procesa, la pantalla se congela y los campos "Marca *" y "Modelo - Talla *" se resaltan en color de alerta indicando que son obligatorios. |
| **Resultado obtenido** | [Por completar] |
| **Estado** | ⬜ |
| **Prioridad** | Alta |
| **Observaciones** | Validación estricta del comportamiento de controles requeridos del frontend. |

---

<p style="text-align:center; font-weight:bold;">FN-16: Control de Stock y Ajustes de Inventario</p>

##### LO-FN16.CP1 : TE

```plantuml
@startuml
[*] --> Stock_Actual_201
Stock_Actual_201 --> Tipo_Movimiento_Entrada : Seleccionar "Entrada"
Tipo_Movimiento_Entrada --> Cantidad_Ingresada : Digitar Cantidad = 1
Cantidad_Ingresada --> Previsualizacion_Calculada : Sistema proyecta "Stock después: 202"
Previsualizacion_Calculada --> Stock_Confirmado_202 : Clic en "Confirmar Ajuste"
Stock_Confirmado_202 --> [*]
@enduml
```
#### Funcionalidad

| Campo | Detalle |
| --- | --- |
| **ID** | LO-FN16.CP1 |
| **Requisito Asociado** | RF-016 |
| **Nombre** | Ajuste manual de stock ascendente por movimiento de Entrada |
| **Técnicas** | TE |
| **Precondiciones** | Producto seleccionado "MON-001" con código "M16" cargado en el modal; Stock actual = 201. |
| **Datos de entrada** | Tipo de Movimiento: "Entrada", Cantidad: 1 |
| **Pasos de Ejecución** | 1. Hacer clic en el control "Ajustar Stock" del producto M16.<br><br>2. Seleccionar "Entrada" en Tipo de Movimiento.<br><br>3. Digitar la cantidad de 1 en el input correspondiente.<br><br>4. Verificar la etiqueta dinámica de proyección.<br><br>5. Presionar "Confirmar Ajuste". |
| **Resultado esperado** | El modal se cierra, la pantalla proyecta temporalmente "Stock después del ajuste: 202" antes de guardar, y la tabla de inventario refresca reflejando un Stock Actual final de 202 unidades. |
| **Resultado obtenido** | [Por completar] |
| **Estado** | ⬜ |
| **Prioridad** | Alta |
| **Observaciones** | Valida la consistencia matemática y refresco asíncrono de transiciones manuales de almacén. |

---

##### LO-FN16.CP2 : AVL

| Cod. | Campo Analizado | Límite Inferior Válido | Límite Inferior No Válido | Límite Superior Válido | Límite Superior No Válido |
| --- | --- | --- | --- | --- | --- |
| **LO-VL01** | Egreso de Almacén (Salidas) | Cantidad igual al Stock Actual (Stock final resultante = 0). | Cantidad mayor al Stock Actual (Fuerza Stock final negativo). | N/A | N/A |

#### Funcionalidad

| Campo | Detalle |
| --- | --- |
| **ID** | LO-FN16.CP2 |
| **Requisito Asociado** | RF-016 |
| **Nombre** | Bloqueo de ajuste de stock por Salida mayor al inventario disponible |
| **Técnicas** | AVL |
| **Precondiciones** | Modal de ajuste de stock abierto para el código "M16"; Stock actual = 201. |
| **Datos de entrada** | Tipo de Movimiento: "Salida", Cantidad: 202 |
| **Pasos de Ejecución** | 1. Seleccionar la opción de movimiento de "Salida".<br><br>2. Digitar una cantidad que supere las existencias en tiempo real (202).<br><br>3. Evaluar la previsualización del sistema.<br><br>4. Intentar presionar "Confirmar Ajuste". |
| **Resultado esperado** | El sistema bloquea el botón de confirmación o arroja un mensaje de error impidiendo la ejecución debido a la regla de negocio que prohíbe balances o stocks negativos en almacén (RN-LO-005). |
| **Resultado obtenido** | [Por completar] |
| **Estado** | ⬜ |
| **Prioridad** | Alta |
| **Observaciones** | Caso de borde crítico para evitar descuadres de inventario físico en la sucursal. |

---

##### LO-FN17.CP1 : PE

| Cod. | Campo Analizado | Clase Válida | Clases No Válidas |
| --- | --- | --- | --- |
| **LO-PE04** | Motor de Búsqueda por Código | Coincidencia de prefijos de códigos registrados en el catálogo de la sucursal (ej: M16, A456, TR789). | Caracteres especiales ajenos a la nomenclatura o códigos vacíos. |

#### Funcionalidad

| Campo | Detalle |
| --- | --- |
| **ID** | LO-FN17.CP1 |
| **Requisito Asociado** | RF-017 |
| **Nombre** | Consulta reactiva mediante el filtro de búsqueda por código nativo |
| **Técnicas** | PE |
| **Precondiciones** | Panel principal de Inventario de Productos cargado con el registro activo del código "M16". |
| **Datos de entrada** | Texto de búsqueda: "M16" |
| **Pasos de Ejecución** | 1. Ubicarse en el input con el marcador de posición "Buscar por código (ej: M123, A456, TR789)..."<br><br>2. Digitar de forma exacta la cadena de texto "M16". |
| **Resultado esperado** | La grilla del inventario se filtra en tiempo real aislando y mostrando de forma exclusiva la fila del producto "MON-001 | 54-20-80 Rojo Aviador". |
| **Resultado obtenido** | [Por completar] |
| **Estado** | ⬜ |
| **Prioridad** | Alta |
| **Observaciones** | Valida el comportamiento e indexación del buscador global indexado por códigos de barra parciales. |

---

##### LO-FN17.CP2 : TD

| ¿Filtro Avanzado de Categoría coincide? | SÍ | SÍ | NO |
| --- | --- | --- | --- |
| ¿Filtro Avanzado de Material coincide? | SÍ | NO | SÍ |
| ¿Rango de Precio Mínimo/Máximo calza? | SÍ | SÍ | SÍ |
| **Acción / Resultado esperado en Inventario** |  |  |  |
| Desplegar producto coincidente en la tabla | **X** |  |  |
| Ocultar el producto de la grilla de resultados |  | **X** | **X** |

#### Funcionalidad

| Campo | Detalle |
| --- | --- |
| **ID** | LO-FN17.CP2 |
| **Requisito Asociado** | RF-017 |
| **Nombre** | Filtrado avanzado multi-parámetro cruzado de existencias |
| **Técnicas** | TD |
| **Precondiciones** | Catálogo con múltiples monturas registradas en el entorno unificado de pruebas. |
| **Datos de entrada** | Categoría: "Monturas", Material: "TR", Precio Mínimo: 0.00, Precio Máximo: 150.00 |
| **Pasos de Ejecución** | 1. Expandir la sección "Filtros Avanzados".<br<br>2. Configurar el dropdown de categoría en "Monturas".<br><br>3. Establecer el dropdown de material en "TR".<br><br>4. Ingresar el rango de costo en las casillas monetarias (0.00 a 150.00). |
| **Resultado esperado** | La tabla se actualiza aplicando los criterios de forma lógica (`AND`), mostrando únicamente aquellos registros de monturas fabricados en TR cuyo precio no exceda los S/. 150.00. |
| **Resultado obtenido** | [Por completar] |
| **Estado** | ⬜ |
| **Prioridad** | Media |
| **Observaciones** | Caso complejo combinatorio para verificar que el backend compile las consultas de filtros cruzados de forma limpia. |

---

#### 4.2.5.	SU - Generación de Reportes y Estadísticas

### SU-FN18.CP1
###### Funcionalidad
| Campo | Detalle |
| ------ | ------ |
| **ID** | SU-FN18.CP1 |
| **Requisito Asociado** | RF-018 |
| **Nombre** | Generación de reporte con datos válidos |
| **Técnicas** | TE |
| **Precondiciones** | Rol Gerente autenticado, ventas registradas en el mes |
| **Datos de entrada** | Rango de fechas: (ej. 01/05 al 31/05) |
| **Pasos de Ejecución** | 1. Ir a Reportes <br> 2. Seleccionar periodo <br> 3. Generar |
| **Resultado esperado** | Reporte muestra ingresos totales, número de transacciones y ticket promedio por vendedor |
| **Resultado obtenido** | [Por completar] |
| **Estado** | ⬜ |
| **Prioridad** | Media |
| **Observaciones** | - |

--------------------------------------------------------------------------------
### SU-FN18.CP2
###### Funcionalidad
| Campo | Detalle |
| ------ | ------ |
| **ID** | SU-FN18.CP2 |
| **Requisito Asociado** | RF-018 |
| **Nombre** | Generación de reporte en periodo sin ventas |
| **Técnicas** | PE |
| **Precondiciones** | Rol Gerente autenticado |
| **Datos de entrada** | Rango de fechas donde no hay operaciones registradas |
| **Pasos de Ejecución** | 1. Seleccionar fechas sin actividad <br> 2. Generar |
| **Resultado esperado** | Mensaje indicando ausencia de datos, tablas y gráficas en 0 |
| **Resultado obtenido** | [Por completar] |
| **Estado** | ⬜ |
| **Prioridad** | Media |
| **Observaciones** | Manejo de clases vacías. |

--------------------------------------------------------------------------------
### SU-FN18.CP3
###### Funcionalidad
| Campo | Detalle |
| ------ | ------ |
| **ID** | SU-FN18.CP3 |
| **Requisito Asociado** | RF-018 |
| **Nombre** | Filtro de reporte con fechas invertidas |
| **Técnicas** | AVL |
| **Precondiciones** | Rol Gerente autenticado |
| **Datos de entrada** | Fecha Incio: 31/05/2026 Fecha Fin: 01/05/2026 |
| **Pasos de Ejecución** | 1. Ir a Reportes <br> 2. Ingresar fecha de fin menor a la de inicio <br> 3. Generar |
| **Resultado esperado** | El sistema lanza error indicando "La fecha final no puede ser anterior a la fecha de inicio" |
| **Resultado obtenido** | [Por completar] |
| **Estado** | ⬜ |
| **Prioridad** | Media |
| **Observaciones** | Límite cronológico evaluado. |

--------------------------------------------------------------------------------
### SU-FN19.CP1
###### Funcionalidad
| Campo | Detalle |
| ------ | ------ |
| **ID** | SU-FN19.CP1 |
| **Requisito Asociado** | RF-019 |
| **Nombre** | Cálculo límite de ganancias netas |
| **Técnicas** | AVL |
| **Precondiciones** | Ventas registradas de productos con Costo > 0 |
| **Datos de entrada** | Sin entrada manual (Generación automática) |
| **Pasos de Ejecución** | 1. Acceder al dashboard de métricas <br> 2. Consultar ingresos y costos |
| **Resultado esperado** | El sistema calcula correctamente: Ingresos totales - Costos = Ganancia |
| **Resultado obtenido** | [Por completar] |
| **Estado** | ⬜ |
| **Prioridad** | Media |
| **Observaciones** | - |

--------------------------------------------------------------------------------
### SU-FN20.CP1
###### Funcionalidad
| Campo | Detalle |
| ------ | ------ |
| **ID** | SU-FN20.CP1 |
| **Requisito Asociado** | RF-020 |
| **Nombre** | Filtro de productos de mayor rotación |
| **Técnicas** | TE |
| **Precondiciones** | Productos con stock descontado por ventas recientes |
| **Datos de entrada** | N/A |
| **Pasos de Ejecución** | 1. Ir a sección de productos vendidos <br> 2. Ordenar por "Mayor rotación" |
| **Resultado esperado** | Lista jerarquizada correctamente mostrando las categorías y productos más demandados |
| **Resultado obtenido** | [Por completar] |
| **Estado** | ⬜ |
| **Prioridad** | Media |
| **Observaciones** | - |

--------------------------------------------------------------------------------
### SU-FN20.CP2
###### Funcionalidad
| Campo | Detalle |
| ------ | ------ |
| **ID** | SU-FN20.CP2 |
| **Requisito Asociado** | RF-020 |
| **Nombre** | Estadísticas sin datos suficientes para calcular Ticket Promedio |
| **Técnicas** | PE |
| **Precondiciones** | Rol Gerente, no hubo ventas en el día filtrado |
| **Datos de entrada** | Filtro por el día actual (sin operaciones) |
| **Pasos de Ejecución** | 1. Generar estadísticas de ventas diarias |
| **Resultado esperado** | El Ticket Promedio se muestra como S/. 0.00 y no lanza error de "división por cero" |
| **Resultado obtenido** | [Por completar] |
| **Estado** | ⬜ |
| **Prioridad** | Baja |
| **Observaciones** | Evita errores de ejecución (crashes). |

--------------------------------------------------------------------------------
### SU-FN21.CP1
###### Funcionalidad
| Campo | Detalle |
| ------ | ------ |
| **ID** | SU-FN21.CP1 |
| **Requisito Asociado** | RF-021 |
| **Nombre** | Gráficas de distribución por caja y vendedor |
| **Técnicas** | TE |
| **Precondiciones** | Rol Gerente, al menos 2 cajas con movimientos |
| **Datos de entrada** | Día actual |
| **Pasos de Ejecución** | 1. Filtrar reporte por día actual <br> 2. Observar gráficos visuales |
| **Resultado esperado** | Gráficos reflejan correctamente la suma de dinero procesado en la Caja A vs Caja B |
| **Resultado obtenido** | [Por completar] |
| **Estado** | ⬜ |
| **Prioridad** | Media |
| **Observaciones** | - |

--------------------------------------------------------------------------------
### SU-RN01.CP1
###### Funcionalidad
| Campo | Detalle |
| ------ | ------ |
| **ID** | SU-RN01.CP1 |
| **Requisito Asociado** | RN-RE-001 |
| **Nombre** | Restricción de acceso a reportes por Rol (Cajero) |
| **Técnicas** | TD |
| **Precondiciones** | Usuario con rol "Cajero" autenticado |
| **Datos de entrada** | Clic en el módulo de "Reportes y Estadísticas" |
| **Pasos de Ejecución** | 1. Iniciar sesión como Cajero <br> 2. Intentar acceder al módulo de reportes |
| **Resultado esperado** | El sistema bloquea el acceso, oculta el módulo o muestra mensaje "Acceso denegado: Privilegios insuficientes" |
| **Resultado obtenido** | [Por completar] |
| **Estado** | ⬜ |
| **Prioridad** | Alta |
| **Observaciones** | Validar correcta asignación de roles. |

#### 4.2.6.	US - Control de Usuarios, Permisos y Seguridad

###### Funcionalidad
| Campo | Detalle |
| ------ | ------ |
| **ID** | DB-FN26.CP1 |
| **Requisito Asociado** | RF-026 |
| **Nombre** | Visualizar pedidos pendientes cuando existen pedidos |
| **Técnicas** | PE |
| **Precondiciones** | Existen pedidos registrados con estado Pendiente, No Listo o Pendiente de Pago |
| **Datos de entrada** | Pedido pendiente registrado en el sistema |
| **Pasos de Ejecución** | 1. Iniciar sesión.<br>2. Acceder al Dashboard. |
| **Resultado esperado** | El dashboard muestra los pedidos pendientes y permite acceder a su detalle. |
| **Resultado obtenido** | [Por completar] |
| **Estado** | ⬜ |
| **Prioridad** | Alta |
| **Observaciones** | Verifica que el dashboard recupere la información. |

--------------------------------------------------------------------------------

###### Funcionalidad
| Campo | Detalle |
| ------ | ------ |
| **ID** | DB-FN26.CP2 |
| **Requisito Asociado** | RF-026 |
| **Nombre** | Visualizar dashboard sin pedidos pendientes |
| **Técnicas** | PE |
| **Precondiciones** | No existen pedidos con estado Pendiente, No Listo o Pendiente de Pago |
| **Datos de entrada** | Ninguno. |
| **Pasos de Ejecución** | 1. Iniciar sesión.<br>2. Acceder al Dashboard. |
| **Resultado esperado** | El sistema muestra el mensaje "No hay ventas listas" o equivalente. |
| **Resultado obtenido** | [Por completar] |
| **Estado** | ⬜ |
| **Prioridad** | Media |
| **Observaciones** | - |

--------------------------------------------------------------------------------

###### Funcionalidad
| Campo | Detalle |
| ------ | ------ |
| **ID** | DB-FN27.CP1 |
| **Requisito Asociado** | RF-027 |
| **Nombre** | Mostrar movimientos de caja abierta |
| **Técnicas** | PE |
| **Precondiciones** | Existe una caja abierta con movimientos registrados. |
| **Datos de entrada** | Apertura, ingreso y egreso registrados. |
| **Pasos de Ejecución** | 1. Abrir caja.<br>2. Registrar movimientos.<br>3. Ingresar al Dashboard. |
| **Resultado esperado** | El dashboard muestra la apertura de caja, los ingresos, egresos y el saldo actual calculado correctamente. |
| **Resultado obtenido** | [Por completar] |
| **Estado** | ⬜ |
| **Prioridad** | Alta |
| **Observaciones** | Validar consistencia con registros de caja. |

--------------------------------------------------------------------------------

###### Funcionalidad
| Campo | Detalle |
| ------ | ------ |
| **ID** | DB-FN27.CP2 |
| **Requisito Asociado** | RF-027 |
| **Nombre** | Visualización de caja sin movimientos |
| **Técnicas** | AVL |
| **Precondiciones** | Caja abierta sin ingresos ni egresos registrados. |
| **Datos de entrada** | Monto inicial S/ 0.00. |
| **Pasos de Ejecución** | 1. Abrir caja con monto inicial S/ 0.00.<br>2. Acceder al Dashboard. |
| **Resultado esperado** | El sistema muestra saldo actual S/ 0.00 y no presenta movimientos adicionales de ingreso o egreso. |
| **Resultado obtenido** | [Por completar] |
| **Estado** | ⬜ |
| **Prioridad** | Media |
| **Observaciones** | Valor límite inferior de la caja. |

--------------------------------------------------------------------------------

###### Funcionalidad
| Campo | Detalle |
| ------ | ------ |
| **ID** | DB-FN28.CP1 |
| **Requisito Asociado** | RF-028 |
| **Nombre** | Visualización de ganancias para Gerente |
| **Técnicas** | TE |
| **Precondiciones** | Usuario con rol GERENTE registrado y activo. |
| **Datos de entrada** | Credenciales válidas de gerente. |
| **Pasos de Ejecución** | 1. Iniciar sesión como gerente.<br>2. Acceder al Dashboard.<br>3. Verificar la sección de ganancias.<br>4. Cerrar sesión. |
| **Resultado esperado** | Se visualiza correctamente la sección de ganancias y métricas financieras del negocio. |
| **Resultado obtenido** | [Por completar] |
| **Estado** | ⬜ |
| **Prioridad** | Alta |
| **Observaciones** | Validar permisos por rol. |

--------------------------------------------------------------------------------

###### Funcionalidad
| Campo | Detalle |
| ------ | ------ |
| **ID** | DB-FN28.CP2 |
| **Requisito Asociado** | RF-028 |
| **Nombre** | Ocultar ganancias para Cajero |
| **Técnicas** | TE |
| **Precondiciones** | Usuario con rol CAJERO registrado y activo. |
| **Datos de entrada** | Credenciales válidas de cajero. |
| **Pasos de Ejecución** | 1. Iniciar sesión como cajero.<br>2. Acceder al Dashboard.<br>3. Verificar los módulos y secciones visibles.<br>4. Cerrar sesión. |
| **Resultado esperado** | La sección de ganancias no se muestra al usuario. |
| **Resultado obtenido** | [Por completar] |
| **Estado** | ⬜ |
| **Prioridad** | Alta |
| **Observaciones** | Verificar restricción de acceso. |

--------------------------------------------------------------------------------

###### Funcionalidad
| Campo | Detalle |
| ------ | ------ |
| **ID** | DB-FN28.CP3 |
| **Requisito Asociado** | RF-028 |
| **Nombre** | Cambio de visualización al cambiar de rol |
| **Técnicas** | TS |
| **Precondiciones** | Existen usuarios Gerente y Cajero |
| **Datos de entrada** | Credenciales de ambos usuarios |
| **Pasos de Ejecución** | 1. Iniciar sesión como Gerente. <br> 2. Ver Dashboard. <br> 3. Cerrar sesión. <br> 4. Iniciar sesión como Cajero. <br> 5. Ver Dashboard. |
| **Resultado esperado** | La información mostrada cambia según el rol autenticado. |
| **Resultado obtenido** | [Por completar] |
| **Estado** | ⬜ |
| **Prioridad** | Alta |
| **Observaciones** | Valida transición de estados de acceso en el mismo entorno. |



#### 4.2.7.	DB	- Dashboard

<p style="text-align:center; font-weight:bold;">FN-26: Mostrar en dashboard pedidos pendientes </p>

### DB-FN26.CP1

###### Tabla de Funcionalidad

| Campo                | Detalle |
|----------------------|---------|
| **ID** | DB-FN26.CP1 |
| **Requisito Asociado** | RF-026 |
| **Nombre** | Visualizar pedidos pendientes cuando existen pedidos |
| **Técnicas** | PE |
| **Precondiciones** | Existen pedidos registrados con estado Pendiente, No Listo o Pendiente de Pago. |
| **Datos de entrada** | Pedido pendiente registrado en el sistema. |
| **Pasos de Ejecución** | 1. Iniciar sesión.<br>2. Acceder al Dashboard. |
| **Resultado esperado** | El dashboard muestra los pedidos pendientes y permite acceder a su detalle. |
| **Resultado obtenido** | [Por completar] |
| **Estado** | ⬜ |
| **Prioridad** | Alta |
| **Observaciones** | Verifica que el dashboard recupere y visualice correctamente los pedidos pendientes registrados en el sistema. |



###### Partición de Equivalencia

| Campo | Clase Válida | Clase Inválida |
|---------|---------|---------|
| Estado de pedidos | Existen pedidos con estado **Pendiente**, **No Listo** o **Pendiente de Pago** | No existen pedidos con dichos estados |


### DB-FN26.CP2

###### Tabla de Funcionalidad

| Campo                | Detalle |
|----------------------|---------|
| **ID** | DB-FN26.CP2 |
| **Requisito Asociado** | RF-026 |
| **Nombre** | Visualizar dashboard sin pedidos pendientes |
| **Técnicas** | PE |
| **Precondiciones** | No existen pedidos con estado Pendiente, No Listo o Pendiente de Pago. |
| **Datos de entrada** | Ninguno. |
| **Pasos de Ejecución** | 1. Iniciar sesión.<br>2. Acceder al Dashboard. |
| **Resultado esperado** | El sistema muestra el mensaje "No hay ventas listas" o equivalente. |
| **Resultado obtenido** | [Por completar] |
| **Estado** | ⬜ |
| **Prioridad** | Media |
| **Observaciones** | Verifica el comportamiento del dashboard cuando no existen pedidos pendientes por procesar. |

###### Partición de Equivalencia

| Campo | Clase Válida | Clase Inválida |
|---------|---------|---------|
| Estado de pedidos | No existen pedidos con estado **Pendiente**, **No Listo** o **Pendiente de Pago** | Existen pedidos con alguno de esos estados |



<p style="text-align:center; font-weight:bold;">FN-27: Mostrar en dashboard resumen de movimientos de caja abierta </p>

### DB-FN27.CP1:


###### Tabla de Funcionalidad

| Campo | Detalle |
|-------|---------|
| **ID** | DB-FN27.CP1 |
| **Requisito Asociado** | RF-027 |
| **Nombre** | Mostrar movimientos de caja abierta |
| **Técnica** | PE |
| **Precondiciones** | Existe una caja abierta con movimientos registrados. |
| **Datos de entrada** | Apertura, ingreso y egreso registrados. |
| **Pasos de Ejecución** | 1. Abrir caja.<br>2. Registrar movimientos.<br>3. Ingresar al Dashboard. |
| **Resultado esperado** | El dashboard muestra la apertura de caja, los ingresos, egresos y el saldo actual calculado correctamente. |
| **Resultado obtenido** | [Por completar] |
| **Estado** | ⬜ |
| **Prioridad** | Alta |
| **Observaciones** | Validar la consistencia de la información mostrada respecto a los movimientos registrados en caja. |

###### Partición de Equivalencia

| Campo | Clase Válida | Clase Inválida |
|-------|-------------|----------------|
| Estado de caja | Existe una caja abierta con movimientos registrados (apertura, ingresos y egresos) | No existe una caja abierta o no tiene movimientos registrados |

### DB-FN27.CP2:

###### Tabla de Funcionalidad

| Campo | Detalle |
|-------|---------|
| **ID** | DB-FN27.CP2 |
| **Requisito Asociado** | RF-027 |
| **Nombre** | Visualización de caja sin movimientos |
| **Técnica** | AVL |
| **Precondiciones** | Existe una caja abierta sin ingresos ni egresos registrados. |
| **Datos de entrada** | Monto inicial S/ 0.00. |
| **Pasos de Ejecución** | 1. Abrir caja con monto inicial S/ 0.00.<br>2. Acceder al Dashboard. |
| **Resultado esperado** | El sistema muestra saldo actual S/ 0.00 y no presenta movimientos adicionales de ingreso o egreso. |
| **Resultado obtenido** | [Por completar] |
| **Estado** | ⬜ |
| **Prioridad** | Media |
| **Observaciones** | Verificar el comportamiento del sistema en el valor límite inferior permitido para la apertura de caja. |

###### Análisis de Valores Límite

| Campo | Valor mínimo | Mínimo + 1 | Máximo - 1 | Valor máximo | Fuera de rango |
|-------|:------------:|:----------:|:----------:|:------------:|:--------------:|
| Saldo inicial de caja (S/.) | 0.00 | 0.01 | N/A | N/A | -0.01 |

<p style="text-align:center; font-weight:bold;">FN-28: Controlar información visible en dashboard según rol </p>

### DB-FN28.CP1:

###### Tabla de Funcionalidad

| Campo | Detalle |
|-------|---------|
| **ID** | DB-FN28.CP1 |
| **Requisito Asociado** | RF-028 |
| **Nombre** | Visualización de ganancias para Gerente |
| **Técnica** | TE |
| **Precondiciones** | Usuario con rol GERENTE registrado y activo. |
| **Datos de entrada** | Credenciales válidas de gerente. |
| **Pasos de Ejecución** | 1. Iniciar sesión como gerente.<br>2. Acceder al Dashboard.<br>3. Verificar la sección de ganancias.<br>4. Cerrar sesión. |
| **Resultado esperado** | Se visualiza correctamente la sección de ganancias y métricas financieras del negocio. |
| **Resultado obtenido** | [Por completar] |
| **Estado** | ⬜ |
| **Prioridad** | Alta |
| **Observaciones** | Validar que la información de ganancias sea accesible únicamente para usuarios con rol Gerente. |

###### Transición de estados

```plantuml
@startuml

[*] --> NoAutenticado

NoAutenticado --> AutenticadoGerente : Login exitoso
AutenticadoGerente --> VisualizandoGanancias : Acceder Dashboard
VisualizandoGanancias --> NoAutenticado : Cerrar sesion

@enduml
```

### DB-FN28.CP2:

###### Tabla de Funcionalidad

| Campo | Detalle |
|-------|---------|
| **ID** | DB-FN28.CP2 |
| **Requisito Asociado** | RF-028 |
| **Nombre** | Ocultar ganancias para Cajero |
| **Técnica** | TE |
| **Precondiciones** | Usuario con rol CAJERO registrado y activo. |
| **Datos de entrada** | Credenciales válidas de cajero. |
| **Pasos de Ejecución** | 1. Iniciar sesión como cajero.<br>2. Acceder al Dashboard.<br>3. Verificar los módulos y secciones visibles.<br>4. Cerrar sesión. |
| **Resultado esperado** | La sección de ganancias no se muestra al usuario y no existe acceso a información financiera restringida. |
| **Resultado obtenido** | [Por completar] |
| **Estado** | ⬜ |
| **Prioridad** | Alta |
| **Observaciones** | Verificar que únicamente los usuarios con rol Gerente tengan acceso a la visualización de ganancias. |


###### Transición de estados

```mermaid
stateDiagram-v2
    [*] --> NoAutenticado

    NoAutenticado --> AutenticadoCajero : Login exitoso
    AutenticadoCajero --> DashboardSinGanancias : Acceder Dashboard
    DashboardSinGanancias --> NoAutenticado : Cerrar sesión
```


### DB-FN28.CP3:


###### Tabla de Funcionalidad

| Campo | Detalle |
|-------|---------|
| **ID** | DB-FN28.CP3 |
| **Requisito Asociado** | RF-028 |
| **Nombre** | Cambio de visualización al cambiar de rol |
| **Técnica** | TD |
| **Precondiciones** | Existen usuarios registrados con rol Gerente y Cajero. |
| **Datos de entrada** | Credenciales válidas de Gerente y Cajero. |
| **Pasos de Ejecución** | 1. Iniciar sesión como Gerente.<br>2. Ver Dashboard.<br>3. Cerrar sesión.<br>4. Iniciar sesión como Cajero.<br>5. Ver Dashboard. |
| **Resultado esperado** | La información mostrada en el Dashboard cambia según el rol autenticado. El Gerente visualiza las ganancias y el Cajero no. |
| **Resultado obtenido** | [Por completar] |
| **Estado** | ⬜ |
| **Prioridad** | Alta |
| **Observaciones** | Validar que la visualización de información financiera dependa correctamente del rol del usuario autenticado. |

###### Tabla de Decisión

| Condiciones de entrada | A | B | C | D |
|------------------------|---|---|---|---|
| Usuario autenticado | F | V | V | V |
| Credenciales válidas | - | F | V | V |
| Rol Gerente | - | - | F | V |

| Condiciones de salida | A | B | C | D |
|-----------------------|---|---|---|---|
| Acceso al Dashboard | F | F | V | V |
| Visualizar ganancias | F | F | F | V |

---

# Informe de Diseño de Casos de Prueba Funcionales

---

## Índice

1. [Introducción](#1-introducción)
   - 1.1. [Propósito](#11-propósito)
   - 1.2. [Alcance](#12-alcance)
   - 1.3. [Referencias](#13-referencias)
   - 1.4. [Glosario](#14-glosario)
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
     - 4.2.1. [Funcionalidad 1 — *[Nombre]*](#421-funcionalidad-1--nombre)
     - 4.2.2. [Funcionalidad 2 — *[Nombre]*](#422-funcionalidad-2--nombre)
5. [Matriz de Trazabilidad](#5-matriz-de-trazabilidad)
6. [Resumen de Resultados](#6-resumen-de-resultados)
   - 6.1. [Estadísticas Generales](#61-estadísticas-generales)
   - 6.2. [Cobertura de Requisitos](#62-cobertura-de-requisitos)
7. [Conclusiones](#7-conclusiones)
8. [Anexos](#8-anexos)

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

### 1.3. Referencias

> Documento de Requisitos de Software (v2.0) REQUISITOS DE SOFTWARE
> Documento de Arquitectura de Software DOC. ARQUITECTURA DE SOFTWARE
> Documento de Plan de Pruebas (v1.0) DOC. PLAN DE PRUEBAS GITHUB PAGES
### 1.4. Glosario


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


Los casos de prueba siguen el formato:
MODULO

- **CPF** → Identificador de Caso de Prueba Funcional.  
- **[ID_MOD]** → Código del módulo.  
- **[ID_REQ]** → Código del requisito funcional (RF-XXX).  
- **[NÚMERO_SECUENCIAL]** → Número incremental del caso de prueba para ese requisito.  

**Ejemplo:**  
`CPF-CL-RF001-01` → Primer caso de prueba del requisito RF-001 en el módulo de Gestión de Clientes.  
`CPF-CA-RF005-02` → Segundo caso de prueba del requisito RF-005 en el módulo de Punto de Venta – Caja.  

---

#### Identificadores de Módulo

| ID Módulo | Nombre del Módulo |
|:---------:|-------------------|
| CL | Gestión de Clientes (Recetas, compras) |
| CA | Gestión de Punto de Venta – Cajas |
| VE | Gestión de Ventas y preferencias del cliente |
| LO | Gestión de Logística, Inventario y Proveedores |
| SU | Generación de Reportes y Estadísticas |
| US | Control de Usuarios, Permisos y Seguridad |
| DB | Dashboard |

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

En esta sección se documentarán los casos de prueba específicos organizados por módulo, empleando la estructura definida. Cada conjunto de pruebas utilizará la técnica de caja negra más apropiada según la naturaleza del módulo y sus funcionalidades:
>*CATALOGO DE PRUEBAS: [Link](https://docs.google.com/spreadsheets/d/1HXnoMWt0sbGWXl5WDc8nUDHpvwH671bN-JVde19SBXQ/edit?usp=sharing)*

---

#### 4.2.1. Funcionalidad 1 — *[Nombre]*

> 📝 *Describe brevemente qué hace esta funcionalidad, cuál es su flujo principal y qué requisito(s) cubre. Eliminar esta nota al completar.*

**Requisito(s) asociado(s):** RF-XXX  
**Técnicas aplicadas:** PE / AVL / TD / TE

##### Partición de Equivalencia

> 📝 *Tabla de clases de equivalencia identificadas para esta funcionalidad. Eliminar esta nota al completar.*

| Campo | Clase Válida | Clase Inválida |
|-------|-------------|----------------|
| | | |

##### Análisis de Valores Límite *(si aplica)*

| Campo | Valor mínimo | Mínimo + 1 | Máximo - 1 | Valor máximo | Fuera de rango |
|-------|:------------:|:----------:|:----------:|:------------:|:--------------:|
| | | | | | |

##### Casos de Prueba

| ID | Nombre del caso | Técnica | Precondiciones | Datos de entrada | Pasos | Resultado esperado | Resultado obtenido | Estado | Prioridad |
|:--:|-----------------|:-------:|----------------|-----------------|-------|-------------------|-------------------|:------:|:---------:|
| CP-RF001-01 | | PE | | | 1.<br>2.<br>3. | | | ⬜ | Alta |
| CP-RF001-02 | | PE | | | 1.<br>2.<br>3. | | | ⬜ | Alta |
| CP-RF001-03 | | AVL | | | 1.<br>2.<br>3. | | | ⬜ | Media |

---

#### 4.2.2. Funcionalidad 2 — *[Nombre]*

> 📝 *Duplicar este bloque para cada funcionalidad adicional. Eliminar esta nota al completar.*

**Requisito(s) asociado(s):** RF-XXX  
**Técnicas aplicadas:** PE / AVL / TD / TE

##### Casos de Prueba

| ID | Nombre del caso | Técnica | Precondiciones | Datos de entrada | Pasos | Resultado esperado | Resultado obtenido | Estado | Prioridad |
|:--:|-----------------|:-------:|----------------|-----------------|-------|-------------------|-------------------|:------:|:---------:|
| CP-RF002-01 | | | | | 1.<br>2.<br>3. | | | ⬜ | |

---

## 5. Matriz de Trazabilidad

> 📝 *Relaciona cada requisito funcional con los casos de prueba diseñados para validarlo. Permite verificar que ningún requisito quedó sin cobertura y facilita el impacto análisis cuando un requisito cambia. Eliminar esta nota al completar.*

| ID Requisito | Descripción del Requisito | IDs de Casos de Prueba | Total CPs | Cobertura |
|:------------:|--------------------------|----------------------|:---------:|:---------:|
| RF-001 | | CP-RF001-01, CP-RF001-02, CP-RF001-03 | 3 | ✅ Cubierto |
| RF-002 | | CP-RF002-01 | 1 | ✅ Cubierto |
| RF-003 | | — | 0 | ❌ Sin cubrir |

---

## 6. Resumen de Resultados

> 📝 *Esta sección se completa una vez que se ejecutan los casos de prueba. Durante el diseño puede dejarse en blanco o con valores estimados. Eliminar esta nota al completar.*

### 6.1. Estadísticas Generales

| Métrica | Valor |
|---------|:-----:|
| Total de casos diseñados | |
| Casos ejecutados | |
| Casos que pasan ✅ | |
| Casos que fallan ❌ | |
| Casos bloqueados ⏸️ | |
| Casos pendientes ⬜ | |
| % de éxito | |

### 6.2. Cobertura de Requisitos

| Métrica | Valor |
|---------|:-----:|
| Total de requisitos a cubrir | |
| Requisitos con al menos 1 CP | |
| Requisitos sin cobertura | |
| % de cobertura de requisitos | |

---

## 7. Conclusiones

> 📝 *Síntesis del trabajo realizado: qué se cubrió, qué hallazgos relevantes surgieron, cuál es el nivel de calidad observado y qué recomendaciones se hacen para las siguientes iteraciones o para la etapa de ejecución. Eliminar esta nota al completar.*

---

## 8. Anexos

> 📝 *Material de soporte referenciado en el documento: diagramas de estados, mockups, capturas de pantalla, tablas de decisión extendidas, exportaciones de herramientas, etc. Numerar cada anexo. Eliminar esta nota al completar.*

### Anexo A — *[Título]*

### Anexo B — *[Título]*

---
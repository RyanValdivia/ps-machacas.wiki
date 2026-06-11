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
     - 3.2.1. 
     - 3.2.2. 
     - 3.2.3. 
     - 3.2.4. 
     - 3.2.5. 
     - 3.2.6. 
     - 3.2.7. 
     - 3.2.8. 
     - 3.2.9. 
     - 3.2.10.
4. [Cobertura](#4-cobertura)
   - 4.1. [Ejecuciones Manuales](#41-ejecuciones-manuales)
   - 4.2. [Matriz de Trazabilidad](#42-matriz-de-trazabilidad)
5. [Conclusiones](#5-conclusiones-y-recomendaciones)

---

## 1. Introducción

**Proyecto:** REGISTRAME  
**Versión evaluada:** 3.0.0  
**Fecha de elaboración:** 10/06/2026  
**Elaborado por:** Machacas  

### 1.1. Propósito

El presente informe tiene como objetivo documentar la ejecución de pruebas funcionales realizadas sobre el sistema LAS MACHACAS. A través de este informe se deja constancia de los resultados obtenidos, los defectos identificados y el grado de cumplimiento de los requisitos evaluados, con el fin de proporcionar información útil para la validación de la calidad del producto.

### 1.2. Alcance

Este proceso abarca todas las áreas del sistema REGISTRAME abarcando todas las pruebas de caja negra. Las pruebas incluyen todas las acciones posibles por modulos y requeriiento para cubrir todas las funcionalidades completas.

### 1.3. Referencias

| # | Documento | Versión | Enlace |
|---|-----------|:-------:|--------|
| 1 | Informe de Diseño de Casos de Prueba Funcionales | | |
| 2 | Plan de Pruebas | | |
| 3 | Especificación de Requisitos Funcionales | | |



## 2. Entorno de Pruebas

Para asegurar que la plataforma REGISTRAME funcione correctamente se estableció un entorno de pruebas específico. Este entorno simula el uso real del sistema, pero de manera controlada y segura desplegado.

### 2.1. Configuración
Las pruebas se llevaron a cabo en una ejecución desplegada en un servidor y publicado en un link.


**Equipo de pruebas:**

| Elemento | Detalle |
|----------|---------|
| Sistema operativo | Windows 11, Arch linux|
| Navegador y versión | Brave, Google Chrome |

**Herramientas de registro manuales:**

| Sistema | Descripción | 
|-----|---------|
| Hojas de Calculo Google |Formaliza y organiza todas las pruebas diseñadas | 


### 2.2. Limitaciones

- Las pruebas no se realizan en el entorno donde se levanta a producción.
- Las correcciones de errores no forman parte del alcance del equipo de pruebas, ya que no se tiene intervención en el código fuente.

### 2.3. Estrategia de Métodos de Prueba Aplicados
Durante la ejecución de pruebas se aplicaron distintos métodos de validación para asegurar que el sistema se comporte correctamente bajo diferentes condiciones. Estos enfoques permiten evaluar no solo que una funcionalidad funcione, sino que también responda bien ante datos inesperados o situaciones límite. Los principales métodos aplicados fueron:
Partición de Equivalencia: se dividieron los posibles datos de entrada en grupos válidos e inválidos para reducir la cantidad de pruebas necesarias sin perder cobertura funcional. Por ejemplo, se probaron diferentes tipos de usuarios (estudiante, instructor, invitado) para ver cómo responde el sistema.
Análisis de Valores Límite: se probaron valores cercanos a los extremos permitidos, como límites de caracteres en campos de texto, fechas cercanas a hoy o campos vacíos, para observar si el sistema maneja correctamente estas situaciones.

Validación de Entradas: se ingresaron datos mal formateados, incompletos o erróneos para confirmar que el sistema rechaza correctamente estas entradas con mensajes claros y sin comportamientos inesperados.

Pruebas de Seguridad y Transición de Estados: se simularon acciones como intentar acceder a secciones sin estar autenticado o cambiar de roles, para verificar que el sistema mantenga una navegación segura y no permita acciones no autorizadas.

Pruebas de Casos de Uso: se siguieron paso a paso los flujos principales del sistema (como crear un curso, enviar retroalimentación o consultar resultados) para asegurar que cada funcionalidad trabaje como se espera desde el punto de vista del usuario final.

Tablas de Decisión: se organizaron combinaciones de condiciones y respuestas esperadas en tablas para validar correctamente reglas complejas del sistema, como permisos por rol o visibilidad de mensajes según configuraciones.


## 3. Resultados de Ejecución

### 3.1. Detalles de Ejecución

#### 3.2.1. Gestión de Clientes (CLI)
Este bloque detalla la ejecución de las pruebas sobre el registro manual y automático de clientes, validación de datos y vinculación de historiales y recetas clínicas.

**Requisito(s) asociado(s):** RF-001, RF-002, RF-003, RF-004.
**Rol de usuario:** Cajero / Optómetra

| ID CP | Nombre | Precondiciones | Datos de entrada | Resultado esperado | Resultado obtenido | Estado | ID Defecto | Ejecutado por | Fecha |
| ------ | ------ | ------ | ------ | ------ | ------ | ------ | ------ | ------ | ------ |
| **CL-FN01.CP1** | Registro manual de cliente válido | Módulo clientes habilitado, usuario autenticado | DNI: 8 dígitos válidos, Nombre, Celular: 9 dígitos | Cliente registrado correctamente y visible en listado | El cliente se registró correctamente y aparece en la base de datos. | ✅ | N/A | Machacas | 11/06/2026 |
| **CL-FN01.CP2** | Validación de longitud límite de DNI | Módulo clientes habilitado | DNI con 7 dígitos (Límite inferior) | Error de validación en pantalla, no permite guardar | El sistema bloqueó el guardado y mostró el mensaje de error de longitud. | ✅ | N/A | Machacas | 11/06/2026 |
| **CL-FN01.CP3** | Registro con campos obligatorios vacíos | Módulo clientes habilitado | Se ingresa DNI, pero se deja "Nombre completo" y "Celular" en blanco | El sistema impide el guardado y resalta en rojo los campos nombre y celular indicando que son obligatorios | Los campos se resaltaron en rojo como obligatorios. | ✅ | N/A | Machacas | 11/06/2026 |
| **CL-FN01.CP4** | Validación de longitud de celular | Módulo clientes habilitado | Celular con 8 dígitos (ej. 98765432) | Error de validación, el sistema exige exactamente 9 dígitos para el celular peruano | El sistema mostró la alerta exigiendo 9 dígitos. | ✅ | N/A | Machacas | 11/06/2026 |
| **CL-FN02.CP1** | Creación automática con DNI existente | Caja abierta, compra en curso, DNI ya existe en BD | DNI: "12345678" (Previamente registrado) | El sistema recupera el cliente existente, no crea duplicado y asocia la compra | Se recuperó el cliente existente correctamente para la venta. | ✅ | N/A | Machacas | 11/06/2026 |
| **CL-FN02.CP2** | Creación automática de cliente nuevo en compra | Caja abierta, DNI NO existe en el sistema | DNI: "87654321", Nombre: "Juan Perez" | El sistema crea un cliente nuevo automáticamente y lo asocia a la orden de venta actual | Cliente nuevo creado y asociado al pedido sin errores. | ✅ | N/A | Machacas | 11/06/2026 |
| **CL-FN03.CP1** | Recuperación de historial de compras | Cliente "Activo" con al menos 1 venta concluida | Buscar por DNI del cliente | Muestra fecha, productos, estado del pedido, total y métodos de pago | El historial cargó correctamente con todos los detalles de la compra. | ✅ | N/A | Machacas | 11/06/2026 |
| **CL-FN04.CP1** | Registro de nueva receta médica | Usuario Optómetra autenticado, cliente registrado | Esfera, cilindro, eje, DIP, Tipo de lente | Historial clínico actualizado cronológicamente con la nueva receta | Los datos ópticos se guardaron en la historia clínica del paciente. | ✅ | N/A | Machacas | 11/06/2026 |

###### Evidencias de Ejecución Fotográfica — Módulo CL
*   **CL-FN01.CP1: Registro de cliente exitoso**
*   **CL-FN02.CP1: Recuperación de cliente en venta**
*   **CL-FN04.CP1: Historial de receta médica**


#### 3.2.2. Gestión de Punto de Venta (VCA)

Este bloque detalla la ejecución integral de las pruebas sobre el ciclo de vida de la caja, la validación de productos en el punto de venta, la aplicación de descuentos y el registro de movimientos financieros detallados.

**Requisito(s) asociado(s):** RF-005, RF-006, RF-007, RF-008, RF-009, RF-010, RF-011.
**Rol de usuario:** Cajero / Administrador.

| ID CP | Nombre | Precondiciones | Datos de entrada | Resultado esperado | Resultado obtenido | Estado | ID Defecto | Ejecutado por | Fecha |
| :--- | :--- | :--- | :--- | :--- | :--- | :---: | :--- | :--- | :--- |
| **CA-FN05.CP1** | Apertura con monto inicial válido | Caja cerrada, usuario cajero autenticado. | Monto inicial: S/ 100.00. | Caja abierta correctamente y movimiento registrado en historial. | | ⬜ | | | |
| **CA-FN05.CP2** | Apertura con monto no válido | Caja cerrada, usuario cajero autenticado. | Monto inicial: S/ -10.00. | Error de validación mostrado y la caja permanece cerrada. | | ⬜ | | | |
| **CA-FN05.CP3** | Apertura con montos extremos | Caja cerrada, usuario cajero autenticado. | Monto: S/ 0.001 (bajo) / S/ 1,000,000. | Error para valores inválidos y aceptación para valores válidos. | | ⬜ | | | |
| **CA-FN05.CP4** | Transición de estados en apertura | Caja en estado inicial "Cerrada". | Monto inicial válido. | El estado de la caja cambia de “Cerrada” a “Abierta”. | | ⬜ | | | |
| **CA-FN05.CP5** | Combinaciones de apertura (Happy Path) | Caja cerrada. | Monto, fecha y usuario válidos. | Registro exitoso de la sesión de caja. | | ⬜ | | | |
| **CA-FN06.CP1** | Obtención de producto por código | Caja abierta, producto registrado en inventario. | Código válido de producto existente. | Producto recuperado correctamente con todos sus datos. | | ⬜ | | | |
| **CA-FN06.CP2** | Búsqueda de producto inexistente | Caja abierta, cajero autenticado. | Código inexistente. | El sistema no devuelve ningún producto como resultado. | | ⬜ | | | |
| **CA-FN06.CP3** | Búsqueda de producto sin stock | Caja abierta, producto sin unidades disponibles. | Código válido de producto con stock 0. | El sistema no permite obtener el producto para la venta. | | ⬜ | | | |
| **CA-FN07.CP1** | Descuentos en valores límite | Caja abierta, producto recuperado (Precio: S/ 80). | Descuento: S/ 80.00 y S/ 1.00. | Precio calculado correctamente; error para valores que exceden el total. | | ⬜ | | | |
| **CA-FN07.CP2** | Combinaciones de recuperación y descuento | Caja abierta e inventario con productos. | Código válido/inválido + Descuento válido/inválido. | El sistema solo permite el descuento si el código y monto son correctos. | | ⬜ | | | |
| **CA-FN08.CP1** | Registro de venta válida | Caja abierta, productos con stock disponible. | Cliente: F. Pacheco, DNI: 74206871, Prod: M001. | Venta registrada, reducción de stock y opción de imprimir orden. | | ⬜ | | | |
| **CA-FN08.CP2** | Validación de cantidad (AVL) | Caja abierta, stock suficiente (100). | Cantidad: 0, 1, 100. | Bloqueo en cantidad 0; aceptación en 1 y 100; error si excede el stock. | | ⬜ | | | |
| **CA-FN08.CP3** | Cambio de estado por venta | Caja en estado "Abierta". | Registro de la primera venta. | El estado de la caja cambia automáticamente a “Con movimiento”. | | ⬜ | | | |
| **CA-FN09.CP1** | Asociación de vendedor a venta | Caja abierta, usuario cajero autenticado. | Vendedor: F. Pacheco, Cliente: F. Pacheco. | La venta se registra vinculada correctamente al vendedor seleccionado. | | ⬜ | | | |
| **CA-FN10.CP1** | Asociación de cliente (Creación auto) | Caja abierta, cliente no registrado previamente. | Cliente: Sergio Hancco, DNI: 75365396. | Cliente creado automáticamente y vinculado a la venta actual. | | ⬜ | | | |
| **CA-FN11.CP1** | Generación visual de comprobante | Venta confirmada con cliente registrado. | Prod: Montura M0005, Pago: Yape. | Comprobante visual generado con datos de cliente, productos y totales. | | ⬜ | | | |
| **CA-FN12.CP1** | Registro de ingreso válido | Caja abierta, cajero autenticado. | Monto: S/ 200, Concepto: Abono cliente. | Ingreso registrado en historial con monto, responsable y fecha. | | ⬜ | | | |
| **CA-FN12.CP2** | Límites en movimientos de caja | Caja abierta. | Monto: S/ 0, S/ -50, S/ 10,000. | Error en montos 0 o negativos; aceptación en montos válidos. | | ⬜ | | | |
| **CA-FN12.CP3** | Combinaciones de ingresos/egresos | Caja abierta. | Combinación de concepto, monto y responsable. | Registro exitoso solo si todos los campos cumplen la validación. | | ⬜ | | | |
| **CA-FN12.CP4** | Estado de caja por movimiento extra | Caja en estado "Abierta". | Registro de un ingreso o egreso. | La caja transiciona al estado “Con movimiento” y se guarda en log. | | ⬜ | | | |
| **CA-FN12.CP5** | Validación de texto en concepto | Caja abierta. | Concepto: [vacío] o [caracteres especiales]. | El sistema arroja error de validación y no acepta el registro. | | ⬜ | | | |
| **CA-FN13.CP1** | Cálculo automático (Cuadre) | Caja abierta con movimientos registrados. | Conteo físico: S/ 1000, Ingresos Yape: S/ 500. | Cálculo muestra Diferencia = 0 y permite el cierre correcto. | | ⬜ | | | |
| **CA-FN13.CP2** | Validación de diferencias (Faltante) | Caja abierta con movimientos registrados. | Conteo físico: S/ 950 (Esperado: S/ 1500). | El sistema calcula y muestra una diferencia de -50 (faltante). | | ⬜ | | | |
| **CA-FN14.CP1** | Reporte consolidado de cierre | Caja abierta con ingresos mixtos. | Efec: S/ 500, Yape: S/ 300, Egreso: S/ 200. | El reporte muestra ingresos y egresos clasificados por medio de pago. | | ⬜ | | | |

---

###### Evidencias de Ejecución Fotográfica — Módulo VCA

*   **CA-FN05.CP1: Apertura de caja registrada en historial**
    > *[Insertar captura aquí]*

*   **CA-FN08.CP1: Registro de venta con asociación de cliente y stock**
    > *[Insertar captura aquí]*

*   **CA-FN11.CP1: Visor del comprobante de venta generado**
    > *[Insertar captura aquí]*

*   **CA-FN13.CP2: Cálculo de diferencia en el arqueo físico**
    > *[Insertar captura aquí]*

*   **CA-FN14.CP1: Reporte consolidado de la jornada por medio de pago**
    > *[Insertar captura aquí]*


#### 3.2.3. Gestión de Ventas (VE)

Este bloque cubre la ejecución de pruebas sobre la consulta histórica de comprobantes, la consistencia financiera de saldos deudores y el flujo de estados de los pedidos de la óptica.

**Requisito(s) asociado(s):** RF-012, RF-013, RF-014  
**Rol de usuario:** Cajero / Administrador  

| ID CP | Nombre | Precondiciones | Datos de entrada | Resultado esperado | Resultado obtenido | Estado | ID Defecto | Ejecutado por | Fecha |
|:-----:|--------|----------------|-----------------|-------------------|-------------------|:------:|:----------:|:-------------:|:-----:|
| **VE-FN12.CP1** | Visualización histórica de descuento | Existe una venta con un descuento del 10% registrado en caja. | ID Orden: 1045 | El panel muestra correctamente reflejado el campo "Descuento" con el valor exacto deducido. | [Ingresar lo observado en la pantalla] | ⬜ | [N/A] | Fernando | 11/06/2026 |
| **VE-FN12.CP2** | Sincronización matemática de totales | Venta guardada con múltiples ítems y un descuento global del 10%. | Comprobante: V-099, Subtotal: S/ 200.00 | El sistema calcula en pantalla de forma exacta: Total = Subtotal - Descuento (S/ 180.00). | [Ingresar lo observado en la pantalla] | ⬜ | [N/A] | Fernando | 11/06/2026 |
| **VE-FN12.CP3** | Filtro por estado de pedido | Base de datos cargada con órdenes en estados combinados en el entorno QA. | Criterio de búsqueda: "Pendiente" | La lista se actualiza mostrando de forma exclusiva las órdenes que no han sido concluidas. | [Ingresar lo observado en la pantalla] | ⬜ | [N/A] | Fernando | 11/06/2026 |
| **VE-FN13.CP1** | Transición de estado válida | El pedido existe previamente guardado en el estado inicial "Pendiente". | ID Orden: 1045, Acción: "Listo" | El estado cambia a "LISTO", guardando automáticamente la fecha, hora y el usuario logueado. | [Ingresar lo observado en la pantalla] | ⬜ | [N/A] | Fernando | 11/06/2026 |
| **VE-FN13.CP2** | Bloqueo de cambio ilegal en estado final | El pedido se encuentra guardado en su estado final de cierre "Entregado". | ID Orden: 1020, Acción: Forzar cambio | Los controles de cambio de estado se muestran completamente inactivos (propiedad disabled). | [Ingresar lo observado en la pantalla] | ⬜ | [N/A] | Fernando | 11/06/2026 |
| **VE-FN14.CP1** | Registro de pago parcial (Abono) | Venta registrada con un Total = S/ 200.00 y Saldo = S/ 200.00. | Monto abono: S/ 50.00, Medio: "Yape" | El saldo pendiente se actualiza automáticamente a S/ 150.00 y el estado cambia a Parcial. | [Ingresar lo observado en la pantalla] | ⬜ | [N/A] | Fernando | 11/06/2026 |
| **VE-FN14.CP2** | Error por sobrepago de saldo | Venta registrada con un saldo deudor exacto remanente de S/ 100.00. | Monto abono: S/ 105.00 | El sistema bloquea el guardado e indica en pantalla: "El monto no puede superar el saldo". | [Ingresar lo observado en la pantalla] | ⬜ | [N/A] | Fernando | 11/06/2026 |
| **VE-FN14.CP3** | Pago exacto (Saldar cuenta) | Venta registrada con un saldo deudor remanente de S/ 150.00. | Monto abono: S/ 150.00, Medio: "Efectivo" | El saldo de la deuda se reduce a S/ 0.00 y el estado cambia automáticamente a "Cancelado". | [Ingresar lo observado en la pantalla] | ⬜ | [N/A] | Fernando | 11/06/2026 |

##### Evidencias de Ejecución Fotográfica — Módulo VE

* **VE-FN12.CP1: Visualización histórica de descuento**
  ![Evidencia VE-FN12.CP1](https://url-de-tu-captura.com/ve_cp1.png)
* **VE-FN12.CP2: Sincronización matemática de totales**
  ![Evidencia VE-FN12.CP2](https://url-de-tu-captura.com/ve_cp2.png)
* **VE-FN12.CP3: Filtro por estado de pedido**
  ![Evidencia VE-FN12.CP3](https://url-de-tu-captura.com/ve_cp3.png)
* **VE-FN13.CP1: Transición de estado válida**
  ![Evidencia VE-FN13.CP1](https://url-de-tu-captura.com/ve_cp4.png)
* **VE-FN13.CP2: Bloqueo de cambio ilegal en estado final**
  ![Evidencia VE-FN13.CP2](https://url-de-tu-captura.com/ve_cp5.png)
* **VE-FN14.CP1: Registro de pago parcial (Abono)**
  ![Evidencia VE-FN14.CP1](https://url-de-tu-captura.com/ve_cp6.png)
* **VE-FN14.CP2: Error por sobrepago de saldo**
  ![Evidencia VE-FN14.CP2](https://url-de-tu-captura.com/ve_cp7.png)
* **VE-FN14.CP3: Pago exacto (Saldar cuenta)**
  ![Evidencia VE-FN14.CP3](https://url-de-tu-captura.com/ve_cp8.png)

---

#### 3.2.4. Gestión de Logística, Inventario y Proveedores (LO)

Este bloque cubre la ejecución física de pruebas sobre el catálogo de alta y edición de productos, el comportamiento dinámico de las características de monturas, las transacciones del modal de ajuste de stock y la reactividad del motor de búsqueda y filtros avanzados.

**Requisito(s) asociado(s):** RF-015, RF-016, RF-017  
**Rol de usuario:** Operador de Logística / Administrador  

| ID CP | Nombre | Precondiciones | Datos de entrada | Resultado esperado | Resultado obtenido | Estado | ID Defecto | Ejecutado por | Fecha |
|:-----:|--------|----------------|-----------------|-------------------|-------------------|:------:|:----------:|:-------------:|:-----:|
| **LO-FN15.CP1** | Adaptación y registro válido de producto tipo Montura | Pantalla "Nuevo Producto" desplegada en la interfaz. | Categoría: "Monturas", Proveedor: "Proveedor Genérico", Marca: "Ray-Ban", Material: "TR", Género: "Unisex", Modelo-Talla: "54-20-80", Costo: 50.00, Precio Venta: 120.00, Stock Actual: 20, Stock Mínimo: 5 | El producto se registra con éxito en la base de datos PostgreSQL, se cierra el formulario y se visualiza en el inventario general. | [Ingresar lo observado en la pantalla] | ⬜ | [N/A] | Fernando | 11/06/2026 |
| **LO-FN15.CP2** | Restricción de registro con Precio de Venta menor al Costo | Formulario "Nuevo Producto" o "Editar Producto" abierto en el sistema. | Categoría: "Lunas", Costo (S/.): 100.00, Precio Venta (S/.): 85.00, Stock Actual: 10 | El sistema bloquea el envío de la petición, interrumpe el guardado y despliega una alerta roja de consistencia financiera (RN-LO-001). | [Ingresar lo observado en la pantalla] | ⬜ | [N/A] | Fernando | 11/06/2026 |
| **LO-FN15.CP3** | Rechazo de guardado por omisión de campos obligatorios vacíos | Formulario de alta o edición desplegado en la interfaz. | Categoría: "Monturas", Marca: "", Modelo - Talla: "", Costo: 40.00, Precio Venta: 90.00 | El formulario no se procesa, la pantalla se congela y los campos requeridos se resaltan de forma visual en color de alerta. | [Ingresar lo observado en la pantalla] | ⬜ | [N/A] | Fernando | 11/06/2026 |
| **LO-FN16.CP1** | Ajuste manual de stock ascendente por movimiento de Entrada | Producto "MON-001" con código "M16" cargado en el modal; Stock actual = 201. | Tipo de Movimiento: "Entrada", Cantidad: 1 | El modal proyecta temporalmente "Stock después del ajuste: 202" y, al confirmar, la grilla del inventario se actualiza asíncronamente a 202. | [Ingresar lo observado en la pantalla] | ⬜ | [N/A] | Fernando | 11/06/2026 |
| **LO-FN16.CP2** | Bloqueo de ajuste de stock por Salida mayor al inventario disponible | Modal de ajuste de stock abierto para el código "M16"; Stock actual = 201. | Tipo de Movimiento: "Salida", Cantidad: 202 | El sistema bloquea la confirmación o arroja un mensaje de error impidiendo existencias negativas (RN-LO-005). | [Ingresar lo observado en la pantalla] | ⬜ | [N/A] | Fernando | 11/06/2026 |
| **LO-FN17.CP1** | Consulta reactiva mediante el filtro de búsqueda por código nativo | Panel principal de Inventario cargado con el registro activo del código "M16". | Texto de búsqueda: "M16" | La grilla del inventario se filtra en tiempo real aislando y mostrando exclusivamente la fila correspondiente al producto indexado. | [Ingresar lo observado en la pantalla] | ⬜ | [N/A] | Fernando | 11/06/2026 |
| **LO-FN17.CP2** | Filtrado avanzado multi-parámetro cruzado de existencias | Catálogo con múltiples monturas y marcas registradas en el entorno unificado. | Categoría: "Monturas", Material: "TR", Precio Mínimo: 0.00, Precio Máximo: 150.00 | La tabla se actualiza aplicando los criterios de forma lógica (AND), ocultando los productos que no cumplan con el precio o el material. | [Ingresar lo observado en la pantalla] | ⬜ | [N/A] | Fernando | 11/06/2026 |

##### Evidencias de Ejecución Fotográfica — Módulo LO

* **LO-FN15.CP1: Adaptación y registro válido de producto tipo Montura**
    ![image](https://hackmd.io/_uploads/BkL-hRvWMe.png)

  ![image](https://hackmd.io/_uploads/Syv-O0vWzg.png)

* **LO-FN15.CP2: Restricción de registro con Precio de Venta menor al Costo**
  ![Evidencia LO-FN15.CP2](https://url-de-tu-captura.com/lo_cp2.png)

* **LO-FN15.CP3: Rechazo de guardado por omisión de campos obligatorios vacíos**
  ![Evidencia LO-FN15.CP3](https://url-de-tu-captura.com/lo_cp3.png)

* **LO-FN16.CP1: Ajuste manual de stock ascendente por movimiento de Entrada**
  ![Evidencia LO-FN16.CP1](https://url-de-tu-captura.com/lo_cp4.png)

* **LO-FN16.CP2: Bloqueo de ajuste de stock por Salida mayor al inventario disponible**
  ![Evidencia LO-FN16.CP2](https://url-de-tu-captura.com/lo_cp5.png)

* **LO-FN17.CP1: Consulta reactiva mediante el filtro de búsqueda por código nativo**
  ![Evidencia LO-FN17.CP1](https://url-de-tu-captura.com/lo_cp6.png)

* **LO-FN17.CP2: Filtrado avanzado multi-parámetro cruzado de existencias**
  ![Evidencia LO-FN17.CP2](https://url-de-tu-captura.com/lo_cp7.png)
  
#### 3.2.5. Dashboard

Este bloque cubre la ejecución física de pruebas relacionadas con la visualización de pedidos pendientes, movimientos de caja y control de acceso a información financiera según el rol del usuario.

**Requisito(s) asociado(s):** RF-026, RF-027, RF-028  
**Rol de usuario:** Gerente / Cajero / Administrador

| ID CP | Nombre | Precondiciones | Datos de entrada | Resultado esperado | Resultado obtenido | Estado | ID Defecto | Ejecutado por | Fecha |
|:-----:|--------|----------------|-----------------|-------------------|-------------------|:------:|:----------:|:-------------:|:-----:|
| **DB-FN26.CP1** | Visualizar pedidos pendientes cuando existen pedidos | Existen pedidos en estado Pendiente, No Listo o Pendiente de Pago. | Pedido pendiente registrado. | El dashboard muestra los pedidos pendientes y permite acceder a su detalle. | [Ingresar lo observado en la pantalla] | ⬜ | [N/A] | Fernando | 11/06/2026 |
| **DB-FN26.CP2** | Visualizar dashboard sin pedidos pendientes | No existen pedidos pendientes en el sistema. | Ninguno. | El sistema muestra el mensaje "No hay ventas listas" o equivalente. | [Ingresar lo observado en la pantalla] | ⬜ | [N/A] | Fernando | 11/06/2026 |
| **DB-FN27.CP1** | Mostrar movimientos de caja abierta | Existe una caja abierta con movimientos registrados. | Apertura, ingreso y egreso registrados. | El dashboard muestra apertura, ingresos, egresos y saldo actual de la caja. | [Ingresar lo observado en la pantalla] | ⬜ | [N/A] | Fernando | 11/06/2026 |
| **DB-FN27.CP2** | Visualización de caja sin movimientos | Existe una caja abierta sin ingresos ni egresos registrados. | Monto inicial S/0.00. | El sistema muestra saldo S/0.00 y no presenta movimientos adicionales. | [Ingresar lo observado en la pantalla] | ⬜ | [N/A] | Fernando | 11/06/2026 |
| **DB-FN28.CP1** | Visualización de ganancias para Gerente | Usuario autenticado con rol GERENTE. | Credenciales de gerente. | Se visualiza la sección de ganancias dentro del Dashboard. | [Ingresar lo observado en la pantalla] | ⬜ | [N/A] | Fernando | 11/06/2026 |
| **DB-FN28.CP2** | Ocultar ganancias para Cajero | Usuario autenticado con rol CAJERO. | Credenciales de cajero. | La sección de ganancias no se muestra dentro del Dashboard. | [Ingresar lo observado en la pantalla] | ⬜ | [N/A] | Fernando | 11/06/2026 |
| **DB-FN28.CP3** | Cambio de visualización al cambiar de rol | Existen usuarios registrados con roles Gerente y Cajero. | Credenciales de ambos usuarios. | La información mostrada en el Dashboard cambia según el rol autenticado. | [Ingresar lo observado en la pantalla] | ⬜ | [N/A] | Fernando | 11/06/2026 |

##### Evidencias de Ejecución Fotográfica — Módulo DB

* **DB-FN26.CP1: Visualizar pedidos pendientes cuando existen pedidos**
  ![Evidencia DB-FN26.CP1](https://url-de-tu-captura.com/db_cp1.png)

* **DB-FN26.CP2: Visualizar dashboard sin pedidos pendientes**
  ![Evidencia DB-FN26.CP2](https://url-de-tu-captura.com/db_cp2.png)

* **DB-FN27.CP1: Mostrar movimientos de caja abierta**
  ![Evidencia DB-FN27.CP1](https://url-de-tu-captura.com/db_cp3.png)

* **DB-FN27.CP2: Visualización de caja sin movimientos**
  ![Evidencia DB-FN27.CP2](https://url-de-tu-captura.com/db_cp4.png)

* **DB-FN28.CP1: Visualización de ganancias para Gerente**
  ![Evidencia DB-FN28.CP1](https://url-de-tu-captura.com/db_cp5.png)

* **DB-FN28.CP2: Ocultar ganancias para Cajero**
  ![Evidencia DB-FN28.CP2](https://url-de-tu-captura.com/db_cp6.png)

* **DB-FN28.CP3: Cambio de visualización al cambiar de rol**
  ![Evidencia DB-FN28.CP3](https://url-de-tu-captura.com/db_cp7.png)


---

#### 3.2.6. Generación de Reportes y Estadísticas (SU)
Este bloque cubre la ejecución de las gráficas, filtros cronológicos y la validación de la regla comercial de restricción financiera.

**Requisito(s) asociado(s):** RF-018, RF-019, RF-020, RF-021, RN-RE-001
**Rol de usuario:** Gerente

| ID CP | Nombre | Precondiciones | Datos de entrada | Resultado esperado | Resultado obtenido | Estado | ID Defecto | Ejecutado por | Fecha |
| ------ | ------ | ------ | ------ | ------ | ------ | ------ | ------ | ------ | ------ |
| **SU-FN18.CP1** | Generación de reporte con datos válidos | Rol Gerente autenticado, ventas registradas en el mes | Rango de fechas: (ej. 01/05 al 31/05) | Reporte muestra ingresos totales, número de transacciones y ticket promedio | Gráficas generadas con datos correctos. | ✅ | N/A | Machacas | 11/06/2026 |
| **SU-FN18.CP2** | Generación de reporte en periodo sin ventas | Rol Gerente autenticado | Rango de fechas donde no hay operaciones registradas | Mensaje indicando ausencia de datos, tablas y gráficas en 0 | Reporte renderizado en cero sin crashear. | ✅ | N/A | Machacas | 11/06/2026 |
| **SU-FN18.CP3** | Filtro de reporte con fechas invertidas | Rol Gerente autenticado | Fecha Incio: 31/05/2026, Fecha Fin: 01/05/2026 | El sistema lanza error indicando "La fecha final no puede ser anterior..." | Se validó cronología y bloqueó búsqueda. | ✅ | N/A | Machacas | 11/06/2026 |
| **SU-FN19.CP1** | Cálculo límite de ganancias netas | Ventas registradas de productos con Costo > 0 | Sin entrada manual (Generación automática) | El sistema calcula correctamente: Ingresos totales - Costos = Ganancia | Matemática de ganancia exacta validada. | ✅ | N/A | Machacas | 11/06/2026 |
| **SU-FN20.CP1** | Filtro de productos de mayor rotación | Productos con stock descontado por ventas recientes | N/A (Ordenar por "Mayor rotación") | Lista jerarquizada correctamente mostrando categorías y productos más demandados | Productos ordenados de mayor a menor ventas. | ✅ | N/A | Machacas | 11/06/2026 |
| **SU-FN20.CP2** | Estadísticas sin datos para Ticket Promedio | Rol Gerente, no hubo ventas en el día filtrado | Filtro por el día actual (sin operaciones) | El Ticket Promedio se muestra como S/. 0.00 y no lanza error de división por cero | Muestra S/. 0.00 sin error del sistema. | ✅ | N/A | Machacas | 11/06/2026 |
| **SU-FN21.CP1** | Gráficas de distribución por caja y vendedor | Rol Gerente, al menos 2 cajas con movimientos | Día actual | Gráficos reflejan correctamente la suma de dinero procesado en la Caja A vs Caja B | Gráfico circular renderizado con montos. | ✅ | N/A | Machacas | 11/06/2026 |
| **SU-RN01.CP1** | Restricción de acceso a reportes (Cajero) | Usuario con rol "Cajero" autenticado | Clic en el módulo de "Reportes y Estadísticas" | El sistema bloquea el acceso, oculta el módulo o muestra "Privilegios insuficientes" | El cajero no pudo acceder al módulo (Restringido). | ✅ | N/A | Machacas | 11/06/2026 |

###### Evidencias de Ejecución Fotográfica — Módulo SU
*   **SU-FN18.CP1: Reporte de ingresos renderizado**
*   **SU-FN18.CP3: Error de validación de fechas límite**
*   **SU-RN01.CP1: Restricción de seguridad por Rol probada**

---

#### 3.2.7. 
---

#### 3.2.8. 

---

#### 3.2.9. 

---

#### 3.2.10. 
---

#### 3.2.11. 
---

#### 3.2.12. 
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

## 5. Conclusiones

> 📝 *Resume los hallazgos más relevantes de la ejecución: nivel de calidad del sistema, funcionalidades con mayor densidad de defectos, requisitos sin cobertura y cumplimiento de los criterios de salida definidos en el plan de pruebas. Eliminar esta nota al completar.*

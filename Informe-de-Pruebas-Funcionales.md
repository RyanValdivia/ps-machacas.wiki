# Informe de Ejecución de Casos de Prueba Funcionales

---

## Índice

1. [Introducción](#1-introducción)
   - 1.1. [Propósito](#11-propósito)
   - 1.2. [Alcance](#12-alcance)
   - 1.3. [Referencias](#13-referencias)
2. [Entorno de Pruebas](#2-entorno-de-pruebas)
   - 2.1. [Configuración](#21-configuración)
   - 2.2. [Limitaciones](#22-limitaciones)
   - 2.3. [Estrategia de Métodos de Prueba Aplicados](#23-estrategia-de-métodos-de-prueba-aplicados)
3. [Resultados de Ejecución](#3-resultados-de-ejecución)
   - 3.1. [Detalles de Ejecución](#31-detalles-de-ejecución)
     - 3.1.1. [Gestión de Clientes (CLI)](#311-gestión-de-clientes-cli)
     - 3.1.2. [Gestión de Punto de Venta (VCA)](#312-gestión-de-punto-de-venta-vca)
     - 3.1.3. [Gestión de Ventas (VE)](#313-gestión-de-ventas-ve)
     - 3.1.4. [Gestión de Logística, Inventario y Proveedores (LO)](#314-gestión-de-logística-inventario-y-proveedores-lo)
     - 3.1.5. [Dashboard](#315-dashboard)
     - 3.1.6. [Generación de Reportes y Estadísticas (SU)](#316-generación-de-reportes-y-estadísticas-su)
     - 3.1.7. [Control de Usuarios, Permisos y Seguridad (US)](#317-control-de-usuarios-permisos-y-seguridad-us)
4. [Cobertura](#4-cobertura)
   - 4.1. [Ejecuciones Manuales](#41-ejecuciones-manuales)
   - 4.2. [Matriz de Trazabilidad](#42-matriz-de-trazabilidad)
5. [Conclusiones](#5-conclusiones)
---

## 1. Introducción

**Proyecto:** RegistraMe  
**Versión evaluada:** 3.0.0  
**Fecha de elaboración:** 10/06/2026  
**Elaborado por:** Machacas  

### 1.1. Propósito

El presente informe tiene como objetivo documentar la ejecución de pruebas funcionales realizadas sobre el sistema **RegistraMe**. A través de este informe se deja constancia de los resultados obtenidos, los defectos identificados y el grado de cumplimiento de los requisitos evaluados, con el fin de proporcionar información útil para la validación de la calidad del producto.

### 1.2. Alcance
Este proceso abarca todas las áreas del sistema RegistraMe abarcando todas las pruebas de caja negra. Las pruebas incluyen todas las acciones posibles por modulos y requeriiento para cubrir todas las funcionalidades completas.

### 1.3. Referencias

| # | Documento | Versión | Enlace |
|---|-----------|:-------:|--------|
| 1 | Catalogo e Pruebas | 1.2 | https://docs.google.com/spreadsheets/d/1HXnoMWt0sbGWXl5WDc8nUDHpvwH671bN-JVde19SBXQ/edit?gid=546606721#gid=546606721  |




## 2. Entorno de Pruebas

Para asegurar que la plataforma RegistraMe funcione correctamente se estableció un entorno de pruebas específico. Este entorno simula el uso real del sistema, pero de manera controlada y segura desplegado.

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
Partición de Equivalencia: se dividieron los posibles datos de entrada en grupos válidos e inválidos para reducir la cantidad de pruebas necesarias sin perder cobertura funcional. Por ejemplo, se probaron diferentes roles de usuario (Gerente, Cajero, Vendedor, Logística, Optómetra) para verificar permisos y restricciones de acceso.
Análisis de Valores Límite: se probaron valores cercanos a los extremos permitidos, como límites de caracteres en campos de texto, fechas cercanas a hoy o campos vacíos, para observar si el sistema maneja correctamente estas situaciones.

Validación de Entradas: se ingresaron datos mal formateados, incompletos o erróneos para confirmar que el sistema rechaza correctamente estas entradas con mensajes claros y sin comportamientos inesperados.

Pruebas de Seguridad y Transición de Estados: se simularon acciones como intentar acceder a secciones sin estar autenticado o cambiar de roles, para verificar que el sistema mantenga una navegación segura y no permita acciones no autorizadas.

Pruebas de Casos de Uso: se siguieron paso a paso los flujos principales del sistema (como registrar una venta, abrir y cerrar caja, gestionar inventario o consultar reportes) para asegurar que cada funcionalidad trabaje como se espera desde el punto de vista del usuario final.

Tablas de Decisión: se organizaron combinaciones de condiciones y respuestas esperadas en tablas para validar correctamente reglas complejas del sistema, como permisos por rol o visibilidad de mensajes según configuraciones.


## 3. Resultados de Ejecución

### 3.1. Detalles de Ejecución

#### 3.1.1. Gestión de Clientes (CLI)
Este bloque detalla la ejecución de las pruebas sobre el registro manual y automático de clientes, validación de datos y vinculación de historiales y recetas clínicas.

**Requisito(s) asociado(s):** RF-001, RF-002, RF-003, RF-004.
**Rol de usuario:** Cajero / Optómetra

| ID CP | Nombre | Precondiciones | Datos de entrada | Resultado esperado | Resultado obtenido | Estado | ID Defecto | Ejecutado por | Fecha |
| ------ | ------ | ------ | ------ | ------ | ------ | ------ | ------ | ------ | ------ |
| **CL-FN01.CP1** | Registro manual de cliente válido | Módulo clientes habilitado, usuario autenticado | DNI: 8 dígitos válidos, Nombre, Celular: 9 dígitos | Cliente registrado correctamente y visible en listado | El cliente se registró correctamente y aparece en la base de datos. | ✅ | N/A | Luis | 09/06/2026 |
| **CL-FN01.CP2** | Validación de longitud límite de DNI | Módulo clientes habilitado | DNI con 7 dígitos (Límite inferior) | Error de validación en pantalla, no permite guardar | El sistema bloqueó el guardado y mostró el mensaje de error de longitud. | ✅ | N/A | Luis | 09/06/2026 |
| **CL-FN01.CP3** | Registro con campos obligatorios vacíos | Módulo clientes habilitado | Se ingresa DNI, pero se deja "Nombre completo" y "Celular" en blanco | El sistema impide el guardado y resalta en rojo los campos nombre y celular indicando que son obligatorios | Los campos se resaltaron en rojo como obligatorios. | ✅ | N/A | Luis | 09/06/2026 |
| **CL-FN01.CP4** | Validación de longitud de celular | Módulo clientes habilitado | Celular con 8 dígitos (ej. 98765432) | Error de validación, el sistema exige exactamente 9 dígitos para el celular peruano | El sistema mostró la alerta exigiendo 9 dígitos. | ✅ | N/A | Luis | 09/06/2026 |
| **CL-FN02.CP1** | Creación automática con DNI existente | Caja abierta, compra en curso, DNI ya existe en BD | DNI: "12345678" (Previamente registrado) | El sistema recupera el cliente existente, no crea duplicado y asocia la compra | Se recuperó el cliente existente correctamente para la venta. | ✅ | N/A | Luis | 09/06/2026 |
| **CL-FN02.CP2** | Creación automática de cliente nuevo en compra | Caja abierta, DNI NO existe en el sistema | DNI: "87654321", Nombre: "Juan Perez" | El sistema crea un cliente nuevo automáticamente y lo asocia a la orden de venta actual | Cliente nuevo creado y asociado al pedido sin errores. | ✅ | N/A | Luis | 09/06/2026 |
| **CL-FN03.CP1** | Recuperación de historial de compras | Cliente "Activo" con al menos 1 venta concluida | Buscar por DNI del cliente | Muestra fecha, productos, estado del pedido, total y métodos de pago | El historial cargó correctamente con todos los detalles de la compra. | ✅ | N/A | Luis | 09/06/2026 |
| **CL-FN04.CP1** | Registro de nueva receta médica | Usuario Optómetra autenticado, cliente registrado | Esfera, cilindro, eje, DIP, Tipo de lente | Historial clínico actualizado cronológicamente con la nueva receta | Los datos ópticos se guardaron en la historia clínica del paciente. | ✅ | N/A | Luis | 09/06/2026 |

###### Evidencias de Ejecución Fotográfica — Módulo CL
*   **CL-FN01.CP1:** Captura del registro de cliente manual exitoso y visible en la base de datos.
![image](https://hackmd.io/_uploads/rJ_sJ1d-Gx.png)
![image](https://hackmd.io/_uploads/ryjkx1dWGe.png)

*   **CL-FN01.CP2:** Captura del mensaje de error bloqueando el guardado por DNI de 7 dígitos (AVL).

![image](https://hackmd.io/_uploads/HkkffJd-fl.png)
![image](https://hackmd.io/_uploads/B1CYfkdWfx.png)


*   **CL-FN01.CP3:** Captura del formulario con los campos "Nombre" y "Celular" resaltados en rojo por estar vacíos.
![image](https://hackmd.io/_uploads/rJA7lJuZMe.png)
![image](https://hackmd.io/_uploads/ryZBx1dZzx.png)

*   **CL-FN01.CP4:** Captura de la alerta visual exigiendo exactamente 9 dígitos para el número de celular.
![image](https://hackmd.io/_uploads/SJbU7JuWfx.png)


*   **CL-FN02.CP2:** Captura de la creación automática y asociación del cliente nuevo desde la orden de venta.
![image](https://hackmd.io/_uploads/BkQjXydZfl.png)

*   **CL-FN03.CP1:** Captura de pantalla del historial de compras cargado con los detalles, estado y total del pedido.
![image](https://hackmd.io/_uploads/rJmdEJ_-zl.png)



#### 3.1.2. Gestión de Punto de Venta (VCA)

Este bloque detalla la ejecución integral de las pruebas sobre el ciclo de vida de la caja, la validación de productos en el punto de venta, la aplicación de descuentos y el registro de movimientos financieros detallados.

**Requisito(s) asociado(s):** RF-005, RF-006, RF-007, RF-008, RF-009, RF-010, RF-011.
**Rol de usuario:** Cajero / Administrador.
| ID CP        | Nombre                                | Precondiciones                               | Datos de entrada                                      | Resultado esperado                                                                 | Resultado obtenido                                                                 | Estado | ID Defecto | Ejecutado por | Fecha    |
|--------------|---------------------------------------|----------------------------------------------|-------------------------------------------------------|------------------------------------------------------------------------------------|------------------------------------------------------------------------------------|--------|------------|---------------|----------|
| **CA-FN05.CP1** | Apertura con monto inicial válido     | Caja cerrada, usuario cajero autenticado.     | Monto inicial: S/ 100.00.                             | Sección de punto de venta abierta                                                  | Sección de punto de venta abierta                                                  | ✅     |            | Fabiana       | 09/06/26 |
| **CA-FN05.CP2** | Apertura con monto no válido          | Caja cerrada, usuario cajero autenticado.     | Monto inicial: S/ -10.00.                             | No se permite signos negativos en el textfield                       | No se permite signos negativos en el textfield                          | ✅     |            | Fabiana       | 09/06/26 |
| **CA-FN05.CP3** | Apertura con montos extremos          | Caja cerrada, usuario cajero autenticado.     | Monto: S/ 0.001 (bajo) / S/ 1,000,000.                | No permite abrir números tan altos                                                 | No permite abrir números tan altos                                                 | ✅     |            | Fabiana       | 09/06/26 |
| **CA-FN06.CP1** | Obtención de producto por código      | Caja abierta, producto registrado en inventario. | Código válido de producto existente.                  | Producto recuperado correctamente con todos sus datos                              | Producto recuperado correctamente con todos sus datos                              | ✅     |            | Fabiana       | 09/06/26 |
| **CA-FN06.CP2** | Búsqueda de producto inexistente      | Caja abierta, cajero autenticado.             | Código inexistente.                                   | El sistema no devuelve ningún producto como resultado                              | El sistema no devuelve ningún producto como resultado                              | ✅     |            | Fabiana       | 09/06/26 |
| **CA-FN06.CP3** | Búsqueda de producto sin stock        | Caja abierta, producto sin unidades disponibles. | Código válido de producto con stock 0.                | El sistema no permite obtener el producto para la venta                            | El sistema no permite obtener el producto para la venta                            | ✅     |            | Fabiana       | 09/06/26 |
| **CA-FN07.CP1** | Descuentos en valores límite          | Caja abierta, producto recuperado (Precio: S/ 80). | Descuento: S/ 80.00 y S/ 1.00.                       | Precio calculado correctamente; error para valores que exceden el total.           | Precio calculado correctamente; error para valores que exceden el total.           | ✅     |            | Fabiana       | 09/06/26 |
| **CA-FN07.CP2** | Combinaciones de recuperación y descuento | Caja abierta e inventario con productos.     | Código válido/inválido + Descuento válido/inválido.   | El sistema solo permite el descuento si el código y monto son correctos.           | El sistema solo permite el descuento si el código y monto son correctos.           | ✅     |            | Fabiana       | 09/06/26 |
| **CA-FN08.CP1** | Registro de venta válida              | Caja abierta, productos con stock disponible. | Cliente: F. Pacheco, DNI: 74206871, Prod: M001.       | Venta registrada, reducción de stock y opción de imprimir orden.                   | Venta registrada, reducción de stock y opción de imprimir orden./ Venta no permite ser procesada por blouqueo de boton cuando existen datos invalidos.                  | ✅     |            | Fabiana       | 09/06/26 |
| **CA-FN08.CP2** | Validación de cantidad (AVL)          | Caja abierta, stock suficiente (100).         | Cantidad: 0, 1, 100.                                 | Bloqueo en cantidad 0 y 100; aceptación en 1; error si excede el stock.            | Bloqueo en cantidad 0; aceptación en 1 Bloqueo en 100 (excede el stock); error si excede el stock.            | ✅     |            | Fabiana       | 09/06/26 |
| **CA-FN08.CP3** | Cambio de estado por venta            | Caja en estado "Abierta".                     | Registro de la primera venta.                         | El estado de la caja cambia automáticamente a “Con movimiento”.                    | El estado de la caja cambia automáticamente a “Con movimiento”.                    | ✅     |            | Fabiana       | 09/06/26 |
| **CA-FN09.CP1** | Asociación de vendedor a venta        | Caja abierta, usuario cajero autenticado.     | Vendedor: F. Pacheco, Cliente: F. Pacheco.            | La venta se registra vinculada correctamente al vendedor seleccionado asociada a ventas del vendedo| La venta se registra vinculada correctamente al vendedor seleccionado.             | ✅     |            | Fabiana       | 09/06/26 |
| **CA-FN10.CP1** | Asociación de cliente (Creación auto) | Caja abierta, cliente no registrado previamente. | Cliente: Sergio Hancco, DNI: 75365396.               | Cliente creado automáticamente y vinculado a la venta actual.                     | Cliente creado automáticamente y vinculado a la venta actual. Se refleja su creación en los modulos ventas y clientes.                     | ✅     |            | Fabiana       | 09/06/26 |
| **CA-FN11.CP1** | Generación visual de comprobante      | Venta confirmada con cliente registrado.      | Prod: Montura M0005, Pago: Yape.                      | Comprobante visual generado con datos de cliente, productos y totales.             | Comprobante visual generado con datos de cliente, productos y totales.             | ✅     |            | Fabiana       | 09/06/26 |
| **CA-FN12.CP1** | Registro de ingreso válido            | Caja abierta, cajero autenticado.             | Monto: S/ 200, Concepto: Abono cliente.               | Ingreso registrado en historial con monto, responsable y fecha.                    | Ingreso registrado en historial con monto, responsable y fecha.                    | ✅     |            | Fabiana       | 09/06/26 |
| **CA-FN12.CP2** | Límites en movimientos de caja        | Caja abierta.                                 | Monto: S/ 0, S/ -50, S/ 10,000.                       | Error en montos 0 o negativos; aceptación en montos válidos.                       | Error en montos 0 o negativos; aceptación en montos válidos.                       | ✅     |            | Fabiana       | 09/06/26 |
| **CA-FN12.CP3** | Combinaciones de ingresos/egresos     | Caja abierta.                                 | Combinación de concepto, monto y responsable.         | Registro exitoso solo si todos los campos cumplen la validación.                   | Registro exitoso solo si todos los campos cumplen la validación.                   | ✅     |            | Fabiana       | 09/06/26 |
| **CA-FN12.CP4** | Estado de caja por movimiento extra   | Caja en estado "Abierta".                     | Registro de un ingreso o egreso.                      | La caja transiciona al estado “Con movimiento” y se guarda en log.                 | La caja transiciona al estado “Con movimiento” y se guarda en log.                 | ✅     |            | Fabiana       | 09/06/26 |
| **CA-FN12.CP5** | Validación de texto en concepto       | Caja abierta.                                 | Concepto: [vacío] o [caracteres especiales].          | El sistema arroja error de validación y no acepta el registro.                     | El sistema arroja error de validación y no acepta el registro.                     | ✅     |            | Fabiana       | 09/06/26 |
| **CA-FN13.CP1** | Cálculo automático (Cuadre)           | Caja abierta con movimientos registrados.     | Conteo físico: S/ 1000, Ingresos Yape: S/ 500.        | Cálculo muestra Diferencia = 0 y permite el cierre correcto.                       | Cálculo muestra Diferencia = 0 y permite el cierre correcto.                       | ✅     |            | Fabiana       | 09/06/26 |
| **CA-FN13.CP2** | Validación de diferencias (Faltante)  | Caja abierta con movimientos registrados.     | Conteo físico: S/ 950 (Esperado: S/ 1500).            | El sistema calcula y muestra una diferencia de -50 (faltante).                     | El sistema calcula y muestra una diferencia de -50 (faltante).                     | ✅     |            | Fabiana       | 09/06/26 |
| **CA-FN14.CP1** | Reporte consolidado de cierre         | Caja abierta con ingresos mixtos.             | Efec: S/ 500, Yape: S/ 300, Egreso: S/200 | VIsualizacion correcta de caja |  VIsualizacion correcta de caja |✅     |            | Fabiana       | 11/06/26 |

---

###### Evidencias de Ejecución Fotográfica — Módulo CA

*   **CA-FN05.CP1: Apertura de caja registrada y vista de caja**
    > ![image](https://hackmd.io/_uploads/H1bmby_Zzl.png)
    > Colocamos un monto inicial valido
    > ![image](https://hackmd.io/_uploads/S1trYm_ZGl.png)


    > ![image](https://hackmd.io/_uploads/HJvWa0PZfx.png)
    > Obtenemos un buen resultado, se entra correctamente

*   **CA-FN05.CP2: Apertura de caja con monto no valido**
    > ![image](https://hackmd.io/_uploads/rJAmMy_-zx.png)
    > El label solo no permite añadir signos

*   **CA-FN05.CP3: Monto Inicial con cantidad grandes y bajas**
    > ![image](https://hackmd.io/_uploads/r1fx4md-Ml.png)
    > No permite abrir caja con numeros pequeños ni grandes

*   **CA-FN06.CP1: Ingreso de código valido (producto registrado)**
    > ![image](https://hackmd.io/_uploads/BJlKDJ_Wfe.png)
    > Se recupera correctamente el ingreso

*   **CA-FN06.CP2: Ingreso de código de producto no existente**
    > ![image](https://hackmd.io/_uploads/S1x39yOZMe.png)
    > Ningun producto coincidente

*   **CA-FN06.CP3: Ingreso de código  de producto sin stock**
    > ![image](https://hackmd.io/_uploads/HkdOKJdbGx.png)
    > No se visualiza ninguna obtencion de producto.


*   **CA-FN07.CP1: Aplicación de descuentos en valores límite**
    > ![image](https://hackmd.io/_uploads/HyykPQdWze.png)
    > Para el precio S./ 80 el valor minimo de descuento S./1

    > ![image](https://hackmd.io/_uploads/Hk44vQ_ZMg.png)
    > Para el precio S./ 80 el valor minimo de descuento S./80


*   **CA-FN07.CP2: Combinaciones de recuperación y aplicación de descuentos**

| Condición | Happy Path | Caso 2 | Acción Sistema |
|-----------|:---:|:---:|----------------|
| Código Válido | SÍ | SÍ | **Caso 1:** Descuento aplicado.![image](https://hackmd.io/_uploads/Sypf4SOWGx.png)|
| Descuento $\le$ Precio | SÍ | NO | **Caso 2:** Se coloca el maximo permisible, no acepta unidades mayores ![image](https://hackmd.io/_uploads/SyEEVrdZzg.png) ![image](https://hackmd.io/_uploads/r1EdVBdWfg.png)|

    

*   **CA-FN08.CP1: Registro de venta con datos válidos e invalidos**
    > ![image](https://hackmd.io/_uploads/ryqqUHubMx.png)
    > ![image](https://hackmd.io/_uploads/S1-hUH_WGl.png)
    > ![image](https://hackmd.io/_uploads/BJqn8SObfl.png)
    > Proceso para datos validos, correctos

    > ![image](https://hackmd.io/_uploads/S1M7PH_bfe.png)
    > Proceso con datos invalidos (Producto): resultado - Venta imposible de continuar, boton "Procesar Venta" desactivado




*   **CA-FN08.CP2:Validación de cantidad de productos en venta** 
    > ![image](https://hackmd.io/_uploads/rJQBYHu-Gx.png)
    > ![image](https://hackmd.io/_uploads/ByJwFB_-fg.png)
    > ![image](https://hackmd.io/_uploads/BkKwYrd-zx.png)
    > Proceso de precondiciones para el caso
    
    > ![image](https://hackmd.io/_uploads/S16qYHubzg.png)
    > AVL 0 unidades: Boton bloqueado para unidades no validas, no permite bajar a 0 unidades

    > ![image](https://hackmd.io/_uploads/ry3iYrd-Ge.png)
    > ![image](https://hackmd.io/_uploads/rks3Fru-zg.png)
    > AVL 1 unidad: Unidades validas se concreta la venta.

    >![image](https://hackmd.io/_uploads/BJ21cBObMg.png)
    >AVL 100 unidades (Fuera de stock) Boton bloqueado para unidades fuera de stock.


*   **CA-FN08.CP3: Flujo de estados en registro de venta**
    > ![image](https://hackmd.io/_uploads/ry3iYrd-Ge.png)
    > ![image](https://hackmd.io/_uploads/rks3Fru-zg.png)
    > ![image](https://hackmd.io/_uploads/rkuuhrdWfx.png)
    > ![image](https://hackmd.io/_uploads/rkKs2Hu-zx.png)
    > ![image](https://hackmd.io/_uploads/BkRk6H_Zzg.png)
    > ![image](https://hackmd.io/_uploads/BJx-TSuWGe.png)
    > ![image](https://hackmd.io/_uploads/BkoW6Sd-Mg.png)
    > Flujo de estados: Proceso de venta concretada -> Caja estado abierta con ventas -> Caja Cerrada

*   **CA-FN09.CP1: Asociación de vendedor válido a la venta**
    > ![image](https://hackmd.io/_uploads/rJD5TrO-Gx.png)
    > ![image](https://hackmd.io/_uploads/BJHspHdZMg.png)
    > ![image](https://hackmd.io/_uploads/Sk0spHOWzg.png)
    > ![image](https://hackmd.io/_uploads/r1DTTruWzl.png)
    > Venta registrada con vendedor por defecto (Happy Path) asociada y registrada en historial de ventas y asociada a ventas del vendedor


*   **CA-FN10.CP1: Asociación de cliente válido a la venta**
    >![image](https://hackmd.io/_uploads/rJeygUubMl.png)
    >![image](https://hackmd.io/_uploads/ByLSxLOZzx.png)
    >![image](https://hackmd.io/_uploads/SyNLxU_WMg.png)
    >![image](https://hackmd.io/_uploads/Hk3vx8OZfe.png)
    > Se crea un cliente nuevo en automatico en cuanto se hace una venta si es que no estaba registrado antes.
    
*   **CA-FN11.CP1: Generación visual de comprobante de venta**
    >![image](https://hackmd.io/_uploads/rJeygUubMl.png)
    >![image](https://hackmd.io/_uploads/ByLSxLOZzx.png)
    >![image](https://hackmd.io/_uploads/SyNLxU_WMg.png)
    >![image](https://hackmd.io/_uploads/Hk3vx8OZfe.png)
    > Previsualización de impresion de ticket en llenado valido de datos.

*   **CA-FN12.CP1: Registro de ingreso válido en caja**
    > ![image](https://hackmd.io/_uploads/SJTc-UdWfe.png)
    > ![image](https://hackmd.io/_uploads/H1MfG8dWzl.png)
    > ![image](https://hackmd.io/_uploads/ByjSzLuZMg.png)
    > ![image](https://hackmd.io/_uploads/ryq8GUd-Gl.png)
    > Transacción vlalida de ingreso y reflejada en historial de ingresos egresos de apertura de caja.


*   **CA-FN12.CP2: Validación de valores límite en ingresos/egresos**
    > ![image](https://hackmd.io/_uploads/SyvoG8dZMx.png)
    > ![image](https://hackmd.io/_uploads/rko1mLOZGx.png)
    > ![image](https://hackmd.io/_uploads/S1BxQIOWMe.png)
    > AVL 0: No se acepta el ingreso de tal cantidad e incluye un advertencia de solo valores positivos.

    > ![image](https://hackmd.io/_uploads/SyvoG8dZMx.png)
    > ![image](https://hackmd.io/_uploads/rJHM7UdZMl.png)
    > AVL -50: No se acepta el ingreso de tal cantidad e incluye un advertencia de solo valores positivos.

*   **CA-FN13.CP1:Validación de valores límite en ingresos/egresos**
    > ![image](https://hackmd.io/_uploads/H1GYv8dbMg.png)
    > ![image](https://hackmd.io/_uploads/BkiKD8dZGe.png)
    > ![image](https://hackmd.io/_uploads/BJI9v8uZzg.png)
    > ![image](https://hackmd.io/_uploads/BkkiP8_Wfx.png)


*   **CA-FN14.CP1: Reporte consolidado de la jornada por medio de pago**
    > ![image](https://hackmd.io/_uploads/ByIq4LdZfe.png)
    > Montos actualizados siempre categorizado por medio de pago.


#### 3.1.3. Gestión de Ventas (VE)

Este bloque cubre la ejecución de pruebas sobre la consulta histórica de comprobantes, la consistencia financiera de saldos deudores y el flujo de estados de los pedidos de la óptica.

**Requisito(s) asociado(s):** RF-012, RF-013, RF-014  
**Rol de usuario:** Cajero / Administrador  

| ID CP | Nombre | Precondiciones | Datos de entrada | Resultado esperado | Resultado obtenido | Estado | ID Defecto | Ejecutado por | Fecha |
|:-----:|--------|----------------|-----------------|-------------------|-------------------|:------:|:----------:|:-------------:|:-----:|
| **VE-FN12.CP1** | Visualización histórica de descuento | Existe una venta con un descuento del 10% registrado en caja. | ID Orden: 1045 | El panel muestra correctamente reflejado el campo "Descuento" con el valor exacto deducido. | El panel de vista expandida cargó de forma correcta el historial; el campo "Descuento" reflejó explícitamente la deducción del 10% aplicada originalmente en caja. | ✅ Pasa | [N/A] | Fernando | 09/06/2026 |
| **VE-FN12.CP2** | Sincronización matemática de totales | Venta guardada con múltiples ítems y un descuento global del 10%. | Comprobante: V-099, Subtotal: S/ 200.00 | El sistema calcula en pantalla de forma exacta: Total = Subtotal - Descuento (S/ 180.00). | Se validó la consistencia matemática en el visor; el sistema restó el descuento guardado de manera exacta, mostrando un total neto de S/ 180.00 sin descuadres decimales. | ✅ Pasa | [N/A] | Fernando | 09/06/2026 |
| **VE-FN12.CP3** | Filtro por estado de pedido | Base de datos cargada con órdenes en estados combinados en el entorno QA. | Criterio de búsqueda: "Pendiente" | La lista se actualiza mostrando de forma exclusiva las órdenes que no han sido concluidas. | Al aplicar el filtro de estado, la grilla del historial se actualizó de manera reactiva, aislando y listando únicamente las ventas con pedidos en estado "Pendiente". | ✅ Pasa | [N/A] | Fernando | 09/06/2026 |
| **VE-FN13.CP1** | Transición de estado válida | El pedido existe previamente guardado en el estado inicial "Pendiente". | ID Orden: 1045, Acción: "Listo" | El estado cambia a "LISTO", guardando automáticamente la fecha, hora y el usuario logueado. | Al presionar el botón "Listo", el tag mutó instantáneamente al color de estado correspondiente y se verificó en la base de datos la correcta persistencia del timestamp y el usuario responsable. | ✅ Pasa | [N/A] | Fernando | 09/06/2026 |
| **VE-FN13.CP2** | Bloqueo de cambio ilegal en estado final | El pedido se encuentra guardado en su estado final de cierre "Entregado". | ID Orden: 1020, Acción: Forzar cambio | Los controles de cambio de estado se muestran completamente inactivos (propiedad disabled). | Al abrir la consulta detallada de la orden ya entregada, la interfaz bloqueó la interactividad y renderizó los botones de alteración de estado con la propiedad HTML `disabled`. | ✅ Pasa | [N/A] | Fernando | 09/06/2026 |
| **VE-FN14.CP1** | Registro de pago parcial (Abono) | Venta registrada con un Total = S/ 200.00 y Saldo = S/ 200.00. | Monto abono: S/ 50.00, Medio: "Yape" | El saldo pendiente se actualiza automáticamente a S/ 150.00 y el estado cambia a Parcial. | El sistema procesó la amortización de S/ 50.00 con éxito; el balance deudor remanente bajó a S/ 150.00, el estado cambió a "Parcial" y se registró la trazabilidad exigida por la regla RN-002. | ✅ Pasa | [N/A] | Fernando | 09/06/2026 |
| **VE-FN14.CP2** | Error por sobrepago de saldo | Venta registrada con un saldo deudor exacto remanente de S/ 100.00. | Monto abono: S/ 105.00 | El sistema bloquea el guardado e indica en pantalla: "El monto no puede superar el saldo". | El backend rechazó la petición de sobrepago, interrumpiendo la transacción, y la UI desplegó un mensaje emergente bloqueando el flujo con la advertencia configurada. | ✅ Pasa | [N/A] | Fernando | 09/06/2026 |
| **VE-FN14.CP3** | Pago exacto (Saldar cuenta) | Venta registrada con un saldo deudor remanente de S/ 150.00. | Monto abono: S/ 150.00, Medio: "Efectivo" | El saldo de la deuda se reduce a S/ 0.00 y el estado cambia automáticamente a "Cancelado". | El sistema procesó el pago por el monto idéntico a la deuda; el saldo pendiente se redujo a S/ 0.00 de inmediato y el indicador de estado de cobro se actualizó a "Cancelado". | ✅ Pasa | [N/A] | Fernando | 09/06/2026 |
##### Evidencias de Ejecución Fotográfica — Módulo VE

* **VE-FN12.CP1: Visualización histórica de descuento**
  ![image](https://hackmd.io/_uploads/HJEaSy_Zfg.png)

* **VE-FN12.CP2: Sincronización matemática de totales**
  ![image](https://hackmd.io/_uploads/BJEH81O-Mg.png)

* **VE-FN12.CP3: Filtro por estado de pedido**
  ![image](https://hackmd.io/_uploads/rJ_FDk_bMg.png)

* **VE-FN13.CP1: Transición de estado válida**
  ![image](https://hackmd.io/_uploads/r1JpDJOWzg.png)
  ![image](https://hackmd.io/_uploads/BkJ1d1_Wfe.png)

* **VE-FN13.CP2: Bloqueo de cambio ilegal en estado final**
  ![image](https://hackmd.io/_uploads/SJGS_1OWfe.png)
  

* **VE-FN14.CP1: Registro de pago parcial (Abono)**
  ![image](https://hackmd.io/_uploads/ryj9OJ_bfe.png)
  
  ![image](https://hackmd.io/_uploads/SJmhOyObfe.png)


* **VE-FN14.CP2: Error por sobrepago de saldo**
  ![image](https://hackmd.io/_uploads/r181F1_-zl.png)


* **VE-FN14.CP3: Pago exacto (Saldar cuenta)**
  ![image](https://hackmd.io/_uploads/SJJGF1d-fl.png)
  
  ![image](https://hackmd.io/_uploads/Sk0fKy_Wzg.png)


---

#### 3.1.4. Gestión de Logística, Inventario y Proveedores (LO)
Este bloque cubre la ejecución física de pruebas sobre el catálogo de alta y edición de productos, el comportamiento dinámico de las características de monturas, las transacciones del modal de ajuste de stock y la reactividad del motor de búsqueda y filtros avanzados.

**Requisito(s) asociado(s):** RF-015, RF-016, RF-017  
**Rol de usuario:** Operador de Logística / Administrador  

| ID CP | Nombre | Precondiciones | Datos de entrada | Resultado esperado | Resultado obtenido | Estado | ID Defecto | Ejecutado por | Fecha |
|:-----:|--------|----------------|-----------------|-------------------|-------------------|:------:|:----------:|:-------------:|:-----:|
| **LO-FN15.CP1** | Adaptación y registro válido de producto tipo Montura | Pantalla "Nuevo Producto" desplegada en la interfaz. | Categoría: "Monturas", Proveedor: "Proveedor Genérico", Marca: "Ray-Ban", Material: "TR", Género: "Unisex", Modelo-Talla: "54-20-80", Costo: 50.00, Precio Venta: 120.00, Stock Actual: 20, Stock Mínimo: 5 | El producto se registra con éxito en la base de datos PostgreSQL, se cierra el formulario y se visualiza en el inventario general. | El sistema procesó el guardado correctamente; el formulario se cerró de forma automática y la nueva montura apareció listada al instante en el inventario general. | ✅ Pasa | [N/A] | Fernando | 09/06/2026 |
| **LO-FN15.CP2** | Registro válido de producto con precio menor al costo por estrategia de oferta/liquidación | Formulario "Nuevo Producto" abierto. | Costo: 100.00, Precio: 85.00 | El sistema procesa el guardado exitosamente, permitiendo el margen negativo. | El sistema permitió guardar el producto correctamente y lo listó en la grilla de inventario. | ✅ Pasa | [N/A] | Fernando | 09/06/2026 |
| **LO-FN15.CP3** | Rechazo de guardado por omisión de campos obligatorios vacíos | Formulario de alta o edición desplegado en la interfaz. | Categoría: "Monturas", Marca: "", Modelo - Talla: "", Costo: 40.00, Precio Venta: 90.00 | El formulario no se procesa, la pantalla se congela y los campos requeridos se resaltan de forma visual en color de alerta. | El guardado fue interrumpido de forma segura; la aplicación permaneció en la pantalla de alta y resaltó los inputs de Marca y Modelo-Talla con alertas visuales rojas. | ✅ Pasa | N/A | Fernando | 09/06/2026 |
| **LO-FN15.CP4** | Rechazo de guardado por costo o precio en cero | Formulario "Nuevo Producto" abierto. | Categoría: "Lunas", Costo: 0.00, Precio Venta: 90.00 | El sistema bloquea el guardado e indica que costo y precio deben ser mayores a cero. | El formulario rechazó el registro al ingresar costo en S/ 0.00, mostrando validación en pantalla sin persistir el producto. | ✅ Pasa | N/A | Fernando | 09/06/2026 |
| **LO-FN15.CP5** | Registro válido de producto tipo Luna | Pantalla "Nuevo Producto" desplegada en la interfaz. | Categoría: "Lunas", Proveedor: "Proveedor Genérico", Material: "CR39", Costo: 45.00, Precio Venta: 110.00, Stock Actual: 15, Stock Mínimo: 3 | El producto se registra con éxito, se cierra el formulario y se visualiza en el inventario general. | El sistema adaptó el formulario a la categoría Luna, guardó el registro correctamente y lo listó en el inventario sin errores. | ✅ Pasa | N/A | Fernando | 09/06/2026 |
| **LO-FN16.CP1** | Ajuste manual de stock ascendente por movimiento de Entrada | Producto "MON-001" con código "M16" cargado en el modal; Stock actual = 201. | Tipo de Movimiento: "Entrada", Cantidad: 1 | El modal proyecta temporalmente "Stock después del ajuste: 202" y, al confirmar, la grilla del inventario se actualiza asíncronamente a 202. | Se visualizó dinámicamente la proyección del stock final recalculado en 202 y, tras confirmar, la grilla principal actualizó su conteo de existencias sin necesidad de recargar la página. | ✅ Pasa | N/A | Fernando | 09/06/2026 |
| **LO-FN16.CP2** | Bloqueo de ajuste de stock por Salida mayor al inventario disponible | Modal de ajuste de stock abierto para el código "M16"; Stock actual = 201. | Tipo de Movimiento: "Salida", Cantidad: 202 | El sistema bloquea la confirmation o arroja un mensaje de error impidiendo existencias negativas (RN-LO-005). | El botón de confirmación en la interfaz flotante se inhabilitó dinámicamente y el backend rechazó la petición, impidiendo que las existencias bajaran de 0 conforme a la regla RN-LO-005. | ✅ Pasa | [N/A] | Fernando | 09/06/2026 |
| **LO-FN17.CP1** | Consulta reactiva mediante el filtro de búsqueda por código nativo | Panel principal de Inventario cargado con el registro activo del código "M16". | Texto de búsqueda: "M16" | La grilla del inventario se filtra en tiempo real aislando y mostrando exclusivamente la fila correspondiente al producto indexado. | La búsqueda reactiva funcionó de manera asíncrona al instante; la tabla aisló por completo las demás filas y desplegó únicamente el registro de la montura M16. | ✅ Pasa | [N/A] | Fernando | 09/06/2026 |
| **LO-FN17.CP2** | Filtrado avanzado multi-parámetro cruzado de existencias | Catálogo con múltiples monturas y marcas registradas en el entorno unificado. | Categoría: "Monturas", Material: "TR", Precio Mínimo: 0.00, Precio Máximo: 150.00 | La tabla se actualiza aplicando los criterios de forma lógica (AND), ocultando los productos que no cumplan con el precio o el material. | El catálogo filtró con éxito combinando los parámetros cruzados en lógica AND, ocultando los accesorios y lunas, y listando solo monturas de material TR dentro del rango de precio configurado. | ✅ Pasa | [N/A] | Fernando | 09/06/2026 |

##### Evidencias de Ejecución Fotográfica — Módulo LO

* **LO-FN15.CP1: Adaptación y registro válido de producto tipo Montura**
    ![image](https://hackmd.io/_uploads/BkL-hRvWMe.png)

  ![image](https://hackmd.io/_uploads/Syv-O0vWzg.png)

* **LO-FN15.CP2: Restricción de registro con Precio de Venta menor al Costo**
  ![image](https://hackmd.io/_uploads/HkWFxyOZMe.png)
  ![image](https://hackmd.io/_uploads/rJfqe1_-Ge.png)


* **LO-FN15.CP3: Rechazo de guardado por omisión de campos obligatorios vacíos**
  ![image](https://hackmd.io/_uploads/r1lyZydWMg.png)


* **LO-FN16.CP1: Ajuste manual de stock ascendente por movimiento de Entrada**
  ![image](https://hackmd.io/_uploads/ByRuWy_-Gl.png)
  ![image](https://hackmd.io/_uploads/Skg9-ydZze.png)

* **LO-FN16.CP2: Bloqueo de ajuste de stock por Salida mayor al inventario disponible**
  ![image](https://hackmd.io/_uploads/S1xLM1d-zl.png)


* **LO-FN17.CP1: Consulta reactiva mediante el filtro de búsqueda por código nativo**
  ![image](https://hackmd.io/_uploads/rkckmyd-Gx.png)


* **LO-FN17.CP2: Filtrado avanzado multi-parámetro cruzado de existencias**
  ![image](https://hackmd.io/_uploads/SJ3HmydbMe.png)

  
#### 3.1.5. Dashboard

Este bloque cubre la ejecución física de pruebas relacionadas con la visualización de pedidos pendientes, movimientos de caja y control de acceso a información financiera según el rol del usuario.

**Requisito(s) asociado(s):** RF-026, RF-027, RF-028  
**Rol de usuario:** Gerente / Cajero / Administrador

| ID CP | Nombre | Precondiciones | Datos de entrada | Resultado esperado | Resultado obtenido | Estado | ID Defecto | Ejecutado por | Fecha |
|:-----:|--------|----------------|-----------------|-------------------|-------------------|:------:|:----------:|:-------------:|:-----:|
| **DB-FN26.CP1** | Visualizar pedidos pendientes cuando existen pedidos | Existen pedidos en estado Pendiente, No Listo o Pendiente de Pago. | Pedido pendiente registrado. | El dashboard muestra los pedidos pendientes y permite acceder a su detalle. | El dashboard listó los pedidos pendientes registrados y permitió acceder al detalle de cada uno. | ✅ | N/A | Sergio | 09/06/2026 |
| **DB-FN26.CP2** | Visualizar dashboard sin pedidos pendientes | No existen pedidos pendientes en el sistema. | Ninguno. | El sistema muestra el mensaje "No hay ventas listas" o equivalente. | El dashboard mostró el mensaje indicando que no hay ventas listas. | ✅ | N/A | Sergio | 09/06/2026 |
| **DB-FN27.CP1** | Mostrar movimientos de caja abierta | Existe una caja abierta con movimientos registrados. | Apertura, ingreso y egreso registrados. | El dashboard muestra apertura, ingresos, egresos y saldo actual de la caja. | Inconsistencia en el refresco y cálculo de movimientos de caja abierta. | ❌ | ID-008 | Sergio | 10/06/2026 |
| **DB-FN27.CP2** | Visualización de caja sin movimientos | Existe una caja abierta sin ingresos ni egresos registrados. | Monto inicial S/0.00. | El sistema muestra saldo S/0.00 y no presenta movimientos adicionales. | El saldo y movimientos de caja no se reflejaron según lo esperado. | ❌ | ID-009 | Sergio | 10/06/2026 |
| **DB-FN28.CP1** | Visualización de ganancias para Gerente | Usuario autenticado con rol GERENTE. | Credenciales de gerente. | Se visualiza la sección de ganancias dentro del Dashboard. | La sección de ganancias fue visible al autenticarse con rol Gerente. | ✅ | N/A | Sergio | 10/06/2026 |
| **DB-FN28.CP2** | Ocultar ganancias para Cajero | Usuario autenticado con rol CAJERO. | Credenciales de cajero. | La sección de ganancias no se muestra dentro del Dashboard. | La sección de ganancias no se mostró al autenticarse con rol Cajero. | ✅ | N/A | Sergio | 10/06/2026 |
| **DB-FN28.CP3** | Cambio de visualización al cambiar de rol | Existen usuarios registrados con roles Gerente y Cajero. | Credenciales de ambos usuarios. | La información mostrada en el Dashboard cambia según el rol autenticado. | La información del dashboard varió correctamente al alternar entre usuarios Gerente y Cajero. | ✅ | N/A | Sergio | 10/06/2026 |

##### Evidencias de Ejecución Fotográfica — Módulo DB

* **DB-FN26.CP1: Visualizar pedidos pendientes cuando existen pedidos**
![image](https://hackmd.io/_uploads/SkhakHuZzl.png)

* **DB-FN26.CP2: Visualizar dashboard sin pedidos pendientes**
![image](https://hackmd.io/_uploads/r1LGlSd-Gg.png)


* **DB-FN28.CP1: Visualización de ganancias para Gerente**
  ![image](https://hackmd.io/_uploads/Bk0OlBdZze.png)


* **DB-FN28.CP2: Ocultar ganancias para Cajero**
  ![image](https://hackmd.io/_uploads/HJuU-r_Zzx.png)


* **DB-FN28.CP3: Cambio de visualización al cambiar de rol**
  ![image](https://hackmd.io/_uploads/BkkOZB_bfg.png)



---

#### 3.1.6. Generación de Reportes y Estadísticas (SU)
Este bloque cubre la ejecución de las gráficas, filtros cronológicos y la validación de la regla comercial de restricción financiera.

**Requisito(s) asociado(s):** RF-018, RF-019, RF-020, RF-021, RN-RE-001
**Rol de usuario:** Gerente

| ID CP | Nombre | Precondiciones | Datos de entrada | Resultado esperado | Resultado obtenido | Estado | ID Defecto | Ejecutado por | Fecha |
| ------ | ------ | ------ | ------ | ------ | ------ | ------ | ------ | ------ | ------ |
| **SU-FN18.CP1** | Generación de reporte con datos válidos | Rol Gerente autenticado, ventas registradas en el mes | Rango de fechas: (ej. 01/05 al 31/05) | Reporte muestra ingresos totales, número de transacciones y ticket promedio | Gráficas generadas con datos correctos. | ✅ | N/A | Luis | 10/06/2026 |
| **SU-FN18.CP2** | Generación de reporte en periodo sin ventas | Rol Gerente autenticado | Rango de fechas donde no hay operaciones registradas | Mensaje indicando ausencia de datos, tablas y gráficas en 0 | Reporte renderizado en cero sin crashear. | ✅ | N/A | Luis | 10/06/2026 |
| **SU-FN18.CP3** | Filtro de reporte con fechas invertidas | Rol Gerente autenticado | Fecha Incio: 31/05/2026, Fecha Fin: 01/05/2026 | El sistema lanza error indicando "La fecha final no puede ser anterior..." | Se validó cronología y bloqueó búsqueda. | ✅ | N/A | Luis | 10/06/2026 |
| **SU-FN19.CP1** | Cálculo límite de ganancias netas | Ventas registradas de productos con Costo > 0 | Sin entrada manual (Generación automática) | El sistema calcula correctamente: Ingresos totales - Costos = Ganancia | Matemática de ganancia exacta validada. | ✅ | N/A | Luis | 10/06/2026 |
| **SU-FN20.CP1** | Filtro de productos de mayor rotación | Productos con stock descontado por ventas recientes | N/A (Ordenar por "Mayor rotación") | Lista jerarquizada correctamente mostrando categorías y productos más demandados | **La funcionalidad no se encuentra implementada. No existe el filtro ni la lista de mayor rotación en la interfaz.** | ❌ | **DEF-SU-01** | Luis | 10/06/2026 |
| **SU-FN20.CP2** | Estadísticas sin datos para Ticket Promedio | Rol Gerente, no hubo ventas en el día filtrado | Filtro por el día actual (sin operaciones) | El Ticket Promedio se muestra como S/. 0.00 y no lanza error de división por cero | **La funcionalidad del indicador de Ticket Promedio no ha sido desarrollada ni se muestra en la aplicación.** | ❌ | **DEF-SU-02** | Luis | 10/06/2026 |
| **SU-FN21.CP1** | Gráficas de distribución por caja y vendedor | Rol Gerente, al menos 2 cajas con movimientos | Día actual | Gráficos reflejan correctamente la suma de dinero procesado en la Caja A vs Caja B | Gráfico circular renderizado con montos. | ✅ | N/A | Luis | 10/06/2026 |
| **SU-RN01.CP1** | Restricción de acceso a reportes (Cajero) | Usuario con rol "Cajero" autenticado | Clic en el módulo de "Reportes y Estadísticas" | El sistema bloquea el acceso, oculta el módulo o muestra "Privilegios insuficientes" | El cajero no pudo acceder al módulo (Restringido). | ✅ | N/A | Luis | 10/06/2026 |


###### Evidencias de Ejecución Fotográfica — Módulo SU
*   **SU-FN18.CP1:** Captura de pantalla del reporte generado con éxito, mostrando los gráficos de ingresos totales, transacciones y ticket promedio [1].
![image](https://hackmd.io/_uploads/SJo481d-Mg.png)
![image](https://hackmd.io/_uploads/rJaXtJubfg.png)


*   **SU-FN18.CP2:** Captura del reporte renderizado en cero y el mensaje indicando la ausencia de datos en el periodo seleccionado [2].
![image](https://hackmd.io/_uploads/r1JPMEOWzg.png)

*   **SU-FN18.CP3:** Captura de la alerta de error bloqueando el filtro al ingresar una fecha final menor a la de inicio (AVL) [2].
![image](https://hackmd.io/_uploads/Skoi44d-fl.png)

*   **SU-FN19.CP1:** Captura del dashboard reflejando el cálculo matemático exacto de la ganancia neta (Ingresos - Costos) [3].
![image](https://hackmd.io/_uploads/rkZGdydWGe.png)

*   **SU-FN20.CP1:** Captura de la lista jerarquizada ordenando correctamente las categorías y productos de mayor a menor rotación [3].
![image](https://hackmd.io/_uploads/rk9awNdbMx.png)

*   **SU-FN20.CP2:** Captura del indicador de Ticket Promedio en S/. 0.00, evidenciando que el sistema maneja la ausencia de ventas sin lanzar error de división por cero [4].

![image](https://hackmd.io/_uploads/Sy0awEOWMl.png)


*   **SU-FN21.CP1:** Captura de los gráficos visuales comparativos mostrando el dinero procesado por cada caja y vendedor activo [4].![image](https://hackmd.io/_uploads/rkgPF1u-Gl.png)

*   **SU-RN01.CP1:** Captura del mensaje de "Acceso denegado: Privilegios insuficientes" o el bloqueo de interfaz al intentar ingresar al módulo con el rol de Cajero (Tabla de Decisión) [5].
![image](https://hackmd.io/_uploads/HJrauJdbMg.png)


---

#### 3.1.7. Control de Usuarios, Permisos y Seguridad (US)
Este bloque detalla la ejecución de las pruebas sobre la creación de cuentas, asignación de cajas, gestión de proveedores y la validación estricta de accesos mediante RBAC (Control de Acceso Basado en Roles).

**Requisito(s) asociado(s):** RF-022, RF-023, RF-024, RF-025, RN-001, RN-CA-001
**Rol de usuario:** Administrador / Gerente / Logística

| ID CP | Nombre | Precondiciones | Datos de entrada | Resultado esperado | Resultado obtenido | Estado | ID Defecto | Ejecutado por | Fecha |
| ------ | ------ | ------ | ------ | ------ | ------ | ------ | ------ | ------ | ------ |
| **US-FN23.CP1** | Creación exitosa de cuenta | Rol Administrador o Gerente | Nombres, DNI, Correo, Rol="Cajero" | Cuenta creada y asignada en lista | Cuenta creada y listada en BD. | ✅ | N/A | Luis | 09/06/2026 |
| **US-FN23.CP2** | DNI o Correo duplicado | Correo ya existe en la BD | Correo duplicado | El sistema bloquea la creación por duplicidad | Mensaje de error por duplicidad mostrado. | ✅ | N/A | Luis | 09/06/2026 |
| **US-FN23.CP3** | Desactivación de usuario | Usuario en estado Activo | Clic en cambiar estado a Inactivo | Estado cambia a Inactivo, el sistema deniega el login | **El botón de cambio de estado no funciona (no ejecuta ninguna acción al hacer clic), por lo que es imposible desactivar al usuario.** | ❌ | **DEF-US-01** | Luis | 09/06/2026 |
| **US-RN01.CP1** | Restricción por Rol (Optómetra) | Rol "Optómetra" autenticado | Navegar por menú lateral | Solo se muestran los módulos de Recetas y Clientes | Menú restringido correctamente según rol. | ✅ | N/A | Luis | 09/06/2026 |
| **US-RNCA.CP1** | Visibilidad de Cajas asignadas | "Cajero_A" logueado (Solo tiene Caja 01) | Acceso al módulo Punto de Venta | Solo puede visualizar y operar la "Caja 01" | Solo se muestra la caja asignada. | ✅ | N/A | Luis | 09/06/2026 |
| **US-FN24.CP1** | Asignación válida de Caja | Rol Gerente, Cajero libre | Nombre de caja, Estado, Cajero asignado | Caja configurada y queda vinculada al cajero | Caja vinculada exitosamente. | ✅ | N/A | Luis | 09/06/2026 |
| **US-FN22.CP1** | Act. datos de empresa (RUC Inválido) | Rol Gerente autenticado | RUC con 10 dígitos (Límite inferior) | Error: "El RUC debe tener exactamente 11 dígitos" | Validación AVL de RUC mostrada en pantalla. | ✅ | N/A | Luis | 09/06/2026 |
| **US-FN25.CP1** | Registro de Proveedor nuevo | Rol Logística o Gerente | RUC y Razón Social válidos | Proveedor se registra con éxito | Proveedor guardado correctamente en la BD. | ✅ | N/A | Luis | 09/06/2026 |
| **US-FN25.CP2** | Proveedor sin campos obligatorios | Rol Logística autenticado | Nombre llenado, pero "RUC" vacío | Impide el guardado y resalta RUC en rojo | Campo RUC resaltado pidiendo obligatoriedad. | ❌ | DEF-US-02 | Luis | 09/06/2026 |


###### Evidencias de Ejecución Fotográfica — Módulo US
*   **US-FN23.CP1:** Captura de la cuenta de usuario creada con éxito, con su rol asignado y visible en la lista general de usuarios.
![image](https://hackmd.io/_uploads/rJ2pjkdWzx.png)


*   **US-FN23.CP2:** Captura del mensaje de alerta del sistema bloqueando la creación de una cuenta por detectar un correo o DNI duplicado.
![image](https://hackmd.io/_uploads/r11fh1dWMx.png)

*   **US-FN23.CP3:** Captura del usuario en estado "Inactivo" y la pantalla de login denegando el acceso al intentar ingresar con esas credenciales. 
*   **US-RN01.CP1:** Captura de la vista del menú lateral restringido, demostrando que el Optómetra solo puede ver los módulos de Recetas y Clientes.
![image](https://hackmd.io/_uploads/rJ7o3y_ZGe.png)

*   **US-RNCA.CP1:** Captura de la interfaz de Punto de Venta donde se evidencia que el Cajero_A solo puede visualizar y operar su caja asignada (Caja 01).
![image](https://hackmd.io/_uploads/Bye32yOZGx.png)

*   **US-FN24.CP1:** Captura del panel de configuración mostrando la caja registrada y vinculada exitosamente al cajero seleccionado.
![image](https://hackmd.io/_uploads/BkAxYVd-fl.png)

*   **US-FN22.CP1:** Captura del error de validación (AVL) en la información de la empresa, exigiendo exactamente 11 dígitos al intentar guardar un RUC inválido.
![image](https://hackmd.io/_uploads/HyZ2tEOZzg.png)


*   **US-FN25.CP1:** Captura de pantalla del nuevo proveedor registrado correctamente y disponible en la base de datos de logística.
![image](https://hackmd.io/_uploads/SyomYNubzl.png)

*   **US-FN25.CP2:** Captura del formulario de proveedor bloqueado con el campo obligatorio "RUC" resaltado en rojo por haberse dejado en blanco.

![image](https://hackmd.io/_uploads/B146K4_-Mg.png)


## 4. Cobertura

### 4.1. Cobertura Funcional (Volumen de Pruebas Manuales)

De acuerdo con lo estipulado en los objetivos de la guía, la cobertura funcional evalúa estrictamente el volumen y la cantidad de escenarios ejecutados sobre el total de casos diseñados para el sistema, independientemente de su estado de aprobación.

| Funcionalidad / Módulo | CPs Diseñados | CPs Ejecutados | % Ejecución (Cobertura) |
| :--- | :---: | :---: | :---: |
| **Gestión de Clientes (CL)** | 8 | 8 | 100.00% |
| **Gestión de Punto de Venta – Cajas (CA)** | 22 | 22 | 100.00% |
| **Gestión de Ventas (VE)** | 8 | 8 | 100.00% |
| **Gestión de Logística, Inventario y Proveedores (LO)** | 9 | 9 | 100.00% |
| **Dashboard (DB)** | 7 | 7 | 100.00% |
| **Generación de Reportes y Estadísticas (SU)** | 8 | 8 | 100.00% |
| **Control de Usuarios, Permisos y Seguridad (US)** | 9 | 9 | 100.00% |
| **TOTAL GLOBAL** | **71** | **71** | **100.00%** |

---

### 4.2. Funcionalidad del Sistema (Calidad del Software)

Esta métrica analiza el comportamiento real del sistema frente a los criterios de aceptación, determinando la tasa de éxito y la salud del software basándose en los casos que pasaron de forma conforme frente a los defectos detectados.

| Funcionalidad / Módulo | CPs Ejecutados | CPs que Pasan | CPs que Fallan | % Éxito Funcional |
| :--- | :---: | :---: | :---: | :---: |
| **Gestión de Clientes (CL)** | 8 | 8 | 0 | 100.00% |
| **Gestión de Punto de Venta – Cajas (CA)** | 22 | 22 | 0 | 100.00% |
| **Gestión de Ventas (VE)** | 8 | 8 | 0 | 100.00% |
| **Gestión de Logística, Inventario y Proveedores (LO)** | 9 | 9 | 0 | 100.00% |
| **Dashboard (DB)** | 7 | 5 | 2 | 71.43% |
| **Generación de Reportes y Estadísticas (SU)** | 8 | 6 | 2 | 75.00% |
| **Control de Usuarios, Permisos y Seguridad (US)** | 9 | 7 | 2 | 77.78% |
| **TOTAL** | **71** | **65** | **6** | **91.55%** |

---

### 4.3. Matriz de Trazabilidad

| ID Requisito | Descripción del Requisito | IDs de Casos de Prueba Asociados | Total CPs | Estado de Cobertura |
| --- | --- | --- | --- | --- |
| **RF-001** | Registrar y actualizar clientes manualmente con datos obligatorios. | CL-FN01.CP1, CL-FN01.CP2, CL-FN01.CP3, CL-FN01.CP4 | 4 | ✅ Cubierto |
| **RF-002** | Crear automáticamente un cliente al realizar una compra nueva. | CL-FN02.CP1, CL-FN02.CP2 | 2 | ✅ Cubierto |
| **RF-003** | Recuperar historial de compras (fecha, productos, estado, total, pagos). | CL-FN03.CP1 | 1 | ✅ Cubierto |
| **RF-004** | Registrar y recuperar historial de recetas asociadas a cada cliente. | CL-FN04.CP1 | 1 | ✅ Cubierto |
| **RF-005** | Apertura de caja registrando monto inicial, fecha y hora exacta. | CA-FN05.CP1, CA-FN05.CP2, CA-FN05.CP3 | 3 | ✅ Cubierto |
| **RF-006** | Recuperar productos del inventario por código y aplicar descuentos. | CA-FN06.CP1, CA-FN06.CP2, CA-FN06.CP3, CA-FN07.CP1, CA-FN07.CP2 | 5 | ✅ Cubierto |
| **RF-007** | Registrar ventas asociadas a la caja vinculando cliente y vendedor. | CA-FN08.CP1, CA-FN08.CP2, CA-FN08.CP3, CA-FN09.CP1, CA-FN10.CP1 | 5 | ✅ Cubierto |
| **RF-008** | Enviar información de venta confirmada a impresora térmica. | CA-FN11.CP1 | 1 | ✅ Cubierto |
| **RF-009** | Registrar ingresos y egresos no vinculados a ventas en caja. | CA-FN12.CP1, CA-FN12.CP2, CA-FN12.CP3, CA-FN12.CP4, CA-FN12.CP5 | 5 | ✅ Cubierto |
| **RF-010** | Calcular automáticamente cierre de caja mostrando conteo físico y diferencias. | CA-FN13.CP1, CA-FN13.CP2 | 2 | ✅ Cubierto |
| **RF-011** | Realizar cierre de caja almacenando ingresos/egresos por medio de pago. | CA-FN14.CP1 | 1 | ✅ Cubierto |
| **RF-012** | Consultar todas las ventas registradas mostrando un resumen detallado. | VE-FN12.CP1, VE-FN12.CP2, VE-FN12.CP3 | 3 | ✅ Cubierto |
| **RF-013** | Cambiar estado de un pedido (“Listo”, “Entregado”, “Pendiente”). | VE-FN13.CP1, VE-FN13.CP2 | 2 | ✅ Cubierto |
| **RF-014** | Registrar pagos completos o parciales actualizando saldo pendiente. | VE-FN14.CP1, VE-FN14.CP2, VE-FN14.CP3 | 3 | ✅ Cubierto |
| **RF-015** | Registrar nuevos productos en inventario con costo, precio y stock. | LO-FN15.CP1, LO-FN15.CP2, LO-FN15.CP3, LO-FN15.CP4, LO-FN15.CP5 | 5 | ✅ Cubierto |
| **RF-016** | Guardar y mostrar stock actual aplicando filtros para stock mínimo. | LO-FN16.CP1, LO-FN16.CP2 | 2 | ✅ Cubierto |
| **RF-017** | Formularios personalizados según categoría de producto (Monturas/Lunas). | LO-FN17.CP1, LO-FN17.CP2 | 2 | ✅ Cubierto |
| **RF-018** | Generar reportes de ventas filtrados por periodo y por vendedor. | SU-FN18.CP1, SU-FN18.CP2, SU-FN18.CP3 | 3 | ✅ Cubierto |
| **RF-019** | Mostrar métricas financieras: ingresos, costos, ganancias netas. | SU-FN19.CP1 | 1 | ✅ Cubierto |
| **RF-020** | Mostrar estadísticas de productos vendidos y rotación comercial. | SU-FN20.CP1, SU-FN20.CP2 | 2 | ✅ Cubierto |
| **RF-021** | Consultar reportes con gráficas de ventas por vendedor y caja. | SU-FN21.CP1 | 1 | ✅ Cubierto |
| **RF-022** | Registrar y actualizar información corporativa de la empresa (RUC, nombre). | US-FN22.CP1 | 1 | ✅ Cubierto |
| **RF-023** | Crear, editar, desactivar y eliminar cuentas de usuario con roles. | US-FN23.CP1, US-FN23.CP2 | 2 | ✅ Cubierto |
| **RF-024** | Configurar y administrar cajas registradoras (permisos y estados). | US-FN24.CP1 | 1 | ✅ Cubierto |
| **RF-025** | Crear y administrar proveedores dentro del módulo de seguridad. | US-FN25.CP1 | 1 | ✅ Cubierto |
| **RF-026** | Mostrar en dashboard pedidos pendientes con acceso rápido. | DB-FN26.CP1, DB-FN26.CP2 | 2 | ✅ Cubierto |
| **RF-027** | Mostrar en dashboard resumen de movimientos de caja abierta. | DB-FN27.CP1, DB-FN27.CP2 | 2 | ✅ Cubierto |
| **RF-028** | Controlar información visible en el dashboard según el rol de usuario. | DB-FN28.CP1, DB-FN28.CP2, DB-FN28.CP3 | 3 | ✅ Cubierto |

---
## 5. Conclusiones

* **Madurez y Estabilidad de los Módulos Core:** Los módulos esenciales para la operación diaria del negocio (**Gestión de Clientes, Punto de Venta y Gestión de Ventas**) demostraron una solidez sobresaliente, alcanzando un **100% de éxito** en sus ejecuciones. El backend desarrollado en Django y las validaciones del frontend responden con precisión ante datos mal formateados, límites de caracteres (DNI y celular) y flujos críticos como el control de excedentes de deudas y la persistencia de logs de trazabilidad (**RN-002**).
* **Densidad de Defectos en Módulos de Soporte:** Se identificó una concentración de fallas (6 defectos en total) en las funcionalidades periféricas del sistema. Los errores más críticos se detectaron en:
* **Dashboard (DB):** Inconsistencias en el refresco y cálculo de los movimientos de caja abierta.
* **Reportes (SU):** Ausencia de implementación en la interfaz para el filtro de mayor rotación de productos y el cálculo automatizado del Ticket Promedio.
* **Seguridad (US):** Inoperatividad en el botón de cambio de estado para la desactivación lógica de cuentas de usuario.
* **Garantía de Flexibilidad Comercial:** Las pruebas estresadas sobre la lógica de inventario (**LO-FN15.CP2**) demostraron de forma exitosa que la plataforma cuenta con la elasticidad necesaria para soportar márgenes de ganancia negativos (Precio de Venta menor al Costo), lo cual habilita al Centro Óptico Visión Ideal a ejecutar estrategias reales de remate o liquidación de accesorios sin bloqueos de código.
* **Cumplimiento de la Cobertura y Criterios de Salida:** Gracias a la última iteración de diseño, se logró una cobertura funcional del **100% sobre los 28 Requisitos Funcionales (RF)** estipulados en la ERS. Con una tasa de éxito global del **91.55%** (65 de 71 casos aprobados), el sistema cumple con los criterios de calidad mínimos para el congelamiento de características (*feature freeze*) en la rama de desarrollo, quedando condicionado el paso a producción a la mitigación inmediata de los 6 defectos registrados.

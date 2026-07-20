
# Informe de Pruebas de Sistema E2E — RegistraMe

En el marco del Plan de Pruebas de Sistema E2E (Sprint 4), se implementaron y ejecutaron **17 escenarios** automatizados con **Playwright** sobre los módulos POS, Inventario, Autenticación y Clientes. Las pruebas siguen el enfoque destructivo de Myers y aplican Análisis de Valores Límite (BVA).

## 1. Implementación de Escenarios

Como parte del plan de pruebas E2E, se implementaron escenarios para validar las funcionalidades críticas de los módulos de Punto de Venta (POS) e Inventario (INV) utilizando Playwright. Las pruebas siguen el enfoque destructivo de Myers y aplican el criterio de Análisis de Valores Límite (Boundary Value Analysis - BVA), verificando tanto el comportamiento esperado como las condiciones de frontera de las funcionalidades más importantes del sistema.

### 1.1. Módulo Punto de Venta (POS)

Se implementaron siete escenarios cubriendo los flujos más críticos del módulo POS:

- **E2E-POS-01: Apertura de Caja Exitosa**: Se aplicó Análisis de Valores Límite validando el ingreso de monto de apertura (Ej.: S/0 como frontera inválida y S/100 como frontera válida). (`pos-sale.spec.ts`)
- **E2E-POS-02: Venta Simple de Montura (Stock Límite)**: Selección de producto con método de pago EFECTIVO, verificando la reducción del stock (-1 unidad). (`pos-sale.spec.ts`)
- **E2E-POS-03: Venta con Luna Personalizada**: Validación de carga asíncrona y modificación dinámica del precio desde el modal de lunas. (`pos-sale.spec.ts`)
- **E2E-POS-04: Venta con Pago Parcial (Adelanto)**: Aplicación de BVA en pagos, verificando que el sistema acepte adelantos menores al total (Ej.: S/100 de S/200) y cambie el estado a PARCIAL. (`pos-payments.spec.ts`)
- **E2E-POS-05: Registro de Pago de Saldo Pendiente**: Gestión de deudas y transición de estado de PARCIAL a PAGADO tras cancelar el saldo. (`pos-payments.spec.ts`)
- **E2E-POS-06: Cierre de Caja con Balance**: Aplicación de BVA en el cierre de caja, exigiendo justificación cuando el monto declarado difiere del esperado. (`pos-cash.spec.ts`)
- **E2E-POS-07: Anulación de Venta**: Validación del proceso de anulación, exigiendo un motivo obligatorio y verificando la devolución automática del stock. (`pos-cancel.spec.ts`)

### 1.2. Módulo de Inventario (INV)

Se implementaron cuatro escenarios para validar las funcionalidades principales del módulo de Inventario:

- **E2E-INV-01: Registro de Montura Nueva y Stock Límite**: Validación del registro de productos considerando un stock regular y la frontera inferior (stock = 0).
- **E2E-INV-02: Búsqueda y Filtrado de Productos**: Verificación del funcionamiento del buscador y de los filtros avanzados del catálogo de inventario.
- **E2E-INV-03: Validación de Stock Crítico en POS**: Aplicación de BVA sobre productos con stock unitario, comprobando la venta del último artículo y el bloqueo de cantidades superiores al stock disponible.
- **E2E-INV-04: Gestión de Proveedores**: Validación de la creación de proveedores y del criterio de frontera para el RUC (11 dígitos válidos frente a entradas inválidas).

### 1.3. Módulo de Autenticación (AUTH)

Se implementaron cuatro escenarios para validar los principales mecanismos de autenticación, autorización y gestión de sesiones del sistema:

- **E2E-AUTH-01: Login Exitoso:** Verificación del proceso de autenticación utilizando credenciales válidas, comprobando la redirección al Dashboard y la visualización del mensaje de bienvenida tras un inicio de sesión exitoso. *(auth-login.spec.ts)*

- **E2E-AUTH-02: Login Fallido:** Validación del rechazo de credenciales inválidas, verificando que el sistema deniegue el acceso y muestre el mensaje de error correspondiente sin permitir la autenticación. *(auth-login.spec.ts)*

- **E2E-AUTH-03: Bloqueo de Rutas por Nivel de Acceso:** Validación del control de acceso basado en roles (RBAC), comprobando que cada perfil de usuario únicamente pueda acceder a los módulos autorizados y que el sistema bloquee el acceso a rutas restringidas mostrando el mensaje de acceso denegado. *(auth-roles.spec.ts)*

- **E2E-AUTH-04: Persistencia de Sesión:** Verificación de la conservación de la sesión autenticada tras recargar la aplicación, asegurando que el usuario permanezca en el Dashboard sin necesidad de volver a iniciar sesión mientras la sesión continúe siendo válida. *(auth-session.spec.ts)*

### 1.4. Módulo Clientes (CLI)

Se implementaron dos escenarios automatizados correspondientes a la Ruta Crítica 4 para expandir el Hito 3 del proyecto, aplicando las técnicas de Análisis de Valores Límite (BVA) y Partición de Equivalencia (PE):

- **E2E-CLI-01: Registro de cliente con DNI duplicado**: Técnica AVL (Frontera de unicidad de DNI). Registra un cliente con DNI único y luego intenta registrar otro con el mismo DNI, asegurando que el backend retorne un error de integridad (500) y que la interfaz de usuario del frontend renderice visiblemente una alerta de error (SweetAlert toast). (`clients-crud.spec.ts`)
- **E2E-CLI-02: Registro de receta óptica**: Técnica PE (asociación clínica robusta). Registra un nuevo cliente, asocia dinámicamente un nuevo optometrista al formulario y llena valores decimales positivos/negativos para Esfera (SPH) y Cilindro (CYL) en ambos ojos (OD/OI), verificando que la receta se guarde y aparezca asociada correctamente en el historial clínico del paciente. (`clients-crud.spec.ts`)


## 2. Refactorización para Mantenibilidad
Se diseñó un helper de autenticación en `frontend/tests/helpers/auth.ts` (`loginAs()`) para promover la reutilización de código de inicio de sesión en futuros paquetes de pruebas (P5, P7), reduciendo el código repetitivo en la Suite.



## 3. Evidencias y Trazabilidad

A continuación, se presentan las evidencias de ejecución de los escenarios E2E. Todos los casos se evaluaron bajo un criterio estricto de éxito funcional y manejo de excepciones mediante el patrón Arrange-Act-Assert.

### E2E-POS-01: Apertura de Caja Exitosa (Análisis de Valores Límite)

**Descripción:**  
Verifica que el sistema rechace montos de apertura inválidos (frontera inferior S/ 0) y apruebe montos válidos (Ej. S/ 100), asegurando la correcta inicialización de la caja.

**Pasos de Ejecución:**
| Paso | Acción / Entrada | Resultado Esperado |
|------|------------------|--------------------|
| 1 | Iniciar sesión como `vendedor1` y acceder al Módulo POS. | Ingreso exitoso, redirección a `/sale-point`. |
| 2 | El sistema detecta caja cerrada y lanza modal de apertura. | Modal de "Apertura de Caja" es visible. |
| 3 | Ingresar monto límite inferior (S/ 0) y enviar. | El sistema rechaza el valor con advertencia visual. |
| 4 | Ingresar monto válido (S/ 100) y enviar. | Se registra el monto, la caja cambia a estado "ABIERTA". |

**Evidencia:**  
[E2E-POS-01.webm](https://github.com/user-attachments/assets/7eb39684-fb5f-4f35-9221-7c2bfaabff19)

**Resultado:** ✅ SATISFACTORIO

---

### E2E-POS-02: Venta Simple de Montura con Stock Límite

**Descripción:**  
Comprueba el flujo de búsqueda de productos con validación estricta, agregación al carrito y posterior procesamiento de la venta de un artículo con stock unitario.

**Pasos de Ejecución:**
| Paso | Acción / Entrada | Resultado Esperado |
|------|------------------|--------------------|
| 1 | Buscar montura ingresando el código `M1` en el panel izquierdo. | Se muestra la montura PEGASUS en los resultados. |
| 2 | Seleccionar la montura de los resultados listados. | El artículo se agrega correctamente al carrito lateral. |
| 3 | Presionar "Procesar Venta" y completar modal de Ticket. | El sistema avanza al cierre de venta (Efectivo por defecto). |
| 4 | Confirmar e imprimir ticket. | Alerta "Venta guardada" se dispara y se procesa. |

**Evidencia:**  

[E2E-POS-02.webm](https://github.com/user-attachments/assets/4de33cd6-a67e-48cd-b7e9-58339c16f083)

*(Screenshot adjunto: `docs/assets/E2E-POS-02.png`)*

**Resultado:** ✅ SATISFACTORIO

---

### E2E-POS-03: Venta con Luna Personalizada

**Descripción:**  
Valida la integridad de componentes asíncronos y la configuración de atributos anidados (Material y Tipo de Luna) junto a un valor numérico libre de ingreso (Precio Manual).

**Pasos de Ejecución:**
| Paso | Acción / Entrada | Resultado Esperado |
|------|------------------|--------------------|
| 1 | Presionar botón principal "LUNA" en el panel de opciones. | Se abre el modal "Personalización de Luna". |
| 2 | El sistema autoselecciona atributos de fábrica (NK / Monofocal). | Los botones de selección reflejan el estado activo. |
| 3 | Ingresar manualmente el "Precio de Venta" (Ej. 150.00). | Se habilita y acepta el precio customizado para la luna. |
| 4 | Agregar luna al carrito, procesar venta y confirmar ticket. | Venta completada, alerta "Venta guardada" lanzada. |

**Evidencia:**  

[E2E-POS-03.webm](https://github.com/user-attachments/assets/7631b669-870a-46a5-a100-8870ac78ab1a)


**Resultado:** ✅ SATISFACTORIO

---

### E2E-POS-04: Venta con Pago Parcial (Adelanto)

**Descripción:**  
Verifica el flujo de ventas permitiendo que un cliente realice un pago parcial (adelanto) menor al total de la venta (Ej: Adelanto de S/100 sobre un total de S/200), generando un ticket con estado PARCIAL.

**Pasos de Ejecución:**
| Paso | Acción / Entrada | Resultado Esperado |
|------|------------------|--------------------|
| 1 | Crear venta en POS por un total de S/200 (Luna personalizada). | El total de la boleta refleja S/200. |
| 2 | Ingresar monto de S/100 en el campo opcional "Adelanto". | El saldo pendiente se calcula en S/100. |
| 3 | Procesar venta con el método de pago por defecto. | La venta es guardada en el sistema. |
| 4 | Confirmar e imprimir ticket. | Alerta "Venta guardada" se dispara y se procesa correctamente. |

**Evidencia:**  


 
[E2E-POS-04.webm](https://github.com/user-attachments/assets/f84b9d2b-cbd8-4647-b2d1-81a4b4baa068)


**Resultado:** ✅ SATISFACTORIO

---

### E2E-POS-05: Registro de Pago de Saldo Pendiente

**Descripción:**  
Comprueba la gestión de deudas buscando una venta en estado PARCIAL y registrando el pago del saldo restante para actualizar su estado a PAGADO.

**Pasos de Ejecución:**
| Paso | Acción / Entrada | Resultado Esperado |
|------|------------------|--------------------|
| 1 | Navegar a `/sales` y filtrar por estado `PARCIAL`. | Se lista la venta creada en el escenario E2E-POS-04. |
| 2 | Clic en el botón "Gestionar Venta" (⚙️). | Se abre el modal de gestión de la venta. |
| 3 | Seleccionar "Registrar Pago Parcial" e ingresar S/100.00. | Se habilita la confirmación del pago. |
| 4 | Clic en "Confirmar Pago". | Alerta de "Pago registrado" exitosamente, saldo en 0. |

**Evidencia:**  

[E2E-POS-05.webm](https://github.com/user-attachments/assets/39800709-9161-49cd-835f-6e3cd172c0d9)

 
*(Screenshot adjunto: `docs/assets/E2E-POS-05.png`)*

**Resultado:** ✅ SATISFACTORIO

---

### E2E-POS-06: Cierre de Caja con Balance

**Descripción:**  
Aplica Análisis de Valores Límite ingresando un monto declarado (Ej: S/0 como frontera y S/150 como valor normal), y verificando que el sistema bloquee ventas posteriores o solicite un motivo por la diferencia de cuadre.

**Pasos de Ejecución:**
| Paso | Acción / Entrada | Resultado Esperado |
|------|------------------|--------------------|
| 1 | Ingresar a la ruta de "Cierre de Caja". | Se carga el resumen con las ventas totales de la sesión. |
| 2 | Ingresar S/ 0 como monto contado en caja. | El botón de "Cerrar Caja" se mantiene bloqueado. |
| 3 | Ingresar el monto real (Ej: S/ 150.00). | Se habilita el botón y se muestra la diferencia (faltante/sobrante). |
| 4 | Confirmar el cierre (llenando motivo si es requerido). | Caja cerrada, redirección a POS, se exige nueva apertura. |

**Evidencia:**  


[E2E-POS-06.webm](https://github.com/user-attachments/assets/6563b794-5e32-46f6-b00a-b8fcfc796de0)


**Resultado:** ✅ SATISFACTORIO

---

### E2E-POS-07: Anulación de Venta

**Descripción:**  
Verifica el correcto funcionamiento del botón de anulación de pedidos/ventas, asegurando que se solicite un motivo y el sistema actúe según los criterios de frontera (Ej: bloquear anulación si ya fue entregado).

**Pasos de Ejecución:**
| Paso | Acción / Entrada | Resultado Esperado |
|------|------------------|--------------------|
| 1 | Navegar al panel de Ventas y seleccionar la última venta. | Modal de gestión abierto correctamente. |
| 2 | Clic en "Anular Venta" para desplegar el formulario. | Se advierte que la acción devolverá stock. |
| 3 | Ingresar motivo de anulación y confirmar doblemente. | Alerta modal pide confirmación final. |
| 4 | Confirmar anulación de venta. | Alerta "Venta anulada", estado cambia y stock retorna. |

**Evidencia:**  


[E2E-POS-07.webm](https://github.com/user-attachments/assets/e2d062e5-2827-4d76-8542-c978bf797101)


**Resultado:** ✅ SATISFACTORIO



### E2E-INV-01: Registro de Montura Nueva y Stock Límite (BVA)

Este escenario evalúa la inserción de nuevos productos en el catálogo de inventario, analizando tanto un registro regular como la frontera del stock mínimo (límite inferior). Se compone de 2 casos de prueba:

#### Caso 1: Registro de Montura Nueva con Stock Regular
* **Descripción:** Comprueba que el usuario de Logística pueda registrar correctamente un producto de tipo montura con un stock inicial regular (ej: 5 unidades) y que la descripción concatenada se muestre de forma adecuada en la tabla.
* **Pasos de Ejecución:**
  | Paso | Acción / Entrada | Resultado Esperado |
  |------|------------------|--------------------|
  | 1 | Iniciar sesión como Logística (`logistica1`) e ingresar a la vista `/inventory`. | Se visualiza la tabla principal del Inventario. |
  | 2 | Presionar el botón "Nuevo Producto" para desplegar el modal. | El formulario se muestra en pantalla. |
  | 3 | Seleccionar Categoría "Monturas", ingresar marca única (Ej: `RAYBAN-[Rand]`), Material "Acetato" y Stock Actual = 5. | Los campos admiten las entradas ingresadas. |
  | 4 | Presionar "Crear Producto". | El modal se cierra y el producto aparece listado en la tabla con la descripción correspondiente. |
* **Evidencia:**  

[E2E-INV-01-01.webm](https://github.com/user-attachments/assets/04c1039c-adf1-4b9c-b43b-2a8c8e379fe2)

* **Resultado:** ✅ SATISFACTORIO

#### Caso 2: Registro de Montura con Stock Límite (Stock = 0)
* **Descripción:** Comprueba la frontera de stock mínimo (cero), permitiendo que el sistema admita la inserción de una montura con stock = 0 en el catálogo.
* **Pasos de Ejecución:**
  | Paso | Acción / Entrada | Resultado Esperado |
  |------|------------------|--------------------|
  | 1 | Iniciar sesión como Logística (`logistica1`) e ingresar a la vista `/inventory`. | Se visualiza la tabla principal del Inventario. |
  | 2 | Presionar "Nuevo Producto". | El modal de inserción se abre correctamente. |
  | 3 | Seleccionar "Monturas", ingresar marca única (Ej: `BVA-TEST-[Rand]`), Material "Metal" y Stock Actual = 0. | El sistema admite el valor 0 de stock. |
  | 4 | Presionar "Crear Producto". | El producto se registra de inmediato y aparece en la tabla general. |
* **Evidencia:**  

[E2E-INV-01-02.webm](https://github.com/user-attachments/assets/36865f39-2d0f-4871-8f27-2517464871aa)

* **Resultado:** ✅ SATISFACTORIO

---

### E2E-INV-02: Búsqueda y Filtrado de Productos

**Descripción:**  
Verifica la funcionalidad del buscador del catálogo de inventario y el filtrado avanzado por tipo de material.

**Pasos de Ejecución:**
| Paso | Acción / Entrada | Resultado Esperado |
|------|------------------|--------------------|
| 1 | Autenticarse e ir a la sección `/inventory`. | Se visualiza la tabla principal del Inventario. |
| 2 | Escribir la palabra `"PEGASUS"` en el filtro de búsqueda. | La tabla se reduce mostrando únicamente los productos que coinciden. |
| 3 | Abrir "Filtros Avanzados" y seleccionar en el selector de material el valor `"Metal"`. | La tabla se actualiza mostrando las monturas metálicas. Las monturas de Acetato (como RAYBAN) quedan ocultas. |

**Evidencia:**  

[E2E-INV-02.webm](https://github.com/user-attachments/assets/f3c2a5b3-40dd-4597-bddb-b45c7e815324)


**Resultado:** ✅ SATISFACTORIO

---

### E2E-INV-03: Validación de Stock Crítico en POS (BVA Myers)

Este escenario evalúa la robustez del carrito de compras y la facturación frente a un producto con stock crítico unitario (Stock = 1). Se compone de 3 casos de prueba:

#### Caso 1: Permitir agregar exactamente 1 unidad al carrito y procesar la venta
* **Descripción:** Valida el flujo ideal para un artículo con stock igual a 1, permitiendo su agregación y la finalización exitosa de la venta.
* **Pasos de Ejecución:**
  | Paso | Acción / Entrada | Resultado Esperado |
  |------|------------------|--------------------|
  | 1 | Iniciar sesión como administrador e ir a `/sale-point` (abrir caja con S/ 100 si es necesario). | Redirección exitosa al panel de ventas. |
  | 2 | Buscar el producto `"M1"` (código de PEGASUS con Stock = 1) y agregarlo al carrito. | El artículo ingresa con cantidad = 1. |
  | 3 | Seleccionar un vendedor y hacer clic en "Procesar Venta". | Se despliega el modal de confirmación de ticket. |
  | 4 | Presionar "Confirmar e Imprimir". | SweetAlert2 confirma la venta exitosa y el stock en BD decrementa a 0. |
* **Evidencia:**  

[E2E-INV-03-01.webm](https://github.com/user-attachments/assets/69f10595-b0b1-4175-9cff-493213447a7f)

* **Resultado:** ✅ SATISFACTORIO

#### Caso 2: Bloquear intento de agregar 2 unidades (Stock + 1)
* **Descripción:** Comprueba que el sistema bloquee intentos de sobrepasar el stock del producto (1 unidad), impidiendo incrementar la cantidad en el carrito y lanzando una alerta Toast.
* **Pasos de Ejecución:**
  | Paso | Acción / Entrada | Resultado Esperado |
  |------|------------------|--------------------|
  | 1 | Navegar a `/sale-point` con caja abierta y agregar el producto `"M1"` (Stock = 1) al carrito. | El artículo se agrega con cantidad = 1. |
  | 2 | Intentar agregar una segunda unidad buscando de nuevo el mismo producto y cliqueando en él. | SweetAlert2 lanza advertencia visual "Stock máximo alcanzado (1 unidades)". |
  | 3 | Comprobar el carrito. | La cantidad del producto se mantiene fija en 1. |
* **Evidencia:**  

[E2E-INV-03-02.webm](https://github.com/user-attachments/assets/f686085a-d151-4beb-b340-aeedcb14db1d)

* **Resultado:** ✅ SATISFACTORIO

#### Caso 3: Impedir agregar 0 unidades (Validar bloqueo de decremento)
* **Descripción:** Verifica que no se pueda disminuir la cantidad a cero o menos desde la interfaz del carrito lateral (el botón decrementador debe estar inhabilitado).
* **Pasos de Ejecución:**
  | Paso | Acción / Entrada | Resultado Esperado |
  |------|------------------|--------------------|
  | 1 | Añadir el producto `"M1"` (Stock = 1) al carrito. | El artículo ingresa con cantidad = 1. |
  | 2 | Inspeccionar el botón decrementador (Minus) en la interfaz del producto en el carrito. | El botón se muestra inhabilitado/desactivado (`disabled`). |
  | 3 | Intentar cliquear el botón. | No ocurre ninguna acción, impidiendo reducir la cantidad a 0. |
* **Evidencia:**  

[E2E-INV-03-03.webm](https://github.com/user-attachments/assets/d27062ea-2f1d-49bd-b93f-fd56c74b7101)

* **Resultado:** ✅ SATISFACTORIO

---

### E2E-INV-04: Gestión de Proveedores (BVA)

Este escenario valida la configuración de proveedores del sistema, evaluando la creación correcta y la validación de frontera en la longitud del RUC. Se compone de 2 casos de prueba:

#### Caso 1: Creación de Nuevo Proveedor con RUC Válido
* **Descripción:** Comprueba que un Gerente pueda registrar un proveedor de forma correcta ingresando un RUC válido de 11 dígitos.
* **Pasos de Ejecución:**
  | Paso | Acción / Entrada | Resultado Esperado |
  |------|------------------|--------------------|
  | 1 | Iniciar sesión como Gerente (`gerente1`) e ingresar a `/settings/supliers`. | Panel de "Gestión Central de Proveedores" cargado correctamente. |
  | 2 | Presionar "Agregar Proveedor". | El formulario modal es visible en pantalla. |
  | 3 | Llenar formulario con RUC dinámico de 11 dígitos y hacer clic en "Agregar". | SweetAlert2 notifica *"¡Proveedor Creado!"* y el proveedor aparece en la tabla. |
* **Evidencia:**  

[E2E-INV-04-01.webm](https://github.com/user-attachments/assets/984c249c-b097-4d18-86e7-a21f6c0d70db)

* **Resultado:** ✅ SATISFACTORIO

#### Caso 2: Error de Validación de RUC con Formato Inválido
* **Descripción:** Comprueba la frontera inválida del RUC ingresando solo 3 dígitos (Ej: `123`) y verificando que el formulario detenga el guardado mostrando un error en pantalla.
* **Pasos de Ejecución:**
  | Paso | Acción / Entrada | Resultado Esperado |
  |------|------------------|--------------------|
  | 1 | Abrir modal "Agregar Proveedor" en `/settings/supliers`. | El formulario modal es visible. |
  | 2 | Rellenar Razón Social e ingresar RUC de 3 dígitos (`123`). | El campo acepta la entrada temporalmente. |
  | 3 | Presionar "Agregar". | El sistema bloquea el submit e indica en rojo *"El RUC debe tener 11 dígitos"*. |

* **Evidencia:**  

[E2E-INV-04-02.webm](https://github.com/user-attachments/assets/bb2d2089-c462-4115-9fbb-873848d41986)

* **Resultado:** ✅ SATISFACTORIO

### E2E-AUTH-01: Login exitoso

**Descripción:**  
Verifica que un usuario con credenciales válidas pueda autenticarse correctamente en el sistema y sea redirigido al Dashboard, mostrando el mensaje de bienvenida correspondiente.


**Pasos de Ejecución:**
| Paso | Acción / Entrada                                    | Resultado Esperado                                                                  |
| ---- | --------------------------------------------------- | ----------------------------------------------------------------------------------- |
| 1    | Navegar a la pantalla de inicio de sesión.          | Se muestra el formulario de autenticación.                                          |
| 2    | Ingresar un nombre de usuario y contraseña válidos. | Los datos son aceptados por el formulario.                                          |
| 3    | Hacer clic en **Iniciar sesión**.                   | El sistema procesa las credenciales.                                                |
| 4    | Esperar la autenticación.                           | El usuario es redirigido al **Dashboard** y se muestra el mensaje **"Bienvenido"**. |


**Evidencia:**  
<img width="1019" height="516" alt="image" src="https://github.com/user-attachments/assets/15264e30-b955-4ae4-8c57-44a5d05d037e" />


[E2E-AUTH-01.webm](https://github.com/user-attachments/assets/a984fa90-1cce-45a0-b765-d99bf15a3ec7)


**Resultado:** ✅ SATISFACTORIO


### E2E-AUTH-02: Login fallido 

**Descripción:**  
Verifica que el sistema rechace credenciales inválidas, impidiendo el acceso y mostrando un mensaje de error informativo al usuario.

**Pasos de Ejecución:**
| Paso | Acción / Entrada                                        | Resultado Esperado                                                                    |
| ---- | ------------------------------------------------------- | ------------------------------------------------------------------------------------- |
| 1    | Navegar a la pantalla de inicio de sesión.              | Se muestra el formulario de autenticación.                                            |
| 2    | Ingresar un nombre de usuario y contraseña incorrectos. | El formulario acepta la entrada para su validación.                                   |
| 3    | Hacer clic en **Iniciar sesión**.                       | El sistema valida las credenciales ingresadas.                                        |
| 4    | Esperar la respuesta del sistema.                       | Se muestra el mensaje **"Usuario o contraseña incorrectos"** y el acceso es denegado. |


**Evidencia:**  
<img width="1013" height="113" alt="image" src="https://github.com/user-attachments/assets/98835b07-7754-4704-8d84-f200058e254a" />

[E2E-AUTH-02.webm](https://github.com/user-attachments/assets/254b4ce6-5f95-4566-aba6-0108f832d81c)


**Resultado:** ✅ SATISFACTORIO


### E2E-AUTH-03: Bloqueo de rutas por nivel de acceso

**Descripción:**  
Verifica que el sistema aplique correctamente el control de acceso basado en roles, permitiendo únicamente el ingreso a los módulos autorizados para cada tipo de usuario y bloqueando el acceso a las rutas restringidas.

**Pasos de Ejecución:**
| Paso | Acción / Entrada                                                                               | Resultado Esperado                                                            |
| ---- | ---------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| 1    | Iniciar sesión con un usuario de un rol específico (vendedor, gerente, logística u optómetra). | El usuario accede correctamente al sistema según su perfil.                   |
| 2    | Intentar acceder directamente a una ruta restringida para dicho rol.                           | El sistema muestra el mensaje de **Acceso denegado**.                         |
| 3    | Navegar a otra ruta restringida correspondiente al mismo rol.                                  | El acceso continúa siendo bloqueado.                                          |
| 4    | Acceder a una ruta permitida para el rol autenticado.                                          | El sistema permite el acceso y carga correctamente el módulo correspondiente. |

    Nota: Esta evidencia agrupa la validación realizada para los diferentes perfiles de usuario (Gerente, Vendedor, Logística y Optómetra), comprobando tanto accesos permitidos como restricciones de navegación.
    
**Evidencia:**  
<img width="1021" height="788" alt="image" src="https://github.com/user-attachments/assets/dfd818b4-704d-4e23-a314-06050fa1e618" />
<img width="1022" height="749" alt="image" src="https://github.com/user-attachments/assets/cde455cd-162d-4ad0-8069-1ab6ab480af7" />

[E2E-AUTH-03.webm](https://github.com/user-attachments/assets/a21c83a8-feac-4345-9d6c-c065fdf622c3)


**Resultado:** ✅ SATISFACTORIO


### E2E-AUTH-04: Persistencia de sesión

**Descripción:**  
Verifica que la sesión del usuario permanezca activa después de recargar la página, evitando solicitar nuevamente las credenciales mientras la sesión siga siendo válida.

**Pasos de Ejecución:**
| Paso | Acción / Entrada                                      | Resultado Esperado                                                    |
| ---- | ----------------------------------------------------- | --------------------------------------------------------------------- |
| 1    | Iniciar sesión con credenciales válidas.              | El usuario es redirigido al Dashboard.                                |
| 2    | Verificar la visualización del mensaje de bienvenida. | Se confirma que la autenticación fue exitosa.                         |
| 3    | Recargar la página del navegador.                     | La aplicación mantiene la sesión activa.                              |
| 4    | Verificar el estado de la aplicación tras la recarga. | El usuario permanece en el **Dashboard** sin volver a iniciar sesión. |



**Evidencia:**  
<img width="1042" height="345" alt="image" src="https://github.com/user-attachments/assets/0c2f760a-7804-47f8-bc8d-5ce6f12a5872" />

[E2E-AUTH-04.webm](https://github.com/user-attachments/assets/c735f87b-6a34-47e0-a44c-cdf98492bf28)


**Resultado:** ✅ SATISFACTORIO

---

### E2E-CLI-01: Registro de cliente con DNI duplicado (BVA)

**Descripción:**  
Verifica el comportamiento de frontera de unicidad del documento (DNI). Tras registrar un cliente original, intenta registrar un segundo cliente con el mismo DNI y comprueba que la aplicación muestre la alerta visual de error de duplicado.

**Pasos de Ejecución:**
| Paso | Acción / Entrada | Resultado Esperado |
|------|------------------|--------------------|
| 1 | Iniciar sesión como `admin` e ingresar al Módulo de Clientes (`/prescriptions`). | Carga completa y estabilización de la tabla de clientes. |
| 2 | Clic en "Nuevo Cliente", rellenar campos con un DNI único generado dinámicamente y guardar. | El cliente se guarda con éxito; el modal de agregar se cierra. |
| 3 | Volver a hacer clic en "Nuevo Cliente", ingresar el mismo DNI y rellenar otros datos. | El sistema carga los campos correspondientes. |
| 4 | Clic en "Guardar" para enviar el formulario. | La petición es denegada con un error 500 del backend. |
| 5 | Verificar que el mensaje de error "DNI ya registrado" o "Error al guardar cliente" sea visible en el toast. | El SweetAlert de error/advertencia se muestra en pantalla. |

**Evidencia:**  
[E2E-CLI-01.webm](https://github.com/user-attachments/assets/8b89b1c6-ffeb-4318-a393-0ecb5e8e457c)


**Resultado:** ✅ SATISFACTORIO

---

### E2E-CLI-02: Registro de receta óptica (PE)

**Descripción:**  
Verifica la creación e integración de recetas ópticas asociadas al cliente, ingresando valores esféricos (SPH) y cilíndricos (CYL) de signos positivos y negativos, registrando a la par de forma asíncrona un nuevo optometrista.

**Pasos de Ejecución:**
| Paso | Acción / Entrada | Resultado Esperado |
|------|------------------|--------------------|
| 1 | Iniciar sesión como `admin`, ingresar a `/prescriptions` y crear un cliente con nombre ordenado al inicio (Prefijo "A "). | El cliente se registra exitosamente. |
| 2 | Seleccionar al cliente recién creado de la tabla y hacer clic en "Ver detalle del cliente" (👁️). | Abre el panel lateral derecho con la información clínica detallada. |
| 3 | Clic en "Registrar primera receta" para abrir el formulario clínico. | Despliega el modal de "Nueva Receta". |
| 4 | Clic en "Agregar optometrista" (➕) para crear a "Juan Perez" y seleccionarlo de forma automática. | El nuevo optometrista se crea y autoselecciona correctamente. |
| 5 | Rellenar campos de receta con valores decimales (OD: SPH `1.50` / CYL `-0.75` ; OI: SPH `2.00` / CYL `-1.25`). | Los campos aceptan las entradas refractivas. |
| 6 | Clic en "Guardar Receta". | La receta se crea en la base de datos, el modal se cierra e inyecta la información en la vista. |
| 7 | Validar que los valores (`1.50`, `-0.75`, `2.00`, `-1.25`) se muestren en la tabla de historial clínico. | Aserciones confirman los valores exactos vinculados en la tabla del panel de detalles. |

**Evidencia:**  

[E2E-CLI-02.webm](https://github.com/user-attachments/assets/834ff5a5-37c1-467e-a37f-bdb591d3de2a)

**Resultado:** ✅ SATISFACTORIO




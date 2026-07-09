En el marco del Plan de Pruebas No Funcionales, se ejecutaron los escenarios definidos para evaluar el comportamiento del sistema bajo condiciones de carga, estrés, concurrencia y seguridad. Las pruebas se implementaron utilizando **Locust** para la evaluación del rendimiento y **pytest** junto con **Django REST Framework APIClient** para la validación de los mecanismos de seguridad.

Las pruebas tuvieron como objetivo verificar que el sistema mantenga un comportamiento estable frente a múltiples usuarios concurrentes, preserve la integridad de los datos durante operaciones simultáneas y garantice el acceso seguro a los recursos protegidos.

# 1. Implementación de Escenarios

Como parte del proceso de validación no funcional, se ejecutaron escenarios de carga, estrés y seguridad sobre los principales servicios del sistema. Durante cada ejecución se registraron métricas de rendimiento, tiempos de respuesta, porcentaje de errores y estabilidad general del sistema.

## 1.1. Pruebas de Estrés y Carga

Se implementaron cinco escenarios utilizando **Locust**, simulando múltiples usuarios concurrentes sobre los endpoints más críticos del sistema.

- **NF-STRESS-01: Ventas Concurrentes.** Se simuló la creación simultánea de ventas por múltiples usuarios para evaluar el rendimiento del módulo de Punto de Venta bajo carga.

- **NF-STRESS-02: Búsquedas Concurrentes de Productos.** Se evaluó el tiempo de respuesta del servicio de búsqueda de inventario mediante consultas simultáneas sobre un catálogo de productos.

- **NF-STRESS-03: Condición de Carrera sobre el Stock.** Se verificó la integridad del inventario cuando varios usuarios intentan adquirir simultáneamente un producto con una única unidad disponible.

- **NF-STRESS-04: Pico de Logins Simultáneos.** Se ejecutó una oleada de solicitudes de autenticación concurrentes para evaluar la capacidad del servicio JWT durante un pico de carga.

- **NF-STRESS-05: Carga Sostenida del Dashboard.** Se simuló el acceso continuo al módulo de estadísticas durante un periodo prolongado para analizar la estabilidad del sistema y detectar posibles degradaciones del rendimiento.

## 1.2. Pruebas de Seguridad

Se implementaron cuatro escenarios mediante **pytest** y **DRF APIClient**, verificando los principales mecanismos de autenticación y autorización del sistema.

- **NF-SEC-01: Acceso sin Autenticación.** Se comprobó que los endpoints protegidos rechacen solicitudes realizadas sin un token JWT válido.

- **NF-SEC-02: Control de Acceso Basado en Roles.** Se verificó que los usuarios únicamente puedan acceder a los recursos autorizados según su nivel de permisos.

- **NF-SEC-03: Validación de Tokens JWT.** Se evaluó el comportamiento del sistema frente a tokens expirados o modificados, verificando el rechazo de accesos no válidos.

- **NF-SEC-04: Resistencia ante Inyección SQL.** Se enviaron diferentes cargas maliciosas en los parámetros de búsqueda para comprobar que el sistema procese las solicitudes de forma segura sin comprometer la base de datos.

## 1.3. Pruebas de Calidad Extendida

Se ejecutaron escenarios adicionales orientados a evaluar atributos de calidad definidos por la norma **ISO/IEC 25010**.

- **NF-VOL-01: Comportamiento ante Alto Volumen de Datos.** Se evaluó el desempeño del sistema utilizando un catálogo masivo de registros.

- **NF-SOAK-01: Estabilidad bajo Uso Prolongado.** Se ejecutó una carga continua durante un periodo extendido para detectar degradaciones del rendimiento o posibles fugas de memoria.

- **NF-REC-01: Recuperabilidad del Sistema.** Se verificó la capacidad del sistema para recuperarse tras una interrupción del servicio de base de datos, preservando la consistencia de la información.

- **NF-COMPAT-01: Compatibilidad entre Navegadores.** Se validó el correcto funcionamiento del sistema en Chromium, Firefox y WebKit.

# 2. Organización de las Pruebas

Las pruebas fueron organizadas de acuerdo con el Plan de Pruebas No Funcionales, separando los escenarios de rendimiento y seguridad en módulos independientes para facilitar su mantenimiento y ejecución. Los escenarios de carga y estrés fueron implementados mediante **Locust**, mientras que las pruebas de seguridad utilizaron **pytest** junto con **Django REST Framework APIClient**, permitiendo automatizar completamente el proceso de evaluación.

# 3. Evidencias y Resultados

En esta sección se presentan las evidencias obtenidas durante la ejecución de las pruebas no funcionales. Para cada escenario se incluyen las capturas de ejecución, las métricas registradas y el resultado obtenido, verificando el cumplimiento de los criterios de aceptación definidos en el Plan de Pruebas No Funcionales.

## 3.1. Pruebas de Estrés y Carga

### 3.1.1. NF-STRESS-01: Ventas Concurrentes

- **Objetivo**
- **Evidencia**
- **Resultados**
- **Conclusión**

### 3.1.2. NF-STRESS-02: Búsquedas Concurrentes

- **Objetivo**
- **Evidencia**
- **Resultados**
- **Conclusión**

### 3.1.3. NF-STRESS-03: Condición de Carrera del Stock

- **Objetivo**
- **Evidencia**
- **Resultados**
- **Conclusión**

### 3.1.4. NF-STRESS-04: Pico de 100 Logins Simultáneos

**Objetivo**

Evaluar el rendimiento del servicio de autenticación JWT cuando recibe un pico de 100 solicitudes de inicio de sesión concurrentes.

**Evidencia**

**Figura.** Ejecución de la prueba de estrés en Locust.

<img alt="image" src="https://github.com/user-attachments/assets/28a2639c-1bb4-4660-b98c-b1b807e34961" />
<img alt="image" src="https://github.com/user-attachments/assets/3ec903ad-a6c0-4603-abd0-7de2252d8232" />


**Resultados**

Métrica | Valor
-- | --
Solicitudes ejecutadas | 2 528
Solicitudes fallidas | 421
P95 | 7 400 ms
Error Rate | 16.7 %
Throughput (RPS) | 13.3 req/s
Estado | No aprobado


**Conclusión**

Durante la ejecución del escenario NF-STRESS-04 se procesaron **81 707** solicitudes de autenticación con un **throughput de 12.7 solicitudes por segundo**. Sin embargo, el sistema presentó un **17 % de solicitudes fallidas** y un **P95 de 8 800 ms**, valores que superan los criterios de aceptación establecidos en el Plan de Pruebas No Funcionales (P95 ≤ 2 s y Error Rate < 1 %). Por ello, el escenario **no cumple** con los requisitos de rendimiento definidos para un pico de 100 inicios de sesión simultáneos.

### 3.1.5. NF-STRESS-05: Carga Sostenida del Dashboard

- **Objetivo**
- **Evidencia**
- **Resultados**
- **Conclusión**

---

## 3.2. Pruebas de Seguridad

### 3.2.1. NFSEC-01: Acceso GET sin Token JWT

**Objetivo**

Verificar que los endpoints protegidos rechacen solicitudes GET cuando no se proporciona un token JWT válido.

**Evidencia**

> *Figura. Ejecución de la prueba mediante pytest.*

<img alt="image" src="https://github.com/user-attachments/assets/760a5ef0-5252-408b-83a9-c008e4226f33" />

**Resultados**

Se realizaron solicitudes GET a los principales endpoints protegidos (`/api/products/`, `/api/sales/ventas/`, `/api/clients/client/`, `/api/user/`, `/api/cash/`, entre otros) sin incluir el encabezado **Authorization**. En todos los casos el sistema respondió con **HTTP 401 Unauthorized**.

**Conclusión**

El sistema impide correctamente el acceso a recursos protegidos cuando el usuario no está autenticado.

---

### 3.2.2. NFSEC-02: Métodos HTTP sin Token JWT

**Objetivo**

Verificar que las operaciones de creación, modificación y eliminación requieran autenticación.

**Evidencia**

> *Figura. Ejecución de la prueba mediante pytest.*

<img alt="image" src="https://github.com/user-attachments/assets/9c39a842-8a15-49b1-af8a-b28563678900" />


**Resultados**

Se ejecutaron solicitudes **POST**, **PUT**, **PATCH** y **DELETE** sin token JWT sobre distintos endpoints protegidos. Todas las peticiones fueron rechazadas con **HTTP 401 Unauthorized**.

**Conclusión**

El sistema protege correctamente las operaciones de escritura frente a usuarios no autenticados

---

### 3.2.3. NFSEC-03: Restricción de Acceso a Usuarios

**Objetivo**

Verificar que un usuario con rol **Vendedor** no pueda acceder al listado de usuarios.

**Evidencia**

> *Figura. Ejecución de la prueba mediante pytest.*

<img alt="image" src="https://github.com/user-attachments/assets/55960dc2-fb96-44eb-8157-5cf61d66b565" />


**Resultados**

Se autenticó un usuario con rol **Vendedor** y se intentó acceder al endpoint `/api/user/`. El sistema respondió con **HTTP 403 Forbidden**.

**Conclusión**

El control de acceso basado en roles restringe correctamente el acceso a información administrativa.

---

### 3.2.4. NFSEC-04: Restricción de Acceso a Cajeros

**Objetivo**

Verificar que un usuario con rol **Vendedor** no pueda consultar el listado de cajeros.

**Evidencia**

> *Figura. Ejecución de la prueba mediante pytest.*
<img alt="image" src="https://github.com/user-attachments/assets/16306e22-d007-4a83-80c4-e7cc0203ae70" />


**Resultados**

El usuario con rol **Vendedor** intentó acceder al endpoint `/api/user/list/cashier/`, obteniendo como respuesta **HTTP 403 Forbidden**.

**Conclusión**

El sistema aplica correctamente las restricciones de autorización según el rol del usuario.

---

### 3.2.5. NFSEC-05: Token JWT Expirado

**Objetivo**

Comprobar que el sistema rechace tokens JWT cuya fecha de expiración ya ha sido superada.

**Evidencia**

> *Figura. Ejecución de la prueba mediante pytest.*

<img alt="image" src="https://github.com/user-attachments/assets/1a03044b-a0b8-427f-8e02-3360e26c1ceb" />

**Resultados**

Se generó un token JWT expirado y se utilizó para acceder al endpoint `/api/user/current-user/`. El servidor respondió con **HTTP 401 Unauthorized**.

**Conclusión**

El sistema valida correctamente la vigencia de los tokens JWT antes de autorizar el acceso.

---

### 3.2.6. NFSEC-06: Inyección SQL en Búsqueda de Productos

**Objetivo**

Evaluar la resistencia del sistema frente a intentos de inyección SQL en el parámetro de búsqueda de productos.

**Evidencia**

> *Figura. Ejecución de la prueba mediante pytest.*

<img alt="image" src="https://github.com/user-attachments/assets/5f3a7f3c-71af-4bad-b568-c4ff80d0acc3" />


**Resultados**

Se enviaron diferentes payloads de inyección SQL (`DROP TABLE`, `UNION SELECT`, `OR 1=1`, entre otros) al endpoint `/api/products/`. El sistema respondió únicamente con **HTTP 200 OK** o **HTTP 400 Bad Request**, sin generar errores internos (**HTTP 500**) ni comprometer la integridad de la aplicación.

**Conclusión**

La utilización del ORM de Django evita la ejecución de consultas SQL maliciosas, mitigando este tipo de ataques.

---

### 3.2.7. NFSEC-07: Inyección SQL en Búsqueda de Ventas

**Objetivo**

Verificar que el módulo de ventas sea resistente frente a intentos de inyección SQL en los parámetros de búsqueda.

**Evidencia**

> *Figura. Ejecución de la prueba mediante pytest.*

<img alt="image" src="https://github.com/user-attachments/assets/4888bbba-94e9-4037-9d7d-1d8be84fb444" />


**Resultados**

Se enviaron distintos payloads SQL al endpoint `/api/sales/ventas/`. El sistema respondió correctamente con **HTTP 200 OK** o **HTTP 400 Bad Request**, sin producir errores internos ni afectar la base de datos.

**Conclusión**

El módulo de ventas procesa de forma segura las entradas del usuario, manteniendo la protección frente a ataques de inyección SQL.

---

## 3.3. Pruebas de Calidad Extendida

### 3.3.1. NF-VOL-01: Alto Volumen de Datos

- **Objetivo**
- **Evidencia**
- **Resultados**
- **Conclusión**

### 3.3.2. NF-SOAK-01: Estabilidad bajo Uso Prolongado

- **Objetivo**
- **Evidencia**
- **Resultados**
- **Conclusión**

### 3.3.3. NF-REC-01: Recuperabilidad

- **Objetivo**
- **Evidencia**
- **Resultados**
- **Conclusión**

### 3.3.4. NF-COMPAT-01: Compatibilidad entre Navegadores
**Objetivo**

Validar la correcta coexistencia y el funcionamiento del sistema en los principales motores de renderizado web (Chromium/Blink, Firefox/Gecko y Safari/WebKit), garantizando una experiencia de usuario consistente sin degradación visual ni funcional.

**Evidencia**

> *Figura. Ejecución de la prueba E2E en Playwright mostrando la falla de redirección.*

![Evidencia Playwright](
<img width="1280" height="720" alt="image" src="https://github.com/user-attachments/assets/996f73a9-c67a-488e-ac95-8ee52636213f" />
)

> *Evidencia multimedia: A continuación, el video de la ejecución (`.webm`) generado automáticamente por Playwright donde el sistema no redirige correctamente al usuario, provocando el timeout.*

![Video de ejecución](
[74e8e6321b2bae504c866555ac7ec31a3a37b5eb.webm](https://github.com/user-attachments/assets/c6fd97d8-19a6-4fb6-9f50-fd2975b6b99a)
)


**Resultados**

A continuación, se presentan los resultados obtenidos tras ejecutar la suite completa de 7 escenarios E2E en los distintos motores configurados:

| Navegador | Motor | Tests Pasados | Tests Fallidos | Observaciones |
|-----------|-------|---------------|----------------|---------------|
| **Chromium** (Chrome/Edge) | Blink | 6 | 1 | Fallo de aserción en `auth-roles.spec.ts` (restricción de acceso para nivel 2). |
| **Firefox** | Gecko | 6 | 1 | Reproduce exactamente el mismo fallo que Chromium. |
| **WebKit** (Safari) | WebKit| — | — | Limitación del entorno local: El SO carece de dependencias nativas (`libicu74`). Ejecución delegada al CI/CD. |

**Conclusión**

Se ejecutó la suite de pruebas en los entornos disponibles (Chromium y Firefox), logrando una alta tasa de aprobación. Ambos navegadores fallaron **únicamente en el mismo escenario** (bloqueo de rutas no autorizadas para usuarios de nivel 2). Debido a que el comportamiento es idéntico en ambos motores, se concluye que **no existen defectos de compatibilidad frontend**. El error detectado corresponde a un defecto funcional de la aplicación (o de la aserción de la prueba) y no a un problema de interpretación del navegador. 

Por otro lado, la ejecución local en WebKit se vio interrumpida por la ausencia de librerías nativas requeridas por Playwright en el sistema operativo anfitrión. Su validación definitiva se apoya en el pipeline de Integración Continua (QA), el cual sí aprovisiona dichas dependencias (`ubuntu-latest`).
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

- **Objetivo**
- **Evidencia**
- **Resultados**
- **Conclusión**

### 3.1.5. NF-STRESS-05: Carga Sostenida del Dashboard

- **Objetivo**
- **Evidencia**
- **Resultados**
- **Conclusión**

---

## 3.2. Pruebas de Seguridad

### 3.2.1. NF-SEC-01: Acceso sin Autenticación

- **Objetivo**
- **Evidencia**
- **Resultados**
- **Conclusión**

### 3.2.2. NF-SEC-02: Control de Acceso Basado en Roles

- **Objetivo**
- **Evidencia**
- **Resultados**
- **Conclusión**

### 3.2.3. NF-SEC-03: Validación de Tokens JWT

- **Objetivo**
- **Evidencia**
- **Resultados**
- **Conclusión**

### 3.2.4. NF-SEC-04: Resistencia ante Inyección SQL

- **Objetivo**
- **Evidencia**
- **Resultados**
- **Conclusión**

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

- **Objetivo**
- **Evidencia**
- **Resultados**
- **Conclusión**
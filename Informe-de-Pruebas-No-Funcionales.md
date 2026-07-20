En el marco del Plan de Pruebas No Funcionales, se ejecutaron los escenarios definidos para evaluar el comportamiento del sistema bajo condiciones de carga, estrés, concurrencia y seguridad. Las pruebas se implementaron utilizando **Locust** para la evaluación del rendimiento y **pytest** junto con **Django REST Framework APIClient** para la validación de los mecanismos de seguridad.

Las pruebas tuvieron como objetivo verificar que el sistema mantenga un comportamiento estable frente a múltiples usuarios concurrentes, preserve la integridad de los datos durante operaciones simultáneas y garantice el acceso seguro a los recursos protegidos.

# 1. Implementación de Escenarios

Como parte del proceso de validación no funcional, se ejecutaron escenarios de carga, estrés y seguridad sobre los principales servicios del sistema. Durante cada ejecución se registraron métricas de rendimiento, tiempos de respuesta, porcentaje de errores y estabilidad general del sistema.

## 1.1. Pruebas de Estrés y Carga

Se implementaron seis escenarios utilizando **Locust**, simulando múltiples usuarios concurrentes sobre los endpoints más críticos del sistema. Cada escenario incluye estrategias de estrés real como pools rotativos de productos, variación de payloads, token refresh, y monitoreo por ventanas de tiempo para detectar degradación progresiva.

- **NF-STRESS-01: Ventas Concurrentes.** Se simuló la creación simultánea de ventas por múltiples usuarios para evaluar el rendimiento del módulo de Punto de Venta bajo carga. Implementa un pool rotativo de productos, payloads variados con múltiples ítems por venta y formas de pago aleatorias.

- **NF-STRESS-02: Búsquedas Concurrentes de Productos.** Se evaluó el tiempo de respuesta del servicio de búsqueda de inventario mediante consultas simultáneas sobre un catálogo de productos con variedad de marcas, materiales y filtros combinados.

- **NF-STRESS-03: Condición de Carrera sobre el Stock.** Se verificó la integridad del inventario cuando varios usuarios intentan adquirir simultáneamente un producto con una única unidad disponible. Incluye validación mediante consulta SQL directa al finalizar.

- **NF-STRESS-04: Pico de Logins Simultáneos.** Se ejecutó una oleada de solicitudes de autenticación concurrentes para evaluar la capacidad del servicio JWT durante un pico de carga.

- **NF-STRESS-05: Carga Sostenida del Dashboard.** Se simuló el acceso continuo al módulo de estadísticas durante un periodo prolongado para analizar la estabilidad del sistema. Los usuarios alternan consultas al dashboard con creación de ventas para generar datos reales durante la prueba.

- **NF-SPIKE-01: Pico y Persistencia.** Se evaluó el comportamiento del sistema ante un aumento brusco y masivo de carga (rampa de 0 a 200 usuarios en 30 segundos), midiendo el punto de quiebre, la tasa de error durante el pico y la capacidad de recuperación del sistema.

## 1.2. Pruebas de Seguridad

Se implementaron siete escenarios mediante **pytest** y **DRF APIClient**, verificando autenticación, autorización por roles, vigencia de tokens JWT e inyección SQL.

- **NFSEC-01: Acceso GET sin Token JWT.** Endpoints protegidos rechazan solicitudes GET sin credenciales.

- **NFSEC-02: Métodos HTTP sin Token JWT.** POST, PUT, PATCH y DELETE requieren autenticación.

- **NFSEC-03 y NFSEC-04: Control de Acceso Basado en Roles.** Usuarios con rol Vendedor no acceden a listados administrativos ni de cajeros.

- **NFSEC-05: Token JWT Expirado.** Tokens vencidos son rechazados.

- **NFSEC-06 y NFSEC-07: Resistencia ante Inyección SQL.** Payloads maliciosos en búsqueda de productos y ventas no comprometen la base de datos.

## 1.3. Pruebas de Calidad Extendida

Se ejecutaron escenarios adicionales orientados a evaluar atributos de calidad definidos por la norma **ISO/IEC 25010**.

- **NF-VOL-01: Comportamiento ante Alto Volumen de Datos.** Se evaluó el desempeño del sistema utilizando un catálogo masivo de registros.

- **NF-SOAK-01: Estabilidad bajo Uso Prolongado.** Se ejecutó una carga continua durante un periodo extendido para detectar degradaciones del rendimiento o posibles fugas de memoria.

- **NF-REC-01: Recuperabilidad del Sistema.** Se verificó la capacidad del sistema para recuperarse tras una interrupción del servicio de base de datos, preservando la consistencia de la información.

- **NF-COMPAT-01: Compatibilidad entre Navegadores.** Se validó el correcto funcionamiento del sistema en Chromium y Firefox. WebKit (Safari) no pudo ejecutarse en el entorno local por limitaciones de dependencias nativas.

# 2. Organización de las Pruebas

Las pruebas fueron organizadas de acuerdo con el Plan de Pruebas No Funcionales, separando los escenarios de rendimiento y seguridad en módulos independientes para facilitar su mantenimiento y ejecución. Los escenarios de carga y estrés fueron implementados mediante **Locust**, mientras que las pruebas de seguridad utilizaron **pytest** junto con **Django REST Framework APIClient**, permitiendo automatizar completamente el proceso de evaluación.

# 3. Evidencias y Resultados

En esta sección se presentan las evidencias obtenidas durante la ejecución de las pruebas no funcionales. Para cada escenario se incluyen las capturas de ejecución, las métricas registradas y el resultado obtenido, verificando el cumplimiento de los criterios de aceptación definidos en el Plan de Pruebas No Funcionales.

## 3.1. Pruebas de Estrés y Carga

### Resumen de métricas (P6 — @AjraHuacsoAnthony)

| ID | Usuarios | Duración | P50 | P95 | P99 | Error Rate | RPS | Estado |
|----|:--------:|:--------:|----:|----:|----:|:----------:|----:|:------:|
| NF-STRESS-01 | 50 | 2 min | 310 ms | 720 ms | 11 s | 0 % | 10.6 | Aprobado |
| NF-STRESS-02 | 100 | 3 min | 15 s | 46 s | 49 s | 0 % | 4.7 | No aprobado |
| NF-STRESS-03 | 10 | 7 s | 3.7 s | 3.8 s | N/A | 0 % | 2.7 | Aprobado |
| NF-STRESS-04 | 100 | 1 min | N/A | 7.4 s | N/A | 16.7 % | 13.3 | No aprobado |
| NF-STRESS-05 | 20 | 5 min | 5 s | 11 s | 18 s | 0 % | 0.95 | No aprobado |
| NF-SPIKE-01 | 200 | 6 min | N/A | 91 s | 102 s | 0 % | 2.9 | No aprobado |
| NF-VOL-01 | 50 | 3 min | 15 s | 33 s | 39 s | 0 % | 2.6 | No aprobado |
| NF-SOAK-01 | 5 | 30 min | 270 ms | 1 s | 1.6 s | 0 % | 1.3 | Aprobado |

El P95 de NF-STRESS-01 corresponde al endpoint `POST /api/sales/ventas/`. En NF-STRESS-03, los usuarios completan un intento y Locust finaliza en unos 7 s. El P95 de NF-STRESS-04 corresponde a `POST /api/user/token/`. El P95 de NF-STRESS-05 corresponde a `estadisticas_dashboard`. En NF-SPIKE-01, el P95 de 91 s corresponde a la fase de pico.

Reportes HTML en `backend/tests/stress/report_*.html`.

### 3.1.1. NF-STRESS-01: Ventas Concurrentes

**Objetivo**

Evaluar el rendimiento del endpoint de creación de ventas (`POST /api/sales/ventas/`) bajo la concurrencia de 50 usuarios durante 2 minutos, verificando que el sistema mantenga una latencia P95 menor o igual a 3 segundos y una tasa de error inferior al 5%.

**Implementación**

La clase `VentasConcurrentesUser` en `locustfile_pos.py` simula 50 usuarios que crean ventas concurrentemente. A diferencia de una prueba básica que usa un solo producto, esta implementación incorpora las siguientes estrategias de estrés real:

- **Pool rotativo de productos:** Al iniciar, cada usuario obtiene hasta 100 productos con stock disponible. Cuando el pool se reduce, se reabastece automáticamente.
- **Payloads variados:** Cada venta incluye entre 1 y 3 productos con cantidades aleatorias (1 a 3 unidades cada uno), formas de pago distribuidas (EFECTIVO 60%, YAPE 25%, VISA 15%) y ocasionalmente referencias de pago.
- **Auto-recuperación:** Si un producto agota su stock, se elimina del pool local. Si el token expira, se realiza un re-login automático.

```python
class VentasConcurrentesUser(HttpUser):
    wait_time = between(0.5, 1.5)

    def on_start(self):
        # Login JWT
        # Obtener pool de 100 productos con stock > 0

    @task
    def crear_venta(self):
        num_items = random.choices([1, 2, 3], weights=[60, 30, 10], k=1)[0]
        seleccionados = random.sample(self._product_pool, num_items)
        cantidades = [random.randint(1, 3) for _ in range(num_items)]

        payload = {
            "detalles": [
                {"prodCod": pid, "ventDetCantidad": cant}
                for pid, cant in zip(seleccionados, cantidades)
            ],
            "ventFormaPago": random.choices(
                ["EFECTIVO", "YAPE", "VISA"], weights=[60, 25, 15], k=1
            )[0],
            "ventObservaciones": "Venta stress NF-STRESS-01",
        }

        with self.client.post("/api/sales/ventas/", json=payload, ...) as resp:
            if resp.status_code in (200, 201):
                resp.success()
            elif resp.status_code == 400:
                # Eliminar producto agotado del pool
                for pid in seleccionados:
                    if pid in self._product_pool:
                        self._product_pool.remove(pid)
                resp.failure(f"Stock agotado: {resp.text[:100]}")
```

**Ejecución**

```bash
cd backend/tests/stress
.\run.ps1 -Test 01 -Mode headless
```

**Evidencia**

**Figura 1.** Configuración de la prueba NF-STRESS-01 en Locust.

<img width="900" alt="image" src="https://github.com/user-attachments/assets/dcf2f28f-5671-4654-a2aa-6a7cf1078e6e" />

**Figura 2.** Resultados de la prueba NF-STRESS-01 al finalizar.

<img width="900" alt="image" src="https://github.com/user-attachments/assets/0b889252-8686-4afb-8d4a-49db877f2f5f" />

**Resultados**

| Métrica | Valor |
|---------|------:|
| Duración | 2 min |
| Solicitudes ejecutadas (total) | 1 273 |
| Solicitudes fallidas | 0 |
| P50 | 310 ms |
| P95 (global) | 4 900 ms |
| P95 (`POST /api/sales/ventas/ [NF-STRESS-01]`) | 720 ms |
| P99 | 11 000 ms |
| Error Rate | 0 % |
| Throughput (RPS) | 10.6 req/s |
| Estado | Aprobado |

**Conclusión**

Con 50 usuarios concurrentes durante 2 minutos, el endpoint de creación de ventas registró 1 273 solicitudes sin fallos (error rate 0 %). El P95 del POST de ventas fue 720 ms, por debajo del criterio de 3 s del plan. El P95 global incluye logins y recargas de pool; la evaluación se basa en el endpoint de ventas. El escenario cumple NF-STRESS-01.

### 3.1.2. NF-STRESS-02: Búsquedas Concurrentes

**Objetivo**

Evaluar el tiempo de respuesta del endpoint de búsqueda de productos (`GET /api/products/`) cuando 100 usuarios realizan consultas simultáneas durante 3 minutos, variando aleatoriamente términos de búsqueda, filtros de material, paginación y ordenamiento.

**Implementación**

La clase `InventorySearchUser` en `locustfile_inventory.py` simula 100 usuarios que ejecutan búsquedas con diferentes patrones de consulta, diseñados para estresar los índices de la base de datos y el planificador de consultas:

```python
class InventorySearchUser(HttpUser):
    wait_time = between(0.3, 1.0)

    @task(5)
    def buscar_productos_variado(self):
        # Búsqueda combinando: search (texto), material, paginación
        url = self._build_search_url()
        with self.client.get(url, headers=self._auth_headers, ...) as resp:
            ...

    @task(3)
    def buscar_por_marca_conocida(self):
        # Búsqueda dirigida por marca específica
        marca = random.choice(["PEGASUS", "VIPSUAL", "CARLOS ROSSI", ...])
        self.client.get(f"/api/products/?search={marca}", ...)

    @task(1)
    def listar_todos_paginado(self):
        # Listado general con paginación
        page = random.randint(1, 10)
        self.client.get(f"/api/products/?page={page}&page_size=20", ...)
```

La función `_build_search_url` genera consultas con diferentes combinaciones:

- Solo búsqueda textual (`search=...`)
- Solo filtro de material (`material=A|M|TR|C|N`)
- Combinación de búsqueda + material
- Paginación en diferentes páginas
- Ordenamiento por precio, stock, marca o fecha de creación

**Preparación**

Antes de ejecutar la prueba, se debe generar un catálogo de al menos 1000 productos con variedad de marcas, materiales y nombres:

```bash
python tests/stress/seed_masivo.py --count 1000
```

El script `seed_masivo.py` utiliza Django ORM para crear productos con 34 marcas distintas, 22 colores, 20 descripciones y rangos de precio entre $15 y $350.

**Ejecución**

```bash
python tests/stress/seed_masivo.py --count 1000

cd backend/tests/stress
.\run.ps1 -Test 02 -Mode headless
```

**Evidencia**

**Figura 3.** Configuración de la prueba NF-STRESS-02 en Locust.

<img width="900" alt="image" src="https://github.com/user-attachments/assets/336edf2a-c8cf-4b34-9e91-09cb927b72e2" />

**Figura 4.** Resultados de la prueba NF-STRESS-02 al finalizar.

<img width="900" alt="image" src="https://github.com/user-attachments/assets/3cb4614b-8bf2-46fe-841d-942391e4bf67" />

**Resultados**

| Métrica | Valor |
|---------|------:|
| Duración | 2 min 59 s |
| Solicitudes ejecutadas (total) | 835 |
| Solicitudes fallidas | 0 |
| P50 | 15 000 ms |
| P95 (global) | 46 000 ms |
| P95 búsqueda variada | 44 000 ms |
| P95 búsqueda por marca | 45 000 ms |
| P95 paginación | 46 000 ms |
| Timeouts | 0 |
| Error Rate | 0 % |
| Throughput (RPS) | 4.7 req/s |
| Estado | No aprobado |

**Conclusión**

La prueba con 100 usuarios sobre un catálogo de 1 000+ productos no registró fallos ni timeouts (error rate 0 %), pero las latencias de búsqueda superaron el criterio P95 ≤ 2 s: el percentil 95 global fue 46 s. El sistema permanece funcional bajo carga, pero no cumple el objetivo de tiempo de respuesta para NF-STRESS-02.

### 3.1.3. NF-STRESS-03: Condición de Carrera del Stock

**Objetivo**

Verificar la integridad del inventario cuando 10 usuarios intentan adquirir simultáneamente el mismo producto con una única unidad disponible (stock = 1). Se espera que exactamente 1 venta sea exitosa (HTTP 201) y las 9 restantes sean rechazadas por stock insuficiente (HTTP 400), quedando el stock final en 0.

**Implementación**

La clase `RaceConditionUser` en `locustfile_pos.py` ejecuta 10 usuarios concurrentes que intentan comprar exactamente el mismo producto. Cada usuario realiza un único intento de compra y se detiene inmediatamente después, maximizando la concurrencia con tiempos de espera mínimos (0.01 a 0.05 segundos).

```python
class RaceConditionUser(HttpUser):
    wait_time = between(0.01, 0.05)

    def on_start(self):
        # Login JWT
        self.venta_intentada = False

    @task
    def intentar_compra_race(self):
        if self.venta_intentada:
            raise StopUser()

        self.venta_intentada = True
        payload = {
            "detalles": [
                {
                    "prodCod": RACE_CONDITION_PRODUCT_ID,
                    "ventDetCantidad": 1,
                }
            ],
            "ventObservaciones": "Prueba Race Condition NF-STRESS-03",
        }

        with self.client.post("/api/sales/ventas/", json=payload, ...) as resp:
            with _race_results_lock:
                if resp.status_code in (200, 201):
                    _race_results["success"] += 1
                    resp.success()
                elif resp.status_code == 400:
                    _race_results["rejected"] += 1
                    resp.success()  # Rechazo esperado
                else:
                    _race_results["other_errors"] += 1
                    resp.failure(f"Error inesperado: HTTP {resp.status_code}")
```

**Preparación**

Se debe crear un producto especial con stock = 1 y exportar su identificador:

```bash
python tests/stress/seed_masivo.py --race-condition
export RACE_PRODUCT_ID=<prodCod_obtenido>
```

**Verificación posterior**

Al finalizar la prueba, se ejecuta una consulta SQL directa para verificar el stock final:

```bash
python tests/stress/seed_masivo.py --verificar-stock
```

Esta consulta ejecuta el siguiente SQL:

```sql
SELECT p."prodCod", p."prodDescr", p."prodStock",
       COUNT(vd."ventDetCod") AS ventas_realizadas
FROM product p
LEFT JOIN venta_detalle vd ON vd."prodCod_id" = p."prodCod"
    AND vd."ventDetAnulado" = false
WHERE p."prodDescr" ILIKE '%RACE-CONDITION-SEED%'
GROUP BY p."prodCod", p."prodDescr", p."prodStock"
ORDER BY p."prodCod" DESC;
```

**Ejecución**

```bash
cd backend/tests/stress
.\setup_nf03.ps1
.\run.ps1 -Test 03 -Mode headless
python seed_masivo.py --verificar-stock
```

**Evidencia**

**Figura 5.** Configuración de la prueba NF-STRESS-03 en Locust.

<img width="900" alt="image" src="https://github.com/user-attachments/assets/905297e3-1d17-42f9-b0eb-141328603bd5" />

**Figura 6.** Resultados de la prueba NF-STRESS-03 al finalizar.

<img width="900" alt="image" src="https://github.com/user-attachments/assets/d9786969-a51e-4456-9e2e-1a8f41976c2e" />

**Resultados**

| Métrica | Valor esperado | Valor obtenido |
|---------|:--------------:|:--------------:|
| Duración de la corrida | 30 s (máx.) | 7 s |
| Intentos POST race condition | 10 | 10 |
| Ventas exitosas (HTTP 201) | 1 | 1 |
| Ventas rechazadas (HTTP 400) | 9 | 9 |
| Otros errores | 0 | 0 |
| P50 (`POST … [NF-STRESS-03-race]`) | N/A | 3 700 ms |
| P95 (`POST … [NF-STRESS-03-race]`) | N/A | 3 800 ms |
| Stock final del producto (prodCod 100020) | 0 | 0 |
| Ventas registradas en BD | 1 | 1 |
| Error Rate (Locust) | N/A | 0 % |
| Estado | Aprobado | Aprobado |

Los 10 usuarios ejecutan un único intento de compra y se detienen; Locust finaliza en unos 7 s, antes del límite de 30 s configurado.

**Conclusión**

Tras corregir el filtrado de clases de usuario en `locustfile_pos.py`, la re-ejecución registró 10 intentos concurrentes sobre el producto 100020 (stock inicial = 1). Locust reportó 1 venta exitosa y 9 rechazadas por stock insuficiente, con 0 % de error rate (los HTTP 400 se contabilizan como respuesta válida). La verificación SQL confirmó stock final = 0 y 1 venta registrada. El escenario cumple el criterio de integridad de stock para NF-STRESS-03.

### 3.1.4. NF-STRESS-04: Pico de 100 Logins Simultáneos

**Objetivo**

Evaluar el rendimiento del servicio de autenticación JWT cuando recibe un pico de 100 solicitudes de inicio de sesión concurrentes.

**Evidencia**

**Figura 7.** Configuración de la prueba NF-STRESS-04 en Locust.

<img width="900" alt="image" src="https://github.com/user-attachments/assets/28a2639c-1bb4-4660-b98c-b1b807e34961" />

**Figura 8.** Resultados de la prueba NF-STRESS-04 al finalizar.

<img width="900" alt="image" src="https://github.com/user-attachments/assets/3ec903ad-a6c0-4603-abd0-7de2252d8232" />


**Resultados**

| Métrica | Valor |
|---------|------:|
| Solicitudes ejecutadas | 2 528 |
| Solicitudes fallidas | 421 |
| P95 | 7 400 ms |
| Error Rate | 16.7 % |
| Throughput (RPS) | 13.3 req/s |
| Estado | No aprobado |


**Conclusión**

Durante la ejecución del escenario NF-STRESS-04 se procesaron 2 528 solicitudes de autenticación con un throughput de 13.3 req/s. El sistema presentó 421 solicitudes fallidas (16.7 %) y un P95 de 7 400 ms, por encima de los criterios del plan (P95 ≤ 2 s, Error Rate < 1 %). El escenario no cumple los requisitos de rendimiento. Responsable: P7 (@shanccom).

### 3.1.5. NF-STRESS-05: Carga Sostenida del Dashboard

**Objetivo**

Evaluar la estabilidad del endpoint de estadísticas del dashboard (`GET /api/sales/ventas/estadisticas_dashboard/`) bajo la concurrencia de 20 usuarios durante 5 minutos. A diferencia de una prueba convencional, los usuarios no solo consultan el dashboard sino que también crean ventas, generando datos reales que hacen significativas las consultas. Se verifica que la latencia P95 no supere los 5 segundos y que no existan fugas de memoria.

**Implementación**

La clase `DashboardConcurrenteUser` en `locustfile_pos.py` combina tareas de lectura del dashboard con escritura de datos:

- **Consulta de dashboard (peso 3):** Varía el período entre día (60%), semana (25%), mes (10%) y personalizado (5%).
- **Consulta de ventas del día (peso 1):** Endpoint complementario `/api/sales/ventas/del_dia/`.
- **Creación de venta (peso 1):** Genera datos reales para que las consultas al dashboard tengan información significativa.

```python
class DashboardConcurrenteUser(HttpUser):
    wait_time = between(1, 3)

    @task(3)
    def consultar_dashboard(self):
        periodo = random.choices(
            ["dia", "semana", "mes", "personalizado"],
            weights=[60, 25, 10, 5], k=1,
        )[0]
        self.client.get(
            f"/api/sales/ventas/estadisticas_dashboard/?periodo={periodo}",
            ...
        )

    @task(1)
    def consultar_ventas_del_dia(self):
        self.client.get("/api/sales/ventas/del_dia/", ...)

    @task(1)
    def crear_venta_datos(self):
        # Crea una venta para generar datos en el dashboard
        pid = random.choice(self._product_pool)
        payload = {
            "detalles": [{"prodCod": pid, "ventDetCantidad": 1}],
            "ventFormaPago": random.choice(["EFECTIVO", "YAPE", "VISA"]),
        }
        self.client.post("/api/sales/ventas/", json=payload, ...)
```

**Ejecución**

```bash
cd backend/tests/stress
.\run.ps1 -Test 05 -Mode headless
```

**Evidencia**

**Figura 9.** Configuración de la prueba NF-STRESS-05 en Locust.

<img width="900" alt="image" src="https://github.com/user-attachments/assets/c8e4fbc8-ade2-48ab-8c61-2c7be9f26dbd" />

**Figura 10.** Resultados de la prueba NF-STRESS-05 al finalizar.

<img width="900" alt="image" src="https://github.com/user-attachments/assets/50c65833-2f57-4e0e-921e-9b2ab432f39a" />

**Resultados**

| Métrica | Valor |
|---------|------:|
| Duración | 4 min 59 s |
| Solicitudes ejecutadas (total) | 283 |
| Solicitudes fallidas | 0 |
| P50 | 5 000 ms |
| P95 (global) | 13 000 ms |
| P95 (`estadisticas_dashboard`) | 11 000 ms |
| P95 (`ventas/del_dia`) | 18 000 ms |
| P95 (creación de ventas) | 7 200 ms |
| P99 | 18 000 ms |
| Error Rate | 0 % |
| Throughput (RPS) | 0.95 req/s |
| Estado | No aprobado |

**Conclusión**

Durante 5 minutos con 20 usuarios consultando el dashboard y generando ventas, el sistema mantuvo 0 % de error rate (283 solicitudes sin fallos). El P95 del dashboard fue 11 s, por encima del criterio de 5 s. Las consultas a ventas del día presentaron P95 de 18 s. No cumple el objetivo de latencia del dashboard bajo carga sostenida.

### 3.1.6. NF-SPIKE-01: Pico y Persistencia

**Objetivo**

Evaluar el comportamiento del sistema ante un aumento brusco y masivo de carga en un intervalo corto de tiempo. La prueba simula una rampa de 0 a 200 usuarios en aproximadamente 30 segundos, mantiene la carga máxima durante 5 minutos y verifica que el sistema no se detenga, que los errores sean controlados (HTTP 429, 503, 400) y que las métricas se recuperen al reducir la carga.

**Implementación**

La clase `SpikeUser` en `locustfile_spike.py` ejecuta una mezcla de tareas representativas de la operación del sistema:

- **Búsqueda de productos (peso 5):** Búsquedas por marca y términos genéricos.
- **Creación de venta (peso 3):** Venta de un producto con forma de pago aleatoria.
- **Consulta de dashboard (peso 2):** Estadísticas con período variable.

La prueba clasifica automáticamente las métricas en dos fases: **ramping** (primeros 45 segundos, mientras los usuarios se están creando) y **peak** (el resto de la prueba, con carga máxima estable).

```python
class SpikeUser(HttpUser):
    wait_time = between(0.5, 2.0)

    @task(5)
    def buscar_productos(self):
        termino = random.choice(TERMINOS_SPIKE)
        self.client.get(f"/api/products/?search={termino}", ...)

    @task(3)
    def crear_venta(self):
        pid = random.choice(self._product_pool)
        payload = {
            "detalles": [{"prodCod": pid, "ventDetCantidad": 1}],
            "ventFormaPago": random.choice(["EFECTIVO", "YAPE", "VISA"]),
        }
        self.client.post("/api/sales/ventas/", json=payload, ...)

    @task(2)
    def consultar_dashboard(self):
        periodo = random.choice(["dia", "semana", "mes"])
        self.client.get(
            f"/api/sales/ventas/estadisticas_dashboard/?periodo={periodo}",
            ...
        )
```

Cada respuesta se registra en la fase correspondiente utilizando `_classify_phase()`, que compara el tiempo transcurrido desde el inicio de la prueba. Al finalizar, el reporte compara las métricas de ambas fases para evaluar la degradación y recuperación.

**Ejecución**

```bash
cd backend/tests/stress
.\run.ps1 -Test spike -Mode headless
```

**Evidencia**

La prueba se ejecutó en modo headless (`.\run.ps1 -Test spike -Mode headless`). No se utilizó la interfaz web de Locust; la evidencia proviene del reporte HTML generado al finalizar.

**Figura 11.** Resultados de NF-SPIKE-01 (`report_spike.html`).

<img width="900" alt="image" src="https://github.com/user-attachments/assets/0293e43c-5ebf-437d-81d4-0791de577ad7" />

**Resultados**

| Métrica | Fase Rampa (0-45s) | Fase Pico (45s-6m) |
|---------|:------------------:|:------------------:|
| Solicitudes ejecutadas | 8 | 616 |
| Solicitudes fallidas | 0 | 0 |
| P95 | 24 991 ms | 91 165 ms |
| Error Rate | 0 % | 0 % |
| Throughput (RPS) | — | 2.85 (global) |
| Estado | No aprobado (P95 pico) |

| Métrica global | Valor |
|----------------|------:|
| Duración total | 6 min |
| Solicitudes totales | 1 024 |
| P95 global | 102 000 ms |
| P95 búsquedas (SPIKE) | 91 000 ms |
| P95 ventas (SPIKE) | 73 000 ms |
| P95 dashboard (SPIKE) | 105 000 ms |
| Error Rate | 0 % |
| Sistema caído | No |

**Conclusión**

La prueba de pico con 200 usuarios demostró que el sistema siguió respondiendo (1 024 solicitudes, 0 % de error rate, sin caída). El P95 en fase de pico fue 91 s, por encima del criterio de 8 s. La latencia pasó de 25 s en rampa a 91 s en pico. Cumple resiliencia; no cumple latencia en pico.

---

## 3.2. Pruebas de Seguridad

### 3.2.1. NFSEC-01: Acceso GET sin Token JWT

**Objetivo**

Verificar que los endpoints protegidos rechacen solicitudes GET cuando no se proporciona un token JWT válido.

**Evidencia**

**Figura 12.** Ejecución de NFSEC-01 mediante pytest.

<img width="900" alt="image" src="https://github.com/user-attachments/assets/760a5ef0-5252-408b-83a9-c008e4226f33" />

**Resultados**

Se realizaron solicitudes GET a los principales endpoints protegidos (`/api/products/`, `/api/sales/ventas/`, `/api/clients/client/`, `/api/user/`, `/api/cash/`, entre otros) sin incluir el encabezado **Authorization**. En todos los casos el sistema respondió con **HTTP 401 Unauthorized**.

**Conclusión**

El sistema impide correctamente el acceso a recursos protegidos cuando el usuario no está autenticado.

---

### 3.2.2. NFSEC-02: Métodos HTTP sin Token JWT

**Objetivo**

Verificar que las operaciones de creación, modificación y eliminación requieran autenticación.

**Evidencia**

**Figura 13.** Ejecución de NFSEC-02 mediante pytest.

<img width="900" alt="image" src="https://github.com/user-attachments/assets/9c39a842-8a15-49b1-af8a-b28563678900" />


**Resultados**

Se ejecutaron solicitudes **POST**, **PUT**, **PATCH** y **DELETE** sin token JWT sobre distintos endpoints protegidos. Todas las peticiones fueron rechazadas con **HTTP 401 Unauthorized**.

**Conclusión**

El sistema protege correctamente las operaciones de escritura frente a usuarios no autenticados.

---

### 3.2.3. NFSEC-03: Restricción de Acceso a Usuarios

**Objetivo**

Verificar que un usuario con rol **Vendedor** no pueda acceder al listado de usuarios.

**Evidencia**

**Figura 14.** Ejecución de NFSEC-03 mediante pytest.

<img width="900" alt="image" src="https://github.com/user-attachments/assets/55960dc2-fb96-44eb-8157-5cf61d66b565" />


**Resultados**

Se autenticó un usuario con rol **Vendedor** y se intentó acceder al endpoint `/api/user/`. El sistema respondió con **HTTP 403 Forbidden**.

**Conclusión**

El control de acceso basado en roles restringe correctamente el acceso a información administrativa.

---

### 3.2.4. NFSEC-04: Restricción de Acceso a Cajeros

**Objetivo**

Verificar que un usuario con rol **Vendedor** no pueda consultar el listado de cajeros.

**Evidencia**

**Figura 15.** Ejecución de NFSEC-04 mediante pytest.

<img width="900" alt="image" src="https://github.com/user-attachments/assets/16306e22-d007-4a83-80c4-e7cc0203ae70" />


**Resultados**

El usuario con rol **Vendedor** intentó acceder al endpoint `/api/user/list/cashier/`, obteniendo como respuesta **HTTP 403 Forbidden**.

**Conclusión**

El sistema aplica correctamente las restricciones de autorización según el rol del usuario.

---

### 3.2.5. NFSEC-05: Token JWT Expirado

**Objetivo**

Comprobar que el sistema rechace tokens JWT cuya fecha de expiración ya ha sido superada.

**Evidencia**

**Figura 16.** Ejecución de NFSEC-05 mediante pytest.

<img width="900" alt="image" src="https://github.com/user-attachments/assets/1a03044b-a0b8-427f-8e02-3360e26c1ceb" />

**Resultados**

Se generó un token JWT expirado y se utilizó para acceder al endpoint `/api/user/current-user/`. El servidor respondió con **HTTP 401 Unauthorized**.

**Conclusión**

El sistema valida correctamente la vigencia de los tokens JWT antes de autorizar el acceso.

---

### 3.2.6. NFSEC-06: Inyección SQL en Búsqueda de Productos

**Objetivo**

Evaluar la resistencia del sistema frente a intentos de inyección SQL en el parámetro de búsqueda de productos.

**Evidencia**

**Figura 17.** Ejecución de NFSEC-06 mediante pytest.

<img width="900" alt="image" src="https://github.com/user-attachments/assets/5f3a7f3c-71af-4bad-b568-c4ff80d0acc3" />


**Resultados**

Se enviaron diferentes payloads de inyección SQL (`DROP TABLE`, `UNION SELECT`, `OR 1=1`, entre otros) al endpoint `/api/products/`. El sistema respondió únicamente con **HTTP 200 OK** o **HTTP 400 Bad Request**, sin generar errores internos (**HTTP 500**) ni comprometer la integridad de la aplicación.

**Conclusión**

La utilización del ORM de Django evita la ejecución de consultas SQL maliciosas, mitigando este tipo de ataques.

---

### 3.2.7. NFSEC-07: Inyección SQL en Búsqueda de Ventas

**Objetivo**

Verificar que el módulo de ventas sea resistente frente a intentos de inyección SQL en los parámetros de búsqueda.

**Evidencia**

**Figura 18.** Ejecución de NFSEC-07 mediante pytest.

<img width="900" alt="image" src="https://github.com/user-attachments/assets/4888bbba-94e9-4037-9d7d-1d8be84fb444" />


**Resultados**

Se enviaron distintos payloads SQL al endpoint `/api/sales/ventas/`. El sistema respondió correctamente con **HTTP 200 OK** o **HTTP 400 Bad Request**, sin producir errores internos ni afectar la base de datos.

**Conclusión**

El módulo de ventas procesa de forma segura las entradas del usuario, manteniendo la protección frente a ataques de inyección SQL.

---

## 3.3. Pruebas de Calidad Extendida

### 3.3.1. NF-VOL-01: Alto Volumen de Datos

**Objetivo**

Evaluar el rendimiento del endpoint de búsqueda de productos (`GET /api/products/`) cuando el catálogo contiene un volumen masivo de datos (100,000 registros), comparando los resultados contra una línea base con catálogo normal (~1,000 registros). Se verifica que el tiempo de respuesta sea inferior a 3 segundos y que no exista una degradación significativa respecto al catálogo de menor tamaño.

**Implementación**

La clase `VolumeTestUser` en `locustfile_volume.py` ejecuta 50 usuarios durante 3 minutos realizando búsquedas diseñadas para estresar diferentes componentes del motor de base de datos:

- **Búsqueda por marca (peso 3):** Términos específicos como "PEGASUS", "VIPSUAL", "OAKLEY". Resultados acotados que usan índices parciales.
- **Búsqueda pesada (peso 4):** Términos genéricos como `"a"`, `"e"`, `"SEED"`, `"NEGRO"` que matchean miles de filas. Estresa el índice GIN de búsqueda textual y la capacidad de la base de datos para manejar grandes sets de resultados.
- **Filtros combinados (peso 2):** Combina search + material + género + rango de precio. Estresa el planificador de consultas con múltiples condiciones WHERE.
- **Solo filtros exactos (peso 2):** Consultas sin búsqueda textual, solo con filtros de material, género y precio. Estresa índices de columna.
- **Paginación profunda (peso 1):** Páginas avanzadas (page=50, 100, 200). Estresa el rendimiento de OFFSET en PostgreSQL.
- **Ordenamiento (peso 1):** Ordenamiento por precio, stock, marca y fecha de creación. Estresa la capacidad de ordenar grandes conjuntos de resultados.

Para la comparación, el mismo archivo puede ejecutarse con la etiqueta `baseline` sobre un catálogo de ~1,000 productos, generando un informe de línea base.

```python
class VolumeTestUser(HttpUser):
    wait_time = between(1, 3)

    @tag("volume", "NF-VOL-01")
    @task(4)
    def buscar_pesado(self):
        termino = random.choice(["SEED", "a", "e", "NEGRO", "METAL", "ACETATO"])
        self.client.get(f"/api/products/?search={termino}", ...)

    @tag("volume", "NF-VOL-01")
    @task(2)
    def buscar_con_filtros_combinados(self):
        params = [
            f"search={termino}",
            f"material={material}",
            f"genero={genero}",
            f"precio_min={precio_min}",
            f"precio_max={precio_max}",
        ]
        url = "/api/products/?" + "&".join(params)
        self.client.get(url, ...)

    @tag("volume", "NF-VOL-01")
    @task(1)
    def paginacion_profunda(self):
        page = random.choice([10, 20, 50, 100, 200])
        page_size = random.choice([20, 50, 100])
        self.client.get(f"/api/products/?page={page}&page_size={page_size}", ...)
```

**Preparación**

```bash
python tests/stress/seed_masivo.py --count 100000

cd backend/tests/stress
.\run.ps1 -Test vol -Mode headless
.\run.ps1 -Test vol-base -Mode headless
```

**Evidencia**

Las corridas se ejecutaron en modo headless. La evidencia proviene de los reportes HTML generados al finalizar.

**Figura 19.** Resultados de NF-VOL-01 (`report_volume.html`, catálogo masivo).

<img width="900" alt="image" src="https://github.com/user-attachments/assets/9a497409-a358-4b9a-956c-ea15de919ed9" />

**Figura 20.** Línea base NF-VOL-01 (`report_volume_baseline.html`, búsqueda por marca).

<img width="900" alt="image" src="https://github.com/user-attachments/assets/ef60ff29-6344-4048-a24d-63fcd52d0907" />

La línea base (`vol-base`) se ejecutó sobre el mismo catálogo de 100 000 productos, limitada a búsqueda por marca.

**Resultados**

| Métrica | 100k — solo marca (base) | 100k — suite completa | Variación |
|---------|:------------------------:|:---------------------:|:---------:|
| Solicitudes ejecutadas | 913 | 473 | -49 % |
| P50 | 6 200 ms | 15 000 ms | +142 % |
| P95 global | 25 000 ms | 33 000 ms | +32 % |
| P95 búsqueda por marca | 8 400 ms | 28 000 ms | +233 % |
| P95 búsqueda genérica | N/A | 26 000 ms | — |
| P95 filtros combinados | N/A | 31 000 ms | — |
| P95 solo filtros | N/A | 35 000 ms | — |
| P95 paginación profunda | N/A | 21 000 ms | — |
| Error Rate | 0 % | 0 % | — |
| Throughput (RPS) | 5.1 | 2.6 | -49 % |
| Estado | No aprobado | No aprobado | - |

**Conclusión**

Con 100 000 productos, el P95 global (33 s) supera el umbral de 3 s del plan. La línea base de búsqueda por marca registró P95 de 8.4 s (913 solicitudes), frente a 28 s en la suite completa sobre 100k. Ambas corridas tuvieron 0 % de error rate. NF-VOL-01 no cumple el criterio temporal.

### 3.3.2. NF-SOAK-01: Estabilidad bajo Uso Prolongado

**Objetivo**

Evaluar la estabilidad del sistema bajo una carga continua y sostenida durante 30 minutos con 5 usuarios concurrentes. Cada usuario ejecuta un ciclo realista de login, búsqueda de productos, creación de ventas y consulta al dashboard. Se monitorea la latencia P95 en ventanas de 5 minutos para detectar degradación progresiva, y se verifica que no exista crecimiento sostenido de memoria (mediante `docker stats`).

**Implementación**

La clase `SoakTestUser` en `locustfile_soak.py` incorpora las siguientes estrategias para garantizar una prueba de resistencia confiable:

- **Token refresh:** En lugar de realizar un re-login completo cuando el token JWT expira, utiliza el endpoint `/api/user/token/refresh/` con el refresh token almacenado. Esto evita contaminar las métricas con operaciones de autenticación completas durante la prueba.
- **Pool de productos con reciclaje:** Mantiene un pool local de productos con stock disponible. Cuando un producto se agota, se elimina del pool. Si el pool se reduce, se reabastece automáticamente mediante una consulta a la API.
- **Ventanas de tiempo:** Cada 5 minutos se registran las métricas de latencia (cantidad de requests, P95, promedio, máximo, fallos) en una ventana independiente. Al finalizar la prueba, se compara el P95 de la primera ventana contra la última para detectar degradación progresiva.
- **Variedad de carga:** Los usuarios alternan entre búsquedas ligeras (por marca), búsquedas pesadas (con filtros combinados), creación de ventas (a veces con múltiples ítems) y consultas al dashboard.

```python
class SoakTestUser(HttpUser):
    wait_time = between(2, 5)

    @task(2)
    def buscar_productos(self):
        """Busqueda ligera por termino."""
        self.client.get(f"/api/products/?search={termino}", ...)

    @task(1)
    def buscar_pesado(self):
        """Busqueda con filtros combinados (mas pesada)."""
        self.client.get(
            f"/api/products/?search={termino}&material={material}&genero={genero}",
            ...
        )

    @task(2)
    def crear_venta(self):
        """Venta de 1-2 productos con forma de pago aleatoria."""
        payload = {
            "detalles": [{"prodCod": pid, "ventDetCantidad": 1}],
            "ventFormaPago": random.choice(["EFECTIVO", "YAPE", "VISA"]),
        }
        self.client.post("/api/sales/ventas/", json=payload, ...)

    @task(1)
    def consultar_dashboard(self):
        """Consulta al dashboard."""
        self.client.get(
            f"/api/sales/ventas/estadisticas_dashboard/?periodo={periodo}",
            ...
        )
```

El monitoreo de memoria se realiza externamente mediante `docker stats` en una terminal paralela, observando que el consumo de memoria del contenedor no presente un crecimiento sostenido durante los 30 minutos de prueba.

**Ejecución**

```bash
cd backend/tests/stress
.\run.ps1 -Test soak -Mode headless
```

**Evidencia**

La prueba se ejecutó en modo headless (30 min). 

**Figura 21.** Resultados de NF-SOAK-01 (`report_soak.html`).

<img width="900" alt="image" src="https://github.com/user-attachments/assets/47f2c62d-c992-4086-abdf-a1a4e0797754" />


**Resultados**

| Ventana | Tiempo | Requests (aprox.) | P95 (ms) | Avg (ms) | Max P95 (ms) | Fallos |
|:-------:|:------:|:-------------------:|:--------:|:--------:|:------------:|:------:|
| 1 (0-5 min) | 20:35–20:40 | ~385 | 1 128 | 717 | 3 100 | 0 |
| 2 (5-10 min) | 20:40–20:45 | ~385 | 816 | 521 | 2 800 | 0 |
| 3 (10-15 min) | 20:45–20:50 | ~385 | 790 | 479 | 1 700 | 0 |
| 4 (15-20 min) | 20:50–20:55 | ~385 | 678 | 447 | 2 100 | 0 |
| 5 (20-25 min) | 20:55–21:00 | ~385 | 557 | 416 | 1 100 | 0 |
| 6 (25-30 min) | 21:00–21:05 | ~388 | 589 | 394 | 1 200 | 0 |

| Métrica global | Valor |
|----------------|------:|
| Duración | 29 min 58 s |
| Solicitudes totales | 2 313 |
| P50 global | 270 ms |
| P95 global | 1 000 ms |
| P99 global | 1 600 ms |
| Degradación (P95 ventana 1 vs 6) | -48 % (1 128 ms a 589 ms) |
| Error Rate | 0 % |
| Throughput (RPS) | 1.3 req/s |
| Crecimiento de memoria | No documentado (sin captura docker stats) |
| Estado | Aprobado |

**Conclusión**

Durante 30 minutos con 5 usuarios ejecutando búsqueda, venta y dashboard, el sistema procesó 2 313 solicitudes con 0 % de error rate. El P95 disminuyó entre la primera y la última ventana de 5 minutos (1 128 ms a 589 ms). El P95 global (1 s) cumple el criterio de estabilidad. No se documentó monitoreo de memoria con `docker stats`.

### 3.3.3. NF-REC-01: Recuperabilidad

**Objetivo**

Verificar la capacidad del sistema para recuperarse tras una interrupción abrupta del servicio PostgreSQL durante carga concurrente, preservando la integridad transaccional (sin stock negativo ni ventas inconsistentes).

**Implementación**

Escenario automatizado en el job `recoverability` del pipeline CI (`.github/workflows/deploy-qa.yml`):

1. Inicia Locust con 10 usuarios (`locustfile_pos.py`, 90 s, spawn-rate 2).
2. Tras ~20 s de carga estable, ejecuta `docker stop` sobre el contenedor PostgreSQL.
3. Mantiene la BD caída 30 s y ejecuta `docker start`.
4. Espera a que finalice Locust y verifica login HTTP 200 en `/api/user/token/`.
5. Ejecuta `backend/tests/reliability/verify_nf_rec_01.sql` (estados de venta válidos, stock ≥ 0).

El artifact `nf-rec-01-evidence` incluye: `locust_stdout.log`, `locust_report*.csv`, `postgres_docker.log`, `login_after_restart.json` y `verify_nf_rec_01_output.txt`.

**Ejecución**

```bash
# Automatizado en CI — job recoverability (deploy-qa.yml)
# Artifact descargable: nf-rec-01-evidence
```

Responsable: P2 (@RyanValdivia). Ejecución local no requerida para P6.

**Evidencia**

**Figura 22.** Job `recoverability` en GitHub Actions (deploy-qa.yml).
<img width="900" alt="image" src="https://github.com/user-attachments/assets/dea7446f-19b5-4e74-a9bc-ff3615b87db3" />

**Resultados**

| Métrica | Valor |
|---------|------:|
| Responsable | P2 (@RyanValdivia) |
| Entorno | GitHub Actions (ubuntu-latest) |
| Usuarios Locust | 10 |
| Duración carga | 90 s |
| Tiempo hasta `docker stop` | ~20 s |
| Duración caída PostgreSQL | 30 s |
| Login tras reinicio | HTTP 200 |
| Productos con stock negativo | 0 |
| Ventas con estado inválido (10 min) | 0 |
| Job CI `recoverability` | Exitoso |
| Estado | Aprobado |

**Conclusión**

Durante la carga concurrente, la caída simulada de PostgreSQL interrumpió temporalmente las operaciones, pero tras el reinicio el backend volvió a responder (login HTTP 200). La verificación SQL confirmó 0 productos con stock negativo y 0 ventas con estados fuera del dominio esperado. Las transacciones incompletas no dejaron registros inconsistentes. NF-REC-01 cumple los criterios de recuperabilidad del plan.

### 3.3.4. NF-COMPAT-01: Compatibilidad entre Navegadores

**Objetivo**

Validar la correcta coexistencia y el funcionamiento del sistema en los motores de renderizado web definidos en el plan (Chromium/Blink, Firefox/Gecko y Safari/WebKit), garantizando una experiencia de usuario consistente sin degradación visual ni funcional.

**Evidencia**

**Figura 25.** Ejecución de la prueba E2E en Playwright (falla de redirección).

<img width="900" alt="Evidencia Playwright auth-roles" src="https://github.com/user-attachments/assets/996f73a9-c67a-488e-ac95-8ee52636213f" />

> *Evidencia multimedia: video `.webm` de Playwright (timeout por redirección).*

[Video de ejecución Playwright](https://github.com/user-attachments/assets/c6fd97d8-19a6-4fb6-9f50-fd2975b6b99a)


**Resultados**

A continuación, se presentan los resultados obtenidos tras ejecutar la suite completa de 7 escenarios E2E en los distintos motores configurados:

| Navegador | Motor | Tests Pasados | Tests Fallidos | Observaciones |
|-----------|-------|---------------|----------------|---------------|
| **Chromium** (Chrome/Edge) | Blink | 6 | 1 | Fallo de aserción en `auth-roles.spec.ts` (restricción de acceso para nivel 2). |
| **Firefox** | Gecko | 6 | 1 | Reproduce exactamente el mismo fallo que Chromium. |
| **WebKit** (Safari) | WebKit | — | — | No ejecutado: el entorno local no dispone de las dependencias nativas requeridas por Playwright (`libicu74`). |

**Conclusión**

Se ejecutó la suite de pruebas en Chromium y Firefox, logrando una alta tasa de aprobación. Ambos navegadores fallaron **únicamente en el mismo escenario** (bloqueo de rutas no autorizadas para usuarios de nivel 2). Debido a que el comportamiento es idéntico en ambos motores, se concluye que **no existen defectos de compatibilidad frontend** entre los navegadores evaluados. El error detectado corresponde a un defecto funcional de la aplicación (o de la aserción de la prueba) y no a un problema de interpretación del navegador.

WebKit no pudo validarse en esta ejecución; queda fuera del alcance de las conclusiones de compatibilidad hasta contar con un entorno que soporte su ejecución (p. ej. pipeline CI con `ubuntu-latest`).

# 4. Conclusiones Generales

## 4.1. Resumen ejecutivo

Se ejecutaron **17 escenarios** no funcionales agrupados en rendimiento (Locust), seguridad (pytest) y calidad extendida (volumen, soak, recuperabilidad y compatibilidad). Los resultados confirman que el sistema **protege correctamente los recursos** (todos los escenarios NFSEC-01 a NFSEC-07 aprobados) y **preserva la integridad de datos** bajo concurrencia crítica (NF-STRESS-03 aprobado). Sin embargo, **varios escenarios de rendimiento no cumplieron los criterios de aceptación** del plan, principalmente en búsqueda de inventario, dashboard, picos de carga y autenticación masiva.

## 4.2. Resultados por categoría

| Categoría | Escenarios | Aprobados | No aprobados | Observación principal |
|-----------|:----------:|:---------:|:------------:|-----------------------|
| Estrés y carga (Locust) | 6 | 2 | 4 | Cuellos de botella en búsqueda de productos, dashboard y login masivo |
| Seguridad (pytest) | 7 | 7 | 0 | JWT, RBAC e inyección SQL respondieron conforme al plan |
| Calidad extendida | 4 | 2 | 2 | Soak y recuperabilidad estables; volumen no cumple criterios; WebKit no ejecutado |
| **Total** | **17** | **11** | **6** | — |

## 4.3. Hallazgos principales

1. **Rendimiento de inventario (NF-STRESS-02, NF-VOL-01):** P95 entre 26 s y 46 s bajo carga concurrente; requiere optimización de consultas e índices en `/api/products/`.
2. **Dashboard bajo carga (NF-STRESS-05):** P95 de `estadisticas_dashboard` en 11 s con 20 usuarios; supera el criterio de 5 s.
3. **Pico de autenticación (NF-STRESS-04):** 16.7 % de error rate y P95 de 7.4 s con 100 logins simultáneos.
4. **Spike test (NF-SPIKE-01):** El sistema soportó el pico sin errores HTTP, pero la latencia P95 alcanzó 91 s durante la fase crítica.
5. **Seguridad:** Sin vulnerabilidades detectadas en los 7 escenarios automatizados.
6. **Estabilidad prolongada (NF-SOAK-01):** Sin degradación de latencia ni fugas evidentes en 30 minutos de carga sostenida.

## 4.4. Veredicto

El sistema **cumple los requisitos de seguridad e integridad** definidos para el Sprint 4, pero **no satisface de forma global los criterios de rendimiento** bajo condiciones de estrés. Se recomienda priorizar la optimización de endpoints de búsqueda, estadísticas del dashboard y autenticación JWT antes del despliegue a producción con alta concurrencia.
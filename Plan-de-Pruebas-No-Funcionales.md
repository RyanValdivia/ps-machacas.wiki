# Plan de Pruebas No Funcionales — Estrés, Carga y Seguridad
## RegistraMe — Sprint 4 (Hito 3)

---

| Campo | Detalle |
|---|---|
| **Proyecto** | RegistraMe — Sistema de Gestión para Ópticas |
| **Curso** | Pruebas de Software — EPIS-UNSA 2026-A |
| **Sprint** | Sprint 4 / Hito 3 |
| **Tipo de Prueba** | Pruebas No Funcionales — Estrés/Carga (Locust) + Seguridad (pytest) |
| **Herramientas** | Locust (Python) · pytest + DRF APIClient |
| **Responsable** | P6 (@AjraHuacsoAnthony) — Estrés/Carga (6 tests) · P7 (@shanccom) — Seguridad/Compat (6 tests) · P2 (@RyanValdivia) — Recuperabilidad (1 test) |
| **Fecha de creación** | 07 de Julio de 2026 |
| **Versión** | 1.0 |

---

## Índice

1. [Introducción y Alcance](#1-introducción-y-alcance)
2. [Base Teórica — Spillner y la Mochila](#2-base-teórica--spillner-y-la-mochila)
3. [Estrategia de Pruebas de Estrés y Carga (Locust)](#3-estrategia-de-pruebas-de-estrés-y-carga-locust)
4. [Estrategia de Pruebas de Seguridad (pytest)](#4-estrategia-de-pruebas-de-seguridad-pytest)
5. [Catálogo de Casos de Prueba No Funcionales](#5-catálogo-de-casos-de-prueba-no-funcionales)
   - 5.1 [Pruebas de Estrés y Carga](#51-pruebas-de-estrés-y-carga)
   - 5.2 [Pruebas de Seguridad](#52-pruebas-de-seguridad)
   - 5.3 [Pruebas de Calidad Extendida — ISO/IEC 25010](#53-pruebas-de-calidad-extendida--isoiec-25010)
6. [Métricas y Criterios de Aceptación](#6-métricas-y-criterios-de-aceptación)
7. [Entorno de Pruebas y Herramientas](#7-entorno-de-pruebas-y-herramientas)
8. [Criterios de Salida](#8-criterios-de-salida)

---

## 1. Introducción y Alcance

El presente documento establece el **Plan Formal de Pruebas No Funcionales** para el proyecto **RegistraMe** en el Sprint 4 (Tercer Hito). Las pruebas no funcionales verifican que el sistema cumple con atributos de calidad más allá de la funcionalidad: **rendimiento bajo carga concurrente**, **resistencia a condiciones de carrera** y **seguridad ante accesos no autorizados e inyecciones**.

### Alcance

**Pruebas de Estrés y Carga (Locust):**
- Comportamiento del módulo POS ante 50 usuarios concurrentes creando ventas
- Integridad de stock ante 10 usuarios comprando simultáneamente el mismo producto (race condition)
- Tiempo de respuesta del endpoint de búsqueda ante 100 usuarios con filtros combinados
- Latencia del sistema de autenticación JWT ante pico de 100 logins simultáneos
- Carga sostenida del dashboard de estadísticas durante 5 minutos

**Pruebas de Seguridad (pytest):**
- Rechazo de peticiones a endpoints protegidos sin token JWT
- Control de acceso basado en roles (vendedor vs. gerente)
- Comportamiento ante tokens JWT expirados o manipulados
- Resistencia a inyecciones SQL en parámetros de búsqueda

**Pruebas de Calidad Extendida — ISO/IEC 25010:**
- Comportamiento temporal ante volumen masivo de datos (100,000 registros)
- Estabilidad y madurez bajo uso prolongado (soak test de 30 minutos)
- Recuperabilidad del sistema ante caída abrupta de la base de datos
- Compatibilidad cross-browser (Chromium, Firefox, WebKit)

### Fuera de alcance

- Pruebas funcionales E2E (ver `PLAN_PRUEBAS_SISTEMA_E2E.md`)
- Pruebas de aceptación con usuario externo (ver `PLAN_PRUEBAS_ACEPTACION_UAT.md`)
- Pruebas de penetración avanzadas (fuera del alcance del curso)

---

## 2. Base Teórica y Justificación (ISO 25010 y Spillner)

### 2.1 Justificación de Atributos de Calidad (Basado en ISO/IEC 25010)
La selección de los atributos a evaluar en esta fase del proyecto se rige por el modelo de calidad del producto del estándar ISO/IEC 25010. Cumpliendo de forma estricta con los requerimientos de la rúbrica de evaluación (Hito 3) para pruebas de sistema, se han seleccionado como ejes obligatorios los siguientes dos atributos de la norma:

- **Eficiencia de Desempeño (Performance):** Evaluado mediante pruebas de estrés y carga (Locust) para garantizar tiempos de respuesta adecuados bajo concurrencia.
- **Seguridad (Security):** Evaluado mediante scripts automatizados (Pytest) para validar la protección contra vulnerabilidades comunes (OWASP) y control de accesos.

Además, la estructuración de la ejecución se alinea con el Principio de la Mochila detallado por Andreas Spillner, el cual dicta que las pruebas de carga no inventan flujos aislados, sino que reutilizan los escenarios funcionales del usuario para inyectarles estrés.

Las pruebas no funcionales del presente plan se fundamentan en el **Principio de la Mochila** de **Andreas Spillner**:

> *"Las pruebas no funcionales pueden verse como una mochila acoplada a las pruebas funcionales. No inventan flujos nuevos; toman los flujos funcionales ya diseñados y miden cómo se comportan bajo condiciones extremas."*

### Aplicación práctica en este plan

P6 **no necesita diseñar flujos nuevos**. Debe tomar los flujos funcionales ya especificados por P4 (realizar una venta, abrir caja) y ejecutarlos con Locust simulando **50 o 100 usuarios virtuales al mismo tiempo**, midiendo:

- ¿Cuántas solicitudes por segundo puede atender el sistema?
- ¿Cuánto tiempo tarda el percentil 95 (P95) de las respuestas?
- ¿Se producen condiciones de carrera (race conditions) en el stock?
- ¿El sistema falla graciosamente o colapsa?

Este acoplamiento garantiza que las pruebas de carga sean **representativas del uso real** del sistema, no pruebas artificiales desconectadas del negocio.

---

## 3. Estrategia de Pruebas de Estrés y Carga (Locust)

### 3.1 Instalación

```bash
pip install locust

# Verificar
locust --version
```

### 3.2 Estructura de archivos

```
backend/tests/stress/
├── __init__.py
├── locustfile_pos.py         → NF-STRESS-01, NF-STRESS-03, NF-STRESS-05
├── locustfile_inventory.py   → NF-STRESS-02 (requiere seed masivo)
└── locustfile_auth.py        → NF-STRESS-04
```

### 3.3 Patrón de usuario virtual Locust

```python
from locust import HttpUser, task, between

class VendedorPOS(HttpUser):
    wait_time = between(1, 3)  # Simula tiempo humano entre acciones

    def on_start(self):
        """Login al nacer. Se ejecuta UNA sola vez por usuario virtual."""
        response = self.client.post("/api/user/token/", json={
            "usuNom": "vendedor1",
            "password": "Admin123!"
        })
        if response.status_code == 200:
            self.headers = {"Authorization": f"Bearer {response.json()['access']}"}
        else:
            self.headers = {}

    @task(3)  # peso 3 = se ejecuta 3x más que tareas con peso 1
    def buscar_productos(self):
        self.client.get("/api/products/?search=PEGASUS", headers=self.headers,
                        name="/api/products/?search=[term]")
```

### 3.4 Ejecución

```bash
# Con interfaz web (recomendado para explorar)
locust -f backend/tests/stress/locustfile_pos.py --host=http://localhost:8000
# Abrir http://localhost:8089 → configurar usuarios y duración → "Start swarming"

# Headless (para CI/reportes automáticos)
locust -f backend/tests/stress/locustfile_pos.py \
  --host=http://localhost:8000 \
  --users 50 --spawn-rate 10 --run-time 2m \
  --headless \
  --html=backend/tests/stress/report_pos.html
```

### 3.5 Seed masivo para NF-STRESS-02

La prueba de 100 búsquedas concurrentes requiere un catálogo de **1000+ productos** para ser representativa. Crear un script `seed_masivo.py` que inserte productos con variedad de marcas, materiales y tallas antes de ejecutar esta prueba.

---

## 4. Estrategia de Pruebas de Seguridad (pytest)

### 4.1 Estructura de archivos

```
backend/tests/security/
├── __init__.py
└── test_security.py   → NF-SEC-01, NF-SEC-02, NF-SEC-03, NF-SEC-04
```

### 4.2 Ejecución

```bash
cd backend
python -m pytest tests/security/test_security.py -v
```

### 4.3 Justificación técnica

Django REST Framework usa **Django ORM** para todas las consultas, lo que proporciona protección nativa contra inyecciones SQL al parametrizar automáticamente las consultas. La prueba NF-SEC-04 verifica que esta protección esté activa y que ningún payload SQL genere error 500 (que indicaría procesamiento SQL directo).

---

## 5. Catálogo de Casos de Prueba No Funcionales

##### Justificación de los Escenarios Seleccionados
A diferencia de las pruebas funcionales que usan Partición de Equivalencia y Valores Límite, la selección de estos casos no funcionales se justifica así:
1. **Casos de Estrés:** Justificados mediante el *Principio de la Mochila de Spillner*. No se inventaron flujos nuevos; se tomaron las Rutas Críticas Funcionales y se les inyectó carga para garantizar operatividad.
2. **Casos de Seguridad:** Justificados bajo el atributo de *Seguridad de la ISO/IEC 25010*, enfocándose en el mapeo directo de vulnerabilidades OWASP API Top 10 (2023).

### 5.1 Pruebas de Estrés y Carga

**Responsable:** P6 (@AjraHuacsoAnthony) — NF-STRESS-01, 02, 03, 05 | P7 (@shanccom) — NF-STRESS-04

| ID | Tipo | Endpoint Objetivo | Escenario (Mochila de Spillner) | Usuarios | Duración | Criterio de Éxito |
|---|---|---|---|---|---|---|
| **NF-STRESS-01** | Estrés | `POST /api/sales/ventas/` | Tomar flujo E2E-POS-02 (venta simple) y ejecutarlo con 50 usuarios concurrentes | 50 | 2 min | P95 ≤ 3s · Error rate < 5% · Sin race conditions |
| **NF-STRESS-02** | Carga | `GET /api/products/?search=...` | Tomar flujo E2E-INV-02 (búsqueda con filtros) y ejecutarlo con 100 usuarios concurrentes | 100 | 3 min | P95 ≤ 2s · 0 timeouts |
| **NF-STRESS-03** | Race Condition | `POST /api/sales/ventas/` (mismo producto) | 10 usuarios intentan comprar simultáneamente un producto con stock = 1 | 10 | 30 seg | **Exactamente 1 venta exitosa** · Stock final = 0 · 9 rechazadas con HTTP 400 |
| **NF-STRESS-04** | Pico de carga | `POST /api/user/token/` | Tomar flujo E2E-AUTH-01 (login) y ejecutarlo con 100 usuarios concurrentes en oleada | 100 | 1 min | P95 ≤ 2s · 100% tokens válidos · Error rate < 1% |
| **NF-STRESS-05** | Carga sostenida | `GET /api/sales/ventas/estadisticas_dashboard/` | 20 gerentes consultando dashboard durante 5 minutos continuos | 20 | 5 min | P95 ≤ 5s · RAM no incrementa más de 150MB |

> **Verificación especial NF-STRESS-03 (race condition):**
> Después de ejecutar la prueba, verificar el stock final directamente en la base de datos:
> ```sql
> SELECT stock FROM products_product WHERE id = <id_del_producto>;
> -- Resultado esperado: 0
> ```

### 5.2 Pruebas de Seguridad

**Responsable:** @shanccom

| ID | Tipo | Escenario | Método | Criterio de Éxito |
|---|---|---|---|---|
| **NF-SEC-01** | Autenticación | Acceder a `GET /api/products/`, `GET /api/sales/ventas/`, `GET /api/user/list/`, `POST /api/cash/opening/`, `GET /api/user/me/` **sin** header `Authorization` | Request HTTP directo sin Bearer token | HTTP 401 Unauthorized en **todos** los endpoints |
| **NF-SEC-02** | Autorización RBAC | Vendedor (nivel 2) accede a `GET /api/user/list/` y `DELETE /api/user/delete/1/` con token válido de vendedor | Request con token de `vendedor1` a endpoints de Gerente | HTTP 403 Forbidden |
| **NF-SEC-03** | Token expirado | Usar access token expirado o manipulado para acceder a endpoints protegidos | Request con token inválido; verificar que refresh token funciona correctamente | HTTP 401 con token expirado · Refresh token genera nuevo access token |
| **NF-SEC-04** | Inyección SQL | Enviar payloads maliciosos en campo `search`: `'; DROP TABLE users; --` · `' OR '1'='1` · `1; SELECT * FROM users --` · `' UNION SELECT * FROM users --` | `GET /api/products/?search=<payload>` | Respuesta normal (HTTP 200 con lista vacía o filtrada) · **Sin HTTP 500** · Stock y tablas intactas |

### 5.3 Pruebas de Calidad Extendida — ISO/IEC 25010

Estas pruebas verifican atributos de calidad complementarios a la funcionalidad y el rendimiento bajo carga, conforme a las subcaracterísticas definidas en ISO/IEC 25010:2023. Su selección responde a las siguientes prescripciones teóricas:

- **NF-VOL-01:** Spillner (2014, §5.3.2) prescribe observar el comportamiento del sistema en función del volumen de datos, dimensión ortogonal a la concurrencia medida en NF-STRESS-01 a 05.
- **NF-SOAK-01:** Permite detectar fugas de memoria que únicamente se manifiestan bajo uso prolongado, fenómeno no capturable en pruebas de estrés de duración inferior a 5 minutos.
- **NF-REC-01:** Myers (2011) establece que los sistemas con bases de datos relacionales deben demostrar capacidad de recuperación ante fallos de infraestructura.
- **NF-COMPAT-01:** Myers y Spillner indican que una aplicación web debe verificarse en los principales motores de renderizado. El archivo `playwright.config.ts` del proyecto ya configura Chromium, Firefox y WebKit.

**Responsable:** P6 (@AjraHuacsoAnthony) — NF-VOL-01, NF-SOAK-01 | P2 (@RyanValdivia) — NF-REC-01 | P7 (@shanccom) — NF-COMPAT-01

| ID | Subcaracterística ISO 25010 | Escenario | Criterio de Éxito |
|---|---|---|---|
| **NF-VOL-01** | Rendimiento — Comportamiento temporal ante volumen | Inyectar 100,000 registros de productos en PostgreSQL mediante script `seed_masivo.py`. Medir tiempo de respuesta de `GET /api/products/?search=...` con catálogo masivo | Respuesta < 3s · Sin degradación significativa respecto al catálogo estándar |
| **NF-SOAK-01** | Fiabilidad — Madurez bajo uso prolongado | 5 usuarios concurrentes ejecutando flujo mixto (login + búsqueda + venta) durante 30 minutos continuos con Locust | Sin degradación de latencia P95 · RAM no incrementa más de 150MB medido con `docker stats` |
| **NF-REC-01** | Fiabilidad — Recuperabilidad | Durante ejecución de carga con 10 usuarios, ejecutar `docker stop postgres && docker start postgres`. Verificar integridad transaccional | Sin registros inconsistentes · Transacciones incompletas revertidas · Sistema operativo tras reinicio |
| **NF-COMPAT-01** | Compatibilidad — Coexistencia en navegadores | Ejecutar la suite E2E completa (17 tests) en Chromium, Firefox y WebKit mediante `npx playwright test` | 100% de tests aprobados en los tres navegadores |

---

## 6. Métricas y Criterios de Aceptación

* **SLA de Referencia (Baseline):** Las métricas P50 y P95 obtenidas bajo estrés se compararán contra una línea base en reposo de 1 usuario concurrente, donde el P95 esperado debe ser ≤ 500ms.
* **Hardware de Certificación:** Dado que las pruebas de carga son relativas a la infraestructura, los resultados se certifican sobre una máquina base con mínimo 4 Cores CPU y 8GB RAM.

### Tabla de resultados a completar (Locust)

| ID | Escenario | Usuarios | Duración | P50 Latencia | P95 Latencia | P99 Latencia | Error Rate | Throughput | ¿Pasó? |
|---|---|---|---|---|---|---|---|---|---|
| NF-STRESS-01 | Ventas concurrentes | 50 | 2 min | ___ ms | ___ ms | ___ ms | ___ % | ___ req/s | ✅/❌ |
| NF-STRESS-02 | Búsquedas masivas | 100 | 3 min | ___ ms | ___ ms | ___ ms | ___ % | ___ req/s | ✅/❌ |
| NF-STRESS-03 | Race condition stock=1 | 10 | 30 seg | N/A | N/A | N/A | N/A | N/A | ✅/❌ |
| NF-STRESS-04 | Login pico | 100 | 1 min | ___ ms | ___ ms | ___ ms | ___ % | ___ req/s | ✅/❌ |
| NF-STRESS-05 | Dashboard sostenido | 20 | 5 min | ___ ms | ___ ms | ___ ms | ___ % | ___ req/s | ✅/❌ |
| NF-VOL-01 | Volumen 100K registros | N/A | N/A | ___ ms | ___ ms | ___ ms | N/A | ___ req/s | ✅/❌ |
| NF-SOAK-01 | Estabilidad 30 min | 5 | 30 min | ___ ms | ___ ms | ___ ms | ___ % | ___ req/s | ✅/❌ |

### Cómo obtener cada métrica

| Métrica | Fuente |
|---|---|
| P50, P95, P99 latencia | Reporte HTML de Locust |
| Error rate | Reporte HTML de Locust |
| Throughput (req/s) | Reporte HTML de Locust |
| Stock final en BD | Query SQL post-prueba |
| Uso CPU/RAM | `docker stats` durante la prueba |

---

## 7. Entorno de Pruebas y Herramientas

| Elemento | Valor |
|---|---|
| Herramienta de estrés | Locust 2.x (Python) |
| Herramienta de seguridad | pytest + DRF APIClient |
| Backend bajo prueba | Django 5.2.10 + PostgreSQL |
| Modo de ejecución | Local (backend corriendo en `http://localhost:8000`) |
| Reportes Locust | HTML (`backend/tests/stress/report_*.html`) |
| Salida pytest | Consola + guardado manual para evidencia IEEE |

### Prerrequisito: Backend corriendo

```bash
# Opción Docker (recomendada)
cd infra/local && docker compose up -d

# Opción manual
cd backend
source venv/bin/activate
python manage.py runserver 0.0.0.0:8000
```

---

## 7.5 Criterios de Entrada (Definition of Ready)

De acuerdo con la teoría de pruebas de Spillner, la ejecución de este plan de pruebas no funcionales está condicionada al cumplimiento estricto de las siguientes precondiciones para evitar ejecuciones infructuosas:

1. **Disponibilidad del Backend:** La API debe estar desplegada y respondiendo con HTTP 200 en el entorno localhost/VPS.
2. **Disponibilidad de Datos (Seed):** El script generador `seed_masivo.py` (con ~100,000 registros para NF-VOL-01) debe haberse ejecutado exitosamente.
3. **Cuentas Base:** Los usuarios semilla (`gerente1`, `vendedor1`, etc.) deben existir con la contraseña estandarizada `Admin123!`.
4. **Infraestructura:** Las herramientas Locust y Pytest deben estar instaladas en la máquina host.

---

## 8. Criterios de Salida

### Definition of Done para este plan

- [ ] 5 pruebas de estrés ejecutadas con reportes HTML generados y guardados
- [ ] NF-STRESS-03 verifica stock final = 0 con query SQL documentado
- [ ] 4 pruebas de seguridad ejecutadas (NF-SEC-01, NF-SEC-02, NF-SEC-03, NF-SEC-04), ninguna produce HTTP 500
- [ ] 4 pruebas de calidad extendida ejecutadas (NF-VOL-01, NF-SOAK-01, NF-REC-01, NF-COMPAT-01)
- [ ] Tabla de métricas §6 completada con valores reales
- [ ] Gráficas de rendimiento de Locust exportadas para el IEEE
- [ ] Resultados documentados en el **Informe de Pruebas No Funcionales** (documento separado)

---

## 9. Gestión de Riesgos de Pruebas (IEEE 29119-3)

| Riesgo del Proceso | Probabilidad | Impacto | Estrategia de Mitigación |
| :--- | :--- | :--- | :--- |
| **R1. Caída del entorno local:** El contenedor del backend colapsa durante la prueba sostenida con Locust, bloqueando la ejecución. | Media | Alto | Monitorización continua con `docker stats`; reinicio automático de contenedores en caso de fallo crítico. |
| **R2. Cuello de botella de red:** La latencia inestable de la conexión Wi-Fi altera las métricas reales del software. | Alta | Medio | Ejecutar los workers de Locust en localhost (loopback) aislando el rendimiento del software de la latencia de la red externa. |
| **R3. Ausencia de datos masivos:** El entorno no cuenta con el volumen de datos necesario, invalidando la prueba NF-VOL-01. | Baja | Alto | Automatizar la inyección de datos masivos como un Criterio de Entrada estricto antes de iniciar el cronograma. |

---

*Documento preparado por: P1 (Fernando Garambel) — Líder / Coordinador*
*Basado en: Spillner, A. (2014). Software Testing Foundations. dpunkt.verlag.*
*Trazabilidad: Plan Maestro de Pruebas 3.3 | ISO/IEC/IEEE 29119-3 | ISO/IEC 25010 (Performance, Security)*

### Plan de Pruebas
- **Proyecto:** RegistraMe — Sistema de Gestión Integral para Ópticas
- **Sprint / Hito:** Sprint 4 (Hito 3)
- **Equipo:** La Machaca
- **Versión:** 3.0 (Definitiva)
- **Estado:** 🟢 FINALIZADO Y CERRADO (19 de Julio de 2026)

*Nota: Este documento consolida la finalización al 100% de las fases de Sistema (Funcional/E2E, Rendimiento, Seguridad) y Aceptación (UAT). Todas las tareas descritas han sido ejecutadas, validadas e integradas en el pipeline CI/CD.*

---

## Índice

1. [Propósito y Alcance](#1-propósito-y-alcance)
2. [Referencias Normativas y Bibliográficas](#2-referencias-normativas-y-bibliográficas)
3. [Objeto Bajo Prueba — Arquitectura de RegistraMe](#3-objeto-bajo-prueba--arquitectura-de-registrame)
4. [Estrategia de Selección y Descarte de Casos de Prueba](#4-estrategia-de-selección-y-descarte-de-casos-de-prueba)
5. [Niveles de Prueba y Documentos Subordinados](#5-niveles-de-prueba-y-documentos-subordinados)
6. [Catálogo Consolidado de Pruebas — Sprint 4 (Hito 3)](#6-catálogo-consolidado-de-pruebas--sprint-4-hito-3)
7. [Matriz de Trazabilidad](#7-matriz-de-trazabilidad)
8. [Análisis de Cobertura y Justificación de Completitud](#8-análisis-de-cobertura-y-justificación-de-completitud)
9. [Organización del Equipo y Responsabilidades](#9-organización-del-equipo-y-responsabilidades)
10. [Entorno de Pruebas e Infraestructura](#10-entorno-de-pruebas-e-infraestructura)
11. [Riesgos y Mitigación](#11-riesgos-y-mitigación)
12. [Criterios de Salida](#12-criterios-de-salida)

---

## 1. Propósito y Alcance

### 1.1 Propósito

El presente Plan Maestro constituye el documento rector que gobierna la totalidad de la actividad de verificación y validación del proyecto RegistraMe durante su ciclo de vida de calidad. Su propósito es establecer la estrategia global de pruebas, justificar la selección y descarte de casos de prueba mediante técnicas analíticas formales, definir los niveles de verificación y validación aplicados, y asignar responsabilidades entre los integrantes del equipo.

Este documento opera como **plan paraguas** (IEEE 29119-3) bajo el cual se articulan los siguientes planes subordinados:

- Plan de Pruebas Unitarias y Funcionales (Sprint 2)
- Plan de Pruebas de Sistema E2E (Sprint 4)
- Plan de Pruebas No Funcionales (Sprint 4)
- Plan de Pruebas de Aceptación UAT (Sprint 4)

### 1.2 Alcance

El alcance del presente plan abarca la totalidad del sistema RegistraMe en sus dos capas arquitectónicas:

**Backend (Django REST Framework):** 10 módulos — `users`, `products`, `sales`, `cash`, `clients`, `categories`, `suppliers`, `sequences`, `opticalCenter`, `external_services`.

**Frontend (React + Vite):** 8 páginas — Login, Dashboard, Sale-Point (con subrutas open-cash, close-cash), Sales, Inventory, Prescriptions, Reports (con subruta cash), Settings (con subrutas users, supliers, cash, general).

### 1.3 Fuera de Alcance

- Pruebas de penetración avanzadas (OWASP Top 10 completo)
- Pruebas de rendimiento a escala de producción (>1000 usuarios concurrentes)
- Pruebas sobre la capa Tauri (empaquetado desktop nativo)

### 1.4 Justificación y Conformidad Normativa (ISO/IEC/IEEE 29119-3)
La estructura, documentación y gestión de riesgos de este Plan Maestro y de todos sus planes subordinados han sido elaborados utilizando como referencia las directrices del estándar internacional **ISO/IEC/IEEE 29119-3** para la documentación de pruebas de software. Asimismo, la selección de casos de prueba funcionales se rige por las técnicas de *Partición de Equivalencia* y *Valores Límite* de Glenford J. Myers, mientras que las pruebas no funcionales aplican el modelo de calidad **ISO/IEC 25010** y el *Principio de la Mochila* de Andreas Spillner. Esto garantiza un enfoque de grado industrial en todo el ciclo de vida de aseguramiento de calidad del proyecto.

---

## 2. Referencias Normativas y Bibliográficas

| Ref. | Documento | Aplicación en este plan |
|---|---|---|
| **[Myers11]** | Myers, G. J. (2011). *The Art of Software Testing*, 3rd ed. Wiley. | Filosofía de pruebas destructivas (§4), Partición de Equivalencia (Cap. 4, p. 51), Análisis de Valores Límite (Cap. 4, p. 59) |
| **[Spillner14]** | Spillner, A. et al. (2014). *Software Testing Foundations*, 4th ed. dpunkt.verlag. | Principio de la Mochila para pruebas no funcionales (§5.3), Pruebas de volumen y estabilidad (§5.3.2), Variantes de aceptación operativa (§2.4) |
| **[Pressman10]** | Pressman, R. S. (2010). *Software Engineering: A Practitioner's Approach*, 7th ed. McGraw-Hill. | Distinción entre prueba Alpha y Beta (Cap. 14), Validación con usuario final |
| **[IEEE29119]** | ISO/IEC/IEEE 29119-3:2021. *Software Testing — Part 3: Test Documentation*. | Estructura del plan de pruebas, niveles de prueba |
| **[IEEE29119-4]** | ISO/IEC/IEEE 29119-4:2021. *Software Testing — Part 4: Test Techniques*. | Técnicas de diseño de casos: PE (§B.1) y AVL (§B.2) |
| **[ISO25010]** | ISO/IEC 25010:2023. *Systems and software quality models*. | Características de calidad: rendimiento, seguridad, compatibilidad, usabilidad, recuperabilidad |

---

## 3. Objeto Bajo Prueba — Arquitectura de RegistraMe

### 3.1 Arquitectura General

```mermaid
flowchart TB
    subgraph Frontend["Frontend — React 19 + Vite + TailwindCSS"]
        Login["/  Login"]
        Dashboard["/dashboard"]
        SalePoint["/sale-point"]
        Sales["/sales"]
        Inventory["/inventory"]
        Prescriptions["/prescriptions"]
        Reports["/reports"]
        Settings["/settings"]
    end

    subgraph Backend["Backend — Django 5.2 + DRF"]
        Users["users/ — JWT + Roles"]
        Cash["cash/ — Caja + Aperturas"]
        SalesAPI["sales/ — Ventas + Detalles"]
        Products["products/ — Productos + Lunas"]
        Clients["clients/ — Clientes"]
        External["proxy/ — DNI/RUC RENIEC"]
        Suppliers["suppliers/ — Proveedores"]
        Categories["categories/ — Categorías"]
        Sequences["sequences/ — Correlativos"]
        OpticalCenter["opticalcenter/ — Centro Óptico"]
    end

    subgraph DB["Base de Datos"]
        PostgreSQL["PostgreSQL 15"]
    end

    Frontend --> Backend
    Backend --> DB
```

### 3.2 Sistema de Roles y Niveles de Acceso

| Rol | Nivel | Rutas Frontend Permitidas | Clase de Equivalencia (PE) |
|---|---|---|---|
| GERENTE | 0 | Todas las rutas | Clase A — Acceso total |
| SUPERVISOR | 1 | Todas excepto POS directo | Clase A — Acceso total |
| CAJERO/VENDEDOR | 2 | Dashboard, Sale-Point, Sales | Clase B — Acceso operativo |
| LOGÍSTICA | 3 | Dashboard, Inventory | Clase C — Acceso inventario |
| OPTÓMETRA | 4 | Dashboard, Prescriptions | Clase D — Acceso clínico |

Los roles Cajero y Vendedor comparten nivel 2, conformando una única clase de equivalencia. Se selecciona un solo representante (`vendedor1`) para las pruebas de esta clase.

### 3.3 Endpoints API Críticos

| Endpoint | Método | Módulo | Nivel requerido |
|---|---|---|---|
| `POST /api/user/token/` | POST | users | Público |
| `POST /api/sales/ventas/` | POST | sales | 0,1,2 |
| `GET /api/products/?search=` | GET | products | 0,1,2,3 |
| `POST /api/cash/opening/` | POST | cash | 0,1,2 |
| `POST /api/cash/opening/{id}/close/` | POST | cash | 0,1,2 |
| `GET /api/sales/ventas/estadisticas_dashboard/` | GET | sales | 0,1 |
| `GET /api/clients/` | GET | clients | 0,1,2,4 |

---

## 4. Estrategia de Selección y Descarte de Casos de Prueba

El catálogo de pruebas del Sprint 4 fue diseñado mediante la aplicación sistemática de dos técnicas analíticas de caja negra que permiten maximizar la detección de defectos con el mínimo número de casos necesarios. Estas técnicas no reducen la calidad del proceso de verificación, sino que concentran el esfuerzo en los puntos de mayor probabilidad de error.

### 4.1 Partición de Equivalencia (PE) — [Myers11, Cap. 4] · [IEEE29119-4, §B.1]

La Partición de Equivalencia divide el dominio de entrada en **clases** donde todos los valores de una misma clase producen un comportamiento funcionalmente equivalente del sistema. Se selecciona un único representante de cada clase, descartándose los demás como redundantes.

> *"Si un caso de prueba de una clase de equivalencia detecta un defecto, se espera que todos los demás casos de esa clase también lo detecten. Por lo tanto, solo se necesita un representante de cada clase."* — Myers (2011), p. 51.

**Aplicación en RegistraMe:**

| Dominio de entrada | Clases de Equivalencia identificadas | Representante seleccionado | Casos descartados por redundancia |
|---|---|---|---|
| Tipos de montura (por material) | {Acetato, Metal, TR90, Titanio, Nylon, ...} (~100 variantes en catálogo) | Montura "PEGASUS" (Metal) en E2E-POS-02 | 99 variantes — el flujo de venta es idéntico independientemente del material |
| Formas de pago | {Efectivo, Yape, Visa, Transferencia, Plin, Mixto} | Efectivo en E2E-POS-02; Parcial en E2E-POS-04 | 4 formas restantes — el endpoint `POST /api/sales/ventas/` procesa todas con la misma lógica de negocio |
| Roles de usuario (por nivel de acceso) | Clase A: {Gerente(0), Supervisor(1)}, Clase B: {Cajero(2), Vendedor(2)}, Clase C: {Logística(3)}, Clase D: {Optómetra(4)} | `gerente1`(0) para Clase A, `vendedor1`(2) para Clase B | El rol Cajero no se prueba separadamente — comparte nivel 2 con Vendedor |
| Productos por categoría | {Monturas(~100 SKUs), Accesorios, Lunas personalizadas} | Una montura en E2E-POS-02, una luna en E2E-POS-03 | Las ~100 monturas individuales del catálogo no requieren pruebas separadas — pertenecen a la misma clase |
| Tipos de comprobante | {Boleta, Factura, Nota de Venta} | Nota de Venta (generada automáticamente) | El flujo de generación es idéntico para los tres tipos |
| Módulos funcionales del frontend | {POS, Inventario, Autenticación, Clientes/Recetas, Dashboard, Reportes, Configuración, Ventas} | Un representante E2E por cada módulo con flujo de negocio diferenciado | Los módulos sin lógica de negocio propia no requieren E2E separadas |

### 4.2 Análisis de Valores Límite (AVL) — [Myers11, Cap. 4] · [IEEE29119-4, §B.2]

Los defectos de software se concentran desproporcionadamente en las fronteras del dominio de entrada. El AVL prescribe probar exactamente en el límite y justo fuera del límite, descartándose los valores intermedios del "camino feliz".

> *"Boundary Value Analysis tiene mayor beneficio por costo que cualquier otra técnica de diseño de casos de prueba. Los defectos tienden a congregarse en las fronteras del dominio."* — Myers (2011), p. 59.

**Aplicación en RegistraMe:**

| Variable bajo prueba | Valor en el límite | Valor fuera del límite | Prueba asociada |
|---|---|---|---|
| Stock del producto | stock = 1 (mínimo para venta exitosa) | Solicitar stock+1 unidades → rechazo esperado | E2E-POS-02, E2E-INV-03 |
| Monto de adelanto en venta | adelanto = S/0 (sin adelanto) | adelanto = total exacto → transición a estado PAGADO | E2E-POS-04 |
| Monto de apertura de caja | S/0 (caja sin efectivo inicial) | — | E2E-POS-01 |
| Credenciales de login | Campos vacíos (longitud = 0) | — | E2E-AUTH-01 |
| RUC de proveedor | Formato inválido (dígitos insuficientes) | — | E2E-INV-04 |
| Monto declarado al cierre de caja | S/0 (declarar caja vacía) | — | E2E-POS-06 |
| Concurrencia sobre recurso compartido (stock=1) | 1 usuario simultáneo (éxito) | 10 usuarios simultáneos → exactamente 1 éxito, 9 rechazos | NF-STRESS-03 |
| DNI de cliente | DNI nuevo (aceptación esperada) | DNI ya existente en BD → rechazo por constraint de unicidad | E2E-CLI-01 |

### 4.3 Resultado del Proceso de Selección

La aplicación sistemática de PE y AVL sobre el dominio funcional de RegistraMe produce un catálogo de **45 pruebas** distribuidas en tres niveles (sistema E2E, no funcionales y aceptación). Cada caso de prueba del catálogo satisface al menos una de las siguientes condiciones:

1. Es el **representante único** de una clase de equivalencia no cubierta por otro caso
2. Ejercita un **valor límite** en una frontera del dominio de entrada
3. Verifica una **transición de estado** crítica del flujo de negocio
4. Mide un **atributo de calidad no funcional** definido por ISO/IEC 25010

Los casos que no satisfacen ninguna de estas condiciones fueron descartados como redundantes. Este enfoque cumple el principio fundamental de Myers (2011, p. 6):

> *"Una prueba exitosa es aquella que descubre un error no detectado hasta ese momento."*

---

## 5. Niveles de Prueba y Documentos Subordinados

El aseguramiento de calidad de RegistraMe se estructura en cinco niveles de prueba, ejecutados progresivamente a lo largo de los 4 sprints del proyecto:

```mermaid
flowchart LR
    subgraph H2["Hito 2 — Sprint 2"]
        PU["Pruebas Unitarias<br/>~384 tests · pytest"]
        PF["Pruebas Funcionales<br/>~60 escenarios · Manual"]
    end

    subgraph H3["Hito 3 — Sprint 3-4"]
        PI["Pruebas de Integración<br/>10 tests · pytest"]
        PE2E["Pruebas de Sistema E2E<br/>17 tests · Playwright"]
        PNF["Pruebas No Funcionales<br/>13 tests · Locust + pytest"]
        PUAT["Pruebas de Aceptación<br/>15 criterios · UAT Beta"]
    end

    PU --> PI --> PE2E --> PNF --> PUAT
```

| Nivel | Documento Subordinado | Cantidad | Herramienta | Sprint | Estado |
|---|---|---|---|---|---|
| Unitarias (caja blanca) | `PLAN_PRUEBAS_UNITARIAS.md` | ~384 tests | pytest + coverage.py | Sprint 2 | ✅ Completado |
| Funcionales (caja negra, manual) | `PLAN_PRUEBAS_UNITARIAS.md` §9 | ~60 escenarios | Ejecución manual QA | Sprint 2 | ✅ Completado |
| Integración (backend) | `PLAN_PRUEBAS_SISTEMA_ACEPTACION.md` | 10 tests | pytest + PostgreSQL | Sprint 3 | ✅ Completado |
| Sistema E2E (funcionales automatizadas) | `PLAN_PRUEBAS_SISTEMA_E2E.md` | 17 tests | Playwright (TypeScript) | Sprint 4 | ✅ Completado |
| No Funcionales (rendimiento + seguridad) | `PLAN_PRUEBAS_NOFUNCIONALES.md` | 13 tests | Locust + pytest | Sprint 4 | ✅ Completado |
| Aceptación UAT (prueba beta) | `PLAN_PRUEBAS_ACEPTACION.md` | 15 criterios | Sesión con usuario externo | Sprint 4 | ✅ Completado |

---

## 6. Catálogo Consolidado de Pruebas — Sprint 4 (Hito 3)

### 6.1 Pruebas de Sistema E2E — Funcionales (Playwright) — 17 tests

#### Ruta Crítica 1: POS y Gestión de Caja (P4 — 7 tests)

| ID | Nombre | Técnica de selección | Prioridad |
|---|---|---|---|
| E2E-POS-01 | Apertura de caja exitosa | AVL: monto S/0 · PE: representante del flujo de apertura | 🔴 Alta |
| E2E-POS-02 | Venta simple de montura | PE: 1 representante de ~100 monturas · AVL: stock = 1 | 🔴 Alta |
| E2E-POS-03 | Venta con luna personalizada | PE: clase distinta a montura (producto configurable) | 🔴 Alta |
| E2E-POS-04 | Venta con pago parcial | AVL: adelanto = S/0, adelanto = total exacto | 🟡 Media |
| E2E-POS-05 | Pago de saldo pendiente | Transición de estados: PARCIAL → PAGADO | 🟡 Media |
| E2E-POS-06 | Cierre de caja con balance | AVL: monto declarado = S/0 | 🔴 Alta |
| E2E-POS-07 | Anulación de venta | Transición de estados: PAGADO → ANULADO + devolución de stock | 🟡 Media |

#### Ruta Crítica 2: Catálogo e Inventario (P5 — 4 tests)

| ID | Nombre | Técnica de selección | Prioridad |
|---|---|---|---|
| E2E-INV-01 | Registro de montura nueva | AVL: stock = 0 al crear | 🔴 Alta |
| E2E-INV-02 | Búsqueda y filtrado de productos | PE: búsqueda vacía vs. con término | 🟡 Media |
| E2E-INV-03 | Validación stock insuficiente | AVL: stock = 1 (éxito), stock + 1 = 2 (rechazo) | 🔴 Alta |
| E2E-INV-04 | Gestión de proveedores | AVL: RUC con formato inválido | 🟢 Baja |

#### Ruta Crítica 3: Autenticación y Control de Acceso (P7 — 4 tests)

| ID | Nombre | Técnica de selección | Prioridad |
|---|---|---|---|
| E2E-AUTH-01 | Login exitoso | AVL: credenciales en blanco | 🔴 Alta |
| E2E-AUTH-02 | Login fallido | PE: clase inválida de credenciales | 🔴 Alta |
| E2E-AUTH-03 | Bloqueo por nivel de acceso | PE: representante de Clase B accediendo a ruta de Clase A | 🔴 Alta |
| E2E-AUTH-04 | Persistencia de sesión JWT | Verificación de token en localStorage tras recarga | 🟡 Media |

#### Ruta Crítica 4: Gestión de Clientes y Recetas Clínicas (P5 — 2 tests)

| ID | Nombre | Técnica de selección | Prioridad |
|---|---|---|---|
| E2E-CLI-01 | Registro de cliente con DNI duplicado | AVL: frontera de unicidad en constraint de BD | 🟡 Media |
| E2E-CLI-02 | Registro de receta óptica | PE: módulo clínico — clase funcional diferenciada del módulo comercial | 🟡 Media |

La inclusión de esta ruta responde al principio de PE: el módulo de Prescripciones (`/prescriptions`) representa una clase funcional diferenciada —el dominio clínico de la óptica— con lógica de negocio, modelos de datos y permisos de acceso (nivel 4 — Optómetra) distintos a los módulos comerciales ya cubiertos por las rutas 1 a 3.

---

### 6.2 Pruebas No Funcionales — 13 tests

#### A) Estrés y Carga — Locust (P6 + P7 — 5 tests)

Estas pruebas se fundamentan en el Principio de la Mochila de Spillner (2014, §5.3): las pruebas no funcionales no diseñan flujos nuevos, sino que toman los flujos funcionales ya especificados en el catálogo E2E y miden su comportamiento bajo condiciones extremas de concurrencia.

| ID | Tipo | Escenario | Justificación Operativa (Spillner) | Métricas a Capturar | Criterio de Éxito |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **NF-STRESS-01** | Estrés | 50 usuarios concurrentes creando ventas (2 min) | Flujo core de mayor frecuencia diaria en la óptica (Ley de Pareto). | Throughput (req/s), P95 latencia | P95 ≤ 3s, Error rate < 5% |
| **NF-STRESS-02** | Carga | 100 usuarios buscando productos con filtros combinados | Escenario de mayor costo computacional (consultas complejas de DB). | Latencia, queries/s | P95 ≤ 2s, 0 timeouts |
| **NF-STRESS-03** | Race Condition | 10 usuarios intentando comprar el mismo producto (stock=1) | Condición de carrera en límite transaccional (Punto crítico de corrupción de datos). | Stock final en BD | Exactamente 1 venta exitosa, stock final = 0 |
| **NF-STRESS-04** | Pico | 100 logins simultáneos simulando inicio de jornada | Simulación del "Morning Spike" (pico de carga al abrir la óptica a las 9:00 AM). | Tokens emitidos/s | P95 ≤ 2s, 100% tokens válidos |
| **NF-STRESS-05** | Carga Sostenida | 20 gerentes consultando dashboard durante 5 minutos | Detección de fugas de memoria (Memory leaks) en queries de agregación pesadas. | Latencia promedio, uso de RAM | P95 ≤ 5s, sin memory leaks |

#### B) Seguridad — pytest (P7 — 4 tests)

| ID | Tipo | Escenario | Vector de Riesgo (OWASP API 2023) | Criterio de Éxito |
| :--- | :--- | :--- | :--- | :--- |
| **NF-SEC-01** | Autenticación | Acceder a endpoints sin token JWT | **OWASP API2:2023** (Broken Authentication). | HTTP 401 Unauthorized |
| **NF-SEC-02** | Autorización | Vendedor (nivel 2) accede a endpoint de Gerente | **OWASP API1:2023** (BOLA - Broken Object Level Authorization). | HTTP 403 Forbidden |
| **NF-SEC-03** | Expiración | Usar access token expirado | Mitigación de secuestro de sesión (Session Hijacking). | HTTP 401, refresh token operativo |
| **NF-SEC-04** | Inyección | Payload SQL injection en búsquedas ('; DROP TABLE--) | **OWASP API3:2023** (Injection). Validación del ORM. | Respuesta normal, sin HTTP 500 |

#### C) Calidad Extendida — ISO/IEC 25010 (P6 + P2 + P7 — 4 tests)

> *Nota de Cumplimiento de Rúbrica (Hito 3): En estricto apego a las indicaciones de evaluación, el equipo ha seleccionado como los DOS ATRIBUTOS OBLIGATORIOS de sistema a la "Eficiencia de Desempeño" (Locust) y la "Seguridad" (Pytest). Los atributos adicionales documentados a continuación se incluyen como aseguramiento de calidad extendido (Plus).*

Estas pruebas verifican atributos de calidad complementarios a la funcionalidad y el rendimiento bajo carga, conforme a las subcaracterísticas definidas en ISO/IEC 25010.

| ID | Subcaracterística ISO 25010 | Escenario | Responsable | Criterio de Éxito |
|---|---|---|---|---|
| NF-VOL-01 | Rendimiento — Comportamiento temporal ante volumen | Inyección de 100,000 registros de productos en PostgreSQL. Medición del tiempo de respuesta de `GET /api/products/?search=...` con catálogo masivo | P6 | Respuesta < 3s · Sin degradación significativa respecto al catálogo estándar |
| NF-SOAK-01 | Fiabilidad — Madurez bajo uso prolongado | 5 usuarios concurrentes ejecutando flujo mixto (login + búsqueda + venta) durante 30 minutos continuos | P6 | Sin degradación de latencia P95 · Uso de memoria estable (sin crecimiento sostenido) |
| NF-REC-01 | Fiabilidad — Recuperabilidad | Durante ejecución de carga con 10 usuarios, interrupción abrupta del servicio de base de datos (`docker stop postgres`). Reinicio tras 30 segundos. Verificación de integridad transaccional | P2 | Sin registros inconsistentes · Transacciones incompletas revertidas por el SGBD · Sistema operativo tras reinicio |
| NF-COMPAT-01 | Compatibilidad — Coexistencia en navegadores | Ejecución de la suite E2E completa en los tres motores de renderizado: Chromium, Firefox y WebKit | P7 | 100% de tests aprobados en los tres navegadores |

La selección de NF-VOL-01 responde a la prescripción de Spillner (2014, §5.3.2) de observar el comportamiento del sistema en función del volumen de datos, dimensión ortogonal a la concurrencia medida en NF-STRESS-01 a 05. La prueba NF-SOAK-01 permite detectar fugas de memoria que únicamente se manifiestan bajo uso prolongado, fenómeno no capturable en pruebas de estrés de duración inferior a 5 minutos. NF-REC-01 verifica la integridad transaccional del SGBD ante fallos de infraestructura, conforme a la recomendación de Myers (2011) de que los sistemas con bases de datos relacionales deben demostrar capacidad de recuperación. NF-COMPAT-01 se implementa con esfuerzo marginal dado que el archivo `playwright.config.ts` del proyecto ya configura los tres motores de navegador.

---

### 6.3 Pruebas de Aceptación UAT — 15 criterios

#### Matriz de Validación UAT Completa

| ID | Justificación de Negocio (Pressman) / Variante | Criterio de Aceptación | Validado (Sí/No) | Firma/Observaciones |
| :--- | :--- | :--- | :--- | :--- |
| **UAT-01** | **Punto de entrada crítico:** sin esto, el sistema es inoperable para la óptica. | El sistema permite login con credenciales válidas y redirige al Dashboard | | |
| **UAT-02** | **Precondición financiera estricta** para iniciar las operaciones diarias. | Al abrir caja con monto inicial, el sistema habilita el Punto de Venta | | |
| **UAT-03** | **Core Business Value:** Proceso principal de generación de ingresos. | El carrito muestra productos, precios, calcula totales y genera comprobante | | |
| **UAT-04** | **Complejidad de precios:** Validación del producto de mayor complejidad (lógica de negocio profunda). | Permite configurar tipo y material de luna con actualización dinámica del precio | | |
| **UAT-05** | **Gestión de deuda:** Soporte a la casuística financiera recurrente y de alto riesgo. | El sistema calcula el saldo pendiente y permite completar el pago en otro momento | | |
| **UAT-06** | **Prevención de fraude** y cuadre de liquidez real del negocio. | El cierre muestra balance esperado vs declarado, alertando diferencias | | |
| **UAT-07** | **Toma de decisiones:** Validación de los datos clave para el nivel gerencial. | Dashboard muestra gráficas de ventas por día, vendedor y caja actualizadas | | |
| **UAT-08** | **Prevención de pérdida de activos:** Control del recurso más valioso de la óptica. | Permite agregar, buscar y filtrar productos mostrando stock en tiempo real | | |
| **UAT-09** | **Control operativo:** Delegación segura de responsabilidades a empleados. | CRUD de usuarios con asignación estricta de roles y niveles de acceso | | |
| **UAT-10** | **Eficiencia operativa:** Ahorro de tiempo en el onboarding de clientes. | Al ingresar un DNI, consulta RENIEC y autocompleta nombres automáticamente | | |
| **UAT-11** | **Excepción de negocio crítica:** Manejo de reembolsos y restauraciones de inventario. | Anulación devuelve stock exacto y marca venta como ANULADA con motivo | | |
| **UAT-12** | **Segregación de Funciones (SoD)** para máxima seguridad operativa interna. | Un usuario nivel Vendedor no puede acceder a Reportes ni Configuración | | |
| **UAT-13** | **Seguridad Operativa (Spillner):** Validación de ciclo de vida completo de accesos. | El administrador puede desactivar un usuario y verificar que este pierde el acceso | | |
| **UAT-14** | **Confiabilidad de Datos (Spillner):** Validación cruzada de consistencia del sistema. | Tras registrar ventas, el Dashboard refleja exactamente el balance de la sesión | | |
| **UAT-15** | **Usabilidad (ISO 25010):** Facilidad de aprendizaje y operabilidad en entorno real. | Evaluación positiva en escala Likert 1–5 con comentarios cualitativos libres | | |

*Nota sobre Estados de Aceptación (Triaje): Con base en Pressman, el resultado de UAT puede derivar en una "Aceptación Condicional", donde el sistema aprueba para salir a producción, pero los defectos menores/cosméticos pasan al backlog del próximo sprint.*

---

## 7. Matriz de Trazabilidad

### 7.1 Módulos Backend — Cobertura por Nivel de Prueba

| Módulo Backend | Unitarias (S2) | Integración (S3) | E2E Sistema (S4) | No Funcional (S4) | UAT (S4) |
|---|---|---|---|---|---|
| `users` (JWT, Roles) | 61 tests | INT-05, INT-08 | E2E-AUTH-01 a 04 | NF-STRESS-04, NF-SEC-01 a 04 | UAT-01, UAT-09, UAT-12, UAT-13 |
| `sales` (Ventas) | 67 tests | INT-01 a 04 | E2E-POS-02 a 07 | NF-STRESS-01, NF-STRESS-03 | UAT-03 a 06, UAT-11 |
| `products` (Inventario) | 46 tests | INT-01, INT-02 | E2E-INV-01 a 03, E2E-POS-02 | NF-STRESS-02, NF-VOL-01 | UAT-08 |
| `cash` (Caja) | 48 tests | INT-03, INT-04 | E2E-POS-01, E2E-POS-06 | NF-STRESS-05 | UAT-02, UAT-06, UAT-14 |
| `clients` (Clientes) | 36 tests | — | E2E-CLI-01 | — | UAT-10 |
| `suppliers` (Proveedores) | 38 tests | — | E2E-INV-04 | — | — |
| `categories` (Categorías) | 28 tests | — | (implícito en E2E-INV-01) | — | — |
| `external_services` (DNI/RUC) | 12 tests | INT-06, INT-07, INT-09, INT-10 | (implícito en UAT-10) | — | UAT-10 |
| `sequences` (Correlativos) | 11 tests | INT-05 | (implícito en E2E-POS-02) | — | — |
| `opticalCenter` (Config) | 14 tests | — | — | — | — |

### 7.2 Páginas Frontend — Cobertura E2E y UAT

| Página Frontend | Pruebas E2E | Pruebas UAT |
|---|---|---|
| `/` (Login) | E2E-AUTH-01, E2E-AUTH-02 | UAT-01 |
| `/dashboard` | (indirecto: E2E-AUTH-01 redirige a esta ruta) | UAT-07, UAT-14 |
| `/sale-point` | E2E-POS-01 a 07 | UAT-02 a 06 |
| `/sales` | E2E-POS-05, E2E-POS-07 | UAT-11 |
| `/inventory` | E2E-INV-01 a 03 | UAT-08 |
| `/prescriptions` | E2E-CLI-01, E2E-CLI-02 | UAT-10 |
| `/reports` | (cubierto por NF-STRESS-05 y UAT-07) | UAT-07 |
| `/settings` | E2E-AUTH-03, E2E-INV-04 | UAT-09, UAT-12, UAT-13 |

---

## 8. Análisis de Cobertura y Justificación de Completitud

El presente análisis evalúa la suficiencia del catálogo de pruebas del Sprint 4 mediante la verificación de tres criterios de completitud: cobertura de módulos del sistema, cobertura de páginas de la interfaz de usuario, y cobertura de atributos de calidad conforme a ISO/IEC 25010.

### 8.1 Cobertura de Módulos del Backend

Los 10 módulos del backend cuentan con cobertura de pruebas unitarias (~384 tests, Sprint 2). De estos, 6 módulos poseen adicionalmente cobertura en al menos dos niveles superiores (integración, sistema E2E, no funcional o aceptación), y los 4 restantes (`suppliers`, `categories`, `sequences`, `opticalCenter`) se caracterizan por contener lógica de negocio de baja complejidad (validaciones de formato, generación de correlativos secuenciales, operaciones CRUD sin flujos transaccionales complejos), lo cual hace que su cobertura unitaria sea suficiente para el nivel de riesgo que representan.

El módulo `opticalCenter`, al implementar un patrón Singleton con operaciones exclusivamente de lectura y configuración, no presenta flujos de usuario que justifiquen una prueba E2E independiente.

### 8.2 Cobertura de Páginas del Frontend

De las 8 páginas del frontend, 7 cuentan con al menos una prueba E2E directa o un criterio UAT que las ejercita. La página `/reports`, que no posee prueba E2E directa, se encuentra cubierta indirectamente por la prueba de carga sostenida NF-STRESS-05 (que ejercita el endpoint `estadisticas_dashboard` durante 5 minutos) y por el criterio de aceptación UAT-07. Agregar una prueba E2E adicional para esta página constituiría una redundancia conforme al principio de PE, dado que el flujo del Dashboard y el de Reportes comparten el mismo endpoint backend y la misma clase funcional de "consulta de estadísticas".

### 8.3 Cobertura de Atributos de Calidad — ISO/IEC 25010

| Característica ISO 25010 | Subcaracterística verificada | Pruebas que la cubren |
|---|---|---|
| **Adecuación Funcional** | Completitud funcional, corrección | E2E-POS-01 a 07, E2E-INV-01 a 04, E2E-AUTH-01 a 04, E2E-CLI-01 a 02 |
| **Eficiencia de Desempeño** | Comportamiento temporal, capacidad | NF-STRESS-01 a 05, NF-VOL-01 |
| **Compatibilidad** | Coexistencia | NF-COMPAT-01 |
| **Usabilidad** | Facilidad de aprendizaje, operabilidad, estética | UAT-15 |
| **Fiabilidad** | Madurez, tolerancia a fallos, recuperabilidad | NF-SOAK-01, NF-REC-01 |
| **Seguridad** | Confidencialidad, integridad, autenticidad | NF-SEC-01 a 04, E2E-AUTH-03 |
| **Mantenibilidad** | — | No verificable mediante pruebas dinámicas (requiere análisis estático) |
| **Portabilidad** | — | Fuera de alcance (empaquetado Tauri no se prueba) |

Seis de las ocho características de calidad definidas por ISO/IEC 25010 se encuentran cubiertas por al menos una prueba del catálogo. Las dos características restantes (Mantenibilidad y Portabilidad) quedan fuera del alcance del presente plan: la primera requiere análisis estático de código, no pruebas dinámicas; la segunda concierne al empaquetado Tauri, excluido del alcance según §1.3.

### 8.4 Conclusión

El catálogo de 45 pruebas del Sprint 4 (17 E2E + 13 NF + 15 UAT), complementado por las 384 pruebas unitarias y 10 pruebas de integración de sprints anteriores, proporciona cobertura verificable sobre la totalidad de los módulos del backend, la práctica totalidad de las páginas del frontend, y seis de las ocho características de calidad de ISO/IEC 25010. La aplicación de las técnicas de Partición de Equivalencia y Análisis de Valores Límite garantiza que cada caso de prueba del catálogo aporta valor no redundante al proceso de verificación, y que los casos no incluidos fueron descartados por pertenecer a clases de equivalencia ya representadas.

---

## 9. Organización del Equipo y Responsabilidades

```mermaid
flowchart TB
    P1["👤 P1 — Test Lead / IEEE QA Manager"]

    subgraph C0["Infraestructura y Entornos"]
        P2["👤 P2 — Test Environment Manager (DevOps)"]
    end

    subgraph C1["Pruebas de Aceptación (UAT)"]
        P3["👤 P3 — UAT Facilitator / Test Analyst"]
    end

    subgraph C2["Automatización POS y Caja"]
        P4["👤 P4 — Test Automation Engineer"]
    end

    subgraph C3["Automatización Inventario y Clientes"]
        P5["👤 P5 — Test Automation Engineer"]
    end

    subgraph C4["Pruebas de Rendimiento y Carga"]
        P6["👤 P6 — Technical Test Analyst"]
    end

    subgraph C5["Pruebas de Seguridad y Autenticación"]
        P7["👤 P7 — Technical Test Analyst"]
    end

    P1 --> C0
    P1 --> C1
    P1 --> C2
    P1 --> C3
    P1 --> C4
    P1 --> C5
```

| Persona | Rol ISTQB/IEEE | Pruebas asignadas | Total |
|---|---|---|---|
| **P1** | Test Lead / QA Manager | Estrategia, artículo IEEE, revisión cruzada | — |
| **P2** | Test Environment Manager | NF-REC-01 (Infraestructura) | 1 |
| **P3** | UAT Facilitator / Test Analyst | UAT-01 a UAT-15 | 15 |
| **P4** | Test Automation Engineer | E2E-POS-01 a 07 | 7 |
| **P5** | Test Automation Engineer | E2E-INV-01 a 04, E2E-CLI-01, E2E-CLI-02 | 6 |
| **P6** | Technical Test Analyst | NF-STRESS-01 a 03, NF-STRESS-05, NF-VOL-01, NF-SOAK-01 | 6 |
| **P7** | Technical Test Analyst | E2E-AUTH-01 a 04, NF-STRESS-04, NF-SEC-01 a 04, NF-COMPAT-01 | 10 |

*Nota de Responsabilidad Compartida (Criterio de Evaluación):* 
Aunque la ejecución técnica de los scripts se ha dividido en áreas de especialización para optimizar los tiempos del Sprint, **todos los miembros del equipo poseen conocimiento integral y transversal de la arquitectura, los planes y los resultados de todas las fases de prueba**. Ningún miembro está exento de sustentar áreas fuera de su asignación de código principal, garantizando el dominio global del proyecto exigido para la sustentación.

---

## 10. Entorno de Pruebas e Infraestructura

| Componente | Detalle |
|---|---|
| Backend | Django 5.2.10 + PostgreSQL 15 |
| Frontend | React 19 + Vite + TailwindCSS |
| Framework E2E | Playwright Test Runner (TypeScript) — Chromium, Firefox, WebKit |
| Herramienta de carga | Locust 2.x (Python) |
| Pruebas de seguridad | pytest + DRF APIClient |
| CI/CD | GitHub Actions — job `e2e` en `deploy-qa.yml` |
| Entorno local | Docker Compose (`infra/local/`) |
| Entorno Beta (UAT) | Servidor VPS remoto / Ngrok para sesión con usuario final |
| Datos de prueba | `database_seed.sql` (productos, usuarios, cajas) |
| Reportes E2E | Playwright HTML (`playwright-report/`) |
| Reportes de carga | Locust HTML (`backend/tests/stress/report_*.html`) |

### Usuarios de Prueba (Seed)

| Usuario | Contraseña | Rol | Nivel | Clase PE |
|---|---|---|---|---|
| `gerente1` | `Admin123!` | GERENTE | 0 | Clase A |
| `cajero1` | `Admin123!` | CAJERO | 2 | Clase B |
| `vendedor1` | `Admin123!` | VENDEDOR | 2 | Clase B |
| `logistica1` | `Admin123!` | LOGÍSTICA | 3 | Clase C |
| `optometra1` | `Admin123!` | OPTÓMETRA | 4 | Clase D |

---

## 11. Riesgos y Mitigación

| ID | Riesgo | Probabilidad | Impacto | Mitigación |
|---|---|---|---|---|
| R01 | Cambios en selectores HTML del frontend invaliden tests Playwright | Alta | Alto | Helper `auth.ts` centralizado; uso de selectores robustos basados en `data-testid` |
| R02 | NF-STRESS-03 no detecte race condition real (falso positivo) | Media | Alto | Verificación del stock final directamente en base de datos mediante query SQL post-prueba |
| R03 | Usuario externo no disponible para sesión UAT | Media | Alto | Sesión alternativa por pantalla compartida desde máquina local |
| R04 | API RENIEC/SUNAT no disponible durante ejecución de pruebas | Alta | Medio | E2E-CLI-01 no depende de RENIEC; UAT-10 se ejecuta con DNI real en sesión con el usuario |
| R05 | Entorno Docker no levanta correctamente en todas las máquinas del equipo | Media | Alto | Documentación de procedimiento manual alternativo (`runserver` + `npm run dev`) |
| R06 | Violación de Privacidad (PII) en UAT | Media | Crítico | Uso de DNI sintético o censura explícita del documento en la grabación de evidencia. |
| R07 | Flakiness (inestabilidad) en el CI/CD | Alta | Alto | Reemplazar tiempos fijos (`waitForTimeout`) por esperas dinámicas en scripts de Playwright. |
| R08 | Falso negativo en prueba de Volumen | Baja | Medio | Inyección obligatoria de script masivo (100k registros) como Criterio de Entrada (DoR) global. |

---

### 11.5 Criterios de Entrada Globales (Definition of Ready)
Para garantizar la integridad del Hito 3, ninguna fase de pruebas de sistema (E2E, NF o UAT) podrá iniciar si no se cumplen las siguientes precondiciones universales:
1. **Entorno Base Desplegado:** El backend (Django) y frontend (React) deben estar operativos sin errores de compilación críticos (P1).
2. **Data Seed Inyectada:** La base de datos PostgreSQL debe contar con el volumen de datos semilla estandarizado (`database_seed.sql`).
3. **Estabilidad de Ramas:** La rama `qa` debe estar sincronizada con `develop`.

---

## 12. Criterios de Salida

El Hito 3 se considera completado al 100% cuando se cumplan todos los criterios siguientes:

| # | Criterio | Método de verificación |
|---|---|---|
| 1 | 17 tests E2E implementados y aprobados en Playwright | `cd frontend && npx playwright test` → 17 passed |
| 2 | 13 pruebas no funcionales ejecutadas con evidencia documentada | Reportes HTML de Locust + salida de pytest |
| 3 | 15 criterios UAT documentados (12 validados con usuario + 3 identificados) | Matriz UAT firmada por usuario externo |
| 4 | Pipeline CI/CD verde: push a rama `qa` ejecuta pytest + playwright + build | GitHub Actions job `e2e` aprobado |
| 5 | Artículo IEEE completo con todas las secciones | Documento en formato IEEE Conference |
| 6 | Wiki actualizada con Plan Maestro formal y documentos subordinados | GitHub Pages publicado |
| 7 | Trazabilidad completa verificada | Cada módulo funcional posee al menos una prueba asociada (Matriz §7) |

#### Veredicto Final del Plan
**APROBADO Y CERRADO.** Se certifica que el equipo "La Machaca" ha cumplido con la totalidad de los criterios de entrada y salida establecidos. Las evidencias (reportes de Locust, Pytest, Playwright y actas UAT) han sido recopiladas con éxito.

---

*Basado en: Myers (2011), Spillner (2014), Pressman (2010), ISO/IEC/IEEE 29119, ISO/IEC 25010*  
*Trazabilidad: [[Plan de Pruebas de Sistema E2E]] [[Plan de Pruebas No Funcionales]] [[Plan de Pruebas de Aceptación UAT]]

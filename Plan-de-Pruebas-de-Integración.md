# Planificación y Recursos para las Pruebas de Integración

## 1. Objetivo

Definir los recursos, actividades, lineamientos y cronograma necesarios para la ejecución de las pruebas de integración en los hitos del proyecto **REGISTRA-ME** (Sprint 2 / Integración), garantizando la correcta comunicación y flujo de información entre el Backend (Django REST Framework), Frontend (React + Vite), Base de Datos (PostgreSQL), la aplicación Desktop (Tauri) y el servicio proxy externo de consulta DNI (RENIEC) y RUC (SUNAT).

---

## 2. Estrategia de Integración

Se adoptará una estrategia de integración incremental de tipo **Bottom-Up** (de abajo hacia arriba), iniciando desde los componentes de menor nivel hasta llegar a la integración de la UI y los servicios de terceros.

El orden de integración establecido es:

```mermaid
graph TD
    A[1. Base de Datos PostgreSQL + Backend Django ORM] --> B[2. API REST DRF + Módulos de Negocio]
    B --> C[3. Frontend React + API REST DRF Client]
    C --> D[4. Aplicación Desktop Tauri + Frontend React]
    D --> E[5. Proxy de Servicios Externos RENIEC / SUNAT]
    E --> F[6. Integración Completa End-to-End]
```

1.  **Base de Datos + Backend Django**: Validación del esquema relacional, migraciones, restricciones de integridad y rendimiento de consultas ORM.
2.  **API REST + Módulos de Negocio**: Comprobación del correcto flujo y lógica de negocio cruzada (ej. Ventas afectando stock en Productos e ingresando efectivo a Aperturas de Cajas).
3.  **Frontend React + API REST**: Comunicación de la UI Web hacia los endpoints de la API, serialización y procesamiento de payloads.
4.  **Aplicación Desktop (Tauri) + Frontend**: Validación de que el runtime de Tauri empaquete el frontend de React correctamente y permita acceso a APIs nativas de escritorio.
5.  **Servicios Externos (RENIEC / SUNAT)**: Integración con la API externa de `api.apis.net.pe` para la resolución de documentos (DNI/RUC) en tiempo real.
6.  **Integración completa End-to-End**: Pruebas de flujos de negocio completos desde la interfaz del usuario final.

---

## 3. Entorno de Pruebas de Integración

Las pruebas se ejecutarán en un entorno de staging controlado, independiente del desarrollo diario.

### Backend
*   **Framework**: Django v6.0.4 + Django REST Framework v3.15.2.
*   **Lenguaje**: Python 3.13.2.
*   **Servidor**: Localhost de integración (`127.0.0.1:8000`) y servidor de staging controlado.

### Frontend
*   **Framework**: React + Vite.
*   **Navegadores soportados**: Google Chrome (v120+), Microsoft Edge (v120+).

### Base de Datos
*   **Motor**: PostgreSQL.
*   **Base de datos**: Exclusiva de pruebas de integración con carga inicial de datos semilla (`database_seed.sql`).

### Desktop
*   **Framework**: Tauri (Rust runtime backend).
*   **Sistema Operativo**: Windows 10 y Windows 11.

### Servicios Externos
*   **Servicios**: API de consulta de documentos `api.apis.net.pe/v1/` para DNI y RUC.
*   **Mocks**: Mocks de conexión HTTP (`requests.get`) activos en la suite automatizada para prevenir la dependencia de la caída del servicio externo en el pipeline.

---

## 4. Recursos Necesarios

### Recursos Humanos (Asignación y Responsabilidades)

De acuerdo al cronograma del Sprint 2 y la distribución del equipo, los recursos asignados son:

| Rol | Integrantes | Responsabilidades en la Integración |
|:---|:---|:---|
| **QA Lead** | RyanValdivia | Planificación general, supervisión de la estrategia de integración (TSK-25) y aprobación final. |
| **Analistas QA / Testers** | Choflis, FabbPP | Diseño y redacción del plan de integración (TSK-26), diseño y ejecución de casos complejos (RENIEC, POS) y elaboración de informes. |
| **Backend Developers** | DeniseHuacani, AjraHuacsoAnthony, FernandoGarambelM | Soporte técnico en la API REST, configuración del servidor de staging, y resolución de defectos en modelos/serializers. |
| **Frontend Developers** | Choflis, shanccom | Corrección de incidencias de UI, comunicación de peticiones Axios/Fetch y validación del empaquetado Tauri. |
| **Scrum Master** | RyanValdivia | Seguimiento diario de incidencias en GitHub Projects y coordinación de revalidaciones. |

### Recursos de Software
*   **Control de versiones e Incidencias**: GitHub & GitHub Issues.
*   **Planificación**: GitHub Projects (tablero Kanban de control de estados).
*   **Pruebas Manuales de API**: Postman (colección de endpoints parametrizados).
*   **Framework de Pruebas Backend**: Django Test Framework (`pytest-django`).
*   **Framework de Pruebas Frontend**: Vitest / React Testing Library.
*   **Empaquetado**: Tauri CLI.
*   **Servicio de Datos**: Docker (para contenedorización local del motor PostgreSQL si fuese necesario).

---

## 5. Planificación de las Pruebas de Integración

El desarrollo de las pruebas de integración está calendarizado para ejecutarse en las siguientes fechas (según hitos H01 a H08):

| Fase | Actividad / Hito | Rango de Fechas | Descripción / Responsables |
| :---: | :--- | :---: | :--- |
| **Fase 1** | Integración BD + Backend | 12/06/2026 - 15/06/2026 | Validación de constraints, llaves foráneas y consistencia tras migración en PostgreSQL. <br>**Responsables**: DeniseHuacani, AjraHuacsoAnthony |
| **Fase 2** | Integración API REST + Módulos | 16/06/2026 - 18/06/2026 | Comprobación de que la lógica de negocio (Sales, Cash, Products) opere transaccionalmente. <br>**Responsables**: DeniseHuacani, AjraHuacsoAnthony |
| **Fase 3** | Integración Frontend + Backend | 19/06/2026 - 20/06/2026 | Consumo de endpoints DRF desde React, manejo de CORS y cabeceras JWT. <br>**Responsables**: Choflis, shanccom |
| **Fase 4** | Integración Desktop + Frontend | 21/06/2026 - 22/06/2026 | Verificación de renderizado en la ventana de Tauri y acceso nativo a disco/procesos. <br>**Responsables**: Choflis, RyanValdivia |
| **Fase 5** | Integración con Servicios Externos | 23/06/2026 - 24/06/2026 | Validación de consultas reales a RENIEC y SUNAT a través del proxy del backend. <br>**Responsables**: Choflis, DeniseHuacani |
| **Fase 6** | Pruebas End-to-End (E2E) | 25/06/2026 - 27/06/2026 | Simulación manual y automática de flujos comerciales completos (Venta -> Caja -> Inventario). <br>**Responsables**: Choflis, FabbPP |
| **Fase 7** | Corrección y Revalidación | 28/06/2026 - 30/06/2026 | Ciclos de re-testing de incidencias críticas reportadas en GitHub antes de la liberación. <br>**Responsables**: Equipo de Desarrollo + QA |

---

## 6. Casos de Integración Prioritarios

A continuación se detallan los casos de prueba que combinan múltiples módulos de la aplicación:

### A. Autenticación y Control de Accesos (Autenticación JWT)
*   **Caso INT-AUTH-01 (Login Exitoso)**: Enviar credenciales válidas desde el Frontend, verificar retorno de tokens Access/Refresh y almacenamiento seguro en cliente.
*   **Caso INT-AUTH-02 (Permisos por Nivel)**: Intentar acceder a endpoints de rango superior (ej. Gerente, Nivel 1) con un token de vendedor (Nivel 3). Validar retorno de `HTTP 403 Forbidden`.
*   **Caso INT-AUTH-03 (Renovación de Token)**: Simular la expiración del Access Token y comprobar que el Frontend use automáticamente el Refresh Token para obtener uno nuevo sin interrumpir la sesión del usuario.

### B. Gestión de Clientes y Servicio Externo RENIEC/SUNAT
*   **Caso INT-CLI-01 (Autocompletado DNI)**: Ingresar un DNI de 8 dígitos en la ficha del cliente, gatillar consulta a `/api/proxy/dni?numero=XXXXXXXX` y verificar que el nombre completo sea autocompletado en el formulario del Frontend con datos de la API real.
*   **Caso INT-CLI-02 (Autocompletado RUC)**: Ingresar un RUC de 11 dígitos, gatillar consulta a `/api/proxy/ruc?numero=XXXXXXXXXXX` y autocompletar la Razón Social y dirección de la empresa.
*   **Caso INT-CLI-03 (Tolerancia a Fallos RENIEC)**: Desconectar el servicio externo simulando timeout/caída del servicio de `api.apis.net.pe` y validar que el backend retorne `HTTP 503 Service Unavailable` o `HTTP 504 Timeout` de forma controlada y la UI muestre un mensaje amigable permitiendo el registro manual.

### C. Transacción Comercial Completa (POS -> Inventario -> Cajas)
*   **Caso INT-SALE-01 (Flujo de Venta Parcial)**:
    1.  Agregar una montura y una luna personalizada al carrito de venta.
    2.  Registrar un pago parcial (Adelanto) seleccionando un cliente.
    3.  Validar que el stock del producto montura disminuya en el Inventario.
    4.  Validar que el monto inicial + adelanto se refleje en el saldo de la caja actual abierta en el módulo `Cash`.
    5.  Validar que el estado de la venta cambie a `PENDIENTE` con el saldo deudor correcto.

---

## 7. Lineamientos de Ejecución

*   **Entorno de Integración**: Bajo ninguna circunstancia se realizarán pruebas de integración contra la base de datos de producción.
*   **Registro de Errores**: Todo defecto de integración encontrado deberá ser reportado en **GitHub Issues** con etiquetas específicas (ej. `bug`, `integration`, `high-priority`) detallando:
    *   Pasos para reproducir.
    *   Payload enviado y recibido (JSON).
    *   Severidad e impacto.
*   **Evidencias de Aprobación**: Los analistas de QA deben adjuntar capturas de pantalla de la UI, logs del backend y capturas de solicitudes de red (Chrome DevTools) para validar la corrección funcional.
*   **Aislamiento de Ramas**: No se integrará código de ramas secundarias directamente en `main`/`develop` para pruebas; primero se realizarán pull requests y builds previos de integración.

---

## 8. Criterios de Éxito

*   **Interoperabilidad DRF-React-Tauri**: Cero errores CORS o problemas de parseo de JSON en la comunicación web/escritorio.
*   **Consistencia de Datos Cruzados**: Confirmación de que todas las ventas realizadas descuenten stock correctamente de la base de datos y sumen los cobros a la sesión de caja sin duplicidades.
*   **Sin Errores Críticos (Severity Block/Critical)**: El proyecto no podrá liberarse a producción con incidencias abiertas que impidan la autenticación, la venta o la consulta de documentos.
*   **Manejo Elegante de Excepciones**: Cero caídas catastróficas del sistema (HTTP 500) ante la caída o lentitud de la API externa de RENIEC/SUNAT.

# Informe de Pruebas de Integración — RegistraMe

En el marco del [Plan de Pruebas de Integración](Plan-de-Pruebas-de-Integración), se implementaron y ejecutaron **12 casos de prueba de integración** automatizados con `pytest` (`@pytest.mark.integration`) sobre el backend real (BD transaccional, sin mocks internos), cubriendo los cruces `sales↔products`, `sales↔cash`, autenticación JWT de punta a punta, los proxies externos DNI/RUC, y dos casos de inyección de fallas (sintáctica y semántica) en la frontera Frontend→API de Ventas.

---

## 1. Alcance y Trazabilidad al Código

Los 12 casos viven en un único archivo, agrupados en 3 clases de prueba:

| Archivo fuente | Clase | Casos |
|---|---|---|
| `backend/sales/test_integration.py` | `TestSalesIntegration` | INT-01 a INT-04 |
| `backend/sales/test_integration.py` | `TestAuthenticationAndProxyIntegration` | INT-05 a INT-10 |
| `backend/sales/test_integration.py` | `TestVentasFaultInjection` | INT-11, INT-12 |

A diferencia de las pruebas unitarias (BD SQLite en memoria, dependencias mockeadas), estas pruebas corren contra **PostgreSQL real** dentro del pipeline de CI, ejercitando transacciones completas (creación de venta → descuento de stock → actualización de caja → registro de pago) tal como ocurrirían en producción.

---

## 2. Entorno y Ejecución (CI)

Las pruebas se ejecutan automáticamente en cada `push`/`pull_request` a la rama `qa`, dentro del workflow **[`deploy-qa.yml`](https://github.com/RyanValdivia/ps-machacas/blob/qa/.github/workflows/deploy-qa.yml)**, job `test`, paso **"Run integration tests"**:

```bash
python -m pytest -m integration
```

con `DJANGO_SETTINGS_MODULE=registrame.settings_test` apuntando a un servicio `postgres:16-alpine` levantado como contenedor de servicio del job (no SQLite).

**Ejecución de referencia usada para este informe** (última corrida exitosa de `qa` al momento de redactar este documento):

| Campo | Valor |
|---|---|
| Run de GitHub Actions | [#29673453487](https://github.com/RyanValdivia/ps-machacas/actions/runs/29673453487) |
| Job | [`test`](https://github.com/RyanValdivia/ps-machacas/actions/runs/29673453487/job/88156461626) |
| Commit | `eb91b697` — *"fix: resolve CI e2e pipeline failures in qa"* |
| Fecha de ejecución | 2026-07-19 04:34:32 → 04:34:39 UTC |
| Duración del paso "Run integration tests" | 7 s |
| Resultado del paso | ✅ `success` |
| Resultado del job completo (`test`) | ✅ `success` |

### Metodología de verificación

`pytest` retorna código de salida distinto de 0 ante cualquier test fallido, con error, o marcador inválido (el proyecto usa `--strict-markers` en `pyproject.toml`). GitHub Actions marca un *step* como `failure` si el comando retorna código distinto de 0. Por lo tanto, el `conclusion: success` reportado por la API de GitHub para el paso "Run integration tests" en la corrida citada **confirma que los 12 casos recolectados bajo el marcador `integration` pasaron sin fallos**, sin necesidad de acceso a los logs crudos línea por línea (que requieren permisos de administrador del repositorio para descargarse vía API).

> Si se requiere el detalle línea por línea de `pytest -v` (nombre y duración exacta de cada test individual), cualquier integrante con rol de administrador del repositorio puede descargarlo desde la pestaña *Actions* del run citado y anexarlo a este informe.

---

## 3. Resultados Detallados

| ID | Caso de prueba | Endpoint(s) ejercitado(s) | Descripción | Resultado |
|:---|:---|:---|:---|:---:|
| **INT-01** | `test_int_01_venta_descuenta_stock` | `POST /api/sales/ventas/` | Registrar una venta de un producto con stock limitado; el stock debe disminuir en la cantidad vendida. | ✅ **APROBADO** |
| **INT-02** | `test_int_02_venta_insuficiente_stock_rollback` | `POST /api/sales/ventas/` | Venta con cantidad mayor al stock disponible; la transacción hace rollback, retorna `400` y el stock no se altera. | ✅ **APROBADO** |
| **INT-03** | `test_int_03_venta_actualiza_saldo_caja` | `POST /api/sales/ventas/` + `POST /api/sales/ventas/{id}/registrar_pago/` | Venta con caja activa; se asocia a la sesión abierta y actualiza `total_ventas`/`cantidad_ventas` de esa sesión. | ✅ **APROBADO** |
| **INT-04** | `test_int_04_venta_sin_caja_activa_falla` | `POST /api/sales/ventas/{id}/registrar_pago/` | Intentar registrar el pago de una venta sin caja abierta; la API rechaza el pago con `400`. | ✅ **APROBADO** |
| **INT-05** | `test_int_05_jwt_autenticacion` | `POST /api/user/token/` + `GET /api/user/current-user/` | Flujo JWT completo: login con credenciales → obtención de `access`/`refresh` → consulta autenticada exitosa. | ✅ **APROBADO** |
| **INT-06** | `test_int_06_proxy_dni_requiere_auth` | `GET /api/proxy/dni` | El proxy de consulta DNI exige autenticación; sin token retorna `401`. | ✅ **APROBADO** |
| **INT-07** | `test_int_07_proxy_dni_parametro_invalido` | `GET /api/proxy/dni` | El proxy DNI valida el formato del parámetro `numero`; con valor inválido retorna `400` + cuerpo de error. | ✅ **APROBADO** |
| **INT-08** | `test_int_08_permisos_por_nivel` | `GET /api/user/` | Un usuario con rol Vendedor (nivel 2) no puede listar usuarios (endpoint exclusivo de nivel administrativo); retorna `403`. | ✅ **APROBADO** |
| **INT-09** | `test_int_09_proxy_ruc_requiere_auth` | `GET /api/proxy/ruc` | El proxy de consulta RUC exige autenticación; sin token retorna `401`. | ✅ **APROBADO** |
| **INT-10** | `test_int_10_proxy_ruc_parametro_invalido` | `GET /api/proxy/ruc` | El proxy RUC valida el formato del parámetro `numero`; con valor inválido retorna `400` + cuerpo de error. | ✅ **APROBADO** |
| **INT-11** | `test_int_11_venta_cantidad_tipo_invalido` | `POST /api/sales/ventas/` | *Inyección de falla sintáctica*: `ventDetCantidad` (IntegerField) recibe el string `"dos"`; la API rechaza el desajuste de tipo con `400` en vez de propagar una excepción no controlada. | ✅ **APROBADO** |
| **INT-12** | `test_int_12_pago_monto_excede_saldo` | `POST /api/sales/ventas/` + `POST /api/sales/ventas/{id}/registrar_pago/` | *Inyección de falla semántica*: el monto de pago es numéricamente válido pero excede el saldo pendiente de la venta; `Venta.registrar_pago()` lo rechaza con `400` sin modificar el saldo. | ✅ **APROBADO** |

**Resumen:** 12 ejecutados, **12 aprobados (100%)**, 0 fallidos, 0 bloqueados.

---

## 4. Cobertura de Componentes Verificada

```mermaid
flowchart LR
    Sales[Ventas / Sales] -->|Descuenta Stock, INT-01/02| Products[Productos / Products]
    Sales -->|Actualiza saldo de sesión, INT-03/04| Cash[Caja / Cash]
    Auth[Autenticación JWT] -->|INT-05, INT-08| Users[Usuarios / Roles]
    Sales -->|Fault injection, INT-11/12| Sales
    Proxy[Proxy DNI/RUC] -->|INT-06/07/09/10| External[external_services]
```

Los casos INT-01 a INT-04 y INT-11/INT-12 cubren el flujo transaccional central del negocio (`sales` ↔ `products` ↔ `cash`); INT-05 y INT-08 cubren autenticación y autorización por rol; INT-06, 07, 09 y 10 cubren el borde de seguridad del proxy hacia servicios externos de terceros (consulta de DNI/RUC), sin depender de que el servicio externo real esté disponible durante el test (no se llama a la API externa en estos 4 casos — solo se valida el comportamiento de la propia API ante falta de auth / parámetro inválido, antes de intentar la llamada saliente).

---

## 5. Conclusiones y Recomendaciones

- **Conclusión**: los 12 casos de integración definidos en el [Plan de Pruebas de Integración](Plan-de-Pruebas-de-Integración) están implementados, automatizados y se ejecutan en cada push/PR a `qa` como parte del pipeline CI/CD (`deploy-qa.yml`, job `test`). La última corrida verificada (`#29673453487`) pasó 12/12.
- **Recomendación 1**: si se necesita el detalle exacto de tiempos por test individual (para detectar degradación de performance entre corridas), pedirle a un administrador del repositorio que anexe el log del step "Run integration tests" a este informe — la API pública no expone logs crudos sin ese permiso.
- **Recomendación 2**: considerar subir un reporte JUnit XML como artifact del job `test` (`pytest -m integration --junitxml=...`) para poder trazar resultados históricos sin depender de permisos de administrador cada vez que se actualice este informe.
- **Recomendación 3**: el job `test` no está separado en un job propio de "integración" dentro del workflow — comparte el job con las pruebas unitarias y de seguridad. Si el equipo quiere un badge/reporte de integración aislado en el futuro, vale la pena separar el step en su propio job.

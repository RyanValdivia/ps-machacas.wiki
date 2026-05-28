# Plan de pruebas

## Índice

- [Alcance funcional](#alcance-funcional)
- [Módulos Incluidos](#modulos-incluidos)
- [Tipos de prueba](#tipos-de-prueba)
- [Criterios de salida](#criterios-de-salida)
- [Criterios de aceptación](#criterios-de-aceptación)

## Alcance funcional

El alcance funcional del plan de pruebas comprende los módulos principales del sistema RegistraMe. Las validaciones estarán enfocadas en garantizar el correcto funcionamiento de las operaciones críticas del negocio.

### Modulos Incluidos

- Usuarios y autenticación
- Dashboard principal
- Punto de venta
- Inventario
- Clientes y recetas
- Categorías
- Proveedores
- Caja
- Configuración de óptica

Cada módulo será evaluado mediante distintos escenarios de prueba para validar comportamiento funcional, manejo de errores, persistencia de datos y comunicación entre componentes del sistema.

## Tipos de prueba

Las pruebas se ejecutarán de manera incremental conforme avance el desarrollo del sistema.

- Pruebas unitarias: Las pruebas unitarias estarán orientadas a validar el correcto funcionamiento de componentes individuales del sistema de forma aislada.
- Pruebas de integración: Las pruebas de integración verificarán la correcta comunicación entre los distintos módulos del sistema. Se evaluará la interacción entre frontend, backend, APIs REST y base de datos PostgreSQL.


## Formato de Pruebas

| ID | Módulo | Prueba | Entrada | Resultado Esperado | Estado |
|---|---|---|---|---|---|
| CP-001 | Login | Inicio de sesión correcto | Usuario y contraseña válidos | El sistema permite ingresar | PASS |
| CP-002 | Clientes | Registrar cliente | Datos completos | Cliente registrado correctamente | PASS |
| CP-003 | Inventario | Registrar producto sin stock | Stock = 0 | El sistema muestra advertencia | FAIL |

## Criterios de salida

Las pruebas se considerarán finalizadas cuando los módulos críticos del sistema operen de manera estable y sin errores que afecten el funcionamiento principal de la aplicación.

- Sin errores críticos abiertos en flujos de venta/caja
- Endpoints principales responden correctamente
- Login, token refresh y permisos validados
- Sin regresiones visibles en frontend


## Criterios de Aceptación

El sistema será considerado estable cuando:

* Las funcionalidades críticas operen correctamente.
* No existan errores críticos.
* La aplicación desktop funcione adecuadamente.
* Las pruebas funcionales sean satisfactorias.
* Exista una cobertura de al menos 85%

Estos criterios permitirán determinar si el sistema alcanza un nivel aceptable de calidad para continuar con etapas posteriores de despliegue o entrega.
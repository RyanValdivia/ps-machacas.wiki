# Plan de pruebas
![Django](https://img.shields.io/badge/Django-Backend-green)
![React](https://img.shields.io/badge/React-Frontend-blue)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Database-blue)
![Tauri](https://img.shields.io/badge/Tauri-Desktop-orange)
![Tests](https://img.shields.io/badge/Coverage-85%25-brightgreen)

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


## Criterios de salida

Las pruebas se considerarán finalizadas cuando los módulos críticos del sistema operen de manera estable y sin errores que afecten el funcionamiento principal de la aplicación.

- Sin errores críticos abiertos en flujos de venta/caja
- Endpoints principales responden correctamente
- Login, token refresh y permisos validados
- Sin regresiones visibles en frontend

## Entorno de Pruebas

### Hardware
- PC con Windows 10/11
- 8 GB RAM mínimo


## Criterios de Aceptación

El sistema será considerado estable cuando:

* Las funcionalidades críticas operen correctamente.
* No existan errores críticos.
* La aplicación desktop funcione adecuadamente.
* Las pruebas funcionales sean satisfactorias.
* Exista una cobertura de al menos 85%

Estos criterios permitirán determinar si el sistema alcanza un nivel aceptable de calidad para continuar con etapas posteriores de despliegue o entrega.
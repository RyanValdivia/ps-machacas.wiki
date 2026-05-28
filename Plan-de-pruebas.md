# Plan de pruebas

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

- Pruebas unitarias
- Pruebas de integración

## Criterios de entrada

- Migraciones aplicadas
- Backend en `8000`
- Frontend en `5173` o app Tauri iniciada
- Base de datos accesible

## Criterios de salida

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
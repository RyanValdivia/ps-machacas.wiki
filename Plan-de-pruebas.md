# Plan de pruebas

## Alcance funcional

- Autenticación y autorización (`/api/user/`)
- Gestión de clientes y recetas (`/api/clients/`)
- Gestión de productos/categorías/lunas (`/api/products/`, `/api/categories/`, `/api/lunas/`)
- Ventas e impresión (`/api/sales/`)
- Caja (`/api/cash/`)
- Proveedores (`/api/suppliers/`)
- Configuración de óptica (`/api/opticalcenter/`)

## Tipos de prueba

- Unitarias backend por app
- Integración API + frontend
- Regresión sobre flujos críticos
- Smoke en app desktop Tauri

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

## Casos críticos mínimos

- Login válido/inválido
- Registro/edición/eliminación de usuario
- Registro de cliente
- Creación de venta con detalles
- Apertura y cierre de caja
- Consulta de reportes/tableros principales

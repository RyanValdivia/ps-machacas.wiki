# Información del proyecto

## Nombre

**RegistraMe**

## Objetivo

Centralizar la operación de una óptica: usuarios, clientes, productos, ventas, caja, proveedores y configuración óptica.

## Arquitectura

- `backend/`: API REST en Django
- `frontend/`: SPA en React + TypeScript
- `frontend/src-tauri/`: contenedor desktop con Tauri para Windows

## Capturas puntuales

![Dashboard principal](images/Dashboard_Principal.png)
![Punto de venta](images/Punto_Venta.png)
![Clientes](images/Clientes.png)
![Reportes](images/Reportes.png)

## Módulos principales backend

- `users`
- `clients`
- `products`
- `categories`
- `suppliers`
- `sales`
- `cash`
- `opticalCenter`
- `external_services`
- `sequences`

## Endpoints base

Bajo prefijo `/api/`:

- `/categories/`
- `/products/`
- `/clients/`
- `/user/`
- `/sales/`
- `/suppliers/`
- `/cash/`
- `/proxy/`
- `/opticalcenter/`
- `/lunas/`

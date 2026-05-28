# Pruebas

## Backend

```powershell
cd backend
.\.venv\Scripts\Activate.ps1
python manage.py test
```

## Frontend

Actualmente el proyecto expone lint/build:

```powershell
cd frontend
npm run lint
npm run build:check
```

## Validaciones recomendadas

- Login y refresh JWT
- CRUD de usuarios
- Flujo de ventas y detalle
- Apertura/cierre de caja
- Carga de imágenes/media
- Integración frontend con API (`VITE_API_URL`)

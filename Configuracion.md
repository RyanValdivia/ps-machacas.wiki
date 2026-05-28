# Configuración

## Variables backend

`backend/registrame/settings.py` usa estas variables (con defaults):

- `DB_ENGINE=django.db.backends.postgresql`
- `DB_NAME=registrame_db`
- `DB_USER=postgres`
- `DB_PASSWORD=`
- `DB_HOST=127.0.0.1`
- `DB_PORT=5433`

También existe `backend/.env.development` como referencia de desarrollo.

## Variables frontend

- `VITE_API_URL` (default: `http://localhost:8000/api`)
- `VITE_ENVIRONMENT` (default: `development`)

## Puertos por defecto

- Backend Django: `8000`
- Frontend Vite: `5173`
- PostgreSQL: `5433`

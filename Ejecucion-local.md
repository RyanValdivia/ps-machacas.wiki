# Ejecución local

## Modo web (backend + frontend)

### 1) Backend

```powershell
cd backend
.\.venv\Scripts\Activate.ps1
python manage.py migrate
python manage.py runserver 127.0.0.1:8000
```

### 2) Frontend

En otra terminal:

```powershell
cd frontend
npm run dev
```

### 3) Acceso

- Frontend: `http://localhost:5173`
- API: `http://localhost:8000/api`

## Administración Django

```powershell
cd backend
python manage.py createsuperuser
```

# Requisitos e instalación

## Requisitos

- Python 3.11+
- Node.js 20+
- npm 10+
- PostgreSQL (modo web)
- Rust toolchain (solo para Tauri)

## Clonar repositorio

```powershell
git clone <url-del-repo>
cd ps-machacas
```

## Instalar backend

```powershell
cd backend
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

## Instalar frontend

```powershell
cd frontend
npm install
```

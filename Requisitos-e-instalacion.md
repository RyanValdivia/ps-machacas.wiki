# Requisitos e instalacion

## Requisitos base

- Python 3.12+
- Django 6.0 (se instala con requirements)
- PostgreSQL, MySQL/MariaDB o SQLite (dev)
- Git

## Instalacion (entorno local)

```bash
git clone https://github.com/healthchecks/healthchecks.git
cd healthchecks
python -m venv .venv
```

Activar entorno virtual:

- Linux/macOS:

```bash
source .venv/bin/activate
```

- Windows (PowerShell):

```powershell
.\.venv\Scripts\Activate.ps1
```

Instalar dependencias:

```bash
pip install wheel
pip install -r requirements.txt -r requirements-dev.txt
```

Inicializar base de datos y usuario admin:

```bash
python manage.py migrate
python manage.py createsuperuser
```

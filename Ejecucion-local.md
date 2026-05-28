# Ejecucion local

## Levantar el sistema

```bash
python manage.py runserver
```

Aplicacion disponible en:

- `http://localhost:8000`
- Admin Django: `http://localhost:8000/admin/`

## Comandos utiles de operacion

Enviar alertas en modo local:

```bash
python manage.py sendalerts
```

Enviar reportes pendientes una vez:

```bash
python manage.py sendreports
```

Modo continuo de reportes:

```bash
python manage.py sendreports --loop
```

SMTP listener para pings por correo:

```bash
python manage.py smtpd --port 2525
```

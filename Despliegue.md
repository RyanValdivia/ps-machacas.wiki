# Despliegue

## Opciones de despliegue

- Despliegue con Python + servidor WSGI (uWSGI / gunicorn)
- Despliegue con Docker (imagen oficial)

## Recomendaciones para produccion

- No usar `runserver` en produccion.
- Configurar reverse proxy (nginx/HAProxy/Caddy).
- Definir `DEBUG=False` y `ALLOWED_HOSTS`.
- Ejecutar migraciones en cada release.
- Mantener procesos de alertas/reportes activos.

## Comandos tipicos de upgrade

```bash
python manage.py compress
python manage.py collectstatic
python manage.py migrate
```

## Procesos que deben quedar corriendo

```bash
python manage.py sendalerts
python manage.py sendreports --loop
```

## Despliegue con Docker

Healthchecks publica imagenes preconstruidas y Dockerfile de referencia.

Referencia:
- https://github.com/healthchecks/healthchecks/tree/master/docker
- https://hub.docker.com/r/healthchecks/healthchecks

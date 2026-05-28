# Configuracion

Healthchecks soporta configuracion por variables de entorno y por archivo `hc/local_settings.py`.

## Orden de prioridad

Si una configuracion existe en ambos, **prevalece `local_settings.py`**.

## Pasos recomendados

1. Copiar `hc/local_settings.py.example` a `hc/local_settings.py`.
2. Definir valores base (`DEBUG`, `ALLOWED_HOSTS`, correo SMTP, etc.).
3. Guardar secretos fuera del repositorio.

## Parametros importantes

- Correo saliente (`EMAIL_HOST`, `EMAIL_PORT`, `EMAIL_HOST_USER`, `EMAIL_HOST_PASSWORD`)
- Sitio raiz (`SITE_ROOT`)
- Seguridad (`DEBUG=False` en produccion, `ALLOWED_HOSTS` correcto)

## Panel de administracion

Para acceder al panel:

1. Crear superusuario (`python manage.py createsuperuser`)
2. Iniciar sesion en la web
3. Abrir `Account -> Site Administration`

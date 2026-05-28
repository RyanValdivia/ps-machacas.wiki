# Pruebas

## Suite de pruebas

Ejecutar pruebas del proyecto:

```bash
python manage.py test
```

## Flujo QA recomendado

1. Actualizar rama de trabajo y dependencias.
2. Ejecutar pruebas locales antes de push.
3. Abrir PR hacia rama `qa`.
4. Validar resultados de pipeline en GitHub Actions.
5. Aprobar merge solo si todas las pruebas pasan.

## Cobertura

El objetivo de cobertura del equipo se mantiene en **85%** como meta de control en los sprints de QA.

## Evidencias

Registrar por sprint:

- logs de ejecucion,
- capturas del pipeline,
- defectos encontrados y estado,
- modulos cubiertos por pruebas.

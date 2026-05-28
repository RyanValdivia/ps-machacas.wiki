# Despliegue

## App desktop (Tauri)

La app desktop usa Tauri y binarios embebidos para backend y PostgreSQL en `frontend/src-tauri/binaries`.

```powershell
cd frontend
npm run tauri dev
```

## Detalles importantes

- En desarrollo, Tauri levanta también Vite (`beforeDevCommand`).
- Primera ejecución puede tardar más por inicialización/migraciones.
- El backend embebido levanta en `127.0.0.1:8000`.
- PostgreSQL embebido usa `127.0.0.1:5433`.

## Empaquetado

```powershell
cd frontend
npm run tauri build
```

Genera instaladores según target configurado en `src-tauri/tauri.conf.json`.

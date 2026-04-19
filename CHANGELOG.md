# Changelog — B737 NG Normal Checklist App

## v1.0 — 2026-04-19
Primera versión funcional.

### Funcionalidades
- 12 fases del checklist: Preflight, Before Start, Before Taxi, Delayed Engine Start, Before Takeoff, After Takeoff, Descent, Approach, Landing, Shutdown, Secure, First Departure of the Day.
- 75 ítems en total, con etiqueta, valor requerido y responsable (C, F/O, PM, PF).
- Tap para marcar cada ítem: rojo (pendiente) → verde (completado).
- Navegación por pestañas (tabs) con indicador rojo/verde por fase.
- Barra de progreso global (ej. 9 / 75).
- Botón "Next phase ›" para avanzar a la siguiente fase.
- Reset por fase y reset global.
- Estado guardado automáticamente en el navegador (localStorage) — persiste entre recargas.
- Diseño mobile-first, funciona offline como archivo HTML único.
- Meta tags para "Add to Home Screen" en iOS (experiencia tipo app).

### Archivos
- `index.html` — versión actual, editable.
- `versions/checklist-v1.0.html` — copia congelada de la v1.0.

### Hardening de seguridad (aplicado post-release)
- Content Security Policy (CSP) restrictiva — bloquea scripts/estilos externos, `eval`, frames.
- `X-Content-Type-Options: nosniff` y `referrer: no-referrer`.
- Acceso a `localStorage` totalmente envuelto en `try/catch` (fix para Safari iOS en `file://`).
- Mensaje de diagnóstico visible si JavaScript no se ejecuta.
- Repo público con GitHub Secret Scanning + Push Protection activos.
- GitHub CodeQL code scanning en cada push (workflow en `.github/workflows/codeql.yml`).

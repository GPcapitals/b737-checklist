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

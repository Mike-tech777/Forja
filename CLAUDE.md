# Forja (tracker de entrenamiento, PWA)
App web de un solo `index.html` + `sw.js` (service worker) + `manifest.json`. Guarda en el móvil (IndexedDB); `supabase/` tiene funciones de servidor, sin revisar.

- Cada cambio visible exige subir la versión de la caché en `sw.js` (`sw cache vNN`); si no, los móviles siguen con la vieja.
- Los commits llevan el número de versión (`feat: v21 — …`).
- `supabase/` está en `.gitignore` a propósito: no lo subas ni lo pegues en ninguna salida.
- Sin tests. Prueba en el navegador, también en móvil y con letra grande.

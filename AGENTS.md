# AGENTS.md — openhugo

Reglas de trabajo y de **control de coste de tokens** para los agentes de código.

## Control de coste (importante)

- **Nunca leas archivos generados o grandes**: `node_modules/`, `public/`, `resources/`, `static/css/tailwind.css` (CSS compilado), `static/js/tailwind-browser.js`, `package-lock.json`, `*.log`.
- Si necesitas los estilos, lee la **fuente**: `assets/css/tailwind.css`.
- Si necesitas ver el contenido generado, usa `grep`/`head` con límites (máx. ~50 líneas), nunca el archivo entero.
- Si una salida de herramienta es enorme, trúncala tú mismo antes de seguir.
- No adjuntes capturas de pantalla a menos que sea imprescindible; si lo haces, que sean pequeñas (la config ya las redimensiona).
- Mantén las sesiones cortas: una sesión por tarea. No arrastres historial de horas.

## Proyecto

- Sitio estático con **Hugo** (v0.163 extended), sin tema externo; layouts propios en `layouts/`.
- **Tailwind CSS v4**: tokens en `@theme` y componentes como `@utility` en `assets/css/tailwind.css`.
- En desarrollo se usa `@tailwindcss/browser` (solo con `hugo.IsServer`) para previsualizar clases en vivo.
- Devtools propias: paquete `openhugo-devtools` (inspector visual). Arranque todo con `npm run dev`.
- Idioma de la web: español. Commits en español, descriptivos.

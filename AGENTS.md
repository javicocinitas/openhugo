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

## Identificación de elementos en layouts (data-dv)

- Todo elemento de `layouts/**/*.html` que necesite ser referenciable (por el inspector visual o por ti) lleva **`data-dv="N"`**: N numérico, único **por archivo**, monotónico y **nunca reutilizado**.
- Al añadir un elemento nuevo en un layout: asigna el siguiente `data-dv` libre de ese archivo (`max` entre el marcador `{{/* openhugo-devtools:dv-next=N */}}` y el `data-dv` más alto existente, +1) y **actualiza el marcador**. Colocación del marcador: en plantillas `{{ define ... }}` va **dentro del bloque, justo tras la primera línea**; en el resto (baseof, partials), al final del archivo. **Nunca** lo escribas como comentario HTML `<!-- ... -->`: el texto literal fuera de un `{{ define }}` hace que Hugo no envuelva con `baseof.html` y la página queda en blanco. No reutilices números de elementos borrados.
- **Nunca pongas `data-dv` dentro de `{{ range }}` / `{{ if }}` / `{{ with }}`**: se repetiría en el DOM al renderizar. Esos elementos se referencian por selector posicional (`tag:nth-child(n)`) y el puente los marca `inRange: true`.
- Para referirte a un elemento en instrucciones o en el JSON de "Copiar ref" del inspector, usa `{ filePath, dv }` (ej. `layouts/index.html` + `data-dv="7"`); el selector posicional es sólo fallback de elementos sin etiquetar.
- Si la ref trae **`inRange: true`**, el elemento está dentro de un `{{ range }}`/`{{ if }}`/`{{ with }}`: **no le asignes `data-dv`** (se repetiría en el DOM). Edita los datos por instancia (texto, url, clases que vienen de `{{ .campo }}`) en el `.md` de `content/` indicado en `contentFile`; si cambias la plantilla del bucle, el cambio afecta a **todos** los elementos que renderiza.
- No uses el `id` HTML como identificador de trabajo del devtools (puede ser un anchor `#hero`); el identificador es `data-dv`.

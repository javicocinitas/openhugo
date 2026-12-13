# HANDOFF — openhugo (guion para nueva conversación)

> Pega este archivo (o el bloque de abajo) al inicio de una sesión nueva de OpenCode para recuperar contexto en segundos.

## Qué es esto

Sitio estático de prueba con **Hugo v0.163 + Tailwind CSS v4** (sin tema externo) + **inspector visual propio** (`openhugo-devtools`) para editar clases en vivo y guardarlas directo en `layouts/`.

## Arranque (un comando)

```bash
cd "/Users/javi/Documents/Proyecto predeterminado/openhugo"
npm run dev        # lanza: hugo :1313 + bridge :3000 + tailwind watch
```

- Web: http://localhost:1313
- Puente devtools: http://localhost:3000 (`/health`, `/visual-inspector.js`, `POST /save`)

## Usar el inspector visual

1. Hard refresh en el navegador (`Cmd+Shift+R`).
2. Botón flotante: círculo negro 24px, centrado a la derecha (verde = modo inspección activo).
3. Clic en él → modo inspección → clic en cualquier elemento → panel centrado con archivo fuente, jerarquía, clases coloreadas por categoría.
4. Edita clases en vivo (se aplican al instante; el modo navegador de Tailwind compila clases nuevas) → **Guardar** → escribe en el `layouts/` correcto (splice quirúrgico, no rompe `{{ }}`).
5. Si el elemento está en un `{{ range }}`, el panel avisa "afecta a N elementos" y edita la plantilla compartida.

## Arquitectura clave

- `assets/css/tailwind.css` — **fuente única de estilos**: tokens en `@theme`, componentes (`btn`, `card`, `badge`, `container-max`…) como `@utility`. NUNCA editar `static/css/tailwind.css` (es generado).
- `layouts/_default/baseof.html` — inyecta el inspector y el modo navegador de Tailwind **solo si `hugo.IsServer`**.
- `layouts/index.html`, `_default/list.html`, `_default/single.html`, `partials/header|footer.html`.
- `content/` — MD con frontmatter (secciones: sobre, proyectos, blog, contacto).
- `openhugo-devtools/` (repo hermano, en GitHub `javicocinitas/openhugo-devtools`, **v0.5.0** en desarrollo vía `file:../openhugo-devtools`): `src/bridge.js` (puente), `src/emmet.js` (Emmet), `src/content.js` (listar/validar .md), `src/public/visual-inspector.js` (panel), `src/public/content-editor.html|js` (editor de content), `cli.js` (`devtools dev`). Docs: `README.md` + `DECISIONS.md` del paquete.
- **v0.3.0 retiró el asistente IA** (inestable, rompía estructuras). Endpoints que quedan: `POST /save` (clases), `POST /delete` (bloquea solo plantillas de bloque desbalanceadas), `POST /insert-html` (rechaza `{{ }}`), `POST /save-markdown` (edita/crea `.md` en `content/`), `POST /emmet` (abreviatura → HTML). Todas las escrituras usan splice por offsets + guardas.
- **v0.4.0 añade Emmet en el panel** (sección "＋ Bloque nuevo"): seleccionas un elemento, escribes la abreviatura (`sec>h2+p`), eliges posición (por defecto *después* del elemento), Previsualizar (en vivo) → Insertar (`/insert-html`). Snippets propios en `devtools.config.json` (`emmet.snippets`); por defecto solo `sec` → `section.container-max.section-py`.
- **v0.5.0 añade el editor de content/**: página en `http://localhost:3000/content` (lista de .md con título, edición completa, vista previa markdown, nuevo .md con `draft=true`) y botón "✎ Textos (content/)" en el panel que abre el .md de la página actual. Guarda vía `/save-markdown` **validando el frontmatter TOML antes de escribir** (si está roto: 400 y archivo intacto) y `POST /undo-markdown` deshace la última edición.
- **Regla de contenido**: layouts sin texto hardcodeado — los textos viven en `content/*.md` (frontmatter `[params...]` + cuerpo) y los layouts solo imprimen variables (`{{ .Params... }}`, `{{ .Content }}`).

## Reglas de coste (importante)

- Modelo por defecto: **mistral-medium** (económico). Para arquitectura/refactor complejo: agente `senior` o `/model mistral/mistral-large-latest`.
- **No leer archivos generados/grandes**: `node_modules/`, `public/`, `static/css/tailwind.css`, `static/js/tailwind-browser.js`, `package-lock.json`, logs. Ver `AGENTS.md` y `opencode.jsonc` (tool_output truncado, compactación auto, watcher ignore).
- Sesiones cortas, una por tarea.

## v0.6.0 — Panel con tres pestañas + referencia copiable

- **Pestañas**: Estilo (jerarquía + editor de clases; se abre siempre al seleccionar elemento), ＋ Bloque (Emmet), ✎ Textos (abrir editor de content/).
- **Cabecera fija**: archivo + referencia corta del elemento (`section.card`) + botón **⧉ Copiar ref**, que copia un JSON `{ url, filePath, selector, index, matchCount, contentFile, outerHTML }` para pegarlo en una IA externa y que localice el elemento sin tocar el puente.

## v0.6.1 — Ajustes de UI del panel

- Cabecera: archivo + elemento corto + **Copiar ref** (botón pequeño, sin icono; copia el JSON para IA externa). Aviso de plantilla compartida en texto regular: "Cambio múltiple (N elementos)".
- Pestaña Estilo: jerarquía sólo de los padres (sin repetir el elemento) + editor de clases con **una clase por línea** (fondo blanco, sin padding, semibold 14px; al guardar se unen con espacios).
- Toasts y avisos sin emojis.

## v0.6.2 — Fix del selector que cruza archivos + panel simplificado

- **Fix**: `main > div` (en `baseof.html`) + `section > div` (en la página) daba 404 al guardar; el puente ahora prueba el selector recortando padres por la izquierda. Test nuevo (25/25 OK).
- **Panel**: fuera la jerarquía de la pestaña Estilo (el elemento ya está en la cabecera); editor de clases de nuevo en una línea, fondo blanco, **sin borde**, semibold 14px; aviso "Cambio múltiple (N elementos)" en regular; Copiar ref pequeño y sin icono.

## v0.6.3 — Fix: el botón flotante desaparecía

Un `console.log` de depuración seguía referenciando `hierEl` (eliminada en 0.6.2) → `ReferenceError` en `buildUI()` → el botón flotante nunca aparecía. Corregido y verificado en navegador real: consola limpia, botón presente, panel abre con las 3 pestañas y carga las clases bien.

## v0.6.4 — Sin aviso de "cambio múltiple"

El aviso daba falsos positivos (contaba repeticiones del selector en el DOM, no bucles reales). Quitado. Pendiente: que el puente detecte si el nodo está dentro de un `{{ range }}` leyendo el archivo (ver DECISIONS.md del paquete). La cabecera queda limpia: archivo + elemento + Copiar ref.

## Nota de cierre (2026-12-13)

Experimento cerrado: el asistente IA del panel (v0.2.0) se retiró en v0.3.0 por inestabilidad estructural (errores de anidado/plantillas no asumibles en webs profesionales). El flujo definitivo y estable es **100% determinista**: inspector de clases (splice quirúrgico) + **Emmet** para bloques nuevos (v0.4.0) + **editor de content/** (v0.5.0, con validación de frontmatter y undo). Ver `DECISIONS.md` de `openhugo-devtools` (entrada de cierre). Si se usa IA en el futuro: sólo como chat aparte, nunca escribiendo archivos.

## Backlog / próximos pasos

1. **Componentes como partials de Hugo** (`layouts/partials/card.html`, `btn.html`…): el puente ya busca en todo `layouts/`, así que seguirá funcionando.
2. **CMS Fase 2**: listar/editar MD con frontmatter seguro desde el panel (hoy solo vía IA con `markdown`), subida de imágenes a `static/img/` desde el panel (endpoint `/upload-image`), git push automático, deploy vía GitHub Actions → Netlify/Cloudflare Pages.
3. ~~Asistente IA~~ → retirado en v0.3.0. **Emmet en el panel → hecho en v0.4.0**. **Editor de `content/*.md` → hecho en v0.5.0** (`/content` + `/content-list` + `/content-file` + `/save-markdown` con validación TOML + `/undo-markdown`).
4. Modo claro/oscuro del sitio y del panel.
5. Idiomas: un `content/` por lengua en `hugo.toml` (Hugo multilingüe nativo).

## Repos

- `github.com/javicocinitas/openhugo` (este proyecto, rama master, limpio)
- `github.com/javicocinitas/openhugo-devtools` (tags v0.1.0–v0.1.4)

## Prompt sugerido para la nueva sesión

> "Proyecto openhugo (Hugo + Tailwind v4 + inspector visual openhugo-devtools v0.1.4). Lee HANDOFF.md y AGENTS.md. Arranca con `npm run dev` si no está corriendo. Hoy quiero: [TU TAREA]. No leas archivos generados; modelo medium salvo que pidas lo contrario."

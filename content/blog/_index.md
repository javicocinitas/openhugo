+++
title = 'Blog'
description = 'Notas y artículos.'
date = 2026-12-08T11:30:00+01:00
draft = false
+++

# Blog

Artículos y notas sueltas sobre diseño, desarrollo y herramientas.

## Últimos artículos

{{ range .Pages }}
- [{{ .Title }}]({{ .Permalink }}) — {{ .Date.Format "2 de enero de 2006" }}
{{ end }}

+++
title = 'Inicio'
description = 'Bienvenido a openhugo, mi sitio de prueba con Hugo y OpenCode.'
date = 2026-12-08T10:00:00+01:00
draft = false
slug = 'inicio'

# Textos de la home: el layout solo imprime variables, los textos viven aquí.

[params.hero]
etiqueta = 'Proyecto personal · openhugo'
titulo = 'Hugo + OpenCode'
titulo_destacado = 'sin dependencias de tema'
subtitulo = 'Web de prueba para validar el flujo de trabajo con <strong>Hugo</strong> y <strong>OpenCode</strong>. Diseño construido desde cero con Tailwind CSS y tipografía variable Plus Jakarta Sans.'

[[params.hero.botones]]
texto = 'Ver proyectos'
url = '/proyectos/'
clase = 'btn btn-primary btn-md rounded-full'

[[params.hero.botones]]
texto = 'Sobre mí'
url = '/sobre/'
clase = 'btn btn-secondary btn-md bg-amber-300'

[params.proyectos]
titulo = 'Proyectos destacados'
subtitulo = 'Selección de trabajos recientes.'
enlace_texto = 'Ver todos →'
enlace_url = '/proyectos/'
leer_caso = 'Leer caso →'

[params.blog]
titulo = 'Últimas entradas'
subtitulo = 'Notas sueltas sobre diseño y desarrollo.'
enlace_texto = 'Ver blog →'
enlace_url = '/blog/'
+++

# openhugo

Esta es la portada de mi proyecto de prueba construido con **Hugo**.

El objetivo es probar el flujo de trabajo con **OpenCode**: generar contenido, editar layouts, ajustar estilos y desplegar una web estática rápida.

## ¿Qué encontrarás aquí?

- **Sobre mí:** quién soy y qué hago.
- **Proyectos:** una selección de trabajos.
- **Blog:** notas y artículos sueltos.
- **Contacto:** cómo escribirme.

---

Hecho con ❤️, Hugo y OpenCode.

<div class="container-max my-12">
  <section class="bg-primary-50 border border-primary-200 rounded-xl p-6 text-primary-900 shadow-sm">
    <h2 class="text-xl font-bold mb-3">Demo de Tailwind CSS</h2>
    <p class="text-primary-700 mb-4">
      Esta tarjeta está maquetada con clases de <strong>Tailwind CSS</strong>.
    </p>
    <div class="flex flex-wrap gap-3">
      <button class="px-4 py-2 bg-primary-600 text-white rounded hover:bg-primary-700 transition">
        Botón primario
      </button>
      <button class="px-4 py-2 bg-white border border-primary-300 text-primary-600 rounded hover:bg-primary-50 transition">
        Botón secundario
      </button>
      <span class="inline-block px-3 py-1 bg-primary-100 text-primary-700 text-xs rounded-full font-medium">
        Etiqueta
      </span>
    </div>
  </section>
</div>

# Blog de Estudio — Juanma

Blog personal de apuntes y ejercicios de estudio construido con **Astro** y soporte para fórmulas matemáticas en **LaTeX** mediante `remark-math` y `rehype-katex`, desplegado automáticamente en GitHub Pages.

## Estructura del proyecto

```text
/
├── public/                 # Favicons y recursos estáticos
├── src/
│   ├── assets/images/      # Imágenes de los artículos
│   ├── layouts/            # Layout principal y PostLayout para artículos
│   └── pages/
│       ├── index.astro     # Página principal con listado y filtro por categorías
│       └── articulos/      # Artículos en formato Markdown (.md)
├── astro.config.mjs        # Configuración de Astro, GitHub Pages y KaTeX
└── .github/workflows/      # Despliegue automático a GitHub Pages
```

## Comandos

Ejecuta estos comandos desde la carpeta `mi-blog/`:

| Comando           | Acción                                          |
| :---------------- | :---------------------------------------------- |
| `npm install`     | Instala las dependencias del proyecto           |
| `npm run dev`     | Inicia el servidor local en `localhost:4321`    |
| `npm run build`   | Genera la compilación de producción en `./dist` |
| `npm run preview` | Previsualiza la compilación localmente          |

## Cómo agregar un nuevo artículo

Crea un archivo `.md` dentro de `src/pages/articulos/` con el siguiente encabezado (frontmatter):

```markdown
---
layout: ../../layouts/PostLayout.astro
title: "Título del artículo"
description: "Resumen breve del tema."
date: "2026-12-24"
category: "Eléctrica"
---
```

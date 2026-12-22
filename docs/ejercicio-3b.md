# Ejercicio 3B: sitio de rutas en Amazon S3

Publicación del sitio del ejercicio 3A (catálogo de rutas con el tema Minimal Mistakes) en un tercer bucket de S3.

## 1. Preparar el sitio

El tema no trae página de error, y S3 la necesita como documento de error. Se crea `404.md` en la raíz del proyecto:

```yaml
---
title: "Página no encontrada"
layout: single
permalink: /404.html
sitemap: false
---
```

Se crea `_config_s3.yml`, porque en Netlify el `baseurl` ya estaba vacío y solo cambia la `url`:

```yaml
url: "http://iaw-actividad21-3b-nietogonzalezluis.s3-website-us-east-1.amazonaws.com"
baseurl: ""
```

Se compila:

```bash
JEKYLL_ENV=production bundle exec jekyll build --config _config.yml,_config_s3.yml --destination _site
```

## 2. Bucket, alojamiento web y política

Bucket `iaw-actividad21-3b-nietogonzalezluis` en `us-east-1`, con el acceso público desactivado, el alojamiento web estático habilitado (`index.html` y `404.html`) y una política que permite `s3:GetObject` a todos los visitantes.

## 3. Subida del sitio

Se sube el **contenido** de `_site`: `index.html`, `404.html`, `assets/`, `rutas/`, `consejos/` y `acerca-de/`.

## 4. Comprobación

Se prueban la portada, el catálogo de rutas, cada ficha, las páginas de consejos y "Acerca de", y una dirección inexistente.

!!! note "Enlaces con barra final"
    Todas las páginas del sitio tienen una dirección que termina en `/`, con lo que S3 sirve su `index.html` sin cambios.

## Conclusiones

El mismo sitio se publica en Netlify, con despliegue automático desde GitHub, y en S3, con subida manual.

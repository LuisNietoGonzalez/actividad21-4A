# Ejercicio 2B: tema Lagrange en Amazon S3

Publicación del sitio con el tema Lagrange del ejercicio 2A en un bucket de S3, distinto del del 1B.

## 1. Preparar el sitio

El sitio del 2A compila en `docs/` y usa el `baseurl` `/actividad21-2A`. Para S3 se crea `_config_s3.yml`:

```yaml
url: "http://iaw-actividad21-2b-nietogonzalezluis.s3-website-us-east-1.amazonaws.com"
baseurl: ""
```

Se compila forzando la salida a `_site`, para no tocar la carpeta `docs` que usa GitHub Pages:

```bash
JEKYLL_ENV=production bundle exec jekyll build --config _config.yml,_config_s3.yml --destination _site
```

## 2. Crear el bucket y activar el alojamiento web

Bucket `iaw-actividad21-2b-nietogonzalezluis` en `us-east-1`, con el acceso público desactivado y el alojamiento web estático habilitado, con `index.html` y `404.html`. La política es la de lectura pública de los objetos del bucket, igual que en el 1B.

## 3. Problemas encontrados

S3 no resuelve las direcciones como lo hace `jekyll serve`, por lo que hubo que corregir varias cosas:

- **Enlaces sin barra final.** S3 solo sirve `index.html` en las rutas que terminan en `/`. Los `permalink` de las páginas se cambiaron a `/about/`.
- **Enlaces del menú a `.html`.** El tema enlazaba a `/about.html`, y esa ruta no existe. Se cambió por `/about/`.
- **Subida incompleta.** La primera vez no se subió la carpeta `2026/` con los posts y daban 404. Se solucionó subiendo esa carpeta.

!!! tip "Cómo comprobarlo"
    Un `curl -s -o /dev/null -w "%{http_code}"` sobre cada ruta indica si el objeto existe en el bucket.

## 4. Comprobación

Se prueban la portada, `/about/`, `/writing/`, `/contact/`, los tres posts y una dirección inexistente, que debe mostrar la página 404 del tema.

## Conclusiones

El bucket es una copia independiente del sitio. Cada cambio hay que recompilarlo y volver a subirlo a mano.

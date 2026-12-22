# Ejercicio 1B: blog Jekyll en Amazon S3

Publicación del blog Jekyll del ejercicio 1A en un bucket de S3 con alojamiento web estático.

## 1. Preparar el sitio

El blog se publicaba en GitHub Pages con el `baseurl` `/actividad21-1A`. En S3 el sitio queda en la raíz del bucket, así que se crea un archivo de configuración aparte que sobrescribe esas dos claves:

```yaml
url: "http://iaw-actividad21-1b-nietogonzalezluis.s3-website-us-east-1.amazonaws.com"
baseurl: ""
```

Se compila forzando la salida a `_site`:

```bash
JEKYLL_ENV=production bundle exec jekyll build --config _config.yml,_config_s3.yml --destination _site
ls _site/index.html _site/404.html
```

## 2. Crear el bucket

- Nombre: `iaw-actividad21-1b-nietogonzalezluis`, en minúsculas.
- Región: `us-east-1`.
- Se desactiva **Bloquear todo el acceso público**.

!!! warning "Nombre del bucket"
    S3 no admite mayúsculas en el nombre del bucket.

## 3. Alojamiento web estático

En **Propiedades → Alojamiento de sitios web estáticos** se habilita el alojamiento con `index.html` como documento de índice y `404.html` como documento de error. S3 genera el punto de enlace del sitio.

## 4. Política del bucket

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Sid": "LecturaPublica",
    "Effect": "Allow",
    "Principal": "*",
    "Action": "s3:GetObject",
    "Resource": "arn:aws:s3:::iaw-actividad21-1b-nietogonzalezluis/*"
  }]
}
```

| Campo | Qué hace |
|-------|----------|
| `Version` | Versión del lenguaje de políticas |
| `Sid` | Nombre de la regla |
| `Effect` | `Allow` permite la acción |
| `Principal` | `*` significa cualquier visitante |
| `Action` | `s3:GetObject` permite leer objetos |
| `Resource` | Todos los objetos del bucket |

## 5. Subir el sitio

Se sube a la raíz del bucket el **contenido** de la carpeta `_site`, no la carpeta en sí. Es importante que `index.html` quede directamente en la raíz.

## 6. Comprobación

Se abre el punto de enlace del sitio web y se revisa la portada, un post, una página interna y una dirección que no exista, que debe mostrar la página 404 del blog.

## 7. Segunda subida

Se cambia un texto, se recompila y se vuelve a subir. Con la CLI de AWS se haría con un solo comando:

```bash
aws s3 sync _site/ s3://iaw-actividad21-1b-nietogonzalezluis --delete
```

## Conclusiones

En S3 hay que configurar a mano el bucket, la política, el alojamiento web y cada subida. Con GitHub Pages todo eso lo hace la plataforma.

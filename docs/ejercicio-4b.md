# Ejercicio 4B: MkDocs en S3, servido por AWS Amplify y CloudFront

La documentación del ejercicio 4A se sube a un bucket S3 público y se sirve de dos formas a partir del mismo bucket: con **Amplify** (parte A) y con una distribución de **CloudFront** propia (parte B).

- Bucket: `iaw-actividad21-4b-nieto-luis`
- Región: `REGION`

## 1. Compilar la documentación

En `mkdocs.yml`, `site_url` se deja vacío de momento. Con el entorno virtual activado:

```bash
mkdocs build --clean
```

El sitio queda en la carpeta `site/`. La opción `--clean` borra antes los restos de compilaciones anteriores.

> **Captura 1:** salida del comando `mkdocs build --clean`.

## 2. Crear el bucket público

1. **S3 → Crear bucket**, con el nombre `iaw-actividad21-4b-nieto-luis`.
2. En **Permisos**, desactivar **Bloquear todo el acceso público** y confirmar el aviso.
3. En **Propiedades → Alojamiento de sitios web estáticos**, activarlo con documento de índice `index.html` y documento de error `404.html`.
4. En **Permisos → Política del bucket**, pegar:

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Sid": "LecturaPublica",
    "Effect": "Allow",
    "Principal": "*",
    "Action": "s3:GetObject",
    "Resource": "arn:aws:s3:::iaw-actividad21-4b-nieto-luis/*"
  }]
}
```

> **Captura 2:** alojamiento web estático activado y política del bucket.

## 3. Subir la documentación

```bash
aws s3 sync site/ s3://iaw-actividad21-4b-nieto-luis --delete
```

`sync` sube los archivos nuevos o modificados y `--delete` elimina del bucket los que ya no existen en `site/`.

Endpoint web: `http://iaw-actividad21-4b-nieto-luis.s3-website-REGION.amazonaws.com`

> **Captura 3:** la web abierta en el endpoint del bucket.

## 4. Parte A: el bucket alimenta a Amplify

1. **Amplify → Crear aplicación → Amazon S3**.
2. Elegir el bucket, sin prefijo, y poner `main` como nombre de rama.
3. **Guardar e implementar**.
4. Abrir `https://main.XXXX.amplifyapp.com`.

URL obtenida: `PEGAR_URL_AMPLIFY`

> **Captura 4:** la web abierta en Amplify.

### Política del bucket después de Amplify

```json
PEGAR_AQUI_LA_POLITICA_COMPLETA
```

### Qué hace cada regla

- **`LecturaPublica`:** permite que cualquiera (`"Principal": "*"`) lea los objetos del bucket (`s3:GetObject`). Es necesaria para el endpoint web de S3 y para CloudFront usando ese endpoint como origen.
- **Reglas de Amplify:** su principal es el servicio `amplify.amazonaws.com`. Permiten listar el contenido del bucket (`s3:ListBucket`) y leer los archivos (`s3:GetObject`) para copiarlos a su alojamiento. Las condiciones (`Condition`) limitan el permiso a una cuenta y una aplicación concretas.

## 5. Parte B: CloudFront delante del bucket

1. **CloudFront → Crear distribución** (pago por uso, si pide un plan).
2. **Origen:** escrito a mano, `iaw-actividad21-4b-nieto-luis.s3-website-REGION.amazonaws.com`, sin usar el bucket del desplegable.
3. **Protocolo del origen:** solo HTTP, porque el endpoint web de S3 no admite HTTPS.
4. **Protocolo del visor:** redirigir HTTP a HTTPS.
5. Resto de opciones por defecto y sin WAF.
6. Esperar a que termine la implementación y abrir `https://dXXXXXXXX.cloudfront.net`.

URL obtenida: `PEGAR_URL_CLOUDFRONT`

> **Captura 5:** configuración de la distribución.
>
> **Captura 6:** la web abierta en CloudFront.

## 6. Actualizar en los dos sitios

Se edita una página y se vuelve a compilar y sincronizar:

```bash
mkdocs build --clean
aws s3 sync site/ s3://iaw-actividad21-4b-nieto-luis --delete
```

| URL | ¿Se ve el cambio nada más sincronizar? | Cómo se actualiza |
|---|---|---|
| Endpoint S3 | ANOTAR | Sirve directamente el contenido del bucket |
| Amplify | ANOTAR | Botón **Implementar actualizaciones** |
| CloudFront | ANOTAR | **Invalidaciones → Crear invalidación** con `/*` |

> **Captura 7:** las URL antes y después de actualizar.

## 7. Conclusión

Amplify usa CloudFront por debajo y automatiza el permiso de acceso al bucket, el HTTPS y la publicación de las actualizaciones. Al crear la distribución a mano hay que configurar el origen y los protocolos, y vaciar la caché con una invalidación cuando se quiere que un cambio se vea de inmediato.

# Ejercicio 2B — Blog Lagrange en AWS Amplify con Git

Despliegue del blog del ejercicio 2A (tema Lagrange) en AWS Amplify conectado al repositorio de GitHub, con CI/CD desde la rama `main`.

## Configuración en el repositorio

- `amplify.yml` en la raíz: instala las gemas en `vendor/bundle`, compila con `bundle exec jekyll build --baseurl ""` (en Amplify el sitio se sirve desde la raíz del dominio, sin la ruta del repositorio que usa GitHub Pages) y publica la carpeta `_site`.
- `vendor/` está excluido de la compilación en `_config.yml` y en `.gitignore`, para que no se suba al repositorio ni se publique.

## Pasos en AWS Amplify

1. En la consola de AWS, servicio **Amplify**, crear una aplicación nueva **desde GitHub** y autorizar el acceso al repositorio `Alejor07/actividad21-2A`.
2. Elegir la rama **`main`**. Amplify detecta el `amplify.yml` del repositorio; dejar la configuración de compilación tal cual.
3. Guardar y desplegar. Amplify compila el sitio y lo publica en un dominio `https://main.<id>.amplifyapp.com`.
4. Cuando Amplify dé el dominio definitivo, actualizar `url` en `_config.yml` con ese dominio y volver a desplegar, para que los enlaces canónicos y el feed apunten al sitio correcto. Ojo: la misma rama `main` alimenta GitHub Pages (`docs/`), así que tras cambiar `url` hay que recompilar `docs/` y subirlo para que Pages no quede con el dominio de Amplify.

## Comprobación

Abrir la URL de Amplify y comprobar portada, los 3 artículos, «sobre mí» y contacto. Cada push a `main` vuelve a desplegar automáticamente.

- URL de despliegue en AWS Amplify: PENDIENTE (se anota al crear la aplicación)

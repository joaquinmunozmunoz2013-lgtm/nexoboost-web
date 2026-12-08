# Publicar NexoBoost con GitHub Pages

Esta carpeta contiene el sitio estático listo para GitHub Pages. La publicación requiere un repositorio de GitHub y una cuenta conectada.

1. Crea un repositorio llamado `nexoboost-web` y sube el contenido completo de esta carpeta a la rama `main`.
2. En GitHub, abre **Settings → Pages** y selecciona **GitHub Actions** como origen.
3. El flujo de trabajo de `.github/workflows/pages.yml` publicará el sitio cuando subas cambios. GitHub mostrará el enlace en **Settings → Pages** y en la ejecución del flujo.

La publicación de Pages puede tardar unos minutos después del primer envío. No añadas archivos privados, claves ni datos personales al repositorio público.

IMMERSIVE PWA — PLANTILLA ANDROID

ARCHIVOS
- index.html: interfaz principal
- manifest.json: configuración PWA fullscreen y portrait
- sw.js: caché básica/offline
- icon-192.png e icon-512.png: iconos de instalación

PUBLICACIÓN
1. Sube todos los archivos a la raíz de un repositorio de GitHub.
2. Activa GitHub Pages (Settings > Pages > Deploy from a branch > main > /(root)).
3. Abre la URL HTTPS desde Chrome en Android.
4. Usa el menú ⋮ > Instalar aplicación (o Añadir a pantalla principal).
5. Abre la aplicación desde el icono instalado.

IMPORTANTE
- La PWA solicita display=fullscreen; el navegador/SO decide cómo presentarlo.
- Una web no puede forzar la instalación ni activar fullscreen silenciosamente al abrir una pestaña normal.
- El botón fullscreen requiere interacción y puede no estar disponible en todos los contextos.
- Para fullscreen real, abre la PWA instalada desde su icono. Las barras/gestos del sistema pueden aparecer temporalmente.
- El service worker requiere HTTPS (GitHub Pages lo proporciona) o localhost.

# RYZE FENIX ULTIMATE — Sitio web

## Archivos
- `index.html`: estructura y secciones de la web.
- `styles.css`: diseño responsive rojo/negro estilo anime y gaming.
- `app.js`: genera tarjetas, reproductores y clips desde la configuración.
- `site-config.js`: configuración sencilla para añadir creadores y videos.
- `assets/ryze-fenix-logo.jpg`: logo enviado para el proyecto.

## Publicar
1. Descomprime el ZIP.
2. Sube el contenido de la carpeta `ryze_fenix_ultimate` a la raíz de tu hosting o repositorio.
3. Si usas Cloudflare Pages/Workers con archivos estáticos, publica todos los archivos manteniendo la carpeta `assets`.
4. Abre la web desde el dominio final.

## Importante sobre los reproductores
- Twitch requiere que el dominio donde publiques la web esté permitido como `parent`. El reproductor construye ese parámetro automáticamente. Si usas un dominio de prueba o subdominio distinto, prueba desde el dominio final.
- Los perfiles de TikTok e Instagram no ofrecen un reproductor universal de feed completo. Para insertar clips, añade el enlace de un video individual en `embedUrl` dentro de `site-config.js`.
- Para YouTube, `embedUrl` puede ser `https://www.youtube.com/embed/ID_DEL_VIDEO`. Los enlaces de canal sirven como acceso al perfil, pero no son un ID de video.
- Algunos sitios pueden bloquear la carga dentro de iframes por sus políticas de seguridad.

## Añadir un creador
En `site-config.js`, dentro de `creators`, copia un objeto como este:
```js
{
  id: "nuevo-creador",
  name: "NOMBRE",
  tag: "STREAMER",
  bio: "Descripción breve.",
  avatar: "assets/logo-creador.png",
  socials: [
    { label: "TWITCH", url: "https://www.twitch.tv/canal" },
    { label: "YOUTUBE", url: "https://www.youtube.com/@canal" }
  ],
  twitch: "canal"
}
```
Sube también su imagen a `assets/`. Si no tienes avatar propio, deja `avatar: ""` y se usará el logo del sitio.

## Añadir un clip
En `clips`, configura:
```js
{ title: "MI CLIP", platform: "YOUTUBE SHORTS",
  url: "https://www.youtube.com/shorts/ID",
  embedUrl: "https://www.youtube.com/embed/ID" }
```
Para TikTok, usa el enlace oficial de inserción del video individual cuando esté disponible.

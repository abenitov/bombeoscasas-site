# Web de Bombeos de Hormigón Casas

La web está en la carpeta `web/`: HTML y CSS sin dependencias, lista para subir a Netlify.

## Qué hay

| Archivo | Para qué |
|---|---|
| `index.html` | La web de una sola página |
| `styles.css` | Estilos |
| `img/` | 6 fotos de obra sacadas de la web actual |
| `aviso-legal.html`, `politica-de-privacidad.html`, `politica-de-cookies.html` | Páginas legales (mismas direcciones que la web antigua) |
| `gracias.html` | Página tras enviar «Que me llamen» (no se indexa) |
| `404.html` | Página de error |
| `_redirects` | Redirige las direcciones antiguas a la nueva web y el dominio sin www al de www |
| `robots.txt`, `sitemap.xml`, `favicon.svg` | SEO e icono |

## Antes de publicar

1. **Revisar con la empresa los textos legales.** El titular figura como «Bombeos de Hormigón Casas, S.L.», con el NIF de la web actual (B47713540). Hay que confirmar la razón social y añadir los datos del Registro Mercantil en `aviso-legal.html` (hay un comentario `PENDIENTE`).
2. **Revisar el contrato con BeeDIGITAL**: permanencia y a nombre de quién está el dominio.
3. **Correo:** la web usa `bombeoshc@gmail.com`, que es el que funciona hoy. Cuando exista `info@bombeosdehormigoncasas.com`, sustituirlo en todos los archivos.

## Publicar en Netlify

1. En netlify.com (cuenta gratuita), **Add new site › Import an existing project** y elegir este repositorio de GitHub. `netlify.toml` ya indica que se publica la carpeta `web/`, sin paso de compilación. La web queda en una dirección `*.netlify.app` para revisarla, y cada cambio que se suba al repositorio se publica solo.
2. En **Site configuration › Forms**, activar la detección de formularios y volver a desplegar. En **Forms › Form notifications**, añadir un aviso por correo para que cada «Que me llamen» llegue a la empresa.
3. En **Domain management**, añadir `www.bombeosdehormigoncasas.com` y seguir las instrucciones para cambiar los DNS donde esté registrado el dominio. Netlify activa el HTTPS solo.
4. Tras el cambio de DNS, comprobar que `bombeosdehormigoncasas.com/que-hacemos.html` lleva a la nueva web.

## Después de publicar

- Dar de alta la web en Google Search Console y enviar `sitemap.xml`.
- Poner la nueva dirección en la ficha de Google Business y pedir reseñas a clientes.
- A los 2–3 meses, mirar en Search Console qué búsquedas traen visitas antes de crear páginas nuevas.

## Pendiente de datos de la empresa

Hay comentarios `PENDIENTE` en `index.html` donde encajan:

- Número de autobombas y alcance máximo (franja de cifras).
- Ficha de cada autobomba: modelo, alcance vertical y horizontal, ancho con apoyos.
- Historia de la empresa: año de fundación, quién la fundó.
- Lugar de cada obra para los pies de foto.
- Fotos con más resolución: las actuales miden unos 1000 px de ancho y en pantallas grandes la portada se ve algo blanda.

## Notas técnicas

- Las tipografías se cargan desde Google Fonts. Para no enviar la IP de los visitantes a Google, se pueden descargar y servir desde la propia web.
- No hay cookies ni analítica, así que no hace falta aviso de cookies. Si se añade Google Analytics, habrá que poner uno.
- Para probarla en local: `python3 -m http.server 8765 --directory web` y abrir http://localhost:8765. En local no funcionan las redirecciones ni las direcciones sin `.html` (`/aviso-legal`); en Netlify sí.

# Web de Bombeos de Hormigón Casas

La web está en la carpeta `web/`: HTML y CSS sin dependencias. Se publica en Cloudflare Workers como sitio estático (`wrangler.jsonc`).

## Qué hay

| Archivo | Para qué |
|---|---|
| `web/index.html` | La web de una sola página |
| `web/assets/` | Estilos y scripts del sistema de diseño de Taste Skill (no editar: se copian tal cual de la skill) |
| `web/img/` | 6 fotos de obra sacadas de la web actual |
| `web/aviso-legal.html`, `web/politica-de-privacidad.html`, `web/politica-de-cookies.html` | Páginas legales (mismas direcciones que la web antigua) |
| `web/404.html` | Página de error |
| `web/_redirects` | Redirige las direcciones antiguas a las secciones de la nueva web |
| `web/robots.txt`, `web/sitemap.xml`, `web/favicon.svg` | SEO e icono |
| `wrangler.jsonc` | Configuración de Cloudflare: publica `web/` y usa `404.html` para las páginas que no existen |

La web no tiene formularios: el enlace «Que te llamemos» abre WhatsApp con un mensaje ya escrito. En el móvil, una barra fija abajo lleva a llamar.

## Diseño con Taste Skill

La web está hecha con la skill [Taste Skill](https://www.tasteskill.dev/) (`design-taste-frontend`, versión 2.5.1), instalada en `.claude/skills/design-taste-frontend/`. Esa carpeta no está en el repositorio (pesa 39 MB); para instalarla en otro ordenador:

```bash
npx skills add Leonxlnx/taste-skill
```

Lo que se repartió al aplicarla: tipo de negocio «service», portada partida con foto, paleta «acero y naranja», tipografía Instrument Sans, botones «block», cabecera centrada, cierre oscuro y una secuencia de pasos fija al hacer scroll en «Cómo trabajamos».

Excepciones a las reglas de la skill, anotadas en `.taste-skill/waivers.json` (archivo local, fuera del repositorio): el teléfono real aparece en los botones (la skill prohíbe teléfonos en sus webs de ejemplo) y la prueba que alarga el titular de la portada.

## Antes de publicar en el dominio

1. **Revisar con la empresa los textos legales.** El titular figura como «Bombeos de Hormigón Casas, S.L.», con el NIF de la web actual (B47713540). Hay que confirmar la razón social y añadir los datos del Registro Mercantil en `web/aviso-legal.html` (hay un comentario `PENDIENTE`).
2. **Revisar el contrato con BeeDIGITAL**: permanencia y a nombre de quién está el dominio.
3. **Correo:** la web usa `bombeoshc@gmail.com`, que es el que funciona hoy. Cuando exista `info@bombeosdehormigoncasas.com`, sustituirlo en todos los archivos.

## Publicar en Cloudflare

1. En el panel de Cloudflare, **Workers y Pages › Crear › Importar un repositorio** y elegir este repositorio.
2. Dejar vacío el comando de compilación y `npx wrangler deploy` como comando de implementación. La web queda en una dirección `*.workers.dev` para revisarla, y cada cambio que se suba a `main` se publica solo.
3. **Dominio:** añadir `bombeosdehormigoncasas.com` a Cloudflare y cambiar los servidores DNS donde esté registrado. Después, en el Worker, **Configuración › Dominios y rutas**, añadir `www.bombeosdehormigoncasas.com` y `bombeosdehormigoncasas.com`.
4. **Sin www → con www:** crear una regla de redirección en Cloudflare (**Reglas › Redirect Rules**, plantilla «Redirect from root to WWW»). El archivo `_redirects` no puede hacerlo.
5. Comprobar que `www.bombeosdehormigoncasas.com/que-hacemos.html` lleva a la nueva web.

## Después de publicar

- Dar de alta la web en Google Search Console y enviar `sitemap.xml`.
- Poner la nueva dirección en la ficha de Google Business y pedir reseñas a clientes.
- A los 2–3 meses, mirar en Search Console qué búsquedas traen visitas antes de crear páginas nuevas.

## Pendiente de datos de la empresa

Hay comentarios `PENDIENTE` en `web/index.html` donde encajan:

- Número de autobombas y alcance máximo (franja de cifras).
- Ficha de cada autobomba: modelo, alcance vertical y horizontal, ancho con apoyos.
- Historia de la empresa: año de fundación, quién la fundó.
- Lugar de cada obra para los pies de foto.
- Fotos con más resolución: las actuales miden unos 1000 px de ancho y en pantallas grandes la portada se ve algo blanda.

## Notas técnicas

- No se editan los archivos de `web/assets/`: el control de la skill comprueba que sean idénticos a los suyos. Los estilos propios de la página van en el `<style>` de `index.html`.
- Las tipografías se cargan desde Google Fonts. Para no enviar la IP de los visitantes a Google, se pueden descargar y servir desde la propia web.
- No hay cookies ni analítica, así que no hace falta aviso de cookies. Si se añade Google Analytics, habrá que poner uno.
- Para probarla en local con el mismo comportamiento que en Cloudflare: `npx wrangler dev` y abrir http://localhost:8787.

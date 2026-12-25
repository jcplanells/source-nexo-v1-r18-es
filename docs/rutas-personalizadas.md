# Rutas personalizadas (routes.yaml)

Algunos bloques de la portada agrupan notas de varios tags primarios. Las páginas
de tag de Ghost (`/tag/{slug}/`) solo muestran un tag, así que para que el
"ver más..." de esos bloques lleve a un archivo con todos sus tags usamos
**channels** definidos en `routes.yaml`.

## Rutas actuales

| URL | Filtro | Plantilla | Usada por |
|---|---|---|---|
| `/agua-y-energia/` | `primary_tag:[agua,energia,logistica]` | `agua-energia.hbs` | `partials/components/bloque-agua-energia.hbs` (título y "ver más...") |
| `/exclusivo-nexo-data/` | `tag:hash-paywall` (tag interno #paywall) | `nexo-data.hbs` | Menú de navegación (Ajustes → Navegación). No usar `/nexo-data/`: es la página de venta de Nexo Data |
| `/expats/` | `tag:expats` | `tag-expats.hbs` (la misma de `/tag/expats/`) | Link corto de Nexo Expats (bio de Instagram @nexoexpats). Todo en inglés: ver «Notas en inglés» abajo |

El filtro del channel debe coincidir con el filtro del `{{#get}}` del bloque. Si
se añade o quita un tag en uno, hay que cambiarlo también en el otro.

## Importante: routes.yaml no viaja con el tema

Subir el ZIP del tema **no** aplica `routes.yaml`. Hay que subirlo a mano:

1. Ghost Admin → **Settings → Labs → Routes**.
2. **Descargar primero** el `routes.yaml` activo y compararlo con el del repo.
   Si el de producción tiene rutas que no están aquí, copiarlas al del repo
   antes de subir; subir un archivo reemplaza el anterior completo.
3. Subir el `routes.yaml` del repo.
4. Comprobar que la URL responde (ej. `https://nexo.la/agua-y-energia/`).

Orden al desplegar un cambio de este tipo: primero el tema (para que exista la
plantilla), después `routes.yaml`. Si se sube la ruta sin la plantilla, Ghost
usa `index.hbs` como respaldo.

## Añadir otra ruta combinada

Ejemplo para Economía y Finanzas:

1. En `routes.yaml`, bajo `routes:`:
   ```yaml
   /economia-y-finanzas/:
     controller: channel
     filter: primary_tag:[economia,finanzas]
     template: economia-finanzas
   ```
2. Copiar `agua-energia.hbs` como `economia-finanzas.hbs` y cambiar el `<h1>`.
   Mantener la línea `{{#contentFor "body_class"}} tag-template{{/contentFor}}`:
   los channels no reciben la clase `tag-template` en el `<body>`, y sin ella la
   página pierde el layout de las páginas de tag (nota grande + 2 en columna +
   banner + grilla de 3). `default.hbs` la inserta con `{{{block "body_class"}}}`.
   Cambiar también el texto del `{{#contentFor "page_title"}}` (título de la pestaña).
   Mantener también el bloque `{{#contentFor "archive_ads"}}`: los scripts de
   Google Ad Manager (`partials/ads/gpt-loader.hbs` y `partials/ads/archive.hbs`)
   solo se cargan solos en páginas de tag/autor. Sin ese bloque el banner tras la
   nota 3 aparece como un espacio vacío.
3. Apuntar el título y el "ver más..." del bloque a la nueva URL.
4. Añadir la fila a la tabla de arriba y subir tema + `routes.yaml`.

## Limitaciones conocidas

- Los channels no tienen metadatos propios: Ghost les pone el título del sitio
  («nexo.la (Page 1)»). Desde la v59 cada plantilla de channel fija el título de la
  pestaña con `{{#contentFor "page_title"}}Nombre | {{@site.title}}{{/contentFor}}`
  (ver `agua-energia.hbs`); `default.hbs` lo usa y, si no está, cae a `meta_title`.
  Las etiquetas para redes (og:title) siguen con el título del sitio.
- Las notas siguen apareciendo también en sus páginas de tag individuales
  (`/tag/agua/`, `/tag/energia/`, `/tag/logistica/`); el channel no las reemplaza.

## Notas en inglés (Nexo Expats, desde la v60)

- Cada nota en inglés es un post aparte con los tags **Expats** (público, primario, slug `expats`)
  y **#en** (interno, slug `hash-en`), y la plantilla **English** (`custom-english.hbs`), que se
  elige en el editor: Post settings → Template.
- `tag-expats.hbs` sirve `/tag/expats/` y el channel `/expats/`. Las dos plantillas en inglés cambian
  el idioma del `<html>`, el menú y el pie con `{{#contentFor "html_lang"}}`, `"site_nav"` y
  `"site_footer"` (los bloques están en `default.hbs`); usan `components/navigation-en` y
  `components/footer-en`. Las tarjetas pasan a inglés con `{{> "post-card" lang="en"}}`.
- v63: el menú en inglés lleva «Subscribe» (`opt.nexo.la/expats-newsletter`, formulario de Mautic) y el pie, «How we use AI». El pie no usa
  la clase `gh-footer-privacy` a propósito: el code injection de Ghost agrega ahí «Cómo usamos la IA».
- La portada en español no muestra las notas con #en: «Las Últimas» y «Más leídas» de
  `bloque-datos.hbs` y los «más leídas» de `post.hbs` filtran `tag:-hash-en`.

# Medición de la portada

Partial: `partials/components/medicion-portada.hbs`, incluido al final de `home.hbs`.
Envía eventos a Umami (stats.nexo.la). No hace falta tocar los bloques: el bloque sale de la clase `bloque-*` de su `<section>` (la cabecera es `portada`).

## Eventos

**portada-clic**: cada clic (normal o con rueda) en un enlace de la portada.

| Dato | Valores |
|---|---|
| `bloque` | `portada`, `top-extra`, `economia`, `empresas`, `agua-energia`, `datos`, … |
| `tipo` | `nota`, `seccion` (tag, "ver más", páginas propias) o `externo` |
| `slug` | slug de la nota (solo `tipo = nota`) |
| `pos` | posición de la nota en el bloque, contando notas visibles y distintas (1 = la primera) |
| `espacio` | solo en `portada`: `top1`, `top2`, `top3` o `featured` |
| `modulo` | sublista dentro del bloque, tomada del `utm_campaign` del enlace (p. ej. `las_ultimas`, `mas_leidas`), o `widget` si el enlace está fuera de una tarjeta de artículo (p. ej. el ILC) |
| `destino` | ruta o dominio de destino (solo `tipo` = `seccion` o `externo`) |
| `disp` | `movil` o `escritorio` |

**portada-bloque-visto**: una vez por carga de la portada, cuando se ve al menos el 40% del bloque o el bloque ocupa al menos el 40% de la pantalla (necesario para bloques más altos que la pantalla, como la cabecera en móvil). Datos: `bloque`, `disp`. Es el denominador para comparar bloques de arriba con los de abajo.

## Consultas (MySQL de Umami)

Clics por bloque y posición, últimos 7 días:

```sql
SELECT
  MAX(CASE WHEN d.data_key = 'bloque' THEN d.string_value END) AS bloque,
  MAX(CASE WHEN d.data_key = 'espacio' THEN d.string_value END) AS espacio,
  MAX(CASE WHEN d.data_key = 'pos' THEN d.number_value END) AS pos,
  e.event_id
FROM website_event e
JOIN event_data d ON d.website_event_id = e.event_id
WHERE e.event_type = 2
  AND e.event_name = 'portada-clic'
  AND e.created_at >= UTC_TIMESTAMP() - INTERVAL 7 DAY
GROUP BY e.event_id;
```

Agrupar ese resultado por `bloque, espacio, pos` y dividir entre:

- visitas a la home (`event_type = 1 AND url_path = '/'`) para el CTR de la cabecera;
- eventos `portada-bloque-visto` del mismo bloque para el CTR de los bloques de abajo.

## Aviso de noticias nuevas (antes, recarga automática)

La portada ya no se recarga sola. Cada 10 minutos, y solo con la pestaña a la vista, `partials/components/aviso-noticias-nuevas.hbs` pregunta a la Content API si hay una nota más nueva que la última que traía la página. Si la hay, muestra el botón "Hay noticias nuevas · Actualizar", y la página se recarga solo si el lector lo toca. Al volver a una pestaña abierta hace más de 10 minutos, revisa en ese momento.

- **Por qué:** AdSense no permite recargar una página con anuncios sin que el usuario lo pida (https://support.google.com/adsense/answer/1346295).
- En celular (hasta 767 px), después de la recarga la página baja hasta la nota más nueva y la resalta (v63). En escritorio queda arriba.
- La recarga con el botón cuenta como visita normal en Umami y GA4, porque la pidió el lector.
- `window.nexoUmamiBeforeSend` y el código de `window.__nexoAutoRefresh` en `medicion-portada.hbs` siguen en el tema, pero no actúan: nada marca ya una carga como automática.

**Al comparar datos:** hasta la v61 la portada se recargaba sola cada 5 minutos. Con este cambio bajarán las impresiones de anuncios de la portada que venían de esas recargas.

## Widget del Canal de Panamá

El widget (`partials/components/bloque-canal-cola.hbs`) se muestra compacto: solo los números. El botón "Ver gráficas y detalle" lo abre y envía a Umami el evento **canal-widget-abrir** (una vez cada vez que se abre). Datos: `pagina` (ruta donde está el widget) y `disp` (`movil` o `escritorio`). Para la tasa de apertura, dividir entre los eventos `portada-bloque-visto` con `bloque = canal-cola`.

## Widget del terremoto (fuera de la portada desde la v67)

Igual que el del Canal: `partials/components/bloque-terremoto.hbs` se muestra compacto y el botón "Ver gráficas y detalle" envía **terremoto-widget-abrir** con `pagina` y `disp`. Tasa de apertura: dividir entre `portada-bloque-visto` con `bloque = terremoto`. El widget se vuelve a dibujar cada 5 minutos y conserva el estado abierto o cerrado.

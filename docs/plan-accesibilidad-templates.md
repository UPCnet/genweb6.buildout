# Plan de accesibilidad: templates de genweb6.core, genweb6.upc, genweb6.theme, genweb6.serveistic y genweb6.tfemarket

Fecha: 2026-11-23 (rev. 3: auditado por el agente `accessibility` del harness en modo A, veredicto `CHANGES_REQUESTED`; cambios aplicados en esta revisión)
Referencia: **WCAG 2.2 nivel AA** (UNE-EN 301 549), objetivo del harness. Los criterios AAA solo como buena práctica.
Reglas aplicadas: `.agents/skills/accessibility/references/mandatory-accessibility-rules-wcag-aa.md` (obligatorias, sin excepciones), `SKILL.md`, `references/WCAG.md` y `references/A11Y-PATTERNS.md`.

## 0. Alcance y método

- **genweb6.core**: 131 `.pt` (`templates/`, `browser/`, `portlets/`, `tiles/`, `content/`, `widgets/`, `controlpanels/`, `cas/`).
- **genweb6.upc**: 10 `.pt`.
- **genweb6.serveistic** (añadido el 2026-12-01): 19 `.pt` (5 overrides jbot de eea.facetednavigation), 2 JS y 3 SCSS propios. Detalle en §3.8.
- **genweb6.tfemarket** (añadido el 2026-12-01): 18 `.pt` (la vista pública del mercado, widgets de edición y utilidades de administración), JS y SCSS propios. Detalle en §3.9.
- **genweb6.theme**: no tiene `.pt`. Se revisan los SCSS y los JS fuente (`js/main`) solo para problemas globales: foco, contraste, animaciones, ARIA generado por JS.
- Revisión estática, leyendo cada fichero entero y comparando los overrides de `templates/` con el original de Plone en `eggs/` para distinguir lo que es de Genweb de lo heredado de core (marcado **(core)**). No se ha probado en navegador ni con lector de pantalla: lo que necesita comprobación visual o funcional se marca **(a verificar)**.
- La verificación de titulares y landmarks se hace sobre el **HTML renderizado por Diazo**, no solo sobre los `.pt`. `rules.xml` reescribe el marcado (p. ej. l.104-108 convierte la cabecera de los portlets del pie en `<h2>` y pierde el enlace).
- Punto de partida: la corrección ya hecha en la *Vista d'Àlbum* y la *Vista d'Àlbum amb filtres* (genweb6.core `c144757`, genweb6.theme `2104b4bb`). Aplica los mismos criterios a todo el resto.

**Severidad** (mapa del agente `accessibility` del harness, `.claude/agents/accessibility.md`)

| Severidad | Qué entra aquí | ¿Bloquea? |
|---|---|---|
| **CRITICAL** | Controles de formulario sin label; imagen sin `alt`; contraste de texto < 4.5:1; foco no visible; funcionalidad no operable con teclado | Sí |
| **SERIOUS** | `lang` ausente; titulares saltados o ausentes; texto de enlace no descriptivo o enlace sin nombre; autoplay; foco tapado (2.4.11) | Sí |
| **MODERATE** | Botones de icono sin nombre; landmarks; ARIA incorrecto no bloqueante; destinos < 24 px (2.5.8); errores solo por color; ids duplicados; AJAX sin aviso | No |
| **MINOR** | Mejoras, AAA, ruido para el lector, i18n de textos accesibles, `title` redundantes | No |
| **INFO** | Falso positivo o no aplica, con justificación | No |

El agente nunca aprueba con CRITICAL o SERIOUS abiertos sin una mitigación documentada. Las pantallas de administración (`helpers/`, `manage_portlets`, `utils`, `add`) se marcan con `admin`: misma severidad, pero menos prioritarias en el calendario.

En la rev. 2 los hallazgos que se reclasifican respecto a la rev. 1 son, sobre todo:
- Los **titulares** (antes Media) suben a SERIOUS.
- Los **enlaces genéricos o sin nombre** suben a SERIOUS.
- El **foco anulado**, el **contraste < 4.5:1** y los **inputs sin label** (antes Media o Baja) suben a CRITICAL.
- El `role="listbox"` y el `autocomplete` del formulario de contacto bajan a MODERATE.

---

## 1. Patrones transversales (solución tipo)

Casi todo lo detectado se reduce a una decena de patrones. Conviene corregirlos de forma homogénea, macro a macro, antes de ir fichero a fichero.

### P1. Imagen con alt = título junto al título como texto (1.1.1)
`scale.tag()`, `image_scale.tag()` e `@@images/.../tag` ponen por defecto `alt=title` y `title=title`. Cuando el título ya aparece como texto en la tarjeta o el enlace, la imagen es decorativa.

**Regla obligatoria del harness:** una imagen decorativa lleva `alt=""` **y** `aria-hidden="true"`. `tag()` pasa los kwargs extra como atributos:
```python
scale.tag(css_class='…', loading='lazy', alt='', title=None, **{'aria-hidden': 'true'})
image_scale.tag(brain, 'image', scale='preview', loading='lazy', alt='', title=None, **{'aria-hidden': 'true'})
```
(Con kwargs extra, `image_scale.tag` no usa los metadatos `image_scales` del brain y hace `getObject()`. Ya pasaba con `loading='lazy'`, así que no hay regresión.)
⚠️ La corrección del álbum ya publicada (core `c144757`) puso `alt=''` sin `aria-hidden`. Hay que completarla con este patrón.
Caso grave: `tiles/macros.pt` usa `alt item/althome|nothing` y `althome` no existe, así que el `<img>` sale **sin alt**. Lo mismo pasa en `browser/macros/carousel/carousel.pt` cuando `image_caption` es `None`. Para "alt vacío" en TAL, usar `alt string:` (no `nothing`, que elimina el atributo).

### P2. Enlace de imagen duplicado del enlace del título (2.4.4, 2.4.3)
Imagen y título enlazan por separado al mismo destino. A menudo el enlace de la imagen lleva además el título en un `visually-hidden`, así que hay dos enlaces idénticos por ítem.
```html
<a tal:attributes="href url" tabindex="-1" aria-hidden="true"><img alt="" …/></a>
<h3 class="h5"><a tal:attributes="href url" tal:content="title"/></h3>
```
- **Preferible:** un único enlace en el título con `stretched-link`, si la tarjeta no tiene otros controles interactivos. El patrón `tabindex="-1" aria-hidden="true"` es la segunda opción (válido para axe).
- El nombre del enlace es **solo el título**, sin la descripción. Hoy `tiles/macros.pt:36-39` y `grid_events.pt:28-55` meten la descripción entera dentro del enlace.
- El nivel del titular sigue P3; el `h3` del ejemplo no es fijo.
- Si el `<a>` de la imagen se pinta aunque no haya imagen, mover la `tal:condition` al `<a>`.

### P3. Titulares de ítem en nivel incorrecto (1.3.1, 2.4.6)
- Saltos (h1→h5/h6), titulares ocultos con `aria-hidden`, `h3` usados solo por estilo (número del día en calendarios) e ítems sin titular (`div`/`p`).
- Regla: página h1 → título de tile/portlet/sección h2 → ítem h3. Se usa la clase `h5`/`h6`/`fs-*` para mantener el aspecto.
- Si el contenedor no tiene titular visible, se añade un `<h2 class="visually-hidden">`.
- Si algún CSS selecciona por tag (`h5 + a`), se cambia a una clase (`.card-title + a`), como se hizo en `_album_view.scss`.

### P4. Enlaces genéricos (2.4.4)
"Veure", "Més", "Read More…", "More", "Download", "<", ">".
```html
<a …><span i18n:translate="label_view">View</span> <span class="visually-hidden" tal:content="title"/></a>
```

### P5. `target="_blank"` sin aviso (3.2.5 AAA / G201; buena práctica)
Ya existe el literal `lit_open_in_new_window`. Añadir `<span class="visually-hidden">(s'obre en una finestra nova)</span>` (con i18n) cuando el target es `_blank`. El aviso solo en `title` no basta. Varios SCSS ocultan el icono `::after` de enlace externo (`_carousel.scss:17`, `_footer.scss:133`, `_header.scss:77`, `contents/_banner.scss:30`, `portlets/_generic.scss:45`), así que el texto oculto es imprescindible.

### P6. Iconos decorativos sin `aria-hidden` (1.1.1)
- `<i class="bi|fa …">`, `span.icon-cog` y los SVG de `icons.tag(name)` → `aria-hidden="true"` (los SVG, envueltos en `<span aria-hidden="true">`).
- `icons.tag(name, tag_alt='Size')` mete texto en inglés sin i18n y un `aria-labelledby="title"` roto (bug de CMFPlone `icons.py`: `strip_id` borra el id). Mejor: icono oculto + `<span class="visually-hidden" i18n:translate="">…</span>`.

### P7. Formularios (1.3.1, 3.3.2, 4.1.2, 1.3.5)
- Inputs con solo placeholder → `<label class="visually-hidden" for=…>`.
- `label for` apuntando a ids inexistentes.
- `aria-labelledby` al contenedor → `id` + `for` por control (en `tal:repeat`: `id string:x-${repeat/item/index}`).
- Grupos de radios/checkboxes → `<fieldset><legend>`.
- Datos personales → `autocomplete="name|email"`.
- Errores (patrón *error-handling* de A11Y-PATTERNS): `aria-invalid="true"` + `aria-describedby` al id del mensaje de error. Al enviar con errores, resumen de errores que recibe el foco. `required`/`aria-required` en los obligatorios.

### P8. ids duplicados (4.1.2; el 4.1.1 Parsing se retiró en WCAG 2.2 y la regla obligatoria lo cubre bajo 4.1.2)
ids fijos dentro de `tal:repeat` o en portlets, tiles y contenidos que pueden aparecer dos veces en la misma página (acordeón, banners, calendario, utils). Añadir un sufijo único (`token`, `hash`, `repeat/index`).

### P9. Estado solo visual (1.3.1, 4.1.2)
Activo/seleccionado solo con clase (`active`, `selected`, `current`, `navTreeCurrentItem`). El valor depende del caso:
- `aria-current="page"`: ítem exacto (navtree, nav global si la ruta coincide).
- `aria-current="true"`: sección ancestro de la nav global, modo día/semana/mes activo y orden activo de search.
- `aria-current="date"`: el día de hoy en el calendario.
- `aria-pressed`: botones toggle (idiomas de babel).

Incluye `core/browser/viewlets.py:71-136` (la nav global marca con la clase `current`, sin `aria-current`, y tiene `target="_blank"` sin aviso).

Aparte: `d-none` usado como "oculto visualmente" → `visually-hidden` (`d-none` también lo oculta al lector de pantalla).

### P10. Controles hechos con `<a>` (2.1.1, 4.1.2)
`<a type="button">` sin `href` (no enfocable) y `<a href="#">` que actúa de botón → `<button type="button">`.

### P11. Contenido AJAX sin aviso (4.1.3)
- **Casos:** filtros de `filtered_contents_search`, pat-search, `babel_helper.js` y confirmación de "Copiat".
- **Solución:** región `aria-live="polite"` (o `role="status"`) con un recuento ("N resultats") o un mensaje.
  - La región **existe vacía en el DOM desde la carga**, fuera de los nodos que se sustituyen (`#tagslist`, `#search-results`, `#results-count`).
  - Se vacía y se reescribe con `requestAnimationFrame` (A11Y-PATTERNS §Live regions, `showNotification`).
  - **Nunca** `aria-live` sobre el contenedor de resultados.

### P12. `<time>` sin `datetime` (1.3.1, buena práctica)
Todos los listados. Exponer la fecha ISO en los dicts de los `.py` (`multiviewcollection.py:285`, etc.) y añadir `datetime`.

### P13. Textos de accesibilidad sin i18n
`aria-label="Close"`, "PDF Preview", "Loading...", "Error:", 'Size', 'Dimension', 'Info', "Tweets by @la_UPC", "Username"/"Submit", `lang="en"` fijo en el fragmento de babel.

### P14. `title` redundante
`title` igual al texto del enlace o del alt, o con la descripción (solo accesible con ratón). Quitarlo en general.

---
### P15. Carrusel (WAI-ARIA APG Carousel)
- **Contenedor:** `<section>` (o `role="region"`) con `aria-roledescription` traducido ("carrusel") y `aria-label`.
- **Diapositivas:** `role="group" aria-roledescription="diapositiva" aria-label="N de M"`.
- **`aria-live` en `.carousel-inner`:** `off` mientras rota y `polite` en pausa (o cuando lo controla el usuario).
- **Detener la rotación:** con hover y con el foco dentro. Hoy `content/carousel/carousel.pt:41` pone `data-bs-pause="false"`: quitarlo.
- **Botón de pausa:** el **primero** del carrusel en el orden de Tab. Su nombre accesible alterna "Atura / Inicia el passi automàtic"; **no** `aria-pressed` (la APG recomienda cambiar la etiqueta).
- **Controles anterior/siguiente:** `<button type="button">` (P10), con iconos `aria-hidden`.
- **Reducción de movimiento:** por JS (`matchMedia('(prefers-reduced-motion: reduce)')` → no iniciar `cycle`), no solo por CSS.
- **Imágenes:** con caption, `alt python:obj['image_caption'] or ''` (y `aria-hidden` solo si queda vacío). Sin caption, decorativa (P1) si el título ya es texto.

### P16–P24. Patrones nuevos de serveistic y tfemarket (2026-12-01)

- **P16. `label for` que no coincide con el `id`.** El label existe, pero no está asociado, como en `for="title"` frente a `id="searchTitle"`. Hay que comprobar los pares `for`/`id`, no solo que haya `<label>`.
- **P17. Clases `bg-*`/`text-*` con `!important` sobre `.btn`/`.btn-check`.** Anulan el fondo de `:checked`/`:hover`, así que el estado no se ve y el contraste cae.
- **P18. Control «buscar y seleccionar» hecho con `<a onclick>` sin `href` y campo `readonly`.** La única forma de rellenar el campo no se puede usar con teclado.
- **P19. Modal con `aria-labelledby` copiado de un ejemplo** (`loginModalLabel`, que no existe) y `data-bs-keyboard="false"`.
- **P20. Vistas que rellenan `fill-slot="content"` sin `h1`.**
- **P21. Mejoras de JS limitadas por selector.** El markup de `build_tree` de core se reutiliza fuera de `#portal-navbar` (la nav del servei), pero `menu_accessibility.js` solo actúa sobre `#portal-navbar`. Al corregir el JS de core, hay que buscar las demás copias.
- **P22. Tarjeta entera dentro de un `<a>`** (variante de P2). El nombre del enlace junta alt, título y descripción. Solución: imagen decorativa, título como titular y, a ser posible, `stretched-link` en el titular.
- **P23. `<legend>` fuera de `<fieldset>` en overrides jbot.** Al rehacer el widget como *card* se pierde el grupo.
- **P24. `i18n:domain` reasignado dentro de una macro.** Los msgids caen en un dominio sin traducción, y el texto sale en otro idioma sin `lang` (3.1.2). Variante: `<time datetime>` con un valor que no es ISO.

## 2. Plan por fases

Cada fila es una *feature* del harness, con `progress/features/<id>-<nombre>/`. En `acceptance` se indican los hallazgos que cierra y los pasos M-n de §5.

| id | nombre | paquete | alcance | depende de |
|---|---|---|---|---|
| A11Y-01 | a11y-theme-foco-contraste | genweb6-theme | Toggler y searchButton; `:focus-visible` global (N11); N1 bordes de input; contraste de vídeo y calendario; `scroll-padding` (N7); N2 indicadores; N5; N6; slider; ancho del vídeo; CSS del cintillo | — |
| A11Y-02 | a11y-core-criticos | genweb6-core | CRITICAL de templates: tiles/macros alt; prev/next de los dos carruseles y alt de la macro; labels de filtered_contents_search; select de search.pt; color de netejar; enlace avanzado del searchBox; JSON_template; inputs de manage portlets; origin_root_path | — |
| A11Y-03 | a11y-upc | genweb6-upc | packet configure (labels, ids, modal), add.pt, utils.pt, contacto (autocomplete, captcha), footer_contact, upcnews, send_event | A11Y-01 |
| A11Y-04 | a11y-core-cabecera-nav | genweb6-core | header.pt; viewlets.py (botón opener, `aria-current`, sin `aria-haspopup`); searchBox, cintillo.pt, hero.pt, linksfooter, login.pt | — |
| A11Y-05 | a11y-theme-js | genweb6-theme | menu_accessibility.js (disclosure, Escape global), carousel_pause.js, copy_*.js, header.js (down-hero), back_to_top | A11Y-04 |
| A11Y-06 | a11y-core-carruseles | genweb6-core | Macro carousel + content/carousel con P15 completo | A11Y-05 |
| A11Y-07 | a11y-core-macros-titulares | genweb6-core | P1-P4 en macros.pt, banner, leadimage, portlets/macros, tiles/macros, macros de multiview, tiles de destacats, video.pt | A11Y-01 |
| A11Y-08 | a11y-core-listados-vistas | genweb6-core | Overrides de `templates/` (listing*, search, file, image, event_listing, author, multilingual) y vistas de `browser/` | A11Y-07 |
| A11Y-09 | a11y-core-portlets | genweb6-core | Portlets: calendario, esdeveniments, collection, rss, static, banners, navigation, news | A11Y-07 |
| A11Y-10 | a11y-core-formularios-ajax | genweb6-core | widget.pt y macros de z3c.form (P7 + error-handling), live regions (P11), babel_edit, socialtools | A11Y-05 |
| A11Y-11a/b/c | a11y-menores-i18n | core / upc / theme (una por paquete) | P5, P6, P12, P13, P14 y MINOR de administración | resto |
| A11Y-12 | a11y-serveistic | genweb6-serveistic | §3.8: h1 del cercador, contraste del recuento, titulares de resultados, populares e indicadores, nav del servei con teclado (depende del disclosure de core), banners como core, i18n de las macros | A11Y-05 |
| A11Y-13 | a11y-tfemarket | genweb6-tfemarket | §3.9: labels del buscador del mercado, botones `<a>` → `<button>` (info, añadir profesor/codirector), color de error, píldoras de keywords, labels y `h1` de las utilidades | A11Y-01 |

**Orden recomendado:** A11Y-01, 02 y 04 en paralelo (todos los CRITICAL); después 05 → 06 y 07 → 08, 09; después 03 y 10; al final, 11.

Al cambiar un nivel de titular, revisar el SCSS de genweb6.theme por selectores de tag y recompilar o ajustar `theme.min.css` en el mismo cambio. Cada fase se despliega con core y theme a la vez.

---

## 3. Detalle por fichero

Rutas relativas a `src/genweb6/core/` (core), `src/genweb6/upc/` (upc) y `src/genweb6/theme/theme/` (theme). Las líneas son las del 2026-11-23 y pueden moverse.

### 3.1 genweb6.core · `browser/` (cabecera, pie, viewlets, macros y vistas)

#### Cabecera y pie

**browser/viewlets_templates/header/header.pt**
- [MINOR] l.16-27, 42-53: `title` del logo duplicado. (El aviso de `_blank` ya está hecho, §7.5.)
- [MINOR] l.83-91: acciones de usuario sin icono quedan visualmente vacías (a verificar).

**browser/macros/searchBox.pt**
- [MODERATE] l.67: livesearch sin `aria-live`, y el input sin `role="combobox"`/`aria-expanded`/`aria-controls` (4.1.3). Propuesta: como mínimo, anunciar el número de resultados.

**browser/viewlets_templates/header/cintillo.pt**
- [MINOR] l.7: icono sin `aria-hidden`. l.4: los colores vienen de configuración, contraste no garantizado. Propuesta: validar en el control panel.

**browser/macros/hero.pt**
- [MINOR] l.25, 100, 107: `accesskey` en un `h1`, que no es enfocable. l.21: el alt por defecto es `' '` (espacio). (El aviso de `_blank` y el `title` redundante del enlace de la imagen ya están hechos, §7.4.)

**browser/viewlets_templates/footer/linksfooter.pt**
- [MINOR] l.30: `<p>` usado como titular de lista.

**browser/viewlets_templates/footer/coloqia.pt**: [MINOR] l.11-19: el aviso de pestaña nueva solo está en `title`.

#### Viewlets de contenido

**browser/viewlets_templates/content/newsdate.pt**: [MINOR] fecha sin `<time datetime>` ni etiqueta "Data de publicació" (oculta).

#### Macros compartidas

**browser/macros/login.pt**
- [MINOR] l.54-63: enlace CAS con aspecto de acordeón (chevron) que navega.

**browser/macros/banner.pt**
- [MINOR] l.43-45, 54-56: `.tag(alt='')` sigue poniendo `title`. Propuesta: `title=None`. l.21-25: iconos sin `aria-hidden`.


#### Vistas

**browser/views_templates/filtered_contents_search/filtered_contents_search.pt** (vista con filtros no álbum; mismas correcciones que el álbum)
- [MODERATE] l.35-41: grupo de tags sin `fieldset`/`legend` (o `role="group"` + `aria-labelledby` al h3). *También aplicable al álbum ya corregido.*
- [MODERATE] l.46: `#tagslist` se sustituye por AJAX en cada tecla sin anunciarse. Propuesta: `<div class="visually-hidden" aria-live="polite">` con "N resultats" (con debounce). *También para el álbum.*
- [MODERATE] l.56-60: miniatura con `alt=title` y enlace duplicado. Propuesta: P1 + P2.
- [MINOR] no hay mensaje cuando no hay resultados (añadirlo en el AJAX y anunciarlo).

**browser/views_templates/filtered_contents_search/filtered_contents_search_ajax.pt**: [MINOR] mensaje de cero resultados.

**browser/views_templates/news_listing.pt**
- [MODERATE] l.26: `title="News Item"` en inglés y sin i18n. Propuesta: quitarlo.
- [MODERATE] l.42-51: enlace de imagen duplicado con `title` + span oculto (P2).
- [MINOR] l.32: fecha en un `div`. Propuesta: `<time>`.

**browser/views_templates/grid_events.pt y grid_future_events.pt**
- [MODERATE] l.48-52 + theme `_grid_events_view.scss:33`: la cara trasera de la tarjeta (lugar y descripción) solo se ve con `:hover`, nunca con teclado (2.1.1, 1.4.13). Propuesta: aplicar el mismo `transform` con `:focus-visible`/`:focus-within`.
- [MINOR] l.51: "Mes informacio" sin acentos, en el dominio `base`, y alarga el nombre del enlace.

**browser/views_templates/blank_template.pt**: [MODERATE] l.35: `<article id="portal-column-content">` sin landmark `main`. Propuesta: `<main>`.
**browser/views_templates/netejar_metadades.pt**
- [MODERATE] l.90-91, 156, 167: estado "Carregant/Netejant" solo visual y textos JS sin i18n. Propuesta: región `aria-live`; spinner `alt=""` + `aria-hidden`.

**browser/views_templates/genweb_get_dxdocument_text_complete_style.pt**: [MINOR] l.14-20: el `<article>` se cierra antes del contenido; hereda leadimage.
**browser/views_templates/genweb_get_dxdocument_text_style.pt**: [MINOR] l.10: página sin h1 (a verificar si es un fragmento embebido).
**browser/views_templates/JSON_template.pt** (admin): [CRITICAL, admin] input file sin label; "Import personal" es un `div` en vez de titular.
**browser/views_templates/download_files.pt**: [MINOR] `value="Submit"` sin i18n; `select multiple` sin instrucciones.
**browser/views_templates/setup_view.pt** (admin): [MINOR] `<label>` sin control (→ `caption`); `th` vacíos y sin `scope`.

#### Administración interna (`browser/helpers/templates/`, Baja)
- **origin_root_path.pt**: [CRITICAL, admin] `<label for="email">` cuando el input es `origin_root_path`; error no asociado.
- **linkchecker_intranet.pt**: [SERIOUS, admin] sin `lang` ni `<title>`; contraseña sin `autocomplete="current-password"`.
- **clouseau.pt**: varios `h1`; enlaces con la URL cruda como texto.
- **bulk_change_creator.pt**: `<dl>` con solo `<dd>`.

Sin incidencias en browser/: `content/leadimage.pt` (hereda la macro), `footer/logosfooter.pt` (solo `title` redundante), `footer/resources.pt`, `head/*`, `header/hero.pt` (vacío), `views_templates/confirmation.pt`, `views_templates/login.pt` (hereda la macro), `views_templates/subhome_view.pt`.

---

### 3.2 genweb6.core · `templates/` (overrides jbot de Plone)

**Products.CMFPlone.browser.templates.search.pt**
- [MODERATE] l.81-87 (core): contador de resultados dentro de `<a href="#" aria-current="page">`. Propuesta: `<div aria-live="polite" aria-atomic="true">` que no se sustituya (pat-search sustituye `#results-count` y `#search-results`).
- [MODERATE] l.96-163 (core): grupos "Item type"/"New items since" sin `fieldset`/`legend`.
- [MINOR] l.49-56: input de búsqueda solo con `title`. l.168-176: orden activo sin `aria-current`.

**Products.CMFPlone.browser.templates.author.pt**: [MINOR] retrato con alt genérico (→ `alt=""`); `<nav>` de pestañas sin `aria-label`/`aria-current`; tabla con `summary` y sin `caption`.

**plone.app.contenttypes.browser.templates.file.pt**
- [MODERATE] l.33-36: `<object>` PDF con `title="PDF Preview"` sin i18n y sin fallback. Propuesta: `i18n:attributes` + enlace de descarga dentro.
- [MODERATE] l.43-47: `<video>` sin `<track kind="captions">` (a verificar si el tipo puede tener subtítulos; si no, documentarlo como limitación).
- [MODERATE] l.67, 71: `tag_alt=content_type` (repite el texto de al lado) y `tag_alt='Size'` sin i18n (P6).
- [MINOR] iconos de mimetype sin `aria-hidden`; "Download" genérico (P4).

**plone.app.contenttypes.browser.templates.image.pt**
- [MINOR] `on-error` "Image cannot be displayed" sin i18n; "Download" genérico.

**plone.app.contenttypes.browser.templates.image_view_fullscreen.pt**: [MINOR] imagen con alt=title dentro del enlace "Back to site"; página sin `main` ni h1.
**plone.app.contenttypes.browser.templates.listing.pt**
- [MODERATE] l.113-124: imagen enlazada duplicada con `alt`/`title` = título (P1 + P2).
- [MINOR] l.55: `title=item_type`.


**plone.app.contenttypes.browser.templates.listing_tabular.pt**
- [MODERATE] l.39 vs 108: `<th>` Image condicional pero `<td>` siempre presente; las filas tienen una celda de más.
- [MODERATE] l.109-111 (core): `<a>` sin `href` (se pierde al sustituir el img) con alt=título. Propuesta: `href` + `aria-hidden`/`tabindex=-1` y `alt=''`, o sin enlace.
- [MINOR] `<th>` vacío en la columna de icono; iconos sin `aria-hidden`; `summary` → `caption`; `title=item_type`.

**plone.app.event.browser.event_listing.pt**
- [MINOR] l.115-133: `ul.hiddenStructure` hace leer las fechas ISO. Propuesta: `aria-hidden="true"` o `<meta itemprop>`.


**plone.app.multilingual.browser.templates.dexterity_edit.pt**
- [MODERATE] l.59-66: botones de idioma activos solo con la clase (`aria-pressed`); sin `type="button"` (a verificar si están dentro de un form).
- [MODERATE] l.70-74: `#frame-content` recargado por AJAX sin `aria-live`; `babel_helper.js` elimina los `<legend>` (a verificar el impacto).
- [MINOR] "Loading..." sin i18n; `role="status"` dentro de un `display:none`.

**plone.app.multilingual.browser.templates.modify_translations.pt**: [MINOR] `summary` en inglés; en móvil el texto del enlace es `d-none` (→ `visually-hidden`).

**plone.app.portlets.portlets.recent.pt**: [MODERATE] l.41-42: thumbnail dentro del enlace con alt=title, título duplicado (P1). [MINOR] SVG sin `aria-hidden`; `title=Description`.
**plone.app.portlets.portlets.rss.pt**: [MINOR] `title` redundante.

**plone.app.z3cform.templates.widget.pt** (afecta a todos los formularios)
- [MODERATE] l.12-13 (core): marcador de obligatorio como `<span>` vacío con `title`. Propuesta: `aria-hidden` + `visually-hidden` "Required"; verificar `required`/`aria-required` en el input.
- [MODERATE] l.19-23 (Genweb): la ayuda no está vinculada con `aria-describedby`, se movió antes del input y se le quitó la condición (pinta un div vacío, también en modo display). Propuesta: restaurar la condición, poner un id y enlazarla.
- [MODERATE] l.27-29 (core): error no asociado (`aria-describedby`/`aria-invalid`) (a verificar en el render).
- [MINOR] l.9: widgets de grupo (radio, checkbox, fecha) con `label for` → deberían usar `fieldset`/`legend` (a verificar por widget).

**plone.app.z3cform.templates.macros.pt**: [MINOR] `tag_alt='Info'/'Error'` en inglés (el `i18n:attributes` sobre `tal:replace` no tiene efecto); `h3` fijo en el título del formulario.
**plone.locking.browser.info.pt**: [MINOR] `<button>` como hijo directo de `<dl>` (HTML inválido).
**mail_body_default.pt** (correo): [MINOR] (correo, fuera de 3.1.1 de páginas web) sin `lang`; textos mezclados ca/es sin i18n.

Sin incidencias: `login.pt` (macro), `syndication RSS/rss.xml` (XML), `TMP…alternate-languages.pt`, `document_byline.pt`.

---

### 3.3 genweb6.core · `portlets/`

**portlets/macros.pt** (`macros-genweb-portlets`: fullnews y multiviewcollection(events), vistas img_*)
- [MODERATE] l.40-51, 60-65: imagen y título enlazados por separado, con el título en span oculto (P2).
- [MINOR] l.43, 62, 81: `title` redundante. l.57-84: la descripción va antes del título en el DOM (1.3.2). Título del ítem sin titular (→ `<h3 class="h6">`). l.67, 88: `<time>` sin `datetime` (exponer ISO en `multiviewcollection.py:285`).

**portlets/fullnews/templates/macros.pt**: [MINOR] l.17: "Més notícies" enlaza a la página actual si `all_news_link` está vacío.
**portlets/multiviewcollection/templates/macros.pt**: [MINOR] l.9-10: sin titular si `showTitle` es falso (→ h2 `visually-hidden`).
**portlets/multiviewcollection/templates/list.pt** y **multiviewcollectionevents/templates/list.pt**: [MINOR] `title=Description`; `<time>` sin `datetime`; "Termini:" con los dos puntos dentro del msgid; `tal:condition` duplicado.

**portlets/news/news.pt**: [MINOR] `title` redundante; `<time>` sin `datetime`; footer con href vacío si no hay carpeta de noticias.
**portlets/esdeveniments/esdeveniments.pt**
- [MINOR] l.15-31: el bloque visual de fecha se lee como palabras sueltas (→ `aria-hidden`); `title` redundante; `<time>` envuelve `formatted_date` con un `<abbr title=ISO>`; footer con href vacío.

**portlets/grid_events/grid_events.pt**: [MINOR] título en `<p>` (→ h3); `<time>` sin `datetime`; la fecha no incluye el año (`dateType` nunca devuelve `difday_difyear`, `grid_events.py:124`); footer con href vacío.

**portlets/news_events_listing/news_events_listing.pt**
- [MODERATE] l.12, 28, 38, 52, 76, 114, 128: estado activo solo por clase (P9) → `aria-current`.
- [MINOR] iconos sin `aria-hidden`; `<p>` dentro de `<span>`; `title` "Download this event in iCal format" engañoso; `role="complementary"` sin nombre (a verificar); `id="event_listing_calendar"` fijo; `title tag` redundante.

**portlets/collection/collection.pt**
- [MINOR] SVG sin `aria-hidden`; `title` redundantes; `<time>` sin `datetime`; `show_more` comprobado dos veces.

**portlets/rss/rss.pt**: [MODERATE] imagen y título enlazados por separado (P2). [MINOR] `<time>` sin `datetime` (`item['updated']` disponible); categorías como `<span>` seguidos sin separador (→ `ul.list-inline`).
**portlets/navigation/navigation.pt**: [MINOR] `<nav>` sin `aria-labelledby` al h2 (id único por portlet); `title` redundante.
**portlets/navigation/navigation_recurse.pt**: [MODERATE] l.47: `image_scale.tag` sin `alt=''`/`title=None` (P1). [MINOR] ítem actual sin `aria-current="page"`; SVG sin `aria-hidden`; `title` redundante.
**portlets/static/static.pt**: [MINOR] cabecera y pie enlazan al mismo destino; el HTML de editor puede romper la jerarquía (a verificar).
**portlets/banners/banners.pt**: [MINOR] `role="complementary"` anidado (a verificar); banners sin `ul/li`.
**portlets/login/login.pt**: [MINOR] `id="personaltools-login"` puede chocar con el de la cabecera (a verificar); `title` = texto.
**portlets/new_existing_content/new_existing_content.pt**: [MINOR] "Error:" sin i18n; HTML externo inyectado (a verificar según la fuente).
**portlets/manage_portlets/templates/managehomeportlets.pt y managesubhome.pt** (gestión): [MINOR] iconos sin `aria-hidden`; h3 "Columna N" sin i18n; `<section id="content">` puede chocar con Plone.
**portlets/manage_portlets/templates/manage-contextual.pt**, **manage_portlets_fallback_*.pt**: [MINOR] iconos sin `aria-hidden`; guion separador suelto.

Sin incidencias propias (solo componen macros): las vistas `img_*`, `carousel.pt` y `multiple_carousel.pt` de fullnews/multiviewcollection(events), `homepage/homepage.pt`, `new_existing_content/js.pt`, `manage_portlets/templates/renderer.pt` y `edit-manager-contextual.pt`.

---

### 3.4 genweb6.core · tiles, contenidos, widgets

**tiles/macros.pt**
- [MODERATE] l.22 (macro `n-destacats`): `alt item/title` dentro del enlace que ya muestra el título (P1).

**tiles/destacats/un_destacat/destacats.pt**: [MODERATE] l.25-28: `alt` = título (repite el h2).
**tiles/destacats/cinc_destacats/destacats.pt**: [MINOR] l.13: `condition=` sin `tal:` (bug: el contenedor se pinta siempre).
**tiles/destacats/destacats.pt** ("SIN USO"): `<a role="button">` sin href; usa macros inexistentes. Propuesta: **borrar el fichero**.
**tiles/video/video.pt**: [MINOR] sin `<track>` (a verificar). Ver también el contraste del título en theme.
**tiles/twitter/twitter.pt**: [MODERATE] l.10: "Tweets by @la_UPC" fijo, sin i18n, y falso si la cuenta es otra. Propuesta: `i18n:name="account"`.

**content/carousel/carousel.pt**
- [MODERATE] l.142: `role="listbox"` inválido. Propuesta: quitarlo.
- [MODERATE] l.59-66: el botón de pausa no cambia su nombre accesible al pausar. `carousel_pause.js` ya lo alterna (§7.8); falta poner en este botón los `data-label-pause`/`data-label-play` (i18n), como en la macro. Quitar `data-bs-pause="false"` (l.41). Ver P15.
- [MODERATE] l.91-108, 116-124, 148-167: imagen y caption enlazados por separado (P1 + P2 cuando `carousel_show_title`).
- [MODERATE] l.210-216: `aria-label="Copiat"` en un enlace que dice "Copiar HTML" (2.5.3), y `<a href="#">`. Propuesta: `<button>` sin `aria-label`.
- [MINOR] `title` redundantes; iconos sin `aria-hidden`; h4 en el aviso de editores.

**content/accordion_tabs/accordion_tabs.pt**
- [MODERATE] l.39-54: ids `heading-${content/id}`/`content-${content/id}` sin `token` (las pestañas sí lo llevan). Se duplican con dos acordeones o con HTML copiado, y pueden chocar con `content-core`. Propuesta: añadir `-${token}`.
- [MODERATE] l.103-109: el mismo "Copiat"/`<a href="#">` que el carrusel.
- [MINOR] `<nav>` envolviendo el `tablist` (→ `<div>`); h4 en el aviso de editores; iconos.
- Correcto: `button` + `aria-expanded`/`aria-controls`, `region`, `tab`/`tabpanel`/`aria-selected`.

**content/existing_content/existing_content.pt**: [MINOR] "Error:" sin i18n.
**cas/login_preview.pt** (control panel): [MINOR] `label for` a un id inexistente; `<a href="#">` con un `h3` vacío que rellena el JS (→ `div`).

Sin incidencias: `widgets/fieldset`, `widgets/read_only`, `controlpanels/widgets/*_js.pt`, `content/*/js.pt`, `content/banner/banner.pt` (macro), `content/document_image/document_image.pt`, `tiles/destacats/quatre_destacats_esdeveniments`.

---

### 3.5 genweb6.upc

**browser/contact/contact.pt + contact.py**
- [MODERATE] campos `nombre` y `from_address` sin `autocomplete="name"`/`"email"` (1.3.5). z3c.form no expone `autocomplete`. Propuesta: plantilla de widget propia, subclase de TextWidget, o JS como mínimo.
- [MODERATE] (a verificar) `captcha` con `title=''`: que no quede un `<label>` vacío, y que el error ("text in the image") tenga sentido con reCAPTCHA.
- [MINOR] (a verificar) checkbox `privacidad`: label + `aria-describedby`.

**portlets/upcnews/upcnews.pt**: [MINOR] `title=summary`.

**browser/viewlets_templates/footer/footer_contact.pt**
- [MODERATE] l.95-112: redes sociales solo icono, con nombre vía `title`, `alt` en `<a>` (inválido) e `<i>` sin `aria-hidden`. Propuesta: span `visually-hidden` con el nombre de la red. (El aviso de ventana nueva ya está hecho, §7.5.)
- [MINOR] l.20, 28: el `title` del iframe es solo la dirección (→ "Mapa: …" con i18n).

**content/packet/templates/configure.pt**
- [MODERATE] l.86-87: `id="value-actual"`/`"element-actual"` dentro de `tal:repeat` (duplicados; el JS solo lee el primero).
- [MINOR] l.16: el img dice "(obriu en una finestra nova)" pero el enlace no tiene `_blank`.

**content/packet/templates/view.pt**: [MINOR] `use-macro batch_macros/navigation` fuera de slot (código muerto).
**browser/add_genweb_upc/add.pt** (admin): [MINOR] ayudas sin `aria-describedby`.
**browser/utils/templates/utils.pt** (interna): [MINOR] h5 bajo h2; textos sin i18n; `formtarget="_blank"`.
**browser/viewlets_templates/content/send_event.pt**: [MINOR] l.4, 12: `role="alert"` sobre un aviso estático renderizado en el servidor.

Sin incidencias: `contact_feedback.pt`, `views_templates/html.pt`.

---

### 3.6 genweb6.theme (SCSS / JS)

- [MODERATE] `scss/tiles/_video.scss:12, 72, 87`: `width:1140px` fijo, scroll en dos direcciones a 320px (1.4.10, a verificar). Propuesta: `max-width:1140px; width:100%`.
- [MODERATE] `scss/views/_grid_events_view.scss:33`: flip-card solo con `:hover` (ver grid_events).
- [MODERATE] `js/main/menu_accessibility.js:24-37`, patrón *disclosure* (APG) en lugar de *menu*:
  - quitar `role="menu"`/`menuitem` y también `aria-haspopup` (lo ponen el JS y Plone, `viewlets.py:121` `aria_haspopup`);
  - sustituir `<label role="button" tabindex="0">` por `<button type="button" aria-expanded aria-controls>`, emitido desde `_opener_markup_template` de `GWGlobalSectionsViewlet`;
  - `aria-expanded` en ese botón, no en el enlace;
  - no secuestrar Espacio ni flecha derecha en el enlace que navega (`menu_accessibility.js:106-127`);
  - al abrir, no mover el foco al primer ítem;
  - Escape cierra y devuelve el foco al botón.
  
  Nombre: "Submenú de X" (sustantivo; "Obre…" contradice `expanded=true`). Lo mismo para el selector de idioma (`header.pt:102-109`).
- [MODERATE] 1.4.13: los submenús se abren con `:hover` en CSS (`_header.scss:156-158, 260-270`). Si se abren con el ratón, Escape no los cierra, porque los handlers solo existen con el foco dentro (`menu_accessibility.js:84-160`). Propuesta: un `keydown` Escape en `document` que cierre cualquier submenú abierto.
- [MODERATE] `js/main/carousel_pause.js:15-22`: solo cambia el icono (ver carousel).
- [MODERATE] `js/main/copy_content.js:1-7`, `copy_universal_link.js:12-16`: la confirmación solo sale en un tooltip y el foco se pierde (input temporal + `.select()` + eliminación) (4.1.3, 2.4.3). Propuesta: `navigator.clipboard.writeText()` + aviso en un `role="status"` que ya exista en el DOM.
- [MINOR] `index.html:85-93` + `js/main/back_to_top.js`: el `<a href="#">` no mueve el foco arriba; `aria-label` fijo en catalán, sin i18n; `<aside>` con un solo enlace (2.4.3, 3.1.2). Propuesta: `<button>` que haga foco en `#portal-top` (`tabindex="-1"`), literal traducible, sin `<aside>`.
- Varios SCSS ocultan el icono `::after` de enlace externo (ver P5).
- Correcto: `--bs-primary` `#007BC1` sobre blanco 4,56:1 (justo); hover `#005f95` 6,84:1; `skip_to_content.js` y el skip link a `#main-container` funcionan.

---

### 3.7 Hallazgos nuevos de la rev. 2 (WCAG 2.2 y reglas obligatorias de la skill)

La rev. 1 no cubría los criterios nuevos de 2.2 ni algunas reglas obligatorias del harness. Se han comprobado en el código (theme compilado y templates):

- **N2 [MODERATE] 2.5.8 tamaño del objetivo (24×24).**
  - **Problema:** los indicadores del carrusel (`scss/templates/_carousel.scss:5-11`) miden **10×10 px** con márgenes de 3 px, así que los círculos de 24 px se solapan y no entra la excepción por espaciado. Pasa en `content/carousel` y en la macro de fullnews/multiviewcollection.
  - **Propuesta:** botón de 24×24 transparente con el punto visual en `::before`.
  - **Candidatos a medir (a verificar en el navegador):** iconos de redes sociales del pie y de socialtools, botones de cierre (`btn-close`), enlaces `<`/`>` y días del calendario de `news_events_listing` y `portlets/_calendar`, botón de pausa del carrusel y el botón `back-to-top`.
  - **Pasa por espaciado:** los checkboxes de etiquetas de los filtros (16 px con una separación vertical de unos 32 px).
- **N3 [MODERATE] Regla obligatoria 1.1: decorativas con `aria-hidden="true"`.** Ver P1. Afecta a todas las correcciones de imágenes del plan y a la ya publicada del álbum.
- **N4 [MODERATE] Regla obligatoria 3.2 (3.2.2 On Input).**
  - **Problema:** la regla del harness es más estricta que WCAG. Cambiar un checkbox o un select no puede alterar el contexto sin avisar antes, y pide una acción explícita. En los filtros de `filtered_contents_search` (normal y **álbum**) los resultados se recargan en cada tecla y en cada checkbox.
  - **Propuesta:** como mínimo, un texto visible antes de los filtros ("Els resultats s'actualitzen automàticament") enlazado con `aria-describedby`, más la región `aria-live` de P11. El `select#Subject` de search.pt (que lanza la búsqueda en cada `change`) sí necesita un botón "Aplicar" (ya está en su entrada, ahora CRITICAL).
- **N5 [MODERATE] 1.4.1 uso del color en enlaces.**
  - **Problema:** `_genweb.scss:455-459` quita el subrayado a **todos** los enlaces dentro de `ul` y `table`, también en el texto enriquecido del contenido. El azul `#007BC1` frente al texto `#212529` da ≈3,3:1. Cumple el 3:1 de la técnica G183, pero esa técnica exige además una señal no cromática al pasar el ratón y al recibir el foco (a verificar).
  - **Propuesta:** limitar la regla a menús y listados (`nav ul a`, `.portlet ul a`…) y mantener el subrayado en `#content-core` (listas y tablas de texto enriquecido).
- **N6 [MINOR] 2.3.3 / motion.** No hay ningún `@media (prefers-reduced-motion: reduce)` global (solo en `_coloqia.scss`). Carruseles, slider, flip-cards de eventos y transiciones lo ignoran. Propuesta: el bloque global de la SKILL (§Motion) en el theme. El slider y el autoplay ya tienen entrada propia SERIOUS.
- **N8 [INFO] 3.3.8 autenticación accesible.** El login ofrece CAS/SSO como alternativa al formulario de contraseña, así que cumple. Hay que mantener `autocomplete="current-password"` y no bloquear el pegado en los campos de contraseña (`linkchecker_intranet.pt` ya está anotado). El reCAPTCHA del formulario de contacto no es autenticación, así que 3.3.8 no aplica (ver la entrada de upc sobre captcha).
- **N9 [INFO] 2.5.7, 3.2.6, 3.3.7.**
  - 2.5.7 (arrastre): no hay interacciones de arrastre (sin sortable o drag en core/theme).
  - 3.2.6 (ayuda coherente): el contacto está siempre en el pie, cumple.
  - 3.3.7 (entrada redundante): no hay formularios de varios pasos.
- **N10. Cobertura adicional (auditoría del agente):**
  - [MINOR] (a verificar) 1.4.12: `.text-truncate-2/3/4` (line-clamp, `_new_class.scss:1-25`) corta descripciones en carruseles y tarjetas. Probar con el bookmarklet de text spacing. El texto completo está en la página de destino.
  - [MODERATE] (a verificar) 2.4.2: en vistas de raíz (`@@contact`, `@@netejar_metadades`…) el `<title>` sería solo el del sitio (`plone.app.layout` viewlets/common.py:84-124). Si se confirma, `page_title` propio por vista.
  - [MODERATE] (a verificar) Modales: el modal del login (`pat-plone-modal`, `portlets/login/login.pt:17-18`) no está verificado (focus trap, Escape, retorno del foco). Bootstrap (packet) y el offcanvas móvil lo cumplen de serie. Al modal de packet le falta el título como `h2 class="h5"` y la i18n del botón de cierre.
  - [INFO] 1.4.4: `body { font-size: 18px !important }` no bloquea el zoom. 2.1.4: `accesskey` necesita modificador; no hay atajos de una tecla. 3.2.3/3.2.4: sin incidencias (salvo el doble `render_globalnav`, ya anotado). 3.1.2: el selector de idioma pone `lang` en cada opción; los `lang` de `<html>` en templates con macro o tiles se descartan al renderizar.
  - [INFO] Dropdown del header (`_header.scss:201`): contiene enlaces enfocables, así que el scroll interno no necesita `tabindex`.

### 3.8 genweb6.serveistic

> **Estado (2026-12-01):** aplicados los CRITICAL, los SERIOUS y los fáciles sin impacto visual; ver §7.14. Siguen pendientes los cambios de comportamiento: toggle de filtros a `<button>`, región `role="status"` de Faceted, `setInterval` de `#popular`, `<nav>` alrededor de la nav del servei, `stretched-link`, `:focus-visible` en tarjetas y `tabindex` del área con scroll. También el XSS de `notificaciotic.pt`.

Rutas relativas a `src/genweb6/serveistic/`. Líneas del 2026-12-01. Los overrides jbot de `templates/` se han comparado con eea.facetednavigation 16.0a1, y lo heredado va marcado **(eea)**. Comprobado en parte en la instancia local (`/278/serveis-tic/ca` y `/ca/atic`). `indicadors_list` depende del WS y solo se ha revisado en estático.

**Recuento:**

| Severidad | Total | Detalle |
|---|---|---|
| CRITICAL | 2 | 1 a verificar |
| SERIOUS | 5 | |
| MODERATE | 10 | 2 de eea |
| MINOR | 18 | 1 de eea, 1 de core, 1 de admin |
| INFO | 4 | |

#### Cercador (vista faceted de la raíz de idioma)

**theme/scss/_homepage.scss**
- [SERIOUS] l.5-9: `#content > header > h1 { display: none }` en `template-facetednavigation_view` deja la página sin h1. El hero pinta el título del sitio como `div.h1`. Propuesta: ocultar el h1 con `visually-hidden` en lugar de `display: none` (el breadcrumb y `#social_tags` siguen ocultos).
- [CRITICAL] l.88-94: el recuento de cada filtro (`input + label span`, que añade `eea/widgets/checkbox/view.js:275`) usa `var(--bs-gray-500)`, 2,07:1 sobre blanco. Propuesta: `#5c636a` (6,09:1), como `_calendar.scss` del theme.
- [MINOR] l.97-100: `.card-body` con `max-height: 400px; overflow-x: auto` es un área con scroll sin `tabindex="0"`. Los checkboxes de dentro reciben el foco, así que con teclado se puede desplazar; se anota por la regla obligatoria 2.1.1. Propuesta: `tabindex="0"` + `role="group"` con nombre, o subir el `max-height`.
- [MINOR] l.107-123: la tarjeta `.preview-item` solo se realza con `:hover`. Propuesta: el mismo `box-shadow` con `:focus-visible` (a verificar con el contorno global de `_focus.scss` en un `<a>` que envuelve un bloque).

**browser/views_templates/faceted_container/faceted_container.pt**
- [SERIOUS] l.81-82: el título de cada servei popular es `<p class="h5">`, sin titular bajo el `h2` «Serveis més populars» (l.31) (P3). Propuesta: `<h3 class="h5 card-title text-dark">`.
- [MODERATE] l.39-91 (imagen en l.50-53, 59-62 y 68-71): la tarjeta entera es un `<a>`, y la imagen tiene `alt=title` y `title=description`. El nombre del enlace queda «Atenea Atenea Accedeix a…» (P1, P14, P22). Propuesta: `alt=""` + `aria-hidden="true"` y sin `title`. Mejor: enlace solo en el `h3` con `stretched-link`.
- [INFO] l.4-5: el `lang="en-US"` del `<html>` no se aplica, porque `main_template` lo sustituye (en local sale `lang="ca"`).

**browser/views_templates/faceted_container/faceted_container.js**
- [MINOR] l.24-38: un `setInterval` de 250 ms oculta y muestra `#popular` según la URL. Si el foco estaba dentro, se pierde, y el cambio no se anuncia. Propuesta: escuchar el evento de consulta de Faceted en vez de sondear y, si el foco estaba en `#popular`, llevarlo a la región de resultados.

**templates/eea.facetednavigation.browser.template.widgets.pt**
- [MODERATE] l.39-47: «Filtra els resultats» es un `<a href="#collapseFilters" role="button">` y el Espacio no lo activa (P10). Propuesta: `<button type="button" class="btn btn-link p-0 collapsed text-decoration-none" data-bs-target="#collapseFilters" …>`, manteniendo el `id` (lo usa `_homepage.scss:45`).
- [MINOR] l.45: chevron sin `aria-hidden` (P6).
- [MODERATE] **(eea)** l.58: `#faceted-results` se sustituye por AJAX en cada filtro sin anunciarse (P11); eea no tiene ninguna región `aria-live`. Propuesta: una región `role="status"` vacía antes de la macro `results`, que se rellena con «N resultats» al terminar la consulta.

**templates/eea.facetednavigation.views.preview-items.pt**
- [SERIOUS] l.26-28: «Resultats:» es un `<p><strong>`, no un titular (P3). Propuesta: `<h2 class="fs-6 fw-bold">Resultats</h2>` (o la clase que mantenga el aspecto) e ítems en `h3`.
- [INFO] l.5: el `lang="en"` no se aplica (como en `faceted_container.pt`).

**browser/views_templates/preview-item.pt** (`@@faceted-serveistic-preview-brain`)
- [SERIOUS] l.27-28: título del ítem en `<p class="h5">` (P3). Propuesta: `<h3 class="h5 card-title text-dark">`.
- [MODERATE] l.7-47: la tarjeta entera está dentro del `<a>`. La imagen sale de `image_scale.tag()` (`browser/views.py:84,86`) con `alt=title` y `title=title`; la imagen por defecto (l.18-21), con `alt=title` y `title=description`. En los dos casos el nombre repite el título (P1, P14, P22). Propuesta: `image_scale.tag(..., alt='', title=None, **{'aria-hidden': 'true'})` en `views.py`, y en l.18-21 `alt=""`, `aria-hidden="true"` y sin `title`.

**templates/eea.facetednavigation.widgets.checkbox.widget.pt**
- [MODERATE] l.34-41: el override quita el `<fieldset>` de eea y deja un `<legend>` suelto dentro de `card-header`. El grupo de checkboxes se queda sin nombre y el HTML no es válido (P7, P23). Propuesta mínima: `id` en el legend y `role="group" aria-labelledby` en el contenedor del widget.
- [MODERATE] **(eea)** l.53-64: con `operator_visible`, `<label for="$wid-operator">` apunta a un id inexistente y el conmutador any/all es un `<a href="#…">` (P7, P10). No está activo en local.
- [MINOR] **(eea)** l.86, 91: `title` igual al texto del label (P14).

**templates/eea.facetednavigation.widgets.text.widget.pt** y **…autocomplete.widget.pt**
- [MINOR] text l.18-19 y autocomplete l.27-28: el `legend` pasa a `d-none`, cosa que eea no hace, y el grupo de radios «all items / in current results» se queda sin nombre. Propuesta: `visually-hidden` (P9).
- [MINOR] text l.21 y autocomplete l.30: `<form id="cercadorServeistic">` fijo, que se repetiría con dos widgets (P8). Ningún CSS ni JS lo usa. Propuesta: quitarlo.

#### Servei (hero, portlets y vistas)

**browser/viewlets_templates/hero.pt**
- [CRITICAL] **(a verificar)** l.59-65 + `theme/scss/_hero.scss` l.71-134: los submenús de `#portal-serveinav` salen de `build_tree` de core (checkbox `.opener` con `display:none` y `<label role="button">` sin `tabindex`) y solo se abren con `:hover`. `menu_accessibility.js` solo actúa sobre `#portal-navbar`, así que los subenlaces no se alcanzan con teclado (2.1.1, P21).
  - Mitigación: el enlace padre lleva a la página de la sección.
  - Propuesta: cuando core cambie el opener por un botón *disclosure* (§3.6), incluir `#portal-serveinav` en el selector del JS y añadir `.keyboard-open > ul` / `:focus-within > ul` en `_hero.scss`.
- [MODERATE] l.59-65: la nav del servei es un `ul` sin `<nav>`. Propuesta: `<nav aria-label="Menú del servei">` con un msgid nuevo; el `nav` pasa a ser el elemento flex (aspecto a verificar).
- [MINOR] **(core)** `.current` sin `aria-current` y con `aria-haspopup` en los ítems de la nav del servei (P9). Se resuelve con §3.6.
- [MINOR] l.17-22: la imagen del hero tiene `alt` y `title` con el título del servei, que es justo el h1 de debajo (P1, P14). Propuesta: `alt=""`, `aria-hidden="true"` y sin `title`.

**browser/macros/indicador.pt** (portlet Indicadors y vista `indicadors_list`)
- [SERIOUS] l.13-14 y l.25: el nombre de cada indicador es un `<p>`, y las categorías son `h2`, también dentro del portlet, cuyo título ya es `h2` (P3).
  - Propuesta para la vista: indicador en `h2` y categorías en `h3`.
  - Propuesta para el portlet: `h3`/`h4`, con una variable `in_portlet`.
- [MODERATE] l.7, 63, 72, 82 y 98-99: `i18n:domain="plone"` en la macro, así que `updated_on`, `update_frequency` y `updated_now` no se traducen. «Updated on / Update frequency / Updated now» sale en inglés en páginas ca/es sin `lang` (3.1.2, P24). Lo mismo pasa con «No hi ha cap indicador…» en es/en. Propuesta: dominio `genweb6.serveistic` y msgids en los `.po`.
- [MODERATE] l.26 y 55: el `id` del `h2` es el `category_id`, sin prefijo del indicador. Se repite si dos indicadores comparten categoría, y el `aria-labelledby` apunta al primero (P8). Propuesta: `${indicador_id}-${category_id}-header`.
- [MINOR] l.33: `<p>` dentro de `<button>`. Propuesta: `<span class="d-flex mb-0">`.
- [MINOR] l.35: icono sin `aria-hidden` (P6).
- [MINOR] l.65-66: `datetime` = «dd/mm/AAAA HH:MM» (`data_access/indicadors.py:119-120`), que no es un valor válido (P12). Propuesta: exponer la fecha en ISO.
- [MINOR] l.53-55: `aria-labelledby` en un `div` genérico (nombre prohibido en ARIA 1.2). Propuesta: `role="region"`.

**browser/macros/notificacio.pt** (portlet y vista `notificacions_list`)
- [MINOR] l.27-30: `<time>` sin `datetime` (P12); `data_access/notificacio.py:35,52` tiene `effective`.
- [MINOR] l.11 y 38-39: dominio `plone`. «No hi ha notificacions» no tiene msgid y sale en catalán en es/en (P24).

**portlets/indicadors/indicadors.pt** y **portlets/notificacions/notificacions.pt**
- [MINOR] l.5-6 (los dos): `h2` con `i18n:domain="genweb"`, donde «Indicadors» y «Notificacions» no existen; en `genweb6.serveistic` sí. Propuesta: quitar el `i18n:domain="genweb"`.

**portlets/bannersportlet/bannersportlet.pt**
- [MODERATE] l.6-9: `id="baners"` fijo y `aria-labelledby="titol-baners"` a un id inexistente. Puede haber dos portlets (Local y Global) en la misma página (P8). `IBannersPortlet` no tiene `header`, así que el `role="complementary"` queda sin nombre. Propuesta: alinearlo con `genweb6.core/portlets/banners/banners.pt` (§7.13). El CSS del theme ya va por `.portlet-baners`.

**portlets/manage_portlets/templates/manage_portlets_fallback_serveitic.pt**: [MINOR, admin] l.7: `span.icon-cog` sin `aria-hidden` (P6).

**theme/scss/_hero.scss**: [INFO] l.21-37: el selector `h2` no coincide con el título del servei (`h1.h2` / `a.h2`), y en l.31 pone `var(---bs-black)`, con tres guiones. Hay que tenerlo en cuenta al tocar los titulares.

**browser/views_templates/problemes.pt**: [INFO] no está registrada en ningún zcml (plantilla muerta). Propuesta: borrarla.

**Fuera de accesibilidad:** `content/notificaciotic/notificaciotic.pt` l.27 pinta `context/cos/raw` con `structure`, sin pasar por `output` (`safe_html`). Es un riesgo de XSS si un editor pega HTML. Propuesta: `context/cos/output`.

**Sin incidencias:**
- `content/serveitic/serveitic.pt`: el h1 lo pinta el hero con `is_title_servei_h1`.
- `content/notificaciotic/notificaciotic.pt`, salvo el XSS de arriba.
- `browser/views_templates/indicadors.pt` y `notificacions.pt`: lo pendiente está en sus macros.
- `faceted_container_filters.js` y `theme/scss/_content_serveitic.scss`.

---

### 3.9 genweb6.tfemarket

> **Estado (2026-12-01):** aplicados los CRITICAL, los SERIOUS y los fáciles sin impacto visual; ver §7.14.
> - **Corrección:** el CRITICAL de las píldoras con `bg-light` era un falso positivo, porque el estado marcado y el hover se ven bien (blanco sobre #6c757d). El problema real era el texto gris sin marcar sobre #f8f9fa (4,45:1), ya corregido.
> - **La instancia local sí tiene un mercado** (`/185/eseiaat/ca/curs-actual/treballs-fi-estudis/ofertes-treballs-fi-destudis`, unas 600 ofertas) y se ha usado para probar.
> - **Pendiente:**
>   - Intro en el buscador de los modales;
>   - Escape en los modales (`data-bs-keyboard="false"`);
>   - `role="status"` de resultados;
>   - foco y movimiento reducido al abrir `?offer=`;
>   - desplegable de estado con prefijo;
>   - `<time datetime>`;
>   - `p`/`div` dentro del botón del acordeón;
>   - `td.d-flex`;
>   - «Request the offer» duplicado;
>   - indicador visible de campo obligatorio.
> - **Fallo funcional (no de accesibilidad) confirmado:** en estadísticas, con más de un mercado, el clic en una celda llama a `.dialog()` de jQuery UI, que no se carga (`$(...).dialog is not a function`), así que no hace nada.

Rutas relativas a `src/genweb6/tfemarket/`. Líneas del 2026-12-01. Revisión solo estática: la instancia local no tiene ningún `genweb.tfemarket.market`.

**Recuento:**

| Severidad | Total | Detalle |
|---|---|---|
| CRITICAL | 19 | 9 de admin, 1 a verificar |
| SERIOUS | 4 | 3 de admin |
| MODERATE | 11 | |
| MINOR | 27 | |
| INFO | 3 | |

#### Público (estudiantes y profesores): `content/market/`

**content/market/market.pt**
- [CRITICAL] l.245-246, 251-252, 262-263, 277-278, 289-290, 301-302, 315-316, 327-328, 338-339: ningún `label for` del buscador coincide con el `id` de su control. Por ejemplo, `for="title"` frente a `id="searchTitle"`; lo mismo con degree, topic, teacher, departament, type, company, date y state. Son 9 controles sin nombre (P7, P16). Propuesta: `for="searchTitle"`, etc.
- [CRITICAL] l.364-366, 370-372: los switches «grant» y «show expired» tienen `for="grant"`/`for="expired"`, pero sus ids son `searchGrant`/`searchExpired` (P16).
- [CRITICAL] l.353-359: los checkboxes de idioma no tienen `id`, y cada `<label for="language">` apunta a un id inexistente. «Developer language» es un `label` sin control (P7). Propuesta: `id string:searchLanguage-${repeat/lang/index}` y el `for` a juego. Para el grupo, `<fieldset>`/`<legend class="form-label">` o `role="group"` + `aria-labelledby`.
- [CRITICAL] l.127-130, 937-940: el botón de información de la solicitud es un `<a>` sin `href` con `data-bs-toggle="modal"`. No se puede enfocar ni usar con teclado, y no tiene nombre (P10). Propuesta: `<button type="button">` con `<i aria-hidden="true">` y un `<span class="visually-hidden">` traducido.
- [CRITICAL] **(a verificar)** l.383-386: en las píldoras de palabras clave (`btn-check` + `btn-outline-secondary bg-light`), el `!important` de `bg-light` anula el fondo de `:checked`. Una píldora marcada queda con texto blanco sobre #f8f9fa (≈1,1:1). En los botones de l.404 y l.408 pasa lo mismo con hover y active (P17). Propuesta: quitar `bg-light` o añadir una regla `:checked`/`:hover` en `_market.scss`.
- [SERIOUS] l.118-121, 515-518, 928-931: el enlace de editar solo tiene icono y no tiene nombre; el `i18n:attributes="alt edit"` no tiene efecto. Propuesta: icono con `aria-hidden` + `<span class="visually-hidden">` («Edita» y el título de la oferta).
- [MODERATE] l.383-385: el `id` de cada palabra clave es el texto de la palabra. Con espacios, el id no es válido y puede chocar con ids de Plone (P8). Propuesta: `id string:searchKey-${repeat/key/index}`.
- [MODERATE] l.377-378: «Keywords» es un `label for="keys"` sin control. Propuesta: `<fieldset>`/`<legend>` o `role="group"` + `aria-labelledby`.
- [MODERATE] l.216-221: el toggle «Mostra/Amaga cercador» es un `<a href="#collapseCercador" role="button">` (P10). Propuesta: `<button type="button">`.
- [MODERATE] l.38-46: los botones «Español» y «English» no tienen `lang` (3.1.2) ni indican cuál es el activo. Propuesta: `lang` en cada botón y `aria-pressed="true"` en el activo.
- [MODERATE] **(a verificar)** l.132-133, 942-943: el id `modal${UID}` se repite si la misma solicitud sale en «Your application» y en la tabla de la oferta (P8). Propuesta: prefijo distinto en cada tabla.
- [MINOR]
  - `<i class="bi …">` sin `aria-hidden` en l.17, 26, 120, 129, 400, 428, 517, 558, 930 y 939 (P6).
  - `aria-label="Close"` sin i18n en l.20, 29, 140, 565 y 950.
  - «Error» e «Info» fijos en l.18, 27 y 559 (P13).
- [MINOR] l.238-241: «Loading...» sin i18n y con `sr-only` (de FontAwesome) en lugar de `visually-hidden`. El contenedor `d-none` probablemente impide que el spinner se vea **(a verificar)**.
- [MINOR] l.89-90, 900-901: el botón de estado sin transiciones lleva la clase `disabled` pero no el atributo `disabled`. Propuesta: añadir el atributo.
- [MINOR] l.94-95, 526-527, 905-906: el desplegable de cambio de estado se llama solo como el estado actual. Propuesta: prefijo oculto «Canvia l'estat. Estat actual:».
- [MINOR] l.67, 870: `<th>` vacío en la columna de acciones. Propuesta: `<span class="visually-hidden">Accions</span>`.
- [MINOR] **(a verificar)** l.83, 894: `<td class="d-flex">` puede perder la semántica de celda. Propuesta: un `div.d-flex` dentro del `td`.
- [MINOR] l.448-488: `<p>` y `<div>` dentro del `<button>` del acordeón (HTML inválido). Además, el nombre del botón incluye título, profesor, codirector y badges. Propuesta: `span.d-block`.
- [MINOR] l.507-509 y 1018-1020: dos «Request the offer» por oferta, sin el título de la oferta (P4). Propuesta: texto oculto con el título y valorar dejar uno solo.
- [MINOR] l.834, 841: fechas sin `<time datetime>` (P12).
- [MINOR] l.210: atributo `condition=` sin `tal:`, que sale en el HTML.
- [INFO] l.434-442: el bloque «Desplega tot» tiene `tal:condition="False"` (código muerto). Si se reactiva, tiene que ser un `<button>`.

**content/market/market.js**
- [MINOR] l.83-87: impide desmarcar el último idioma sin decir nada. Propuesta: indicarlo en la leyenda del grupo.
- [MINOR] **(a verificar)** l.93-104: con `?offer=…&open=Y` se abre el acordeón con un scroll animado de 1 s (sin `prefers-reduced-motion`), y el foco se queda al principio de la página. Propuesta: `focus()` en el botón del acordeón y sin animación cuando el usuario pide movimiento reducido.

**theme/scss/_market.scss** (y los compilados)
- [CRITICAL] l.73: el texto de error de los widgets de profesor y codirector es `#FF0000` sobre blanco, 4,0:1. Propuesta: `#b02a37` (≈6,5:1).
- [MINOR] l.25-27, 41-47: chevron en `::after` con un glifo de icono. Propuesta: `content: "\f282" / "";`.

#### Formularios de edición (`widgets/`)

**widgets/teacher/** (`text_input_teacher.pt`, `teacher.js`, `teacher-if-teacher.js`)
- [CRITICAL] teacher.js l.37-39, teacher-if-teacher.js l.33-35: el botón «añadir» de cada resultado es un `<a>` sin `href` con `onclick`, sin nombre (`alt='add'` no es válido en `<a>`). Como el campo es `readonly` (pt l.6), **no se puede elegir profesor con teclado** (P10, P18). Propuesta: `<button type="button">` con icono `aria-hidden` y texto oculto «Afegeix <nom>».
- [CRITICAL] pt l.55-57: el input de búsqueda del modal solo tiene placeholder (P7). Propuesta: `<label>` `visually-hidden`.
- [MODERATE] pt l.42: `aria-labelledby="loginModalLabel"` apunta a un id inexistente (P19). Propuesta: id en el `h2` de l.48.
- [MODERATE] js l.28-46, 50 + pt l.65-71: resultados, «No results found» y error aparecen sin anunciarse (P11), y el error no está asociado al input. Propuesta: `role="status"` + `aria-invalid`/`aria-describedby`.
- [MODERATE] **(a verificar)** pt l.55-61: Intro en el campo de búsqueda envía el formulario de edición en lugar de buscar. Propuesta: interceptar Intro.
- [MINOR] pt l.41-42: `data-bs-keyboard="false"`, así que Escape no cierra el modal (P19). Además, l.49: «Close» sin i18n.
- [MINOR] pt l.73-83: tabla de resultados:
  - `<thead>` sin `<tr>`;
  - `th` de acciones vacío;
  - fila vacía visible antes de buscar;
  - `scope` en un `<td>` (js l.36).
- [MINOR] pt l.6, 55: `autocomplete="no"` no es válido; debe ser `off`.

**widgets/codirector/** (`text_input_codirector.pt`, `codirector.js`): los mismos hallazgos que teacher.
- [CRITICAL] js l.73-75: enlace «añadir» sin `href` ni nombre.
- [CRITICAL] pt l.53-55: input sin label.
- [MODERATE] pt l.43: `loginModalLabel`.
- [MODERATE] js l.64-86 + pt l.61-67: resultados y error sin aviso.
- [MODERATE] **(a verificar)** Intro envía el formulario.
- [MINOR] pt l.42-43, 49: Escape desactivado y «Close» sin i18n.
- [MINOR] pt l.69-80: los mismos problemas de la tabla de resultados que en teacher.
- [MINOR] `autocomplete="no"`.

#### Administración (`browser/`, admin)

**browser/views_templates/tfemarket_utils_stats.pt + .js**
- [CRITICAL, admin] pt l.56-61, 69-75 + js l.3-21: las celdas `.redirect` solo funcionan con clic. Con varios mercados abren un diálogo de jQuery UI (que probablemente no está cargado, **a verificar**) con `<span>` clicables. Propuesta: un `<a href>` en cada celda.
- [MINOR, admin] js l.8, 19: `window.open` sin aviso (P5). Además, `th` sin `scope`.
- [INFO, admin] DataTables 1.13.2 desde un CDN externo (a verificar).

**browser/views_templates/tfemarket_utils_copy_offer.pt**: [CRITICAL, admin] l.35-36: `<label>` sin `for`; el select (Select2) se queda sin nombre. l.45-46: el checkbox de confirmación tiene un `<span class="form-check-label">` en lugar de `<label for>` (P7).

**browser/views_templates/tfemarket_utils_rename_offer.pt**: [CRITICAL, admin] labels sin `for` (l.35-36, 52/56, 58-59) y checkbox con `span` (l.61-62). [MINOR, admin] ayuda sin `aria-describedby`; `style="width: 100"` no es válido.

**browser/views_templates/tfemarket_utils_delete_offer.pt**: [CRITICAL, admin] label sin `for` (l.35/39) y checkbox con `span` (l.55-56). [MINOR, admin] ayuda sin `aria-describedby`.

**browser/views_templates/tfemarket_utils_download_csv.pt**: [CRITICAL, admin] l.36-37: label sin `for` y select sin `id`.

**browser/views_templates/tfemarket_utils_fix_owner_application.pt**: [CRITICAL, admin] labels sin `for` (l.35-36, 45-46) y checkbox con `span` (l.48-49).

**browser/views_templates/tfemarket_utils_request_offer.pt**: [CRITICAL, admin] labels sin `for` y checkbox con `span`. [MINOR, admin] l.34: `form target="_blank"` sin aviso (P5). [INFO, admin] l.57-58: enlace a `@@tfemarket_utils_fix_owner_application`, pero la vista se llama `tfemarket-utils-fix-owner-application` (enlace roto, a verificar).

**browser/views_templates/reset_offers_counter.pt**: [SERIOUS, admin] l.15: sin `h1` (P20).

**browser/helpers_templates/import_titulacions.pt**: [SERIOUS, admin] sin `h1` (P20). [CRITICAL, admin] l.24-25: input file sin `id` y con un label sin `for`.

**browser/helpers_templates/import_ofertes.pt**: [SERIOUS, admin] sin `h1`. [CRITICAL, admin] labels sin `for` ni `id` (l.24-25, 36-37) y checkbox con `span` (l.33-34). [MINOR, admin] l.31: «El fitxer té capçaleres?» sin i18n.

**browser/views_templates/tfemarket_utils.pt**: [MINOR, admin] iconos sin `aria-hidden` (P6).

**Todos los utils**: [MINOR, admin] los campos obligatorios solo llevan `required`, sin indicación visible (3.3.2).

**Sin incidencias:**
- `content/offer/offer.pt` y `content/application/application.pt`: solo redirigen al mercado.
- `widgets/student/` y `widgets/modality/`.
- La parte de `codirector.js` que muestra u oculta campos según el tipo (no es un cambio de contexto).
- `theme/scss/theme.scss`.
- No hay `outline: none` en el paquete.

## 4. Limitaciones y temas fuera de los paquetes

- **CMFPlone `icons.tag(tag_alt=…)`**: genera `aria-labelledby="title"` hacia un `<title>` sin id (bug de core). Se evita no usando `tag_alt` y poniendo texto oculto propio (P6).
- **pat-search / livesearch / babel_helper.js** son JS de Plone: el `aria-live` se puede añadir desde nuestros templates, pero no cambiar el comportamiento interno sin parchear.
- **Contenido de editores** (portada, portlet estático, existing_content): la jerarquía de titulares y los alt dependen del contenido. El plan de TinyMCE a11ychecker (`docs/plan-tinymce-a11ychecker.md`) lo cubre.
- **Colores configurables** (cintillo, hero): conviene validar el contraste al guardar en el control panel.

## 5. Verificación propuesta

1. Por cada fase: axe DevTools / WAVE sobre una página representativa de cada vista tocada (listados, búsqueda, home con tiles y portlets, carrusel, formulario de contacto).
2. **Pruebas manuales** (cada `manual.md` de una feature lleva los pasos M-n que le apliquen; lector de pantalla: NVDA + Firefox y VoiceOver + Safari):
   - **Theme (A11Y-01):**
     - Tab por toda la home: todo foco visible con ≥ 3:1 (hamburguesa, buscador, `.btn`, inputs, checkboxes).
     - Shift+Tab desde el pie: ningún foco queda del todo bajo la cabecera sticky. Focos en la esquina inferior derecha frente a back-to-top y Coloq.ia.
     - Indicadores del carrusel ≥ 24 px.
     - `prefers-reduced-motion: reduce` emulado en DevTools: el slider, el autoplay y las transiciones se paran.
     - Zoom al 200 % y 320 px en la tile de vídeo y el cintillo.
   - **Cabecera y navegación (A11Y-04/05):**
     - Tab llega al botón del submenú; Enter/Espacio cambian `aria-expanded`; Escape cierra y devuelve el foco, también si se abrió con hover.
     - Offcanvas móvil: trap, Escape y el foco vuelve al hamburguesa.
     - VO+U (landmarks): `nav` con nombres distintos y sin landmarks anidados. El ítem actual se anuncia como "página actual".
     - Selector de idioma: cada idioma con su pronunciación.
     - down-hero: el foco acaba en el contenido.
   - **Carruseles (A11Y-06):**
     - Tab entra en el carrusel y la rotación se para.
     - El botón de pausa cambia de nombre. Prev/next se activan con Enter.
     - NVDA H/K: diapositiva "N de M", sin titulares `aria-hidden`, y no se anuncia cada rotación.
   - **Macros, listados y portlets (A11Y-07/08/09):**
     - NVDA H/Shift+H: h1 → h2 → h3 sin saltos (sobre el HTML renderizado por Diazo).
     - NVDA K: sin "Veure", "Més" ni `<`/`>` sueltos, y un solo enlace por ítem.
     - Tab: ningún enlace invisible recibe el foco.
   - **Formularios y AJAX (A11Y-10/03):**
     - Filtros y búsqueda: "N resultats" se anuncia una vez y el foco no se mueve.
     - Enviar con errores: el foco va al resumen o al primer campo, y el error se lee asociado.
     - Copiar enlace: se anuncia "Copiat" y el foco sigue en el botón.
     - Modales (login, packet): trap, Escape y retorno del foco.
     - Se puede pegar en el campo de contraseña.
   - **MINOR/i18n (A11Y-11):** axe/WAVE en ca, es y en: sin literales accesibles en otro idioma ni `title` redundantes.
3. Revisión con el agente `accessibility` en modo B por feature (`a11y_code.md` con veredicto).
4. Zoom al 200 % y viewport de 320 px (vídeo, tarjetas).
5. Antes de cerrar cada fase, buscar con grep selectores CSS que dependan del tag de los titulares modificados (`h5 + a`, `.card h5`…).
6. WCAG 2.2: medir los destinos táctiles (24×24), probar con `prefers-reduced-motion: reduce` y comprobar que nada fijo tapa el foco (N2, N6, N7).
7. Pasar la checklist de autoevaluación de `mandatory-accessibility-rules-wcag-aa.md` (9 puntos) en cada PR.

## 6. Encaje con el flujo del harness

- El troceo en features está en §2 (A11Y-01 a A11Y-11). Para cada feature, el agente `accessibility` audita en modo B y deja `a11y_code.md` con el veredicte. El `reviewer` exige `APPROVED` (o `APPROVED_WITH_NOTES`) en features con UI.
- Con este mapa, cualquier fase que deje un CRITICAL o SERIOUS abierto sale `CHANGES_REQUESTED`. A11Y-01, 02 y 04 (todos los CRITICAL) deben cerrarse enteras o documentar la mitigación (p. ej. el autoplay del tile de vídeo con `controls` + `muted`).
- **Hecho (2026-11-23):** `.harness/config.json` y `feature_list.json` registran los paquetes `genweb6-core`, `genweb6-theme` y `genweb6-upc`.
  - Sus `packageRoots` apuntan a `src/genweb6.*`.
  - Los tres son `uiPackages`, así que la puerta de feature exige `a11y_code.md` en cualquier feature que los toque.
  - Se editó a mano porque `apply-packages` no admite varios paquetes en layout `unified` ni rutas bajo `src/`. El modo brownfield (`adopt`) sí los admite.
- **Pendientes:**
  - Ningún paquete tiene todavía `init.sh`, y `./init.sh` solo avisará. Hay que crearlo (tests y lint del paquete) para que la puerta ejecute algo.
  - `.harness/baseline.json` tiene `a11y_max_serious: null`. Cuando se cierren A11Y-01 a A11Y-09, se puede fijar a `0`.
- Cada `manual.md` de una feature debe incluir como mínimo un paso de teclado (Tab/Enter/Espacio) y, cuando haya AJAX, uno de lector de pantalla o de `aria-live` (comandos en `A11Y-PATTERNS.md` §Screen reader commands).

## 7. Hecho

Puntos de §3 ya resueltos. Se quitan de §3 para que allí solo quede lo pendiente. Sin commit todavía.

### 7.1 genweb6.core · `browser/viewlets_templates/header/header.pt` (2026-11-24)

- [SERIOUS] Botón hamburguesa con `aria-label` «Tanca» cuando abre el menú (4.1.2, 2.4.6). **Hecho:** msgid nuevo `btn_open_menu` («Obre el menú» / «Abrir el menú» / «Open menu»).
- [MODERATE] `<nav role="navigation">` con role redundante y sin nombre. **Hecho:** fuera el role; `aria-label` traducible y distinto en cada `nav`: `nav_main_label` («Menú principal») en el de escritorio y `nav_main_mobile_label` («Menú principal (mòbil)») en el móvil. El del pie sigue pendiente en `linksfooter.pt` (§3.1).
- [MINOR] `div role="search"` alrededor del `<form role="search">` de searchBox. **Hecho:** fuera el role del div.
- [MINOR] Título «Menú» del menú móvil con `i18n:translate=""` sin dominio. **Hecho:** `i18n:domain="genweb"` y msgid `label_menu`.
- [MINOR] Selector de idioma hecho con `<a href="#">` y `title` redundante; el JS le ponía `role="menu"` sin `menuitem`. **Hecho:**
  - Ahora es un `<button type="button">` con `aria-expanded`, sin `title` ni `aria-haspopup` (patrón *disclosure*: una lista de enlaces, no un menú ARIA).
  - `menu_accessibility.js` (genweb6.theme): ya no pone `role="menu"`; el botón se abre y cierra con clic, Intro y Espacio (nativos del `<button>`); Flecha abajo lo abre; Escape lo cierra desde el botón o desde un idioma y devuelve el foco al botón. El botón se busca como `:scope > button.nav-link` (antes `a.nav-link`, que ahora sería el primer idioma).
  - `_header.scss`: el botón tiene el mismo aspecto que los enlaces del menú (sin fondo ni borde, misma tipografía, padding, `float` y color al pasar el ratón). CSS y JS recompilados por el `grunt watch`.
- [MINOR] `<li><hr></li>` como separador en el menú móvil. **Hecho:** `aria-hidden="true"` en los tres `li`, así no cuentan como elementos de la lista.

Traducciones añadidas en `genweb.po` (ca, es, en): `btn_open_menu`, `label_menu`, `nav_main_label`, `nav_main_mobile_label`.

Comprobado: la plantilla compila con Chameleon (`z3c.pt`) y los catálogos pasan `msgfmt -c`. Falta probarlo en el navegador (teclado y lector de pantalla) en un sitio con el tema Genweb.

### 7.2 genweb6.core · `browser/macros/searchBox.pt` (2026-11-24)

- [CRITICAL] El enlace «Advanced Search…» estaba en `.hiddenStructure`: era enfocable con el tabulador, pero el foco no se veía (2.4.7). **Hecho:** el contenedor pasa a `visually-hidden-focusable` (Bootstrap 5.3, ya en el CSS del tema). Sigue oculto, y aparece cuando el enlace recibe el foco. Afecta a las dos búsquedas (escritorio y móvil), porque usan la misma macro.

Falta comprobar en el navegador dónde aparece el enlace al recibir el foco, dentro de la cabecera, y que no tape nada.
- [MINOR] Botón de buscar con `alt` (no válido en `<button>` ni en `<i>`) y un `i18n:translate="label_search;"` con `;` que traducía el contenido del botón. **Hecho:** solo queda `aria-label` (`label_search`), y el icono lleva `aria-hidden="true"`, sin `alt` ni `title`.

### 7.3 genweb6.core · `browser/viewlets_templates/header/cintillo.pt` (2026-11-24)

- [SERIOUS] El texto del cintillo se cortaba en una línea (`nowrap` + ellipsis) y solo se veía entero con `:hover`; con teclado, en táctil o a 320 px se perdía (2.1.1, 1.4.10, 1.4.13). **Hecho:** se muestra siempre entero (`_header.scss` de genweb6.theme: fuera `nowrap`, ellipsis y `:hover`; `overflow-wrap: anywhere` para que las URL largas no desborden a 320 px). Fuera también el `tabindex="0"` del `<strong>`, que ya no hace falta. CSS recompilado por el `grunt watch`.
  - Efecto visible: un aviso largo ocupa varias líneas en vez de una. Si se prefiere mantenerlo en una línea, la alternativa es un botón *disclosure* con `aria-expanded` («Mostra'n més»).

### 7.4 genweb6.core · `browser/macros/hero.pt` (2026-11-24)

- [SERIOUS] `a.down-hero` (hero a pantalla completa) era un enlace solo con icono, sin nombre, y hacía una acción. **Hecho:**
  - Ahora es un `<button type="button">` con el icono `aria-hidden` y el texto oculto «Anar al contingut principal» (msgid ya existente, el del enlace de salto).
  - `header.js` (genweb6.theme): selecciona `#hero .down-hero`; después del scroll lleva el foco a `#main-container` (le pone `tabindex="-1"` si no lo tiene), así que el siguiente Tab sigue desde el contenido.
  - `_hero.scss`: el botón no tiene fondo, borde ni padding (se ve igual que antes). `_header.scss`: sin contorno en `#main-container` cuando recibe el foco por programa.
- [SERIOUS] En el estilo nuevo, `div role="heading" aria-level="1"` envolvía un `h1` y un `div.h2`, y el `h1` del hero salía en todas las páginas (dos `h1`). **Hecho:** fuera el `role`/`aria-level`; el título es `h1` solo en la home y `div.h1` en el resto, como en el estilo antiguo. Los estilos ya cubren `h1` y `.h1`.
- [SERIOUS] El enlace `wrapper-img-link` (`_blank`) podía quedar sin nombre, porque su texto es `img_hero_alt`, que vale `' '` por defecto. **Hecho:** en los dos casos (con texto e imagen y sin), el enlace solo se pinta si tiene texto, y añade el aviso oculto «(Obrir link a una finestra nova)» (msgid `obrir_link_finestra_nova`, P5). Fuera el `title`, que repetía el mismo texto.

Comprobado: la plantilla compila con Chameleon (`z3c.pt`) y el JS y el CSS se han recompilado. Falta probar en el navegador, con un sitio que tenga el hero a pantalla completa y enlazable: que el botón baja y deja el foco en el contenido, y que sin texto configurado no aparece el enlace.

### 7.5 Pie de página y avisos de ventana nueva (P5) en todos los templates (2026-11-24)

**browser/viewlets_templates/footer/linksfooter.pt**
- [MODERATE] Enlaces de navegación del pie sin `<nav aria-label>`. **Hecho:** el contenedor `#footer-links` pasa de `div` a `nav` con `aria-label` traducible (`footer_nav_label`, «Navegació del peu de pàgina»; añadido a `genweb.po` ca/es/en). El CSS va por id, así que no cambia nada visual.
- [MODERATE] `render_globalnav` se pinta dos veces (a verificar). **Verificado, sin cambios:** el tema oculta los elementos repetidos de cada copia con `display: none` (`_footer.scss`: en la primera lista los que no son carpeta, en la segunda las carpetas), que también los esconde a los lectores de pantalla, así que no se leen dos veces.

**browser/viewlets_templates/footer/footer.pt**
- [MINOR] Logo con `_blank` sin aviso y `title` = `alt`. **Hecho:** fuera el `title` del `img` y aviso oculto de ventana nueva. Los otros enlaces del pie (contacto, mapa del sitio, accesibilidad, aviso legal y cookies) tienen `target` calculado, así que también llevan el aviso, condicionado a `target == '_blank'`; para eso, el `i18n:translate` de cada enlace pasa a un `<span>` interior (mismos msgids).

**browser/viewlets_templates/footer/coloqia.pt**
- [MINOR] El aviso de pestaña nueva solo estaba en `title`. **Hecho:** aviso oculto dentro del enlace.

**P5: aviso de ventana nueva en el resto de templates.** Todos los enlaces con `target="_blank"` (fijo o calculado) llevan como último hijo `<span class="visually-hidden"> (Obrir link a una finestra nova)</span>` (msgid `obrir_link_finestra_nova`). Si el `target` es calculado, el aviso tiene un `tal:condition` con la misma condición.
- genweb6.core:
  - `portlets/rss/rss.pt` (4 enlaces);
  - `portlets/navigation/navigation_recurse.pt`;
  - `content/carousel/carousel.pt` (4);
  - `tiles/macros.pt` (2);
  - `tiles/destacats/` (destacats, un_destacat, dos_destacats, tres_destacats);
  - `tiles/video/video.pt` (2);
  - `browser/viewlets_templates/content/socialtools.pt`;
  - `browser/macros/banner.pt` (2);
  - `browser/viewlets_templates/header/header.pt` (los dos logos);
  - `browser/macros/login.pt`;
  - `browser/macros/leadimage.pt`;
  - `templates/plone.app.contenttypes.browser.templates.link.pt`;
  - y los del pie de arriba.
- genweb6.upc:
  - `browser/viewlets_templates/footer/footer_contact.pt` (Directori UPC y redes sociales);
  - `portlets/upcnews/upcnews.pt` (título y «més»).
- Donde el enlace pintaba su contenido con `tal:content` o `i18n:translate`, el contenido pasa a un hijo (`<tal:t>` o `<span>`) sin cambiar el texto visible ni los msgids (`login.pt`, `link.pt`, `footer_contact.pt`).
- **Sin cambios, ya tenían un aviso accesible:**
  - `folder_index_view.pt` (las dos copias) y `filtered_contents_search*.pt`, con un icono con `alt`;
  - `footer/logosfooter.pt`, con un texto oculto que ya lo dice.
- **Pendientes, porque el enlace se debe rehacer:**
  - `upcnews.pt` l.17, el icono `external-url-icon`, sin texto y duplicado;
  - `un_destacat/destacats.pt` l.15, un enlace dentro de `aria-hidden`.

  Están en §3.

Comprobado: los 20 templates modificados compilan con Chameleon (`z3c.pt`) y los catálogos pasan `msgfmt -c`. Falta probarlo en el navegador.

### 7.6 genweb6.core · `browser/viewlets_templates/content/socialtools.pt` (2026-11-24)

- [SERIOUS] «Copiar enllaç» tenía `aria-label` = «Copiat!» y era un `<a href="#">`. **Hecho:** `<button type="button">` cuyo nombre es «Copiar enllaç» (texto oculto); icono `aria-hidden`; fuera el `aria-label` y el `data-bs-original-title`. El tooltip «Copiat!» se mantiene (visual) y la confirmación se anuncia en una región `role="status"` del bloque.
- [MODERATE] Redes sociales solo con icono y el nombre solo en `title`. **Hecho:** texto oculto «Comparteix a X» (msgid nuevo `share_on_network` con `${network}`, ca/es/en) e icono `aria-hidden`. Se mantiene el `title` como ayuda visual.
- [MODERATE] La copia con `.select()` sobre un `<input>` temporal dejaba el foco en `<body>`. **Hecho** (`copy_universal_link.js`, genweb6.theme): `navigator.clipboard.writeText()`, que no mueve el foco; si no está disponible (http o navegador antiguo), la copia antigua con un `textarea` temporal y después vuelve a poner el foco en el botón. En los dos casos anuncia «Copiat!» en la región `role="status"`.
- [MINOR] «Comparteix:» no asociado al grupo. **Hecho:** los enlaces van en un `div role="group"` con `aria-label` «Comparteix» (msgid existente); el texto visible «Comparteix:» queda `aria-hidden` para que no se lea dos veces.
- `_social.scss`: el botón tiene el mismo aspecto que los enlaces (sin fondo, borde ni padding). JS y CSS recompilados por el `grunt watch`.

Comprobado: la plantilla compila con Chameleon (`z3c.pt`) y los catálogos pasan `msgfmt -c`. Falta probar en el navegador: con teclado (Tab al botón, Intro/Espacio copia y el foco no se mueve) y con lector de pantalla (anuncia «Copiat!» y «Comparteix a Facebook…»).

### 7.7 genweb6.core · `browser/viewlets_templates/content/important.pt` (2026-11-24, solo editores)

- [MINOR] `role="alert"` sobre un aviso estático que sale al cargar la página, e icono sin `aria-hidden`. **Hecho:** fuera el `role="alert"` (se mantienen las clases `alert` de Bootstrap, que son solo de aspecto) e icono `aria-hidden="true"`. El botón de cerrar (`data-bs-dismiss="alert"`) funciona igual: Bootstrap no depende del `role`.

Comprobado: la plantilla compila con Chameleon (`z3c.pt`).

### 7.8 genweb6.core · `browser/macros/carousel/carousel.pt` (2026-11-24; vistas carrusel y carrusel múltiple de los portlets fullnews y multiviewcollection)

- [CRITICAL] Anterior/siguiente del carrusel múltiple eran `<a type="button">` sin `href`, sin foco de teclado. **Hecho:** `<button type="button">` con iconos `aria-hidden`.
- [SERIOUS] Carrusel múltiple con `data-bs-ride="carousel"` (autoplay) y sin pausa (2.2.2). **Hecho:**
  - Botón de parar/reanudar, primero en el orden de Tab, arriba a la izquierda (`_carousel.scss`).
  - Su nombre alterna «Aturar / Iniciar la reproducció automàtica del carrusel» (msgids `carousel_stop_autoplay`, ya existente, y `carousel_start_autoplay`, nuevo en ca/es/en; van en `data-label-pause`/`data-label-play`). Sin `aria-pressed` (APG).
  - `carousel_pause.js` (genweb6.theme, común con `content/carousel`): alterna el nombre y el icono; para mientras el foco está dentro y reanuda al salir (si el usuario no lo había parado); con `prefers-reduced-motion: reduce` no arranca.
  - Bootstrap 5.3 volvía a arrancar el carrusel al quitar el ratón de encima aunque el usuario lo hubiera parado. Ahora, al parar, se pone `ride` a `false` en la instancia, y al reanudar vuelve a `'carousel'`.
  - Probado con Bootstrap 5.3 en Chromium: autoplay, pausa que se mantiene tras el hover, nombre que alterna, parada con el foco dentro, reanudación al salir y `prefers-reduced-motion`.
- [CRITICAL] `alt obj/image_caption`: si era `None`, la imagen quedaba sin `alt`. **Hecho:** `alt python:obj.get('image_caption') or ''`, sin `title`. La imagen por defecto lleva `alt=""` (antes repetía el título).
- [MODERATE] `role="listbox"` sin `option`. **Hecho:** fuera. La región con `aria-roledescription` (opcional) no se ha hecho.
- [SERIOUS] Titulares `<h5>`/`<h6>` con `aria-hidden` y un span oculto duplicado. **Hecho:** `<h3 class="title h5">` (carrusel) y `<h3 class="title h6">` (múltiple) con el enlace dentro, sin span ni `title`; h3 porque el título del portlet es h2. La clase `title` pasa del `<a>` al `<h3>` para conservar el aspecto (`.title *`); en `_carousel.scss`, el hover del múltiple ahora cubre también `.title > a`, y los selectores por tag (`.carousel-caption h5`, `.col-md-2 … h6`) cubren también `.h5`/`.h6`.
- [MODERATE] Imagen y título enlazados por separado en el múltiple (P2). **Hecho:** el enlace de la imagen queda `tabindex="-1" aria-hidden="true"` con `alt=""`, sin span ni `title`; el enlace bueno es el del titular.
- [INFO] Clones del carrusel múltiple: con menos de 4 resultados había tarjetas repetidas en la misma diapositiva. **Hecho** (`multiple_carousel.js`): se clonan como máximo `n - 1` tarjetas, así que cada diapositiva muestra las n distintas. Con 4 o más, igual que antes. `multiple_carousel.min.js` regenerado (`grunt uglify:js`).
- [MINOR] `<time>` sin `datetime`. **Hecho:** `datetime` en ISO 8601. Para eso, los dos portlets (`fullnews.py`, `multiviewcollection.py`) añaden `date_iso` a cada resultado, con la misma fecha que se muestra (publicación o, si no hay, modificación), mediante la función nueva `toISODate` de `utils.py`.

Comprobado: la macro y las cuatro plantillas de portlet que la usan compilan con Chameleon; `toISODate` probada; catálogos con `msgfmt -c`. Falta verlo en un sitio real (aspecto del botón de pausa y de los titulares).

### 7.9 genweb6.core · `browser/macros/leadimage.pt` y `browser/macros/login.pt` (2026-11-24)

**leadimage.pt** (imagen principal de Document/News Item)
- [MODERATE] `<figcaption>` dentro del `<a>`. **Hecho:** pasa a hijo directo de `<figure>`, después del enlace. El CSS (`figure.newsImageContainer figcaption`) no depende de dónde está.
- [SERIOUS] El enlace a la imagen grande tenía como nombre el `alt` = título del contenido (repetía el h1). **Hecho:** la imagen va con `alt=""` y sin `title` (`images.tag(..., alt='', title=None)`), y el enlace se llama «Amplia la imatge (Obrir link a una finestra nova)» (msgid nuevo `enlarge_image`, ca/es/en). Queda abierto: si alguna imagen es informativa, necesitaría un alt descriptivo, pero el tipo de contenido no tiene ese campo.

**login.pt**
- [MODERATE] `id="accordionLogin"` duplicado sin CAS. **Hecho:** el bloque de CAS solo se pinta con CAS activado (`tal:condition="cas/enabled"`). Sin CAS, antes salía el formulario dos veces (el normal y el del acordeón) y el enlace a CAS aunque estuviera desactivado. *A confirmar que nadie contaba con ver el enlace a CAS con CAS desactivado.* La vista previa del panel de control de CAS tiene su propio template (`cas/login_preview.pt`) y no cambia.
- [SERIOUS] `h5` tras el h1, salto de nivel. **Hecho:** «Heu oblidat la contrasenya?» es `h2` sin CAS (justo bajo el h1 «Inicia la sessió») y `h3` con CAS (dentro de la sección «Entra només en aquest lloc», que es un h2). La macro `login_site` recibe `forgot_h3` de quien la llama. Clase `h5` para mantener el aspecto.
- `_login.scss` (genweb6.theme): el color primario de `#loginGW` iba a todos los `h2` y ahora va a `.accordion-header`, para que el nuevo h2 no cambie de color. CSS recompilado por el `grunt watch`.

Comprobado: las plantillas compilan con Chameleon (`z3c.pt`) y los catálogos pasan `msgfmt -c`. Falta verlo en la página de login con CAS y sin CAS, y en una noticia con imagen y pie.

### 7.10 genweb6.core · `browser/macros/macros.pt` (2026-11-24; fechas de eventos)

- [MINOR] `<p class="event-years">` dentro de `<time>` (anidamiento inválido). **Hecho:** pasa a `<span>`; en `_grid_events_view.scss` (genweb6.theme) se le pone `display: block` para que el año siga en su propia línea.
- [MINOR] `<time>` sin `datetime`. **Hecho:** los cinco `<time class="event-days">` llevan `datetime` con la fecha ISO (`AAAA-MM-DD`) del primer o del último día. Las cuatro vistas que construyen los eventos añaden `firstdate_iso` y `lastdate_iso` al diccionario: el portlet `grid_events`, los tiles `destacats` y `quatre_destacats_esdeveniments`, y las dos consultas de `browser/events.py`. Si alguna otra llamada no los pasa, el atributo simplemente no sale.

Comprobado: la plantilla compila con Chameleon, los módulos Python importan, y el CSS se ha recompilado.

### 7.11 Verificación en la instancia local (2026-11-24)

Probado en `http://localhost:11001/185/eseiaat/ca/accesibilidad/prueba-01`, con contenido de prueba creado para ello:
- una página;
- 5 noticias (con imagen y pie, sin pie, con imagen vertical y sin imagen);
- 3 eventos futuros;
- un enlace externo que se abre en una ventana nueva;
- en la columna izquierda, los portlets de noticias en carrusel y en carrusel múltiple, la agenda en cuadrícula y un RSS.

**Comparación con el código original** (`git stash` / `stash pop` en genweb6.core, genweb6.theme y genweb6.upc, reiniciando la instancia en cada versión):
- Capturas por elemento (cabecera, cada portlet, contenido y pie) a 1920 y 393 px en 8 páginas, 120 en total.
- Al final, 96 son idénticas. Las otras 24 solo cambian en lo esperado:
  - el botón de pausa nuevo del carrusel múltiple;
  - diferencias de subpíxel en el pie y en el mapa (las teselas cargan distinto cada vez).
- Cabecera y contenido principal: idénticos en todas las páginas.
- Todas las páginas responden 200, sin errores JS y sin errores en el log de la instancia (aparte de los avisos de purga de caché hacia `gw6pfe1.upc.edu`, que también salen con el código original).

**Regresiones visuales encontradas y corregidas durante la prueba:**
- El globo del selector de idioma salía negro (el `<button>` no hereda el color de enlace). **Corregido:** `color: var(--bs-link-color)` en `_header.scss`.
- Carrusel simple en móvil: el título salía oscuro sobre la franja negra. **Corregido:** el blanco también se aplica al enlace del titular (`.carousel-caption .h5 a`, `_carousel.scss`).
- Títulos de los dos carruseles en negrita (antes el `h5`/`h6` los dejaba a 400). **Corregido:** `.title.h5, .title.h6 { font-weight: 400 }` en `_carousel.scss`.
- El aviso oculto de ventana nueva añadía un espacio visible antes del icono de enlace externo («Avís legal ↗»). **Corregido:** el aviso va pegado al texto y al `</a>` en las 14 plantillas afectadas.
- Además, los comentarios añadidos a las plantillas pasan a `<!--! … -->` (Chameleon), para que no salgan en el HTML.

**Comprobaciones en el DOM y de comportamiento (44 de 44 correctas):**
- Cabecera, buscador y pie, según §7.1–7.3 y §7.5.
- Selector de idioma con teclado: Intro y Espacio abren, Tab entra en los idiomas, Escape cierra y devuelve el foco.
- «Advanced Search» visible al recibir el foco.
- Compartir: «Copiar enllaç» copia, deja el foco en el botón y anuncia «Copiat!».
- Imagen principal; carruseles (botones, pausa con el nombre que alterna, titulares, `alt`, `datetime`, sin tarjetas repetidas); agenda (`datetime`, sin `<p>` dentro de `<time>`); RSS; vista de Enlace; login.
- Todos los `_blank` visibles de las páginas probadas llevan el aviso.

**Observaciones:**
- Este sitio no tiene activados el cintillo, los enlaces del pie (`#footer-links`) ni el hero a pantalla completa, así que esas partes no se han podido ver en el navegador.
- La cabecera de escritorio solo aparece a partir de unos 1920 px; por debajo se usa el menú móvil.
- El RSS de EEBE no respondió en 5 s al arrancar la instancia y el portlet no se pintó, porque nunca había cargado. El log dejó el aviso nuevo. Es el comportamiento previsto (§ portlets RSS).

### 7.12 Todos los CRITICAL y SERIOUS pendientes de §3 (2026-11-24)

Repartido en cuatro bloques sin ficheros en común (plantillas de vistas, overrides de Plone, portlets/tiles/contenidos y SCSS del tema). Las traducciones nuevas se añadieron después, todas juntas, a `genweb.po` (ca/es/en).

**Vistas (`browser/`)**
- `filtered_contents_search.pt` y `_ajax.pt`:
  - El buscador tiene `<label>` oculto.
  - Cada etiqueta tiene su checkbox con `id`/`for`, en un `role="group"` ligado al título «Etiquetes».
  - Los resultados llevan un `h2` oculto («Resultats de la cerca») y sus títulos pasan a `h3`.
  - La miniatura, solo con imagen, queda fuera del Tab y oculta (P2).
- `news_listing.pt`: título de cada noticia en `h2`. El enlace de imagen queda fuera del Tab, sin `title` ni span oculto.
- `folder_index_view.pt`: primer nivel en `h2` (era `h3` bajo el `h1`). El `browser/folder_index_view.pt` de la raíz no estaba registrado y se ha borrado (`git rm`).
- `homepage.pt`: si el hero no pinta el `h1` (sin título configurado), hay un `h1` oculto con el título del sitio.
- `netejar_metadades.pt`: `#d9534f` → `#b52b27`.
- `add_genweb_upc/add.pt` (upc): `id` en los controles de los `label for` y `fieldset`/`legend` en los radios.
- `managehomeportlets.pt` y `managesubhome.pt`: label oculto en cada anchura de columna («Amplada de la columna N de la fila M», msgid `label_column_width`).

**Overrides de Plone (`templates/`)**
- `search.pt`:
  - El enlace de la miniatura solo se pinta con imagen, fuera del Tab y oculto.
  - El `select` de etiquetas tiene label y un botón «Aplica». **Ya no busca en cada cambio** (era un script de la propia plantilla).
  - Las flechas arriba/abajo funcionan dentro del desplegable.
- `image.pt`: fuera el enlace de la imagen a pantalla completa (repetía el botón «Pantalla completa»); sin `title`.
- `listing.pt` y `listing_summary.pt`:
  - Títulos en `h2` (`.listing-item-title`).
  - «Llegir més» con el título oculto («sobre …», msgid `read_more_about`).
  - El tercer enlace (imagen) queda fuera del Tab y oculto.
- `event_listing.pt`: el día del calendario es un `div` (era un `h3` solo por estilo).
- `dexterity_edit.pt` (multilingual): label en el selector de idioma.
- `modify_translations.pt`: títulos `h2.h3`; tabla con `thead`/`th scope` (cabecera visualmente oculta) y `th scope="row"` para el idioma.
- `plone.app.portlets.portlets.rss.pt`: «Mostra més» con el título del portlet oculto.

**Portlets, tiles y contenidos**
- Portlets:
  - `multiviewcollection/macros.pt` y `collection.pt`: «Més» con contexto.
  - `collection.pt`: el enlace de imagen solo se pinta con imagen, usa `itemUrl` y queda fuera del Tab y oculto.
  - `esdeveniments.pt`: el día es un `span` y el título del acto un `h3`; el bloque visual de la fecha es `aria-hidden`, porque el `<time>` ya la da.
  - `news_events_listing.pt`: las flechas `<`/`>` llevan texto oculto («Dia/Setmana/Mes anterior/següent»).
  - `static.pt`: la cabecera es un `h2.portlet-title`.
- Tiles:
  - `tiles/macros.pt`: `alt=""` (antes la imagen salía sin `alt`).
  - `un_destacat`: enlace de imagen con `tabindex="-1"`.
  - `dos_destacats`: título en `h3`.
  - `tres_destacats`: ítems en `h3`.
  - `video.pt`: fuera el `tabindex="0"` y el `outline` anulado. Sin `autoplay` en el HTML: con `controls` y `playsinline`, solo se reproduce solo si no se ha pedido menos movimiento.
  - `formulari_existent.pt`: ya no pinta un segundo `h1` (ni un `#content-core` duplicado).
- Contenidos:
  - `content/carousel/carousel.pt` (igual que §7.8): botones en el carrusel complejo, titulares reales (`h2`), pausa con nombre alterno y primera en el Tab, fuera `data-bs-pause="false"` y `role="listbox"`.
  - `upcnews.pt` (upc): el icono `external-url-icon` deja de ser un enlace vacío.
  - `packet/configure.pt` (upc): `<label for>` + `id` únicos.
  - `utils.pt` (upc): sin el `id="user"` duplicado.

**Tema (SCSS)**
- Partial nuevo `_focus.scss`:
  - Anillo de foco global de 3 px (`--gw-focus-color` = primary-hover, 7,22:1 sobre blanco; blanco sobre fondos oscuros o primarios).
  - El mismo anillo en los componentes de Bootstrap que lo anulaban.
  - Bordes de los campos de formulario a `gray-600` (4,69:1, N1).
- `_header_mobile.scss` y `_header.scss`: foco visible en la hamburguesa y en el botón de buscar.
- `_video.scss`: fondo oscuro en «Fons obscur» (de 1,14:1 a 9,12:1).
- `_slider.scss`: pausa con hover/foco y sin animación con `prefers-reduced-motion`.
- `_calendar.scss`: días fuera del mes `#5c636a` (6,09:1 y 5,13:1).
- `_genweb.scss`: `scroll-padding-top` por la cabecera fija (92 px, o 72 px encogida) (N7).
- Ajustes para que los cambios de etiqueta no cambien el aspecto: `_filtered_contents_search_pretty_view.scss`, `_folder_index_view.scss`, `_news_listing.scss`, `_listing_view.scss`, `_event_listing.scss`, `_esdeveniments.scss`, `_destacats_2.scss`, `_destacats_3.scss`, `_estatic.scss`.

**Verificación (instancia local, `/ca/accesibilidad/prueba-02`):**
- Contenido creado para ello:
  - página, imagen y noticias con etiquetas;
  - carpetas con las vistas `news_listing`, `folder_index_view`, cerca filtrada y `event_listing`;
  - colecciones con `listing_view` y `summary_view`;
  - carruseles (contenido) simple y complejo;
  - portlets de colección, multivista, esdeveniments, calendario y estático.
- Comparación con el código original (`git stash`/`stash pop`, reinicio en cada versión): 278 capturas por elemento a 1920 y 393 px en 19 páginas (también la cerca de Plone y las páginas de administración).
  - 172 son idénticas.
  - Las demás solo cambian en lo esperado: bordes de campos más oscuros (N1), botón de pausa, mapa y cabecera fija en las capturas.
  - Cambios de altura que quedan:
    - la página de administración de traducciones (títulos `h2` y tabla con cabecera);
    - el carrusel complejo (ya no repite tarjetas).
- Regresiones encontradas en la propia prueba y corregidas: el día y el título del portlet esdeveniments, la interlínea de los títulos de `news_listing` y de los listados, y el peso y el margen del índice de carpeta.
- Comprobaciones en el DOM y con teclado: 29/29 en Prueba 02 y 44/44 en Prueba 01. Entre ellas, filtrar por etiqueta sigue funcionando, la cerca de Plone devuelve resultados y la pausa de los carruseles cambia de nombre.
- Sin errores JS, HTTP ni en el log. Las 51 plantillas modificadas compilan con Chameleon.

**Pendiente o limitación:**
- La cerca de Plone sigue filtrando en cada cambio de los checkboxes y radios de «Filtra els resultats». Es el patrón `pat-search` de Plone (`plone.staticresources`) y no se puede cambiar desde Genweb.
- No se han podido ver en el navegador los tiles (destacats, vídeo, formulario), el calendario del portlet `_calendar` ni la home con hero sin título, porque este sitio no los tiene.
- La altura del cintillo no se tiene en cuenta en `scroll-padding-top`: haría falta medirla por JS (`--gw-sticky-header-height`).

### 7.13 MODERATE y MINOR sin impacto visual (2026-12-01)

Solo marcado, sin cambios de aspecto ni de comportamiento con ratón:

- `header.pt`: `id="gwMobileNavbarLabel"` en el «Menú» del offcanvas (el `aria-labelledby` ya no está roto) y fuera el `role="navigation"` del div que envuelve el `<nav>` móvil.
- `searchBox.pt`: `id` del checkbox oculto con sufijo `${search_id}` (escritorio y móvil ya no lo repiten).
- `cintillo.pt`: fuera `role="alert"`.
- `grid_events.pt`: svg con `aria-hidden="true" focusable="false"`.
- `portlets/banners`: sin `id="baners"` fijo; el `h2` lleva `id="baners-titol-<token>"` y el `aria-labelledby` solo se pone si hay título. `_banners.scss` pasa de `#baners` a `.portlet-baners` (mismo margen entre portlets seguidos).
- `dexterity_edit.pt`: fuera `lang="en"` / `xml:lang="en"`.
- `image.pt`: etiquetas Type/Dimension/File size de `d-none` a `visually-hidden`.
- `keywords.pt`: `<header class="d-none">` → `<h2 class="visually-hidden">`.
- `footer_contact.pt` (upc): fuera `role="contentinfo"`.
- `aria-hidden="true"` en iconos: `banner.pt`, `news_events_listing.pt` (el `span.fa-stack` entero, que incluía el número del día), `existing_content`, `new_existing_content`, `column.pt`, `manage_portlets_fallback_*`, `manage-contextual`, `managehomeportlets`, `managesubhome`, `portlet_events_view`.
- `aria-label="Close"` con `i18n:attributes="aria-label label_close"` en `send_event.pt` y packet `configure.pt` (upc).
- `netejar_metadades.pt`: iframe de descarga con `aria-hidden="true" tabindex="-1"`.
- `portlet_events_view.pt`: fuera `rel="tooltip"`/`data-placement` de los `<abbr>` (ningún JS los usaba).
- `password_reset.pt`: `autocomplete="username"`.
- `listing_tabular.pt`: `div.table-responsive` con `tabindex="0" role="region" aria-labelledby` a un span oculto (msgid nuevo `label_listing_tabular`, «Llistat de continguts»).

**Verificación (instancia local, stash/pop):**
- 25 plantillas compilan; `msgfmt -c` correcto en ca/es/en.
- Capturas a 1440 y 393 px de 20 páginas (anónimo y admin, Prueba 01/02, login, imagen, tabla, cerca, carrusel, gestión de portlets, edición de traducciones, netejar metadades, configuración de paquete, recuperar contraseña): todas idénticas salvo la portada (el carrusel múltiple varía igual entre dos capturas del mismo código) y `mail_password` (el reCAPTCHA sale tras 3 visitas por IP y el contador se reinicia con la instancia).
- HTML: solo cambian las líneas esperadas.
- DOM: ids repetidos de 10 a 2 (quedan `element-actual`/`value-actual` del packet) y `aria-labelledby` rotos de 39 a 5 (quedan `title`, bug de `icons.tag` de Plone, §4, y `blip`, externo). Dos portlets de banners en Prueba 02 mantienen el margen entre ellos. La tabla recibe el foco con Tab y muestra el contorno.
- `grid_events_view` sobre una carpeta da 500 ya antes del cambio (fallo previo, sin relación).

### 7.14 genweb6.serveistic y genweb6.tfemarket: CRITICAL, SERIOUS y fáciles (2026-12-01)

**serveistic**
- `_homepage.scss`:
  - el h1 del cercador pasa de `display:none` a oculto accesible (técnica `visually-hidden`);
  - el recuento de los filtros pasa de `--bs-gray-500` a `#5c636a` (de 2,07:1 a 6,09:1);
  - `.faceted-results-heading` mantiene el aspecto del antiguo `<p><strong>`.
- `_hero.scss`: `:focus-within` junto a `:hover` en `#portal-serveinav > li.has_subtree`. Con teclado, el submenú se abre al llegar al enlace padre y el tabulador entra en él; al salir, se cierra.
- Titulares:
  - populares y resultados, `p.h5` → `h3.h5`;
  - «Resultats», `<p><strong>` → `h2.faceted-results-heading`;
  - indicadores, `role="heading"` + `aria-level` (2/3 en la vista y 3/4 en el portlet, con `in_portlet`), para no cambiar el aspecto.
- Imágenes decorativas (`alt=""` + `aria-hidden`; se mantiene el `title`): populares, `preview-item.pt`, `views.py` (`image_scale.tag(..., alt="", aria-hidden)`) y el hero.
- Filtros:
  - `role="group"` + `aria-labelledby` al legend en el widget de checkboxes;
  - legends de texto y autocomplete `d-none` → `visually-hidden`;
  - fuera `id="cercadorServeistic"`;
  - chevron con `aria-hidden`.
- `indicador.pt`:
  - ids `${indicador}-${categoria}-header`;
  - `<p>` → `<span>` en el botón;
  - `role="region"`;
  - icono con `aria-hidden`;
  - `datetime` ISO (`date_modified_iso` en `data_access/indicadors.py`);
  - dominio `genweb6.serveistic` y msgids nuevos (`updated_on`, `update_frequency`, `updated_now`, avisos de vacío) en ca/es/en.
- `notificacio.pt`: `datetime` ISO (`data_iso` en `data_access/notificacio.py`) y dominio del paquete.
- Portlets:
  - `h2` sin `i18n:domain="genweb"`;
  - `bannersportlet` sin `id="baners"` ni `aria-labelledby` roto;
  - `icon-cog` con `aria-hidden`.

**tfemarket**
- `market.pt`:
  - los 11 `label for` apuntan al `id` real;
  - idiomas y palabras clave con `role="group"` + `aria-labelledby` e ids con índice (`searchLanguage-N`, `searchKey-N`);
  - editar con texto oculto (msgid `edit`);
  - información de la solicitud, `<a>` sin `href` → `<button>` con nombre (msgid `application_info`);
  - toggle del buscador, `<a role=button>` → `<button>`;
  - iconos con `aria-hidden`;
  - «Close» traducido;
  - `sr-only` → `visually-hidden`;
  - `disabled` real en el estado sin transiciones;
  - `lang` en los botones de idioma;
  - `th` de acciones con texto oculto;
  - fuera el atributo suelto `condition=` (sin cambiar qué se pinta).
- `_market.scss`:
  - error de los widgets `#FF0000` → `#b02a37` (de 4,0:1 a 6,5:1);
  - texto de las píldoras sin marcar y de los botones outline con `bg-light` → `#5c636a` (de 4,45:1 a 5,7:1).
- Widgets de profesor y codirector:
  - «añadir», `<a onclick>` sin `href` → `<button>` con nombre («Afegeix <nom>»), así que ya se puede elegir con teclado;
  - label oculto en el buscador;
  - `aria-labelledby` del modal al `h2`;
  - `aria-describedby` al error;
  - `autocomplete="off"`;
  - `thead` con `tr`;
  - sin `scope` en `td`.
- Utilidades (admin):
  - `for`/`id` en todos los labels;
  - confirmaciones como `<label for>` (con `d-inline` para que se vean igual);
  - ayudas con `aria-describedby`;
  - h1 en `import_titulacions`, `import_ofertes` y `reset_offers_counter` (cambio visible);
  - `scope` en la tabla de estadísticas;
  - celdas clicables enfocables (`role="link"`, Intro/Espacio) por JS;
  - iconos de `tfemarket_utils` con `aria-hidden`.
- `.po` ca: corregido un `\'` en la línea 822 que ya hacía fallar `msgfmt -c`.

**Verificación (instancia local, stash/pop):**
- 28 plantillas compilan, `msgfmt -c` correcto, `node --check` correcto en los JS.
- Comprobaciones funcionales: 8/35 en la base y 33/35 con los cambios. Los dos KO restantes no vienen de los cambios:
  - el modal de información, que la prueba automática no abre con Intro porque el botón está dentro de un acordeón cerrado (abierto, funciona y el foco vuelve con Escape);
  - el fallo previo de `.dialog()` en estadísticas.
- Capturas a 1440 y 393 px de 23 páginas: serveistic, idénticas; tfemarket, idénticas salvo lo esperado (gris de las píldoras y h1 nuevos de las tres utilidades).

### 7.15 Botón de pausa del carrusel múltiple (2026-12-01)

`_carousel.scss` (`.template-multiple-carousel .carousel-control-pause`):
- caja de 32×32 px con fondo blanco, borde y icono azul UPC; en hover, fondo azul con icono blanco;
- en el margen izquierdo del `.carousel-inner` (las flechas van centradas en vertical), así que no tapa ninguna imagen.
- **Probado con teclado:** Intro y Espacio alternan pausa y reproducción, con su icono y su nombre, y el foco se ve.

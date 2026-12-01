# Genweb 6: resumen de las mejoras de accesibilidad

Noviembre y diciembre de 2026.

Este documento explica, sin entrar en detalles técnicos, qué ha cambiado en Genweb para que las webs sean más fáciles de usar por todo el mundo. Las mejoras ayudan sobre todo a tres grupos de personas:

- **Quien usa un lector de pantalla:** un programa que lee la web en voz alta. Lo usan, por ejemplo, las personas ciegas.
- **Quien navega solo con el teclado,** sin ratón, pasando de un elemento a otro con el tabulador.
- **Quien ve con dificultad** y necesita buen contraste o ampliar la pantalla.

Casi todos los cambios son invisibles para quien usa la web con ratón. Allí donde algo se ve diferente, se indica.

---

## 1. En todas las páginas

**Cabecera y menú**
- El botón del menú en el móvil (las tres rayas) se anunciaba como «Tanca» cuando en realidad abre el menú. Ahora dice «Obre el menú».
- El menú principal, el menú del móvil y el menú del pie tienen un nombre propio, así que el lector de pantalla los distingue.
- El selector de idioma (el icono del globo) funciona bien con el teclado: se abre con Intro o Espacio y se cierra con Escape. *Se ve igual que antes.*
- Las líneas separadoras del menú del móvil ya no se leen como si fueran elementos de la lista.

**Buscador**
- El enlace «Cerca avançada…» ya no queda escondido cuando se llega a él con el teclado: aparece al recibir el foco.
- El botón de la lupa se anuncia correctamente como «Cerca».

**Cintillo de avisos** (la franja informativa de arriba)
- Antes, si el texto era largo, se cortaba con puntos suspensivos y solo se podía leer entero pasando el ratón por encima. Ahora **se ve siempre entero** (puede ocupar más de una línea). *Cambio visible.*

**Pie de página**
- Los enlaces del pie se agrupan en una zona de navegación con nombre.
- El logo «Desenvolupat amb genweb UPC» y los enlaces del pie que se abren en otra pestaña lo avisan.

**Enlaces que se abren en una ventana nueva**
- Todos los enlaces de Genweb que se abren en otra pestaña lo dicen al lector de pantalla («Obrir link a una finestra nova»). Hay más de 30 repartidos por menús, portlets, tiles y vistas. *Visualmente no cambia nada.*

**Botones «Compartir»** (redes sociales en los contenidos)
- Cada icono se anuncia con su nombre: «Comparteix a Facebook», «Comparteix a LinkedIn»…
- El botón «Copiar enllaç» ahora es un botón de verdad. Antes se anunciaba como «Copiat!» incluso antes de copiar. Después de copiar, el lector de pantalla dice «Copiat!» y el cursor no se pierde.

**Foco visible y contraste**
- Cuando se navega con el teclado, el elemento seleccionado tiene siempre un **contorno bien visible**: botones, enlaces, campos de formulario, el menú del móvil, la lupa… *Cambio visible solo al usar el teclado.*
- Los **bordes de los campos de formulario** (buscador, formularios de edición…) son más oscuros para que se distingan mejor. *Cambio visible.*
- Al saltar a una zona de la página, el elemento ya no queda tapado por la cabecera fija.

**Cabecera de imagen (hero)**
- El botón de la flecha para bajar al contenido tiene nombre («Anar al contingut principal») y, después de pulsarlo, el teclado continúa desde el contenido.
- El título del hero solo cuenta como título principal en la página de inicio. Así no hay dos títulos principales en las demás páginas.
- Si la imagen del hero es un enlace sin texto configurado, ya no se pinta un enlace vacío.
- En la página de inicio, si el hero no tiene título, hay un título principal oculto con el nombre del web, para que la página no se quede sin.

**Página de acceso (login)**
- Si el acceso con identificación única (CAS) está desactivado, ya no aparece el formulario dos veces ni el botón de CAS.
- El título «Heu oblidat la contrasenya?» tiene el nivel correcto.

---

## 2. Por tipo de contenido

**Noticia y Página (imagen principal)**
- El enlace para ver la imagen grande se anuncia como «Amplia la imatge (s'obre en una finestra nova)», en lugar de repetir el título de la noticia.
- El pie de la imagen queda bien asociado a la imagen.

**Enlace**
- Cuando el enlace se abre en una ventana nueva, se avisa.

**Imagen**
- La vista de la imagen ya no tiene dos enlaces que hacen lo mismo (la imagen y el botón «Pantalla completa»). Queda solo el botón.

**Carrusel** (tipo de contenido)
- Las flechas de anterior y siguiente del carrusel de cuatro imágenes se pueden usar con el teclado. Antes no se podía llegar a ellas.
- El botón para parar el pase automático es el primero y cambia de nombre: «Aturar» o «Iniciar» la reproducción automática.
- El carrusel se para mientras se navega por dentro con el teclado, y no arranca solo si el usuario ha pedido menos animaciones en su dispositivo.
- Los títulos de cada diapositiva se leen como títulos (antes estaban ocultos al lector de pantalla).
- Con menos de cuatro elementos, ya no se repite la misma tarjeta dentro de una diapositiva. *Cambio visible.*

**Colección** (vistas «Llistat» y «Resum»)
- Cada elemento tiene un título de verdad. Así quien usa un lector de pantalla puede saltar de uno a otro.
- «Llegir més» dice de qué elemento se trata («Llegir més sobre …»).
- La imagen de cada elemento ya no es un segundo enlace repetido.

**Carpeta** (vistas)
- *Llistat de notícies:* cada noticia tiene título y la imagen no repite el enlace.
- *Índex de la carpeta:* el primer nivel tiene el nivel de título correcto.
- *Cerca filtrada:* el buscador tiene nombre, cada etiqueta se puede marcar con su texto y los resultados tienen títulos ordenados.
- *Agenda (llistat d'esdeveniments):* el número del día ya no se lee como un título.

**Formulario** dentro de un tile («formulari existent»)
- Ya no aparece un segundo título principal en la página.

---

## 3. Portlets

- **Notícies** (vistas carrusel y carrusel múltiple):
  - Flechas usables con el teclado y botón de pausa.
  - Las imágenes siempre tienen descripción y los titulares se leen como títulos.
  - Las fechas son legibles para las máquinas.
  - Con menos de cuatro noticias, no se repiten tarjetas.
- **Col·lecció multivista** y **Col·lecció:** el enlace «Més» dice de qué es. En el de colección, la imagen ya no es un enlace vacío o repetido.
- **Esdeveniments:** el día ya no se lee como un título y el nombre del acto sí.
- **Agenda en quadrícula:** las fechas son legibles para las máquinas.
- **Calendari de notícies i esdeveniments:** las flechas «<» y «>» se anuncian como «Dia anterior», «Setmana següent», «Mes anterior», etc.
- **RSS:**
  - Si el feed de otra web tarda en responder, el portlet **ya no se queda en blanco**: sigue mostrando las últimas noticias que tenía.
  - Los enlaces avisan de que se abren en otra pestaña.
  - «Mostra més» dice de qué portlet es.
- **Estàtic:** la cabecera se lee como un título.
- **Navegació** y **Notícies UPC:** aviso de ventana nueva. En Notícies UPC, el icono de enlace externo ya no es un enlace vacío.

---

## 4. Tiles (bloques de las páginas de portada)

- **Destacats (uno, dos, tres y cuatro):** los títulos tienen el nivel correcto y la imagen ya no es un enlace repetido o escondido.
- **Notícies:** las imágenes tienen siempre descripción (antes podían salir sin).
- **Vídeo:**
  - Ya no se pierde el contorno del foco.
  - El vídeo tiene controles para pararlo y no se reproduce solo si el usuario ha pedido menos animaciones.
  - El título sobre «Fons obscur» se lee bien (antes era blanco sobre casi blanco). *Cambio visible.*
- **Slider de logos:** se para al pasar el ratón por encima o al llegar con el teclado, y no se mueve si el usuario ha pedido menos animaciones.

---

## 5. Páginas de Plone

- **Cercador:**
  - El filtro de etiquetas tiene nombre y un botón «Aplica». Antes buscaba de nuevo cada vez que se marcaba una opción, y quien usa el teclado perdía el sitio. *Cambio visible: ahora hay que pulsar «Aplica».*
  - Las imágenes de los resultados ya no son enlaces repetidos.
- **Edición de traducciones:** la tabla y los títulos son accesibles.
- **Edición de contenido:** el selector de idioma de la traducción tiene nombre.

---

## 6. Administración

- **Gestión de los portlets de la portada:** cada campo de anchura de columna tiene nombre («Amplada de la columna 1 de la fila 2»).
- **Netejar metadades:** el texto rojo tiene suficiente contraste.
- **Calendario (portlet):** los días de fuera del mes se leen mejor (más contraste). *Cambio visible.*
- **Formularios internos** (crear un Genweb, paquetes, utilidades): todos los campos tienen nombre y no hay identificadores repetidos.

---

## 7. Pequeñas correcciones adicionales (diciembre de 2026)

Ninguna de estas correcciones cambia lo que se ve en pantalla. Solo mejoran lo que oye quien usa un lector de pantalla o corrigen errores del código de la página.

**En todas las páginas**
- El menú del móvil se anuncia con su nombre («Menú»). Antes apuntaba a un nombre que no existía.
- El lector de pantalla ya no encuentra dos zonas de navegación una dentro de otra en el menú del móvil, ni dos pies de página (el pie de contacto contaba como un segundo pie).
- El buscador del escritorio y el del móvil ya no comparten un mismo identificador interno.
- El cintillo de avisos ya no interrumpe al lector de pantalla en cada página como si fuera una alerta urgente. Se lee en su sitio, como el resto del contenido.
- Iconos decorativos que el lector leía como texto suelto ahora se ignoran. Están en los banners, el calendario de noticias y eventos (antes leía el número del día), los avisos de error de «contingut existent», la gestión de portlets y la agenda.

**Portlet de banners**
- Si hay más de un portlet de banners en la misma página, ya no comparten identificador. Cada uno se anuncia con su título; antes apuntaban a un título que no existía.

**Contenidos**
- *Imagen:* las etiquetas «Tipus», «Dimensions» y «Mida» siguen sin verse, pero ahora el lector de pantalla las lee.
- *Etiquetas de una noticia o página:* el título oculto «Etiquetes» es ahora un título de verdad, así que se puede saltar a él.
- *Listado en tabla de una carpeta:* cuando la tabla es más ancha que la pantalla, se puede desplazar con el teclado. Tiene nombre («Llistat de continguts»). *Al llegar con el tabulador se ve el contorno de foco.*

**Formularios y administración**
- *Edición de traducciones:* la pantalla ya no se marca como si estuviera en inglés, así que el lector la pronuncia en el idioma correcto.
- *Recuperar la contraseña:* el navegador puede autocompletar el usuario.
- Los botones de cerrar («Tanca») de los avisos de envío de eventos y de la configuración de paquetes se leen en el idioma del web, no en inglés.
- *Netejar metadades:* el marco oculto que sirve para la descarga ya no se anuncia ni recibe el foco.
- *Agenda (vista del portlet):* se ha quitado un atributo no válido de las abreviaturas de los meses.

---

## 8. Serveis TIC y Mercat de TFE (diciembre de 2026)

**Serveis TIC** (cercador de servicios y páginas de cada servicio)
- La página del cercador vuelve a tener un título principal para el lector de pantalla. Visualmente sigue oculto.
- El número de resultados de cada filtro se lee mejor, porque el gris es más oscuro. *Cambio visible.*
- Los nombres de los servicios (populares y resultados) y «Resultats» se leen como títulos, así que se puede saltar de uno a otro.
- Las imágenes de las tarjetas ya no repiten el nombre del servicio.
- Los submenús del menú de cada servicio se pueden abrir con el teclado. Antes solo se abrían con el ratón.
- Indicadores y notificaciones:
  - los títulos tienen el nivel correcto;
  - las fechas son legibles para las máquinas;
  - «Actualitzat el», «Freqüència d'actualització» y los avisos de lista vacía salen en el idioma de la página (antes, en inglés o siempre en catalán).

**Mercat de TFE**
- Buscador de ofertas:
  - todos los campos tienen nombre (antes ninguno estaba bien asociado a su etiqueta);
  - los grupos «Idioma» y «Paraules clau» también tienen nombre;
  - las palabras clave sin marcar tienen más contraste. *Cambio visible, muy ligero.*
- Los botones de editar y de información de una solicitud tienen nombre, y el de información ahora se puede usar con el teclado.
- El botón «Mostra/Amaga cercador» funciona también con la barra espaciadora.
- Al crear o editar una oferta, el botón para añadir el profesor o el codirector desde el buscador se puede usar con el teclado. Antes solo funcionaba con el ratón, y el campo no se podía rellenar de otra manera.
- El mensaje de error del buscador de profesores es de un rojo más oscuro, que se lee bien. *Cambio visible.*
- Utilidades de administración:
  - todos los campos tienen nombre;
  - las tres páginas que no tenían título ahora lo tienen. *Cambio visible.*
  - las cifras de las estadísticas se pueden activar con el teclado.

---

Todos los cambios se han probado en un web de prueba, comparando página a página la versión anterior con la nueva para confirmar que no se ha roto nada.

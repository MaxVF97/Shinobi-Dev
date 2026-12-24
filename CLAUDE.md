# Shinobi Dev — sitio de Max Vargas (shinobi-dev.com)

## Qué es
Portafolio de la marca Shinobi Dev. Sitio estático: un solo `index.html` con CSS y JS en línea, más imágenes `.webp`.
Se publica con Cloudflare Pages desde la rama `main` (cada push a `main` publica en shinobi-dev.com; otras ramas generan una vista previa).

## Reglas
- No hay build: Cloudflare sirve los archivos tal cual. Las rutas de imágenes son relativas a la raíz.
- Imágenes en `img/`: `marca/`, `ninja/`, `misiones/<proyecto>/`, `stickers/`, `iconos/`, `decoracion/`, `temporadas/dia-de-muertos/` y `temporadas/navidad/`. Lo que no se usa está en `_sin-uso/`.
- Si mueves archivos a carpetas, actualiza TODAS sus rutas en `index.html` (incluidas las que arma el JavaScript, p. ej. `'dm-calaca'+n+'.webp'`, `'dm-picado'+n+'.webp'`, `dm-vela`/`dm-llama`, y la lista de stickers `stk1..7`; en Navidad el helper `A('nav-...')` arma `nav-gar'+g+'-off/-luz`, `nav-copo'+n`, `nav-reno`, `nav-regalo`, `nav-vela`/`nav-llama` y la lista `fotosNv` con `nav-stk1..6`).
- No borres un archivo sin confirmar con búsqueda que `index.html`, `_headers` y `sw.js` no lo usan.
- Conserva `_headers`, `sw.js` (service worker de limpieza), `firma-shinobi.js` (copia canónica de la firma) y `qr.webp`.
- Las imágenes de `img/` se guardan 7 días en el navegador del visitante (`_headers`). **Si reemplazas una imagen con el mismo nombre, súbele la versión en su ruta** (`foto.webp?v=2`); lo mismo con `i18n-en.js?v=N` cuando cambien las traducciones.
- Tipografías propias en `fonts/` (no se usa Google Fonts). `img/marca/compartir.jpg` (1200×630) es la vista previa al compartir el enlace.
- `404.html`, `robots.txt`, `sitemap.xml` y `_redirects` (oculta `CLAUDE.md` y `_sin-uso/` del público) son parte del sitio; consérvalos.
- Animaciones: usa solo `transform` y `opacity` (animar `filter` o `box-shadow` traba los celulares).
- Trabaja en una rama nueva y abre un pull request; no hagas push directo a `main` sin que Max lo revise.
- Textos en español de México. Colores: negro #07080B, azul #2F8CFF, azul oscuro #1858BE, plata #C3CAD0. Tipografías: Chakra Petch (títulos) y Manrope (textos).

## Idiomas (ES / EN)
- El botón shuriken de la barra (`#langSw`) cambia entre español e inglés; la elección se guarda en `localStorage` (`lang`). Si el navegador del visitante está en inglés, el sitio abre en inglés.
- La traducción vive en `i18n-en.js` (`window.EN`, texto en español → inglés) y solo se descarga al elegir English. Conserva ese archivo.
- La clave es el texto en español tal como aparece (para bloques con <b>, <a> o <span>, su HTML con espacios colapsados). **Si cambias o agregas un texto en español en `index.html`, agrega o actualiza su clave en `i18n-en.js`**; si no, ese texto se queda en español al cambiar a inglés.
- Los textos que arma el JavaScript (portada que se escribe sola, terminal, versos, mensajes de WhatsApp, velas) pasan por `t('…')`; sus claves también van en `i18n-en.js`.
- Rendimiento: las capturas de cada misión usan `data-src` y se cargan de una en una (al abrir su pergamino, en el carrusel o en el visor); las imágenes debajo de la portada llevan `loading="lazy"`; las animaciones (luces, velas, renos, guirnaldas) se pausan fuera de pantalla con la clase `.fuera`.

## Temporadas
- **Edición Navidad (activa):** la clase `dm` en `<body>` la enciende; sin la clase el sitio se ve normal. Un script justo después de `<body class="dm">` la quita fuera del 1 de diciembre al 6 de enero, así que se activa sola cada temporada. El switch "Navidad" (junto a Cotiza) la prende y apaga.
  - Elementos con `.dm-only` (luna, trineo, copos, renos, escena con velas, guirnaldas `.picado`/`.picado-sec`, regalos colgados, bloque "Regalos de los negocios", nieve `#petalos`, verso `.verso`). Avatares con `data-dm-swap` cambian a `nav-ninja.webp`; los stickers usan `nav-stk1..6`.
  - CSS en el bloque de estilos "Navidad" y JS al final de `index.html` (16 versos en `VERSOS`). Imágenes en `img/temporadas/navidad/`; las que no se usan, en `_sin-uso/navidad/`.
  - Para retirarla: quitar la clase `dm`, el script de fechas, el switch, los `.dm-only` y sus bloques de CSS/JS.
- Día de Muertos (2026) se retiró; sus imágenes siguen en `img/temporadas/dia-de-muertos/` y el código está en el historial de git (commit 85c15fd).

## Portal de enlaces y Clientes distinguidos
- `enlaces/index.html`: portal al que lleva el QR de la tarjeta de presentación. No cambies su dirección.
- `enlaces/clientes/index.html` (shinobi-dev.com/enlaces/clientes/): «Clientes distinguidos», al que se entra desde el botón del portal, una ficha por negocio con mensualidad activa (SD Shop, Arreola 1 y Conceptos Gráficos). Solo en español, con imágenes en `img/clientes/` (`<id>-1`, `<id>-2` y `logo-<id>`).
- Para agregar un negocio, copia un `<article class="neg">` y cambia `id`, `--c` (color), textos y enlaces. Cada ficha es un pergamino en tres piezas de `img/clientes/`: `vara-<id>-arriba`, `pergamino-papel` (común a todas, se alarga con el contenido) y `vara-<id>-abajo`; los anillos de las varas llevan el color del negocio. El sello 忍 es SVG. Si cancela, quita su ficha. Al cambiar la lista, actualiza también la meta descripción.
- No menciones en la página que pagan mensualidad: se presentan como negocios recomendados. Sin precios.

## Misiones (orden y estado)
1 Pollos Colorado (En uso) · 2 Cremería Don Beto (En uso) · 3 SD Shop POS (En uso) · 4 Arreola 1 (En uso) ·
5 Conceptos Gráficos (En uso) · 6 MarkaForense (En desarrollo) · 7 Christoff TV Laundry (En desarrollo) · 8 Tacos Carmelita (Demo).
Los ids de los `<article>` (mis01, mis02…) no siguen el número de misión. Las etiquetas de estado laten todas al mismo tiempo (sin retrasos por misión).
El orden y estado también aparecen en la terminal oculta (`MIS` y `ls misiones` en el JS de index.html).
SD Shop POS: en uso e instalado en la tienda (laptop, lector de código de barras, impresora térmica). Capturas con datos de demostración y fotos de la instalación en `img/misiones/sd-shop/`.
Arreola 1: en uso en pollosycarnesarreola1.com (botón «Ver en vivo»): menú web, panel de agotados, impresión automática de tickets y publicidad impresa. Capturas reales del sitio y del panel, y piezas impresas, en `img/misiones/arreola-1/`.
Conceptos Gráficos (id `mis06`): en uso en imprentaconceptosgraficos.com (botón «Ver en vivo»): catálogo en 8 categorías, cotizador por WhatsApp, llamada y correo, simulador con nombre o logo, videos y opiniones. Capturas reales del sitio en `img/misiones/conceptos-graficos/` (sin la sección de promoción, que muestra precios).
Christoff TV Laundry (id `mis08`): lavandería en Colima; punto de venta local-first en desarrollo. Capturas del prototipo (datos ficticios) en `img/misiones/christoff-tv/`.
"Quién soy" tiene pestañas Software / Hardware / Giros atendidos; los giros se agrupan en Restaurantes y comida, Negocios y comercios y Servicios profesionales, y cada uno enlaza a su misión (actualízalos al agregar una). Servicios incluye "Computadoras y equipo" (ícono `img/iconos/ic-hardware.webp`).
Botón con shuriken «Ver redes» (`.shu`) en cada misión con negocio abierto al público: al tocarlo gira y lanza los logos, siempre en el orden WhatsApp, Facebook, Instagram, TikTok, Mapa (íconos `#r-wa`, `#r-fb`, `#r-ig`, `#r-tt`, `#r-map`). Solo perfiles comprobados.
No publicar enlaces en vivo de apps privadas, precios, métricas ni datos reales de clientes. Excepción autorizada por Max (22 dic 2026): la dirección y el mapa de Pollos Colorado, Arreola 1, SD Shop, Conceptos Gráficos y Christoff TV Laundry (quieren publicidad), y sus redes y WhatsApp públicos. En los enlaces de mapa va el nombre del negocio con su dirección: solo con la dirección, Google puede abrir otro lugar.

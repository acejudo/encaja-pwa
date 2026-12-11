# Encaja: contexto del proyecto

Juego de bloques que caen: encajar piezas y completar líneas. Proyecto personal **sin anuncios, sin dependencias y sin paso de compilación**. Se publica en GitHub Pages y se instala como PWA.

## Principios (no romperlos)

- **Simple**: HTML + CSS + JS plano en un único `index.html`. Sin frameworks, sin npm, sin bundler.
- **Táctil primero**: móvil, vertical, una sola pantalla sin scroll, áreas táctiles de 44 px.
- **Funciona solo**: `index.html` funciona aunque se abra sin el resto de archivos. El resto sirve para la PWA y la fuente.
- **Sin anuncios, analítica ni peticiones a terceros.**
- Textos de la interfaz en **español**.
- **Controles decididos por el usuario**: toque en el tercio izquierdo de la zona del tablero = mover a la izquierda, tercio derecho = derecha, centro = girar (horario). Un toque = un paso; **mantener pulsado no repite**. **Deslizar hacia abajo = caída instantánea** (se fija ya; 2 puntos por fila). El toque se aplica al levantar el dedo si se movió menos de `TAP` px; la caída, al bajar `SWIPE` px. `main` lleva `touch-action:none` para que el navegador no use el deslizamiento (recargar). No añadir caída lenta ni repetición sin preguntar.
- **Silueta de ayuda** (dónde caerá la pieza) solo en las **5 primeras piezas** de cada partida (`GHOST`).
- Extras: siguiente pieza, velocidad creciente (nivel cada 10 líneas), récord guardado. Sin deshacer (no tiene sentido en tiempo real).
- No se llama ni se parece al juego original de marca registrada: nombre, colores e icono propios.

## Archivos

| Archivo | Qué es |
|---|---|
| `index.html` | Todo el juego: CSP, estilos, marcado y lógica. Al final del script registra el service worker. |
| `sw.js` | Service worker: caché para jugar sin conexión. Constante `CACHE` con la versión. |
| `manifest.webmanifest` | Manifiesto PWA. |
| `icon.svg`, `icon-192.png`, `icon-512.png` | Iconos. Los PNG se generan desde el SVG. |
| `baloo2-latin.woff2`, `OFL-Baloo2.txt` | Fuente alojada y su licencia. |
| `herramientas/actualizar-csp.mjs` | Recalcula la CSP de `index.html`. |
| `herramientas/preparar-publicacion.mjs` | Antes de publicar: LF, CSP, `FILES` y subida de `CACHE` si hace falta. |
| `.gitattributes`, `.gitignore` | LF obligatorio (hashes de la CSP) y archivos locales ignorados. |

**Antes de publicar: `node herramientas/preparar-publicacion.mjs`** (sube `CACHE` en `sw.js` solo si hace falta; no editarla a mano). Si se añade un archivo, inclúyelo en `FILES`. La instalación usa `cache: 'reload'`; no quitarlo. Al activarse borra solo las cachés con su prefijo `encaja-`: el almacén de cachés lo comparten todos los juegos de `usuario.github.io`.

## Seguridad: Content-Security-Policy por hash

- **Después de cualquier cambio en el `<script>` o el `<style>`: `node herramientas/actualizar-csp.mjs`** (y `--comprobar` antes de un commit). Si no, el juego sale en blanco.
- Solo un `<script>` y un `<style>` en línea. Nada de `onclick=`, `style="…"` ni HTML como texto: `createElement`, `textContent` y `el.style` / `style.setProperty`.
- Saltos de línea LF siempre.
- Lo que se carga de `localStorage` se valida en `check()` y se reconstruye (lo comparten todas las páginas de `usuario.github.io`).
- Todo lo que cambie `S` empieza con `if(busy)return;`.
- Live Server: su recarga automática queda bloqueada por la CSP; recargar a mano.

## Estructura de `index.html`

- **constantes**: tablero 10×20, piezas `SH` (I O T J L S Z como texto), `COLORS`, `KICKS` (desplazamientos al girar junto a pared/suelo), `POINTS` (100/300/500/800 × nivel).
- **reglas**: funciones puras `ROT`, `spawnPiece`, `fits`, `merge`, `fullRows`, `removeRows`, `dropY`, `speed` (800 ms × 0,82^(nivel−1), mín. 60) y `takeBag` (bolsa de 7 con `Math.random`).
- **estado y guardado**: `S = {g, cur, next, bag, score, lines, pieces, best, over, opts}`; `check()` valida todo y comprueba que la pieza actual cabe. Se guarda al fijar cada pieza, al pausar y en `pagehide`.
- **dibujo**: canvas con bloques "caramelo"; `layout()` calcula el tamaño de casilla (ResizeObserver); `hud()` textos y siguiente pieza.
- **partida**: bucle `requestAnimationFrame`; la pieza se fija en el tic en que ya no puede bajar. `lock()` es async (destello de líneas 280 ms con `busy`) y engancha la mascota.
- **pausa**: siempre arranca en pausa (intro con los controles o "En pausa"); pausa al ocultar la app y al abrir Ajustes.
- **controles**: punteros en `main` (`pointerdown` guarda el inicio, `pointermove` detecta el deslizamiento, `pointerup` aplica el toque por tercios) con destello de la zona; teclado en ordenador (flecha abajo = caída).
- **mascota / sonido**: como en la plantilla. Gato: línea (happy), doble/triple, cuatro (party), nivel nuevo, récord superado, pila alta (worried), fin de la silueta, ánimo cada 5–8 piezas. Sonidos: mover, girar, choque, caída, fijar (más agudo cuanto más alta la pila), líneas (una nota por línea), nivel, fin.

## Probar

- Local: Live Server o abrir `index.html`. El service worker solo se registra en https.
- Tamaño móvil (~390×800) y pantallas bajas (el tablero se encoge: la casilla es min(ancho/10, alto/20)).
- Para probar partidas preparadas en headless: escribir el estado en `localStorage` **después** del `save()` de `pagehide` (o anular `setItem` en la página vieja) antes de recargar.

## Despliegue

Repositorio `encaja-pwa` en GitHub, Pages desde `main` en la raíz: `https://acejudo.github.io/encaja-pwa/`.

## Decisiones tomadas

- Zonas táctiles: tercios del área del tablero (no de la pantalla entera: la cabecera queda para botones y gato).
- Tablero bien visible: borde claro con halo y fondo más claro que la página. **Fondo elegible en Ajustes** (`BGS`, `opts.bg`): Liso (por defecto, elegido por el usuario), Franjas, Puntos, Huecos, Cuadrícula y Marcas; miniaturas de 3×3 con `bgChips()`. Con el fondo casi igual a la página el usuario no veía la última columna y la dejaba vacía.
- Fijado sin "lock delay": la pieza se fija en el siguiente tic tras apoyarse.
- Giro con desplazamientos simples (`KICKS`), no el sistema oficial.

## Ideas pendientes

- Ajustar el ancho de la zona central si en el móvil se gira sin querer.
- Opcional: caída lenta al mantener o repetición al mantener (el usuario eligió solo la caída instantánea al deslizar).

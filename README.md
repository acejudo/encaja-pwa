# Encaja

Encaja las piezas que caen y completa líneas. Sin anuncios. Se instala como app (PWA) y funciona sin conexión.

Juega en: https://acejudo.github.io/encaja-pwa/

## Cómo se juega

Las piezas caen solas. Toca a la **izquierda** o a la **derecha** del tablero para moverlas una columna y en el **centro** para girarlas. Desliza el dedo **hacia abajo** para dejarlas caer del todo. Completa filas enteras para que desaparezcan; cada 10 líneas sube el nivel y caen más rápido. Si la pila llega arriba, se acaba la partida.

En el ordenador: flechas izquierda/derecha para mover, flecha arriba o espacio para girar, flecha abajo para dejar caer y P para pausar.

## Instalar en el móvil

- **iPhone / iPad**: abre la página en Safari → Compartir → Añadir a pantalla de inicio.
- **Android**: abre la página en Chrome → ⋮ → Instalar app.

## Detalles

- La partida y el récord se guardan en el navegador. No hay anuncios, analítica ni peticiones a terceros.
- Fuente: [Baloo 2](https://github.com/EkType/Baloo2), bajo licencia SIL Open Font License 1.1 (ver `OFL-Baloo2.txt`).

## Actualizar

Antes de cada publicación ejecuta `node herramientas/preparar-publicacion.mjs`: recalcula la Content-Security-Policy (que autoriza el script y el CSS de `index.html` por hash) y sube la versión de `CACHE` en `sw.js` para que los móviles descarguen la nueva versión. Mientras desarrollas, tras cambiar el script o el CSS basta con `node herramientas/actualizar-csp.mjs`.

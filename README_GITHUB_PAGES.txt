Para que funcione en GitHub Pages debes subir tambien la carpeta /assets en la misma ruta que index.html.
Estructura esperada:
  index.html
  styles.css
  game.js
  assets/

Si publicas en un subpath (p.ej. https://usuario.github.io/repositorio/), las rutas ya son relativas y funcionaran.

----------------------------------------------------------------
v1.4 - VERSION MOVIL (index.html)
----------------------------------------------------------------
- El juego (index.html) ya funciona en moviles y tablets, en vertical y en horizontal.
- assets/mobile/ contiene versiones ligeras de las imagenes (unos 5 MB en total frente a 30 MB)
  y un manifest.json con la lista de cartas, fondos, sonidos y musicas.
- Si anades o cambias imagenes/fondos/sonidos en /assets, actualiza tambien assets/mobile:
  pon ahi la version reducida (p.ej. 640 px de ancho) y anade su nombre al manifest.json.
  Si borras assets/mobile/manifest.json, el movil buscara los archivos originales de /assets
  (funciona igual, pero carga mas lento).
- app.html (v2.1) no se ha modificado.

# Matiz 60

Juego web para adivinar colores Pantone: 60 segundos, un intento por color, +1 punto por acierto.

Es un único archivo, `index.html`, sin dependencias ni paso de compilación.

## Publicar con GitHub Pages

1. Sube `index.html` y este `README.md` a un repositorio público.
2. En **Settings → Pages**, elige **Deploy from a branch**, rama `main`, carpeta `/ (root)`.
3. La web quedará en `https://TU-USUARIO.github.io/NOMBRE-DEL-REPOSITORIO/`.

## Ajustes rápidos (en el `<script>` de `index.html`)

- `COLS` y `ROWS`: columnas y filas de muestras durante la partida (ahora 3 × 3).
- `DUR`: duración de la partida en segundos (ahora 60).
- `P`: lista de colores (código, nombre y hex). Los hex son aproximados.

## Ranking

El ranking se guarda en el navegador (`localStorage`), así que cada jugador solo ve el de su dispositivo.
Para un ranking global hace falta un backend (por ejemplo Supabase o Firebase): hay que sustituir las funciones
`saveScore` y `ranking`.

## Nota sobre marcas

«Pantone» es una marca registrada de Pantone LLC. Este proyecto no está afiliado a Pantone.

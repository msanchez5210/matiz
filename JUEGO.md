# Matiz 60 — Documento del juego

Juego web para reconocer colores Pantone por su nombre. Tienes 60 segundos para acertar todos los que puedas.

- **Archivo:** `index.html` (HTML, CSS y JavaScript en un solo archivo, sin dependencias ni compilación)
- **Idioma:** español
- **Tipografía:** Inter Tight (Google Fonts)
- **Plataformas:** escritorio (ratón, rueda, teclado) y móvil (táctil)

---

## 1. Concepto

El juego muestra un nombre de color Pantone (por ejemplo, *Classic Blue*) y el jugador tiene que elegir la muestra correcta entre 9 opciones. Cada acierto suma 1 punto. La partida dura 60 segundos y, al terminar, la puntuación entra en un ranking.

La estética copia la de las guías de color Pantone: fondo blanco, tarjetas con la muestra de color arriba y una etiqueta debajo (`PANTONE®`, código y nombre), esquinas rectas y tipografía de palo seco.

---

## 2. Flujo de pantallas

```
Inicio (galería) → Tarjeta con instrucciones → Alias → Cuenta atrás → Partida → Resultados y ranking
                                                                      ↕
                                                                    Pausa
```

### 2.1 Inicio: galería infinita

- Fondo con una cuadrícula infinita de tarjetas tipo Pantone, giradas y desplazadas ligeramente al azar.
- **Ratón:** mover el cursor no desplaza la galería (solo se desplaza al arrastrar). Al pasar el cursor rápido, las tarjetas cercanas se apartan y giran, frenan poco a poco y se quedan donde terminan. La posición de cada tarjeta se guarda por casilla, así que se mantiene aunque la galería se arrastre fuera de pantalla y vuelva.
- **Arrastrar:** la galería se desplaza en cualquier dirección y sigue moviéndose un poco por inercia.
- Los colores siempre son los mismos para cada posición (no cambian al volver a un sitio). Más o menos el 22 % son colores Pantone reales; el resto son colores generados con un código y un nombre inventados al estilo Pantone (por ejemplo, *Dusty Cobalt*).
- Abajo aparece el aviso **«Haz scroll ↓»**.

### 2.2 Tarjeta con instrucciones (al hacer scroll)

El scroll no mueve la página: hace avanzar una animación con una barra de progreso fina en la parte superior.

| Progreso del scroll | Qué pasa |
|---|---|
| 0–8 % | Desaparece el aviso «Haz scroll» |
| 4–32 % | Sube desde abajo una tarjeta Pantone grande (62 % de la altura de la pantalla) |
| 46–72 % | La tarjeta crece hasta ocupar toda la pantalla y muestra la explicación «Cómo se juega» |
| 76–95 % | Aparece el botón **Empezar a jugar** |

- Arriba de la tarjeta hay un bloque de color que **cambia cada 1,8 s** con una transición suave; el código (`… TCX`) y el nombre de la etiqueta cambian a la vez.
- Debajo pone `MATIZ®` y el título grande **Matiz**.
- Controles: rueda del ratón, flechas ↑/↓, Re Pág/Av Pág, barra espaciadora o deslizar el dedo.

### 2.3 Alias

- Al pulsar **Empezar a jugar**, la pantalla se cubre desde abajo con un color Pantone oscuro elegido al azar.
- Pregunta **«¿Cómo te llamas?»** con un campo de texto (máximo 16 caracteres).
- El alias es obligatorio. Si está vacío, aparece el aviso: *«Escribe un nombre o alias para poder jugar.»*
- El alias se guarda en el navegador y se rellena solo la próxima vez.
- Botones: **Empezar** (o la tecla Intro) y **Volver**.

### 2.4 Cuenta atrás

Cuenta grande **3 → 2 → 1**, de 0,75 s cada número. Después empieza el tiempo.

### 2.5 Partida

- **Arriba:** segundos restantes en grande, botón de silenciar música, botón de pausa y una barra que se va vaciando.
- **Música:** suena una pista electrónica suave (112 BPM, acordes Am7 – Fmaj7 – Cmaj7 – G7 con arpegio, bajo y percusión) desde que acaba la cuenta atrás. En los **últimos 10 segundos** el ritmo se acelera. Se para con la pausa y se apaga con un fundido al terminar o salir.
  - Es una composición **original generada en el navegador con Web Audio**: no hay archivos de audio ni música de terceros, así que se publica como **dominio público (CC0)**.
  - Se puede silenciar con el botón del altavoz o con la tecla **M**; la preferencia se recuerda en el dispositivo (`matiz-mute`).
- **Pregunta:** «¿Qué color es este?» y el nombre del color objetivo en grande (con una pequeña animación de entrada).
- **Opciones:** 3 tiras verticales (como las guías Pantone), cada una con 3 muestras, en total **9 opciones**. Una es correcta y las otras 8 son colores Pantone reales elegidos al azar.
- Cada clic cuenta como respuesta: **un solo intento por color**. Se acierte o no, se pasa directamente al color siguiente.
- Los colores objetivo salen de una bolsa mezclada: no se repite ninguno hasta que hayan salido todos, y el mismo color no sale dos veces seguidas.

### 2.6 Pausa

- Se activa con el botón de pausa, la tecla **Esc** o al cambiar de pestaña o minimizar el navegador.
- El tiempo se detiene.
- Pantalla **«En pausa»** con el aviso *«Si sales, no se guardará tu puntuación.»*
- **Volumen de la música:** control deslizante de 0 % a 100 % (pasos de 5 %, 70 % por defecto) con el porcentaje visible. El nuevo nivel se aplica al reanudar, se recuerda en el dispositivo (`matiz-vol`) y, si la música estaba silenciada, subir el volumen la vuelve a activar. Silenciar con el altavoz o la tecla **M** pone el control a 0 %.
- Botones: **Reanudar** y **Salir del juego** (vuelve al inicio sin guardar).

### 2.7 Resultados y ranking

- Cuando el tiempo llega a 0 aparece **«¡Tiempo!»** y el número de aciertos en grande.
- **Ranking:** las 20 mejores puntuaciones (posición, alias y puntos). Tu fila aparece marcada con una franja a la izquierda.
- **Colores acertados** y **colores no acertados:** cuadrícula de 4 columnas con cada muestra y su nombre, y el total en el título.
- Botones: **Jugar otra vez** (mismo alias) e **Inicio**.
- En pantallas grandes, el ranking se queda fijo a la izquierda mientras se desplazan las listas de colores.

---

## 3. Reglas

| Regla | Valor |
|---|---|
| Duración | 60 segundos |
| Opciones por color | 9 (cuadrícula de 3 × 3) |
| Intentos por color | 1 |
| Puntos por acierto | +1 |
| Penalización por fallo | Ninguna (solo pierdes ese color) |
| Puntuación guardada | La mejor de cada alias |

---

## 4. Paleta de colores del juego

Son 38 colores Pantone, con hex aproximados:

| Código | Nombre | Hex |
|---|---|---|
| 13-0755 | Primrose Yellow | `#F6D155` |
| 13-1404 | Pale Dogwood | `#EDCDC2` |
| 14-1315 | Hazelnut | `#CFB095` |
| 14-4620 | Island Paradise | `#95DEE3` |
| 15-0343 | Greenery | `#88B04B` |
| 17-1462 | Flame | `#EF5A2B` |
| 17-2034 | Pink Yarrow | `#CE3175` |
| 17-4123 | Niagara | `#5587A2` |
| 18-0107 | Kale | `#5A7247` |
| 19-4045 | Lapis Blue | `#0B4C8C` |
| 16-1546 | Living Coral | `#FF6F61` |
| 19-4052 | Classic Blue | `#0F4C81` |
| 18-3838 | Ultra Violet | `#5F4B8B` |
| 13-1520 | Rose Quartz | `#F7CAC9` |
| 15-3919 | Serenity | `#92A8D1` |
| 18-1438 | Marsala | `#955251` |
| 18-3224 | Radiant Orchid | `#B163A3` |
| 17-5641 | Emerald | `#009473` |
| 17-1463 | Tangerine Tango | `#DD4124` |
| 18-2120 | Honeysuckle | `#D94F70` |
| 15-5519 | Turquoise | `#45B5AA` |
| 14-0848 | Mimosa | `#F0C05A` |
| 18-3943 | Blue Iris | `#5A5B9F` |
| 13-1106 | Sand Dollar | `#DECDBE` |
| 15-4020 | Cerulean | `#9BB7D4` |
| 13-0647 | Illuminating | `#F5DF4D` |
| 17-5104 | Ultimate Gray | `#939597` |
| 17-3938 | Very Peri | `#6667AB` |
| 18-1750 | Viva Magenta | `#BB2649` |
| 13-1023 | Peach Fuzz | `#FFBE98` |
| 17-1230 | Mocha Mousse | `#A47864` |
| 19-1664 | True Red | `#BF1932` |
| 19-1557 | Chili Pepper | `#9B1B30` |
| 14-4811 | Aqua Sky | `#7BC4C4` |
| 15-5217 | Blue Turquoise | `#53B0AE` |
| 17-1456 | Tigerlily | `#E2583E` |
| 17-2031 | Fuchsia Rose | `#C74375` |
| 16-3905 | Lilac Gray | `#9896A4` |

Los colores de fondo de la pantalla del alias salen de los tonos oscuros: Lapis Blue, Classic Blue, Ultra Violet, Marsala, Kale, Chili Pepper y Viva Magenta.

---

## 5. Diseño visual

- **Fondo:** blanco `#FFFFFF`
- **Texto y botones:** casi negro `#1C1C1E`; etiquetas `#3A3A3C`
- **Etiquetas de las tarjetas:** gris lavanda `#F4F5FA`
- **Esquinas:** rectas en todos los elementos
- **Sombras:** suaves, como de papel
- **Botones:** fondo oscuro y texto blanco. Al pasar el cursor se invierten los colores y el botón sube 3 px
- **Animaciones:** curva de aceleración común `cubic-bezier(.65, 0, .35, 1)`

---

## 6. Ranking y datos

| Dato | Dónde se guarda | Clave |
|---|---|---|
| Último alias | `localStorage` | `matiz-alias` |
| Mejores puntuaciones | `localStorage` | `matiz-scores` |
| Ranking compartido (opcional) | Colección `scores` de una base de datos externa, si existe | id generado a partir del alias |

- Solo se guarda la mejor puntuación de cada alias. Los alias se comparan sin tener en cuenta mayúsculas y minúsculas.
- Si no hay base de datos externa, o tarda más de 6 s en responder, se muestra el ranking local con el aviso *«Ranking guardado solo en este dispositivo.»*
- Para tener un ranking global entre dispositivos hace falta un backend (por ejemplo, Supabase o Firebase): habría que cambiar las funciones `saveScore` y `ranking`.

---

## 7. Ajustes rápidos

En el `<script>` de `index.html`:

| Constante | Uso | Valor actual |
|---|---|---|
| `DUR` | Duración de la partida en segundos | `60` |
| `COLS`, `ROWS` | Tiras y muestras por tira durante la partida | `3`, `3` |
| `P` | Lista de colores: `[código, nombre, hex]` | 38 colores |
| `DARK` | Posiciones en `P` de los colores de fondo del alias | `[9,11,12,15,8,32,28]` |

---

## 8. Accesibilidad

- Cada muestra es un `<button>` con etiqueta para lectores de pantalla («Opción 1»…«Opción 9»).
- El campo del alias tiene `aria-label`. El botón de pausa tiene `aria-label="Pausa"`.
- **Limitación:** el juego consiste en distinguir colores, así que las personas con daltonismo lo tienen más difícil. Las muestras no tienen texto que indique el color.

---

## 9. Nota sobre marcas

«Pantone» es una marca registrada de Pantone LLC. Este proyecto no está afiliado a Pantone.

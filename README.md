# Imperios 1800 – 2100

Juego de estrategia en tiempo real en Three.js, en la tradición de *Age of Empires II*, con las
cinco edades corridas de 1800 a 2100. Todo en español rioplatense neutro.

**Cero assets externos.** No hay un solo `.png`, `.glb`, `.hdr` ni fuente descargada: cada textura,
cada malla, cada sonido y cada compás de música se genera en código a partir de una semilla.

## Correr

```bash
npm install
npm run dev
```

Abre en `http://localhost:8910`. El primer arranque tarda cerca de un minuto: está tejiendo el
juego de texturas PBR completo píxel por píxel. (Sí, es demasiado. Está en la lista de pendientes.)

Parámetros de URL:

| Parámetro | Valores | Qué hace |
|---|---|---|
| `calidad` | `baja` `media` `alta` `ultra` | Sombras, post-proceso, densidad de foliaje |
| `semilla` | número | Mismo número, mismo mapa, siempre |
| `civ` / `civRival` | ver abajo | Civilizaciones de la partida |
| `dificultad` | `facil` `normal` `dificil` `brutal` | La IA enemiga |
| `arnes` | `1` | Herramientas de desarrollo (ver más abajo) |

## Las cinco edades

| Edad | Años | Equivale a | Lo que desbloquea |
|---|---|---|---|
| Del Vapor | 1800 – 1870 | Oscura | Colonos, milicianos, empalizada |
| Eléctrica | 1870 – 1945 | Feudal | Fundición, polígono de tiro, mercado, artillería |
| Atómica | 1945 – 1991 | Castillos | Ciudadela, instituto, blindados, hormigón |
| De la Información | 1991 – 2045 | Imperial | Drones, guerra electrónica, comercio global |
| Sintética | 2045 – 2100 | *(nueva)* | Autómatas, enjambres, fusión, Maravilla |

**Recursos:** Alimento, Materiales, Capital y Energía. Cambian de nombre con la edad —la Madera
pasa a Acero, a Hormigón, a Polímero, a Nanofibra— pero mecánicamente son los mismos cuatro.

**Contenido:** 36 unidades, 22 edificios, 38 tecnologías, 8 civilizaciones con bono, unidad única
y bono de equipo, 6 tipos de mapa (Arabia, Tierras Negras, Archipiélago, Río Grande, Fortaleza,
Valle Alpino).

## Controles

| | |
|---|---|
| `W A S D` / flechas / borde de pantalla | Mover la cámara (`Shift` acelera) |
| `Q` `E` / rueda del medio | Rotar · rueda: zoom hacia el cursor |
| Click izq. | Seleccionar · doble click: todos los del tipo · arrastre: recuadro |
| Click der. | Orden contextual: mover, atacar, recolectar, reparar, refugiarse |
| `Ctrl` + `1..9` / `1..9` | Guardar y recuperar grupos de control |
| `.` `,` | Saltar entre colonos ociosos · `H`: centrar en la Sede |
| `T` | Árbol tecnológico · `Escape`: pausa · `F3`: contadores |
| `Shift` + orden | Encolar |

## Trucos

Como el chat de los Age of Empires originales: **Enter** abre el panel, se escribe el código, **Enter** lo manda
y **Escape** cancela.

| Código | Efecto |
|---|---|
| `klapaucius` | +1000 de Alimento, Materiales, Capital y Energía |

Se agregan sumando entradas a la tabla `TRUCOS` de [`src/sim/Trucos.js`](src/sim/Trucos.js).

Dos detalles que no son obvios y están resueltos ahí:

- **Mientras el panel está abierto, el juego no recibe teclado.** No alcanza con enfocar el input: `CamaraRTS` y
  `Seleccion` escuchan en `window` y el evento burbujea hasta ahí igual, así que escribir `klapaucius` movía la
  cámara con la A y la S. El handler corta la propagación, también la del `keyup` — si no, la cámara se queda con
  teclas trabadas y sigue paneando sola al cerrar.
- **El panel cuelga de `#app`, no de `#hud`.** El HUD se construye después y reescribe su propio `innerHTML`, así
  que un panel metido ahí adentro desaparecía sin dejar rastro.

## Arquitectura

```
src/core/     Motor a paso fijo (20 Hz) con interpolación, almacén de entidades en arrays
              tipados, bus de eventos, ruido y aleatoriedad deterministas
src/data/     Las tablas del juego: edades, unidades, edificios, tecnologías, civilizaciones
src/art/      Fábricas procedurales: texturas PBR, mallas de unidades, de edificios, naturaleza
src/world/    Generación de mapa (con erosión hidráulica y ríos), terreno con splatting, agua, foliaje
src/render/   Pipeline de post-proceso, cámara RTS, cielo con dispersión atmosférica, sombras en
              cascada, vista de entidades, partículas
src/sim/      Navegación (A* y campos de flujo), movimiento, combate, economía, edades, IA, niebla
src/ui/       HUD que evoluciona de estilo con la edad, minimapa, selección
src/audio/    Todo sintetizado con WebAudio: sin un solo archivo de sonido
```

El contrato entre módulos está en [`CONTRATOS.md`](CONTRATOS.md) y en `src/core/Ctx.js`.
Ningún módulo importa a un hermano por su ruta: todo pasa por `ctx`.

## Herramientas de desarrollo

`http://localhost:8910/?arnes=1` expone `window.__arnes`, que maneja el bucle a mano y captura
frames a disco. Sirve porque el panel del navegador integrado corre la pestaña oculta y ahí
`requestAnimationFrame` queda congelado.

```bash
node tools/capturador.mjs <carpeta>     # recibe los PNG que manda el juego
node tools/pares-ciegos.mjs <nuestras> <referencia> <salida> <semilla>
```

`pares-ciegos.mjs` arma pares A/B mezclados para juzgar capturas nuestras contra las de otro juego
sin saber cuál es cuál.

## El bucle de crítica a ciegas

El juego se juzga contra capturas oficiales de *Age of Empires II: Definitive Edition*. `tools/pares-ciegos.mjs`
arma seis pares A/B mezclados; jurados independientes miran cada par sin saber cuál imagen es de cuál juego y
votan, con confianza y lista de defectos por imagen. Después se corrige y se vuelve a medir.

| Ronda | Marcador | Confianza media del voto en contra | Mejor par nuestro |
|---|---|---|---|
| 1 | 0 – 6 | 0,96+ | — |
| 3 | 0 – 6 | 0,942 | Atómica 0,88 |
| 4 | 0 – 6 | 0,9275 | Vapor 0,82 |

Todavía no ganamos un solo par. Lo que sí baja, ronda a ronda, es la convicción del jurado.

**El hallazgo más caro de todos**: durante tres rondas, tres correcciones enteras (el fundido de follaje por
oclusión, la zona de exclusión de vegetación y las manchas de contacto) nunca llegaron a la pantalla. La clave de
caché de programa de three no distinguía una cadena de `onBeforeCompile` incompleta de la completa, así que
devolvía el programa viejo para siempre. El código estaba bien; el shader que corría era otro. Se arregla en
`src/main.js` invalidando la clave y revalidando en los frames 4, 60 y 240, porque varios módulos instalan su
parche de forma perezosa.

## La métrica que importaba no era la que estábamos mirando

Durante cuatro rondas el objetivo fue la luma media del cuadro, y durante cuatro rondas el panel repitió
"todo el cuadro en una sola banda verde-oliva" aunque la media ya estuviera en rango. La media estaba saturada
como métrica: un cuadro puede tener el promedio perfecto y no tener nada que mirar.

Midiendo las diez capturas de referencia con el mismo código que las nuestras (`__arnes.medir()`):

| | Nuestras (promedio de las 5 escenas de día) | Age of Empires II: DE |
|---|---|---|
| Luma media | 114,4 | 121,9 |
| Croma medio | 0,462 | 0,472 |
| **Contraste local** (σ de luma en baldosas de 32×32) | **28,3** | **41,5** |
| **Rango intercuartil** (p75 − p25) | **52,6** | **81,7** |

Media y croma ya pasan. Lo que falta es **contraste**: la diferencia local entre el suelo y lo que está encima.
Es lo que sube cuando un edificio se despega de su fondo y lo que **no** sube cuando simplemente subís la
exposición — que es justo el error que se cometió dos veces en este proyecto.

### De dónde NO sale ese contraste (descartado midiendo, no opinando)

- **Exposición global**: la media ya está en banda. Subirla sube todo por igual y el contraste local no se mueve.
- **Albedo del terreno**: bajarlo un 26 % en el primer plano movió el contraste de 28,3 a 28,8. Nada.
- **Multiply plano sobre el suelo cercano**: es peor que nada — escala la media *y* la desviación, así que aplana
  justo donde está el gameplay. Reemplazado por una expansión alrededor de la media.
- **Profundidad de sombra**: bajar la luz ambiente de 1,0 a 0,28 deja el contraste local en 33,5–33,9, plano.
  La media cae 13 puntos y el contraste no se entera.

Queda una sola explicación, y es estructural: **densidad de detalle de alta frecuencia**. El 41,5 de la
referencia sale de sprites dibujados a mano donde cada unidad, cada árbol y cada techo tienen líneas oscuras
internas a escala de pocos píxeles de pantalla. Nuestras superficies son grandes y suaves: el terreno tiene
detalle a escala de metros, no de píxeles, y los techos y muros son paños continuos.

Cerrar eso no es una constante: es subir la frecuencia del detalle de albedo y normal a la escala en que la
cámara de juego lo muestrea, y agregar quiebre interno a los volúmenes grandes. Es la próxima ronda de arte,
no un ajuste.

## Calibración tonal

El objetivo es la banda medida sobre capturas de *Age of Empires II: Definitive Edition*
(luma Rec.709 sobre el cuadro): **media 110–136, menos del 2 % de píxeles bajo 32, entre 3 % y 10 %
por encima de 200**. Estado actual:

| Escena | Media | < 32 | > 200 |
|---|---|---|---|
| Día | 134,1 | 0,2 % | 4,8 % |
| Noche | 58,6 | 20,5 % | 0 % |

La noche cae a propósito por debajo de la banda: *Age of Empires II* no tiene ciclo nocturno, así
que su banda no es el objetivo ahí. Una noche que mide como un día es una noche que se ve como un día.

La exposición tiene **una sola fuente de verdad**, la tabla `EXPOSICION` de `src/render/Renderer.js`.
`Cielo` interpola entre sus tres tramos según la altura solar; no define valores propios.

## Pendientes conocidos

- **El arranque tarda ~60 s** generando texturas. Habría que moverlo a un Web Worker o bajar la
  resolución base y subir por mipmaps.
- La segunda ronda del juicio a ciegas quedó sin votar, así que no hay marcador contra la
  referencia posterior a las correcciones.
- El agua somera todavía se lava: la espuma ya no cubre el lago entero, pero la franja de rompiente
  sigue siendo el elemento más claro del cuadro.
- El sotobosque se lee como estampas repetidas de la misma mata en vez de vegetación variada.
- La Edad Sintética al atardecer queda por debajo de la banda del resto de las escenas de día.

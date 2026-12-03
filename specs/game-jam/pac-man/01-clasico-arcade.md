# SPEC GJ-pac-man-01 — Juego real: PAC-MAN (variante: clásico arcade) (motor TS nuevo + canvas en React)

> **Status:** Propuesto
> **Depends on:** SPEC 05, SPEC 06, SPEC 07
> **Date:** 2026-12-03
> **Variant:** 01 de 2 — Pac-Man clásico fiel: laberinto 28×31 del arcade, 4 fantasmas con su IA de objetivos (Blinky/Pinky/Inky/Clyde), ciclo dispersión/persecución, píldoras de poder, frutas por nivel, 3 vidas y niveles.
> **Objective:** Crear un motor TypeScript de Pac-Man dibujado con primitivas, registrado en `ENGINES`, publicado en el catálogo y con leaderboard en `/games/pac-man` y `/salon`.

---

## Por qué existe este spec

Variante 01 de 2 de la game jam de Pac-Man. Recrea el arcade de 1980: comer los 244 puntos (240 normales + 4 píldoras) del laberinto clásico mientras cuatro fantasmas con **personalidad distinta** persiguen a Pac-Man, alternando fases de **dispersión** y **persecución**. La partida es de **vidas y niveles**: cada nivel acelera a todos y acorta el tiempo de las píldoras. Se distingue de la variante 02 (contrarreloj sin vidas, laberinto apaisado por mitades que se rellenan, fantasmas que se van sumando y racha multiplicadora): aquí el reto es **leer la IA de cada fantasma** y sobrevivir.

**No hay código original que portar** ni assets: `references/started-games/` solo trae Asteroids, Tetris y Arkanoid, y `references/snake-assets/` es de Snake. El motor se escribe desde cero con el patrón `createX(canvas, events) → GameController` de SPEC 05/07 (referencia vigente: `lib/games/snake/engine.ts`) y se dibuja todo con formas, arcos y trazos. En `app/globals.css` existe `.cover-glot` (prototipo `gloton` de `references/templates/data.jsx`, un Pac-Man genérico); se crea `.cover-pac-man` basada en ella para seguir la convención `cover-<id>`.

Decisiones fijadas por el agente (no se reabren): `id` `pac-man`, título `PAC-MAN`, `cat` `ARCADE`, color `yellow`, `sort_order` **7** (siguiente libre: frogger = 5 implementado; 6 reservado por la propuesta `specs/game-jam/missile-command/`), dificultad 4, tags `CLÁSICO` y `LABERINTO`, 1 jugador, teclado. Canvas **560×620** (28×31 celdas de 20 px). `initialLives: 3`, `showLevel: true`, sin stats extra. Sin sonido, sin imágenes.

Reglas definidas por este spec: ver "Reglas del juego" en Data model. No se inventan reglas en implementación.

---

## Scope

**In:**

- Motor `lib/games/pac-man/engine.ts`: sin globals de módulo; exporta `pacManDef: GameEngineDef` con `createPacMan(canvas, events) → GameController`.
- Módulo `lib/games/pac-man/maze.ts`: `MAZE: readonly string[]` (las 31 filas literales de este spec), `parseMaze()` → rejilla tipada (`wall | dot | power | empty | door | house | void`), helpers puros `isWalkable(cell, actor)`, `tileCenter(col, row)`, `TUNNEL_ROW`, constantes de posiciones de salida.
- Módulo `lib/games/pac-man/ghosts.ts`: funciones puras `chaseTarget(ghost, pac, blinky)`, `SCATTER_TARGET`, `chooseDir(options, target)` y tablas por nivel (`levelSpeeds(level)`, `frightMs(level)`, `modeSchedule(level)`, `fruitFor(level)`, `releaseDots(level)`).
- Módulo `lib/games/pac-man/draw.ts`: `drawMaze` (paredes como contornos), `drawDots`, `drawPac`, `drawGhost`, `drawEyes`, `drawFruit`, `drawPopup` con primitivas Canvas 2D. Todos los colores salen de una constante `PALETTE` del motor (facilita el spec de skins posterior).
- Entrada `"pac-man"` en `lib/games/registry.ts`.
- Clase `.cover-pac-man` en `app/globals.css`: copia de `.cover-glot` (Pac-Man amarillo con boca, puntos cyan, círculo magenta) con fondo `radial-gradient(circle at 50% 50%, #0a0a3a, #0a0a18)` y un rectángulo de pared azul `#2121ff` de 2 px en el borde superior e inferior.
- Migración `add_game_pac_man`: `insert` en `games` (`published = false`), luego `update` a `true` al verificar.
- Canvas lógico **560×620**.
- HUD de React: puntaje, **3 vidas** y **nivel**. Sin stats extra.
- Sin HUD nativo de texto en el canvas; los únicos textos dibujados son los puntos flotantes al comer fantasma o fruta (parte del juego, no overlay).
- Controles: `←↑→↓` y `WASD` orientan a Pac-Man. `P` (pausa) la maneja React.
- Leaderboard: sin cambios de código; usa `submitScore` y `scores.game_id = 'pac-man'`.
- Actualizar `CLAUDE.md` (lista de motores y specs) y `references/implemented-games.md` (fila `pac-man`).

**Out of scope (para specs futuras):**

- Controles táctiles / gamepad virtual (`touch` en el def; lo añade `mobile-porter`), HiDPI.
- Skins (`skins.ts`; lo añade `skin-designer`).
- Sonido, música e intermedios animados (cutscenes).
- "Cruise Elroy" (aceleración de Blinky con pocos puntos), zonas sin giro hacia arriba, pausa de 1 frame por punto, cornering (pre-giro) y el bug de objetivo de Pinky/Inky hacia arriba.
- Pantalla 256 (kill screen) y tope de nivel.
- Selector de dificultad o modos.
- Cambios de esquema Supabase y del contrato `GameEvents`.
- Tests automatizados (no hay runner).

---

## Data model

Fila de catálogo:

    insert into public.games
      (id, title, short, long, cat, color, cover, players_min, players_max, controls, tags, difficulty, sort_order, published)
    values
      ('pac-man', 'PAC-MAN', 'Come todos los puntos y huye de los fantasmas.',
       'Guía a Pac-Man con las flechas o WASD por el laberinto clásico y cómete los 244 puntos para pasar de nivel. Blinky, Pinky, Inky y Clyde te persiguen cada uno a su manera; las cuatro píldoras de poder los vuelven azules y comestibles por unos segundos. Tres vidas, frutas de bonus y una vida extra a los 10000 puntos.',
       'ARCADE', 'yellow', 'cover-pac-man', 1, 1, '{keyboard}', '{CLÁSICO,LABERINTO}', 4, 7, false);

Definición del motor:

    export const pacManDef: GameEngineDef = {
      width: 560, height: 620,
      initialLives: 3,
      showLevel: true,
      create: createPacMan,
    };

Estado interno (dentro de `createPacMan`): `grid` (copia mutable de `parseMaze()`), `dotsLeft`, `dotsEaten` (del nivel), `pac { x, y, dir, wantDir, moving, mouth }`, `ghosts: { name, x, y, dir, state: "house" | "leaving" | "active" | "eyes" | "entering", frightened, dotCounter }[4]`, `mode: "scatter" | "chase"`, `modeIndex`, `modeMs`, `frightLeftMs`, `ghostsEatenChain`, `fruit { kind, points, ms } | null`, `fruitsSpawned`, `popups: { x, y, text, ms }[]`, `phase: "ready" | "play" | "eatFreeze" | "dying" | "levelClear"`, `phaseMs`, `noDotMs`, `releaseAfterDeath`, `level`, `lives`, `score`, `extraLifeGiven`, `paused`, `finished`, `lastTime`, `rafId`, `destroyed`.

Convenciones fijas (heredadas de SPEC 05):

- Eventos solo al cambiar el valor, nunca por frame: `onScore`, `onLives`, `onLevel`. Al iniciar/reiniciar se emiten `onScore(0)`, `onLives(3)`, `onLevel(1)`.
- Game over: `onLives(0)` y luego `onGameOver(score)`; el motor deja de actualizar y de reaccionar a teclas. El último frame queda en el canvas.
- Se ignoran `keydown/keyup` con target `input/textarea/select`; `preventDefault` en flechas solo con el juego activo y sin pausa. No se filtra `e.isTrusted`.
- Pausa/blur/destroy descartan `wantDir` pendiente; al reanudar se reinicia `lastTime`; `dt` capado a **50 ms**.
- `destroy()` idempotente y seguro en StrictMode; cancela rAF y listeners (`keydown`, `blur`). No hay recursos asíncronos: el loop arranca en `create`.
- Sin overlays de pausa, "READY!", nivel superado ni game over dentro del canvas.

**Reglas del juego:**

- **Laberinto** (28 columnas × 31 filas, celda 20 px; fila 0 arriba). Leyenda: `#` pared, `.` punto, `o` píldora de poder, `_` pasillo vacío, `-` puerta de la casa (solo fantasmas), `G` interior de la casa (solo fantasmas), `X` exterior (no transitable, no se dibuja):

      ############################
      #............##............#
      #.####.#####.##.#####.####.#
      #o####.#####.##.#####.####o#
      #.####.#####.##.#####.####.#
      #..........................#
      #.####.##.########.##.####.#
      #.####.##.########.##.####.#
      #......##....##....##......#
      ######.#####_##_#####.######
      XXXXX#.#####_##_#####.#XXXXX
      XXXXX#.##__________##.#XXXXX
      XXXXX#.##_###--###_##.#XXXXX
      ######.##_#GGGGGG#_##.######
      ______.___#GGGGGG#___.______
      ######.##_#GGGGGG#_##.######
      XXXXX#.##_########_##.#XXXXX
      XXXXX#.##__________##.#XXXXX
      XXXXX#.##_########_##.#XXXXX
      ######.##_########_##.######
      #............##............#
      #.####.#####.##.#####.####.#
      #.####.#####.##.#####.####.#
      #o..##.......__.......##..o#
      ###.##.##.########.##.##.###
      ###.##.##.########.##.##.###
      #......##....##....##......#
      #.##########.##.##########.#
      #.##########.##.##########.#
      #..........................#
      ############################

  240 puntos y 4 píldoras (244 en total). **Túnel** en la fila 14: salir por la columna 0 hacia la izquierda aparece en la 27 y viceversa; las celdas `_` de las columnas 0–5 y 22–27 de la fila 14 son "zona de túnel".
- **Movimiento:** los actores tienen posición en píxeles y se mueven por el centro de las celdas. El avance de cada frame se divide en sub-pasos de **≤ 2 px**; al alcanzar o cruzar el centro de una celda se decide el giro. Unidad de velocidad: 100 % = **180 px/s**.
- **Velocidades** (`levelSpeeds`, en % de 180 px/s):

  | Nivel | Pac-Man | Pac-Man con píldora | Fantasma | Fantasma azul | Fantasma en túnel |
  | ----- | ------- | ------------------- | -------- | ------------- | ----------------- |
  | 1     | 80      | 90                  | 75       | 50            | 40                |
  | 2–4   | 90      | 95                  | 85       | 55            | 45                |
  | 5+    | 100     | 100                 | 95       | 60            | 50                |

  Ojos (fantasma comido): **300 px/s** fijo.
- **Pac-Man:** empieza en el centro de la celda (13, 23) mirando a la izquierda, quieto hasta acabar `ready`. La última dirección pulsada queda en `wantDir` hasta aplicarse o ser reemplazada. Invertir el sentido se aplica al instante; en el centro de una celda gira a `wantDir` si es transitable, si no sigue recto, y si tampoco puede se detiene en el centro (boca cerrada). No entra en `#`, `-`, `G` ni `X`. La boca se abre y cierra con un ciclo de **200 ms** mientras se mueve.
- **Comer:** al pasar por el centro de una celda con punto: **+10**; con píldora: **+50** y activa el modo azul. Al comer los 244 → `levelClear`.
- **Fantasmas** (salida de la casa por la columna 13, celda de salida (13, 11)):
  - Blinky (rojo) empieza fuera, en (13, 11), mirando a la izquierda. Pinky (13, 14), Inky (11, 14) y Clyde (15, 14) empiezan en la casa (estado `house`, oscilan arriba/abajo 1/4 de celda).
  - Liberación por contador de puntos (`releaseDots`): nivel 1 → Pinky 0, Inky 30, Clyde 60; nivel 2 → 0, 0, 50; nivel 3+ → 0, 0, 0. Solo cuenta puntos el primer fantasma de la cola (Pinky → Inky → Clyde). Además, si pasan **4000 ms** sin comer punto, sale el siguiente de la cola y `noDotMs` vuelve a 0.
  - Tras perder una vida, la liberación es por tiempo desde el fin de `ready`: Pinky **1000 ms**, Inky **4000 ms**, Clyde **7000 ms** (la regla de 4000 ms sin comer sigue activa).
  - En cada centro de celda (estado `active`) eligen entre las direcciones transitables que no sean la inversa la que deja la celda siguiente a **menor distancia euclídea al cuadrado** del objetivo; empate en el orden arriba, izquierda, abajo, derecha. No pasan por `-` ni `G` salvo al salir o como ojos.
  - Objetivos de dispersión: Blinky (25, −3), Pinky (2, −3), Inky (27, 31), Clyde (0, 31).
  - Objetivos de persecución: Blinky = celda de Pac-Man; Pinky = 4 celdas por delante de Pac-Man en su dirección; Inky = sea P la celda 2 por delante de Pac-Man, objetivo = P + (P − celda de Blinky); Clyde = celda de Pac-Man si está a más de 8 celdas (euclídea), si no su objetivo de dispersión.
  - **Ciclo de modos** (`modeSchedule`, en segundos, empieza en dispersión): nivel 1 → 7, 20, 7, 20, 5, 20, 5, persecución indefinida; nivel 2+ → 7, 20, 7, 20, 5, persecución indefinida. El temporizador de modo se congela durante el modo azul. Cada cambio de modo invierte la dirección de los fantasmas en estado `active`.
- **Modo azul** (`frightMs`): nivel 1 **6000**, 2 **5000**, 3 **4000**, 4 **3000**, 5 **2000**, 6 **5000**, 7 **2000**, 8 **2000**, 9+ **1000** ms. Al comer píldora, los fantasmas `active` se vuelven azules e invierten su dirección; los que están en `house`/`leaving` no se ven afectados. Se mueven eligiendo al azar (`Math.random`) entre las direcciones válidas no inversas. Parpadean azul/blanco cada **200 ms** durante los últimos **2000 ms** (o todo el modo si dura menos). Otra píldora reinicia el temporizador y la cadena.
- **Comer fantasma** (azul y distancia entre centros < **10 px**): **200, 400, 800, 1600** según la cadena de esa píldora. Fase `eatFreeze` de **500 ms** (todo quieto) con el valor dibujado en la posición del fantasma; luego el fantasma pasa a `eyes`, va a (13, 11), baja por la puerta hasta (13, 14) (`entering`), revive al instante y sale de nuevo (`leaving`) en modo normal.
- **Muerte** (fantasma no azul a < **10 px**): fase `dying` de **2000 ms** (1000 ms congelado + 1000 ms de animación: la boca se abre hasta desaparecer el círculo). Al terminar, `lives − 1`, `onLives(lives)`; si `lives = 0` → `onGameOver(score)` (tras `onLives(0)`). Si quedan vidas: los puntos comidos se mantienen, Pac-Man y fantasmas vuelven a su posición inicial, el ciclo de modos vuelve al inicio, fase `ready` de **2000 ms**.
- **Fruta:** aparece en (13, 17) al comer el punto número **70** y el **170** del nivel; dura **10000 ms**. Se come al pasar Pac-Man a < 10 px. `fruitFor(level)`: 1 cereza **100**, 2 fresa **300**, 3–4 naranja **500**, 5–6 manzana **700**, 7–8 melón **1000**, 9–10 nave **2000**, 11–12 campana **3000**, 13+ llave **5000**. El valor se dibuja **1500 ms** en su posición (sin congelar el juego).
- **Vida extra:** una sola, al superar **10000** puntos → `lives + 1`, `onLives(lives)`.
- **Nivel superado:** fase `levelClear` de **2000 ms** (paredes parpadean blanco/azul cada 250 ms, actores ocultos), luego `level + 1`, `onLevel(level)`, laberinto relleno, posiciones iniciales, fase `ready` de **2000 ms**. Las vidas y el puntaje se conservan.
- **Inicio de partida:** fase `ready` de **2000 ms** (laberinto, Pac-Man y fantasmas dibujados quietos).
- **Dibujo:** fondo `#000`; paredes como contornos `#2121ff` de 2 px redondeados siguiendo los bordes de las celdas `#`; puerta `#ffb8ff` (línea de 3 px). Puntos `#ffb8ae` (cuadrado de 4 px), píldoras círculos de 7 px de radio que parpadean cada 250 ms. Pac-Man círculo `#ffff00` de 9 px de radio con boca en cuña (máx. 45°) orientada a `dir`. Fantasmas (cuerpo de 18×18 px con base ondulada y ojos blancos con pupila `#2121ff` mirando a `dir`): Blinky `#ff0000`, Pinky `#ffb8ff`, Inky `#00ffff`, Clyde `#ffb852`; azul `#2121ff` con boca en zigzag `#ffb8ae`, parpadeo `#ffffff`. Puntos flotantes en `#00ffff`, fuente monoespaciada 10 px. Frutas con círculos y trazos (colores de cada fruta).

---

## Implementation plan

1. Leer `node_modules/next/dist/docs/01-app/` según `AGENTS.md` y `lib/games/snake/engine.ts` (patrón vigente). Crear `.cover-pac-man` en `app/globals.css`. Aplicar migración `add_game_pac_man` con `published = false` (`mcp__supabase__apply_migration`) y registrarla en la tabla de `references/production/prod-setup.md`. Verificar: `execute_sql` `select * from games where id = 'pac-man'` muestra la fila con `sort_order` 7; `npm run build`.
2. Crear `lib/games/pac-man/maze.ts`. Verificar: `npm run lint`; `parseMaze()` da 28×31, 240 puntos y 4 píldoras.
3. Crear `lib/games/pac-man/ghosts.ts`. Verificar: `npm run lint`; `levelSpeeds(1)` coincide con la tabla, `frightMs(9) = 1000`, `fruitFor(13).points = 5000`.
4. Crear `lib/games/pac-man/draw.ts`. Verificar: `npm run lint`.
5. Crear `lib/games/pac-man/engine.ts` y exportar `pacManDef`. Verificar: `npm run lint` y `npm run build`.
6. Registrar `"pac-man"` en `lib/games/registry.ts`. Verificar: `/games/pac-man/jugar` carga el canvas (con `published = false` la ficha da 404; probar `/jugar`).
7. Verificación en navegador (Playwright o manual): giros con buffer, túnel, salida escalonada de fantasmas, cambio dispersión/persecución (inversión), píldora y cadena 200–1600, fruta 70/170, muerte y reaparición, nivel 2 (velocidad), vida extra, perder las 3 vidas, pausa (botón y `P`), FIN, guardar puntaje, "JUGAR DE NUEVO", consola limpia.
8. `update games set published = true where id = 'pac-man'`. Verificar: tarjeta en `/games` y home, ficha, puntaje en top 10 y pestaña en `/salon`. Borrar filas de prueba de `scores`; `get_advisors` sin advertencias nuevas.
9. Actualizar `CLAUDE.md` y `references/implemented-games.md`; `npm run lint` y `npm run build`.

---

## Acceptance criteria

- [ ] `npm run lint` y `npm run build` terminan sin errores.
- [ ] `games` contiene `pac-man` con `published = true` y los metadatos del spec (`sort_order` 7); `get_advisors` sin nuevas advertencias.
- [ ] La tarjeta (con `.cover-pac-man`), la ficha `/games/pac-man` y el home muestran el juego desde la BD (1 jugador, teclado, tags `CLÁSICO`/`LABERINTO`, dificultad 4, color amarillo, categoría ARCADE).
- [ ] `/games/pac-man/jugar` muestra el canvas 560×620 sin desborde a 375 px y 1280 px.
- [ ] El laberinto coincide con el mapa del spec: 240 puntos, 4 píldoras, casa con puerta y túnel en la fila 14 que conecta ambos lados.
- [ ] `←↑→↓` y `WASD` mueven a Pac-Man; una dirección pulsada antes de un cruce se aplica al llegar a él; invertir es inmediato; las flechas no hacen scroll.
- [ ] Pac-Man nunca atraviesa paredes, puerta ni casa; se detiene contra una pared con la boca cerrada.
- [ ] Punto = 10, píldora = 50; fantasmas comidos en una misma píldora suman 200, 400, 800, 1600.
- [ ] En nivel 1 Pac-Man va a 144 px/s y los fantasmas a 135 px/s (72 px/s en túnel, 90 px/s azules).
- [ ] Blinky sale de inmediato; Pinky al empezar, Inky tras 30 puntos y Clyde tras 60 (nivel 1); sin comer 4 s sale el siguiente.
- [ ] Los fantasmas invierten dirección en cada cambio dispersión/persecución (7 s / 20 s en nivel 1) y al comer píldora; en dispersión se van a su esquina.
- [ ] El modo azul dura 6000 ms en nivel 1 y parpadea en los últimos 2000 ms; un fantasma comido vuelve como ojos a la casa y sale de nuevo normal.
- [ ] La fruta aparece en (13, 17) a los 70 y 170 puntos, dura 10 s y vale 100 en nivel 1 (300 en nivel 2).
- [ ] Tocar un fantasma no azul pierde una vida tras 2000 ms de animación; los puntos comidos se conservan y todos vuelven a su posición inicial.
- [ ] Al superar 10000 puntos se gana una sola vida extra (HUD de vidas sube).
- [ ] Comer los 244 elementos pasa al nivel siguiente tras 2000 ms de parpadeo; el HUD muestra el nuevo nivel y el laberinto se rellena.
- [ ] Perder la última vida emite `onLives(0)` y luego `onGameOver` y abre el modal con el puntaje correcto.
- [ ] El HUD de React refleja puntaje, vidas (3 → 0) y nivel; sin eventos por frame.
- [ ] Pausa (botón y `P`) congela actores, temporizadores de modo, azul, fruta y fases; reanudar sin salto de tiempo.
- [ ] FIN y game over natural abren el modal con el puntaje correcto; teclear en el input (flechas y letras WASD) no mueve a Pac-Man.
- [ ] Guardar inserta en `scores` con `game_id = 'pac-man'`, nombre y puntaje; sin doble guardado.
- [ ] El puntaje aparece en `/games/pac-man` (top 10) y en una pestaña de `/salon`, sin reiniciar el servidor.
- [ ] "JUGAR DE NUEVO" empieza limpio (puntaje 0, 3 vidas, nivel 1, laberinto completo, posiciones iniciales, fase `ready`).
- [ ] Desmontar en juego cancela rAF y listeners; sin dos loops en StrictMode.
- [ ] Asteroids, Tetris, Arkanoid, Snake y Frogger sin regresión.
- [ ] Sin errores ni warnings de hydration en `/games/pac-man/jugar`.
- [ ] `CLAUDE.md` y `references/implemented-games.md` listan el nuevo juego.

---

## Decisions

- **Sí:** motor nuevo desde cero con reglas del arcade clásico; **No:** portar código externo (no existe en `references/`).
- **Sí:** laberinto literal de 28×31 en el spec; **No:** generarlo o dibujarlo a mano en implementación (se valida contando 240 + 4).
- **Sí:** todo dibujado con primitivas Canvas 2D; **No:** sprites ni imágenes (sin carga asíncrona, el loop arranca en `create`).
- **Sí:** IA clásica de objetivos por fantasma y ciclo dispersión/persecución (es la seña de identidad de esta variante); **No:** Cruise Elroy, zonas sin giro hacia arriba ni bugs de desbordamiento (complejidad sin valor para el leaderboard).
- **Sí:** decisión de giro de fantasmas en el centro de la celda actual; **No:** decisión anticipada de una celda (equivalente a efectos de juego y más simple).
- **Sí:** colisión por distancia < 10 px entre centros; **No:** igualdad de celda (evita que se crucen sin tocarse).
- **Sí:** `initialLives: 3` y `showLevel: true`; **No:** stats extra (el HUD de React ya cubre lo esencial).
- **Sí:** una vida extra a 10000 (fiel); **No:** vidas extra recurrentes.
- **Sí:** 100 % = 180 px/s y tablas por nivel fijadas aquí, ajustables solo editando el spec.
- **Sí:** puntos flotantes al comer fantasma/fruta (feedback del juego); **No:** textos "READY!"/"GAME OVER" en el canvas (sin overlays).
- **Sí:** `cat` ARCADE y color amarillo (Pac-Man); **Sí:** `.cover-pac-man` nueva basada en `.cover-glot`; **No:** reutilizar `cover-glot` (convención `cover-<id>`).
- **Sí:** `sort_order` 7 para no chocar con la propuesta pendiente de Missile Command (6).
- **No:** sonido, táctil, HiDPI, skins (specs/subagentes aparte).
- **Sí:** publicar al final (`published = false` hasta verificar).
- **Sí:** leaderboard reutiliza `scores`/`submitScore`; **No:** tablas o columnas nuevas.
- **No:** tests automatizados; verificación manual/Playwright.

---

## Risks

| Risk                                                                                   | Mitigation                                                                                                                  |
| -------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------- |
| Actores que se saltan el centro de celda a alta velocidad y atraviesan paredes.        | Sub-pasos de ≤ 2 px con detección de cruce del centro; `dt` capado a 50 ms.                                                  |
| Fantasmas atascados en la casa o en la puerta.                                         | Estados explícitos (`house`/`leaving`/`entering`/`eyes`) con ruta fija por la columna 13; verificar en paso 7.              |
| Errores en el mapa (fila más larga, punto de más) rompen túnel o conteo.               | `MAZE` literal copiado del spec; paso 2 verifica 28×31 y 240 + 4.                                                            |
| Emitir `onScore` por cada punto en el mismo frame satura React.                        | Acumular en el frame y emitir `onScore` una vez si cambió.                                                                  |
| Giros perdidos por pulsar justo después del cruce.                                     | `wantDir` persiste hasta aplicarse o reemplazarse.                                                                          |
| `dt` grande tras pausar o cambiar de pestaña.                                          | `lastTime` se reinicia al reanudar y tras blur; `dt` capado a 50 ms.                                                         |
| Letras WASD interfieren con el input del modal.                                        | Ignorar `input/textarea/select`; `preventDefault` solo con juego activo y sin pausa.                                         |
| Doble loop / listeners por StrictMode.                                                 | `destroy` idempotente con bandera `destroyed`; criterio de aceptación.                                                      |
| El id con guion requiere comillas en `ENGINES` y rutas de carpeta.                     | Clave `"pac-man"` entre comillas; carpeta `lib/games/pac-man/`; migración `add_game_pac_man`.                               |
| Next 16 difiere del conocimiento previo.                                               | Paso 1 consulta `node_modules/next/dist/docs/`.                                                                             |

---

## What is **not** in this spec

- Controles táctiles, gamepad virtual y móvil; HiDPI.
- Skins (classic/neon/retro).
- Sonido, música e intermedios animados.
- Cruise Elroy, zonas sin giro, cornering, pausa por punto y bugs del arcade original.
- Kill screen y tope de nivel.
- HUD nativo de texto dentro del canvas y overlays de pausa/ready/nivel/game over.
- Selector de dificultad o modos alternativos.
- Cambios de esquema Supabase o del contrato de motores.
- Tests automatizados.

Cada uno, si llega, va en su propio spec.

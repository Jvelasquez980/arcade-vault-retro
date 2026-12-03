# SPEC GJ-pac-man-02 — Juego real: PAC-MAN (variante: contrarreloj por mitades) (motor TS nuevo + canvas en React)

> **Status:** Propuesto
> **Depends on:** SPEC 05, SPEC 06, SPEC 07
> **Date:** 2026-12-03
> **Variant:** 02 de 2 — Pac-Man contrarreloj sin vidas: laberinto apaisado dividido en dos mitades que se rellenan al limpiarse, reloj de 120 s, fantasmas que se van sumando hasta 6, golpes que restan tiempo y racha multiplicadora por comer seguido.
> **Objective:** Crear un motor TypeScript de Pac-Man contrarreloj dibujado con primitivas, registrado en `ENGINES`, publicado en el catálogo y con leaderboard en `/games/pac-man` y `/salon`.

---

## Por qué existe este spec

Variante 02 de 2 de la game jam de Pac-Man. Toma la base de Pac-Man (laberinto, puntos, píldoras, fantasmas) y la convierte en una **carrera contra el reloj**: no hay vidas, la partida dura lo que dure el tiempo. El laberinto apaisado se divide en **mitad izquierda y derecha**; limpiar una mitad la rellena al momento, sube la **vuelta** (nivel/velocidad), da tiempo extra y hace aparecer una fruta en la otra mitad. Comer puntos sin pausas sube una **racha** que multiplica su valor. Tocar un fantasma **resta 10 s** en vez de una vida. Se distingue de la variante 01 (arcade fiel con laberinto 28×31, 3 vidas, IA de 4 fantasmas con dispersión/persecución): aquí el reto es **optimizar la ruta y la velocidad** bajo presión creciente.

**No hay código original que portar** ni assets: `references/started-games/` solo trae Asteroids, Tetris y Arkanoid, y `references/snake-assets/` es de Snake. El motor se escribe desde cero con el patrón `createX(canvas, events) → GameController` de SPEC 05/07 (referencia vigente: `lib/games/snake/engine.ts`) y se dibuja todo con formas, arcos y trazos. En `app/globals.css` existe `.cover-glot` (prototipo `gloton`); se crea `.cover-pac-man` en tonos magenta para seguir la convención `cover-<id>`.

Decisiones fijadas por el agente (no se reabren): `id` `pac-man`, título `PAC-MAN`, `cat` `ARCADE`, color `magenta`, `sort_order` **7** (siguiente libre: frogger = 5 implementado; 6 reservado por la propuesta `specs/game-jam/missile-command/`), dificultad 3, tags `CONTRARRELOJ` y `LABERINTO`, 1 jugador, teclado. Canvas **648×456** (27×19 celdas de 24 px). **Sin vidas** (sin `initialLives`), `showLevel: true` (nivel = vuelta) y stats extra `TIEMPO` y `RACHA`. Sin sonido, sin imágenes.

Reglas definidas por este spec: ver "Reglas del juego" en Data model. No se inventan reglas en implementación.

---

## Scope

**In:**

- Motor `lib/games/pac-man/engine.ts`: sin globals de módulo; exporta `pacManDef: GameEngineDef` con `createPacMan(canvas, events) → GameController`.
- Módulo `lib/games/pac-man/maze.ts`: `MAZE: readonly string[]` (las 19 filas literales de este spec), `parseMaze()` → rejilla tipada (`wall | dot | power | empty | door | pen`), `halfOf(col)` (`"L"` si `col < 13`, `"R"` si `col > 13`, `null` en la 13), `refillHalf(grid, half)`, `tileCenter(col, row)`, constantes `PAC_START`, `PEN_EXIT`, `FRUIT_CELL`.
- Módulo `lib/games/pac-man/rules.ts`: funciones puras de balance `speedMul(lap)`, `frightMs(lap)`, `streakMult(streak)`, `ghostTarget(i, pac)` y constantes (`START_TIME_MS`, `MAX_TIME_MS`, `HIT_PENALTY_MS`, etc.).
- Módulo `lib/games/pac-man/draw.ts`: `drawMaze` (paredes como contornos, mitad con tono distinto), `drawDots`, `drawPac`, `drawGhost`, `drawEyes`, `drawFruit`, `drawPopup` con primitivas Canvas 2D. Todos los colores salen de una constante `PALETTE` del motor (facilita el spec de skins posterior).
- Entrada `"pac-man"` en `lib/games/registry.ts`.
- Clase `.cover-pac-man` en `app/globals.css`: fondo `radial-gradient(circle at 50% 50%, #2a002a, #0a0a18)`, `::after` con Pac-Man amarillo con boca (como `.cover-glot`) y dos fantasmas magenta/cyan, `::before` con una línea vertical magenta discontinua centrada (las dos mitades).
- Migración `add_game_pac_man`: `insert` en `games` (`published = false`), luego `update` a `true` al verificar.
- Canvas lógico **648×456**.
- HUD de React: puntaje, **nivel** (= vuelta) y stats extra `time` ("TIEMPO", `int`, segundos restantes) y `mult` ("RACHA", `int`, multiplicador actual). Sin vidas.
- Sin HUD nativo de texto en el canvas; los únicos textos dibujados son los puntos flotantes al comer fantasma, fruta o limpiar mitad (parte del juego, no overlay).
- Controles: `←↑→↓` y `WASD` orientan a Pac-Man. `P` (pausa) la maneja React.
- Leaderboard: sin cambios de código; usa `submitScore` y `scores.game_id = 'pac-man'`.
- Actualizar `CLAUDE.md` (lista de motores y specs) y `references/implemented-games.md` (fila `pac-man`).

**Out of scope (para specs futuras):**

- Controles táctiles / gamepad virtual (`touch` en el def; lo añade `mobile-porter`), HiDPI.
- Skins (`skins.ts`; lo añade `skin-designer`).
- Sonido y música.
- Modo con vidas, dispersión/persecución y personalidades clásicas de fantasmas (son de la variante 01).
- Fantasmas dormidos que se despiertan en tren, bombas o más laberintos.
- Selector de duración o dificultad.
- Cambios de esquema Supabase y del contrato `GameEvents`.
- Tests automatizados (no hay runner).

---

## Data model

Fila de catálogo:

    insert into public.games
      (id, title, short, long, cat, color, cover, players_min, players_max, controls, tags, difficulty, sort_order, published)
    values
      ('pac-man', 'PAC-MAN', 'Come contra el reloj en un laberinto que se rellena.',
       'Guía a Pac-Man con las flechas o WASD y come todo lo que puedas en 120 segundos. Limpia una mitad del laberinto para rellenarla, ganar tiempo y subir de vuelta; comer sin pausas sube tu racha hasta x5. Cada 20 segundos se suma un fantasma y tocar uno te quita 10 segundos. Las píldoras los vuelven azules: encadena hasta 6400 puntos.',
       'ARCADE', 'magenta', 'cover-pac-man', 1, 1, '{keyboard}', '{CONTRARRELOJ,LABERINTO}', 3, 7, false);

Definición del motor:

    export const pacManDef: GameEngineDef = {
      width: 648, height: 456,
      showLevel: true,
      stats: [
        { key: "time", label: "TIEMPO", color: "magenta", format: "int" },
        { key: "mult", label: "RACHA", color: "yellow", format: "int" },
      ],
      create: createPacMan,
    };

Estado interno (dentro de `createPacMan`): `grid` (copia mutable de `parseMaze()`), `left: number` / `right: number` (elementos restantes por mitad), `pac { x, y, dir, wantDir, mouth, invulnMs }`, `ghosts: { id, x, y, dir, state: "pen" | "leaving" | "active" | "eyes" | "entering", frightened, releaseMs }[]` (hasta 6), `nextGhostMs`, `frightLeftMs`, `chain`, `streak`, `lastDotMs`, `mult`, `fruit { col, row, ms } | null`, `popups: { x, y, text, ms }[]`, `timeLeftMs`, `elapsedMs`, `lap`, `phase: "ready" | "play" | "hitFreeze"`, `phaseMs`, `score`, `paused`, `finished`, `lastTime`, `rafId`, `destroyed`.

Convenciones fijas (heredadas de SPEC 05):

- Eventos solo al cambiar el valor, nunca por frame: `onScore`, `onLevel` (vuelta), `onStat("time", s)` (solo cuando cambia `Math.ceil(timeLeftMs / 1000)`), `onStat("mult", m)`. Al iniciar/reiniciar se emiten `onScore(0)`, `onLevel(1)`, `onStat("time", 120)`, `onStat("mult", 1)`.
- Sin vidas: el motor nunca llama a `onLives`. Game over = tiempo agotado: `onStat("time", 0)` (oculta el stat, comportamiento esperado del contrato) y luego `onGameOver(score)`; el motor deja de actualizar y de reaccionar a teclas. El último frame queda en el canvas.
- Se ignoran `keydown/keyup` con target `input/textarea/select`; `preventDefault` en flechas solo con el juego activo y sin pausa. No se filtra `e.isTrusted`.
- Pausa/blur/destroy descartan `wantDir` pendiente; al reanudar se reinicia `lastTime`; `dt` capado a **50 ms**. El reloj de partida solo corre en fase `play` y sin pausa.
- `destroy()` idempotente y seguro en StrictMode; cancela rAF y listeners (`keydown`, `blur`). No hay recursos asíncronos: el loop arranca en `create`.
- Sin overlays de pausa, "READY!" ni game over dentro del canvas.

**Reglas del juego:**

- **Laberinto** (27 columnas × 19 filas, celda 24 px; fila 0 arriba; simétrico respecto a la columna 13). Leyenda: `#` pared, `.` punto, `o` píldora, `_` pasillo vacío, `-` puerta del corral (solo fantasmas), `G` corral (solo fantasmas):

      ###########################
      #o...........#...........o#
      #.###.######.#.######.###.#
      #.###.######.#.######.###.#
      #............_............#
      ###.#.###.#######.###.#.###
      ###.#.###.#######.###.#.###
      #.....###...._....###.....#
      #.###.###.###-###.###.###.#
      _.........#GGGGG#........._
      #.###.###.#######.###.###.#
      #.....###...._....###.....#
      ###.#.###.#######.###.#.###
      ###.#.###.#######.###.#.###
      #............_............#
      #.###.######.#.######.###.#
      #.###.######.#.######.###.#
      #o...........#...........o#
      ###########################

  206 puntos y 4 píldoras: cada mitad (columnas 0–12 y 14–26) tiene **103 puntos y 2 píldoras** (105 elementos). La columna 13 no tiene puntos. **Túnel** en la fila 9: salir por la columna 0 aparece en la 26 y viceversa; las celdas de las columnas 0–1 y 25–26 de la fila 9 son "zona de túnel". Sin callejones sin salida.
- **Movimiento:** los actores tienen posición en píxeles y se mueven por el centro de las celdas. El avance de cada frame se divide en sub-pasos de **≤ 2 px**; al alcanzar o cruzar el centro de una celda se decide el giro.
- **Velocidades** (px/s, multiplicadas por `speedMul(lap) = min(1 + 0.06 × (lap − 1), 1.6)`): Pac-Man **168**; fantasma **150**; fantasma azul **96**; fantasma en túnel 50 % de su velocidad. Ojos **360** fijo.
- **Pac-Man:** empieza en el centro de la celda (13, 14) mirando a la izquierda. La última dirección pulsada queda en `wantDir` hasta aplicarse o ser reemplazada. Invertir el sentido se aplica al instante; en el centro de una celda gira a `wantDir` si es transitable, si no sigue recto, y si tampoco puede se detiene (boca cerrada). No entra en `#`, `-` ni `G`. Boca con ciclo de **180 ms** mientras se mueve.
- **Reloj:** empieza en **120 000 ms**, máximo **180 000 ms** (lo que exceda se pierde). Corre solo en fase `play`. Al llegar a 0 → game over.
- **Racha:** al comer un punto, si han pasado **≤ 400 ms** desde el anterior, `streak + 1`; si no, `streak = 1`. Si pasan más de 400 ms sin comer, `streak = 0` y `mult = 1`. `mult = streakMult(streak) = min(1 + Math.floor(streak / 10), 5)`. `onStat("mult", mult)` al cambiar.
- **Puntuación:**
  - Punto: **10 × mult**. Píldora: **50** (sin multiplicador; no cuenta para la racha ni la rompe).
  - Fantasma azul comido: **200, 400, 800, 1600, 3200, 6400** según la cadena de esa píldora.
  - Mitad limpiada: **500 × lap** (lap antes de subir).
  - Fruta: **300 × lap**.
- **Mitad limpiada** (sus 105 elementos comidos): suma el bonus, `timeLeftMs + 8000`, `lap + 1`, `onLevel(lap)`, la mitad se **rellena al instante** (103 puntos + 2 píldoras), aparece una fruta en la otra mitad (izquierda (6, 9), derecha (20, 9)) y se dibuja "+500×lap" **1500 ms** en el centro de la mitad limpiada. Solo una fruta a la vez (una nueva reemplaza a la anterior).
- **Fruta:** dura **8000 ms**; se come con Pac-Man a < **12 px**: puntos y `timeLeftMs + 5000`. Se dibuja como cereza (círculos rojos y trazo verde).
- **Fantasmas** (hasta 6; colores por índice `#ff0000`, `#ffb8ff`, `#00ffff`, `#ffb852`, `#a64dff`, `#39ff14`):
  - Empiezan 2 en el corral (13, 9) y (12, 9); el 0 sale al acabar `ready` y el 1 **1000 ms** después. Cada **20 000 ms** de reloj consumido (`elapsedMs` en fase `play`) aparece uno nuevo en (13, 9) y sale al instante, hasta 6.
  - Salida: suben por la columna 13 atravesando la puerta (13, 8) hasta (13, 7) y pasan a `active` mirando a la izquierda (índices pares) o derecha (impares).
  - En cada centro de celda eligen entre las direcciones transitables no inversas la de **menor distancia euclídea al cuadrado** al objetivo (`ghostTarget`): índices pares → celda de Pac-Man; impares → 4 celdas por delante de Pac-Man en su dirección. En cruces con 3 o más salidas, con probabilidad **0.2** eligen al azar entre las válidas. Empate en el orden arriba, izquierda, abajo, derecha. Sin dispersión.
- **Píldora:** los fantasmas `active` pasan a azul `frightMs(lap) = max(2000, 5000 − 500 × (lap − 1))` ms e invierten dirección; los de `pen`/`leaving` no. En azul eligen al azar entre direcciones válidas no inversas. Parpadean azul/blanco cada **200 ms** el último **1000 ms**. Otra píldora reinicia temporizador y cadena.
- **Comer fantasma** (azul, distancia < **12 px**): puntos de la cadena, valor dibujado **1000 ms** en su posición (sin congelar), el fantasma pasa a `eyes`, va a (13, 7), baja por la puerta a (13, 9), revive y sale de nuevo normal.
- **Golpe** (fantasma no azul a < **12 px** y `invulnMs = 0`): `timeLeftMs − 10000` (si queda ≤ 0 → game over inmediato), `streak = 0`, `mult = 1`, fase `hitFreeze` de **600 ms** (todo quieto, reloj parado). Después Pac-Man vuelve a (13, 14) mirando a la izquierda con `invulnMs = 2000` (parpadea cada 100 ms, atraviesa fantasmas sin efecto) y el fantasma que golpeó pasa a `eyes`. Los puntos comidos y la vuelta se conservan.
- **Inicio de partida:** fase `ready` de **1500 ms** (todo quieto, reloj parado).
- **Dibujo:** fondo `#000`; paredes como contornos de 2 px: mitad izquierda `#ff2bd6`, mitad derecha `#00f5ff`, columna 13 `#ffffff` al 40 %; puerta `#ffb8ff`. Puntos `#ffe600` (cuadrado de 4 px), píldoras círculos de 8 px que parpadean cada 250 ms. Pac-Man círculo `#ffff00` de 11 px de radio con boca en cuña (máx. 45°). Fantasmas de 22×22 px con base ondulada y ojos blancos con pupila mirando a `dir`; azul `#2121ff` y parpadeo `#ffffff`. Puntos flotantes `#ffffff`, fuente monoespaciada 12 px.

---

## Implementation plan

1. Leer `node_modules/next/dist/docs/01-app/` según `AGENTS.md` y `lib/games/snake/engine.ts` (patrón vigente). Crear `.cover-pac-man` en `app/globals.css`. Aplicar migración `add_game_pac_man` con `published = false` (`mcp__supabase__apply_migration`) y registrarla en la tabla de `references/production/prod-setup.md`. Verificar: `execute_sql` `select * from games where id = 'pac-man'` muestra la fila con `sort_order` 7; `npm run build`.
2. Crear `lib/games/pac-man/maze.ts`. Verificar: `npm run lint`; `parseMaze()` da 27×19, 103 puntos + 2 píldoras por mitad y ninguno en la columna 13.
3. Crear `lib/games/pac-man/rules.ts`. Verificar: `npm run lint`; `speedMul(1) = 1`, `speedMul(20) = 1.6`, `frightMs(1) = 5000`, `frightMs(8) = 2000`, `streakMult(9) = 1`, `streakMult(10) = 2`, `streakMult(60) = 5`.
4. Crear `lib/games/pac-man/draw.ts`. Verificar: `npm run lint`.
5. Crear `lib/games/pac-man/engine.ts` y exportar `pacManDef`. Verificar: `npm run lint` y `npm run build`.
6. Registrar `"pac-man"` en `lib/games/registry.ts`. Verificar: `/games/pac-man/jugar` carga el canvas (con `published = false` la ficha da 404; probar `/jugar`).
7. Verificación en navegador (Playwright o manual): giros con buffer, túnel, racha hasta ×2+, limpiar una mitad (relleno, +8 s, vuelta 2, fruta en la otra mitad), píldora y cadena, golpe (−10 s e invulnerabilidad), aparición del 3.er fantasma a los 20 s, agotar el tiempo, pausa (botón y `P`), FIN, guardar puntaje, "JUGAR DE NUEVO", consola limpia.
8. `update games set published = true where id = 'pac-man'`. Verificar: tarjeta en `/games` y home, ficha, puntaje en top 10 y pestaña en `/salon`. Borrar filas de prueba de `scores`; `get_advisors` sin advertencias nuevas.
9. Actualizar `CLAUDE.md` y `references/implemented-games.md`; `npm run lint` y `npm run build`.

---

## Acceptance criteria

- [ ] `npm run lint` y `npm run build` terminan sin errores.
- [ ] `games` contiene `pac-man` con `published = true` y los metadatos del spec (`sort_order` 7); `get_advisors` sin nuevas advertencias.
- [ ] La tarjeta (con `.cover-pac-man`), la ficha `/games/pac-man` y el home muestran el juego desde la BD (1 jugador, teclado, tags `CONTRARRELOJ`/`LABERINTO`, dificultad 3, color magenta, categoría ARCADE).
- [ ] `/games/pac-man/jugar` muestra el canvas 648×456 sin desborde a 375 px y 1280 px.
- [ ] El laberinto coincide con el mapa del spec: 103 puntos + 2 píldoras por mitad, paredes magenta/cyan por mitad y túnel en la fila 9.
- [ ] `←↑→↓` y `WASD` mueven a Pac-Man; una dirección pulsada antes de un cruce se aplica al llegar; invertir es inmediato; las flechas no hacen scroll.
- [ ] Pac-Man nunca atraviesa paredes, puerta ni corral.
- [ ] El HUD muestra TIEMPO 120 al empezar y baja de 1 en 1 solo durante el juego (no en `ready`, golpe ni pausa).
- [ ] Comer 10 puntos seguidos (≤ 400 ms entre ellos) sube RACHA a 2 y los puntos valen 20; parar más de 400 ms la devuelve a 1; el tope es 5.
- [ ] Limpiar una mitad suma 500 × vuelta, +8 s, sube el nivel del HUD, rellena esa mitad y hace aparecer una fruta en la otra (300 × vuelta y +5 s, 8 s de duración).
- [ ] El reloj nunca supera 180 s.
- [ ] Empiezan 2 fantasmas; a los 20 s de juego aparece el 3.º y así hasta 6.
- [ ] Píldora = 50; fantasmas comidos en una misma píldora suman 200, 400, 800, 1600, 3200, 6400; el modo azul dura 5000 ms en vuelta 1.
- [ ] Tocar un fantasma no azul resta 10 s, pone RACHA en 1, devuelve a Pac-Man a (13, 14) con 2 s de invulnerabilidad parpadeando y no quita puntos ni vuelta.
- [ ] Con vuelta 2 las velocidades son ×1.06 (Pac-Man 178.08 px/s).
- [ ] Al llegar el tiempo a 0 (por reloj o por golpe) se emite `onGameOver` y se abre el modal con el puntaje correcto; nunca se emite `onLives`.
- [ ] El HUD de React refleja puntaje, nivel (vuelta), TIEMPO y RACHA; sin eventos por frame.
- [ ] Pausa (botón y `P`) congela actores, reloj, racha, azul, fruta y fases; reanudar sin salto de tiempo ni rotura de racha.
- [ ] FIN y game over natural abren el modal con el puntaje correcto; teclear en el input (flechas y letras WASD) no mueve a Pac-Man.
- [ ] Guardar inserta en `scores` con `game_id = 'pac-man'`, nombre y puntaje; sin doble guardado.
- [ ] El puntaje aparece en `/games/pac-man` (top 10) y en una pestaña de `/salon`, sin reiniciar el servidor.
- [ ] "JUGAR DE NUEVO" empieza limpio (puntaje 0, vuelta 1, TIEMPO 120, RACHA 1, 2 fantasmas, laberinto completo, fase `ready`).
- [ ] Desmontar en juego cancela rAF y listeners; sin dos loops en StrictMode.
- [ ] Asteroids, Tetris, Arkanoid, Snake y Frogger sin regresión.
- [ ] Sin errores ni warnings de hydration en `/games/pac-man/jugar`.
- [ ] `CLAUDE.md` y `references/implemented-games.md` listan el nuevo juego.

---

## Decisions

- **Sí:** motor nuevo desde cero; **No:** portar código externo (no existe en `references/`).
- **Sí:** contrarreloj sin vidas (seña de esta variante); **No:** `initialLives` (el HUD no muestra vidas y no hay `onLives`).
- **Sí:** golpe = −10 s con invulnerabilidad de 2 s; **No:** muerte instantánea (rompería el ritmo de carrera).
- **Sí:** laberinto apaisado propio de 27×19, literal en el spec y validado (simétrico, conexo, sin callejones); **No:** reutilizar el laberinto arcade 28×31 (no encaja con mitades ni con el canvas apaisado).
- **Sí:** mitades que se rellenan al limpiarse, con vuelta como nivel (`showLevel: true`); **No:** fin de nivel con todo el laberinto (no hay pausas entre niveles).
- **Sí:** racha ×1–×5 por comer seguido (premia rutas limpias); **No:** multiplicador sobre píldoras o fantasmas.
- **Sí:** stats `TIEMPO` (segundos enteros, `int`) y `RACHA`; **No:** `format: "seconds"` (emitiría 10 eventos/s).
- **Sí:** fantasmas que se suman cada 20 s hasta 6 con IA simple (perseguir/emboscar + 20 % aleatorio); **No:** dispersión/persecución ni personalidades clásicas (son de la variante 01).
- **Sí:** colisión por distancia < 12 px entre centros; **No:** igualdad de celda.
- **Sí:** tope de reloj 180 s y valores de balance fijados aquí, ajustables solo editando el spec.
- **Sí:** puntos flotantes como feedback; **No:** textos "READY!"/"GAME OVER" en el canvas (sin overlays).
- **Sí:** `cat` ARCADE y color magenta (distingue de la variante clásica y de Arkanoid amarillo); **Sí:** `.cover-pac-man` nueva; **No:** reutilizar `cover-glot`.
- **Sí:** `sort_order` 7 para no chocar con la propuesta pendiente de Missile Command (6).
- **No:** sonido, táctil, HiDPI, skins (specs/subagentes aparte).
- **Sí:** publicar al final (`published = false` hasta verificar).
- **Sí:** leaderboard reutiliza `scores`/`submitScore`; **No:** tablas o columnas nuevas.
- **No:** tests automatizados; verificación manual/Playwright.

---

## Risks

| Risk                                                                                     | Mitigation                                                                                                       |
| ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| Actores que se saltan el centro de celda a velocidad alta (×1.6) y atraviesan paredes.   | Sub-pasos de ≤ 2 px con detección de cruce del centro; `dt` capado a 50 ms.                                       |
| Con 6 fantasmas persiguiendo la celda de Pac-Man se forman "trenes" injugables.          | Mitad de los fantasmas emboscan (4 celdas por delante) y 20 % de elección aleatoria en cruces; verificar paso 7. |
| Rellenar la mitad con Pac-Man dentro le da puntos sin moverse o rompe el conteo.         | El relleno solo recarga celdas; se comen al pasar por su centro, como cualquier punto; contadores por mitad.      |
| Emitir `onStat("time")` por frame satura React.                                          | Emitir solo cuando cambia `Math.ceil(timeLeftMs / 1000)`.                                                         |
| Pausa o blur rompen la racha por el tiempo transcurrido.                                 | La racha mide tiempo de juego (`dt` del loop), no `performance.now()`; el reloj no corre en pausa.               |
| `dt` grande tras pausar o cambiar de pestaña.                                            | `lastTime` se reinicia al reanudar y tras blur; `dt` capado a 50 ms.                                              |
| Letras WASD interfieren con el input del modal.                                          | Ignorar `input/textarea/select`; `preventDefault` solo con juego activo y sin pausa.                              |
| Doble loop / listeners por StrictMode.                                                   | `destroy` idempotente con bandera `destroyed`; criterio de aceptación.                                           |
| El id con guion requiere comillas en `ENGINES` y rutas de carpeta.                       | Clave `"pac-man"` entre comillas; carpeta `lib/games/pac-man/`; migración `add_game_pac_man`.                    |
| Next 16 difiere del conocimiento previo.                                                 | Paso 1 consulta `node_modules/next/dist/docs/`.                                                                  |

---

## What is **not** in this spec

- Controles táctiles, gamepad virtual y móvil; HiDPI.
- Skins (classic/neon/retro).
- Sonido y música.
- Vidas, dispersión/persecución y personalidades clásicas de fantasmas.
- Fantasmas dormidos en tren, bombas, varios laberintos.
- HUD nativo de texto dentro del canvas y overlays de pausa/ready/game over.
- Selector de duración o dificultad.
- Cambios de esquema Supabase o del contrato de motores.
- Tests automatizados.

Cada uno, si llega, va en su propio spec.

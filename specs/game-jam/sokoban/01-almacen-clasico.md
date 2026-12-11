# SPEC GJ-sokoban-01 — Juego real: SOKOBAN (variante: almacén clásico) (motor TS nuevo + canvas en React)

> **Status:** Propuesto
> **Depends on:** SPEC 05, SPEC 06, SPEC 07
> **Date:** 2026-12-11
> **Variant:** 01 de 2 — Sokoban clásico fiel: 8 niveles fijos diseñados a mano en el spec, 3 vidas que se gastan al reiniciar un nivel, deshacer ilimitado y puntaje por eficiencia contra el par de pasos de cada nivel.
> **Objective:** Crear un motor TypeScript de Sokoban (variante almacén clásico) dibujado con primitivas, registrado en `ENGINES`, publicado en el catálogo y con leaderboard en `/games/sokoban` y `/salon`.

---

## Por qué existe este spec

Variante 01 de 2 de la game jam de Sokoban. Es el puzle clásico: empujar cajas (nunca tirar de ellas) hasta cubrir todas las metas, recorriendo una **campaña fija de 8 niveles** literales en este spec. Para que el puntaje sea competible (el problema señalado en `references/game-suggestions-todo.md`), cada nivel tiene un **par** (mínimo de pasos, calculado por BFS al redactar el spec) y se premia acercarse a él; reiniciar un nivel cuesta una **vida**, así que la partida tiene un game over claro. Se distingue de la variante 02 (contrarreloj con salas procedurales infinitas, sin vidas, puntaje por velocidad).

**No hay código original que portar** ni assets: `references/started-games/` solo trae Asteroids, Tetris y Arkanoid, y `references/snake-assets/` es de Snake. El motor se escribe desde cero con el patrón `createX(canvas, events) → GameController` de SPEC 05/07 (referencia vigente: `lib/games/snake/engine.ts`) y se dibuja todo con rectángulos, círculos y gradientes. No existe clase cover para este juego en `app/globals.css`; se crea `.cover-sokoban`.

Decisiones fijadas por el agente (no se reabren): `id` `sokoban`, título `SOKOBAN`, `cat` `PUZZLE`, color `yellow`, `sort_order` **7** (siguiente libre: frogger = 5 y el 6 lo reservan las variantes propuestas de `missile-command`), dificultad 3, tags `CLÁSICO` y `CAJAS`, 1 jugador, teclado. Canvas **576×480**, rejilla de **12 columnas × 10 filas de 48 px**. **3 vidas**, **nivel** visible (1–8), stats extra `PASOS` y `PAR`. Movimiento **instantáneo** de una celda por pulsación (sin animación intermedia). Sin sonido, sin imágenes.

Reglas definidas por este spec: ver "Reglas del juego" en Data model. Los 8 mapas son literales y se verificaron resolubles con BFS (pasos mínimos = par); no se editan en implementación.

---

## Scope

**In:**

- Motor `lib/games/sokoban/engine.ts`: sin globals de módulo; exporta `sokobanDef: GameEngineDef` con `createSokoban(canvas, events) → GameController`.
- Módulo `lib/games/sokoban/levels.ts`: `LEVELS: { map: string[]; par: number }[]` con los 8 niveles literales de este spec y `parseLevel(map) → { w, h, walls: Set<number>, goals: Set<number>, boxes: number[], player: number }` (celdas indexadas `y * w + x`). Función pura, sin estado.
- Módulo `lib/games/sokoban/draw.ts`: `drawBackground`, `drawFloor`, `drawWall`, `drawGoal`, `drawBox`, `drawPlayer` con primitivas Canvas 2D. Todos los colores salen de una constante `PALETTE` del motor (facilita el spec de skins posterior).
- Entrada `sokoban` en `lib/games/registry.ts`.
- Clase `.cover-sokoban` en `app/globals.css`: fondo `linear-gradient(180deg,#14121f,#0a0a18)` con rejilla tenue (`repeating-linear-gradient` cada 24 px, `rgba(255,255,255,0.04)`) y `::after` con una caja `#b8741a` de 36 px con aspa `#7a4a0e`, un anillo de meta `var(--yellow)` y un círculo jugador `var(--cyan)`, con `drop-shadow` amarillo.
- Migración `add_game_sokoban`: `insert` en `games` (`published = false`), luego `update` a `true` al verificar.
- Canvas lógico **576×480**.
- HUD de React: puntaje, **3 vidas**, **nivel**, stats extra `moves` ("PASOS", `int`) y `par` ("PAR", `int`).
- Sin HUD nativo de texto en el canvas: solo almacén, cajas, metas y jugador.
- Controles: `←↑→↓` y `WASD` mueven; `Z` o `Backspace` deshacen; `R` reinicia el nivel (cuesta 1 vida). `P` (pausa) la maneja React.
- Leaderboard: sin cambios de código; usa `submitScore` y `scores.game_id = 'sokoban'`.
- Actualizar `CLAUDE.md` (lista de motores y specs) y `references/implemented-games.md` (fila `sokoban`).

**Out of scope (para specs futuras):**

- Controles táctiles / gamepad virtual (`touch` en el def; lo añade `mobile-porter`), mouse, HiDPI.
- Skins (`skins.ts`; lo añade `skin-designer`).
- Sonido y música.
- Selector de nivel, guardado de progreso, editor de niveles, más de 8 niveles.
- Detección automática de bloqueos (deadlocks), pistas o solucionador.
- Animación suave entre celdas.
- Cambios de esquema Supabase y del contrato `GameEvents`.
- Tests automatizados (no hay runner).

---

## Data model

Fila de catálogo:

    insert into public.games
      (id, title, short, long, cat, color, cover, players_min, players_max, controls, tags, difficulty, sort_order, published)
    values
      ('sokoban', 'SOKOBAN', 'Empuja las cajas hasta las metas.',
       'Mueve al operario con las flechas o WASD y empuja cada caja hasta una meta; solo puedes empujar, nunca tirar. Supera los 8 almacenes con los menos pasos posibles: acercarte al par da puntos extra. Z deshace un paso y R reinicia el nivel a costa de una vida; sin vidas, se acaba el turno.',
       'PUZZLE', 'yellow', 'cover-sokoban', 1, 1, '{keyboard}', '{CLÁSICO,CAJAS}', 3, 7, false);

Definición del motor:

    export const sokobanDef: GameEngineDef = {
      width: 576, height: 480,
      initialLives: 3,
      showLevel: true,
      stats: [
        { key: "moves", label: "PASOS", color: "cyan", format: "int" },
        { key: "par", label: "PAR", color: "yellow", format: "int" },
      ],
      create: createSokoban,
    };

Estado interno (dentro de `createSokoban`): `levelIndex` (0–7), `level` (resultado de `parseLevel`), `boxes: number[]`, `player: number`, `history: { player: number; boxes: number[] }[]`, `moves`, `lives`, `score`, `lastMoveAt`, `transitionMs` (0 = sin transición), `paused`, `finished`, `lastTime`, `rafId`, `destroyed`.

Convenciones fijas (heredadas de SPEC 05):

- Eventos solo al cambiar el valor, nunca por frame: `onScore`, `onLives`, `onLevel`, `onStat("moves", n)`, `onStat("par", n)`. Al iniciar/reiniciar la partida se emiten `onScore(0)`, `onLives(3)`, `onLevel(1)`, `onStat("moves", 0)`, `onStat("par", 9)`. Al empezar cada nivel: `onLevel(n)`, `onStat("moves", 0)`, `onStat("par", par)`. Valor 0 oculta el stat (contrato de `onStat`); esperado al empezar un nivel.
- Game over: `onLives(0)` y luego `onGameOver(score)`; el motor deja de actualizar y de reaccionar a teclas. El último frame queda en el canvas.
- Victoria (nivel 8 resuelto): `onGameOver(score)` sin cambiar vidas; mismo comportamiento de parada.
- Se ignoran `keydown` con target `input/textarea/select`; `preventDefault` en flechas y `Backspace` solo con el juego activo y sin pausa.
- Pausa/blur/destroy: no hay teclas mantenidas que limpiar; al reanudar se reinicia `lastTime`; `dt` capado a **50 ms**.
- `destroy()` idempotente y seguro en StrictMode; cancela rAF y listeners (`keydown`, `blur`). No hay recursos asíncronos: el loop arranca en `create`.
- Sin overlays de pausa ni game over dentro del canvas.

**Reglas del juego:**

- **Rejilla:** 12×10 celdas de 48 px. Cada nivel se centra con desplazamiento `ox = floor((12 − w) / 2)`, `oy = floor((10 − h) / 2)` celdas. Las celdas fuera del mapa son fondo.
- **Notación de mapas:** `#` muro, espacio suelo, `.` meta, `$` caja, `*` caja sobre meta, `@` jugador, `+` jugador sobre meta.
- **Niveles** (literales; `par` = pasos mínimos verificados por BFS):

  Nivel 1 (8×7, 1 caja, par **9**):

        ########
        #      #
        #  # $ #
        #    # #
        #      #
        # # @ .#
        ########

  Nivel 2 (8×7, 2 cajas, par **16**):

        ########
        #      #
        # . $ .#
        #     ##
        #    $ #
        ###  #@#
        ########

  Nivel 3 (9×8, 2 cajas, par **23**):

        #########
        #   @ # #
        #   #   #
        #     $ #
        #   #  .#
        # $ # . #
        ##     ##
        #########

  Nivel 4 (10×8, 3 cajas, par **24**):

        ##########
        #   ## @ #
        #  . $$$ #
        #   #   .#
        #  #     #
        #      # #
        #.#  ##  #
        ##########

  Nivel 5 (10×8, 3 cajas, par **26**):

        ##########
        ##   #  ##
        # # #  # #
        #     #  #
        # #      #
        #  . $#$ #
        # $  @. .#
        ##########

  Nivel 6 (11×9, 3 cajas, par **31**):

        ###########
        #   #.    #
        # .       #
        # #       #
        # . $    ##
        #   # $ ###
        # ##    $ #
        ####  #  @#
        ###########

  Nivel 7 (11×9, 4 cajas, par **27**):

        ###########
        # .  #   ##
        # $  # # ##
        ## # #  ###
        #  #@$    #
        #   # # $##
        #.  $ #.  #
        # #    .  #
        ###########

  Nivel 8 (11×9, 4 cajas, par **39**):

        ###########
        # ##   @ ##
        #   #$  # #
        ## .    #.#
        #   $### .#
        #.       $#
        ##   $    #
        #       ###
        ###########

- **Movimiento:** cada `keydown` de dirección (incluidos los de auto-repetición del teclado) intenta mover una celda si han pasado **≥ 90 ms** desde el último movimiento (`lastMoveAt`). Destino muro → no pasa nada (no cuenta paso). Destino caja → se empuja si la celda siguiente en esa dirección es suelo o meta sin caja; si no, no pasa nada. Nunca se empujan dos cajas a la vez ni se tira de ellas.
- **Pasos:** cada movimiento válido (con o sin empuje) guarda el estado previo en `history`, suma `moves += 1` y emite `onStat("moves", moves)`.
- **Deshacer** (`Z` o `Backspace`, ignora `e.repeat`): si `history` no está vacío, restaura el último estado (jugador y cajas) y **suma** `moves += 1` (deshacer no devuelve pasos). Historial ilimitado dentro del nivel; se vacía al empezar o reiniciar nivel.
- **Reiniciar nivel** (`R`, ignora `e.repeat`): `lives −= 1` → `onLives(lives)`. Si `lives` llega a 0 → game over (`onLives(0)` y luego `onGameOver(score)`). Si no, el nivel vuelve a su mapa inicial con `moves = 0` e historial vacío. El puntaje acumulado se conserva.
- **Nivel resuelto:** cuando todas las cajas están sobre metas, se suma `300 × n + max(0, 3 × par − moves) × 10` (n = número de nivel 1–8) → `onScore`. Ejemplo: nivel 1 en 9 pasos = 300 + 180 = **480**; en 27 o más pasos = **300**.
- **Transición:** tras resolver, `transitionMs = 600`; durante ese tiempo se ignoran todas las teclas de juego y las cajas parpadean (3 destellos blancos). Al terminar se carga el nivel siguiente (eventos de inicio de nivel). La pausa congela la transición.
- **Victoria:** al resolver el nivel 8 se suma además **1000 × vidas restantes** y, tras la transición de 600 ms, `onGameOver(score)`.
- **Puntaje máximo teórico:** 10 800 (niveles) + 3 900 (eficiencia al par) + 3 000 (vidas) = **17 700**.
- **Dibujo:** fondo `#0a0a18`; suelo `#14121f` con borde de celda `rgba(255,255,255,0.04)`; muro `#2b2540` con bisel superior `#5a4a8a` de 4 px; meta: anillo `#ffe600` de radio 10 px y 3 px de grosor; caja: cuadrado de 38 px `#b8741a` con aspa y marco `#7a4a0e`; caja sobre meta: relleno `#ffe600` con `shadowBlur` 12 `#ffe600`; jugador: círculo de radio 16 px `#00f5ff` con dos ojos `#0a0a18` orientados a la última dirección.

---

## Implementation plan

1. Leer `node_modules/next/dist/docs/01-app/` según `AGENTS.md` y `lib/games/snake/engine.ts` (patrón vigente). Crear `.cover-sokoban` en `app/globals.css`. Aplicar migración `add_game_sokoban` con `published = false` (`mcp__supabase__apply_migration`) y registrarla en la tabla de `references/production/prod-setup.md`. Verificar: `execute_sql` `select * from games where id = 'sokoban'` muestra la fila; `npm run build`.
2. Crear `lib/games/sokoban/levels.ts` con los 8 mapas literales y `parseLevel`. Verificar: `npm run lint`; cada nivel tiene tantas cajas como metas (1, 2, 2, 3, 3, 3, 4, 4) y exactamente un jugador.
3. Crear `lib/games/sokoban/draw.ts`. Verificar: `npm run lint`.
4. Crear `lib/games/sokoban/engine.ts` y exportar `sokobanDef`. Verificar: `npm run lint` y `npm run build`.
5. Registrar `sokoban` en `lib/games/registry.ts`. Verificar: `/games/sokoban/jugar` carga el canvas (con `published = false` la ficha da 404; probar `/jugar`).
6. Verificación en navegador (Playwright o manual): resolver el nivel 1 en 9 pasos (480 puntos), empujar contra muro y contra otra caja (no se mueve), deshacer (PASOS sube), reiniciar con `R` (vida −1), perder las 3 vidas con `R`, completar los 8 niveles (bonus de vidas y modal), pausa (botón y `P`) durante una transición, FIN, guardar puntaje, "JUGAR DE NUEVO", consola limpia.
7. `update games set published = true where id = 'sokoban'`. Verificar: tarjeta en `/games` y home, ficha, puntaje en top 10 y pestaña en `/salon`. Borrar filas de prueba de `scores`; `get_advisors` sin advertencias nuevas.
8. Actualizar `CLAUDE.md` y `references/implemented-games.md`; `npm run lint` y `npm run build`.

---

## Acceptance criteria

- [ ] `npm run lint` y `npm run build` terminan sin errores.
- [ ] `games` contiene `sokoban` con `published = true` y los metadatos del spec (`sort_order` 7); `get_advisors` sin nuevas advertencias.
- [ ] La tarjeta (con `.cover-sokoban`), la ficha `/games/sokoban` y el home muestran el juego desde la BD (1 jugador, teclado, tags `CLÁSICO`/`CAJAS`, dificultad 3, color amarillo, categoría PUZZLE).
- [ ] `/games/sokoban/jugar` muestra el canvas 6:5 sin desborde a 375 px y 1280 px.
- [ ] `←↑→↓` y `WASD` mueven una celda por pulsación; mantener pulsado repite como máximo un paso cada 90 ms; las flechas y `Backspace` no hacen scroll ni navegan.
- [ ] Empujar una caja contra un muro u otra caja no la mueve ni suma paso; no se puede tirar de una caja.
- [ ] Cada paso válido suma 1 a PASOS; `Z`/`Backspace` deshacen el último paso y también suman 1 a PASOS.
- [ ] `R` reinicia el nivel actual, resta 1 vida y pone PASOS a 0 conservando el puntaje; con 1 vida, `R` emite `onLives(0)` y luego `onGameOver`.
- [ ] Resolver el nivel n suma `300 × n + max(0, 3 × par − pasos) × 10` (nivel 1 en 9 pasos = 480) y carga el siguiente tras 600 ms con parpadeo de cajas; las teclas se ignoran durante la transición.
- [ ] El HUD muestra NIVEL 1–8, PAR del nivel (9, 16, 23, 24, 26, 31, 27, 39) y PASOS; sin eventos por frame.
- [ ] Resolver el nivel 8 suma 1000 × vidas restantes y abre el modal de puntaje sin cambiar las vidas.
- [ ] Los 8 niveles se dibujan centrados en la rejilla 12×10 y son resolubles en su par.
- [ ] Pausa (botón y `P`) congela el juego y la transición; reanudar sin salto.
- [ ] FIN y game over natural abren el modal con el puntaje correcto; teclear en el input (flechas, `WASD`, `Z`, `R`, `Backspace`) no mueve ni reinicia.
- [ ] Guardar inserta en `scores` con `game_id = 'sokoban'`, nombre y puntaje; sin doble guardado.
- [ ] El puntaje aparece en `/games/sokoban` (top 10) y en una pestaña de `/salon`, sin reiniciar el servidor.
- [ ] "JUGAR DE NUEVO" empieza limpio (puntaje 0, 3 vidas, nivel 1, PAR 9, historial vacío).
- [ ] Desmontar en juego cancela rAF y listeners; sin dos loops en StrictMode.
- [ ] Asteroids, Tetris, Arkanoid, Snake y Frogger sin regresión.
- [ ] Sin errores ni warnings de hydration en `/games/sokoban/jugar`.
- [ ] `CLAUDE.md` y `references/implemented-games.md` listan el nuevo juego.

---

## Decisions

- **Sí:** motor nuevo desde cero con reglas clásicas de Sokoban; **No:** portar código externo (no existe en `references/`).
- **Sí:** 8 niveles originales literales en el spec, verificados por BFS; **No:** copiar colecciones de niveles de terceros (licencias) ni generarlos en tiempo de ejecución (eso es la variante 02).
- **Sí:** par por nivel y bonus `max(0, 3 × par − pasos) × 10`; convierte un puzle sin puntaje natural en un leaderboard competible.
- **Sí:** 3 vidas gastadas por `R`; dan un game over claro y castigan los atascos. **No:** perder vidas por tiempo ni por bloqueos detectados.
- **Sí:** deshacer ilimitado que cuenta como paso; evita reinicios frustrantes sin regalar eficiencia.
- **Sí:** bonus 1000 por vida al terminar; premia completar la campaña sin reinicios.
- **Sí:** movimiento instantáneo con repetición limitada a 90 ms; **No:** animación entre celdas (fuera de alcance).
- **Sí:** stats `PASOS` y `PAR` en el HUD de React; **No:** HUD nativo en el canvas.
- **Sí:** canvas 576×480 (12×10 de 48 px), cabe el nivel más grande (11×9) con margen.
- **Sí:** `cat` PUZZLE y color amarillo (cajas/metas); **Sí:** `.cover-sokoban` nueva.
- **No:** sonido, táctil, mouse, HiDPI, skins (specs/subagentes aparte).
- **Sí:** publicar al final (`published = false` hasta verificar).
- **Sí:** leaderboard reutiliza `scores`/`submitScore`; **No:** tablas o columnas nuevas.
- **No:** tests automatizados; verificación manual/Playwright.

---

## Risks

| Risk                                                                                  | Mitigation                                                                                                     |
| ------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- |
| Un mapa mal copiado (espacios finales recortados) cambia el nivel o lo vuelve irresoluble. | `parseLevel` trata filas cortas como relleno de fondo; paso 2 comprueba cajas = metas; paso 6 resuelve los 8. |
| El jugador queda bloqueado (deadlock) y no sabe qué hacer.                            | `Z` deshace sin límite; `R` reinicia con coste; la descripción del catálogo lo explica.                        |
| Auto-repetición del teclado hace avanzar varias celdas de golpe.                       | Intervalo mínimo de 90 ms entre pasos; `Z`/`R` ignoran `e.repeat`.                                              |
| Doble cobro del nivel si se resuelve durante la transición.                            | Teclas ignoradas mientras `transitionMs > 0`; el cobro ocurre una sola vez al detectar la solución.             |
| `Backspace`, letras o flechas interfieren con el input del modal.                      | Ignorar `input/textarea/select`; `preventDefault` solo con juego activo y sin pausa.                            |
| `dt` grande tras pausar o cambiar de pestaña acorta la transición.                     | `lastTime` se reinicia al reanudar y tras blur; `dt` capado a 50 ms.                                            |
| Doble loop / listeners por StrictMode.                                                 | `destroy` idempotente con bandera `destroyed`; criterio de aceptación.                                          |
| Next 16 difiere del conocimiento previo.                                               | Paso 1 consulta `node_modules/next/dist/docs/`.                                                                 |

---

## What is **not** in this spec

- Controles táctiles, gamepad virtual, mouse y móvil; HiDPI.
- Skins (classic/neon/retro).
- Sonido y música.
- Selector de nivel, progreso guardado, editor, más niveles o niveles procedurales.
- Detección de bloqueos, pistas y solucionador.
- Animación entre celdas, HUD nativo dentro del canvas y overlays de pausa/game over.
- Cambios de esquema Supabase o del contrato de motores.
- Tests automatizados.

Cada uno, si llega, va en su propio spec.

# SPEC GJ-sokoban-01 — Juego real: SOKOBAN (variante: clásico por eficiencia) (motor TS nuevo + canvas en React)

> **Status:** Propuesto
> **Depends on:** SPEC 05, SPEC 06, SPEC 07
> **Date:** 2026-12-08
> **Variant:** 01 de 2 — Clásico fiel: 8 niveles fijos diseñados a mano en orden, 3 vidas que se pierden por agotar el reloj de cada nivel, y puntaje competible por nivel, eficiencia frente al PAR (mínimo de movimientos) y tiempo sobrante.
> **Objective:** Crear un motor TypeScript de Sokoban (variante clásico por eficiencia) dibujado con primitivas, registrado en `ENGINES`, publicado en el catálogo y con leaderboard en `/games/sokoban` y `/salon`.

---

## Por qué existe este spec

Variante 01 de 2 de la game jam de Sokoban. Sokoban clásico tiene un problema para la plataforma: resolver un nivel fijo no da un número competible (o se resuelve o no). Esta variante lo soluciona con tres ejes medibles: **hasta dónde llegas** (nivel), **con qué eficiencia** (movimientos frente al PAR, el mínimo exacto calculado con BFS) y **qué tan rápido** (segundos sobrantes del reloj por nivel). Todos los jugadores juegan **los mismos 8 niveles en el mismo orden**, así que el leaderboard compara lo mismo. Se distingue de la variante 02 (niveles procedurales con semilla diaria, reloj global único sin vidas y bonus por empujes).

**No hay código original que portar** ni assets: `references/started-games/` solo trae Asteroids, Tetris y Arkanoid, y `references/snake-assets/` es de Snake. El motor se escribe desde cero con el patrón `createX(canvas, events) → GameController` de SPEC 05/07 (referencia vigente: `lib/games/snake/engine.ts`) y se dibuja todo con rectángulos, círculos y gradientes. Los 8 niveles son **originales de este spec** (no se copian de colecciones existentes) y su PAR se verificó con un solucionador BFS exhaustivo sobre estados (jugador, cajas). No existe clase cover para este juego en `app/globals.css`; se crea `.cover-sokoban`.

Decisiones fijadas por el agente (no se reabren): `id` `sokoban`, título `SOKOBAN`, `cat` `PUZZLE`, color `cyan`, `sort_order` **7** (siguiente libre: frogger = 5 implementado y 6 queda reservado por las variantes propuestas de `missile-command`), dificultad 3, tags `CLÁSICO` y `CAJAS`, 1 jugador, teclado. Canvas **576×480** (rejilla lógica de 12×10 celdas de 48 px; cada nivel se centra). **3 vidas** (`initialLives: 3`), **nivel** 1–8 (`showLevel: true`), stats extra `TIEMPO`, `MOVIMIENTOS` y `PAR`. Movimiento instantáneo por celda (sin animación intermedia). Sin sonido, sin imágenes.

Reglas definidas por este spec: ver "Reglas del juego" en Data model. No se inventan reglas en implementación.

---

## Scope

**In:**

- Motor `lib/games/sokoban/engine.ts`: sin globals de módulo; exporta `sokobanDef: GameEngineDef` con `createSokoban(canvas, events) → GameController`.
- Módulo `lib/games/sokoban/levels.ts`: `LEVELS: { map: string; par: number; timeS: number }[]` con los 8 niveles literales de este spec (formato XSB) y `parseLevel(map) → { w, h, walls: Set<number>, floor: Set<number>, goals: Set<number>, boxes: number[], player: number }` (índice de celda `y * w + x`; `floor` = celdas alcanzables por *flood fill* 4-conexo desde el jugador ignorando cajas).
- Módulo `lib/games/sokoban/draw.ts`: `drawBoard`, `drawWall`, `drawGoal`, `drawBox`, `drawPlayer` con primitivas Canvas 2D. Todos los colores salen de una constante `PALETTE` del motor (facilita el spec de skins posterior).
- Entrada `sokoban` en `lib/games/registry.ts`.
- Clase `.cover-sokoban` en `app/globals.css`: fondo `linear-gradient(135deg,#00202a,#0a0a18)` con `::after` de una caja magenta (cuadrado con aspa) junto a un anillo de meta amarillo y `::before` de rejilla tenue cyan (`repeating-linear-gradient`).
- Migración `add_game_sokoban`: `insert` en `games` (`published = false`), luego `update` a `true` al verificar.
- Canvas lógico **576×480** (6:5).
- HUD de React: puntaje, **3 vidas**, **nivel**, stats extra `time` ("TIEMPO", `seconds`), `moves` ("MOVIMIENTOS", `int`) y `par` ("PAR", `int`).
- Sin HUD nativo de texto en el canvas: solo tablero, cajas, metas y jugador.
- Controles: `←↑→↓` y `WASD` mueven; `Z` (o `Backspace`) deshace; `R` reinicia el nivel. `P` (pausa) la maneja React.
- Leaderboard: sin cambios de código; usa `submitScore` y `scores.game_id = 'sokoban'`.
- Actualizar `CLAUDE.md` (lista de motores y specs) y `references/implemented-games.md` (fila `sokoban`).

**Out of scope (para specs futuras):**

- Controles táctiles / gamepad virtual (`touch` en el def; lo añade `mobile-porter`), mouse/clic para caminar, HiDPI.
- Skins (`skins.ts`; lo añade `skin-designer`).
- Sonido y música.
- Más de 8 niveles, selector de nivel, editor de niveles, niveles procedurales.
- Detección automática de bloqueos (*deadlocks*), pistas o solucionador en el cliente.
- Animación suave entre celdas.
- Cambios de esquema Supabase y del contrato `GameEvents`.
- Tests automatizados (no hay runner).

---

## Data model

Fila de catálogo:

    insert into public.games
      (id, title, short, long, cat, color, cover, players_min, players_max, controls, tags, difficulty, sort_order, published)
    values
      ('sokoban', 'SOKOBAN', 'Empuja cada caja a su meta con los mínimos pasos.',
       'Mueve al almacenista con las flechas o WASD y empuja las cajas hasta las metas: solo puedes empujar, nunca tirar, y de una caja en una. Z deshace y R reinicia el nivel. Son 8 niveles con reloj propio; cada nivel suma más cuanto más cerca quedes del mínimo de movimientos (PAR) y cuanto más tiempo te sobre. Si se agota el reloj pierdes una vida; con tres fallos termina la partida.',
       'PUZZLE', 'cyan', 'cover-sokoban', 1, 1, '{keyboard}', '{CLÁSICO,CAJAS}', 3, 7, false);

Definición del motor:

    export const sokobanDef: GameEngineDef = {
      width: 576, height: 480,
      initialLives: 3,
      showLevel: true,
      stats: [
        { key: "time", label: "TIEMPO", color: "yellow", format: "seconds" },
        { key: "moves", label: "MOVIMIENTOS", color: "cyan", format: "int" },
        { key: "par", label: "PAR", color: "magenta", format: "int" },
      ],
      create: createSokoban,
    };

Estado interno (dentro de `createSokoban`): `levelIndex` (0–7), `level` (resultado de `parseLevel`), `boxes: number[]`, `player: number`, `history: { player: number; boxes: number[] }[]` (máx. 200 entradas), `moves`, `remainingMs`, `lastSecondEmitted`, `lives`, `score`, `lastMoveAt` (ms, para el bloqueo de repetición), `transitionMs` (0 si no hay transición), `paused`, `finished`, `lastTime`, `rafId`, `destroyed`.

Convenciones fijas (heredadas de SPEC 05):

- Eventos solo al cambiar el valor, nunca por frame: `onScore`, `onLives`, `onLevel`, `onStat("time", s)`, `onStat("moves", n)`, `onStat("par", n)`. Al iniciar/reiniciar se emiten `onScore(0)`, `onLives(3)`, `onLevel(1)`, `onStat("par", 9)`, `onStat("moves", 0)`, `onStat("time", 70)`.
- `onStat("time", s)` se emite solo cuando cambia `Math.ceil(remainingMs / 1000)`. Valor 0 oculta el stat (contrato de `onStat`); esperado con `moves = 0` al entrar a cada nivel.
- Game over: `onLives(0)` y luego `onGameOver(score)`; el motor deja de actualizar y de reaccionar a teclas. El último frame queda en el canvas.
- Victoria (completar el nivel 8): `onGameOver(score)` sin cambiar vidas; mismo comportamiento de parada.
- Se ignoran `keydown/keyup` con target `input/textarea/select`; `preventDefault` en flechas y `Backspace` solo con el juego activo y sin pausa.
- Pausa/blur/destroy: al reanudar se reinicia `lastTime`; `dt` capado a **50 ms**. El reloj del nivel no corre en pausa, en transición ni tras game over.
- `destroy()` idempotente y seguro en StrictMode; cancela rAF y listeners (`keydown`, `blur`). No hay recursos asíncronos: el loop arranca en `create`.
- Sin overlays de pausa ni game over dentro del canvas.

**Niveles** (XSB: `#` muro, espacio suelo, `.` meta, `$` caja, `*` caja en meta, `@` jugador, `+` jugador en meta; los espacios fuera de los muros no son suelo). `par` = mínimo exacto de movimientos (BFS); `timeS` = `60 + 10 × n`:

    // 1 — par 9, 70 s (7×6, 1 caja)
    #######
    #     #
    # $   #
    # @ # #
    #   #.#
    #######

    // 2 — par 18, 80 s (8×5, 2 cajas)
    ########
    #  .   #
    #  $ $ #
    #@ #  .#
    ########

    // 3 — par 15, 90 s (8×7, 3 cajas)
    ########
    #   #  #
    # $  $ #
    #.#@#. #
    #  $   #
    ###.  ##
      #####

    // 4 — par 17, 100 s (8×7, 2 cajas)
    ########
    #      #
    # @ $  #
    #    # #
    #   $ .#
    #.     #
    ########

    // 5 — par 18, 110 s (8×7, 3 cajas)
      ######
      #    #
    ###$## #
    # . .  #
    # $@$ ##
    ## .  #
     ######

    // 6 — par 32, 120 s (10×7, 3 cajas)
    ##########
    #  .  .  #
    # $##$## #
    #   @    #
    ## ##$# ##
    #   .    #
    ##########

    // 7 — par 33, 130 s (9×7, 4 cajas)
     ########
    ##  .   #
    #  $#$  #
    # #.@.# #
    #  $#$  #
    ##  .   #
     ########

    // 8 — par 38, 140 s (9×7, 4 cajas)
    #########
    #   #   #
    # $ . $ #
    ## #@# ##
    # $ . $ #
    #.  #  .#
    #########

**Reglas del juego:**

- **Tablero:** celda de **48 px**. Un nivel de `w×h` se dibuja con origen `ox = (12 − w) × 24`, `oy = (10 − h) × 24` (centrado en la rejilla 12×10). Ningún nivel supera 12×10.
- **Movimiento:** cada `keydown` de dirección intenta mover al jugador una celda. Las repeticiones por tecla mantenida (`e.repeat`) se aceptan, pero se ignora cualquier intento a menos de **110 ms** del último movimiento válido (`lastMoveAt`).
  - Destino muro: no pasa nada (no cuenta movimiento).
  - Destino suelo libre: el jugador se mueve; `moves += 1`.
  - Destino con caja: si la celda siguiente en la misma dirección es suelo sin caja, la caja avanza y el jugador ocupa su celda; `moves += 1`. Si no (muro u otra caja), no pasa nada.
  - Antes de cada movimiento válido se apila el estado previo en `history` (si supera 200, se descarta el más antiguo).
- **Deshacer** (`Z`/`Backspace`, una acción por pulsación, ignora `e.repeat`): restaura el último estado de `history`. **No resta** `moves` ni suma; el reloj sigue. Sin historial, no hace nada.
- **Reiniciar nivel** (`R`, ignora `e.repeat`): restaura cajas y jugador iniciales del nivel y vacía `history`. **No** reinicia `moves` ni el reloj y no cuesta vida.
- **Nivel resuelto:** cuando todas las cajas están en metas tras un movimiento, se congela la entrada y el reloj durante **600 ms** (`transitionMs`; las metas parpadean cada 100 ms) y se suma:
  - Base: **200 × n** (n = número de nivel 1–8).
  - Eficiencia: **max(0, 300 − 10 × (moves − par))** (300 si `moves = par`; 0 desde `par + 30`).
  - Tiempo: **5 × Math.ceil(remainingMs / 1000)**.
  - Ejemplo: nivel 1 en 9 movimientos con 52 s restantes → 200 + 300 + 260 = **760**.
  - Al terminar la transición se carga el siguiente nivel: `onLevel(n+1)`, `onStat("par", par)`, `moves = 0` → `onStat("moves", 0)`, `remainingMs = timeS × 1000` → `onStat("time", timeS)`, `history` vacío.
- **Reloj agotado:** `lives -= 1` → `onLives(lives)`. Si `lives > 0`, el mismo nivel se recarga desde cero (posición inicial, `moves = 0`, reloj completo, `history` vacío). Si `lives = 0`, game over (`onLives(0)` → `onGameOver(score)`).
- **Victoria:** al resolver el nivel 8 se suma su puntaje y además **1000 + 500 × vidas restantes**; luego `onGameOver(score)` tras los 600 ms de transición. Puntaje máximo teórico: 7200 (base) + 2400 (eficiencia) + tiempo + 2500.
- **Sin bloqueos automáticos:** si el jugador deja una caja atascada, debe usar `Z` o `R`; el reloj sigue corriendo.
- **Dibujo:** fondo `#05050f`; suelo `#0d0d22` con borde de celda `rgba(0,245,255,0.06)`; muros `#1b1b3a` con borde superior/izquierdo `#00f5ff` a 2 px (biselado); fuera del nivel, nada (fondo). Meta: anillo `#ffe600` de radio 10 y 3 px de grosor. Caja: cuadrado de 40 px con esquinas de 4 px, relleno `#ff2bd6`, aspa `#ffffff` a 25 % de opacidad; caja en meta: relleno `#00ff88`. Jugador: círculo `#00f5ff` de radio 17 con dos ojos `#05050f` de 3 px orientados a la última dirección. Durante la transición, los anillos de meta alternan `#ffe600`/`#ffffff`.

---

## Implementation plan

1. Leer `node_modules/next/dist/docs/01-app/` según `AGENTS.md` y `lib/games/snake/engine.ts` (patrón vigente). Crear `.cover-sokoban` en `app/globals.css`. Aplicar migración `add_game_sokoban` con `published = false` (`mcp__supabase__apply_migration`) y registrarla en la tabla de `references/production/prod-setup.md`. Verificar: `execute_sql` `select * from games where id = 'sokoban'` muestra la fila con `sort_order` 7 y ningún otro juego tiene `sort_order` 7; `npm run build`.
2. Crear `lib/games/sokoban/levels.ts` con los 8 mapas literales, `par` y `timeS`. Verificar: `npm run lint`; `parseLevel` de cada nivel da tantas metas como cajas, un único jugador y `w ≤ 12`, `h ≤ 10`; el nivel 5 no marca como suelo los espacios exteriores.
3. Crear `lib/games/sokoban/draw.ts`. Verificar: `npm run lint`.
4. Crear `lib/games/sokoban/engine.ts` y exportar `sokobanDef`. Verificar: `npm run lint` y `npm run build`.
5. Registrar `sokoban` en `lib/games/registry.ts`. Verificar: `/games/sokoban/jugar` carga el canvas (con `published = false` la ficha da 404; probar `/jugar`).
6. Verificación en navegador (Playwright o manual): resolver el nivel 1 en 9 movimientos y comprobar 200 + 300 + 5 × segundos; empujar contra muro y contra otra caja (no cuenta), deshacer (no resta MOVIMIENTOS), `R` (no reinicia reloj ni MOVIMIENTOS), agotar el reloj (pierde vida y recarga el nivel), perder las 3 vidas, completar los 8 niveles (bonus de victoria), pausa (botón y `P`), FIN, guardar puntaje, "JUGAR DE NUEVO", consola limpia.
7. `update games set published = true where id = 'sokoban'`. Verificar: tarjeta en `/games` y home, ficha, puntaje en top 10 y pestaña en `/salon`. Borrar filas de prueba de `scores`; `get_advisors` sin advertencias nuevas.
8. Actualizar `CLAUDE.md` y `references/implemented-games.md`; `npm run lint` y `npm run build`.

---

## Acceptance criteria

- [ ] `npm run lint` y `npm run build` terminan sin errores.
- [ ] `games` contiene `sokoban` con `published = true` y los metadatos del spec (`sort_order` 7); `get_advisors` sin nuevas advertencias.
- [ ] La tarjeta (con `.cover-sokoban`), la ficha `/games/sokoban` y el home muestran el juego desde la BD (1 jugador, teclado, tags `CLÁSICO`/`CAJAS`, dificultad 3, color cyan, categoría PUZZLE).
- [ ] `/games/sokoban/jugar` muestra el canvas 6:5 sin desborde a 375 px y 1280 px.
- [ ] `←↑→↓` y `WASD` mueven una celda por pulsación; mantener la tecla repite como máximo cada 110 ms; las flechas y `Backspace` no hacen scroll ni navegan.
- [ ] Se empuja una caja solo si la celda siguiente es suelo libre; nunca se tira de una caja ni se empujan dos; un intento bloqueado no suma MOVIMIENTOS.
- [ ] Los 8 niveles se cargan en orden con los mapas, PAR (9, 18, 15, 17, 18, 32, 33, 38) y relojes (70–140 s) del spec, centrados en el canvas.
- [ ] `Z`/`Backspace` deshace un paso por pulsación sin restar MOVIMIENTOS; `R` restaura el nivel sin reiniciar reloj ni MOVIMIENTOS y sin perder vida.
- [ ] Resolver un nivel suma 200 × n + max(0, 300 − 10 × (moves − par)) + 5 × segundos restantes, con 600 ms de transición sin reloj ni entrada.
- [ ] Agotar el reloj resta una vida y recarga el nivel con reloj completo y MOVIMIENTOS 0; con 0 vidas emite `onLives(0)` y luego `onGameOver`.
- [ ] Completar el nivel 8 suma 1000 + 500 × vidas restantes y abre el modal sin cambiar vidas.
- [ ] El HUD de React refleja puntaje, vidas (3 → 0), nivel (1–8), TIEMPO (una vez por segundo), MOVIMIENTOS y PAR; sin eventos por frame.
- [ ] Pausa (botón y `P`) congela el reloj y la entrada; reanudar sin salto de tiempo.
- [ ] FIN y game over natural abren el modal con el puntaje correcto; teclear en el input (flechas, WASD, `Z`, `R`, `Backspace`) no mueve ni deshace.
- [ ] Guardar inserta en `scores` con `game_id = 'sokoban'`, nombre y puntaje; sin doble guardado.
- [ ] El puntaje aparece en `/games/sokoban` (top 10) y en una pestaña de `/salon`, sin reiniciar el servidor.
- [ ] "JUGAR DE NUEVO" empieza limpio (puntaje 0, 3 vidas, nivel 1, PAR 9, TIEMPO 70, MOVIMIENTOS 0, historial vacío).
- [ ] Desmontar en juego cancela rAF y listeners; sin dos loops en StrictMode.
- [ ] Asteroids, Tetris, Arkanoid, Snake y Frogger sin regresión.
- [ ] Sin errores ni warnings de hydration en `/games/sokoban/jugar`.
- [ ] `CLAUDE.md` y `references/implemented-games.md` listan el nuevo juego.

---

## Decisions

- **Sí:** motor nuevo desde cero con reglas clásicas (empujar, no tirar, una caja); **No:** portar código externo (no existe en `references/`).
- **Sí:** 8 niveles originales fijos e iguales para todos; **No:** copiar niveles de colecciones publicadas (licencias) ni generarlos (eso es la variante 02).
- **Sí:** puntaje por nivel + eficiencia frente al PAR + tiempo sobrante; convierte un puzle de "resuelto/no resuelto" en un número competible y desempata entre jugadores que llegan igual de lejos.
- **Sí:** PAR = mínimo exacto de movimientos calculado offline con BFS y fijado en el spec; **No:** solucionador en el cliente.
- **Sí:** deshacer sin restar movimientos y `R` sin reiniciar reloj ni contador; permiten corregir errores pero el error sigue costando puntos.
- **Sí:** vidas solo por reloj agotado (3); dan un game over claro sin castigar experimentar. **No:** perder vida por reiniciar.
- **Sí:** reloj por nivel `60 + 10 × n` s y bonus de victoria con vidas restantes; partida corta (≤ ~15 min).
- **Sí:** movimiento instantáneo con bloqueo de 110 ms en repetición; **No:** animación entre celdas.
- **Sí:** todo dibujado con primitivas y `PALETTE`; **No:** sprites ni imágenes (sin carga asíncrona).
- **Sí:** `cat` PUZZLE y color cyan; **Sí:** `.cover-sokoban` nueva.
- **Sí:** canvas 576×480 (12×10 celdas de 48 px), suficiente para el nivel mayor (10×7).
- **Sí:** `sort_order` 7, dejando el 6 a `missile-command` (propuesto en game-jam).
- **No:** sonido, táctil, mouse, HiDPI, skins (specs/subagentes aparte).
- **Sí:** publicar al final (`published = false` hasta verificar).
- **Sí:** leaderboard reutiliza `scores`/`submitScore`; **No:** tablas o columnas nuevas.
- **No:** tests automatizados; verificación manual/Playwright.

---

## Risks

| Risk                                                                                | Mitigation                                                                                                              |
| ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| Un error al transcribir un mapa lo vuelve irresoluble o cambia su PAR.              | Copiar literal del spec; paso 2 valida metas = cajas; paso 6 resuelve al menos los niveles 1 y 8 con su PAR.            |
| Espacios exteriores (nivel 5, 7) tratados como suelo permiten salir del mapa.       | `floor` por flood fill desde el jugador; solo esas celdas son transitables y se dibujan.                                |
| Jugador bloquea una caja y se queda sin salida hasta que se agota el reloj.         | `Z` y `R` siempre disponibles; la penalización es solo de puntos/tiempo.                                                |
| Emitir `onStat("time")` por frame satura React.                                     | Emitir solo cuando cambia `Math.ceil(remainingMs / 1000)`.                                                              |
| `dt` grande tras pausar o cambiar de pestaña consume segundos del reloj.            | `lastTime` se reinicia al reanudar y tras blur; `dt` capado a 50 ms.                                                    |
| Teclas `Z`, `R`, `Backspace` o WASD interfieren con el input del modal.             | Ignorar `input/textarea/select`; `preventDefault` solo con juego activo y sin pausa.                                    |
| Repetición de tecla del SO demasiado rápida produce pasos involuntarios.            | Bloqueo de 110 ms entre movimientos; deshacer/reiniciar ignoran `e.repeat`.                                             |
| Doble loop / listeners por StrictMode.                                              | `destroy` idempotente con bandera `destroyed`; criterio de aceptación.                                                  |
| `sort_order` 7 colisiona si se implementa antes otro juego con ese valor.           | Paso 1 comprueba con `execute_sql` que nadie usa 7; si lo usan, se edita el spec antes de migrar.                       |
| Next 16 difiere del conocimiento previo.                                            | Paso 1 consulta `node_modules/next/dist/docs/`.                                                                         |

---

## What is **not** in this spec

- Controles táctiles, gamepad virtual, mouse y móvil; HiDPI.
- Skins (classic/neon/retro).
- Sonido y música.
- Más niveles, selector de nivel, editor, niveles procedurales o semilla diaria.
- Detección de bloqueos, pistas o solucionador en el cliente.
- Animación suave entre celdas.
- HUD nativo de texto dentro del canvas y overlays de pausa/game over.
- Cambios de esquema Supabase o del contrato de motores.
- Tests automatizados.

Cada uno, si llega, va en su propio spec.

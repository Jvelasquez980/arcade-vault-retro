# SPEC GJ-sokoban-02 — Juego real: SOKOBAN (variante: contrarreloj procedural) (motor TS nuevo + canvas en React)

> **Status:** Propuesto
> **Depends on:** SPEC 05, SPEC 06, SPEC 07
> **Date:** 2026-12-11
> **Variant:** 02 de 2 — Arcade contrarreloj: salas 10×10 generadas al vuelo (siempre resolubles por construcción inversa), dificultad creciente por sala, reloj global que se recarga al resolver y sin vidas.
> **Objective:** Crear un motor TypeScript de Sokoban (variante contrarreloj procedural) dibujado con primitivas, registrado en `ENGINES`, publicado en el catálogo y con leaderboard en `/games/sokoban` y `/salon`.

---

## Por qué existe este spec

Variante 02 de 2 de la game jam de Sokoban. Convierte el puzle en una carrera: un **reloj de 120 s** corre sin parar y cada sala resuelta suma tiempo y puntos; la partida acaba cuando el reloj llega a 0. Las salas **no son fijas**: se generan por partida con un algoritmo de **tirones inversos** (se colocan las cajas en las metas y el jugador "tira" de ellas al revés), lo que garantiza que toda sala es resoluble sin necesitar un solucionador. La dificultad (cajas, muros, longitud del recorrido inverso) sube con el número de sala. Así el puntaje es competible e ilimitado (problema señalado en `references/game-suggestions-todo.md`). Se distingue de la variante 01 (8 niveles fijos, vidas por reinicio, puntaje por eficiencia contra un par).

**No hay código original que portar** ni assets: `references/started-games/` solo trae Asteroids, Tetris y Arkanoid, y `references/snake-assets/` es de Snake. El motor se escribe desde cero con el patrón `createX(canvas, events) → GameController` de SPEC 05/07 (referencia vigente: `lib/games/snake/engine.ts`) y se dibuja todo con primitivas Canvas 2D. No existe clase cover para este juego en `app/globals.css`; se crea `.cover-sokoban`.

Decisiones fijadas por el agente (no se reabren): `id` `sokoban`, título `SOKOBAN`, `cat` `ARCADE`, color `cyan`, `sort_order` **7** (siguiente libre: frogger = 5 y el 6 lo reservan las variantes propuestas de `missile-command`), dificultad 3, tags `CONTRARRELOJ` y `PROCEDURAL`, 1 jugador, teclado. Canvas **560×560**, sala de **10×10 celdas de 56 px** (borde de muro + interior 8×8). **Sin vidas** (no hay `initialLives`), **nivel** = número de sala (`showLevel: true`), stats extra `TIEMPO` y `PASOS`. Movimiento **instantáneo** de una celda por pulsación. Sin sonido, sin imágenes.

Reglas definidas por este spec: ver "Reglas del juego" en Data model. Los parámetros del generador se validaron con una simulación del agente (30 salas por cada k ∈ {1, 3, 5, 7, 9, 12}: 0 fallos, media ≤ 14 intentos, máximo 48 de 200; muestras resueltas por BFS en 6–42 pasos). No se inventan reglas en implementación.

---

## Scope

**In:**

- Motor `lib/games/sokoban/engine.ts`: sin globals de módulo; exporta `sokobanDef: GameEngineDef` con `createSokoban(canvas, events) → GameController`.
- Módulo `lib/games/sokoban/generator.ts`: funciones puras `mulberry32(seed) → () => number`, `roomParams(k)` y `generateRoom(k, rand) → Room` (`Room = { walls: Set<number>, goals: Set<number>, boxes: number[], player: number }`, celdas `y * 10 + x`), más la constante `FALLBACK_ROOM` (mapa literal de este spec). Sin estado de módulo.
- Módulo `lib/games/sokoban/draw.ts`: `drawBackground`, `drawFloor`, `drawWall`, `drawGoal`, `drawBox`, `drawPlayer`, `drawTimeBar` con primitivas Canvas 2D. Todos los colores salen de una constante `PALETTE` del motor (facilita el spec de skins posterior).
- Entrada `sokoban` en `lib/games/registry.ts`.
- Clase `.cover-sokoban` en `app/globals.css`: fondo `radial-gradient(circle at 50% 40%,#06202a,#0a0a18)` con rejilla `repeating-linear-gradient` cyan al 8 % cada 24 px y `::after` con dos cajas de contorno `var(--cyan)`, una sobre meta `var(--green)` y un círculo jugador `var(--magenta)`, con `drop-shadow` cyan.
- Migración `add_game_sokoban`: `insert` en `games` (`published = false`), luego `update` a `true` al verificar.
- Canvas lógico **560×560** (1:1).
- HUD de React: puntaje, **nivel** (sala), stats extra `time` ("TIEMPO", `seconds`) y `moves` ("PASOS", `int`). Sin vidas.
- En el canvas solo hay sala, cajas, metas, jugador y una **barra de tiempo** de 4 px sobre la fila superior de muro (efecto de juego, no texto ni overlay).
- Controles: `←↑→↓` y `WASD` mueven; `Z` o `Backspace` deshacen; `R` reinicia la sala (cuesta 5 s). `P` (pausa) la maneja React.
- Leaderboard: sin cambios de código; usa `submitScore` y `scores.game_id = 'sokoban'`.
- Actualizar `CLAUDE.md` (lista de motores y specs) y `references/implemented-games.md` (fila `sokoban`).

**Out of scope (para specs futuras):**

- Controles táctiles / gamepad virtual (`touch` en el def; lo añade `mobile-porter`), mouse, HiDPI.
- Skins (`skins.ts`; lo añade `skin-designer`).
- Sonido y música.
- Semilla diaria compartida, modo práctica, saltar sala, niveles fijos (eso es la variante 01).
- Detección de bloqueos, pistas o solucionador en el cliente.
- Animación suave entre celdas.
- Cambios de esquema Supabase y del contrato `GameEvents`.
- Tests automatizados (no hay runner).

---

## Data model

Fila de catálogo:

    insert into public.games
      (id, title, short, long, cat, color, cover, players_min, players_max, controls, tags, difficulty, sort_order, published)
    values
      ('sokoban', 'SOKOBAN', 'Empuja cajas contra el reloj.',
       'Mueve al operario con las flechas o WASD y empuja todas las cajas a sus metas antes de que se acabe el tiempo. Cada sala es nueva y siempre tiene solución; resolverla suma puntos y 20 segundos, y las siguientes traen más cajas y más muros. Z deshace un paso gratis; R reinicia la sala a cambio de 5 segundos.',
       'ARCADE', 'cyan', 'cover-sokoban', 1, 1, '{keyboard}', '{CONTRARRELOJ,PROCEDURAL}', 3, 7, false);

Definición del motor:

    export const sokobanDef: GameEngineDef = {
      width: 560, height: 560,
      showLevel: true,
      stats: [
        { key: "time", label: "TIEMPO", color: "yellow", format: "seconds" },
        { key: "moves", label: "PASOS", color: "cyan", format: "int" },
      ],
      create: createSokoban,
    };

Estado interno (dentro de `createSokoban`): `rand` (mulberry32 de la partida), `roomIndex` (k, desde 1), `room` (sala generada, inmutable), `boxes: number[]`, `player: number`, `facing`, `history: { player: number; boxes: number[] }[]` (máx. 100), `moves`, `usedHelp` (se usó `Z` o `R` en la sala), `timeMs`, `lastSecondEmitted`, `score`, `lastMoveAt`, `transitionMs`, `paused`, `finished`, `lastTime`, `rafId`, `destroyed`.

Convenciones fijas (heredadas de SPEC 05):

- Eventos solo al cambiar el valor, nunca por frame: `onScore`, `onLevel`, `onStat("time", s)`, `onStat("moves", n)`. Al iniciar/reiniciar la partida se emiten `onScore(0)`, `onLevel(1)`, `onStat("time", 120)`, `onStat("moves", 0)`. Al empezar cada sala: `onLevel(k)` y `onStat("moves", 0)`. Valor 0 oculta el stat (contrato de `onStat`); esperado al empezar sala y al agotarse el tiempo.
- `onStat("time", s)` con `s = Math.ceil(timeMs / 1000)`, emitido solo cuando `s` cambia (una vez por segundo y al sumar o restar tiempo).
- Game over: el juego no tiene vidas, así que no se emite `onLives`; al llegar `timeMs` a 0 se emite `onStat("time", 0)` y luego `onGameOver(score)`; el motor deja de actualizar y de reaccionar a teclas. El último frame queda en el canvas.
- Se ignoran `keydown` con target `input/textarea/select`; `preventDefault` en flechas y `Backspace` solo con el juego activo y sin pausa.
- Pausa/blur/destroy: no hay teclas mantenidas que limpiar; al reanudar se reinicia `lastTime`; `dt` capado a **50 ms**.
- `destroy()` idempotente y seguro en StrictMode; cancela rAF y listeners (`keydown`, `blur`). No hay recursos asíncronos: el loop arranca en `create`.
- Sin overlays de pausa ni game over dentro del canvas.

**Reglas del juego:**

- **Semilla:** cada partida (incluido `restart`) crea `rand = mulberry32((Date.now() ^ 0x9e3779b9) >>> 0)`; todo el azar del generador sale de `rand`.
- **Parámetros por sala k** (`roomParams`):
  - cajas `= min(1 + floor((k − 1) / 2), 4)` → salas 1–2: 1; 3–4: 2; 5–6: 3; 7+: 4.
  - muros internos `= min(4 + k, 14)`.
  - pasos de recorrido inverso `= min(100 + 30 × k, 400)`.
  - tirones mínimos `= 3 × cajas`.
- **Generador** (`generateRoom(k, rand)`), hasta **200 intentos**:
  1. Muros en todo el borde de la sala 10×10. Interior = las 64 celdas de x, y ∈ [1, 8].
  2. Elegir `muros internos` celdas interiores al azar; si el suelo restante no queda conectado (flood fill en 4 direcciones), repetir la elección hasta 50 veces; si ninguna conecta, la sala va sin muros internos.
  3. Elegir `cajas` celdas de suelo distintas como metas y poner una caja en cada una. Elegir el jugador en una celda de suelo que no sea meta.
  4. Recorrido inverso de `pasos` iteraciones: dirección `d` al azar entre las 4; destino `n = jugador + d`; si `n` es muro o caja, la iteración se pierde. Si hay caja en `jugador − d`, se tira de ella (pasa a la celda del jugador) y cuenta un tirón (probabilidad de tirón **1.0**). El jugador pasa a `n`.
  5. El intento es válido si **ninguna** caja queda sobre una meta y los tirones ≥ `tirones mínimos`. La posición final del jugador es su inicio.
  - Si ningún intento es válido, se usa el mejor intento (más cajas fuera de meta; a igualdad, más tirones) que tenga al menos una caja fuera de meta; si ni eso, `FALLBACK_ROOM`.
  - `FALLBACK_ROOM` (10×10, 2 cajas, resoluble en 20 pasos):

        ##########
        #        #
        #  #  .  #
        #   $    #
        # ## @ # #
        #    $   #
        #  .  ## #
        #        #
        #        #
        ##########

- **Movimiento:** cada `keydown` de dirección (incluidos los de auto-repetición) intenta mover una celda si han pasado **≥ 90 ms** desde el último movimiento. Destino muro → nada. Destino caja → se empuja si la celda siguiente es suelo o meta sin caja; si no, nada. Nunca dos cajas a la vez ni tirar de ellas.
- **Pasos:** cada movimiento válido guarda el estado previo en `history` (si supera 100 entradas se descarta la más antigua), `moves += 1` y `onStat("moves", moves)`.
- **Deshacer** (`Z` o `Backspace`, ignora `e.repeat`): si hay historial, restaura el último estado; `moves −= 1` (mínimo 0) y `usedHelp = true`. No cuesta tiempo.
- **Reiniciar sala** (`R`, ignora `e.repeat`): restaura la sala generada (misma disposición), `moves = 0`, historial vacío, `usedHelp = true` y resta **5000 ms** al reloj; si el reloj queda en ≤ 0 → game over.
- **Reloj:** empieza en **120 000 ms** y baja con `dt` solo en juego (no en pausa, ni en transición, ni tras game over). Al llegar a 0 → game over.
- **Sala resuelta** (todas las cajas sobre metas): se suma `100 × cajas + 25 × k`, más **50** si `usedHelp` es `false` (sala limpia) → `onScore`. El reloj suma **20 000 ms** con tope **180 000 ms**. Ejemplo: sala 1 limpia = 100 + 25 + 50 = **175**; sala 7 con `Z` = 400 + 175 = **575**.
- **Transición:** tras resolver, `transitionMs = 400` (reloj detenido, teclas ignoradas, cajas en destello verde); al terminar se genera la sala `k + 1` (`onLevel(k + 1)`, `onStat("moves", 0)`). La pausa congela la transición.
- **Barra de tiempo:** rectángulo de 4 px de alto en `y = 26` de ancho `540 × timeMs / 180000` desde `x = 10`; color `#00f5ff` y `#ff3355` cuando `timeMs < 15000`.
- **Dibujo:** fondo `#0a0a18`; suelo `#071018` con borde `rgba(0,245,255,0.06)`; muro `#0b2a3a` con contorno `#00f5ff` de 2 px; meta: rombo `#ff2bd6` de 16 px; caja: cuadrado de 44 px con contorno `#00f5ff` de 3 px y relleno `rgba(0,245,255,0.15)`; caja sobre meta: relleno `#39ff14` con `shadowBlur` 14; jugador: círculo de radio 18 px `#ff2bd6` con visor `#ffffff` orientado a `facing`.

---

## Implementation plan

1. Leer `node_modules/next/dist/docs/01-app/` según `AGENTS.md` y `lib/games/snake/engine.ts` (patrón vigente). Crear `.cover-sokoban` en `app/globals.css`. Aplicar migración `add_game_sokoban` con `published = false` (`mcp__supabase__apply_migration`) y registrarla en la tabla de `references/production/prod-setup.md`. Verificar: `execute_sql` `select * from games where id = 'sokoban'` muestra la fila; `npm run build`.
2. Crear `lib/games/sokoban/generator.ts`. Verificar: `npm run lint`; `roomParams(1)` = {1 caja, 5 muros, 130 pasos, 3 tirones}; `roomParams(7)` = {4, 11, 310, 12}; `roomParams(20)` = {4, 14, 400, 12}; con una semilla fija, `generateRoom(k, rand)` devuelve la misma sala dos veces y, para k = 1…12, ninguna caja empieza sobre meta.
3. Crear `lib/games/sokoban/draw.ts`. Verificar: `npm run lint`.
4. Crear `lib/games/sokoban/engine.ts` y exportar `sokobanDef`. Verificar: `npm run lint` y `npm run build`.
5. Registrar `sokoban` en `lib/games/registry.ts`. Verificar: `/games/sokoban/jugar` carga el canvas (con `published = false` la ficha da 404; probar `/jugar`).
6. Verificación en navegador (Playwright o manual): resolver salas 1–8 (1 → 4 cajas), comprobar puntos de sala limpia y con ayuda, +20 s con tope 180 s, `Z` (PASOS baja, sin coste), `R` (−5 s, misma sala), dejar correr el reloj a 0, barra roja bajo 15 s, pausa (botón y `P`) durante una transición, FIN, guardar puntaje, "JUGAR DE NUEVO" (sala nueva distinta), consola limpia.
7. `update games set published = true where id = 'sokoban'`. Verificar: tarjeta en `/games` y home, ficha, puntaje en top 10 y pestaña en `/salon`. Borrar filas de prueba de `scores`; `get_advisors` sin advertencias nuevas.
8. Actualizar `CLAUDE.md` y `references/implemented-games.md`; `npm run lint` y `npm run build`.

---

## Acceptance criteria

- [ ] `npm run lint` y `npm run build` terminan sin errores.
- [ ] `games` contiene `sokoban` con `published = true` y los metadatos del spec (`sort_order` 7); `get_advisors` sin nuevas advertencias.
- [ ] La tarjeta (con `.cover-sokoban`), la ficha `/games/sokoban` y el home muestran el juego desde la BD (1 jugador, teclado, tags `CONTRARRELOJ`/`PROCEDURAL`, dificultad 3, color cyan, categoría ARCADE).
- [ ] `/games/sokoban/jugar` muestra el canvas 1:1 sin desborde a 375 px y 1280 px.
- [ ] `←↑→↓` y `WASD` mueven una celda por pulsación; mantener pulsado repite como máximo un paso cada 90 ms; las flechas y `Backspace` no hacen scroll ni navegan.
- [ ] Empujar una caja contra un muro u otra caja no la mueve ni suma paso; no se puede tirar de una caja.
- [ ] Cada sala generada tiene el número de cajas de `roomParams(k)` (1, 1, 2, 2, 3, 3, 4, 4, …), ninguna caja empieza sobre meta y todas las salas jugadas son resolubles.
- [ ] Resolver la sala k suma `100 × cajas + 25 × k` (+50 si no se usó `Z` ni `R`) y +20 s al reloj sin pasar de 180 s; la siguiente sala aparece tras 400 ms con el reloj detenido.
- [ ] `Z`/`Backspace` deshacen el último paso (PASOS baja) sin coste de tiempo, hasta 100 pasos; `R` restaura la misma sala y resta 5 s.
- [ ] El HUD muestra NIVEL (= sala), TIEMPO (empieza en 120, baja 1 por segundo) y PASOS; no hay vidas en el HUD; sin eventos por frame.
- [ ] La barra de tiempo del canvas encoge con el reloj y se vuelve roja por debajo de 15 s.
- [ ] Al llegar el reloj a 0 (por tiempo o por `R`) se abre el modal de puntaje con el puntaje correcto.
- [ ] Pausa (botón y `P`) congela reloj, transición y entrada; reanudar sin salto de tiempo.
- [ ] FIN y game over natural abren el modal con el puntaje correcto; teclear en el input (flechas, `WASD`, `Z`, `R`, `Backspace`) no mueve ni reinicia.
- [ ] Guardar inserta en `scores` con `game_id = 'sokoban'`, nombre y puntaje; sin doble guardado.
- [ ] El puntaje aparece en `/games/sokoban` (top 10) y en una pestaña de `/salon`, sin reiniciar el servidor.
- [ ] "JUGAR DE NUEVO" empieza limpio (puntaje 0, sala 1 nueva con 1 caja, TIEMPO 120, PASOS 0, nueva semilla).
- [ ] Desmontar en juego cancela rAF y listeners; sin dos loops en StrictMode.
- [ ] Asteroids, Tetris, Arkanoid, Snake y Frogger sin regresión.
- [ ] Sin errores ni warnings de hydration en `/games/sokoban/jugar`.
- [ ] `CLAUDE.md` y `references/implemented-games.md` listan el nuevo juego.

---

## Decisions

- **Sí:** motor nuevo desde cero; **No:** portar código externo (no existe en `references/`).
- **Sí:** salas procedurales por tirones inversos; garantizan solución por construcción sin solucionador en el cliente. **No:** niveles fijos (variante 01) ni colecciones de terceros.
- **Sí:** reloj global de 120 s, +20 s por sala con tope 180 s; da partidas cortas (3–6 min) y un game over claro sin vidas.
- **No:** vidas (`initialLives` ausente); el tiempo es el único recurso. Por eso el game over no emite `onLives`.
- **Sí:** puntaje `100 × cajas + 25 × k` y +50 por sala limpia; premia avanzar y resolver sin ayuda, y no tiene techo (leaderboard competible).
- **Sí:** `Z` gratis con historial de 100 y `R` con coste de 5 s; deshacer no penaliza tiempo pero anula el bonus de sala limpia.
- **Sí:** PRNG `mulberry32` por partida; permite reproducir salas con semilla fija al verificar. **No:** semilla diaria compartida (spec aparte).
- **Sí:** dificultad por sala (cajas 1→4, muros 5→14, recorrido 130→400) con valores validados por simulación; ajustables solo editando el spec.
- **Sí:** barra de tiempo en el canvas como efecto visual; **No:** texto ni overlays en el canvas.
- **Sí:** canvas 560×560 (10×10 de 56 px).
- **Sí:** `cat` ARCADE y color cyan (carrera contra reloj); **Sí:** `.cover-sokoban` nueva.
- **No:** sonido, táctil, mouse, HiDPI, skins (specs/subagentes aparte).
- **Sí:** publicar al final (`published = false` hasta verificar).
- **Sí:** leaderboard reutiliza `scores`/`submitScore`; **No:** tablas o columnas nuevas.
- **No:** tests automatizados; verificación manual/Playwright.

---

## Risks

| Risk                                                                                    | Mitigation                                                                                                            |
| --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- |
| El generador no encuentra sala válida y bloquea el frame.                               | Máx. 200 intentos (simulación: máx. 48, cada intento < 0,1 ms); mejor intento como respaldo y `FALLBACK_ROOM` literal. |
| Sala trivial (caja a 1 paso de su meta) o demasiado difícil.                            | Tirones mínimos `3 × cajas`; tope de 4 cajas y 14 muros; ajustar solo editando el spec tras el paso 6.                 |
| Sala sin salida por un bloqueo del jugador.                                             | `Z` gratis con 100 pasos de historial; `R` restaura la sala con coste de 5 s.                                          |
| Emitir `onStat("time")` por frame satura React.                                         | Emitir solo cuando cambia `Math.ceil(timeMs / 1000)`.                                                                  |
| `dt` grande tras pausar o cambiar de pestaña consume segundos del reloj de golpe.       | `lastTime` se reinicia al reanudar y tras blur; `dt` capado a 50 ms; el reloj solo baja en juego.                      |
| Auto-repetición del teclado hace avanzar varias celdas de golpe.                         | Intervalo mínimo de 90 ms entre pasos; `Z`/`R` ignoran `e.repeat`.                                                     |
| `Backspace`, letras o flechas interfieren con el input del modal.                        | Ignorar `input/textarea/select`; `preventDefault` solo con juego activo y sin pausa.                                   |
| Doble loop / listeners por StrictMode.                                                  | `destroy` idempotente con bandera `destroyed`; criterio de aceptación.                                                 |
| Next 16 difiere del conocimiento previo.                                                | Paso 1 consulta `node_modules/next/dist/docs/`.                                                                        |

---

## What is **not** in this spec

- Controles táctiles, gamepad virtual, mouse y móvil; HiDPI.
- Skins (classic/neon/retro).
- Sonido y música.
- Semilla diaria, modo práctica, saltar sala, niveles fijos.
- Detección de bloqueos, pistas y solucionador en el cliente.
- Animación entre celdas, HUD de texto dentro del canvas y overlays de pausa/game over.
- Cambios de esquema Supabase o del contrato de motores.
- Tests automatizados.

Cada uno, si llega, va en su propio spec.

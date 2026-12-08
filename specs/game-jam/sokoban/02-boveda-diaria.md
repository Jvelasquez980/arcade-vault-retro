# SPEC GJ-sokoban-02 — Juego real: SOKOBAN (variante: bóveda diaria contrarreloj) (motor TS nuevo + canvas en React)

> **Status:** Propuesto
> **Depends on:** SPEC 05, SPEC 06, SPEC 07
> **Date:** 2026-12-08
> **Variant:** 02 de 2 — Contrarreloj infinito: niveles procedurales siempre resolubles (generados por tirones inversos) con semilla diaria común a todos, un único reloj global que se recarga al resolver, y dificultad creciente en cajas, muros y longitud.
> **Objective:** Crear un motor TypeScript de Sokoban (variante bóveda diaria contrarreloj) dibujado con primitivas, registrado en `ENGINES`, publicado en el catálogo y con leaderboard en `/games/sokoban` y `/salon`.

---

## Por qué existe este spec

Variante 02 de 2 de la game jam de Sokoban. El Sokoban clásico de niveles fijos puntúa mal (se resuelve o no) y se memoriza. Esta variante convierte el puzle en un **contrarreloj arcade**: un reloj global de 120 s que se recarga con cada nivel resuelto, niveles **infinitos** generados en el cliente y garantizados resolubles, y un puntaje que crece con la profundidad alcanzada y con la eficiencia en empujes. Para que el leaderboard sea **justo y competible**, la secuencia de niveles sale de una **semilla diaria** (fecha UTC): todos los jugadores del mismo día enfrentan exactamente los mismos niveles en el mismo orden (si no saltan). Se distingue de la variante 01 (8 niveles fijos a mano, reloj por nivel, 3 vidas y PAR exacto de movimientos).

**No hay código original que portar** ni assets: `references/started-games/` solo trae Asteroids, Tetris y Arkanoid, y `references/snake-assets/` es de Snake. El motor se escribe desde cero con el patrón `createX(canvas, events) → GameController` de SPEC 05/07 (referencia vigente: `lib/games/snake/engine.ts`) y se dibuja todo con rectángulos, círculos y gradientes. El generador de este spec se simuló offline con las semillas de todo 2026 (niveles 1–15 de cada día): ninguna generación necesitó el nivel de respaldo y la media fue de 2,6 intentos por nivel. No existe clase cover para este juego en `app/globals.css`; se crea `.cover-sokoban`.

Decisiones fijadas por el agente (no se reabren): `id` `sokoban`, título `SOKOBAN`, `cat` `PUZZLE`, color `yellow`, `sort_order` **7** (siguiente libre: frogger = 5 implementado y 6 queda reservado por las variantes propuestas de `missile-command`), dificultad 4, tags `CONTRARRELOJ` y `DIARIO`, 1 jugador, teclado. Canvas **480×480** (tablero fijo de 10×10 celdas de 48 px con borde de muro). **Sin vidas** (no se declara `initialLives`), **nivel** sin tope (`showLevel: true`), stats extra `TIEMPO`, `EMPUJES` y `PAR`. Movimiento instantáneo por celda. Sin sonido, sin imágenes.

Reglas definidas por este spec: ver "Reglas del juego" en Data model. No se inventan reglas en implementación.

---

## Scope

**In:**

- Motor `lib/games/sokoban/engine.ts`: sin globals de módulo; exporta `sokobanDef: GameEngineDef` con `createSokoban(canvas, events) → GameController`.
- Módulo `lib/games/sokoban/generator.ts`: funciones puras `mulberry32(seed) → () => number`, `dailySeed(date: Date) → number`, `levelParams(k) → { boxes, walls, pulls }` y `generateLevel(rng, k) → { walls: Set<number>, goals: number[], boxes: number[], player: number, par: number }` (índice de celda `y * 10 + x`), más la constante `FALLBACK_LEVEL`. Sin estado de módulo: el `rng` lo crea el motor por partida.
- Módulo `lib/games/sokoban/draw.ts`: `drawBoard`, `drawWall`, `drawGoal`, `drawBox`, `drawPlayer` con primitivas Canvas 2D. Todos los colores salen de una constante `PALETTE` del motor (facilita el spec de skins posterior).
- Entrada `sokoban` en `lib/games/registry.ts`.
- Clase `.cover-sokoban` en `app/globals.css`: fondo `linear-gradient(135deg,#2a2000,#0a0a18)` con `::after` de una caja magenta (cuadrado con aspa) empujada hacia un anillo de meta amarillo y `::before` de un arco de reloj amarillo (`conic-gradient`) en la esquina.
- Migración `add_game_sokoban`: `insert` en `games` (`published = false`), luego `update` a `true` al verificar.
- Canvas lógico **480×480** (1:1).
- HUD de React: puntaje, **nivel**, stats extra `time` ("TIEMPO", `seconds`), `pushes` ("EMPUJES", `int`) y `par` ("PAR", `int`). Sin vidas.
- Sin HUD nativo de texto en el canvas: solo tablero, cajas, metas y jugador.
- Controles: `←↑→↓` y `WASD` mueven; `Z` (o `Backspace`) deshace; `R` reinicia el nivel; `N` salta el nivel. `P` (pausa) la maneja React.
- Leaderboard: sin cambios de código; usa `submitScore` y `scores.game_id = 'sokoban'`.
- Actualizar `CLAUDE.md` (lista de motores y specs) y `references/implemented-games.md` (fila `sokoban`).

**Out of scope (para specs futuras):**

- Controles táctiles / gamepad virtual (`touch` en el def; lo añade `mobile-porter`), mouse, HiDPI.
- Skins (`skins.ts`; lo añade `skin-designer`).
- Sonido y música.
- Leaderboard diario separado (filtrar `scores` por fecha), mostrar la semilla en la UI o elegir semilla.
- Niveles fijos a mano, editor de niveles, solucionador en el cliente, detección de bloqueos.
- Vidas, power-ups o modos de dificultad.
- Animación suave entre celdas.
- Cambios de esquema Supabase y del contrato `GameEvents`.
- Tests automatizados (no hay runner).

---

## Data model

Fila de catálogo:

    insert into public.games
      (id, title, short, long, cat, color, cover, players_min, players_max, controls, tags, difficulty, sort_order, published)
    values
      ('sokoban', 'SOKOBAN', 'Empuja cajas contra el reloj en la bóveda del día.',
       'Empuja todas las cajas a sus metas con las flechas o WASD antes de que se acabe el reloj. Cada nivel resuelto suma puntos y devuelve 20 segundos; los niveles se generan cada día con la misma semilla para todos y crecen en cajas y muros. Z deshace, R reinicia el nivel y N lo salta a cambio de 15 segundos. Gasta menos empujes que el PAR para ganar bonus.',
       'PUZZLE', 'yellow', 'cover-sokoban', 1, 1, '{keyboard}', '{CONTRARRELOJ,DIARIO}', 4, 7, false);

Definición del motor:

    export const sokobanDef: GameEngineDef = {
      width: 480, height: 480,
      showLevel: true,
      stats: [
        { key: "time", label: "TIEMPO", color: "yellow", format: "seconds" },
        { key: "pushes", label: "EMPUJES", color: "cyan", format: "int" },
        { key: "par", label: "PAR", color: "magenta", format: "int" },
      ],
      create: createSokoban,
    };

Estado interno (dentro de `createSokoban`): `rng` (mulberry32 de la partida), `k` (nivel 1…), `walls: Set<number>`, `goals: number[]`, `initial: { boxes: number[]; player: number }`, `boxes: number[]`, `player: number`, `par`, `pushes`, `history: { player: number; boxes: number[]; pushes: number }[]` (máx. 300), `remainingMs`, `lastSecondEmitted`, `score`, `lastMoveAt`, `facing`, `transitionMs`, `paused`, `finished`, `lastTime`, `rafId`, `destroyed`.

Convenciones fijas (heredadas de SPEC 05):

- Eventos solo al cambiar el valor, nunca por frame: `onScore`, `onLevel`, `onStat("time", s)`, `onStat("pushes", n)`, `onStat("par", n)`. Al iniciar/reiniciar se emiten `onScore(0)`, `onLevel(1)`, `onStat("time", 120)`, `onStat("pushes", 0)` y `onStat("par", par)` del primer nivel generado.
- `onStat("time", s)` se emite solo cuando cambia `Math.ceil(remainingMs / 1000)`. Valor 0 oculta el stat (contrato de `onStat`); esperado con `pushes = 0`.
- Game over: sin vidas, no se emite `onLives`; al llegar el reloj a 0 se emite `onStat("time", 0)` y luego `onGameOver(score)`; el motor deja de actualizar y de reaccionar a teclas. El último frame queda en el canvas.
- Se ignoran `keydown/keyup` con target `input/textarea/select`; `preventDefault` en flechas y `Backspace` solo con el juego activo y sin pausa.
- Pausa/blur/destroy: al reanudar se reinicia `lastTime`; `dt` capado a **50 ms**. El reloj no corre en pausa, en transición ni tras game over.
- `destroy()` idempotente y seguro en StrictMode; cancela rAF y listeners (`keydown`, `blur`). No hay recursos asíncronos: el loop arranca en `create` (la generación es síncrona).
- Sin overlays de pausa ni game over dentro del canvas.

**Generador (fijado por este spec):**

- **PRNG:** `mulberry32(seed)`: estado `a = seed >>> 0`; cada llamada: `a = (a + 0x6D2B79F5) | 0; t = Math.imul(a ^ (a >>> 15), a | 1); t ^= t + Math.imul(t ^ (t >>> 7), t | 61); return ((t ^ (t >>> 14)) >>> 0) / 4294967296`.
- **Semilla diaria:** `dailySeed(d) = d.getUTCFullYear() × 10000 + (d.getUTCMonth() + 1) × 100 + d.getUTCDate()` (ej. 2026-12-08 → `20261208`). Se calcula con `new Date()` en `create` y en cada `restart`; un único `rng` por partida genera todos sus niveles en secuencia.
- **Parámetros del nivel `k`:** cajas `b = min(1 + floor(k / 2), 4)` (k1: 1, k2–3: 2, k4–5: 3, k6+: 4); muros interiores `w = min(4 + k, 12)`; tirones objetivo `t = min(6 + 3k, 30)`.
- **Tablero:** 10×10; el anillo exterior es muro. Interior = 64 celdas (x, y en 1–8), recorridas en orden fila a fila (`y` luego `x`).
- **Algoritmo** (hasta **60 intentos**, cada uno desde cero, consumiendo el mismo `rng`):
  1. Muros: repetir `interior[floor(rng() × 64)]` y añadirlo al conjunto hasta tener `w` muros distintos.
  2. Conectividad: el suelo restante debe ser 4-conexo (flood fill desde la primera celda de suelo en orden); si no, intento fallido.
  3. Metas: repetir `suelo[floor(rng() × suelo.length)]` hasta tener `b` metas distintas. Las cajas empiezan sobre las metas.
  4. Jugador: repetir `suelo[floor(rng() × suelo.length)]` hasta caer en una celda que no sea meta.
  5. Caminata inversa: hasta **1500 pasos**; en cada uno `d = [→, ←, ↓, ↑][floor(rng() × 4)]`; `n = jugador + d`; si `n` es muro o caja, se omite el paso. Si hay caja en `jugador − d` y `rng() < 0.7`, **tirón**: la caja pasa a la celda del jugador, el jugador a `n`, `pulls += 1`. Si no, el jugador pasa a `n`. Se corta al llegar a `pulls ≥ t`.
  6. Válido si `pulls ≥ ceil(t / 2)` y hay al menos `max(1, b − 1)` cajas fuera de meta. Entonces `par = pulls` y la posición final del jugador es la inicial del nivel.
- Por construcción (cada tirón invertido es un empuje legal) todo nivel generado es resoluble en `par` empujes o menos.
- **Respaldo:** si los 60 intentos fallan, se usa `FALLBACK_LEVEL` (2 cajas, `par = 8`, mínimo verificado con BFS: 19 movimientos):

        ##########
        #        #
        # $    . #
        #   ##   #
        #  @##   #
        #   ##   #
        # .    $ #
        #        #
        #        #
        ##########

**Reglas del juego:**

- **Tablero:** celda de **48 px**, origen (0, 0); el tablero 10×10 llena el canvas.
- **Movimiento:** cada `keydown` de dirección intenta mover una celda; `e.repeat` se acepta, pero se ignora cualquier intento a menos de **110 ms** del último movimiento válido.
  - Muro: nada. Suelo libre: el jugador avanza. Caja: si la celda siguiente es suelo sin caja, la caja avanza, el jugador ocupa su celda y `pushes += 1` → `onStat("pushes", n)`; si no, nada.
  - Antes de cada movimiento válido se apila `{ player, boxes, pushes }` en `history` (máx. 300; se descarta el más antiguo).
- **Deshacer** (`Z`/`Backspace`, ignora `e.repeat`): restaura el último estado de `history`, **incluido `pushes`** (deshacer es gratis en empujes; cuesta solo tiempo).
- **Reiniciar nivel** (`R`, ignora `e.repeat`): restaura cajas y jugador iniciales, `pushes = 0`, vacía `history`. El reloj sigue.
- **Saltar nivel** (`N`, ignora `e.repeat`): solo si `remainingMs > 15000`; resta **15 s** y genera un nivel **nuevo con el mismo `k`** (siguiente generación del `rng`), sin puntos. Con 15 s o menos se ignora.
- **Reloj:** empieza en **120 s**. Resolver un nivel suma **+20 s**, con tope de **180 s** restantes.
- **Nivel resuelto** (todas las cajas en metas tras un empuje): entrada y reloj congelados **400 ms** (`transitionMs`; las metas parpadean cada 100 ms) y se suma:
  - Base: **100 × k**.
  - Eficiencia: **10 × max(0, 2 × par − pushes)**.
  - Ejemplo: nivel 3 con `par` 12 resuelto en 10 empujes → 300 + 140 = **440**.
  - Después: `k += 1` → `onLevel(k)`, se genera el nivel, `pushes = 0`, `history` vacío, `onStat("par", par)`, `onStat("pushes", 0)`, reloj +20 s (tope 180) → `onStat("time", s)`.
- **Game over:** cuando `remainingMs ≤ 0` (nunca durante la transición) → `onStat("time", 0)` y `onGameOver(score)`.
- **Dibujo:** fondo `#05050f`; suelo `#121008` con borde de celda `rgba(255,230,0,0.06)`; muros `#2a2410` con borde superior/izquierdo `#ffe600` a 2 px; meta: anillo `#00f5ff` de radio 10 y 3 px; caja: cuadrado de 40 px con esquinas de 4 px, relleno `#ff2bd6` y aspa `#ffffff` al 25 %; caja en meta: `#00ff88`; jugador: círculo `#ffe600` de radio 17 con dos ojos `#05050f` de 3 px hacia `facing`. Con `remainingMs < 10000` el borde de los muros parpadea a `#ff3355` cada 250 ms (aviso visual, no overlay). Durante la transición los anillos alternan `#00f5ff`/`#ffffff`.

---

## Implementation plan

1. Leer `node_modules/next/dist/docs/01-app/` según `AGENTS.md` y `lib/games/snake/engine.ts` (patrón vigente). Crear `.cover-sokoban` en `app/globals.css`. Aplicar migración `add_game_sokoban` con `published = false` (`mcp__supabase__apply_migration`) y registrarla en la tabla de `references/production/prod-setup.md`. Verificar: `execute_sql` `select * from games where id = 'sokoban'` muestra la fila con `sort_order` 7 y ningún otro juego tiene `sort_order` 7; `npm run build`.
2. Crear `lib/games/sokoban/generator.ts`. Verificar: `npm run lint`; `dailySeed(new Date("2026-12-08T23:59:00Z")) = 20261208`; `levelParams(1) = { boxes: 1, walls: 5, pulls: 9 }`, `levelParams(10) = { boxes: 4, walls: 12, pulls: 30 }`; dos llamadas a `generateLevel(mulberry32(20261208), 1)` producen niveles idénticos; generar k = 1…15 con esa semilla no usa el respaldo y cada nivel tiene tantas cajas como metas.
3. Crear `lib/games/sokoban/draw.ts`. Verificar: `npm run lint`.
4. Crear `lib/games/sokoban/engine.ts` y exportar `sokobanDef`. Verificar: `npm run lint` y `npm run build`.
5. Registrar `sokoban` en `lib/games/registry.ts`. Verificar: `/games/sokoban/jugar` carga el canvas (con `published = false` la ficha da 404; probar `/jugar`).
6. Verificación en navegador (Playwright o manual): resolver niveles 1–3 y comprobar 100 × k + 10 × max(0, 2 × par − empujes) y +20 s (tope 180); empujar contra muro y contra caja (no cuenta); deshacer (restaura EMPUJES); `R`; `N` con más y con menos de 15 s; dos partidas el mismo día empiezan con el mismo nivel 1; agotar el reloj; pausa (botón y `P`), FIN, guardar puntaje, "JUGAR DE NUEVO", consola limpia.
7. `update games set published = true where id = 'sokoban'`. Verificar: tarjeta en `/games` y home, ficha, puntaje en top 10 y pestaña en `/salon`. Borrar filas de prueba de `scores`; `get_advisors` sin advertencias nuevas.
8. Actualizar `CLAUDE.md` y `references/implemented-games.md`; `npm run lint` y `npm run build`.

---

## Acceptance criteria

- [ ] `npm run lint` y `npm run build` terminan sin errores.
- [ ] `games` contiene `sokoban` con `published = true` y los metadatos del spec (`sort_order` 7); `get_advisors` sin nuevas advertencias.
- [ ] La tarjeta (con `.cover-sokoban`), la ficha `/games/sokoban` y el home muestran el juego desde la BD (1 jugador, teclado, tags `CONTRARRELOJ`/`DIARIO`, dificultad 4, color amarillo, categoría PUZZLE).
- [ ] `/games/sokoban/jugar` muestra el canvas 1:1 sin desborde a 375 px y 1280 px.
- [ ] `←↑→↓` y `WASD` mueven una celda por pulsación; mantener la tecla repite como máximo cada 110 ms; flechas y `Backspace` no hacen scroll ni navegan.
- [ ] Solo se empuja una caja si la celda siguiente es suelo libre; nunca se tira ni se empujan dos; EMPUJES sube solo al empujar.
- [ ] El nivel 1 tiene 1 caja, los niveles 2–3 tienen 2, 4–5 tienen 3 y desde el 6 tienen 4; los muros interiores crecen de 5 a 12.
- [ ] Dos partidas iniciadas el mismo día UTC generan la misma secuencia de niveles (sin saltos); el PAR de cada nivel es ≥ al número de empujes de una solución encontrada en la prueba.
- [ ] Resolver un nivel suma 100 × k + 10 × max(0, 2 × par − empujes), devuelve 20 s (tope 180) y pasa al siguiente tras 400 ms sin reloj ni entrada.
- [ ] `Z`/`Backspace` deshace un paso por pulsación restaurando EMPUJES; `R` restaura el nivel con EMPUJES 0 sin parar el reloj.
- [ ] `N` resta 15 s y genera otro nivel del mismo número sin puntos; con 15 s o menos no hace nada.
- [ ] El reloj empieza en 120 s; al llegar a 0 emite `onStat("time", 0)` y luego `onGameOver`, y abre el modal con el puntaje correcto; no se emite `onLives`.
- [ ] Con menos de 10 s los bordes de los muros parpadean en rojo.
- [ ] El HUD de React refleja puntaje, nivel, TIEMPO (una vez por segundo), EMPUJES y PAR; no muestra vidas; sin eventos por frame.
- [ ] Pausa (botón y `P`) congela el reloj y la entrada; reanudar sin salto de tiempo.
- [ ] FIN y game over natural abren el modal; teclear en el input (flechas, WASD, `Z`, `R`, `N`, `Backspace`) no mueve, deshace ni salta.
- [ ] Guardar inserta en `scores` con `game_id = 'sokoban'`, nombre y puntaje; sin doble guardado.
- [ ] El puntaje aparece en `/games/sokoban` (top 10) y en una pestaña de `/salon`, sin reiniciar el servidor.
- [ ] "JUGAR DE NUEVO" empieza limpio (puntaje 0, nivel 1, TIEMPO 120, EMPUJES 0, mismo nivel 1 del día, historial vacío).
- [ ] Desmontar en juego cancela rAF y listeners; sin dos loops en StrictMode.
- [ ] Asteroids, Tetris, Arkanoid, Snake y Frogger sin regresión.
- [ ] Sin errores ni warnings de hydration en `/games/sokoban/jugar`.
- [ ] `CLAUDE.md` y `references/implemented-games.md` listan el nuevo juego.

---

## Decisions

- **Sí:** motor nuevo desde cero; **No:** portar código externo (no existe en `references/`).
- **Sí:** niveles procedurales por caminata inversa con tirones; garantizan resolubilidad sin solucionador en el cliente. **No:** niveles fijos (eso es la variante 01) ni generación aleatoria directa (puede ser irresoluble).
- **Sí:** semilla diaria UTC con `mulberry32`; todos juegan los mismos niveles el mismo día y el puntaje es comparable. **No:** `Math.random` (haría el leaderboard una lotería) ni leaderboard diario separado (requeriría cambios de consulta).
- **Sí:** reloj global de 120 s con +20 s por nivel (tope 180) y game over al agotarse; partida corta y número competible sin vidas. **No:** vidas.
- **Sí:** puntaje 100 × k + bonus de empujes frente a `par`; premia profundidad y eficiencia. `par` es la cota de la generación (no el óptimo), por eso el bonus usa `2 × par`.
- **Sí:** deshacer gratis en empujes (solo cuesta tiempo) y `R` sin coste; el reloj ya castiga los errores.
- **Sí:** saltar nivel por 15 s sin avanzar `k`; evita atascos sin regalar profundidad.
- **Sí:** parámetros del generador (`b`, `w`, `t`, 1500 pasos, 0.7, 60 intentos) fijados y simulados offline; ajustables solo editando el spec.
- **Sí:** todo dibujado con primitivas y `PALETTE`; **No:** sprites ni imágenes.
- **Sí:** `cat` PUZZLE y color amarillo (reloj); **Sí:** `.cover-sokoban` nueva.
- **Sí:** canvas 480×480 (10×10 de 48 px) fijo para todos los niveles.
- **Sí:** `sort_order` 7, dejando el 6 a `missile-command` (propuesto en game-jam).
- **No:** sonido, táctil, mouse, HiDPI, skins (specs/subagentes aparte).
- **Sí:** publicar al final (`published = false` hasta verificar).
- **Sí:** leaderboard reutiliza `scores`/`submitScore`; **No:** tablas o columnas nuevas.
- **No:** tests automatizados; verificación manual/Playwright.

---

## Risks

| Risk                                                                                     | Mitigation                                                                                                                     |
| ---------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| Un nivel generado es trivial o, al revés, muy duro para su número.                       | Validez exige `pulls ≥ ceil(t / 2)` y casi todas las cajas fuera de meta; `N` permite saltar por 15 s.                         |
| La generación no converge y bloquea el hilo.                                             | Máximo 60 intentos × 1500 pasos; luego `FALLBACK_LEVEL` verificado. Simulación offline: 0 respaldos en 2026, media 2,6 intentos. |
| Implementación del PRNG diferente entre builds rompe la comparabilidad del día.          | Fórmula de `mulberry32` literal en el spec; paso 2 verifica determinismo con la semilla `20261208`.                            |
| Partidas cruzando la medianoche UTC mezclan semillas.                                    | La semilla se fija en `create`/`restart` y no cambia durante la partida.                                                       |
| Emitir `onStat("time")` por frame satura React.                                          | Emitir solo cuando cambia `Math.ceil(remainingMs / 1000)`.                                                                     |
| `dt` grande tras pausar o cambiar de pestaña consume el reloj.                           | `lastTime` se reinicia al reanudar y tras blur; `dt` capado a 50 ms.                                                           |
| Teclas `Z`, `R`, `N`, `Backspace` o WASD interfieren con el input del modal.             | Ignorar `input/textarea/select`; `preventDefault` solo con juego activo y sin pausa.                                           |
| Doble loop / listeners por StrictMode.                                                   | `destroy` idempotente con bandera `destroyed`; criterio de aceptación.                                                         |
| `sort_order` 7 colisiona si se implementa antes otro juego con ese valor.                | Paso 1 comprueba con `execute_sql` que nadie usa 7; si lo usan, se edita el spec antes de migrar.                              |
| Next 16 difiere del conocimiento previo.                                                 | Paso 1 consulta `node_modules/next/dist/docs/`.                                                                                |

---

## What is **not** in this spec

- Controles táctiles, gamepad virtual, mouse y móvil; HiDPI.
- Skins (classic/neon/retro).
- Sonido y música.
- Leaderboard diario, selector o visualización de semilla.
- Niveles fijos, editor, solucionador en el cliente, detección de bloqueos.
- Vidas, power-ups, modos de dificultad.
- Animación suave entre celdas.
- HUD nativo de texto dentro del canvas y overlays de pausa/game over.
- Cambios de esquema Supabase o del contrato de motores.
- Tests automatizados.

Cada uno, si llega, va en su propio spec.

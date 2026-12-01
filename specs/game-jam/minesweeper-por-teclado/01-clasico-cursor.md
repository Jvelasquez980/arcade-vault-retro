# SPEC GJ-minesweeper-por-teclado-01 — Juego real: MINESWEEPER (variante: clásico con cursor) (motor TS nuevo + canvas en React)

> **Status:** Propuesto
> **Depends on:** SPEC 05, SPEC 06, SPEC 07
> **Date:** 2026-12-01
> **Variant:** 01 de 2 — Buscaminas clásico fiel en un único tablero 16×16 con 40 minas, cursor de teclado, bandera y acorde; 1 vida y bonus por terminar rápido.
> **Objective:** Crear un motor TypeScript de Minesweeper por teclado (variante clásico con cursor) dibujado con primitivas, registrado en `ENGINES`, publicado en el catálogo y con leaderboard en `/games/minesweeper-por-teclado` y `/salon`.

---

## Por qué existe este spec

Variante 01 de 2 de la game jam de Minesweeper por teclado. Es la versión **fiel al Buscaminas clásico** (nivel "intermedio" de Windows): un solo tablero **16×16 con 40 minas**, sin límite de tiempo, primera jugada siempre segura, banderas y **acorde** (descubrir los vecinos de un número ya satisfecho). El ratón se sustituye por un **cursor de celda** que se mueve con flechas/WASD. El puntaje combina celdas descubiertas y un bonus de victoria que decrece con el tiempo, para que el leaderboard ordene por "más lejos y más rápido". Se distingue de la variante 02 (campaña de tableros 12×12 cada vez más densos con cuenta atrás global, escáner y niveles).

**No hay código original que portar** ni assets: `references/started-games/` solo trae Asteroids, Tetris y Arkanoid, y `references/snake-assets/` es de Snake. El motor se escribe desde cero con el patrón `createX(canvas, events) → GameController` de SPEC 05/07 (referencia vigente: `lib/games/snake/engine.ts`) y se dibuja todo con rectángulos, arcos y texto de Canvas 2D. No existe clase cover para este juego en `app/globals.css`; se crea `.cover-minesweeper-por-teclado`.

Decisiones fijadas por el agente (no se reabren): `id` `minesweeper-por-teclado`, título `MINESWEEPER`, `cat` `PUZZLE`, color `cyan`, `sort_order` **7** (siguiente libre: frogger = 5 implementado y `missile-command` = 6 reservado por sus specs de game jam), dificultad 2, tags `CLÁSICO` y `LÓGICA`, 1 jugador, teclado. Canvas **576×576** (1:1), rejilla **16×16 de 36 px**. **1 vida** (`initialLives: 1`), sin niveles, stats extra `MINAS` y `TIEMPO`. Sin sonido, sin imágenes. Sin ratón (el juego existe para jugarse con teclado).

Reglas definidas por este spec: ver "Reglas del juego" en Data model. No se inventan reglas en implementación.

---

## Scope

**In:**

- Motor `lib/games/minesweeper-por-teclado/engine.ts`: sin globals de módulo; exporta `minesweeperDef: GameEngineDef` con `createMinesweeper(canvas, events) → GameController`.
- Módulo `lib/games/minesweeper-por-teclado/board.ts`: funciones puras sin acceso a DOM — `createBoard(cols, rows)`, `placeMines(board, mines, safeX, safeY, rand)` (excluye el 3×3 alrededor de la primera celda), `countAdjacent(board)`, `floodReveal(board, x, y) → number` (BFS iterativo, devuelve celdas descubiertas), `chord(board, x, y) → { revealed: number; hitMine: { x, y } | null }`, `winBonus(seconds)`.
- Módulo `lib/games/minesweeper-por-teclado/draw.ts`: `drawCell`, `drawNumber`, `drawFlag`, `drawMine`, `drawCursor` con primitivas Canvas 2D. Todos los colores salen de una constante `PALETTE` del motor (facilita el spec de skins posterior).
- Entrada `"minesweeper-por-teclado"` en `lib/games/registry.ts`.
- Clase `.cover-minesweeper-por-teclado` en `app/globals.css`: fondo `linear-gradient(135deg,#001a2a,#0a0a18)`; `::after` con una rejilla 5×5 de celdas (`repeating-linear-gradient` de líneas `#00f5ff` al 35 %) y una mina central (círculo blanco con halo `#00f5ff`); `::before` con un cuadrado de cursor de borde `#ffe600`.
- Migración `add_game_minesweeper_por_teclado`: `insert` en `games` (`published = false`), luego `update` a `true` al verificar. Registrar la migración en la tabla de `references/production/prod-setup.md`.
- Canvas lógico **576×576**.
- HUD de React: puntaje, **1 vida** (baja a 0 al pisar una mina), stats extra `mines` ("MINAS", `int`) y `time` ("TIEMPO", `seconds`). Sin nivel.
- Sin HUD nativo de texto en el canvas: solo tablero, números, banderas, minas y cursor.
- Controles: `←↑→↓` y `WASD` mueven el cursor; `Espacio`, `Enter` o `J` descubren (o hacen acorde sobre un número); `F` o `K` ponen/quitan bandera. `P` (pausa) la maneja React.
- Leaderboard: sin cambios de código; usa `submitScore` y `scores.game_id = 'minesweeper-por-teclado'`.
- Actualizar `CLAUDE.md` (lista de motores y specs) y `references/implemented-games.md` (fila `minesweeper-por-teclado`).

**Out of scope (para specs futuras):**

- Ratón/clic, controles táctiles y gamepad virtual (`touch` en el def; lo añade `mobile-porter`), HiDPI.
- Skins (`skins.ts`; lo añade `skin-designer`).
- Sonido y música.
- Selector de dificultad (principiante/experto), tableros de otro tamaño, marca `?`.
- Varios tableros, niveles, cuenta atrás o power-ups (eso es la variante 02).
- Cambios de esquema Supabase y del contrato `GameEvents`.
- Tests automatizados (no hay runner).

---

## Data model

Fila de catálogo:

    insert into public.games
      (id, title, short, long, cat, color, cover, players_min, players_max, controls, tags, difficulty, sort_order, published)
    values
      ('minesweeper-por-teclado', 'MINESWEEPER', 'Despeja el campo minado sin soltar el teclado.',
       'Mueve el cursor con las flechas o WASD, descubre casillas con Espacio y marca minas con F. Los números indican cuántas minas tocan cada casilla; sobre un número ya rodeado de banderas, Espacio descubre a la vez todos sus vecinos. Tablero de 16×16 con 40 minas y una sola vida: cada casilla segura suma 10 puntos y despejar el tablero rápido da un gran bonus.',
       'PUZZLE', 'cyan', 'cover-minesweeper-por-teclado', 1, 1, '{keyboard}', '{CLÁSICO,LÓGICA}', 2, 7, false);

Definición del motor:

    export const minesweeperDef: GameEngineDef = {
      width: 576, height: 576,
      initialLives: 1,
      stats: [
        { key: "mines", label: "MINAS", color: "magenta", format: "int" },
        { key: "time", label: "TIEMPO", color: "cyan", format: "seconds" },
      ],
      create: createMinesweeper,
    };

Estado interno (dentro de `createMinesweeper`): `cells: { mine: boolean; adj: number; state: "hidden" | "revealed" | "flagged" }[]` (256, índice `y * 16 + x`), `cursor { x, y }`, `minesPlaced` (false hasta la primera jugada), `flags`, `revealedSafe`, `score`, `elapsedMs`, `timerOn`, `lastSecondEmitted`, `exploded { x, y } | null`, `won`, `pulseMs` (animación del cursor), `paused`, `finished`, `lastTime`, `rafId`, `destroyed`.

Convenciones fijas (heredadas de SPEC 05):

- Eventos solo al cambiar el valor, nunca por frame: `onScore`, `onLives`, `onStat("mines", n)`, `onStat("time", s)`. Al iniciar/reiniciar se emiten `onScore(0)`, `onLives(1)`, `onStat("mines", 40)`, `onStat("time", 0)`.
- `onStat("time", s)` se emite solo cuando cambia `Math.floor(elapsedMs / 1000)` (una vez por segundo; el HUD lo muestra como `12.0s`). `onStat("mines", n)` con `n = 40 − flags` solo al poner/quitar bandera; puede ser negativo si hay más banderas que minas. Valor 0 oculta el stat (contrato de `onStat`); es esperado.
- Game over por mina: `onLives(0)` y luego `onGameOver(score)`; el motor deja de actualizar el temporizador y de reaccionar a teclas. El último frame (con todas las minas a la vista) queda en el canvas.
- Victoria (todas las 216 celdas seguras descubiertas): se suma el bonus y `onScore(score)`, luego `onGameOver(score)` sin cambiar vidas; mismo comportamiento de parada.
- Se ignoran `keydown/keyup` con target `input/textarea/select`; `preventDefault` en flechas, `Espacio` y `Enter` solo con el juego activo y sin pausa. Las teclas se reconocen por `e.code` (`ArrowUp`, `KeyW`, `Space`, `Enter`, `KeyJ`, `KeyF`, `KeyK`…), independiente de mayúsculas. No se filtra `e.isTrusted`.
- Movimiento acepta `e.repeat` (mantener una flecha recorre la fila); descubrir y bandera ignoran `e.repeat` (una acción por pulsación).
- Pausa/blur detienen el temporizador; al reanudar se reinicia `lastTime`; `dt` capado a **50 ms**.
- `destroy()` idempotente y seguro en StrictMode; cancela rAF y listeners (`keydown`, `blur`). No hay recursos asíncronos: el loop arranca en `create`.
- Sin overlays de pausa ni game over dentro del canvas.

**Reglas del juego:**

- **Tablero:** 16 columnas × 16 filas, celda 36 px, origen (0,0) arriba a la izquierda. **40 minas**. Cursor inicial en **(7,7)**.
- **Cursor:** cada pulsación de dirección mueve 1 celda; en el borde no se mueve (sin wrap). Mover el cursor no cambia el puntaje ni arranca el temporizador.
- **Primera jugada:** las minas no existen hasta la primera acción de descubrir. En ese momento se colocan 40 minas al azar (Fisher-Yates sobre las celdas candidatas) excluyendo la celda del cursor y sus 8 vecinas; se calculan los `adj` y arranca el temporizador (`timerOn = true`). Así la primera celda siempre es un 0 y abre una zona.
- **Descubrir** (`Espacio`/`Enter`/`J`) sobre la celda del cursor:
  - `flagged`: se ignora.
  - `hidden` sin mina: se descubre; si `adj = 0` se expande por BFS a todas las vecinas conectadas (las `flagged` no se descubren ni propagan). **+10 puntos por cada celda segura descubierta** (incluidas las de la expansión).
  - `hidden` con mina: `exploded = cursor`, se revelan todas las minas, las banderas mal puestas se marcan con una X → game over.
  - `revealed` con `adj > 0` (**acorde**): si el número de banderas vecinas es exactamente `adj`, se descubren todas las vecinas `hidden` como si se descubriera cada una (con expansión y puntos). Si alguna tiene mina → game over (la primera mina encontrada en orden de fila es `exploded`). Si el número de banderas no coincide, no pasa nada.
  - `revealed` con `adj = 0`: no pasa nada.
- **Bandera** (`F`/`K`): alterna `hidden` ↔ `flagged` en la celda del cursor; en `revealed` no hace nada. Antes de la primera jugada también se puede marcar (la celda marcada sigue siendo candidata a mina). Las banderas no dan ni quitan puntos.
- **Temporizador:** `elapsedMs` suma `dt` solo con `timerOn`, sin pausa y sin `finished`. El TIEMPO del HUD se limita a **999** s (el temporizador sigue corriendo internamente pero no se emiten valores mayores).
- **Victoria:** cuando `revealedSafe = 216`. Bonus = **2000 + 10 × max(0, 300 − s)** con `s = Math.floor(elapsedMs / 1000)` (ej.: terminar en 120 s suma 2000 + 1800). Todas las minas sin bandera se marcan con bandera y `onStat("mines", 0)`.
- **Puntaje máximo teórico:** 2160 (celdas) + 2000 + 3000 = **7160**.
- **Dibujo:** fondo `#05050f`. Celda oculta: relleno `#16264a` con bisel de 3 px (`#2e4a7a` arriba/izquierda, `#0b1426` abajo/derecha). Celda descubierta: `#0a0a18` con borde 1 px `#16213a`. Números en negrita 22 px monoespaciada, centrados: 1 `#00f5ff`, 2 `#39ff14`, 3 `#ff3355`, 4 `#b388ff`, 5 `#ffe600`, 6 `#ff2bd6`, 7 `#ffffff`, 8 `#8a8a9a`. Bandera: mástil blanco de 16 px y triángulo `#ff2bd6`. Mina: círculo `#ffffff` de radio 9 con 8 púas de 4 px; la mina pisada tiene la celda en `#ff3355`. Bandera errónea: X `#ff3355` de 2 px sobre la bandera. Cursor: rectángulo con trazo 3 px `#ffe600` inset 2 px, alfa oscilando entre 0.55 y 1 a **2 Hz** (`pulseMs`; se congela en pausa y al terminar queda a alfa 1).

---

## Implementation plan

1. Leer `node_modules/next/dist/docs/01-app/` según `AGENTS.md` y `lib/games/snake/engine.ts` (patrón vigente). Crear `.cover-minesweeper-por-teclado` en `app/globals.css`. Aplicar migración `add_game_minesweeper_por_teclado` con `published = false` (`mcp__supabase__apply_migration`) y registrarla en `references/production/prod-setup.md`. Verificar: `execute_sql` `select * from games where id = 'minesweeper-por-teclado'` muestra la fila con `sort_order = 7`; `npm run build`.
2. Crear `lib/games/minesweeper-por-teclado/board.ts`. Verificar: `npm run lint`; con un `rand` fijo, `placeMines` nunca pone minas en el 3×3 de la celda segura y coloca exactamente 40; `winBonus(120) = 3800`, `winBonus(400) = 2000`.
3. Crear `lib/games/minesweeper-por-teclado/draw.ts`. Verificar: `npm run lint`.
4. Crear `lib/games/minesweeper-por-teclado/engine.ts` y exportar `minesweeperDef`. Verificar: `npm run lint` y `npm run build`.
5. Registrar `"minesweeper-por-teclado"` en `lib/games/registry.ts`. Verificar: `/games/minesweeper-por-teclado/jugar` carga el canvas (con `published = false` la ficha da 404; probar `/jugar`).
6. Verificación en navegador (Playwright o manual): mover el cursor por los bordes, primera jugada abre zona, expansión de ceros, banderas y MINAS en el HUD, acorde correcto e incorrecto, pisar una mina (revelado de minas y X en banderas erróneas), ganar un tablero (bonus y banderas automáticas), TIEMPO en el HUD, pausa (botón y `P`), FIN, guardar puntaje, "JUGAR DE NUEVO", consola limpia.
7. `update games set published = true where id = 'minesweeper-por-teclado'` (registrar también en `prod-setup.md`). Verificar: tarjeta en `/games` y home, ficha, puntaje en top 10 y pestaña en `/salon`. Borrar filas de prueba de `scores`; `get_advisors` sin advertencias nuevas.
8. Actualizar `CLAUDE.md` y `references/implemented-games.md`; `npm run lint` y `npm run build`.

---

## Acceptance criteria

- [ ] `npm run lint` y `npm run build` terminan sin errores.
- [ ] `games` contiene `minesweeper-por-teclado` con `published = true` y los metadatos del spec (`sort_order` 7); `get_advisors` sin nuevas advertencias.
- [ ] La tarjeta (con `.cover-minesweeper-por-teclado`), la ficha `/games/minesweeper-por-teclado` y el home muestran el juego desde la BD (1 jugador, teclado, tags `CLÁSICO`/`LÓGICA`, dificultad 2, color cyan, categoría PUZZLE).
- [ ] `/games/minesweeper-por-teclado/jugar` muestra el canvas 1:1 sin desborde a 375 px y 1280 px.
- [ ] El cursor empieza en (7,7); `←↑→↓` y `WASD` lo mueven 1 celda, no atraviesa los bordes y mantener la tecla lo desplaza; las flechas y `Espacio` no hacen scroll.
- [ ] La primera jugada nunca pisa mina, siempre abre un 0 con expansión y arranca el TIEMPO; antes de ella el TIEMPO sigue en 0.
- [ ] Cada celda segura descubierta suma exactamente 10 puntos, también las abiertas por expansión o acorde.
- [ ] `F`/`K` alterna la bandera; una celda con bandera no se descubre con `Espacio`; MINAS del HUD baja/sube en 1 por bandera (empieza en 40).
- [ ] Acorde: sobre un número con tantas banderas vecinas como su valor descubre sus vecinas ocultas; con un número distinto de banderas no hace nada; con una bandera mal puesta pisa la mina y termina.
- [ ] Pisar una mina muestra todas las minas, la pisada en rojo y X sobre banderas erróneas; emite `onLives(0)` y luego `onGameOver` y abre el modal con el puntaje correcto.
- [ ] Ganar suma 2000 + 10 × max(0, 300 − s), marca todas las minas con bandera y abre el modal sin cambiar la vida (sigue en 1).
- [ ] El HUD de React refleja puntaje, vida (1 → 0), MINAS y TIEMPO (1 evento por segundo, máx. 999); sin eventos por frame.
- [ ] Pausa (botón y `P`) congela TIEMPO y la animación del cursor e ignora teclas de juego; reanudar sin salto de tiempo.
- [ ] FIN y game over natural abren el modal con el puntaje correcto; teclear en el input (flechas, WASD, `F`, `J`, `K`, espacio, `Enter`) no mueve el cursor ni descubre.
- [ ] Guardar inserta en `scores` con `game_id = 'minesweeper-por-teclado'`, nombre y puntaje; sin doble guardado.
- [ ] El puntaje aparece en `/games/minesweeper-por-teclado` (top 10) y en una pestaña de `/salon`, sin reiniciar el servidor.
- [ ] "JUGAR DE NUEVO" empieza limpio (puntaje 0, vida 1, MINAS 40, TIEMPO 0, cursor en (7,7), tablero oculto y minas sin colocar).
- [ ] Desmontar en juego cancela rAF y listeners; sin dos loops en StrictMode.
- [ ] Asteroids, Tetris, Arkanoid, Snake y Frogger sin regresión.
- [ ] Sin errores ni warnings de hydration en `/games/minesweeper-por-teclado/jugar`.
- [ ] `CLAUDE.md`, `references/implemented-games.md` y `references/production/prod-setup.md` actualizados.

---

## Decisions

- **Sí:** motor nuevo desde cero con reglas del Buscaminas clásico; **No:** portar código externo (no existe en `references/`).
- **Sí:** todo dibujado con primitivas Canvas 2D; **No:** sprites ni imágenes (sin carga asíncrona, el loop arranca en `create`).
- **Sí:** cursor de celda por teclado como sustituto del ratón; **No:** clic de ratón (el juego se define como "por teclado"; ratón y táctil van aparte).
- **Sí:** tablero único 16×16 / 40 minas (intermedio clásico); **No:** selector de dificultad ni varios tableros.
- **Sí:** primera jugada segura con 3×3 libre; evita derrotas por azar puro, que arruinarían el leaderboard.
- **Sí:** acorde; es la técnica que hace jugable el Buscaminas rápido y encaja con una sola tecla de acción.
- **Sí:** 1 vida (`initialLives: 1`) para que el HUD muestre el estado; **No:** vidas extra ni "deshacer".
- **Sí:** puntaje = 10 por celda segura + bonus de victoria 2000 + 10 × max(0, 300 − s); recompensa progreso aunque se pierda y velocidad al ganar.
- **Sí:** stats `MINAS` (restantes según banderas) y `TIEMPO`; **No:** `showLevel` (no hay niveles).
- **Sí:** cursor sin wrap (fiel al tablero clásico); **No:** saltos de varias celdas.
- **No:** ocultar el tablero en pausa (convención sin overlays); se acepta que la pausa congele el tiempo con el tablero visible.
- **Sí:** `cat` PUZZLE, color cyan, dificultad 2; **Sí:** `.cover-minesweeper-por-teclado` nueva.
- **Sí:** canvas 576×576 (16 × 36 px) para números legibles a 375 px.
- **Sí:** valores de balance (minas, puntos, bonus, tope de 999 s) fijados en este spec, ajustables solo editándolo.
- **No:** sonido, táctil, ratón, HiDPI, skins (specs/subagentes aparte).
- **Sí:** publicar al final (`published = false` hasta verificar).
- **Sí:** leaderboard reutiliza `scores`/`submitScore`; **No:** tablas o columnas nuevas.
- **No:** tests automatizados; verificación manual/Playwright.

---

## Risks

| Risk                                                                                     | Mitigation                                                                                                     |
| ---------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- |
| Expansión recursiva de ceros desborda la pila.                                           | BFS iterativo con cola y marca de visitado en `floodReveal`.                                                   |
| Puntos duplicados al descubrir dos veces la misma celda (expansión + acorde).            | Solo suma la transición `hidden → revealed`; `floodReveal` y `chord` devuelven el número de celdas nuevas.     |
| La pausa permite pensar sin que corra el TIEMPO.                                         | Riesgo aceptado (convención sin overlays); el bonus solo depende del tiempo y el puntaje base no cambia.       |
| Emitir `onStat("time")` por frame satura React.                                          | Emitir solo cuando cambia `Math.floor(elapsedMs / 1000)`; nada mientras `timerOn` es false.                    |
| `dt` grande tras pausar o cambiar de pestaña suma segundos de golpe.                     | `lastTime` se reinicia al reanudar y tras blur; `dt` capado a 50 ms; el temporizador se detiene en blur.       |
| Flechas, WASD, `F`/`J`/`K`, espacio o `Enter` interfieren con el input del modal.        | Ignorar `input/textarea/select`; `preventDefault` solo con juego activo y sin pausa.                           |
| Autorrepetición de `Espacio` descubre varias celdas o hace acordes en cadena.            | Descubrir y bandera ignoran `e.repeat`; solo el movimiento lo acepta.                                          |
| Doble loop / listeners por StrictMode.                                                   | `destroy` idempotente con bandera `destroyed`; criterio de aceptación.                                         |
| El id con guiones requiere comillas en `ENGINES` y rutas de carpeta.                     | Clave `"minesweeper-por-teclado"` entre comillas; carpeta homónima en `lib/games/`; migración con `_`.          |
| Next 16 difiere del conocimiento previo.                                                 | Paso 1 consulta `node_modules/next/dist/docs/`.                                                                |

---

## What is **not** in this spec

- Ratón, controles táctiles, gamepad virtual y móvil; HiDPI.
- Skins (classic/neon/retro).
- Sonido y música.
- Selector de dificultad, tableros de otro tamaño, marca `?`, deshacer.
- Campaña de tableros, niveles, cuenta atrás, escáner o power-ups.
- HUD nativo de texto dentro del canvas y overlays de pausa/game over.
- Cambios de esquema Supabase o del contrato de motores.
- Tests automatizados.

Cada uno, si llega, va en su propio spec.

# SPEC GJ-minesweeper-por-teclado-02 — Juego real: MINESWEEPER (variante: campaña contrarreloj) (motor TS nuevo + canvas en React)

> **Status:** Propuesto
> **Depends on:** SPEC 05, SPEC 06, SPEC 07
> **Date:** 2026-12-01
> **Variant:** 02 de 2 — Campaña de tableros 12×12 cada vez más minados contra una cuenta atrás global que se recarga al despejar, con un escáner por tablero y cursor con wrap; 1 vida.
> **Objective:** Crear un motor TypeScript de Minesweeper por teclado (variante campaña contrarreloj) dibujado con primitivas, registrado en `ENGINES`, publicado en el catálogo y con leaderboard en `/games/minesweeper-por-teclado` y `/salon`.

---

## Por qué existe este spec

Variante 02 de 2 de la game jam de Minesweeper por teclado. Convierte el Buscaminas en un **arcade de supervivencia**: tableros pequeños (**12×12**) que se encadenan, cada **nivel** con más minas, y una **cuenta atrás global** de 60 s que solo se recarga despejando tableros. La partida termina al pisar una mina **o** al agotarse el tiempo, así que siempre es corta. Para compensar la presión del reloj hay un **escáner** por tablero (revela con seguridad un 3×3) y el cursor hace **wrap** en los bordes para cruzar el tablero rápido con teclado. Se distingue de la variante 01 (un solo tablero 16×16 clásico, sin límite de tiempo, sin niveles ni escáner, bonus por rapidez al ganar).

**No hay código original que portar** ni assets: `references/started-games/` solo trae Asteroids, Tetris y Arkanoid, y `references/snake-assets/` es de Snake. El motor se escribe desde cero con el patrón `createX(canvas, events) → GameController` de SPEC 05/07 (referencia vigente: `lib/games/snake/engine.ts`) y se dibuja todo con rectángulos, arcos y texto de Canvas 2D. No existe clase cover para este juego en `app/globals.css`; se crea `.cover-minesweeper-por-teclado`.

Decisiones fijadas por el agente (no se reabren): `id` `minesweeper-por-teclado`, título `MINESWEEPER`, `cat` `ARCADE`, color `magenta`, `sort_order` **7** (siguiente libre: frogger = 5 implementado y `missile-command` = 6 reservado por sus specs de game jam), dificultad 3, tags `CONTRARRELOJ` y `LÓGICA`, 1 jugador, teclado. Canvas **600×600** (1:1), rejilla **12×12 de 50 px**. **1 vida** (`initialLives: 1`), **nivel = tablero** (`showLevel: true`), stats extra `TIEMPO`, `MINAS` y `ESCÁNER`. Sin sonido, sin imágenes. Sin ratón.

Reglas definidas por este spec: ver "Reglas del juego" en Data model. No se inventan reglas en implementación.

---

## Scope

**In:**

- Motor `lib/games/minesweeper-por-teclado/engine.ts`: sin globals de módulo; exporta `minesweeperDef: GameEngineDef` con `createMinesweeper(canvas, events) → GameController`.
- Módulo `lib/games/minesweeper-por-teclado/board.ts`: funciones puras sin acceso a DOM — `createBoard(size)`, `minesFor(level)`, `placeMines(board, mines, safeX, safeY, rand)` (excluye el 3×3 alrededor de la primera celda), `floodReveal(board, x, y) → number` (BFS iterativo), `chord(board, x, y) → { revealed: number; hitMine: { x, y } | null }`, `scan(board, x, y) → { revealed: number; flagged: number } | null`, `cellPoints(level)`, `clearBonus(level, secondsLeft)`.
- Módulo `lib/games/minesweeper-por-teclado/draw.ts`: `drawCell`, `drawNumber`, `drawFlag`, `drawMine`, `drawCursor`, `drawScanFlash` con primitivas Canvas 2D. Todos los colores salen de una constante `PALETTE` del motor (facilita el spec de skins posterior).
- Entrada `"minesweeper-por-teclado"` en `lib/games/registry.ts`.
- Clase `.cover-minesweeper-por-teclado` en `app/globals.css`: fondo `radial-gradient(circle at 50% 50%,#2a0030,#0a0a18)`; `::after` con una rejilla 4×4 (`repeating-linear-gradient` de líneas `#ff2bd6` al 35 %) y una mina central blanca con halo `#ff2bd6`; `::before` con un arco de reloj (borde `#ffe600` de 3/4 de círculo) en la esquina superior derecha.
- Migración `add_game_minesweeper_por_teclado`: `insert` en `games` (`published = false`), luego `update` a `true` al verificar. Registrar la migración en la tabla de `references/production/prod-setup.md`.
- Canvas lógico **600×600**.
- HUD de React: puntaje, **1 vida**, **nivel**, stats extra `time` ("TIEMPO", `seconds`), `mines` ("MINAS", `int`) y `scan` ("ESCÁNER", `int`).
- Sin HUD nativo de texto en el canvas: solo tablero, números, banderas, minas, cursor y destello del escáner.
- Controles: `←↑→↓` y `WASD` mueven el cursor (con wrap); `Espacio`, `Enter` o `J` descubren (o hacen acorde sobre un número); `F` o `K` ponen/quitan bandera; `E` o `L` usan el escáner. `P` (pausa) la maneja React.
- Leaderboard: sin cambios de código; usa `submitScore` y `scores.game_id = 'minesweeper-por-teclado'`.
- Actualizar `CLAUDE.md` (lista de motores y specs) y `references/implemented-games.md` (fila `minesweeper-por-teclado`).

**Out of scope (para specs futuras):**

- Ratón/clic, controles táctiles y gamepad virtual (`touch` en el def; lo añade `mobile-porter`), HiDPI.
- Skins (`skins.ts`; lo añade `skin-designer`).
- Sonido y música.
- Tablero único sin límite de tiempo y selector de dificultad (eso es la variante 01), marca `?`.
- Otros power-ups (vidas extra, congelar tiempo, deshacer).
- Cambios de esquema Supabase y del contrato `GameEvents`.
- Tests automatizados (no hay runner).

---

## Data model

Fila de catálogo:

    insert into public.games
      (id, title, short, long, cat, color, cover, players_min, players_max, controls, tags, difficulty, sort_order, published)
    values
      ('minesweeper-por-teclado', 'MINESWEEPER', 'Despeja tableros minados contra el reloj.',
       'Mueve el cursor con las flechas o WASD, descubre casillas con Espacio, marca minas con F y usa una vez por tablero el escáner (E) para asegurar un 3×3. Cada tablero despejado suma un bonus, recarga 20 segundos y abre otro con más minas. Una sola vida: pisar una mina o quedarte sin tiempo termina la partida.',
       'ARCADE', 'magenta', 'cover-minesweeper-por-teclado', 1, 1, '{keyboard}', '{CONTRARRELOJ,LÓGICA}', 3, 7, false);

Definición del motor:

    export const minesweeperDef: GameEngineDef = {
      width: 600, height: 600,
      initialLives: 1,
      showLevel: true,
      stats: [
        { key: "time", label: "TIEMPO", color: "yellow", format: "seconds" },
        { key: "mines", label: "MINAS", color: "magenta", format: "int" },
        { key: "scan", label: "ESCÁNER", color: "green", format: "int" },
      ],
      create: createMinesweeper,
    };

Estado interno (dentro de `createMinesweeper`): `cells: { mine: boolean; adj: number; state: "hidden" | "revealed" | "flagged" }[]` (144, índice `y * 12 + x`), `cursor { x, y }`, `level`, `mineCount`, `minesPlaced`, `flags`, `revealedSafe`, `scanCharges` (0 o 1), `scanFlash { x, y, ms } | null`, `score`, `remainingMs`, `timerOn`, `lastSecondEmitted`, `phase: "playing" | "cleared"`, `clearedMs`, `exploded { x, y } | null`, `pulseMs`, `paused`, `finished`, `lastTime`, `rafId`, `destroyed`.

Convenciones fijas (heredadas de SPEC 05):

- Eventos solo al cambiar el valor, nunca por frame: `onScore`, `onLives`, `onLevel`, `onStat("time", s)`, `onStat("mines", n)`, `onStat("scan", n)`. Al iniciar/reiniciar se emiten `onScore(0)`, `onLives(1)`, `onLevel(1)`, `onStat("time", 60)`, `onStat("mines", 14)`, `onStat("scan", 1)`.
- `onStat("time", s)` con `s = Math.ceil(remainingMs / 1000)`, solo cuando `s` cambia (una vez por segundo y al recargar). `onStat("mines", mineCount − flags)` al poner/quitar bandera, al escanear y al empezar tablero. `onStat("scan", n)` al gastar y al recargar el escáner. Valor 0 oculta el stat (contrato de `onStat`): ESCÁNER desaparece al gastarlo y es esperado.
- Game over (mina o tiempo agotado): `onLives(0)` y luego `onGameOver(score)`; el motor deja de actualizar y de reaccionar a teclas. El último frame queda en el canvas.
- Se ignoran `keydown/keyup` con target `input/textarea/select`; `preventDefault` en flechas, `Espacio` y `Enter` solo con el juego activo y sin pausa. Las teclas se reconocen por `e.code` (`ArrowUp`, `KeyW`, `Space`, `Enter`, `KeyJ`, `KeyF`, `KeyK`, `KeyE`, `KeyL`…). No se filtra `e.isTrusted`.
- Movimiento acepta `e.repeat`; descubrir, bandera y escáner ignoran `e.repeat` (una acción por pulsación).
- Pausa/blur detienen la cuenta atrás y la transición `cleared`; al reanudar se reinicia `lastTime`; `dt` capado a **50 ms**.
- `destroy()` idempotente y seguro en StrictMode; cancela rAF y listeners (`keydown`, `blur`). No hay recursos asíncronos: el loop arranca en `create`.
- Sin overlays de pausa ni game over dentro del canvas.

**Reglas del juego:**

- **Tablero:** 12×12, celda 50 px. Minas por nivel: `minesFor(level) = min(14 + 3 × (level − 1), 40)` (nivel 1: 14, nivel 2: 17, nivel 5: 26, nivel 9 en adelante: 38 → 40 desde nivel 10). Celdas seguras = `144 − minesFor(level)`.
- **Cursor:** empieza en **(5,5)** en cada tablero; cada pulsación mueve 1 celda; al salir por un borde aparece por el opuesto (**wrap**).
- **Primera jugada de cada tablero:** las minas se colocan al primer descubrir del tablero (Fisher-Yates) excluyendo la celda del cursor y sus 8 vecinas; siempre abre un 0.
- **Cuenta atrás:** `remainingMs` empieza en **60 000**. En el nivel 1 arranca con la primera jugada; desde el nivel 2 corre desde que aparece el tablero. Solo baja en `phase = "playing"`, sin pausa y sin `finished`. Al llegar a 0 → game over.
- **Descubrir** (`Espacio`/`Enter`/`J`) sobre la celda del cursor:
  - `flagged`: se ignora.
  - `hidden` sin mina: se descubre con expansión BFS de ceros (las `flagged` no se descubren ni propagan). **+`cellPoints(level)` = 5 × level puntos por cada celda segura descubierta**.
  - `hidden` con mina: `exploded = cursor`, se revelan todas las minas y se marcan con X las banderas erróneas → game over.
  - `revealed` con `adj > 0` (**acorde**): si las banderas vecinas son exactamente `adj`, descubre todas sus vecinas `hidden` (con expansión y puntos); si alguna es mina → game over. Si no coincide, nada.
- **Bandera** (`F`/`K`): alterna `hidden` ↔ `flagged`; no da ni quita puntos.
- **Escáner** (`E`/`L`): 1 carga por tablero. Se ignora si `scanCharges = 0`, si las minas aún no están colocadas o si el 3×3 centrado en el cursor (recortado al tablero, sin wrap) no tiene celdas `hidden` ni `flagged`. Al usarlo, en ese 3×3: las minas pasan a `flagged`; las celdas seguras `hidden` o `flagged` pasan a `revealed` **sin expansión**, sumando `cellPoints(level)` cada una. `scanCharges = 0`, `onStat("scan", 0)`, `onStat("mines", …)`, y `scanFlash` dibuja el 3×3 con borde `#39ff14` durante **400 ms**. Puede completar el tablero.
- **Tablero despejado:** cuando `revealedSafe = 144 − mineCount`: bonus `clearBonus(level, s) = 100 × level + 10 × s` con `s = Math.ceil(remainingMs / 1000)` antes de recargar; luego `remainingMs = min(remainingMs + 20 000, 99 000)` y `onStat("time", …)`. Todas las minas se marcan con bandera, `phase = "cleared"` durante **1000 ms** (cuenta atrás congelada, teclas de juego ignoradas). Al terminar: `level + 1` → `onLevel`, tablero nuevo oculto sin minas, cursor en (5,5), `scanCharges = 1` → `onStat("scan", 1)`, `onStat("mines", minesFor(level))`.
- **Sin final por victoria:** los niveles no tienen tope; la partida solo acaba por mina o por tiempo.
- **Ejemplo de balance:** despejar el nivel 1 (130 celdas × 5 = 650) con 35 s restantes suma 650 + 100 + 350 = 1100 y deja 55 s para el nivel 2.
- **Dibujo:** fondo `#0a0010`. Celda oculta: `#2a0a3a` con bisel de 4 px (`#4a1a66` arriba/izquierda, `#14031d` abajo/derecha). Celda descubierta: `#0a0a18` con borde 1 px `#24123a`; durante `cleared` las descubiertas se tiñen `#0d2a14`. Números en negrita 28 px monoespaciada: 1 `#00f5ff`, 2 `#39ff14`, 3 `#ff3355`, 4 `#b388ff`, 5 `#ffe600`, 6 `#ff2bd6`, 7 `#ffffff`, 8 `#8a8a9a`. Bandera: mástil blanco de 22 px y triángulo `#ffe600`. Mina: círculo `#ffffff` de radio 12 con 8 púas de 5 px; la pisada con celda `#ff3355`. Bandera errónea: X `#ff3355`. Cursor: trazo 4 px `#ff2bd6` inset 3 px, alfa 0.55–1 a **2 Hz**; cuando quedan ≤ 10 s el cursor pasa a `#ff3355` y oscila a **4 Hz**.

---

## Implementation plan

1. Leer `node_modules/next/dist/docs/01-app/` según `AGENTS.md` y `lib/games/snake/engine.ts` (patrón vigente). Crear `.cover-minesweeper-por-teclado` en `app/globals.css`. Aplicar migración `add_game_minesweeper_por_teclado` con `published = false` (`mcp__supabase__apply_migration`) y registrarla en `references/production/prod-setup.md`. Verificar: `execute_sql` `select * from games where id = 'minesweeper-por-teclado'` muestra la fila con `sort_order = 7`; `npm run build`.
2. Crear `lib/games/minesweeper-por-teclado/board.ts`. Verificar: `npm run lint`; `minesFor(1) = 14`, `minesFor(5) = 26`, `minesFor(10) = 40`, `minesFor(30) = 40`, `cellPoints(3) = 15`, `clearBonus(2, 40) = 600`; con `rand` fijo, `placeMines` respeta el 3×3 seguro.
3. Crear `lib/games/minesweeper-por-teclado/draw.ts`. Verificar: `npm run lint`.
4. Crear `lib/games/minesweeper-por-teclado/engine.ts` y exportar `minesweeperDef`. Verificar: `npm run lint` y `npm run build`.
5. Registrar `"minesweeper-por-teclado"` en `lib/games/registry.ts`. Verificar: `/games/minesweeper-por-teclado/jugar` carga el canvas (con `published = false` la ficha da 404; probar `/jugar`).
6. Verificación en navegador (Playwright o manual): wrap del cursor en los 4 bordes, primera jugada segura, expansión, banderas y MINAS, acorde, escáner (ignorado antes de la primera jugada, gasto, destello, ESCÁNER oculto), despejar un tablero (bonus, +20 s con tope 99, transición de 1 s, nivel 2 con 17 minas y escáner recargado), cursor rojo con ≤ 10 s, game over por tiempo y por mina, pausa (botón y `P`), FIN, guardar puntaje, "JUGAR DE NUEVO", consola limpia.
7. `update games set published = true where id = 'minesweeper-por-teclado'` (registrar también en `prod-setup.md`). Verificar: tarjeta en `/games` y home, ficha, puntaje en top 10 y pestaña en `/salon`. Borrar filas de prueba de `scores`; `get_advisors` sin advertencias nuevas.
8. Actualizar `CLAUDE.md` y `references/implemented-games.md`; `npm run lint` y `npm run build`.

---

## Acceptance criteria

- [ ] `npm run lint` y `npm run build` terminan sin errores.
- [ ] `games` contiene `minesweeper-por-teclado` con `published = true` y los metadatos del spec (`sort_order` 7); `get_advisors` sin nuevas advertencias.
- [ ] La tarjeta (con `.cover-minesweeper-por-teclado`), la ficha `/games/minesweeper-por-teclado` y el home muestran el juego desde la BD (1 jugador, teclado, tags `CONTRARRELOJ`/`LÓGICA`, dificultad 3, color magenta, categoría ARCADE).
- [ ] `/games/minesweeper-por-teclado/jugar` muestra el canvas 1:1 sin desborde a 375 px y 1280 px.
- [ ] El cursor empieza en (5,5); `←↑→↓` y `WASD` lo mueven 1 celda con wrap en los 4 bordes; las flechas y `Espacio` no hacen scroll.
- [ ] El nivel 1 tiene 14 minas; la cuenta atrás muestra 60 y no baja hasta la primera jugada; la primera jugada de cada tablero nunca pisa mina y abre un 0.
- [ ] Cada celda segura descubierta suma 5 × nivel puntos (5 en nivel 1, 10 en nivel 2), también por expansión, acorde o escáner.
- [ ] `F`/`K` alterna bandera y MINAS refleja minas − banderas; el acorde funciona solo con banderas = número.
- [ ] `E`/`L` escanea el 3×3 del cursor una vez por tablero: marca sus minas, descubre sus seguras sin expansión, destella 400 ms y ESCÁNER desaparece del HUD; antes de la primera jugada no hace nada.
- [ ] Despejar un tablero suma 100 × nivel + 10 × segundos restantes, recarga 20 s (tope 99), congela 1 s y abre el siguiente nivel con `minesFor(level)` minas, cursor en (5,5) y ESCÁNER 1.
- [ ] Con ≤ 10 s el cursor pasa a rojo y oscila a 4 Hz.
- [ ] Llegar a 0 s o pisar una mina emite `onLives(0)` y luego `onGameOver` y abre el modal con el puntaje correcto; con mina se ven todas las minas y X en banderas erróneas.
- [ ] El HUD de React refleja puntaje, vida (1 → 0), nivel, TIEMPO, MINAS y ESCÁNER; sin eventos por frame.
- [ ] Pausa (botón y `P`) congela cuenta atrás, transición y animación del cursor e ignora teclas de juego; reanudar sin salto de tiempo.
- [ ] FIN y game over natural abren el modal con el puntaje correcto; teclear en el input (flechas, WASD, `E`, `F`, `J`, `K`, `L`, espacio, `Enter`) no afecta al juego.
- [ ] Guardar inserta en `scores` con `game_id = 'minesweeper-por-teclado'`, nombre y puntaje; sin doble guardado.
- [ ] El puntaje aparece en `/games/minesweeper-por-teclado` (top 10) y en una pestaña de `/salon`, sin reiniciar el servidor.
- [ ] "JUGAR DE NUEVO" empieza limpio (puntaje 0, vida 1, nivel 1, TIEMPO 60 detenido, MINAS 14, ESCÁNER 1, cursor en (5,5), tablero oculto).
- [ ] Desmontar en juego o durante la transición cancela rAF y listeners; sin dos loops en StrictMode.
- [ ] Asteroids, Tetris, Arkanoid, Snake y Frogger sin regresión.
- [ ] Sin errores ni warnings de hydration en `/games/minesweeper-por-teclado/jugar`.
- [ ] `CLAUDE.md`, `references/implemented-games.md` y `references/production/prod-setup.md` actualizados.

---

## Decisions

- **Sí:** motor nuevo desde cero con reglas propias de esta variante; **No:** portar código externo (no existe en `references/`).
- **Sí:** todo dibujado con primitivas Canvas 2D; **No:** sprites ni imágenes (sin carga asíncrona, el loop arranca en `create`).
- **Sí:** campaña de tableros 12×12 con densidad creciente; **No:** tablero único (variante 01). Tableros pequeños = partidas cortas y ritmo arcade.
- **Sí:** cuenta atrás global 60 s con recarga de 20 s y tope 99 s; garantiza game over claro incluso si el jugador se atasca.
- **Sí:** escáner 1 por tablero; reduce las adivinanzas 50/50 bajo presión de tiempo sin eliminar el riesgo. **No:** más power-ups.
- **Sí:** cursor con wrap; con teclado, cruzar el tablero rápido importa más que la fidelidad al clásico.
- **Sí:** primera jugada segura en cada tablero (3×3 libre).
- **Sí:** acorde, igual que el clásico.
- **Sí:** 1 vida (`initialLives: 1`) y `showLevel: true` (nivel = tablero); **No:** vidas extra.
- **Sí:** puntos por celda escalados por nivel (5 × nivel) y bonus de tablero 100 × nivel + 10 × segundos; premian avanzar y ahorrar tiempo.
- **Sí:** stats `TIEMPO`, `MINAS`, `ESCÁNER`; que ESCÁNER se oculte a 0 es aceptable (indica carga gastada).
- **No:** ocultar el tablero en pausa (convención sin overlays); se acepta que la pausa congele la cuenta atrás con el tablero visible.
- **Sí:** `cat` ARCADE, color magenta, dificultad 3; **Sí:** `.cover-minesweeper-por-teclado` nueva.
- **Sí:** canvas 600×600 (12 × 50 px) con celdas grandes y legibles a 375 px.
- **Sí:** valores de balance (minas por nivel, tiempos, puntos, bonus) fijados en este spec, ajustables solo editándolo.
- **No:** sonido, táctil, ratón, HiDPI, skins (specs/subagentes aparte).
- **Sí:** publicar al final (`published = false` hasta verificar).
- **Sí:** leaderboard reutiliza `scores`/`submitScore`; **No:** tablas o columnas nuevas.
- **No:** tests automatizados; verificación manual/Playwright.

---

## Risks

| Risk                                                                                       | Mitigation                                                                                                        |
| ------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------- |
| Con 40 minas en 144 celdas (nivel 10+) aparecen muchas adivinanzas forzadas.               | Escáner por tablero y 3×3 inicial libre; verificar nivel 10 en el paso 6 y ajustar `minesFor` solo editando el spec. |
| Puntos duplicados al descubrir la misma celda por expansión, acorde y escáner.             | Solo suma la transición `hidden`/`flagged → revealed` de celdas seguras; las funciones devuelven celdas nuevas.    |
| Tablero completado a la vez por escáner y acorde dispara dos bonus o dos niveles.          | Comprobar victoria una vez tras cada acción y solo con `phase = "playing"`; `cleared` ignora teclas.              |
| Emitir `onStat("time")` por frame satura React.                                            | Emitir solo cuando cambia `Math.ceil(remainingMs / 1000)`.                                                        |
| `dt` grande tras pausar o cambiar de pestaña agota el tiempo de golpe.                     | `lastTime` se reinicia al reanudar y tras blur; `dt` capado a 50 ms; la cuenta atrás se detiene en blur.          |
| La pausa permite estudiar el tablero sin que corra el reloj.                               | Riesgo aceptado (convención sin overlays); documentado en Decisions.                                              |
| Flechas, WASD, `E`/`F`/`J`/`K`/`L`, espacio o `Enter` interfieren con el input del modal.  | Ignorar `input/textarea/select`; `preventDefault` solo con juego activo y sin pausa.                              |
| Doble loop / listeners o temporizador de transición vivo tras `destroy` (StrictMode).      | La transición se lleva en el propio loop (`clearedMs`), sin `setTimeout`; `destroy` idempotente con `destroyed`.   |
| El id con guiones requiere comillas en `ENGINES` y rutas de carpeta.                       | Clave `"minesweeper-por-teclado"` entre comillas; carpeta homónima en `lib/games/`; migración con `_`.             |
| Next 16 difiere del conocimiento previo.                                                   | Paso 1 consulta `node_modules/next/dist/docs/`.                                                                   |

---

## What is **not** in this spec

- Ratón, controles táctiles, gamepad virtual y móvil; HiDPI.
- Skins (classic/neon/retro).
- Sonido y música.
- Tablero único sin límite de tiempo, selector de dificultad, marca `?`.
- Power-ups adicionales (vidas extra, congelar tiempo, deshacer).
- HUD nativo de texto dentro del canvas y overlays de pausa/game over.
- Cambios de esquema Supabase o del contrato de motores.
- Tests automatizados.

Cada uno, si llega, va en su propio spec.

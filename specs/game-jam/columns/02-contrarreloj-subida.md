# SPEC GJ-columns-02 — Juego real: COLUMNS (variante: contrarreloj con subida) (motor TS nuevo + canvas en React)

> **Status:** Propuesto
> **Depends on:** SPEC 05, SPEC 06, SPEC 07
> **Date:** 2026-12-02
> **Variant:** 02 de 2 — Score attack moderno: 120 s de reloj que se recarga con cadenas, filas basura que suben desde abajo, gema mágica, caída instantánea y 5 colores en un tablero 7×14.
> **Objective:** Crear un motor TypeScript de Columns (variante contrarreloj con subida) dibujado con primitivas, registrado en `ENGINES`, publicado en el catálogo y con leaderboard en `/games/columns` y `/salon`.

---

## Por qué existe este spec

Variante 02 de 2 de la game jam de Columns. Mantiene el núcleo (columna de 3 gemas que se mueve y rota; rachas de 3+ en 4 direcciones; cadenas), pero cambia el objetivo: es un **contrarreloj** de partida corta. El reloj empieza en **120 s** y solo se recarga con **cadenas** y eliminaciones grandes; mientras tanto, **filas basura suben desde abajo** cada pocos segundos y el tablero empieza con 3 filas ya ocupadas. Hay **caída instantánea** y una **gema mágica** que borra un color entero. No hay niveles ni vidas: se pierde al agotarse el reloj o al desbordar. Se distingue de la variante 01 (clásica: tablero 6×13 vacío, 6 colores, niveles cada 35 gemas, sin reloj, sin basura, sin gema mágica, sin caída instantánea).

**No hay código original que portar** ni assets: `references/started-games/` solo trae Asteroids, Tetris y Arkanoid, y `references/snake-assets/` es de Snake. El motor se escribe desde cero con el patrón `createX(canvas, events) → GameController` de SPEC 05/07 (referencia vigente: `lib/games/snake/engine.ts`) y las gemas se dibujan con polígonos y gradientes. No existe clase cover para este juego en `app/globals.css`; se crea `.cover-columns`.

Decisiones fijadas por el agente (no se reabren): `id` `columns`, título `COLUMNS`, `cat` `ARCADE`, color `yellow`, `sort_order` **7** (siguiente libre: frogger = 5 implementado y `missile-command` = 6 reservado por sus specs propuestos), dificultad 4, tags `CONTRARRELOJ` y `GEMAS`, 1 jugador, teclado. Canvas **440×560** con tablero de **7 columnas × 14 filas de 36 px** más panel lateral nativo (SIGUIENTE y barra SUBIDA). **Sin vidas** (no se declara `initialLives`), **sin nivel**, stats extra `TIEMPO`, `GEMAS` y `MEJOR CADENA`. Sin sonido, sin imágenes.

Reglas definidas por este spec: ver "Reglas del juego" en Data model. No se inventan reglas en implementación.

---

## Scope

**In:**

- Motor `lib/games/columns/engine.ts`: sin globals de módulo; exporta `columnsDef: GameEngineDef` con `createColumns(canvas, events) → GameController`.
- Módulo `lib/games/columns/board.ts`: funciones puras sobre la rejilla (`Grid = (number | null)[][]`, 7×17 con 3 filas ocultas): `canPlace`, `findMatches(grid): Set<string>` (4 direcciones, runs ≥ 3), `removeCells`, `collapse`, `makeGarbageRow(rand)`, `riseGrid(grid, row)`, `fallMs(elapsedMs)`, `riseMs(elapsedMs)`, `passPoints(removed, chain)`, `timeBonus(removed, chain)`.
- Módulo `lib/games/columns/draw.ts`: `drawBoardFrame`, `drawGem(ctx, x, y, size, color, alpha)` (rombo facetado), `drawMagicGem(ctx, x, y, size, t)` (gradiente arcoíris animado), `drawPanel` (SIGUIENTE + barra SUBIDA). Todos los colores salen de una constante `PALETTE` del motor (facilita el spec de skins posterior).
- Entrada `columns` en `lib/games/registry.ts`.
- Clase `.cover-columns` en `app/globals.css`: fondo `linear-gradient(180deg,#2a2000,#0a0a18)` con `::after` de una columna de 3 rombos (amarillo, cian, magenta) y `::before` de 2 filas de rombos apagados en la base con una flecha amarilla hacia arriba (subida).
- Migración `add_game_columns`: `insert` en `games` (`published = false`), luego `update` a `true` al verificar. Registrarla en la tabla de `references/production/prod-setup.md`.
- Canvas lógico **440×560**.
- HUD de React: puntaje y stats extra `time` ("TIEMPO", `seconds`), `gems` ("GEMAS", `int`) y `chain` ("MEJOR CADENA", `int`). Sin vidas ni nivel.
- HUD nativo mínimo en el canvas: panel SIGUIENTE y barra SUBIDA (información de juego, no overlay).
- Controles: `←`/`→` y `A`/`D` mueven; `↑`, `W` y `X` rotan; `↓`/`S` caída rápida; `Espacio` caída instantánea. `P` (pausa) la maneja React.
- Leaderboard: sin cambios de código; usa `submitScore` y `scores.game_id = 'columns'`.
- Actualizar `CLAUDE.md` (lista de motores y specs) y `references/implemented-games.md` (fila `columns`).

**Out of scope (para specs futuras):**

- Controles táctiles / gamepad virtual (`touch` en el def; lo añade `mobile-porter`), mouse, HiDPI.
- Skins (`skins.ts`; lo añade `skin-designer`).
- Sonido y música.
- Niveles, vidas, modo clásico sin reloj, modo Flash o versus.
- Vista previa de la próxima fila basura.
- Animación suave de caída/subida (saltos de fila).
- Cambios de esquema Supabase y del contrato `GameEvents`.
- Tests automatizados (no hay runner).

---

## Data model

Fila de catálogo:

    insert into public.games
      (id, title, short, long, cat, color, cover, players_min, players_max, controls, tags, difficulty, sort_order, published)
    values
      ('columns', 'COLUMNS', 'Encadena gemas antes de que acabe el reloj.',
       'Tienes 120 segundos y el tablero ya viene lleno por abajo. Mueve la columna de tres gemas con las flechas o A/D, rota sus colores con la flecha arriba y suéltala de golpe con Espacio. Alinea tres o más gemas iguales en horizontal, vertical o diagonal: las cadenas multiplican los puntos y recargan el reloj. Cada pocos segundos sube una fila nueva desde abajo, y cada 30 gemas llega una gema mágica que borra un color entero. Pierdes si se acaba el tiempo o las gemas desbordan el tablero.',
       'ARCADE', 'yellow', 'cover-columns', 1, 1, '{keyboard}', '{CONTRARRELOJ,GEMAS}', 4, 7, false);

Definición del motor:

    export const columnsDef: GameEngineDef = {
      width: 440, height: 560,
      stats: [
        { key: "time", label: "TIEMPO", color: "yellow", format: "seconds" },
        { key: "gems", label: "GEMAS", color: "cyan", format: "int" },
        { key: "chain", label: "MEJOR CADENA", color: "magenta", format: "int" },
      ],
      create: createColumns,
    };

Estado interno (dentro de `createColumns`): `grid` (7 columnas × 17 filas; filas 0–2 ocultas, 3–16 visibles), `piece { col, row, gems: [top, mid, bottom], magic: boolean } | null` (`row` = fila de la gema inferior), `next { gems, magic }`, `phase: "falling" | "flashing"`, `fallAcc`, `lockMs`, `flashMs`, `flashCells`, `chainStep`, `passes`, `softDrop`, `moveDir`, `dasMs`, `timeLeftMs`, `elapsedMs`, `riseAcc`, `risePending`, `nextMagicAt`, `magicPending`, `score`, `gemsCleared`, `bestChain`, `lastTimeEmitted`, `paused`, `finished`, `lastTime`, `rafId`, `destroyed`.

Convenciones fijas (heredadas de SPEC 05):

- Eventos solo al cambiar el valor, nunca por frame: `onScore`, `onStat("time", s)`, `onStat("gems", n)`, `onStat("chain", n)`. Al iniciar/reiniciar se emiten `onScore(0)`, `onStat("time", 120)`, `onStat("gems", 0)`, `onStat("chain", 0)` (valor 0 oculta el stat; esperado al inicio y al agotar el reloj).
- `onStat("time", s)` se emite solo cuando cambia `s = Math.ceil(timeLeftMs / 1000)` (entero; el HUD lo formatea como `120.0s`).
- Game over: como no hay vidas (sin `initialLives`), no se emite `onLives`; se emite `onGameOver(score)` y el motor deja de actualizar y de reaccionar a teclas. El último frame queda en el canvas.
- Se ignoran `keydown/keyup` con target `input/textarea/select`; `preventDefault` en flechas y `Espacio` solo con el juego activo y sin pausa. Rotación y caída instantánea ignoran `e.repeat`; el movimiento lateral usa auto-repetición propia (ignora `e.repeat`).
- Pausa/blur/destroy ponen `moveDir = 0` y `softDrop = false`; al reanudar se reinicia `lastTime`; `dt` capado a **50 ms**. El reloj, `elapsedMs` y `riseAcc` solo avanzan en juego.
- `destroy()` idempotente y seguro en StrictMode; cancela rAF y listeners (`keydown`, `keyup`, `blur`). No hay recursos asíncronos: el loop arranca en `create`.
- Sin overlays de pausa ni game over dentro del canvas.

**Reglas del juego:**

- **Tablero:** 7 columnas × 14 filas visibles de 36 px, origen en (24, 28) → ocupa x 24–276, y 28–532. Encima hay 3 filas ocultas (filas lógicas 0–2). Colores: **5** (`0` rojo, `1` amarillo, `2` verde, `3` cian, `4` magenta), al azar uniforme.
- **Tablero inicial:** las 3 filas inferiores (14–16) se llenan con `makeGarbageRow`; si `findMatches` del tablero inicial no está vacío, se regenera entero hasta que lo esté.
- **Fila basura (`makeGarbageRow`):** 7 gemas al azar; si una gema forma racha horizontal de 3 con las dos anteriores de la fila, se vuelve a sortear esa celda.
- **Aparición:** la columna entra en la columna **3** (0-based) con la gema inferior en la fila lógica **2**. Si la celda (3, 3) está ocupada al aparecer → game over.
- **Caída:** 1 fila cada `fallMs = max(150, 700 − 50 × Math.floor(elapsedMs / 20000))` ms (700 al inicio, 150 desde los 220 s). `↓`/`S` mantenido: 1 fila cada **50 ms**, **+1 punto** por fila. `Espacio`: baja hasta apoyarse y se fija al instante (sin apoyo), **+2 puntos** por fila bajada.
- **Movimiento lateral:** 1 columna al pulsar; mantenido, repite tras **170 ms** cada **60 ms**; bloqueado por gemas o bordes.
- **Rotación:** `↑`, `W` o `X`: `[top, mid, bottom] → [bottom, top, mid]`. Sin efecto en la columna mágica.
- **Apoyo:** sin caída instantánea, al no poder bajar empieza `lockMs = 250`; durante ese tiempo puede moverse/rotar (si vuelve a poder caer, se cancela). Al llegar a 0 se fija.
- **Resolución:** tras fijar, `chainStep = 1`, `passes = 0`. Se buscan rachas ≥ 3 en horizontal, vertical y las 2 diagonales (incluidas filas ocultas); la unión de celdas parpadea **250 ms** (alterna cada 62.5 ms) y se elimina; colapso instantáneo; se repite con `chainStep + 1` hasta no haber rachas. Cada pasada suma `passes += 1`.
- **Puntos por pasada:** `passPoints = removed × 10 × chainStep + (removed ≥ 6 ? 50 : 0)`. Ej.: 3 gemas en primera pasada = 30; 6 gemas en segunda = 170.
- **Bonus de tiempo por pasada:** `timeBonus = (chainStep ≥ 2 ? 2000 : 0) + (removed ≥ 5 ? 1000 : 0)` ms. `timeLeftMs = min(timeLeftMs + timeBonus, 180000)`.
- **Gemas y mejor cadena:** `gemsCleared += removed` por pasada → `onStat("gems", n)`. Al terminar la resolución, si `passes ≥ 2` y `passes > bestChain` → `bestChain = passes`, `onStat("chain", passes)`.
- **Gema mágica:** `nextMagicAt` empieza en **30**. Cuando `gemsCleared ≥ nextMagicAt`, `nextMagicAt += 30` y `magicPending = true`; al sortear el siguiente `next`, si `magicPending`, será mágica (`magicPending = false`). Al fijarse: si la celda justo debajo de su gema inferior tiene una gema de color `c`, se eliminan todas las gemas de color `c` del tablero y las 3 mágicas; suma **20 × gemas de color `c`** puntos y esas gemas cuentan en GEMAS (las mágicas no). Si se apoya en el suelo, las 3 mágicas desaparecen sin puntos. Después hay colapso y resolución normal empezando en `chainStep = 2` (cuenta como cadena: `passes` empieza en 1).
- **Subida:** `riseAcc` avanza con el tiempo de juego; cuando supera `riseMs = max(6000, 12000 − 1000 × Math.floor(elapsedMs / 30000))` (12 s al inicio, 6 s desde los 180 s) se resta `riseMs` y `risePending = true`. La subida **nunca** se aplica con una columna en caída: se aplica cuando la columna actual se fija y su resolución termina, antes de la siguiente aparición. Subir: todas las gemas suben 1 fila y en la fila 16 entra una `makeGarbageRow`; luego se ejecuta una resolución normal (`chainStep = 1`, puntúa y da tiempo igual). Como máximo una subida por fijado (si se acumulan, quedan pendientes para el siguiente).
- **Fin de partida:** `timeLeftMs` baja con el tiempo de juego (también durante el parpadeo). Al llegar a 0 → `onStat("time", 0)` y `onGameOver(score)`. Tras cada resolución (incluida la de subida), si queda alguna gema en las filas ocultas 0–2 → `onGameOver(score)`. Al aparecer con (3, 3) ocupada → `onGameOver(score)`.
- **Dibujo:** fondo `#0a0800`; marco del tablero `#ffe600` 2 px, interior `#14110a`, rejilla `rgba(255,230,0,0.06)`. Gemas en celdas de 32 px (margen 2 px), rombo facetado con gradiente claro→oscuro, faceta `rgba(255,255,255,0.35)`. Colores: rojo `#ff3355`, amarillo `#ffe600`, verde `#39ff14`, cian `#00f5ff`, magenta `#ff2bd6`. Gema mágica: gradiente lineal con los 5 colores que se desplaza 1 ciclo por segundo y borde blanco. Panel: caja SIGUIENTE x 300–416, y 28–196 (borde `#ffe600`, texto 14 px monoespaciado `#c8b98a`); barra SUBIDA x 346–370, y 240–520, borde `#ffe600`, relleno `#ff8a00` de abajo arriba con `riseAcc / riseMs`; con `risePending` la barra completa parpadea cada 150 ms. Con `timeLeftMs < 10000` el marco del tablero alterna `#ffe600`/`#ff3355` cada 250 ms.

---

## Implementation plan

1. Leer `node_modules/next/dist/docs/01-app/` según `AGENTS.md` y `lib/games/snake/engine.ts` (patrón vigente). Crear `.cover-columns` en `app/globals.css`. Aplicar migración `add_game_columns` con `published = false` (`mcp__supabase__apply_migration`) y registrarla en `references/production/prod-setup.md`. Verificar: `execute_sql` `select * from games where id = 'columns'` muestra la fila; `npm run build`.
2. Crear `lib/games/columns/board.ts`. Verificar: `npm run lint`; `fallMs(0) = 700`, `fallMs(220000) = 150`, `riseMs(0) = 12000`, `riseMs(180000) = 6000`, `passPoints(3, 1) = 30`, `passPoints(6, 2) = 170`, `timeBonus(5, 2) = 3000`; `makeGarbageRow` nunca produce 3 iguales seguidas en horizontal.
3. Crear `lib/games/columns/draw.ts`. Verificar: `npm run lint`.
4. Crear `lib/games/columns/engine.ts` y exportar `columnsDef`. Verificar: `npm run lint` y `npm run build`.
5. Registrar `columns` en `lib/games/registry.ts`. Verificar: `/games/columns/jugar` carga el canvas (con `published = false` la ficha da 404; probar `/jugar`).
6. Verificación en navegador (Playwright o manual): tablero inicial con 3 filas sin rachas, mover/rotar, caída rápida (+1) e instantánea (+2), cadena con bonus de tiempo, eliminación de 6+ (+50), subida diferida hasta el fijado, gema mágica a las 30 gemas (sobre color y sobre suelo), reloj a 0 → game over, desborde → game over, pausa (botón y `P`), FIN, guardar puntaje, "JUGAR DE NUEVO", consola limpia.
7. `update games set published = true where id = 'columns'` (registrar también en `prod-setup.md`). Verificar: tarjeta en `/games` y home, ficha, puntaje en top 10 y pestaña en `/salon`. Borrar filas de prueba de `scores`; `get_advisors` sin advertencias nuevas.
8. Actualizar `CLAUDE.md` y `references/implemented-games.md`; `npm run lint` y `npm run build`.

---

## Acceptance criteria

- [ ] `npm run lint` y `npm run build` terminan sin errores.
- [ ] `games` contiene `columns` con `published = true` y los metadatos del spec (`sort_order` 7); `get_advisors` sin nuevas advertencias.
- [ ] La tarjeta (con `.cover-columns`), la ficha `/games/columns` y el home muestran el juego desde la BD (1 jugador, teclado, tags `CONTRARRELOJ`/`GEMAS`, dificultad 4, color amarillo, categoría ARCADE).
- [ ] `/games/columns/jugar` muestra el canvas 440×560 (11:14) sin desborde a 375 px y 1280 px.
- [ ] La partida empieza con 3 filas inferiores llenas sin ninguna racha, TIEMPO 120 y la columna entrando por la columna 3.
- [ ] `←`/`→`/`A`/`D` mueven 1 columna (repetición 170/60 ms); `↑`/`W`/`X` rotan `[a, b, c] → [c, a, b]` sin repetir al mantener; las flechas y `Espacio` no hacen scroll.
- [ ] Caída normal cada 700 ms al inicio; `↓` cada 50 ms con +1 por fila; `Espacio` fija al instante con +2 por fila.
- [ ] Rachas de 3+ en 4 direcciones se eliminan tras parpadear 250 ms; 3 gemas en primera pasada = 30, 6 gemas en segunda = 170.
- [ ] Cada pasada en cadena (2.ª o posterior) suma 2 s al reloj y cada pasada de 5+ gemas suma 1 s; el reloj nunca pasa de 180 s.
- [ ] TIEMPO baja 1 por segundo de juego (también durante el parpadeo) y llegar a 0 abre el modal con el puntaje correcto.
- [ ] La barra SUBIDA se llena en 12 s; la fila nueva sube solo después de fijar y resolver la columna actual; las rachas que crea la subida puntúan.
- [ ] Al llegar a 30 gemas la siguiente columna es mágica; sobre una gema de color `c` borra todas las de ese color (20 puntos cada una) y sobre el suelo desaparece sin puntos; no rota.
- [ ] Quedar con gemas en las filas ocultas tras resolver, o tener ocupada la entrada, emite `onGameOver` (sin `onLives`) y abre el modal.
- [ ] El HUD de React refleja puntaje, TIEMPO, GEMAS y MEJOR CADENA, sin vidas ni nivel y sin eventos por frame.
- [ ] Pausa (botón y `P`) congela reloj, caída, subida y parpadeo; reanudar sin salto de tiempo ni movimiento residual.
- [ ] FIN y game over natural abren el modal con el puntaje correcto; teclear en el input (flechas, `A`, `D`, `W`, `S`, `X`, espacio) no mueve, rota ni suelta.
- [ ] Guardar inserta en `scores` con `game_id = 'columns'`, nombre y puntaje; sin doble guardado.
- [ ] El puntaje aparece en `/games/columns` (top 10) y en una pestaña de `/salon`, sin reiniciar el servidor.
- [ ] "JUGAR DE NUEVO" empieza limpio (puntaje 0, nuevo tablero inicial, TIEMPO 120, GEMAS 0, MEJOR CADENA 0, barra SUBIDA vacía, próxima mágica a 30).
- [ ] Desmontar en juego cancela rAF y listeners; sin dos loops en StrictMode.
- [ ] Asteroids, Tetris, Arkanoid, Snake y Frogger sin regresión.
- [ ] Sin errores ni warnings de hydration en `/games/columns/jugar`.
- [ ] `CLAUDE.md`, `references/implemented-games.md` y `references/production/prod-setup.md` actualizados.

---

## Decisions

- **Sí:** motor nuevo desde cero con reglas propias de esta variante; **No:** portar código externo (no existe en `references/`).
- **Sí:** todo dibujado con primitivas Canvas 2D; **No:** sprites ni imágenes (sin carga asíncrona, el loop arranca en `create`).
- **Sí:** contrarreloj de 120 s con recarga por cadenas (tope 180 s); es la diferencia central con la variante 01 y garantiza partidas cortas.
- **Sí:** filas basura que suben, aplicadas solo entre columnas; **No:** subir con la columna en caída (evita colisiones y casos ambiguos).
- **Sí:** 5 colores y tablero 7×14 para que haya más combinaciones bajo presión; **No:** 6 colores del original.
- **Sí:** gema mágica cada 30 gemas y caída instantánea con `Espacio`; **No:** otros power-ups.
- **Sí:** sin vidas ni nivel (`initialLives`/`showLevel` ausentes); la dificultad sube por tiempo jugado. Game over solo emite `onGameOver`.
- **Sí:** stats `TIEMPO`, `GEMAS` y `MEJOR CADENA`.
- **Sí:** panel nativo SIGUIENTE + barra SUBIDA en el canvas (información de juego); **No:** puntaje ni reloj en el canvas (los da React).
- **Sí:** `cat` ARCADE y color amarillo; **Sí:** `.cover-columns` nueva.
- **Sí:** `sort_order` 7 para no chocar con `missile-command` (6) si llega a implementarse.
- **Sí:** valores de balance fijados en este spec, ajustables solo editándolo.
- **No:** sonido, táctil, mouse, HiDPI, skins (specs/subagentes aparte).
- **Sí:** publicar al final (`published = false` hasta verificar).
- **Sí:** leaderboard reutiliza `scores`/`submitScore`; **No:** tablas o columnas nuevas.
- **No:** tests automatizados; verificación manual/Playwright.

---

## Risks

| Risk                                                                                  | Mitigation                                                                                                   |
| ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------ |
| Recarga de tiempo demasiado generosa hace partidas eternas.                           | Tope de 180 s y subida cada vez más rápida (hasta 6 s); verificar en el paso 6 y ajustar solo en el spec.     |
| Subida pendiente nunca se aplica o se aplica dos veces.                               | `risePending` booleano consumido una vez por fijado; las subidas acumuladas esperan al siguiente fijado.      |
| Tablero inicial o fila basura con rachas regaladas.                                   | Regeneración del tablero inicial hasta `findMatches` vacío; `makeGarbageRow` re-sortea rachas horizontales.  |
| Gema mágica sobre otra mágica o doble activación.                                     | Solo una mágica pendiente; la celda inferior se evalúa sobre `grid` sin la mágica; si no hay color, sin puntos. |
| Emitir `onStat("time")` por frame satura React.                                       | Emitir solo cuando cambia `Math.ceil(timeLeftMs / 1000)`.                                                     |
| `dt` grande tras pausar o cambiar de pestaña consume reloj o dispara subidas.         | `lastTime` se reinicia al reanudar y tras blur; `dt` capado a 50 ms; reloj solo avanza en juego.              |
| Flechas, letras o espacio interfieren con el input del modal.                         | Ignorar `input/textarea/select`; `preventDefault` solo con juego activo y sin pausa.                         |
| Doble loop / listeners por StrictMode.                                                | `destroy` idempotente con bandera `destroyed`; criterio de aceptación.                                        |
| `sort_order` choca con otro juego jam pendiente.                                      | 7 reservado aquí; `missile-command` usa 6. Comprobar con `execute_sql` antes de migrar.                       |
| Next 16 difiere del conocimiento previo.                                              | Paso 1 consulta `node_modules/next/dist/docs/`.                                                               |

---

## What is **not** in this spec

- Controles táctiles, gamepad virtual, mouse y móvil; HiDPI.
- Skins (classic/neon/retro).
- Sonido y música.
- Niveles, vidas, modo clásico sin reloj, modo Flash y versus.
- Vista previa de la fila basura y power-ups distintos de la gema mágica.
- Animación suave de caída/subida y overlays de pausa/game over.
- Cambios de esquema Supabase o del contrato de motores.
- Tests automatizados.

Cada uno, si llega, va en su propio spec.

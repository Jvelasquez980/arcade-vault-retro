# SPEC GJ-columns-01 — Juego real: COLUMNS (variante: clásico por niveles) (motor TS nuevo + canvas en React)

> **Status:** Propuesto
> **Depends on:** SPEC 05, SPEC 06, SPEC 07
> **Date:** 2026-12-02
> **Variant:** 01 de 2 — Columns clásico fiel: tablero 6×13 vacío, columna de 3 gemas de 6 colores, alineaciones de 3+ en horizontal/vertical/diagonal, cadenas con multiplicador, niveles que aceleran la caída y 1 vida.
> **Objective:** Crear un motor TypeScript de Columns dibujado con primitivas, registrado en `ENGINES`, publicado en el catálogo y con leaderboard en `/games/columns` y `/salon`.

---

## Por qué existe este spec

Variante 01 de 2 de la game jam de Columns. Es la versión **fiel al arcade original**: el tablero empieza vacío, cae una columna vertical de 3 gemas que se mueve a izquierda/derecha y cuyo orden de colores se rota; al posarse se eliminan todas las líneas de 3 o más gemas iguales en las 4 direcciones (horizontal, vertical y ambas diagonales), lo de arriba cae y puede encadenar nuevas eliminaciones. La dificultad sube por **niveles** (cada 35 gemas eliminadas). Sin tiempo límite, sin power-ups, sin filas que suben, sin caída instantánea. Se distingue de la variante 02 (contrarreloj de 120 s con filas basura que suben, gema mágica, caída instantánea y bonus de tiempo).

**No hay código original que portar** ni assets: `references/started-games/` solo trae Asteroids, Tetris y Arkanoid, y `references/snake-assets/` es de Snake. El motor se escribe desde cero con el patrón `createX(canvas, events) → GameController` de SPEC 05/07 (referencia vigente: `lib/games/snake/engine.ts`) y las gemas se dibujan con polígonos y gradientes. No existe clase cover para este juego en `app/globals.css`; se crea `.cover-columns`.

Decisiones fijadas por el agente (no se reabren): `id` `columns`, título `COLUMNS`, `cat` `PUZZLE`, color `cyan`, `sort_order` **7** (siguiente libre: frogger = 5 implementado y `missile-command` = 6 reservado por sus specs propuestos), dificultad 3, tags `CLÁSICO` y `GEMAS`, 1 jugador, teclado. Canvas **420×600** con tablero de **6 columnas × 13 filas de 40 px** más panel lateral nativo con la columna siguiente. **1 vida** (`initialLives: 1`), **nivel** visible (`showLevel: true`), stats extra `GEMAS` y `MEJOR CADENA`. Sin sonido, sin imágenes.

Reglas definidas por este spec: ver "Reglas del juego" en Data model. No se inventan reglas en implementación.

---

## Scope

**In:**

- Motor `lib/games/columns/engine.ts`: sin globals de módulo; exporta `columnsDef: GameEngineDef` con `createColumns(canvas, events) → GameController`.
- Módulo `lib/games/columns/board.ts`: funciones puras sobre la rejilla (`Grid = (number | null)[][]`, 6×16 con 3 filas ocultas): `canPlace(grid, col, row)`, `findMatches(grid): Set<string>` (4 direcciones, runs ≥ 3), `removeCells(grid, cells)`, `collapse(grid)`, `fallMs(level)`, `passPoints(removed, chain, level)`.
- Módulo `lib/games/columns/draw.ts`: `drawBoardFrame`, `drawGem(ctx, x, y, size, color, alpha)` (rombo facetado con gradiente lineal y brillo), `drawPanel` (caja "SIGUIENTE" con la próxima columna). Todos los colores salen de una constante `PALETTE` del motor (facilita el spec de skins posterior).
- Entrada `columns` en `lib/games/registry.ts`.
- Clase `.cover-columns` en `app/globals.css`: fondo `radial-gradient(circle at 50% 100%,#002a3a,#0a0a18)` con `::after` de una columna vertical de 3 rombos (cian, magenta, amarillo) centrada y `::before` de una fila diagonal de 3 rombos verdes que "brillan" (`box-shadow`).
- Migración `add_game_columns`: `insert` en `games` (`published = false`), luego `update` a `true` al verificar. Registrarla en la tabla de `references/production/prod-setup.md`.
- Canvas lógico **420×600**.
- HUD de React: puntaje, **1 vida** (baja a 0 al perder), **nivel**, stats extra `gems` ("GEMAS", `int`) y `chain` ("MEJOR CADENA", `int`).
- HUD nativo mínimo en el canvas: solo el panel "SIGUIENTE" con la próxima columna (información de juego, no overlay).
- Controles: `←`/`→` y `A`/`D` mueven la columna; `↑`, `W`, `X` y `Espacio` rotan los colores; `↓`/`S` caída rápida. `P` (pausa) la maneja React.
- Leaderboard: sin cambios de código; usa `submitScore` y `scores.game_id = 'columns'`.
- Actualizar `CLAUDE.md` (lista de motores y specs) y `references/implemented-games.md` (fila `columns`).

**Out of scope (para specs futuras):**

- Controles táctiles / gamepad virtual (`touch` en el def; lo añade `mobile-porter`), mouse, HiDPI.
- Skins (`skins.ts`; lo añade `skin-designer`).
- Sonido y música.
- Gema mágica, filas basura, caída instantánea, contrarreloj, modo Flash o versus.
- Selector de nivel inicial o dificultad.
- Animación suave de caída entre filas (la columna baja a saltos de fila).
- Cambios de esquema Supabase y del contrato `GameEvents`.
- Tests automatizados (no hay runner).

---

## Data model

Fila de catálogo:

    insert into public.games
      (id, title, short, long, cat, color, cover, players_min, players_max, controls, tags, difficulty, sort_order, published)
    values
      ('columns', 'COLUMNS', 'Alinea tres gemas iguales y encadena.',
       'Mueve la columna de tres gemas con las flechas o A/D y rota sus colores con la flecha arriba o Espacio. Alinea tres o más gemas del mismo color en horizontal, vertical o diagonal para eliminarlas; lo de arriba cae y puede encadenar nuevas combinaciones que multiplican los puntos. Cada 35 gemas sube el nivel y la caída se acelera; la partida termina cuando las gemas desbordan el tablero.',
       'PUZZLE', 'cyan', 'cover-columns', 1, 1, '{keyboard}', '{CLÁSICO,GEMAS}', 3, 7, false);

Definición del motor:

    export const columnsDef: GameEngineDef = {
      width: 420, height: 600,
      initialLives: 1,
      showLevel: true,
      stats: [
        { key: "gems", label: "GEMAS", color: "cyan", format: "int" },
        { key: "chain", label: "MEJOR CADENA", color: "magenta", format: "int" },
      ],
      create: createColumns,
    };

Estado interno (dentro de `createColumns`): `grid` (6 columnas × 16 filas; filas 0–2 ocultas, 3–15 visibles), `piece { col, row, gems: [top, mid, bottom] } | null` (`row` = fila de la gema inferior), `next: [n, n, n]`, `phase: "falling" | "flashing" | "spawning"`, `fallAcc`, `lockMs` (`null` si no está apoyada), `flashMs`, `flashCells: Set<string>`, `chainStep`, `softDrop`, `moveDir` (−1/0/1), `dasMs`, `score`, `level`, `gemsCleared`, `bestChain`, `paused`, `finished`, `lastTime`, `rafId`, `destroyed`.

Convenciones fijas (heredadas de SPEC 05):

- Eventos solo al cambiar el valor, nunca por frame: `onScore`, `onLives`, `onLevel`, `onStat("gems", n)`, `onStat("chain", n)`. Al iniciar/reiniciar se emiten `onScore(0)`, `onLives(1)`, `onLevel(1)`, `onStat("gems", 0)`, `onStat("chain", 0)` (valor 0 oculta el stat; esperado al inicio).
- Game over: `onLives(0)` y luego `onGameOver(score)`; el motor deja de actualizar y de reaccionar a teclas. El último frame queda en el canvas.
- Se ignoran `keydown/keyup` con target `input/textarea/select`; `preventDefault` en flechas y `Espacio` solo con el juego activo y sin pausa. La rotación ignora `e.repeat` (una rotación por pulsación); el movimiento lateral usa auto-repetición propia (ignora `e.repeat`).
- Pausa/blur/destroy ponen `moveDir = 0` y `softDrop = false`; al reanudar se reinicia `lastTime`; `dt` capado a **50 ms**.
- `destroy()` idempotente y seguro en StrictMode; cancela rAF y listeners (`keydown`, `keyup`, `blur`). No hay recursos asíncronos: el loop arranca en `create`.
- Sin overlays de pausa ni game over dentro del canvas.

**Reglas del juego:**

- **Tablero:** 6 columnas × 13 filas visibles de 40 px, origen en (30, 40) → ocupa x 30–270, y 40–560. Encima hay 3 filas ocultas (filas lógicas 0–2) que no se dibujan. Colores: 6 (`0` rojo, `1` amarillo, `2` verde, `3` cian, `4` magenta, `5` naranja), elegidos al azar uniforme e independiente para cada gema.
- **Aparición:** la nueva columna entra en la columna **2** (0-based) con la gema inferior en la fila lógica **2** (todas ocultas). Si la celda (2, 3) — primera visible de la columna de aparición — está ocupada al aparecer, es game over. Al aparecer, `next` pasa a la pieza y se sortea un nuevo `next`.
- **Caída:** la columna baja 1 fila cada `fallMs(level) = max(100, 800 − 50 × (level − 1))` ms (nivel 1 = 800, nivel 15 = 100). Con `↓`/`S` mantenido baja cada **50 ms** y suma **+1 punto por fila** bajada así.
- **Movimiento lateral:** `←`/`→` mueve 1 columna al pulsar; mantenido, repite tras **170 ms** cada **60 ms**. No se mueve si alguna de sus 3 celdas destino (incluidas las ocultas) está ocupada o fuera del tablero.
- **Rotación:** `↑`, `W`, `X` o `Espacio` desplaza los colores hacia abajo: `[top, mid, bottom] → [bottom, top, mid]`. Siempre es válida (no cambia la ocupación).
- **Apoyo y fijado:** cuando la columna no puede bajar, empieza `lockMs = 300`; durante ese tiempo puede moverse y rotar (si al moverse vuelve a poder caer, se cancela `lockMs`). Al llegar a 0 se fija en `grid`.
- **Resolución:** tras fijar, `chainStep = 1`. Se buscan todas las rachas de ≥ 3 gemas iguales en horizontal, vertical y las 2 diagonales (incluidas filas ocultas); las celdas marcadas (unión, sin duplicar) parpadean **300 ms** (`phase = "flashing"`, alterna visible/oculto cada 75 ms) y se eliminan a la vez. Luego todo cae (colapso instantáneo por columna) y se vuelve a buscar con `chainStep + 1`, hasta que no haya rachas. Después aparece la siguiente columna (sin espera extra).
- **Puntos por pasada:** `passPoints = removed × 10 × chainStep × level` (ej.: nivel 1, 3 gemas en primera pasada = 30; segunda pasada de 4 gemas = 80). `level` es el vigente al inicio de la pasada.
- **Gemas y nivel:** `gemsCleared += removed` tras cada pasada → `onStat("gems", n)`. `level = 1 + Math.floor(gemsCleared / 35)`, máximo **15**; al subir → `onLevel(level)`.
- **Mejor cadena:** `passes` = número de pasadas con eliminación en una resolución. Al terminarla, si `passes ≥ 2` y `passes > bestChain` → `bestChain = passes` y `onStat("chain", passes)`. (Una eliminación simple no cuenta como cadena.)
- **Game over:** tras terminar la resolución, si queda alguna gema en las filas ocultas (0–2), o si al aparecer la celda (2, 3) está ocupada → `onLives(0)` y `onGameOver(score)`.
- **Dibujo:** fondo `#05060f`; marco del tablero `#00f5ff` 2 px con interior `#0a0f1e` y rejilla tenue `rgba(0,245,255,0.06)`. Gemas en celdas de 36 px (margen 2 px) como rombo facetado: relleno con gradiente lineal claro→oscuro del color base, faceta superior `rgba(255,255,255,0.35)` y borde 1 px más claro. Colores base: rojo `#ff3355`, amarillo `#ffe600`, verde `#39ff14`, cian `#00f5ff`, magenta `#ff2bd6`, naranja `#ff8a00`. La columna activa se dibuja igual que las fijadas (las gemas en filas ocultas no se ven). Panel: caja x 300–390, y 40–220 con borde `#00f5ff`, texto `SIGUIENTE` 14 px monoespaciado `#9fb3c8` y la próxima columna centrada.

---

## Implementation plan

1. Leer `node_modules/next/dist/docs/01-app/` según `AGENTS.md` y `lib/games/snake/engine.ts` (patrón vigente). Crear `.cover-columns` en `app/globals.css`. Aplicar migración `add_game_columns` con `published = false` (`mcp__supabase__apply_migration`) y registrarla en `references/production/prod-setup.md`. Verificar: `execute_sql` `select * from games where id = 'columns'` muestra la fila; `npm run build`.
2. Crear `lib/games/columns/board.ts`. Verificar: `npm run lint`; `fallMs(1) = 800`, `fallMs(15) = 100`, `passPoints(3, 1, 1) = 30`, `passPoints(4, 2, 1) = 80`, `findMatches` detecta una diagonal de 3 y una L horizontal+vertical sin contar dos veces la esquina.
3. Crear `lib/games/columns/draw.ts`. Verificar: `npm run lint`.
4. Crear `lib/games/columns/engine.ts` y exportar `columnsDef`. Verificar: `npm run lint` y `npm run build`.
5. Registrar `columns` en `lib/games/registry.ts`. Verificar: `/games/columns/jugar` carga el canvas (con `published = false` la ficha da 404; probar `/jugar`).
6. Verificación en navegador (Playwright o manual): mover y auto-repetir, rotar, caída rápida con +1/fila, fijado tras 300 ms y deslizamiento durante el apoyo, eliminación horizontal/vertical/diagonal, cadena de 2+ con multiplicador, GEMAS y nivel (35 gemas), desborde → game over, pausa (botón y `P`), FIN, guardar puntaje, "JUGAR DE NUEVO", consola limpia.
7. `update games set published = true where id = 'columns'` (registrar también en `prod-setup.md`). Verificar: tarjeta en `/games` y home, ficha, puntaje en top 10 y pestaña en `/salon`. Borrar filas de prueba de `scores`; `get_advisors` sin advertencias nuevas.
8. Actualizar `CLAUDE.md` y `references/implemented-games.md`; `npm run lint` y `npm run build`.

---

## Acceptance criteria

- [ ] `npm run lint` y `npm run build` terminan sin errores.
- [ ] `games` contiene `columns` con `published = true` y los metadatos del spec (`sort_order` 7); `get_advisors` sin nuevas advertencias.
- [ ] La tarjeta (con `.cover-columns`), la ficha `/games/columns` y el home muestran el juego desde la BD (1 jugador, teclado, tags `CLÁSICO`/`GEMAS`, dificultad 3, color cian, categoría PUZZLE).
- [ ] `/games/columns/jugar` muestra el canvas 420×600 (proporción 7:10) sin desborde a 375 px y 1280 px.
- [ ] La columna aparece en la columna 2 entrando desde arriba; el panel SIGUIENTE muestra la próxima columna y coincide con la que aparece después.
- [ ] `←`/`→` y `A`/`D` mueven 1 columna; mantenidos repiten tras 170 ms cada 60 ms; no atraviesan gemas ni bordes. Las flechas y `Espacio` no hacen scroll.
- [ ] `↑`/`W`/`X`/`Espacio` rotan `[a, b, c] → [c, a, b]`; mantener pulsado no repite.
- [ ] En nivel 1 la columna baja una fila cada 800 ms; con `↓` mantenido cada 50 ms sumando 1 punto por fila.
- [ ] Al apoyarse, la columna se fija a los 300 ms; moverla durante ese tiempo a un hueco la hace seguir cayendo.
- [ ] Se eliminan rachas de 3+ iguales en horizontal, vertical y ambas diagonales, con parpadeo de 300 ms; una celda en dos rachas cuenta una vez.
- [ ] Puntos: 3 gemas en nivel 1 = 30; una segunda pasada en cadena de 4 gemas = 80; en nivel 2 los valores se duplican.
- [ ] GEMAS suma las eliminadas; al llegar a 35 el nivel pasa a 2 y la caída a 750 ms; el nivel no supera 15 (100 ms).
- [ ] MEJOR CADENA solo aparece tras una cadena de 2+ pasadas y solo sube al superar el récord de la partida.
- [ ] Quedar con gemas en las filas ocultas tras resolver, o tener ocupada la entrada, emite `onLives(0)` y luego `onGameOver` y abre el modal con el puntaje correcto.
- [ ] El HUD de React refleja puntaje, vida (1 → 0), nivel, GEMAS y MEJOR CADENA; sin eventos por frame.
- [ ] Pausa (botón y `P`) congela caída, apoyo y parpadeo; reanudar sin salto de tiempo ni movimiento residual.
- [ ] FIN y game over natural abren el modal con el puntaje correcto; teclear en el input (flechas, `A`, `D`, `W`, `S`, `X`, espacio) no mueve ni rota.
- [ ] Guardar inserta en `scores` con `game_id = 'columns'`, nombre y puntaje; sin doble guardado.
- [ ] El puntaje aparece en `/games/columns` (top 10) y en una pestaña de `/salon`, sin reiniciar el servidor.
- [ ] "JUGAR DE NUEVO" empieza limpio (puntaje 0, tablero vacío, nivel 1, GEMAS 0, MEJOR CADENA 0, nuevo `next`).
- [ ] Desmontar en juego cancela rAF y listeners; sin dos loops en StrictMode.
- [ ] Asteroids, Tetris, Arkanoid, Snake y Frogger sin regresión.
- [ ] Sin errores ni warnings de hydration en `/games/columns/jugar`.
- [ ] `CLAUDE.md`, `references/implemented-games.md` y `references/production/prod-setup.md` actualizados.

---

## Decisions

- **Sí:** motor nuevo desde cero con las reglas clásicas de Columns; **No:** portar código externo (no existe en `references/`).
- **Sí:** todo dibujado con primitivas Canvas 2D; **No:** sprites ni imágenes (sin carga asíncrona, el loop arranca en `create`).
- **Sí:** tablero 6×13 con 3 filas ocultas y 6 colores, como el original; **No:** tamaños o paletas alternativas.
- **Sí:** eliminación en 4 direcciones y cadenas con multiplicador `chainStep × level`; es el núcleo del juego y amplía el rango del leaderboard.
- **Sí:** niveles cada 35 gemas con caída 800 → 100 ms (tope 15); **No:** contrarreloj ni filas basura (variante 02).
- **Sí:** caída rápida con `↓` (+1/fila) y apoyo de 300 ms; **No:** caída instantánea (no existe en el original).
- **Sí:** `initialLives: 1` (como Tetris) y `showLevel: true`; **Sí:** stats `GEMAS` y `MEJOR CADENA`.
- **Sí:** panel nativo SIGUIENTE en el canvas (información de juego, como Tetris); **No:** puntaje/nivel en el canvas (lo da React).
- **Sí:** `cat` PUZZLE y color cian; **Sí:** `.cover-columns` nueva.
- **Sí:** `sort_order` 7 para no chocar con `missile-command` (6) si llega a implementarse.
- **Sí:** valores de balance fijados en este spec, ajustables solo editándolo.
- **No:** sonido, táctil, mouse, HiDPI, skins (specs/subagentes aparte).
- **Sí:** publicar al final (`published = false` hasta verificar).
- **Sí:** leaderboard reutiliza `scores`/`submitScore`; **No:** tablas o columnas nuevas.
- **No:** tests automatizados; verificación manual/Playwright.

---

## Risks

| Risk                                                                              | Mitigation                                                                                               |
| --------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| Doble conteo de gemas en rachas cruzadas (L, T, X).                               | `findMatches` devuelve un `Set` de claves `"c,r"`; puntos y GEMAS usan su tamaño.                        |
| Bucle infinito de cadenas o aparición durante la resolución.                      | Máquina de estados `phase`; la pieza solo aparece cuando `findMatches` devuelve vacío.                   |
| Game over injusto por gemas ocultas que luego se eliminan.                        | El desborde se evalúa solo tras terminar toda la resolución.                                             |
| Auto-repetición del navegador duplica movimientos laterales.                      | Ignorar `e.repeat`; DAS propio (170/60 ms) con `moveDir` y `keyup`.                                       |
| `dt` grande tras pausar o cambiar de pestaña hace caer varias filas de golpe.     | `lastTime` se reinicia al reanudar y tras blur; `dt` capado a 50 ms.                                      |
| Flechas, letras o espacio interfieren con el input del modal.                     | Ignorar `input/textarea/select`; `preventDefault` solo con juego activo y sin pausa.                     |
| Canvas 7:10 alto se desborda en pantallas bajas.                                  | `GamePlayer` fija `--game-ar`; verificar a 375 y 1280 px en el paso 6.                                    |
| Doble loop / listeners por StrictMode.                                            | `destroy` idempotente con bandera `destroyed`; criterio de aceptación.                                    |
| `sort_order` choca con otro juego jam pendiente.                                  | 7 reservado aquí; `missile-command` usa 6. Comprobar con `execute_sql` antes de migrar.                   |
| Next 16 difiere del conocimiento previo.                                          | Paso 1 consulta `node_modules/next/dist/docs/`.                                                           |

---

## What is **not** in this spec

- Controles táctiles, gamepad virtual, mouse y móvil; HiDPI.
- Skins (classic/neon/retro).
- Sonido y música.
- Gema mágica, filas basura, caída instantánea, contrarreloj, modo Flash y versus.
- Selector de nivel inicial o dificultad.
- Animación suave de caída y overlays de pausa/game over.
- Cambios de esquema Supabase o del contrato de motores.
- Tests automatizados.

Cada uno, si llega, va en su propio spec.

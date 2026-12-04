# SPEC GJ-sokoban-02 — Juego real: SOKOBAN (variante: contrarreloj procedural) (motor TS nuevo + canvas en React)

> **Status:** Propuesto
> **Depends on:** SPEC 05, SPEC 06, SPEC 07
> **Date:** 2026-12-04
> **Variant:** 02 de 2: Sokoban arcade contra un reloj global, con almacenes 10×10 generados al vuelo por tirones inversos (siempre resolubles), más cajas a cada puzzle, tiempo extra al resolver y sin deshacer.
> **Objective:** Crear un motor TypeScript de Sokoban procedural dibujado con primitivas, registrado en `ENGINES`, publicado en el catálogo y con leaderboard en `/games/sokoban` y `/salon`.

---

## Por qué existe este spec

Variante 02 de 2 de la game jam de Sokoban. Convierte el puzzle en un arcade de ritmo: un **reloj global** arranca en 90 s y cada almacén resuelto devuelve tiempo; la partida termina cuando el reloj llega a 0. Los almacenes **no están diseñados a mano**: se generan en una sala 10×10 partiendo de la solución (cajas sobre metas) y aplicando **tirones inversos** aleatorios, de modo que siempre son resolubles. Cada puzzle añade cajas y muros interiores. Se distingue de la variante 01 (10 niveles fijos con par, deshacer ilimitado, 3 vidas y tiempo por nivel): aquí no hay deshacer ni vidas, los errores se pagan en segundos (`R` reinicia el puzzle por 5 s, `N` lo salta por 15 s) y la clave es la velocidad de lectura, no la optimización de movimientos.

**No hay código original que portar** ni assets: `references/started-games/` solo trae Asteroids, Tetris y Arkanoid, y `references/snake-assets/` es de Snake. El motor se escribe desde cero con el patrón `createX(canvas, events) → GameController` de SPEC 05/07 (referencia vigente: `lib/games/snake/engine.ts`) y se dibuja todo con rectángulos, líneas y gradientes. No existe clase cover para este juego en `app/globals.css`; se crea `.cover-sokoban`.

Decisiones fijadas por el agente (no se reabren): `id` `sokoban`, título `SOKOBAN`, `cat` `ARCADE`, color `cyan`, `sort_order` **7** (siguiente libre: frogger = 5 está implementado y el 6 lo reservan los specs propuestos de `missile-command`), dificultad 4, tags `CONTRARRELOJ` y `LÓGICA`, 1 jugador, teclado. Canvas **560×560** (1:1), rejilla **10×10 de 56 px** (anillo exterior de muro, interior 8×8). **Sin vidas** (no se declara `initialLives`), **nivel** = número de puzzle (`showLevel: true`), stats extra `TIEMPO` y `CAJAS`. Auto-repetición al mantener una dirección. Sin sonido, sin imágenes.

Reglas definidas por este spec: ver "Generador" y "Reglas del juego" en Data model. No se inventan reglas en implementación.

---

## Scope

**In:**

- Motor `lib/games/sokoban/engine.ts`: sin globals de módulo; exporta `sokobanDef: GameEngineDef` con `createSokoban(canvas, events) → GameController`.
- Módulo `lib/games/sokoban/generator.ts`: funciones puras `mulberry32(seed) → () => number` y `generatePuzzle(index, rng) → { walls, goals, boxes, player }` según "Generador"; sin estado de módulo mutable (el `rng` lo crea cada instancia del motor).
- Módulo `lib/games/sokoban/draw.ts`: `drawFloor`, `drawWall`, `drawGoal`, `drawBox` (con estado "en meta"), `drawPlayer` y `drawTimeBar` (barra fina del reloj, parte del escenario, sin texto) con primitivas Canvas 2D. Todos los colores salen de una constante `PALETTE` del motor (facilita el spec de skins posterior).
- Entrada `sokoban` en `lib/games/registry.ts`.
- Clase `.cover-sokoban` en `app/globals.css`: fondo `radial-gradient(circle at 50% 50%, #002a3a, #0a0a18)`, `::after` con rejilla cian tenue (`repeating-linear-gradient` cada 14 %) y `::before` con una caja cian (cuadrado 26 % con borde `#00f0ff`) en el centro.
- Migración `add_game_sokoban`: `insert` en `games` (`published = false`), luego `update` a `true` al verificar. Registrar la migración en la tabla de `references/production/prod-setup.md`.
- Canvas lógico **560×560**.
- HUD de React: puntaje, **nivel** (= puzzle actual) y stats extra `time` ("TIEMPO", `int`, segundos del reloj global) y `boxes` ("CAJAS", `int`, cajas fuera de meta en el puzzle actual).
- Sin HUD nativo de texto en el canvas; la barra de tiempo de 6 px en el borde superior es escenario. Sin overlays.
- Controles: `←↑→↓` y `WASD` mueven (auto-repetición); `R` reinicia el puzzle; `N` salta el puzzle. `P` (pausa) la maneja React.
- Leaderboard: sin cambios de código; usa `submitScore` y `scores.game_id = 'sokoban'`.
- Actualizar `CLAUDE.md` (lista de motores y specs) y `references/implemented-games.md` (fila `sokoban`).

**Out of scope (para specs futuras):**

- Controles táctiles / gamepad virtual (`touch` en el def; lo añade `mobile-porter`), mouse, HiDPI.
- Skins (`skins.ts`; lo añade `skin-designer`).
- Sonido y música.
- Deshacer, semilla compartida/desafío diario, niveles fijos.
- Detección automática de bloqueos (deadlocks).
- Animación interpolada entre celdas.
- Cambios de esquema Supabase y del contrato `GameEvents`.
- Tests automatizados (no hay runner).

---

## Data model

Fila de catálogo:

    insert into public.games
      (id, title, short, long, cat, color, cover, players_min, players_max, controls, tags, difficulty, sort_order, published)
    values
      ('sokoban', 'SOKOBAN', 'Ordena almacenes antes de que acabe el tiempo.',
       'Empuja todas las cajas a sus metas con las flechas o WASD antes de que el reloj llegue a cero. Cada almacén se genera al azar, siempre tiene solución y trae más cajas que el anterior. Resolverlo te devuelve segundos y suma puntos, más si eres rápido. ¿Atascado? R reinicia el almacén y N lo salta, ambos a cambio de tiempo.',
       'ARCADE', 'cyan', 'cover-sokoban', 1, 1, '{keyboard}', '{CONTRARRELOJ,LÓGICA}', 4, 7, false);

Definición del motor:

    export const sokobanDef: GameEngineDef = {
      width: 560, height: 560,
      showLevel: true,
      stats: [
        { key: "time", label: "TIEMPO", color: "cyan", format: "int" },
        { key: "boxes", label: "CAJAS", format: "int" },
      ],
      create: createSokoban,
    };

Estado interno (dentro de `createSokoban`): `rng` (mulberry32 con semilla `Date.now() ^ (Math.random() * 2**32)` por partida), `puzzleIndex` (1…), `walls: Set<number>`, `goals: Set<number>`, `boxes: Set<number>` (índice `y * 10 + x`), `player {x,y}`, `facing`, `initial` (copia del puzzle recién generado para `R`), `timeLeftMs`, `puzzleElapsedMs`, `lastSecShown`, `score`, `heldDir`, `repeatMs`, `transitionMs`, `paused`, `finished`, `lastTime`, `rafId`, `destroyed`.

Convenciones fijas (heredadas de SPEC 05):

- Eventos solo al cambiar el valor, nunca por frame: `onScore`, `onLevel`, `onStat("time", s)` (solo cuando cambia `Math.ceil(timeLeftMs / 1000)`), `onStat("boxes", n)`. Al iniciar/reiniciar se emiten `onScore(0)`, `onLevel(1)`, `onStat("time", 90)`, `onStat("boxes", n)`.
- Game over: sin vidas en este juego, así que no se emite `onLives`; al llegar el reloj a 0 se emite `onGameOver(score)` y el motor deja de actualizar y de reaccionar a teclas. El último frame queda en el canvas.
- Se ignoran `keydown/keyup` con target `input/textarea/select`; `preventDefault` en flechas solo con el juego activo y sin pausa. **No** se filtra `e.isTrusted`. La auto-repetición la gestiona el motor (se ignora `e.repeat` del sistema).
- Pausa/blur/destroy congelan el reloj y sueltan `heldDir`; al reanudar se reinicia `lastTime`; `dt` capado a **50 ms**.
- `destroy()` idempotente y seguro en StrictMode; cancela rAF y listeners (`keydown`, `keyup`, `blur`).
- Sin overlays de pausa, transición ni game over dentro del canvas.

### Generador (`generatePuzzle(index, rng)`)

Sala 10×10: anillo exterior siempre muro; interior 8×8 (x, y en 1–8).

1. **Cajas** `B(index)`: 1 si `index = 1`; 2 si 2–3; 3 si 4–6; 4 si ≥ 7.
2. **Muros interiores** `K(index) = min(3 + index, 12)`: se colocan uno a uno en celdas interiores al azar; una colocación se descarta si deja el suelo interior desconectado (flood fill). Máx. 20 intentos por muro; si se agotan, ese muro no se coloca.
3. **Metas y cajas:** se eligen `B` celdas de suelo distintas al azar; ahí van las metas y, al empezar, las cajas encima (estado resuelto). El jugador va a otra celda de suelo libre al azar.
4. **Tirones inversos:** `S = 60 + 20·B` pasos. En cada paso se elige una dirección `d` al azar; si `jugador + d` es suelo sin caja, entonces: si hay caja en `jugador − d`, con probabilidad **0,7** se tira de ella (la caja pasa a la celda del jugador); en todo caso el jugador avanza a `jugador + d`. Cada tirón es el inverso exacto de un empuje, así que el puzzle resultante siempre tiene solución.
5. **Aceptación:** el intento vale si hay al menos `max(1, B − 1)` cajas fuera de meta y se hicieron al menos `3·B` tirones. Si no, se repite desde el paso 2 (máx. 30 intentos); a partir del intento 31 se usa `K = 0` y se acepta el primer intento con al menos 1 caja fuera de meta.

### Reglas del juego

- **Movimiento:** paso a la celda vecina si es suelo libre; si es caja y detrás hay suelo libre o meta libre, se empuja. Muro, o caja contra muro/caja: no pasa nada. Nunca se tira de una caja. Mantener una dirección repite el paso tras **180 ms** y luego cada **110 ms**; soltar (`keyup`) detiene la repetición; pulsar otra dirección la sustituye.
- **Reloj global:** empieza en **90 s** y corre siempre que no haya pausa ni transición. Máximo **180 s**.
- **Puzzle resuelto** (todas las cajas en meta): se suman `100·B + 5·max(0, 30 − floor(segundos en este puzzle))` puntos y `15 + 5·B` segundos al reloj (tope 180). Ejemplo: puzzle 1 (B = 1) resuelto en 8 s → +100 + 110 = **210** puntos y +20 s. Se espera **400 ms** (`transitionMs`, sin input, reloj parado) y se genera el puzzle `index + 1`; `onLevel(index + 1)`.
- **Reiniciar (`R`):** −**5 s** y el puzzle vuelve a `initial`; `puzzleElapsedMs` no se reinicia.
- **Saltar (`N`):** −**15 s**, sin puntos; se genera un puzzle nuevo con el **mismo** `index` (no sube el nivel) y `puzzleElapsedMs = 0`.
- Si `R` o `N` dejan el reloj en ≤ 0, la partida termina inmediatamente.
- **Fin:** reloj a 0 → `onGameOver(score)`. No hay victoria; la partida es infinita hasta agotar el tiempo.
- **Dibujo:** fondo `#0a0a18`; suelo `#0e1a24` con borde `#13283a` de 1 px; muro `#123a4a` con biselado `#1f5a70` arriba/izquierda; meta = anillo de radio 10 con trazo `#ff2bd6` de 2 px; caja = cuadrado de 46 px `#0a6a80` con borde `#00f0ff` de 2 px; caja en meta = relleno `#00f0ff` y borde `#39ff14` de 3 px; jugador = rombo amarillo `#ffd23f` de 40 px orientado hacia `facing`; barra de tiempo en `y = 0..6` de ancho `560·timeLeft/180`, `#00f0ff` (o `#ff2bd6` con menos de 15 s).

---

## Implementation plan

1. Leer `node_modules/next/dist/docs/01-app/` según `AGENTS.md` y `lib/games/snake/engine.ts` (patrón vigente). Aplicar la migración `add_game_sokoban` con `published = false` (`mcp__supabase__apply_migration`) y registrarla en `references/production/prod-setup.md`. Verificar: `execute_sql` muestra la fila con `sort_order` 7.
2. Añadir `.cover-sokoban` en `app/globals.css`. Verificar: `npm run build`.
3. Crear `lib/games/sokoban/generator.ts` (`mulberry32`, `generatePuzzle`). Verificar: `npm run lint`; en consola del navegador o script temporal no versionado, generar 200 puzzles por cada `B` y comprobar que ninguno sale resuelto, que cajas = metas y que el suelo es conexo.
4. Crear `lib/games/sokoban/draw.ts` (`PALETTE` + funciones de dibujo). Verificar: `npm run lint`.
5. Crear `lib/games/sokoban/engine.ts` y exportar `sokobanDef`. Verificar: `npm run lint` y `npm run build`.
6. Registrar en `lib/games/registry.ts`. Verificar: `/games/sokoban/jugar` carga el canvas (con `published = false` la ficha da 404; probar `/jugar`).
7. Verificación en navegador (Playwright o manual): resolver varios puzzles (puntos y segundos sumados), auto-repetición, `R` y `N` (descuentos), reloj a 0, pausa (botón y `P`), FIN, guardar puntaje, "JUGAR DE NUEVO", consola limpia.
8. `update games set published = true where id = 'sokoban'` (también registrado en `prod-setup.md`). Verificar: tarjeta en `/games` y home, ficha, puntaje en top 10 y pestaña en `/salon`. Borrar filas de prueba de `scores`.
9. Actualizar `CLAUDE.md` y `references/implemented-games.md`; `npm run lint` y `npm run build`.

---

## Acceptance criteria

- [ ] `npm run lint` y `npm run build` terminan sin errores.
- [ ] `games` contiene `sokoban` con `published = true` y los metadatos del spec (`ARCADE`, `cyan`, dificultad 4, `sort_order` 7, tags `CONTRARRELOJ`/`LÓGICA`); `get_advisors` sin nuevas advertencias.
- [ ] La tarjeta (con `.cover-sokoban`), la ficha `/games/sokoban` y el home muestran el juego desde la BD.
- [ ] `/games/sokoban/jugar` muestra el canvas 1:1 sin desborde a 375 px y 1280 px.
- [ ] El HUD no muestra vidas; muestra puntaje, NIVEL, TIEMPO (empieza en 90) y CAJAS.
- [ ] Puzzle 1 tiene 1 caja; puzzles 2–3, 2 cajas; 4–6, 3 cajas; 7 en adelante, 4 cajas. Ninguno aparece ya resuelto.
- [ ] Todos los puzzles generados en la prueba del paso 3 (200 por cada `B`) cumplen cajas = metas, suelo conexo y al menos una caja fuera de meta.
- [ ] `←↑→↓` y `WASD` mueven una celda; mantener la tecla repite a los 180 ms y luego cada 110 ms; soltar detiene; las flechas no hacen scroll.
- [ ] Empujar contra muro o caja no mueve nada; nunca se tira de una caja.
- [ ] Resolver el puzzle 1 en 8 s suma exactamente 210 puntos y 20 s; el reloj nunca pasa de 180.
- [ ] Tras resolver hay 400 ms sin input ni reloj y NIVEL sube en 1.
- [ ] `R` resta 5 s y restaura el puzzle tal como se generó; `N` resta 15 s, no suma puntos y genera otro puzzle sin subir NIVEL.
- [ ] Al llegar TIEMPO a 0 (también por `R`/`N`) se abre el modal de puntaje; no se emite `onLives`.
- [ ] Pausa (botón y `P`) congela reloj, input y auto-repetición; reanudar sin saltos de tiempo.
- [ ] FIN y game over natural abren el modal con el puntaje correcto; teclear en el input (flechas, WASD, R, N) no afecta al juego.
- [ ] Guardar inserta en `scores` con `game_id = 'sokoban'`, nombre y puntaje; sin doble guardado.
- [ ] El puntaje aparece en `/games/sokoban` (top 10) y en una pestaña de `/salon`, sin reiniciar el servidor.
- [ ] "JUGAR DE NUEVO" empieza limpio (puntaje 0, nivel 1, TIEMPO 90, puzzle nuevo de 1 caja).
- [ ] Desmontar en juego cancela rAF y listeners; sin dos loops en StrictMode.
- [ ] Asteroids, Tetris, Arkanoid, Snake y Frogger sin regresión.
- [ ] Sin errores ni warnings de hydration en `/games/sokoban/jugar`.
- [ ] `CLAUDE.md` y `references/implemented-games.md` listan el nuevo motor; la migración consta en `prod-setup.md`.

---

## Decisions

- **Sí:** motor nuevo desde cero; **No:** portar código externo (no existe en el repo).
- **Sí:** generación por tirones inversos desde el estado resuelto, que garantiza solución sin solver. **No:** colocación aleatoria más solver BFS en el cliente (caro e innecesario).
- **Sí:** reloj global con bonificación de tiempo; partida corta y competible. **No:** vidas (no se declara `initialLives`).
- **No:** deshacer; los errores se corrigen con `R`/`N` pagando tiempo (diferencia clave con la variante 01).
- **Sí:** PRNG `mulberry32` por instancia con semilla por partida, sin globals. **No:** semilla compartida o desafío diario (otro spec).
- **Sí:** auto-repetición 180/110 ms para un ritmo arcade.
- **Sí:** `cat` `ARCADE`, color `cyan`, dificultad 4 (el reloj presiona más que el puzzle fijo).
- **Sí:** tamaño fijo 10×10 para que el canvas no cambie entre puzzles.
- **Sí:** colores en `PALETTE` dentro del motor. **No:** skins en este spec (las hace `skin-designer`).
- **No:** detección de deadlocks; el jugador usa `R` o `N`.
- **No:** táctil, sonido, HiDPI (specs aparte).
- **Sí:** publicar al final (`published = false` hasta verificar).
- **Sí:** leaderboard reutiliza `scores`/`submitScore`; **No:** tablas o columnas nuevas.
- **No:** tests automatizados; verificación manual/Playwright.

---

## Risks

| Risk | Mitigation |
| --- | --- |
| El generador produce puzzles triviales (caja a un empuje de la meta). | Aceptación exige `3·B` tirones y `max(1, B−1)` cajas fuera de meta; ajustable solo editando el spec. |
| Muros interiores aíslan zonas o encierran al jugador. | Cada muro se valida con flood fill antes de fijarse; caída a `K = 0` tras 30 intentos. |
| Bucle largo de generación bloquea un frame. | Límite de intentos fijo; con `K = 0` y 8×8 libre la aceptación es inmediata en la práctica. |
| Auto-repetición sigue tras perder foco o pausar. | Blur/pausa/destroy vacían `heldDir`; `keyup` lo limpia. |
| `R`/`N` usados para "farmear" puzzles fáciles. | `N` no suma puntos y cuesta 15 s; `R` cuesta 5 s y no reinicia el cronómetro de bonus. |
| `dt` grande tras pausar o cambiar de pestaña consume tiempo de golpe. | `lastTime` se reinicia al reanudar; `dt` capado a 50 ms. |
| Teclas de juego actúan mientras se escribe el nombre. | Ignorar `input/textarea/select`; el motor está `finished` con el modal abierto. |
| Doble loop / listeners por StrictMode. | `destroy` idempotente y bandera `destroyed`; criterio de aceptación. |
| Next 16 difiere del conocimiento previo. | Paso 1 consulta `node_modules/next/dist/docs/`. |

---

## What is **not** in this spec

- Controles táctiles, mouse y HiDPI.
- Skins (classic/neon/retro).
- Sonido y música.
- Deshacer, niveles fijos, semilla compartida o desafío diario.
- Detección de bloqueos y animación interpolada.
- HUD nativo de texto dentro del canvas y overlays de pausa/transición/game over.
- Cambios de esquema Supabase o del contrato de motores.
- Tests automatizados.

Cada uno, si llega, va en su propio spec.

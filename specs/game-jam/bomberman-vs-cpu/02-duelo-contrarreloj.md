# SPEC GJ-bomberman-vs-cpu-02 — Juego real: BOMBERMAN VS CPU (variante: duelo contrarreloj) (motor TS nuevo + canvas en React)

> **Status:** Propuesto
> **Depends on:** SPEC 05, SPEC 06, SPEC 07
> **Date:** 2026-12-15
> **Variant:** 02 de 2 — Duelo 1 vs 1 de 180 s contra un rival CPU que reaparece y sube de categoría cada vez que lo eliminas, con reacciones en cadena que multiplican puntos, patada de bomba, gemas y ladrillos que se regeneran.
> **Objective:** Crear un motor TypeScript de Bomberman vs CPU (variante duelo contrarreloj) dibujado con primitivas, registrado en `ENGINES`, publicado en el catálogo y con leaderboard en `/games/bomberman-vs-cpu` y `/salon`.

---

## Por qué existe este spec

Variante 02 de 2 de la game jam de Bomberman vs CPU. Es un **arcade de puntuación contrarreloj**: una partida dura como máximo **180 s** en una arena 13×11 frente a **un único rival CPU**. Morir no reinicia el mapa: el jugador reaparece en su esquina (3 vidas) y el rival reaparece siempre, **una categoría más fuerte** cada vez que lo eliminas. El puntaje sale de romper ladrillos (multiplicado por la **profundidad de la cadena** de bombas), recoger **gemas**, eliminar al rival y un bonus final si superas el marcador del rival. Los ladrillos **se regeneran** cada 20 s para que siempre haya qué romper. El jugador puede **patear bombas**. Se distingue de la variante 01 (modo batalla por rondas contra 3 bots, último en pie, power-ups clásicos con velocidad, mapa nuevo por ronda, sin cadenas puntuadas ni límite global de tiempo).

**No hay código original que portar** ni assets: `references/started-games/` solo trae Asteroids, Tetris y Arkanoid, y `references/snake-assets/` es de Snake. El motor se escribe desde cero con el patrón `createX(canvas, events) → GameController` de SPEC 05/07 (referencia vigente: `lib/games/snake/engine.ts`) y se dibuja todo con formas, arcos y gradientes. No existe clase cover para este juego en `app/globals.css`; se crea `.cover-bomberman-vs-cpu`.

Decisiones fijadas por el agente (no se reabren): `id` `bomberman-vs-cpu`, título `BOMBERMAN VS CPU`, `cat` `ARCADE`, color `cyan`, `sort_order` **7** (siguiente libre; frogger = 5 implementado y `missile-command` = 6 reservado por sus specs propuestos), dificultad 3, tags `BOMBAS` y `CONTRARRELOJ`, 1 jugador humano, teclado. Canvas **624×528**, rejilla **13×11 celdas de 48 px**. **3 vidas** (`initialLives: 3`), **nivel = categoría del rival** (`showLevel: true`), stats extra `TIEMPO` (segundos restantes de la partida) y `RIVAL` (puntaje del rival). Sin sonido, sin imágenes.

Reglas definidas por este spec: ver "Reglas del juego" en Data model. No se inventan reglas en implementación.

---

## Scope

**In:**

- Motor `lib/games/bomberman-vs-cpu/engine.ts`: sin globals de módulo; exporta `bombermanVsCpuDef: GameEngineDef` con `createBombermanVsCpu(canvas, events) → GameController`.
- Módulo `lib/games/bomberman-vs-cpu/map.ts`: constantes (`COLS = 13`, `ROWS = 11`, `CELL = 48`, `SPAWN_PLAYER`, `SPAWN_RIVAL`, `SAFE_CELLS`), `generateMap(rand)`, `regenBlocks(world, rand)` e `isPassable(world, x, y, entity)`; funciones puras.
- Módulo `lib/games/bomberman-vs-cpu/ai.ts`: funciones puras `blastCells(world, x, y, fire)`, `dangerMap(world)`, `bfs(world, from, goal, opts)`, `findEscape(world, cell, fire, maxSteps)`, `rivalParams(tier)`, `chainPoints(depth)` y `decideRival(rival, world, rand) → { path: Cell[], placeBomb: boolean }`.
- Módulo `lib/games/bomberman-vs-cpu/draw.ts`: `drawFloor`, `drawPillar`, `drawBlock`, `drawItem`, `drawBomb`, `drawFlame`, `drawCharacter`, `drawChainLabel` con primitivas Canvas 2D. Todos los colores salen de una constante `PALETTE` del motor (facilita el spec de skins posterior).
- Entrada `"bomberman-vs-cpu"` en `lib/games/registry.ts`.
- Clase `.cover-bomberman-vs-cpu` en `app/globals.css`: fondo `radial-gradient(circle at 50% 50%, #002a3a, #0a0a18)`; `::after` con dos bombas (círculos negros de 18 px con borde `var(--cyan)`) a izquierda y derecha y un rombo `var(--magenta)` (gema) en el centro; `::before` con una línea horizontal de llamas `var(--yellow)` de 10 px que une las dos bombas (cadena); `filter: drop-shadow(0 0 6px rgba(0,245,255,0.6))`.
- Migración `add_game_bomberman_vs_cpu`: `insert` en `games` (`published = false`), luego `update` a `true` al verificar. Registrar ambas en la tabla de `references/production/prod-setup.md`.
- Canvas lógico **624×528**.
- HUD de React: puntaje, **3 vidas**, **nivel** (= categoría del rival), stats extra `time` ("TIEMPO", `seconds`) y `rival` ("RIVAL", `int`).
- Sin HUD nativo de texto en el canvas, salvo la etiqueta efímera `×N` de una cadena (efecto de juego, no overlay) y las letras-icono de los objetos.
- Controles: `←↑→↓` y `WASD` mueven (y patean si se tiene patada); `Espacio` o `X` colocan bomba. `P` (pausa) la maneja React.
- Leaderboard: sin cambios de código; usa `submitScore` y `scores.game_id = 'bomberman-vs-cpu'`.
- Actualizar `CLAUDE.md` (lista de motores y specs) y `references/implemented-games.md` (fila `bomberman-vs-cpu`).

**Out of scope (para specs futuras):**

- Controles táctiles / gamepad virtual (`touch` en el def; lo añade `mobile-porter`), HiDPI.
- Skins (`skins.ts`; lo añade `skin-designer`).
- Sonido y música.
- Multijugador humano local u online; más de un rival.
- Power-up de velocidad, guante, bomba remota, calaveras; detonación manual.
- Selector de duración o de dificultad.
- Cambios de esquema Supabase y del contrato `GameEvents`.
- Tests automatizados (no hay runner).

---

## Data model

Fila de catálogo:

    insert into public.games
      (id, title, short, long, cat, color, cover, players_min, players_max, controls, tags, difficulty, sort_order, published)
    values
      ('bomberman-vs-cpu', 'BOMBERMAN VS CPU', 'Tres minutos, un rival y bombas en cadena.',
       'Duelo contrarreloj de tres minutos contra un rival de la CPU. Muévete con las flechas o WASD, coloca bombas con Espacio y encadena explosiones: cada bomba que hace estallar a otra multiplica los puntos de los ladrillos. Recoge gemas, patea bombas y elimina al rival, que vuelve cada vez más fuerte. Los ladrillos reaparecen cada 20 segundos. Si terminas con más puntos que el rival, ganas un bonus. Tienes tres vidas.',
       'ARCADE', 'cyan', 'cover-bomberman-vs-cpu', 1, 1, '{keyboard}', '{BOMBAS,CONTRARRELOJ}', 3, 7, false);

Definición del motor:

    export const bombermanVsCpuDef: GameEngineDef = {
      width: 624, height: 528,
      initialLives: 3,
      showLevel: true,
      stats: [
        { key: "time", label: "TIEMPO", color: "yellow", format: "seconds" },
        { key: "rival", label: "RIVAL", color: "magenta", format: "int" },
      ],
      create: createBombermanVsCpu,
    };

Estado interno (dentro de `createBombermanVsCpu`): `cells: CellType[ROWS][COLS]` (`"floor" | "pillar" | "block"`), `items: { x, y, type: "gem" | "bomb" | "fire" | "kick", ms }[]`, `burning: { x, y, ms, chainId, depth, owner }[]`, `bombs: { x, y, fuseMs, fire, owner, passers: Set<entityId>, slide: Dir | null, slideMs }[]`, `flames: { x, y, ms, owner, chainId, depth }[]`, `chains: Map<chainId, { owner, bombs, open, x, y }>`, `labels: { text, x, y, ms }[]`, `player` y `rival`: `{ alive, respawnMs, invulnMs, from, to, t, stepMs, maxBombs, fire, kick, dir, path, thinkMs }`, `held: string[]`, `tier`, `matchMs`, `regenMs`, `score`, `rivalScore`, `lives`, `lastSecondEmitted`, `paused`, `finished`, `lastTime`, `rafId`, `destroyed`.

Convenciones fijas (heredadas de SPEC 05):

- Eventos solo al cambiar el valor, nunca por frame: `onScore`, `onLives`, `onLevel`, `onStat("time", s)`, `onStat("rival", n)`. Al iniciar/reiniciar se emiten `onScore(0)`, `onLives(3)`, `onLevel(1)`, `onStat("time", 180)`, `onStat("rival", 0)`.
- `onStat("time", s)` se emite solo cuando cambia `Math.ceil(matchMs / 1000)`. `onStat("rival", n)` solo cuando cambia `rivalScore`. Valor 0 oculta el stat (contrato de `onStat`); esperado al inicio (RIVAL) y al acabar el tiempo (TIEMPO).
- Game over por vidas: `onLives(0)` y luego `onGameOver(score)`. Game over por tiempo: `onScore(score)` con los bonus finales y luego `onGameOver(score)`, sin cambiar vidas. En ambos casos el motor deja de actualizar y de reaccionar a teclas; el último frame queda en el canvas.
- Se ignoran `keydown/keyup` con target `input/textarea/select`; `preventDefault` en flechas y `Espacio` solo con el juego activo y sin pausa. `Espacio`/`X` ignoran `e.repeat` (una bomba por pulsación); el movimiento es continuo mientras se mantiene la tecla.
- Pausa/blur/destroy vacían `held`; al reanudar se reinicia `lastTime`; `dt` capado a **50 ms**.
- `destroy()` idempotente y seguro en StrictMode; cancela rAF y listeners (`keydown`, `keyup`, `blur`). No hay recursos asíncronos: el loop arranca en `create`.
- Sin overlays de pausa ni game over dentro del canvas.
- Aleatoriedad con `Math.random` dentro de la instancia (inyectado como `rand` a `map.ts`/`ai.ts`).

**Reglas del juego:**

- **Arena:** 13×11 celdas de 48 px. Borde exterior = `pillar`; pilares interiores en toda celda con `x` e `y` pares (`x ∈ {2,…,10}`, `y ∈ {2,…,8}`). Jugador aparece en (1,1), rival en (11,9). **Zona segura:** (1,1),(2,1),(1,2) y (11,9),(10,9),(11,8) nunca llevan ladrillo.
- **Generación inicial:** cada celda libre fuera de zona segura lleva ladrillo con probabilidad **0.6**. Los objetos no se ocultan al generar: se sortean al destruir el ladrillo.
- **Regeneración:** `regenMs` cuenta **20 000** ms; al llegar a 0, si hay menos de **35** ladrillos se colocan `min(10, 35 − ladrillos)` nuevos en celdas `floor` al azar sin ladrillo, bomba, llama ni objeto, fuera de zona segura y a distancia Manhattan **≥ 2** de jugador y rival (celdas ocupadas); se reinicia a 20 000.
- **Movimiento por celdas con interpolación:** de `from` a `to` (vecina) con `t` de 0 a 1 en `stepMs`; **celda ocupada** = `to` si `t ≥ 0.5`, si no `from`. El jugador, al llegar a una celda, toma la última dirección de `held`; si la celda destino es transitable da el paso; puede invertir a mitad de paso (`from ↔ to`, `t = 1 − t`). `stepMs` del jugador fijo **180**. Las entidades no se bloquean entre sí ni hacen daño por contacto.
- **Transitable:** `floor` sin ladrillo, sin ladrillo ardiendo y sin bomba (salvo `passers`: quien estaba en la celda al colocarla, hasta que la abandona).
- **Patada:** si el jugador tiene `kick` e intenta avanzar desde una celda hacia una vecina con bomba (que no sea `passer`), no se mueve y la bomba se desliza en esa dirección a **1 celda cada 80 ms** mientras la siguiente celda sea `floor` sin ladrillo, bomba, objeto ni entidad (celda ocupada); al no poder avanzar se detiene en su celda actual. La mecha sigue corriendo durante el deslizamiento. El rival nunca patea.
- **Bombas:** `Espacio`/`X` coloca una bomba en la celda ocupada si no hay ya una y las bombas activas del dueño son `< maxBombs`. Mecha **2000 ms**. Al estallar genera llamas en su celda y en cruz hasta `fire` celdas por dirección: se detiene antes de un `pillar`; en un ladrillo lo incluye, lo pone a arder **400 ms** y se detiene; en un objeto lo destruye y se detiene; en otra bomba la hace estallar en ese mismo frame y se detiene. Cada llama dura **400 ms**.
- **Cadenas:** una bomba que estalla por mecha abre una cadena nueva (`chainId` nuevo, `depth = 1`, `owner` = dueño de esa bomba). Una bomba que estalla por llama de la cadena `c` con profundidad `d` pertenece a `c` con `depth = d + 1` (aunque su dueño sea el otro personaje). Todo lo que destruye una cadena se acredita a su `owner`.
- **Puntos** (se suman a `score` si el `owner` es el jugador, a `rivalScore` si es el rival): ladrillo **10 × min(depth, 5)** (`chainPoints(depth)`); eliminar al otro personaje **300**; gema **100**; otro objeto **20** (el que lo coge, no la cadena). **Bonus de cadena:** cuando ya no quedan llamas ni ladrillos ardiendo de una cadena, si estallaron `bombs ≥ 3` bombas en ella se suman **100 × (bombs − 2)** a su dueño y se muestra la etiqueta `×bombs` durante 800 ms en la celda de la primera bomba.
- **Objetos:** al terminar de arder un ladrillo, con probabilidad **0.35** deja un objeto: `gem` (0.5), `bomb` (0.2: +1 bomba, máx. 6), `fire` (0.2: +1 alcance, máx. 6), `kick` (0.1: activa patada; si el jugador ya la tiene se convierte en `gem`). Duran **10 000 ms** y parpadean los últimos 2000 ms. Los coge quien entra en su celda; el rival coge todos, pero `kick` no tiene efecto en él.
- **Stats base del jugador:** `maxBombs = 1`, `fire = 2`, `kick = false`. Al morir los pierde (vuelve a la base).
- **Rival por categoría `tier`** (`rivalParams(tier)`, `tier` de 1 a 6): `thinkMs = 380 − 50 × (tier − 1)`, `stepMs = 230 − 15 × (tier − 1)`, `maxBombs` base `1 + floor((tier − 1) / 2)`, `fire` base `2 + floor((tier − 1) / 3)`, `aggression = min(0.9, 0.5 + 0.08 × (tier − 1))`, `wander = max(0.05, 0.25 − 0.04 × (tier − 1))`. Sus objetos `bomb`/`fire` se suman sobre la base (mismos máximos) y se pierden al morir.
- **Muerte del jugador:** si su celda ocupada tiene llama activa y `invulnMs ≤ 0`, muere: `lives -= 1`, `onLives(lives)`, +300 al rival si la cadena es suya (un suicidio no puntúa). Si `lives = 0`, game over inmediato (sin bonus finales). Si no, desaparece **1500 ms**, reaparece en (1,1) con stats base y **2000 ms** de invulnerabilidad (parpadeo). Sus bombas activas siguen en juego.
- **Muerte del rival:** misma regla de llama; +300 al dueño de la cadena salvo que sea el propio rival (un suicidio no puntúa). Si lo eliminó el jugador, `tier = min(6, tier + 1)` y `onLevel(tier)`. Reaparece a los **3000 ms** en (11,9) con los stats base de su `tier` y **2000 ms** de invulnerabilidad.
- **Tiempo:** `matchMs` empieza en **180 000** y baja con `dt` solo en juego. Al llegar a 0: +**200 × vidas** restantes y, si `score > rivalScore`, +**1000**; luego `onScore(score)` y `onGameOver(score)`.
- **IA (`decideRival`)**: replanifica al llegar a una celda si no tiene `path` pendiente, o cuando han pasado `thinkMs` desde la última decisión (al llegar a la siguiente celda); entre decisiones sigue su `path` y se detiene si la siguiente celda deja de ser transitable o tiene llama activa. Si el jugador está muerto o invulnerable, el rival se salta el paso 2. `dangerMap` = celdas en la cruz de alguna bomba (con su alcance y mismas reglas de bloqueo, en su celda actual) + llamas activas. Prioridades:
  1. **Huir:** si su celda está en `dangerMap`, `path` = BFS a la celda transitable más cercana fuera de `dangerMap` (puede cruzar celdas en peligro, nunca llamas activas).
  2. **Atacar:** si el jugador está en la cruz que produciría una bomba suya ahora, tiene bomba disponible, `rand < aggression` y `findEscape` encuentra salida en ≤ `floor(2000 / stepMs) − 1` pasos → coloca bomba y `path` = salida.
  3. **Deambular:** con probabilidad `wander`, un paso a una vecina transitable fuera de `dangerMap` al azar.
  4. **Objeto:** si hay un objeto a ≤ **6** pasos por celdas fuera de `dangerMap` (gemas primero) → `path` hacia él.
  5. **Romper:** si es vecino de un ladrillo, tiene bomba disponible, `rand < 0.85` y `findEscape` encuentra salida → coloca bomba y `path` = salida.
  6. **Perseguir:** `path` = primeros **3** pasos del BFS hacia una vecina del jugador por celdas fuera de `dangerMap`; si es inalcanzable, BFS a la celda más cercana vecina de un ladrillo.
  - Los pasos 3–6 nunca entran en celdas de `dangerMap`.
- **Dibujo:** suelo `#0a0a18` con damero `#0d1a26`; pilares `#1a2a3a` con borde `#3a5a7a`; ladrillos `#5a2a6a` con juntas `#2a1030`, ardiendo con tinte `#ff6a00`. Bomba: círculo `#111` de radio 17 con borde `#00f5ff` que late (±2 px a 4 Hz; a 8 Hz en los últimos 500 ms) y chispa `#ffe600`. Llamas: rectángulo de 38 px de grosor con gradiente `#ffffff` → `#ffe600` → `#ff6a00`; profundidad ≥ 2 viran a `#ff2bd6` en el borde. Objetos: gema = rombo `#ff2bd6` de 30 px con brillo blanco; `bomb`/`fire`/`kick` = cuadrado redondeado de 32 px con borde `#00f5ff` y letra `B`/`F`/`K` blanca 18 px monoespaciada. Jugador: círculo de radio 18 `#ffffff` con visor `#00f5ff`; rival: círculo `#ff2bd6` con visor `#ffe600` y tantas muescas en la cabeza como `tier`. Invulnerable: parpadeo 100 ms / 100 ms. Etiqueta de cadena: `×N` `#ffffff`, 20 px monoespaciada, sube 30 px y se desvanece.

---

## Implementation plan

1. Leer `node_modules/next/dist/docs/01-app/` según `AGENTS.md` y `lib/games/snake/engine.ts` (patrón vigente). Crear `.cover-bomberman-vs-cpu` en `app/globals.css`. Aplicar migración `add_game_bomberman_vs_cpu` con `published = false` (`mcp__supabase__apply_migration`) y anotarla en `references/production/prod-setup.md`. Verificar: `execute_sql` `select * from games where id = 'bomberman-vs-cpu'` muestra la fila con `sort_order` 7; `npm run build`.
2. Crear `lib/games/bomberman-vs-cpu/map.ts`. Verificar: `npm run lint`; un mapa tiene 20 pilares interiores y las 6 celdas de zona segura libres; `regenBlocks` con 30 ladrillos añade 5 y respeta la distancia ≥ 2.
3. Crear `lib/games/bomberman-vs-cpu/ai.ts`. Verificar: `npm run lint`; `rivalParams(1)` = `{ thinkMs: 380, stepMs: 230, maxBombs: 1, fire: 2, aggression: 0.5, wander: 0.25 }`; `rivalParams(6)` = `{ thinkMs: 130, stepMs: 155, maxBombs: 3, fire: 3, aggression: 0.9, wander: 0.05 }`; `chainPoints(1) = 10`, `chainPoints(7) = 50`.
4. Crear `lib/games/bomberman-vs-cpu/draw.ts`. Verificar: `npm run lint`.
5. Crear `lib/games/bomberman-vs-cpu/engine.ts` y exportar `bombermanVsCpuDef`. Verificar: `npm run lint` y `npm run build`.
6. Registrar `"bomberman-vs-cpu"` en `lib/games/registry.ts`. Verificar: `/games/bomberman-vs-cpu/jugar` carga el canvas (con `published = false` la ficha da 404; probar `/jugar`).
7. Verificación en navegador (Playwright o manual): moverse e invertir a mitad de paso, bomba y salida de ella, cadena de 3 bombas (puntos ×depth, bonus +100 y etiqueta `×3`), recoger gema (+100) y power-ups (+20), patear una bomba hasta un obstáculo, regeneración a los 20 s, matar al rival (+300, nivel 2, reaparece a los 3 s con parpadeo), morir y reaparecer con stats base e invulnerabilidad, RIVAL sube cuando el rival puntúa, fin por tiempo con bonus de vidas y de victoria, fin por vidas, pausa (botón y `P`), FIN, guardar puntaje, "JUGAR DE NUEVO", consola limpia.
8. `update games set published = true where id = 'bomberman-vs-cpu'` (anotar también en `prod-setup.md`). Verificar: tarjeta en `/games` y home, ficha, puntaje en top 10 y pestaña en `/salon`. Borrar filas de prueba de `scores`; `get_advisors` sin advertencias nuevas.
9. Actualizar `CLAUDE.md` y `references/implemented-games.md`; `npm run lint` y `npm run build`.

---

## Acceptance criteria

- [ ] `npm run lint` y `npm run build` terminan sin errores.
- [ ] `games` contiene `bomberman-vs-cpu` con `published = true` y los metadatos del spec (`sort_order` 7); `get_advisors` sin nuevas advertencias.
- [ ] La tarjeta (con `.cover-bomberman-vs-cpu`), la ficha `/games/bomberman-vs-cpu` y el home muestran el juego desde la BD (1 jugador, teclado, tags `BOMBAS`/`CONTRARRELOJ`, dificultad 3, color cyan, categoría ARCADE).
- [ ] `/games/bomberman-vs-cpu/jugar` muestra el canvas 624×528 sin desborde a 375 px y 1280 px.
- [ ] `←↑→↓` y `WASD` mueven al jugador a 180 ms por celda; se puede invertir a mitad de paso; pilares, ladrillos y bombas bloquean; las flechas y `Espacio` no hacen scroll.
- [ ] `Espacio`/`X` colocan una bomba por pulsación (mantener no repite), respetando `maxBombs`; la bomba estalla a los 2000 ms en cruz de alcance 2 y las llamas duran 400 ms.
- [ ] Ladrillo destruido por una cadena del jugador suma 10 × profundidad (tope 50); una cadena de N ≥ 3 bombas suma 100 × (N − 2) al cerrarse y muestra `×N`.
- [ ] Un ladrillo destruido deja objeto con probabilidad 0.35; la gema suma 100 y los demás 20; los objetos desaparecen a los 10 s (parpadean los últimos 2 s).
- [ ] Con `K` recogida, caminar contra una bomba la desliza a 1 celda / 80 ms hasta el primer obstáculo sin mover al jugador.
- [ ] Cada 20 s, con menos de 35 ladrillos, aparecen hasta 10 nuevos, nunca en zona segura ni a menos de 2 celdas de un personaje.
- [ ] Eliminar al rival suma 300, sube el nivel del HUD (tope 6) y el rival reaparece a los 3 s en (11,9) con 2 s de invulnerabilidad y parámetros de `rivalParams(tier)`.
- [ ] Morir resta una vida, suma 300 a RIVAL si fue su cadena, y el jugador reaparece a los 1,5 s en (1,1) con 1 bomba, alcance 2, sin patada y 2 s de invulnerabilidad; un suicidio no da puntos a nadie.
- [ ] El rival huye de las bombas, rompe ladrillos, recoge gemas y ataca; RIVAL en el HUD sube solo cuando cambia su puntaje.
- [ ] Al llegar TIEMPO a 0 se suman 200 × vidas y, si `score > rivalScore`, 1000; luego se abre el modal con ese puntaje sin cambiar vidas.
- [ ] Perder la 3.ª vida emite `onLives(0)` y luego `onGameOver` sin bonus finales.
- [ ] El HUD de React refleja puntaje, vidas (3 → 0), nivel (categoría del rival), TIEMPO (1 cambio por segundo, desde 180) y RIVAL; sin eventos por frame.
- [ ] Pausa (botón y `P`) congela personajes, mechas, deslizamientos, llamas, objetos, regeneración y reloj; reanudar sin salto de tiempo ni movimiento residual.
- [ ] FIN y game over natural abren el modal con el puntaje correcto; teclear en el input (flechas, `W`, `A`, `S`, `D`, `X`, espacio) no mueve ni pone bombas.
- [ ] Guardar inserta en `scores` con `game_id = 'bomberman-vs-cpu'`, nombre y puntaje; sin doble guardado.
- [ ] El puntaje aparece en `/games/bomberman-vs-cpu` (top 10) y en una pestaña de `/salon`, sin reiniciar el servidor.
- [ ] "JUGAR DE NUEVO" empieza limpio (puntaje 0, RIVAL 0, 3 vidas, nivel 1, TIEMPO 180, stats base, mapa nuevo, sin bombas, llamas ni objetos).
- [ ] Desmontar en juego cancela rAF y listeners; sin dos loops en StrictMode.
- [ ] Asteroids, Tetris, Arkanoid, Snake y Frogger sin regresión.
- [ ] Sin errores ni warnings de hydration en `/games/bomberman-vs-cpu/jugar`.
- [ ] `CLAUDE.md` y `references/implemented-games.md` listan el nuevo juego; `prod-setup.md` registra la migración.

---

## Decisions

- **Sí:** motor nuevo desde cero con reglas propias de esta variante; **No:** portar código externo (no existe en `references/`).
- **Sí:** todo dibujado con primitivas Canvas 2D; **No:** sprites ni imágenes (sin carga asíncrona, el loop arranca en `create`).
- **Sí:** duelo 1 vs 1 contrarreloj de 180 s; es la diferencia central con la variante 01 (3 bots, último en pie por rondas). Garantiza partidas cortas y puntajes comparables.
- **Sí:** respawn sin reiniciar el mapa (jugador con 3 vidas, rival infinito); **No:** rondas ni mapa nuevo por muerte.
- **Sí:** rival que sube de categoría al ser eliminado (`tier` 1–6, mostrado como nivel); la dificultad la provoca el jugador, no el reloj.
- **Sí:** multiplicador por profundidad de cadena (tope ×5) y bonus por 3+ bombas; premia la planificación y amplía el rango del leaderboard.
- **Sí:** patada de bomba solo para el jugador; **No:** que la IA patee (complicaría `dangerMap` con bombas móviles intencionales).
- **Sí:** gemas y objetos que caducan a los 10 s; **No:** power-up de velocidad (el jugador mantiene 180 ms fijos para que la comparación de puntajes sea justa).
- **Sí:** regeneración de ladrillos cada 20 s para que no se agote la fuente de puntos.
- **Sí:** el rival puntúa con las mismas reglas y se muestra como stat `RIVAL`; bonus de 1000 si lo superas.
- **Sí:** `cat` ARCADE y color cyan (arcade de puntuación); **Sí:** `.cover-bomberman-vs-cpu` nueva.
- **Sí:** `sort_order` 7 para no chocar con `missile-command` (6) si se implementa.
- **Sí:** valores de balance (mechas, llamas, probabilidades, puntos, `rivalParams`, regeneración) fijados en este spec, ajustables solo editándolo.
- **No:** sonido, táctil, HiDPI, skins (specs/subagentes aparte).
- **Sí:** publicar al final (`published = false` hasta verificar).
- **Sí:** leaderboard reutiliza `scores`/`submitScore`; **No:** tablas o columnas nuevas.
- **No:** tests automatizados; verificación manual/Playwright.

---

## Risks

| Risk | Mitigation |
| --- | --- |
| El rival se suicida con su propia bomba o con una pateada hacia él. | Toda bomba del rival exige `findEscape` con límite `floor(2000 / stepMs) − 1` pasos; `dangerMap` usa la celda actual de las bombas deslizantes y se recalcula cada frame. |
| Rival imbatible en `tier` 6. | Topes de `rivalParams` (`thinkMs` 130, `stepMs` 155, 3 bombas); verificar en el paso 7 y ajustar solo editando el spec. |
| Bonus de cadena cobrado dos veces o nunca. | `chains` por `chainId`; se cierra y elimina una sola vez cuando no quedan llamas ni ladrillos ardiendo de ese id. |
| Regeneración encierra o mata a un personaje. | Distancia Manhattan ≥ 2 a ambos, nunca en zona segura, nunca sobre bomba, llama u objeto. |
| Atrapar al jugador en el respawn (bomba en su esquina). | 2000 ms de invulnerabilidad; `passers` permite salir de una bomba en la propia celda. |
| Emitir `onStat("time")` por frame satura React. | Emitir solo cuando cambia `Math.ceil(matchMs / 1000)`. |
| `dt` grande tras pausar o cambiar de pestaña hace estallar bombas o acaba el tiempo de golpe. | `lastTime` se reinicia al reanudar y tras blur; `dt` capado a 50 ms; `matchMs` solo baja en juego. |
| Flechas, letras o espacio interfieren con el input del modal. | Ignorar `input/textarea/select`; `preventDefault` solo con juego activo y sin pausa. |
| Tecla de dirección "pegada" tras perder foco. | `blur` y `pause` vacían `held`. |
| Doble loop / listeners por StrictMode. | `destroy` idempotente con bandera `destroyed`; criterio de aceptación. |
| El id con guiones requiere comillas en `ENGINES` y `_` en la migración. | Clave `"bomberman-vs-cpu"` entre comillas; carpeta `lib/games/bomberman-vs-cpu/`; migración `add_game_bomberman_vs_cpu`. |
| Next 16 difiere del conocimiento previo. | Paso 1 consulta `node_modules/next/dist/docs/`. |

---

## What is **not** in this spec

- Controles táctiles, gamepad virtual y móvil; HiDPI.
- Skins (classic/neon/retro).
- Sonido y música.
- Multijugador humano (local u online) y más de un rival.
- Power-up de velocidad, guante, bomba remota, calaveras y detonación manual.
- Selector de duración o dificultad.
- HUD nativo de texto dentro del canvas (salvo la etiqueta de cadena) y overlays de pausa/game over.
- Cambios de esquema Supabase o del contrato de motores.
- Tests automatizados.

Cada uno, si llega, va en su propio spec.

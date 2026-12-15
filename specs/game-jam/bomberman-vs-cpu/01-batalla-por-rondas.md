# SPEC GJ-bomberman-vs-cpu-01 — Juego real: BOMBERMAN VS CPU (variante: batalla por rondas) (motor TS nuevo + canvas en React)

> **Status:** Propuesto
> **Depends on:** SPEC 05, SPEC 06, SPEC 07
> **Date:** 2026-12-15
> **Variant:** 01 de 2 — Battle clásico: el jugador contra 3 bots en una arena de 15×13 con power-ups clásicos; gana la ronda quien queda en pie y cada ronda ganada hace a los bots más listos.
> **Objective:** Crear un motor TypeScript de Bomberman vs CPU (variante batalla por rondas) dibujado con primitivas, registrado en `ENGINES`, publicado en el catálogo y con leaderboard en `/games/bomberman-vs-cpu` y `/salon`.

---

## Por qué existe este spec

Variante 01 de 2 de la game jam de Bomberman vs CPU. Es el **modo batalla clásico**: arena fija con pilares, ladrillos destructibles y tres rivales controlados por la CPU en las otras esquinas. Cada ronda termina cuando el jugador elimina a los 3 bots (ronda ganada, sube el nivel) o cuando muere o se agota el reloj (pierde una vida y repite la ronda con mapa nuevo). Los power-ups (bomba extra, fuego, velocidad) se pierden al terminar cada ronda. La dificultad la marca la **IA por ronda** (tiempo de reacción, agresividad, velocidad). Se distingue de la variante 02 (duelo 1 vs 1 contrarreloj de 180 s con rival que reaparece, reacciones en cadena con multiplicador, patada de bomba, gemas y ladrillos que se regeneran).

**No hay código original que portar** ni assets: `references/started-games/` solo trae Asteroids, Tetris y Arkanoid, y `references/snake-assets/` es de Snake. El motor se escribe desde cero con el patrón `createX(canvas, events) → GameController` de SPEC 05/07 (referencia vigente: `lib/games/snake/engine.ts`) y se dibuja todo con formas, arcos y gradientes. No existe clase cover para este juego en `app/globals.css`; se crea `.cover-bomberman-vs-cpu`.

Decisiones fijadas por el agente (no se reabren): `id` `bomberman-vs-cpu`, título `BOMBERMAN VS CPU`, `cat` `VERSUS`, color `magenta`, `sort_order` **7** (siguiente libre; frogger = 5 implementado y `missile-command` = 6 reservado por sus specs propuestos), dificultad 4, tags `BOMBAS` y `VS CPU`, 1 jugador humano, teclado. Canvas **600×520**, rejilla **15×13 celdas de 40 px**. **3 vidas** (`initialLives: 3`), **nivel = ronda** (`showLevel: true`), stats extra `TIEMPO` (segundos restantes de la ronda) y `RIVALES` (bots vivos). Sin sonido, sin imágenes.

Reglas definidas por este spec: ver "Reglas del juego" en Data model. No se inventan reglas en implementación.

---

## Scope

**In:**

- Motor `lib/games/bomberman-vs-cpu/engine.ts`: sin globals de módulo; exporta `bombermanVsCpuDef: GameEngineDef` con `createBombermanVsCpu(canvas, events) → GameController`.
- Módulo `lib/games/bomberman-vs-cpu/map.ts`: constantes (`COLS = 15`, `ROWS = 13`, `CELL = 40`, `SPAWNS`), tipos de celda (`"floor" | "pillar" | "block"`), `generateMap(rand) → { cells, items }` y `isPassable(world, x, y, entity)`; funciones puras.
- Módulo `lib/games/bomberman-vs-cpu/ai.ts`: funciones puras `blastCells(world, x, y, fire)`, `dangerMap(world)`, `bfs(world, from, goal, opts)`, `findEscape(world, cell, fire, maxSteps)`, `botParams(round)` y `decideBot(bot, world, rand) → { path: Cell[], placeBomb: boolean }`.
- Módulo `lib/games/bomberman-vs-cpu/draw.ts`: `drawFloor`, `drawPillar`, `drawBlock`, `drawItem`, `drawBomb`, `drawFlame`, `drawCharacter` con primitivas Canvas 2D. Todos los colores salen de una constante `PALETTE` del motor (facilita el spec de skins posterior).
- Entrada `"bomberman-vs-cpu"` en `lib/games/registry.ts`.
- Clase `.cover-bomberman-vs-cpu` en `app/globals.css`: fondo `radial-gradient(circle at 50% 50%, #2a0030, #0a0a18)`; `::after` con una bomba (círculo negro de 22 px con borde `var(--magenta)` y mecha `var(--yellow)`) centrada y una cruz de llamas `var(--yellow)` (dos `linear-gradient` de 12 px de grosor) detrás; `filter: drop-shadow(0 0 6px rgba(255,43,214,0.6))`.
- Migración `add_game_bomberman_vs_cpu`: `insert` en `games` (`published = false`), luego `update` a `true` al verificar. Registrar ambas en la tabla de `references/production/prod-setup.md`.
- Canvas lógico **600×520**.
- HUD de React: puntaje, **3 vidas**, **nivel** (= ronda), stats extra `time` ("TIEMPO", `seconds`) y `rivals` ("RIVALES", `int`).
- Sin HUD nativo de texto en el canvas: solo arena, personajes, bombas, llamas y objetos (los objetos llevan una letra como icono).
- Controles: `←↑→↓` y `WASD` mueven; `Espacio` o `X` colocan bomba. `P` (pausa) la maneja React.
- Leaderboard: sin cambios de código; usa `submitScore` y `scores.game_id = 'bomberman-vs-cpu'`.
- Actualizar `CLAUDE.md` (lista de motores y specs) y `references/implemented-games.md` (fila `bomberman-vs-cpu`).

**Out of scope (para specs futuras):**

- Controles táctiles / gamepad virtual (`touch` en el def; lo añade `mobile-porter`), HiDPI.
- Skins (`skins.ts`; lo añade `skin-designer`).
- Sonido y música.
- Multijugador humano local u online.
- Patada, guante, bomba remota, bomba perforante, calaveras/maldiciones y muerte súbita por cierre de arena.
- Selector de número de bots o de dificultad.
- Cambios de esquema Supabase y del contrato `GameEvents`.
- Tests automatizados (no hay runner).

---

## Data model

Fila de catálogo:

    insert into public.games
      (id, title, short, long, cat, color, cover, players_min, players_max, controls, tags, difficulty, sort_order, published)
    values
      ('bomberman-vs-cpu', 'BOMBERMAN VS CPU', 'Vuela a tres bots y sé el último en pie.',
       'Muévete con las flechas o WASD y coloca bombas con Espacio para abrirte paso entre los ladrillos y atrapar a tres rivales controlados por la CPU. Recoge bombas extra, fuego y velocidad, pero cuidado con tus propias explosiones. Gana la ronda eliminando a los tres bots antes de que acabe el reloj: cada ronda son más rápidos y agresivos. Tienes tres vidas.',
       'VERSUS', 'magenta', 'cover-bomberman-vs-cpu', 1, 1, '{keyboard}', '{BOMBAS,"VS CPU"}', 4, 7, false);

Definición del motor:

    export const bombermanVsCpuDef: GameEngineDef = {
      width: 600, height: 520,
      initialLives: 3,
      showLevel: true,
      stats: [
        { key: "time", label: "TIEMPO", color: "yellow", format: "seconds" },
        { key: "rivals", label: "RIVALES", color: "magenta", format: "int" },
      ],
      create: createBombermanVsCpu,
    };

Estado interno (dentro de `createBombermanVsCpu`): `cells: CellType[ROWS][COLS]`, `items: Map<cellKey, "bomb" | "fire" | "speed">` (ocultos bajo ladrillo o visibles), `burning: { x, y, ms }[]` (ladrillos ardiendo), `bombs: { x, y, fuseMs, fire, owner, passers: Set<entityId> }[]`, `flames: { x, y, ms, owner }[]`, `entities: { id, kind: "player" | "bot", color, alive, from: Cell, to: Cell, t, stepMs, maxBombs, fire, dir, path: Cell[], thinkMs, deathMs }[]` (índice 0 = jugador), `held: string[]` (direcciones mantenidas, la última manda), `bombQueued`, `round`, `roundMs`, `phase: "play" | "dying" | "won"`, `phaseMs`, `score`, `lives`, `lastSecondEmitted`, `lastRivals`, `paused`, `finished`, `lastTime`, `rafId`, `destroyed`.

Convenciones fijas (heredadas de SPEC 05):

- Eventos solo al cambiar el valor, nunca por frame: `onScore`, `onLives`, `onLevel`, `onStat("time", s)`, `onStat("rivals", n)`. Al iniciar/reiniciar se emiten `onScore(0)`, `onLives(3)`, `onLevel(1)`, `onStat("time", 120)`, `onStat("rivals", 3)`.
- `onStat("time", s)` se emite solo cuando cambia `Math.ceil(roundMs / 1000)` (una vez por segundo) y al empezar cada ronda (120). `onStat("rivals", n)` solo cuando cambia el número de bots vivos y al empezar cada ronda (3). Valor 0 oculta el stat (contrato de `onStat`); esperado al acabar el reloj o al morir el último bot.
- Game over: `onLives(0)` y luego `onGameOver(score)`; el motor deja de actualizar y de reaccionar a teclas. El último frame queda en el canvas.
- Se ignoran `keydown/keyup` con target `input/textarea/select`; `preventDefault` en flechas y `Espacio` solo con el juego activo y sin pausa. `Espacio`/`X` ignoran `e.repeat` (una bomba por pulsación); el movimiento es continuo mientras se mantiene la tecla.
- Pausa/blur/destroy vacían `held` y `bombQueued`; al reanudar se reinicia `lastTime`; `dt` capado a **50 ms**.
- `destroy()` idempotente y seguro en StrictMode; cancela rAF y listeners (`keydown`, `keyup`, `blur`). No hay recursos asíncronos: el loop arranca en `create`.
- Sin overlays de pausa ni game over dentro del canvas.
- Aleatoriedad con `Math.random` dentro de la instancia (inyectado como `rand` a `map.ts`/`ai.ts`).

**Reglas del juego:**

- **Arena:** 15×13 celdas de 40 px. Borde exterior = `pillar`. Pilares interiores en toda celda con `x` e `y` pares (`x ∈ {2,4,…,12}`, `y ∈ {2,4,…,10}`). Esquinas de aparición: jugador (1,1); bots (13,1) magenta, (1,11) amarillo, (13,11) verde. **Zona segura:** cada esquina más sus 2 vecinas libres ((1,1),(2,1),(1,2) y simétricas) nunca llevan ladrillo.
- **Generación por ronda:** cada celda libre fuera de zonas seguras lleva ladrillo con probabilidad **0.7**. Se eligen al azar `floor(ladrillos × 0.25)` ladrillos con objeto oculto: `round(n × 0.4)` de `bomb`, `round(n × 0.4)` de `fire`, el resto `speed`.
- **Movimiento por celdas con interpolación:** cada entidad avanza de `from` a `to` (vecina) con `t` de 0 a 1 en `stepMs`. Su **celda ocupada** es `to` si `t ≥ 0.5`, si no `from`. El jugador, al llegar a una celda (`t = 1`), toma la última dirección de `held` y empieza otro paso si la celda destino es transitable; si no, se queda quieto mirando hacia ella. Puede invertir la dirección a mitad de paso (`from ↔ to`, `t = 1 − t`). Las entidades no se bloquean entre sí ni hacen daño por contacto.
- **Transitable:** `floor` sin ladrillo, sin ladrillo ardiendo y sin bomba. Una bomba es transitable solo para las entidades que estaban en su celda al colocarla (`passers`) hasta que la abandonan.
- **Stats base (se reinician al empezar cada ronda y tras cada muerte):** `maxBombs = 1`, `fire = 2`, `stepMs = 200` para el jugador. Power-ups: `bomb` +1 bomba simultánea (máx. 8), `fire` +1 alcance (máx. 8), `speed` −20 ms por paso (mín. 120). Coger un objeto: entrar en su celda (celda ocupada); +**50** puntos si lo coge el jugador. Los bots también recogen objetos (sin puntos).
- **Bombas:** `Espacio`/`X` coloca una bomba en la celda ocupada si no hay ya una y las bombas activas del dueño son `< maxBombs`. Mecha **2500 ms**. Al estallar genera llamas en su celda y en cruz hasta `fire` celdas por dirección: se detiene antes de un `pillar`; en un ladrillo lo incluye, lo pone a arder **500 ms** (intransitable) y se detiene; en un objeto visible lo destruye y se detiene; en otra bomba la hace estallar en ese mismo frame (cadena) y se detiene. Cada llama dura **500 ms**.
- **Muerte:** una entidad muere si su celda ocupada tiene llama activa. Las llamas propias matan.
- **Puntos (solo por llamas de bombas del jugador; en una cadena cuenta el dueño de cada bomba):** ladrillo destruido **10**, bot eliminado **200**. Ronda ganada: **500 × ronda + 10 × segundos restantes** (`Math.ceil(roundMs / 1000)`).
- **Reloj de ronda:** `roundMs` empieza en **120 000** y baja con `dt` solo en `phase = "play"`. Llegar a 0 cuenta como muerte del jugador.
- **Ronda ganada:** los 3 bots muertos y el jugador vivo en el mismo frame de cierre (si el jugador muere en el mismo frame que el último bot, cuenta como muerte). Se suma el bonus, `phase = "won"` durante **1500 ms** (el mundo sigue animando llamas, sin entrada), luego `round += 1`, `onLevel(round)` y mapa nuevo.
- **Muerte del jugador (llama o reloj):** `lives -= 1` y `onLives(lives)`. Si `lives = 0`, game over inmediato. Si no, `phase = "dying"` durante **1200 ms** (el jugador parpadea y el resto se congela), luego **misma ronda** con mapa nuevo, 3 bots y reloj a 120 s.
- **Bots por ronda `r`** (`botParams(r)`): `thinkMs = max(150, 420 − 30 × (r − 1))`, `stepMs` base `max(170, 240 − 10 × (r − 1))` (con `speed` −20, mín. 120), `aggression = min(0.9, 0.35 + 0.08 × (r − 1))`, `wander = max(0.05, 0.3 − 0.04 × (r − 1))`, `focus = min(0.9, 0.4 + 0.1 × (r − 1))`. Bombas y fuego base iguales al jugador (1 y 2).
- **IA (`decideBot`)**: el bot replanifica al llegar a una celda si no tiene `path` pendiente, o cuando han pasado `thinkMs` desde la última decisión (al llegar a la siguiente celda); entre decisiones sigue su `path` paso a paso y se detiene si la siguiente celda deja de ser transitable o tiene llama activa. `dangerMap` = celdas en la cruz de alguna bomba (alcance de esa bomba, mismas reglas de bloqueo) + llamas activas. Orden de prioridad:
  1. **Huir:** si su celda está en `dangerMap`, `path` = BFS a la celda transitable más cercana fuera de `dangerMap` (puede cruzar celdas en peligro, nunca llamas activas). Si no hay, se queda.
  2. **Atacar:** objetivo = jugador con probabilidad `focus`, si no la entidad viva más cercana (jugador u otro bot). Si el objetivo está en la cruz que produciría una bomba suya ahora, tiene bomba disponible, `rand < aggression` y `findEscape` encuentra salida en ≤ `floor(2500 / stepMs) − 1` pasos → coloca bomba y `path` = salida.
  3. **Deambular:** con probabilidad `wander`, un paso a una vecina transitable fuera de `dangerMap` al azar.
  4. **Objeto:** si hay un objeto visible a ≤ **8** pasos por celdas fuera de `dangerMap` → `path` hacia él.
  5. **Romper:** si es vecino de un ladrillo, tiene bomba disponible, `rand < 0.8` y `findEscape` encuentra salida → coloca bomba y `path` = salida.
  6. **Perseguir:** `path` = primeros **3** pasos del BFS hacia una vecina del objetivo por celdas fuera de `dangerMap`; si es inalcanzable, BFS a la celda más cercana vecina de un ladrillo.
  - Los pasos 3–6 nunca entran en celdas de `dangerMap`.
- **Dibujo:** suelo `#0a0a18` con damero `#10102a`; pilares `#2a2a4a` con borde `#4a4a7a`; ladrillos `#7a3a14` con juntas `#3a1a08`, ardiendo con tinte `#ff6a00`. Bomba: círculo `#111` de radio 14 con borde `#ff2bd6` que late (radio ±2 px a 4 Hz) y chispa `#ffe600` en la mecha. Llamas: rectángulo de 32 px de grosor con gradiente `#ffffff` → `#ffe600` → `#ff6a00`. Objetos: cuadrado redondeado de 28 px con borde `#00f5ff` y letra `B`/`F`/`S` blanca 16 px monoespaciada. Personajes: círculo de radio 15 (jugador `#ffffff` con visor `#00f5ff`; bots relleno `#ff2bd6`, `#ffe600`, `#00ff88`) con dos ojos hacia `dir`. Muerte: el personaje parpadea (visible 100 ms / oculto 100 ms).

---

## Implementation plan

1. Leer `node_modules/next/dist/docs/01-app/` según `AGENTS.md` y `lib/games/snake/engine.ts` (patrón vigente). Crear `.cover-bomberman-vs-cpu` en `app/globals.css`. Aplicar migración `add_game_bomberman_vs_cpu` con `published = false` (`mcp__supabase__apply_migration`) y anotarla en `references/production/prod-setup.md`. Verificar: `execute_sql` `select * from games where id = 'bomberman-vs-cpu'` muestra la fila con `sort_order` 7; `npm run build`.
2. Crear `lib/games/bomberman-vs-cpu/map.ts`. Verificar: `npm run lint`; un mapa generado tiene 30 pilares interiores, las 12 celdas de zona segura libres y `floor(ladrillos × 0.25)` objetos.
3. Crear `lib/games/bomberman-vs-cpu/ai.ts`. Verificar: `npm run lint`; `botParams(1)` = `{ thinkMs: 420, stepMs: 240, aggression: 0.35, wander: 0.3, focus: 0.4 }`; `botParams(10).thinkMs = 150`; `blastCells` con fuego 2 junto a un pilar no lo atraviesa.
4. Crear `lib/games/bomberman-vs-cpu/draw.ts`. Verificar: `npm run lint`.
5. Crear `lib/games/bomberman-vs-cpu/engine.ts` y exportar `bombermanVsCpuDef`. Verificar: `npm run lint` y `npm run build`.
6. Registrar `"bomberman-vs-cpu"` en `lib/games/registry.ts`. Verificar: `/games/bomberman-vs-cpu/jugar` carga el canvas (con `published = false` la ficha da 404; probar `/jugar`).
7. Verificación en navegador (Playwright o manual): moverse y girar a mitad de paso, poner bombas hasta el límite, cadena de bombas, recoger los 3 power-ups (+50), romper ladrillos (+10), matar un bot (+200, RIVALES baja), morir por llama propia, agotar el reloj, ganar una ronda (bonus, nivel 2, bots más rápidos), comprobar que los bots huyen de sus bombas y atacan, game over con 0 vidas, pausa (botón y `P`), FIN, guardar puntaje, "JUGAR DE NUEVO", consola limpia.
8. `update games set published = true where id = 'bomberman-vs-cpu'` (anotar también en `prod-setup.md`). Verificar: tarjeta en `/games` y home, ficha, puntaje en top 10 y pestaña en `/salon`. Borrar filas de prueba de `scores`; `get_advisors` sin advertencias nuevas.
9. Actualizar `CLAUDE.md` y `references/implemented-games.md`; `npm run lint` y `npm run build`.

---

## Acceptance criteria

- [ ] `npm run lint` y `npm run build` terminan sin errores.
- [ ] `games` contiene `bomberman-vs-cpu` con `published = true` y los metadatos del spec (`sort_order` 7); `get_advisors` sin nuevas advertencias.
- [ ] La tarjeta (con `.cover-bomberman-vs-cpu`), la ficha `/games/bomberman-vs-cpu` y el home muestran el juego desde la BD (1 jugador, teclado, tags `BOMBAS`/`VS CPU`, dificultad 4, color magenta, categoría VERSUS).
- [ ] `/games/bomberman-vs-cpu/jugar` muestra el canvas 600×520 sin desborde a 375 px y 1280 px.
- [ ] `←↑→↓` y `WASD` mueven al jugador celda a celda (200 ms por celda al inicio); se puede invertir a mitad de paso; pilares, ladrillos y bombas ajenas bloquean; las flechas y `Espacio` no hacen scroll.
- [ ] `Espacio`/`X` colocan una bomba por pulsación (mantener no repite); con `maxBombs = 1` no se puede poner una segunda hasta que estalla la primera; se puede salir de la bomba recién puesta pero no volver a entrar.
- [ ] La bomba estalla a los 2500 ms en cruz de alcance 2; las llamas duran 500 ms, no atraviesan pilares, se detienen en el primer ladrillo (que arde 500 ms) y hacen estallar otras bombas al instante.
- [ ] Power-ups: `B` +1 bomba (máx. 8), `F` +1 alcance (máx. 8), `S` −20 ms por paso (mín. 120); cada uno suma 50; se pierden al cambiar de ronda o morir.
- [ ] Ladrillo destruido por bomba del jugador suma 10; bot eliminado por bomba del jugador suma 200 y RIVALES baja en 1; lo que destruyen los bots no da puntos.
- [ ] Al eliminar los 3 bots se suma 500 × ronda + 10 × segundos restantes, el nivel sube y aparece un mapa nuevo con 3 bots y TIEMPO 120 tras 1500 ms.
- [ ] Morir por llama (incluida la propia) o agotar TIEMPO resta una vida y repite la misma ronda con mapa nuevo tras 1200 ms.
- [ ] Los bots huyen de las bombas, rompen ladrillos, recogen objetos y atacan; en la ronda 1 dan pasos de 240 ms y en rondas superiores son más rápidos según `botParams`.
- [ ] Perder la 3.ª vida emite `onLives(0)` y luego `onGameOver` y abre el modal con el puntaje correcto.
- [ ] El HUD de React refleja puntaje, vidas (3 → 0), nivel (= ronda), TIEMPO (1 cambio por segundo) y RIVALES; sin eventos por frame.
- [ ] Pausa (botón y `P`) congela personajes, mechas, llamas y reloj; reanudar sin salto de tiempo ni movimiento residual.
- [ ] FIN y game over natural abren el modal con el puntaje correcto; teclear en el input (flechas, `W`, `A`, `S`, `D`, `X`, espacio) no mueve ni pone bombas.
- [ ] Guardar inserta en `scores` con `game_id = 'bomberman-vs-cpu'`, nombre y puntaje; sin doble guardado.
- [ ] El puntaje aparece en `/games/bomberman-vs-cpu` (top 10) y en una pestaña de `/salon`, sin reiniciar el servidor.
- [ ] "JUGAR DE NUEVO" empieza limpio (puntaje 0, 3 vidas, ronda 1, TIEMPO 120, RIVALES 3, stats base, mapa nuevo, sin bombas ni llamas).
- [ ] Desmontar en juego cancela rAF y listeners; sin dos loops en StrictMode.
- [ ] Asteroids, Tetris, Arkanoid, Snake y Frogger sin regresión.
- [ ] Sin errores ni warnings de hydration en `/games/bomberman-vs-cpu/jugar`.
- [ ] `CLAUDE.md` y `references/implemented-games.md` listan el nuevo juego; `prod-setup.md` registra la migración.

---

## Decisions

- **Sí:** motor nuevo desde cero con reglas propias de esta variante; **No:** portar código externo (no existe en `references/`).
- **Sí:** todo dibujado con primitivas Canvas 2D; **No:** sprites ni imágenes (sin carga asíncrona, el loop arranca en `create`).
- **Sí:** 3 bots y "último en pie" por ronda; es el modo batalla clásico y la diferencia central con la variante 02 (duelo 1 vs 1 contrarreloj).
- **Sí:** movimiento por celdas interpolado; **No:** movimiento libre por píxeles con corrección de esquinas (más frágil con teclado y complica la IA).
- **Sí:** power-ups clásicos (bomba, fuego, velocidad) que se reinician cada ronda; **No:** patada, guante, remota ni calaveras.
- **Sí:** reloj de 120 s por ronda que, al agotarse, cuesta una vida; **No:** muerte súbita con cierre de arena (otro spec si se pide).
- **Sí:** IA por BFS con prioridades fijas y parámetros por ronda; la dificultad progresiva sale de `botParams`, no de más bots.
- **Sí:** los bots pueden matarse entre ellos (sin puntos para el jugador); da respiro y hace la arena caótica como el original.
- **Sí:** `cat` VERSUS y color magenta (duelo contra la CPU); **Sí:** `.cover-bomberman-vs-cpu` nueva.
- **Sí:** `sort_order` 7 para no chocar con `missile-command` (6) si se implementa.
- **Sí:** valores de balance (mecha, llamas, probabilidades, puntos, `botParams`) fijados en este spec, ajustables solo editándolo.
- **No:** sonido, táctil, HiDPI, skins (specs/subagentes aparte).
- **Sí:** publicar al final (`published = false` hasta verificar).
- **Sí:** leaderboard reutiliza `scores`/`submitScore`; **No:** tablas o columnas nuevas.
- **No:** tests automatizados; verificación manual/Playwright.

---

## Risks

| Risk | Mitigation |
| --- | --- |
| Bots suicidas (se atrapan con su propia bomba). | Toda bomba de bot exige `findEscape` con límite `floor(2500 / stepMs) − 1` pasos; verificar en el paso 7 con varias rondas. |
| Bots imbatibles en rondas altas. | Topes en `botParams` (`thinkMs ≥ 150`, `stepMs ≥ 170` base, `aggression ≤ 0.9`); ajustar solo editando el spec. |
| BFS por bot cada frame dispara el coste de CPU. | Replanificar solo al llegar a celda o cada `thinkMs`; rejilla de 195 celdas, `dangerMap` calculado una vez por frame compartido por los 3 bots. |
| Cadenas de bombas procesadas dos veces o en orden inestable. | Cola de detonación por frame; cada bomba se retira al estallar y no puede estallar de nuevo. |
| Jugador atrapado en su propia bomba al aparecer o al girar a mitad de paso. | `passers` en cada bomba; la celda ocupada usa el umbral `t ≥ 0.5`. |
| Emitir `onStat("time")` por frame satura React. | Emitir solo cuando cambia `Math.ceil(roundMs / 1000)`. |
| `dt` grande tras pausar o cambiar de pestaña hace estallar bombas de golpe. | `lastTime` se reinicia al reanudar y tras blur; `dt` capado a 50 ms; `roundMs` solo baja en `play`. |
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
- Multijugador humano (local u online).
- Patada, guante, bomba remota, bomba perforante, calaveras y muerte súbita.
- Selector de número de bots o dificultad.
- HUD nativo de texto dentro del canvas y overlays de pausa/game over.
- Cambios de esquema Supabase o del contrato de motores.
- Tests automatizados.

Cada uno, si llega, va en su propio spec.

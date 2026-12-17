# SPEC GJ-galaga-01 — Juego real: GALAGA (variante: clásico de formaciones) (motor TS nuevo + canvas en React)

> **Status:** Propuesto
> **Depends on:** SPEC 05, SPEC 06, SPEC 07
> **Date:** 2026-12-17
> **Variant:** 01 de 2 — Galaga clásico fiel: 40 enemigos entran en coreografía, se forman y bajan en picada; rayo tractor del jefe, rescate y nave doble; fases que se limpian.
> **Objective:** Crear un motor TypeScript de Galaga dibujado con primitivas, registrado en `ENGINES`, publicado en el catálogo y con leaderboard en `/games/galaga` y `/salon`.

---

## Por qué existe este spec

Variante 01 de 2 de la game jam de Galaga. Recrea el arcade de 1981: cada **fase** trae **40 enemigos** (4 jefes, 16 mariposas, 20 abejas) que entran en **5 grupos** siguiendo trayectorias curvas, ocupan su hueco en una **formación** que oscila y desde ahí se lanzan **en picada** contra la nave, disparando. El jefe puede bajar con **escolta** o desplegar un **rayo tractor** que captura la nave; rescatarla da la **nave doble**. La fase termina al destruir los 40. Se distingue de la variante 02 (contrarreloj de escuadrillas que cruzan la pantalla sin formación persistente, autodisparo, combo y bonus por escuadrilla completa): aquí el reto es **limpiar la formación** gestionando las picadas y el riesgo/recompensa del rayo tractor. Frente a Space Invaders (no implementado, sugerido en el TODO), lo que lo diferencia es que los enemigos **no bajan en bloque**: atacan individualmente en picada y vuelven a su hueco.

**No hay código original que portar** ni assets: `references/started-games/` solo trae Asteroids, Tetris y Arkanoid, y `references/snake-assets/` es de Snake. El motor se escribe desde cero con el patrón `createX(canvas, events) → GameController` de SPEC 05/07 (referencia vigente: `lib/games/snake/engine.ts`) y se dibuja todo con formas y rellenos. No existe clase cover para este juego en `app/globals.css`; se crea `.cover-galaga`.

Decisiones fijadas por el agente (no se reabren): `id` `galaga`, título `GALAGA`, `cat` `SHOOTER`, color `yellow`, `sort_order` **7** (siguiente libre: frogger = 5 y el 6 queda reservado a la game jam de `missile-command`, propuesta sin implementar), dificultad 4, tags `CLÁSICO` y `NAVES`, 1 jugador, teclado. Canvas **448×576** (7:9, el doble del monitor vertical de 224×288). **3 vidas**, **nivel = fase** (`showLevel: true`), stat extra `ACIERTO` (% de disparos que impactan). Sin fases de desafío (challenging stages). Sin sonido, sin imágenes.

Reglas definidas por este spec: ver "Reglas del juego" en Data model. No se inventan reglas en implementación.

---

## Scope

**In:**

- Motor `lib/games/galaga/engine.ts`: sin globals de módulo; exporta `galagaDef: GameEngineDef` con `createGalaga(canvas, events) → GameController`.
- Módulo `lib/games/galaga/paths.ts`: funciones puras sin estado: las 4 plantillas de entrada (`PATH_A`, `PATH_B`, `PATH_C`, `PATH_D` como listas de waypoints), `sampleCatmullRom(points, segmentsPerSpan) → {x,y}[]` y `advanceAlong(polyline, dist) → {x, y, angle, done}` (avance por longitud de arco). Constantes de formación (`SLOT_W`, `SLOT_H`, `FORM_X`, `FORM_Y`) y `slotPos(row, col, swayPx)`.
- Módulo `lib/games/galaga/stages.ts`: función pura `stageConfig(s) → { groupMs, pathSpeed, diveMs, maxDivers, diveSpeed, bulletSpeed, shotsPerDiver }` y la tabla `GROUPS` (composición de los 5 grupos de entrada con fila/columna de destino).
- Módulo `lib/games/galaga/draw.ts`: `drawStars`, `drawPlayer`, `drawBee`, `drawButterfly`, `drawBoss` (verde o dañado), `drawCaptive`, `drawBeam`, `drawBullet`, `drawExplosion` con primitivas Canvas 2D. Todos los colores salen de una constante `PALETTE` del motor (facilita el spec de skins posterior).
- Entrada `galaga` en `lib/games/registry.ts`.
- Clase `.cover-galaga` en `app/globals.css`: fondo `radial-gradient(circle at 50% 30%, #1a1030, #05050f)`; `::before` con estrellas (`radial-gradient` de puntos blancos/amarillos repetidos) y `::after` con una nave triangular blanca/roja abajo y tres puntos amarillo/magenta/cyan arriba (formación), solo CSS.
- Migración `add_game_galaga`: `insert` en `games` (`published = false`), luego `update` a `true` al verificar. Registrar la migración en la tabla de `references/production/prod-setup.md` (regla de `CLAUDE.md`).
- Canvas lógico **448×576**.
- HUD de React: puntaje, **3 vidas**, **nivel** (= fase) y stat extra `acc` ("ACIERTO", `int`, color `yellow`).
- Sin HUD nativo de texto en el canvas. Sin overlays de transición de fase, pausa ni game over.
- Controles: `←`/`→` y `A`/`D` mueven la nave; `Espacio` o `Z` disparan (un disparo por pulsación). `P` (pausa) la maneja React.
- Leaderboard: sin cambios de código; usa `submitScore` y `scores.game_id = 'galaga'`.
- Actualizar `CLAUDE.md` (lista de motores y specs) y `references/implemented-games.md` (fila `galaga`).

**Out of scope (para specs futuras):**

- Controles táctiles / gamepad virtual (`touch` en el def; lo añade `mobile-porter`), HiDPI.
- Skins (`skins.ts`; lo añade `skin-designer`).
- Sonido y música.
- Fases de desafío (challenging stages), nave capturada que se vuelve hostil y dispara, enemigos transformables (escorpiones) y morfeo de abejas.
- Pantalla de resultados de fase y ratio de impactos al final dibujado en canvas.
- Selector de dificultad o modos.
- Cambios de esquema Supabase y del contrato `GameEvents`.
- Tests automatizados (no hay runner).

---

## Data model

Fila de catálogo:

    insert into public.games
      (id, title, short, long, cat, color, cover, players_min, players_max, controls, tags, difficulty, sort_order, published)
    values
      ('galaga', 'GALAGA', 'Derriba la formación antes de que se lance en picada.',
       'Mueve tu nave con las flechas o A/D y dispara con Espacio. Cuarenta insectos alienígenas entran en coreografía, forman en lo alto y se lanzan en picada disparando. El jefe necesita dos impactos y puede capturar tu nave con su rayo tractor: derríbalo mientras baja y la recuperarás como nave doble. Limpia la formación para pasar de fase; tienes 3 vidas.',
       'SHOOTER', 'yellow', 'cover-galaga', 1, 1, '{keyboard}', '{CLÁSICO,NAVES}', 4, 7, false);

Definición del motor:

    export const galagaDef: GameEngineDef = {
      width: 448, height: 576,
      initialLives: 3,
      showLevel: true,
      stats: [{ key: "acc", label: "ACIERTO", color: "yellow", format: "int" }],
      create: createGalaga,
    };

Estado interno (dentro de `createGalaga`): `player { x, alive, dual, respawnMs }`, `keysDown: Set<string>` (movimiento), `shots: { x, y }[]`, `enemies: { kind: "bee" | "butterfly" | "boss", row, col, hp, mode: "enter" | "form" | "dive" | "return" | "tractor", path, dist, x, y, angle, t, shotsLeft, nextShotMs, escortOf, hasCaptive }[]`, `enemyShots: { x, y, vx, vy }[]`, `explosions: { x, y, age }[]`, `captive { bossRef, mode: "held" | "falling", x, y } | null`, `capture { bossRef, t } | null` (animación de captura en curso), `stage`, `groupIdx`, `groupTimer`, `allEntered`, `diveTimer`, `swayT`, `phase: "play" | "clear"`, `phaseMs`, `score`, `lives`, `nextLifeAt`, `shotsFired`, `shotsHit`, `lastAcc`, `stars: { x, y, v, c }[]`, `paused`, `finished`, `lastTime`, `rafId`, `destroyed`.

Convenciones fijas (heredadas de SPEC 05):

- Eventos solo al cambiar el valor, nunca por frame: `onScore`, `onLives`, `onLevel` (fase), `onStat("acc", n)`. Al iniciar/reiniciar se emiten `onScore(0)`, `onLives(3)`, `onLevel(1)`, `onStat("acc", null)` (sin disparos no hay porcentaje).
- `onStat("acc", 0)` oculta el stat (contrato de `onStat`); es aceptable si todos los disparos fallan.
- Game over: `onLives(0)` y luego `onGameOver(score)`; el motor deja de actualizar y de reaccionar a teclas. El último frame queda en el canvas.
- Se ignoran `keydown/keyup` con target `input/textarea/select`; `preventDefault` en flechas y `Espacio` solo con el juego activo y sin pausa. Disparo ignora `e.repeat` (un disparo por pulsación); movimiento con `keysDown` (continuo mientras se mantiene).
- Pausa/blur/destroy vacían `keysDown`; al reanudar se reinicia `lastTime`; `dt` capado a **50 ms**.
- `destroy()` idempotente y seguro en StrictMode; cancela rAF y listeners (`keydown`, `keyup`, `blur`). No hay recursos asíncronos: el loop arranca en `create`.
- Sin overlays de pausa, transición de fase ni game over dentro del canvas.

**Reglas del juego:**

- **Escenario:** fondo `#05050f` con **64 estrellas** (1×1 o 2×2 px) que bajan a velocidad aleatoria en `[30, 90]` px/s, colores al azar entre blanco, `#ffe600`, `#00f5ff` y `#ff2bd6`, parpadeo (visibles 70 % del tiempo, ciclo de 800 ms con desfase aleatorio). Al salir por abajo reaparecen arriba con `x` aleatoria.
- **Nave:** centro en `y = 536`, hitbox 22×20. `x` inicial 224, velocidad **240 px/s**, limitada a `[20, 428]` (con nave doble `[20, 400]`; la segunda nave va a `x + 28`). Dibujo: flecha blanca con cabina roja y alas cyan.
- **Disparo del jugador:** bala 3×12 a **600 px/s** hacia arriba desde la punta. Máximo **2** balas en pantalla (con nave doble cada pulsación dispara **2**, una por nave, y el máximo es **4**); si no cabe, la pulsación se ignora y no cuenta. `shotsFired` cuenta cada bala disparada; `shotsHit` cada bala que impacta enemigo (incluido el primer impacto al jefe). `acc = Math.round(100 × shotsHit / shotsFired)`, se emite solo si cambia.
- **Formación:** 10 columnas × 5 filas. Fila 0: 4 jefes (cols 3–6); filas 1–2: 8 mariposas cada una (cols 1–8); filas 3–4: 10 abejas cada una (cols 0–9). Hueco `(row, col)` en `x = 224 + (col − 4.5) × 32 + sway`, `y = 80 + row × 28`, con `sway = 16 × sin(2π · swayT / 4000)` (siempre activo). Hitbox abeja y mariposa 24×20, jefe 28×24.
- **Entrada (5 grupos de 8):** el grupo `g` sale a los `g × groupMs` ms de empezar la fase; dentro del grupo cada enemigo sale **120 ms** después del anterior. Recorren su plantilla a `pathSpeed` y al terminarla vuelan en línea recta a su hueco (posición actual con sway) a la misma velocidad; al llegar pasan a `mode = "form"`. Durante la entrada no disparan. Plantillas (waypoints, Catmull-Rom con 20 segmentos por tramo):
  - `PATH_A`: (184,−20) (184,120) (110,240) (150,330) (230,300) (230,220).
  - `PATH_B`: espejo de A (`x' = 448 − x`).
  - `PATH_C`: (−20,470) (100,420) (190,340) (170,250) (90,250) (100,330).
  - `PATH_D`: espejo de C.
  - Grupos (`GROUPS`): g0 `PATH_A`: jefes fila 0 cols 3–6 alternados con mariposas fila 1 cols 3–6. g1 `PATH_C`: mariposas fila 1 cols 1, 2, 7, 8 y fila 2 cols 3–6. g2 `PATH_D`: abejas fila 3 cols 1–8. g3 `PATH_B`: mariposas fila 2 cols 1, 2, 7, 8 y abejas filas 3 y 4 cols 0 y 9. g4 `PATH_A`: abejas fila 4 cols 1–8.
  - `allEntered = true` cuando el último enemigo del g4 llega a su hueco (o muere); entonces arranca `diveTimer`.
- **Fase `s`** (`stageConfig`):
  - `groupMs = max(1000, 1800 − 100 × (s − 1))`; `pathSpeed = min(200 + 10 × (s − 1), 300)` px/s.
  - `diveMs = max(900, 2600 − 150 × (s − 1))`; `maxDivers = min(2 + s, 8)` (cuentan escoltas y enemigos en `dive`/`tractor`, no en `return`).
  - `diveSpeed = min(160 + 12 × (s − 1), 280)` px/s; `bulletSpeed = min(240 + 10 × (s − 1), 320)` px/s; `shotsPerDiver = min(1 + Math.floor(s / 3), 3)`.
- **Picadas:** cada `diveMs` (solo con `allEntered`, jugador vivo y sin captura en curso) se intenta lanzar una: con 25 % un jefe en formación (si hay), si no una abeja o mariposa en formación al azar. Si lanzarla supera `maxDivers`, se omite ese ciclo.
  - Arranque: medio giro de radio 28 px en 600 ms hacia el lado exterior (`col < 5` → izquierda) y luego descenso.
  - Descenso: `vy = diveSpeed`. Abejas y jefes: `vx = clamp((player.x − x) × 1.5, −110, 110)`. Mariposas: `vx = clamp((player.x − x) × 0.5, −60, 60) + 90 × sin(2π · t / 1200)` (zigzag).
  - Disparo del picador: `shotsPerDiver` balas 3×8; la primera al cruzar `y = 220` y las siguientes cada **400 ms** mientras `y < 400`, apuntadas a la `x` del jugador en ese momento (`vx` limitada a ±120 px/s), a `bulletSpeed`. Máximo **8** balas enemigas en pantalla (si no cabe, no dispara).
  - Al pasar `y > 600` reaparece en `y = −24` sobre la `x` de su hueco y vuelve a él en línea recta a **200 px/s** (`mode = "return"`, no dispara); al llegar, `mode = "form"`.
- **Jefe:** 2 impactos (primer impacto: de verde `#39ff14` a morado `#b04cff`, suma `shotsHit` pero no puntos). Al lanzarse en picada:
  - Si no hay nave capturada, el jugador no es doble y no hay otra captura en curso: 50 % **rayo tractor**, 50 % **escolta**. En cualquier otro caso, **escolta**.
  - **Escolta:** se lanzan con él hasta 2 mariposas de la fila 1 en formación con `|col − colJefe| ≤ 1` (las más cercanas); siguen la trayectoria del jefe con desplazamiento fijo de ±28 px en `x`, 20 px por detrás.
  - **Rayo tractor:** el jefe baja en línea recta (sin perseguir) con `x` fija a su `x` al terminar el medio giro, limitada a `[60, 388]`, hasta `y = 320`; se detiene; el rayo crece **600 ms**, se mantiene **2400 ms** y se recoge en **400 ms**; luego el jefe sigue bajando y vuelve como en una picada. Rayo: trapecio de `y = 336` a `576`, ancho 24 px arriba y 120 px abajo, franjas cyan/magenta parpadeantes. No dispara durante el rayo.
  - **Captura:** si con el rayo completamente extendido la nave (sencilla y viva) tiene `|player.x − boss.x| ≤ 52`, la nave queda capturada: `lives − 1` y `onLives(lives)`; animación de 1000 ms subiendo y girando hasta 24 px sobre el jefe; queda como `captive` (dibujada en rojo `#ff3355`) pegada al jefe, que vuelve a su hueco. Si `lives` llega a 0 → `onLives(0)` y `onGameOver(score)` al empezar la captura. Si quedan vidas, nueva nave tras **2000 ms** (regla de reaparición).
  - **Rescate:** si el jefe que lleva la captiva es destruido **en picada**, la captiva baja en 1200 ms hasta acoplarse a la derecha de la nave (`dual = true`); si en ese momento el jugador no está vivo, la captiva se pierde. Si el jefe es destruido **en formación**, la captiva se pierde (sin puntos). Una bala del jugador que toca la captiva la destruye (sin puntos, cuenta como fallo).
  - Mientras haya captiva, ningún jefe hace rayo tractor; el jefe con captiva puede lanzarse en picada con escolta (la captiva lo sigue).
- **Nave doble:** dispara 2 balas por pulsación. Si un impacto alcanza una de las dos, esa mitad explota y la otra sigue como sencilla, **sin** perder vida. La nave doble se conserva entre fases.
- **Muerte del jugador:** bala enemiga o choque con un enemigo en `dive`/`return`/`tractor` contra la nave sencilla (el enemigo chocado también muere y da sus puntos de picada). `lives − 1`, `onLives(lives)`, explosión. Si `lives = 0` → `onLives(0)` y `onGameOver(score)`. Si no, `diveTimer` se congela y la nave reaparece en `x = 224` cuando han pasado **2000 ms** y no queda ningún enemigo en `dive`/`tractor` (los picadores terminan su recorrido y vuelven). Sin invulnerabilidad.
- **Puntuación:**
  - Abeja: **50** en formación o entrando, **100** en picada/regreso.
  - Mariposa: **80** en formación o entrando, **160** en picada/regreso.
  - Jefe (segundo impacto): **150** en formación o entrando; en picada **400** sin escoltas muertas, **800** si murió 1 escolta de esa picada antes que él, **1600** si murieron las 2.
- **Vida extra:** a **20000** y **70000** puntos y luego cada **70000** (140000, 210000…); `lives + 1` y `onLives(lives)`, máximo **5**.
- **Fin de fase:** cuando no quedan enemigos (las balas enemigas restantes siguen cayendo). `phase = "clear"` durante **2500 ms** (la nave se mueve pero no dispara), luego `stage + 1`, `onLevel(stage)` y entrada de los 40 nuevos con la configuración de la nueva fase.
- **Dibujo:** abejas amarillo `#ffe600` con alas azules; mariposas rojo `#ff3355` con alas blancas; jefe verde `#39ff14` (dañado `#b04cff`) con cuernos; todos con aleteo de 2 cuadros cada 300 ms. Balas del jugador blancas con punta cyan; balas enemigas `#ff2bd6`. Explosiones: 8 chispas radiales que se expanden 24 px en 400 ms.

---

## Implementation plan

1. Leer `node_modules/next/dist/docs/01-app/` según `AGENTS.md` y `lib/games/snake/engine.ts` (patrón vigente). Crear `.cover-galaga` en `app/globals.css`. Aplicar migración `add_game_galaga` con `published = false` (`mcp__supabase__apply_migration`) y registrarla en `references/production/prod-setup.md`. Verificar: `execute_sql` `select * from games where id = 'galaga'` muestra la fila con `sort_order = 7`; `npm run build`.
2. Crear `lib/games/galaga/paths.ts` (plantillas, Catmull-Rom, `advanceAlong`, `slotPos`). Verificar: `npm run lint`; `slotPos(0, 3, 0)` da `(176, 80)`; `PATH_B` es el espejo exacto de `PATH_A`.
3. Crear `lib/games/galaga/stages.ts` (`stageConfig`, `GROUPS`). Verificar: `npm run lint`; los 5 grupos suman 4 jefes, 16 mariposas y 20 abejas sin huecos repetidos; `stageConfig(1)` da `groupMs` 1800, `diveMs` 2600, `maxDivers` 3, `diveSpeed` 160; `stageConfig(12)` da `groupMs` 1000, `diveMs` 950, `maxDivers` 8, `diveSpeed` 280.
4. Crear `lib/games/galaga/draw.ts`. Verificar: `npm run lint`.
5. Crear `lib/games/galaga/engine.ts` y exportar `galagaDef`. Verificar: `npm run lint` y `npm run build`.
6. Registrar `galaga` en `lib/games/registry.ts`. Verificar: `/games/galaga/jugar` carga el canvas (con `published = false` la ficha da 404; probar `/jugar`).
7. Verificación en navegador (Playwright o manual): entrada de los 5 grupos, sway de la formación, picadas de abejas/mariposas, jefe con escolta (puntos 400/800/1600), rayo tractor y captura (vida baja), rescate y nave doble (2 balas), perder la mitad de la nave doble sin perder vida, limpiar la fase 1 (nivel 2), morir por bala y por choque, reaparición, pausa (botón y `P`), FIN, guardar puntaje, "JUGAR DE NUEVO", consola limpia.
8. `update games set published = true where id = 'galaga'`. Verificar: tarjeta en `/games` y home, ficha, puntaje en top 10 y pestaña en `/salon`. Borrar filas de prueba de `scores`; `get_advisors` sin advertencias nuevas.
9. Actualizar `CLAUDE.md` y `references/implemented-games.md`; `npm run lint` y `npm run build`.

---

## Acceptance criteria

- [ ] `npm run lint` y `npm run build` terminan sin errores.
- [ ] `games` contiene `galaga` con `published = true` y los metadatos del spec (`sort_order` 7); `get_advisors` sin nuevas advertencias; la migración figura en `references/production/prod-setup.md`.
- [ ] La tarjeta (con `.cover-galaga`), la ficha `/games/galaga` y el home muestran el juego desde la BD (1 jugador, teclado, tags `CLÁSICO`/`NAVES`, dificultad 4, color amarillo, categoría SHOOTER).
- [ ] `/games/galaga/jugar` muestra el canvas 7:9 sin desborde a 375 px y 1280 px.
- [ ] `←`/`→` y `A`/`D` mueven la nave a 240 px/s dentro de `[20, 428]`; flechas y `Espacio` no hacen scroll.
- [ ] `Espacio`/`Z` disparan una bala por pulsación (mantener no repite); nunca hay más de 2 balas propias (4 con nave doble).
- [ ] Cada fase empieza con 40 enemigos (4 jefes, 16 mariposas, 20 abejas) que entran en 5 grupos por las plantillas A, C, D, B, A y ocupan su hueco; la formación oscila ±16 px cada 4 s.
- [ ] En la fase 1 las picadas empiezan tras la entrada, cada 2600 ms, con máximo 3 enemigos en picada; los picadores disparan 1 bala y, si salen por abajo, vuelven a su hueco desde arriba.
- [ ] Abeja 50/100, mariposa 80/160, jefe 150 en formación y 400/800/1600 en picada según escoltas muertas; el jefe necesita 2 impactos y cambia de verde a morado con el primero.
- [ ] El rayo tractor captura la nave a ±52 px del jefe: baja una vida del HUD y la nave aparece roja sobre el jefe; derribar ese jefe en picada devuelve la nave como doble sin cambiar vidas; derribarlo en formación la pierde.
- [ ] Con nave doble, un impacto destruye solo una mitad y las vidas no cambian.
- [ ] Morir por bala o choque baja una vida; la nave reaparece en `x = 224` tras 2000 ms y sin picadores activos.
- [ ] Destruir los 40 enemigos sube el nivel del HUD tras 2500 ms y la fase 2 entra con grupos cada 1700 ms.
- [ ] Vida extra a 20000 y 70000 puntos (máximo 5).
- [ ] ACIERTO muestra `round(100 × impactos / disparos)` y no aparece antes del primer disparo.
- [ ] Perder la última vida (bala, choque o captura) emite `onLives(0)` y luego `onGameOver` y abre el modal con el puntaje correcto.
- [ ] El HUD de React refleja puntaje, vidas (3 → 0), nivel (fase) y ACIERTO; sin eventos por frame.
- [ ] Pausa (botón y `P`) congela enemigos, balas, rayo, estrellas y temporizadores; reanudar sin salto de tiempo.
- [ ] FIN y game over natural abren el modal con el puntaje correcto; teclear en el input (flechas, `A`, `D`, `Z`, espacio) no mueve ni dispara.
- [ ] Guardar inserta en `scores` con `game_id = 'galaga'`, nombre y puntaje; sin doble guardado.
- [ ] El puntaje aparece en `/games/galaga` (top 10) y en una pestaña de `/salon`, sin reiniciar el servidor.
- [ ] "JUGAR DE NUEVO" empieza limpio (puntaje 0, 3 vidas, fase 1, sin captiva ni nave doble, ACIERTO oculto, nave en `x = 224`).
- [ ] Desmontar en juego cancela rAF y listeners; sin dos loops en StrictMode.
- [ ] Asteroids, Tetris, Arkanoid, Snake y Frogger sin regresión.
- [ ] Sin errores ni warnings de hydration en `/games/galaga/jugar`.
- [ ] `CLAUDE.md` y `references/implemented-games.md` listan el nuevo juego.

---

## Decisions

- **Sí:** motor nuevo desde cero con reglas del arcade clásico; **No:** portar código externo (no existe en `references/`).
- **Sí:** todo dibujado con primitivas Canvas 2D; **No:** sprites ni imágenes (sin carga asíncrona, el loop arranca en `create`).
- **Sí:** rayo tractor, rescate y nave doble: son la seña de identidad de Galaga y lo separan de Space Invaders. **No:** nave capturada hostil que dispara (más IA, spec aparte).
- **Sí:** trayectorias de entrada como waypoints con Catmull-Rom en un módulo puro; **No:** curvas a mano dentro del motor (difícil de ajustar).
- **Sí:** solo los picadores disparan; **No:** disparos desde la formación (no es fiel y castiga sin aviso).
- **Sí:** reaparición solo sin picadores activos y sin invulnerabilidad (fiel al original). **No:** escudo temporal.
- **Sí:** perder la mitad de la nave doble no cuesta vida; la captura sí cuesta vida (fiel).
- **Sí:** `cat` SHOOTER y color amarillo (abejas; distingue de Asteroids, cyan). `sort_order` 7 para no chocar con el 6 reservado a `missile-command`.
- **Sí:** stat `ACIERTO` (el arcade muestra el ratio al final); **No:** HUD de texto nativo en canvas.
- **Sí:** canvas vertical 448×576 (proporción del monitor original).
- **No:** fases de desafío (sin balas enemigas, bonus de 10000): requieren 8 trayectorias más; spec aparte.
- **Sí:** valores de balance (velocidades, intervalos, puntos, vidas extra) fijados aquí, ajustables solo editando el spec.
- **No:** sonido, táctil, HiDPI, skins (specs/subagentes aparte).
- **Sí:** publicar al final (`published = false` hasta verificar).
- **Sí:** leaderboard reutiliza `scores`/`submitScore`; **No:** tablas o columnas nuevas.
- **No:** tests automatizados; verificación manual/Playwright.

---

## Risks

| Risk                                                                                          | Mitigation                                                                                                                        |
| --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| La máquina de estados de captura/rescate (jefe, captiva, nave doble, reaparición) se enreda. | `captive` y `capture` como objetos únicos con referencia al jefe; transiciones listadas en el spec y probadas en el paso 7.         |
| Trayectorias Catmull-Rom con velocidad irregular o saltos al llegar al hueco.                 | Muestreo a polilínea y avance por longitud de arco (`advanceAlong`); el vuelo al hueco apunta a la posición con sway de cada frame. |
| La fase nunca termina por un enemigo atascado en `return` o fuera de pantalla.               | Fin de fase basado en `enemies.length === 0`; todo enemigo fuera de `[-40, 616]` en `y` pasa a `return`.                           |
| Dificultad excesiva por picadas acumuladas en fases altas.                                    | `maxDivers` limitado a 8, `diveMs` mínimo 900 ms, `diveTimer` congelado sin jugador; verificar fase 5+ en el paso 7.               |
| Emitir `onStat("acc")` u `onLives` por frame satura React.                                    | Emitir solo en disparo/impacto si cambia el valor redondeado, en muerte, captura y vida extra.                                     |
| `dt` grande tras pausar o cambiar de pestaña teletransporta enemigos a través de balas.      | `lastTime` se reinicia al reanudar y tras blur; `dt` capado a 50 ms.                                                               |
| Flechas, `A`/`D`, `Z` o espacio interfieren con el input del modal.                           | Ignorar `input/textarea/select`; `preventDefault` solo con juego activo y sin pausa.                                               |
| Tecla de movimiento "pegada" tras perder foco.                                                | `blur` y `pause` vacían `keysDown`.                                                                                                |
| Doble loop / listeners por StrictMode.                                                        | `destroy` idempotente con bandera `destroyed`; criterio de aceptación.                                                             |
| Next 16 difiere del conocimiento previo.                                                      | Paso 1 consulta `node_modules/next/dist/docs/`.                                                                                    |

---

## What is **not** in this spec

- Controles táctiles, gamepad virtual y móvil; HiDPI.
- Skins (classic/neon/retro).
- Sonido y música.
- Fases de desafío, nave capturada hostil, enemigos transformables.
- HUD nativo de texto dentro del canvas, pantalla de resultados y overlays de pausa/transición/game over.
- Selector de dificultad o modos alternativos.
- Cambios de esquema Supabase o del contrato de motores.
- Tests automatizados.

Cada uno, si llega, va en su propio spec.

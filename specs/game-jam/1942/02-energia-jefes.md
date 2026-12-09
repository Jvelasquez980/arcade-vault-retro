# SPEC GJ-1942-02 — Juego real: 1942 (variante: energía y jefes contrarreloj) (motor TS nuevo + canvas en React)

> **Status:** Propuesto
> **Depends on:** SPEC 05, SPEC 06, SPEC 07
> **Date:** 2026-12-09
> **Variant:** 02 de 2 — 1942 moderno estilo "1943": una sola barra de energía que se agota sola, armas temporales, Rayo especial que cuesta energía, multiplicador de cadena y rondas cortas con 3 jefes rotativos contrarreloj.
> **Objective:** Crear un motor TypeScript de 1942 dibujado con primitivas, registrado en `ENGINES`, publicado en el catálogo y con leaderboard en `/games/1942` y `/salon`.

---

## Por qué existe este spec

Variante 02 de 2 de la game jam de 1942. En lugar de vidas, el avión tiene **energía** (0–100) que baja **sola con el tiempo** y con cada impacto; se recarga con pickups y al superar rondas. Cada **ronda** son 25 s de escolta y un **jefe** (rotan 3 tipos: acorazado con torretas, bombardero pesado y ala volante) con **30 s** de cronómetro: lo que sobra se cobra como bonus. El **Rayo** limpia balas y daña a todos a cambio de energía, y un **multiplicador de cadena** premia derribar sin pausa. Se distingue de la variante 01 (3 vidas, loops, POW por escuadrón rojo y fases de 60 s): aquí el reto es **gestionar un único recurso** (energía como vida, tiempo y munición especial) y **matar rápido**.

**No hay código original que portar** ni assets: `references/started-games/` solo trae Asteroids, Tetris y Arkanoid, y `references/snake-assets/` es de Snake. El motor se escribe desde cero con el patrón `createX(canvas, events) → GameController` de SPEC 05/07 (referencia vigente: `lib/games/snake/engine.ts`) y se dibuja todo con formas, líneas y gradientes. No existe clase cover para este juego en `app/globals.css`; se crea `.cover-1942`.

Decisiones fijadas por el agente (no se reabren): `id` `1942`, título `1942`, `cat` `SHOOTER`, color `magenta`, `sort_order` **7** (siguiente libre; frogger = 5 y `missile-command` = 6 reservado en `specs/game-jam/missile-command/`), dificultad 4, tags `JEFES` y `ENERGÍA`, 1 jugador, teclado. Canvas **420×600** (7:10, vertical). **1 vida** (`initialLives: 1`, la energía hace de salud), **nivel = ronda** (`showLevel: true`), stats extra `ENERGÍA` y `MULT`. Sin sonido, sin imágenes. Como el `id` empieza por dígito, los identificadores TS usan el prefijo `shmup1942` (`shmup1942Def`, `createShmup1942`).

Reglas definidas por este spec: ver "Reglas del juego" en Data model. No se inventan reglas en implementación.

---

## Scope

**In:**

- Motor `lib/games/1942/engine.ts`: sin globals de módulo; exporta `shmup1942Def: GameEngineDef` con `createShmup1942(canvas, events) → GameController`.
- Módulo `lib/games/1942/rounds.ts`: funciones puras de balance (`roundConfig(r) → { spawnMs, bulletSpeed, bossKind, bossScale, bossPoints }`) y constantes (`W`, `H`, `ESCORT_MS`, `BOSS_TIME_MS`, `DRAIN_PER_S`, `PICKUP_CYCLE`, `CHAIN_WINDOW_MS`).
- Módulo `lib/games/1942/bosses.ts`: estado y comportamiento de los 3 jefes (`createBoss(kind, scale)`, `updateBoss(boss, dt, ctx)`, `hitBoss(boss, x, y, dmg)`), funciones puras salvo el `push` de balas a un array recibido.
- Módulo `lib/games/1942/draw.ts`: `drawSky`, `drawClouds`, `drawPlayer`, `drawFighter`, `drawArc`, `drawGunship`, `drawBattleship`, `drawHeavyBomber`, `drawFlyingWing`, `drawBullet`, `drawLaser`, `drawPickup`, `drawRayo`, `drawExplosion`, `drawBossBar` con primitivas Canvas 2D. Todos los colores salen de una constante `PALETTE` del motor (facilita el spec de skins posterior).
- Entrada `"1942"` en `lib/games/registry.ts` (clave entre comillas).
- Clase `.cover-1942` en `app/globals.css`: cielo de atardecer `linear-gradient(180deg,#2a0a3a,#ff2bd6 140%)` con `::before` de nubes (radiales `#ffffff33`) y `::after` de silueta de avión con `clip-path` en `#00f5ff`.
- Migración `add_game_1942`: `insert` en `games` (`published = false`), luego `update` a `true` al verificar.
- Canvas lógico **420×600**.
- HUD de React: puntaje, **1 vida**, **nivel** (= ronda) y stats extra `energy` ("ENERGÍA", `int`) y `mult` ("MULT", `int`).
- En el canvas solo se dibuja, como parte del escenario, la barra de vida del jefe (franja de 6 px en `y = 8`) y el cronómetro del jefe como arco que se vacía junto a ella (sin texto). Sin overlays.
- Controles: `←↑→↓` y `WASD` mueven el avión; `Espacio` o `J` disparan (mantener = autodisparo); `K` o `Shift` lanzan el Rayo. `P` (pausa) la maneja React.
- Leaderboard: sin cambios de código; usa `submitScore` y `scores.game_id = '1942'`.
- Actualizar `CLAUDE.md` (lista de motores y specs) y `references/implemented-games.md` (fila `1942`).

**Out of scope (para specs futuras):**

- Controles táctiles / gamepad virtual (`touch` en el def; lo añade `mobile-porter`), HiDPI.
- Skins (`skins.ts`; lo añade `skin-designer`).
- Sonido y música.
- Loops evasivos, vidas múltiples, escuadrones POW (son de la variante 01).
- Más de 3 tipos de jefe, mejoras permanentes o tienda entre rondas.
- Selector de dificultad o modos.
- Cambios de esquema Supabase y del contrato `GameEvents`.
- Tests automatizados (no hay runner).

---

## Data model

Fila de catálogo:

    insert into public.games
      (id, title, short, long, cat, color, cover, players_min, players_max, controls, tags, difficulty, sort_order, published)
    values
      ('1942', '1942', 'Derriba jefes antes de quedarte sin energía.',
       'Vuela con las flechas o WASD y dispara con Espacio. Tu energía baja sola y con cada impacto: recógela de los cazas pesados y gánala superando rondas. Cada ronda termina con un jefe y 30 segundos de cronómetro; el tiempo que sobre es bonus. Pulsa K para lanzar el Rayo, que limpia las balas a cambio de energía, y encadena derribos para subir el multiplicador.',
       'SHOOTER', 'magenta', 'cover-1942', 1, 1, '{keyboard}', '{JEFES,ENERGÍA}', 4, 7, false);

Definición del motor:

    export const shmup1942Def: GameEngineDef = {
      width: 420, height: 600,
      initialLives: 1,
      showLevel: true,
      stats: [
        { key: "energy", label: "ENERGÍA", color: "green", format: "int" },
        { key: "mult", label: "MULT", color: "yellow", format: "int" },
      ],
      create: createShmup1942,
    };

Estado interno (dentro de `createShmup1942`): `player { x, y, invulnMs }`, `energy` (float), `lastEnergyInt`, `keysDown: Set<string>`, `fireHeld`, `fireCooldown`, `weapon: "shot" | "spread" | "laser"`, `weaponMs`, `laserTickMs`, `rayoCooldown`, `rayoFx`, `bullets: { x, y, vx, vy }[]`, `enemyBullets: { x, y, vx, vy }[]`, `enemies: { kind: "fighter" | "arc" | "gunship", x, y, vx, vy, hp, t, fireMs, fired }[]`, `boss` (de `bosses.ts`) `| null`, `bossTimeMs`, `pickups: { x, y, type }[]`, `pickupIndex`, `killCount`, `chain`, `chainMs`, `mult`, `explosions: { x, y, r, max, age, dur }[]`, `clouds: { x, y, w, speed }[]`, `round`, `phase: "escort" | "boss" | "intermission"`, `phaseMs`, `spawnTimer`, `score`, `paused`, `finished`, `lastTime`, `rafId`, `destroyed`.

Convenciones fijas (heredadas de SPEC 05):

- Eventos solo al cambiar el valor, nunca por frame: `onScore`, `onLives`, `onLevel` (ronda), `onStat("energy", n)` (solo cuando cambia `Math.ceil(energy)`), `onStat("mult", n)`. Al iniciar/reiniciar se emiten `onScore(0)`, `onLives(1)`, `onLevel(1)`, `onStat("energy", 100)`, `onStat("mult", 1)`.
- `onStat("energy", 0)` oculta el stat; solo ocurre en el game over, que es el comportamiento esperado.
- Game over: `onStat("energy", 0)`, `onLives(0)` y luego `onGameOver(score)`; el motor deja de actualizar y de reaccionar a teclas. El último frame queda en el canvas.
- Se ignoran `keydown/keyup` con target `input/textarea/select`; `preventDefault` en flechas y `Espacio` solo con el juego activo y sin pausa. El Rayo ignora `e.repeat` (uno por pulsación); movimiento y disparo usan `keysDown`/`fireHeld`.
- Pausa/blur/destroy vacían `keysDown` y `fireHeld`; al reanudar se reinicia `lastTime`; `dt` capado a **50 ms**. En pausa no se drena energía.
- `destroy()` idempotente y seguro en StrictMode; cancela rAF y listeners (`keydown`, `keyup`, `blur`). No hay recursos asíncronos: el loop arranca en `create`.
- Sin overlays de pausa, transición de ronda ni game over dentro del canvas.

**Reglas del juego:**

- **Escenario:** cielo con gradiente `#1a0a2e` → `#3a0f4a`; 6 nubes (elipses translúcidas de 60–140 px de ancho) bajan a 30–70 px/s y reaparecen arriba con `x` aleatoria. Decorativo.
- **Jugador:** avión de 28×22 px dibujado; hitbox círculo de **5 px** de radio. Empieza en (210, 530). Velocidad **260 px/s** (diagonal × 0.7071). Limitado a `x ∈ [14, 406]`, `y ∈ [40, 584]`.
- **Energía:** empieza en **100** (máx. 100). Se drena **1/s** en `escort` y `boss` (no en `intermission`). Bala enemiga: **−12**; choque con avión normal: **−25** (el avión muere sin puntos); choque con jefe: **−25** y el jugador es empujado 60 px hacia abajo. Tras cualquier daño, **800 ms** de invulnerabilidad (parpadeo), `chain = 0` y `mult = 1`. Energía ≤ 0 → game over.
- **Armas** (mantener `Espacio`/`J`; máximo **40** balas del jugador en pantalla):
  - `shot` (por defecto, sin límite): 2 balas paralelas en `x ± 5` cada **110 ms**, **620 px/s**, daño 1.
  - `spread` (pickup `3`, **15000 ms**): 3 balas a 0° y ±15° cada **130 ms**, 620 px/s, daño 1.
  - `laser` (pickup `L`, **10000 ms**): mientras se mantiene el disparo, haz vertical de 10 px de ancho desde el morro hasta `y = 0`; cada **80 ms** hace 1 de daño a todo avión, torreta o jefe cuya hitbox cruce la columna (atraviesa).
  - Al acabar el tiempo vuelve a `shot`. Coger un arma la reemplaza y reinicia su tiempo.
- **Rayo** (`K`/`Shift`): requiere `energy > 20` y `rayoCooldown = 0`. Cuesta **15** de energía, cooldown **1500 ms**, **500 ms** de invulnerabilidad. Borra todas las balas enemigas, hace **3** de daño a cada avión normal y torreta en pantalla y **15** a la parte vulnerable del jefe. Se dibuja como un destello radial `#00f5ff` de 0 a 300 px en 300 ms. Si no hay energía suficiente, no hace nada.
- **Cadena:** derribar un avión normal o torreta antes de **1500 ms** desde el anterior derribo → `chain + 1`; si no, `chain = 1`. `mult = min(1 + Math.floor(chain / 8), 5)`; `onStat("mult")` al cambiar. Los puntos de aviones y torretas se multiplican por `mult`; el jefe y el bonus de tiempo no.
- **Ronda `r`** (`roundConfig`):
  - Escolta de **25000 ms** (`phase = "escort"`); cada `spawnMs = max(450, 1100 − 80 × (r − 1))` ms aparece: 3 cazas (50 %), 5 en arco (30 %) o 1 caza pesado (20 %).
  - Velocidad de bala enemiga: `min(170 + 12 × (r − 1), 260)` px/s.
  - `bossScale = 1 + 0.25 × (r − 1)`; `bossKind` rota `["battleship", "bomber", "wing"][(r − 1) % 3]`; `bossPoints = 4000 + 1000 × (r − 1)`.
  - Al acabar la escolta deja de generar aviones; el jefe entra cuando no quedan aviones normales en pantalla (o 3000 ms después, lo que ocurra antes).
- **Aviones normales:**
  - **Caza** (radio 10): 1 HP, **100** pts. Nace en `y = −20`, `x` aleatoria en `[30, 390]`, baja recto a 180 px/s; dispara una bala apuntada con probabilidad **0.35** al cruzar `y = 150`.
  - **Arco** (radio 10): grupo de 5 que entra por un lateral (alterna) en `y = 60`, separados 30 px, a 200 px/s describiendo un cuarto de círculo de radio 160 px hacia abajo y sale por abajo. 1 HP, **100** pts. Sin disparo.
  - **Caza pesado** (rect 36×28): 5 HP, **400** pts. Baja a 70 px/s hasta `y = 140`, se queda 4000 ms disparando 2 balas apuntadas (separadas 100 ms) cada **1400 ms** y luego sale por abajo a 120 px/s. Al morir **siempre** suelta un pickup.
  - Además, cada **15** derribos totales (`killCount`) el avión número 15, 30, … suelta un pickup.
- **Pickups:** caen a 70 px/s y se recogen a ≤ **22 px** del centro del jugador. Tipo según el ciclo fijo `PICKUP_CYCLE = ["E", "3", "E", "L"]` (`pickupIndex` global de la partida). `E`: **+25** de energía (máx. 100; si ya está a 100, **500** pts). `3`: arma `spread`. `L`: arma `laser`.
- **Jefes** (HP × `bossScale`, redondeado; no reciben daño mientras entran desde `y = −80` a 70 px/s):
  - **Acorazado** (`battleship`): casco 180×70 que se detiene en `y = 130` y se mueve en `x` a 30 px/s entre 110 y 310. 4 torretas (radio 10) en offsets (−60, −10), (−20, 12), (20, 12), (60, −10), **8** HP cada una, **300** pts cada una, cada torreta viva dispara 1 bala apuntada cada **1600 ms** (desfasadas 400 ms). Núcleo (radio 16) con **30** HP, invulnerable hasta destruir las 4 torretas; destruir el núcleo derrota al jefe. La parte vulnerable para el Rayo es el núcleo si no quedan torretas; si quedan, el Rayo solo hace sus 3 a cada torreta.
  - **Bombardero pesado** (`bomber`): hitbox 130×50, **70** HP, en `y = 110`, se mueve en `x` a 60 px/s entre 90 y 330. Abanico de 5 balas (−30°, −15°, 0°, 15°, 30° respecto al jugador) cada **1800 ms** y anillo de 16 balas cada **5000 ms**.
  - **Ala volante** (`wing`): hitbox 110×40, **55** HP, en `y = 100`. Cada **3000 ms** embiste en horizontal hasta la `x` del jugador a 260 px/s soltando 3 balas rectas hacia abajo a lo largo del recorrido; entre embestidas emite una espiral: 1 bala cada **150 ms** girando **25°** por bala a 140 px/s.
  - **Cronómetro:** `bossTimeMs = 30000` desde que el jefe llega a su posición. Derrotarlo suma `bossPoints` + bonus de tiempo `Math.ceil(bossTimeMs / 1000) × 100 × r`. Si llega a 0, el jefe escapa hacia arriba a 120 px/s, sin puntos, y el jugador pierde **30** de energía (puede causar game over).
- **Fin de ronda:** al derrotar o escapar el jefe, `phase = "intermission"` durante **2000 ms** (sin enemigos, sin drenaje; el jugador se mueve y dispara), se suma **+20** de energía (máx. 100), se borran las balas enemigas, `round + 1`, `onLevel(round)`.
- **Dibujo:** jugador `#00f5ff` con alas `#d8e0ff`; cazas `#ff8a3d`, arcos `#ffe600`, caza pesado `#ff3355`; jefes `#7a2a8a` con detalles `#ff2bd6`, torretas `#ffe600`, núcleo `#ffffff` pulsante. Balas del jugador `#00f5ff`; enemigas `#ff2bd6` con núcleo blanco; láser `#00f5ff` con halo translúcido. Pickups: rombo `#39ff14` (`E`), `#ffe600` (`3`), `#00f5ff` (`L`) con letra negra. Barra del jefe `#ff2bd6` sobre `#3a0f4a`; arco del cronómetro `#ffe600`. Explosiones: gradiente radial blanco → `#ff2bd6` → transparente, 0 → 22 px en 350 ms (jefe: 90 px en 1000 ms).

---

## Implementation plan

1. Leer `node_modules/next/dist/docs/01-app/` según `AGENTS.md` y `lib/games/snake/engine.ts` (patrón vigente). Crear `.cover-1942` en `app/globals.css`. Aplicar migración `add_game_1942` con `published = false` (`mcp__supabase__apply_migration`) y registrarla en la tabla de `references/production/prod-setup.md`. Verificar: `execute_sql` `select * from games where id = '1942'` muestra la fila; `npm run build`.
2. Crear `lib/games/1942/rounds.ts`. Verificar: `npm run lint`; `roundConfig(1)` da `spawnMs` 1100, bala 170 px/s, `battleship`, escala 1, 4000 pts; `roundConfig(9)` da 460 ms, 260 px/s, `wing`, escala 3, 12000 pts.
3. Crear `lib/games/1942/bosses.ts` y `lib/games/1942/draw.ts`. Verificar: `npm run lint`.
4. Crear `lib/games/1942/engine.ts` y exportar `shmup1942Def`. Verificar: `npm run lint` y `npm run build`.
5. Registrar `"1942"` en `lib/games/registry.ts`. Verificar: `/games/1942/jugar` carga el canvas (con `published = false` la ficha da 404; probar `/jugar`).
6. Verificación en navegador (Playwright o manual): drenaje de energía (−1/s, se detiene en pausa e intermedio), recibir impactos (−12 / −25, MULT vuelve a 1), subir MULT encadenando derribos, pickups en ciclo `E`/`3`/`E`/`L` y expiración de armas, Rayo (−15, limpia balas, no se lanza con energía ≤ 20), los 3 jefes (rondas 1–3) con bonus de tiempo, dejar escapar uno (−30), energía a 0, pausa (botón y `P`), FIN, guardar puntaje, "JUGAR DE NUEVO", consola limpia.
7. `update games set published = true where id = '1942'`. Verificar: tarjeta en `/games` y home, ficha, puntaje en top 10 y pestaña en `/salon`. Borrar filas de prueba de `scores`; `get_advisors` sin advertencias nuevas.
8. Actualizar `CLAUDE.md` y `references/implemented-games.md`; `npm run lint` y `npm run build`.

---

## Acceptance criteria

- [ ] `npm run lint` y `npm run build` terminan sin errores.
- [ ] `games` contiene `1942` con `published = true` y los metadatos del spec (`sort_order` 7); `get_advisors` sin nuevas advertencias.
- [ ] La tarjeta (con `.cover-1942`), la ficha `/games/1942` y el home muestran el juego desde la BD (1 jugador, teclado, tags `JEFES`/`ENERGÍA`, dificultad 4, color magenta, categoría SHOOTER).
- [ ] `/games/1942/jugar` muestra el canvas vertical 7:10 sin desborde a 375 px y 1280 px.
- [ ] Flechas y `WASD` mueven el avión a 260 px/s dentro de `x ∈ [14, 406]`, `y ∈ [40, 584]`; las flechas y `Espacio` no hacen scroll.
- [ ] ENERGÍA empieza en 100, baja 1 por segundo en escolta y jefe, no baja en pausa ni en el intermedio, y el HUD solo se actualiza cuando cambia el entero.
- [ ] Una bala enemiga resta 12 y un choque 25; tras el daño hay 800 ms de invulnerabilidad y MULT vuelve a 1.
- [ ] Caza y arco valen 100 × MULT, caza pesado 400 × MULT, torreta 300 × MULT; MULT sube a 2 con 8 derribos encadenados (< 1500 ms entre cada uno) y no pasa de 5.
- [ ] Los pickups siguen el ciclo `E`, `3`, `E`, `L`; `E` suma 25 (o 500 pts a energía llena), `3` da disparo triple 15 s y `L` láser perforante 10 s; al expirar vuelve el disparo doble.
- [ ] `K` lanza el Rayo solo con energía > 20 y fuera de cooldown: resta 15, borra todas las balas enemigas y daña a todos; mantener `K` no repite.
- [ ] Las rondas 1, 2 y 3 enfrentan acorazado, bombardero pesado y ala volante; el núcleo del acorazado no recibe daño hasta destruir sus 4 torretas.
- [ ] Derrotar al jefe de la ronda 1 suma 4000 + segundos restantes × 100; si el cronómetro de 30 s llega a 0, el jefe escapa sin puntos y la energía baja 30.
- [ ] Al cerrar cada ronda se suman 20 de energía (máx. 100) y el nivel del HUD sube tras 2000 ms.
- [ ] Energía a 0 emite `onStat("energy", 0)`, `onLives(0)` y luego `onGameOver` y abre el modal con el puntaje correcto.
- [ ] El HUD de React refleja puntaje, vida (1 → 0), nivel (ronda), ENERGÍA y MULT; sin eventos por frame.
- [ ] Pausa (botón y `P`) congela aviones, balas, jefe, cronómetro, drenaje y temporizadores de arma; reanudar sin salto de tiempo.
- [ ] FIN y game over natural abren el modal con el puntaje correcto; teclear en el input (flechas, WASD, `J`, `K`, espacio) no mueve ni dispara.
- [ ] Guardar inserta en `scores` con `game_id = '1942'`, nombre y puntaje; sin doble guardado.
- [ ] El puntaje aparece en `/games/1942` (top 10) y en una pestaña de `/salon`, sin reiniciar el servidor.
- [ ] "JUGAR DE NUEVO" empieza limpio (puntaje 0, energía 100, MULT 1, ronda 1, arma `shot`, ciclo de pickups desde `E`, sin enemigos ni balas).
- [ ] Desmontar en juego cancela rAF y listeners; sin dos loops en StrictMode.
- [ ] Asteroids, Tetris, Arkanoid, Snake y Frogger sin regresión.
- [ ] Sin errores ni warnings de hydration en `/games/1942/jugar`.
- [ ] `CLAUDE.md` y `references/implemented-games.md` listan el nuevo juego.

---

## Decisions

- **Sí:** motor nuevo desde cero; **No:** portar código externo (no existe en `references/`).
- **Sí:** todo dibujado con primitivas Canvas 2D; **No:** sprites ni imágenes (sin carga asíncrona, el loop arranca en `create`).
- **Sí:** `id` `1942` con identificadores TS `shmup1942*`; **No:** renombrar el juego por la variante.
- **Sí:** energía como única salud con drenaje temporal (inspirado en 1943) e `initialLives: 1` para respetar el orden `onLives(0)` → `onGameOver`; **No:** vidas múltiples ni loops (variante 01).
- **Sí:** Rayo con coste de energía; convierte el recurso en decisión táctica. **No:** bombas con stock aparte.
- **Sí:** armas temporales con ciclo de pickups determinista para un leaderboard justo; **No:** drops aleatorios.
- **Sí:** multiplicador de cadena hasta ×5 que se pierde al recibir daño; el jefe y el bonus de tiempo no se multiplican (evita puntuaciones desbocadas).
- **Sí:** 3 jefes rotativos con escala de HP del 25 % por ronda y cronómetro de 30 s; **No:** jefes únicos por ronda (alcance).
- **Sí:** barra de vida y arco de cronómetro del jefe dibujados en el canvas como escenario, sin texto; el resto del HUD es React.
- **Sí:** canvas 420×600 vertical; **Sí:** `cat` SHOOTER y color magenta (distingue de Asteroids, cyan); `.cover-1942` nueva.
- **Sí:** valores de balance fijados en este spec, ajustables solo editándolo.
- **No:** sonido, táctil, HiDPI, skins (specs/subagentes aparte).
- **Sí:** publicar al final (`published = false` hasta verificar).
- **Sí:** leaderboard reutiliza `scores`/`submitScore`; **No:** tablas o columnas nuevas.
- **No:** tests automatizados; verificación manual/Playwright.

---

## Risks

| Risk                                                                              | Mitigation                                                                                                           |
| --------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------- |
| Espirales y anillos de jefe llenan la pantalla de balas y bajan el rendimiento.   | Tope de 300 balas enemigas (las más antiguas se descartan); arrays filtrados in-place al salir de pantalla.          |
| Emitir `onStat("energy")` por frame por el drenaje continuo satura React.         | Emitir solo cuando cambia `Math.ceil(energy)` (como máximo ~1 vez/s más impactos).                                   |
| Balance: el drenaje + escape del jefe hacen la partida demasiado corta o larga.   | Valores fijados en el spec; ajuste solo editándolo tras la verificación del paso 6.                                  |
| `id` numérico: `1942Def` no es un identificador válido y la clave se reordena.    | Identificadores `shmup1942*`; clave `"1942"` entre comillas en `ENGINES` (solo importa el lookup).                    |
| El láser hace daño por frame en vez de por tick.                                  | Acumulador `laserTickMs` de 80 ms independiente de `dt`.                                                             |
| `dt` grande tras pausar o cambiar de pestaña drena energía o teletransporta balas. | `lastTime` se reinicia al reanudar y tras blur; `dt` capado a 50 ms.                                                 |
| Flechas, WASD, `J`/`K` o espacio interfieren con el input del modal.              | Ignorar `input/textarea/select`; `preventDefault` solo con juego activo y sin pausa.                                 |
| Disparo o dirección "pegados" tras perder foco.                                   | `blur` y `pause` vacían `keysDown` y `fireHeld`.                                                                     |
| Doble loop / listeners por StrictMode.                                            | `destroy` idempotente con bandera `destroyed`; criterio de aceptación.                                               |
| Next 16 difiere del conocimiento previo.                                          | Paso 1 consulta `node_modules/next/dist/docs/`.                                                                      |

---

## What is **not** in this spec

- Controles táctiles, gamepad virtual y móvil; HiDPI.
- Skins (classic/neon/retro).
- Sonido y música.
- Loops, vidas múltiples, escuadrones POW.
- Más jefes, mejoras permanentes o tienda entre rondas.
- HUD nativo de texto dentro del canvas y overlays de pausa/transición/game over.
- Selector de dificultad o modos alternativos.
- Cambios de esquema Supabase o del contrato de motores.
- Tests automatizados.

Cada uno, si llega, va en su propio spec.

# SPEC GJ-1942-01 — Juego real: 1942 (variante: clásico por etapas) (motor TS nuevo + canvas en React)

> **Status:** Propuesto
> **Depends on:** SPEC 05, SPEC 06, SPEC 07
> **Date:** 2026-12-18
> **Variant:** 01 de 2 — 1942 clásico fiel: disparo manual, rizo evasivo limitado, escuadrones rojos que sueltan POW, etapas de 60 s con jefe bombardero y bonus por porcentaje de derribos.
> **Objective:** Crear un motor TypeScript de 1942 dibujado con primitivas, registrado en `ENGINES`, publicado en el catálogo y con leaderboard en `/games/1942` y `/salon`.

---

## Por qué existe este spec

Variante 01 de 2 de la game jam de 1942. Recrea el shmup vertical de 1984: el jugador pilota un P-38 sobre el mar, **dispara manteniendo la tecla**, dispone de **3 rizos por vida** (invulnerabilidad breve, el recurso defensivo clásico) y avanza por **etapas** de duración fija que terminan con un **jefe bombardero** y un **bonus por porcentaje de derribos**. Los power-ups solo salen de los **escuadrones rojos** (derribar los 5 aviones rojos suelta un POW). Se distingue de la variante 02 (disparo automático, modo preciso con `Shift`, blindaje en vez de vidas, bombas, cadenas de multiplicador, roce de balas y dificultad continua sin etapas): aquí el reto es **gestionar rizos y vidas** con un ritmo por etapas y patrones de enemigo legibles.

**No hay código original que portar** ni assets: `references/started-games/` solo trae Asteroids, Tetris y Arkanoid, y `references/snake-assets/` es de Snake. El motor se escribe desde cero con el patrón `createX(canvas, events) → GameController` de SPEC 05/07 (referencia vigente: `lib/games/snake/engine.ts`) y se dibuja todo con formas, trazos y gradientes. No existe clase cover para este juego en `app/globals.css`; se crea `.cover-1942`.

Decisiones fijadas por el agente (no se reabren): `id` `1942`, título `1942`, `cat` `SHOOTER`, color `cyan`, `sort_order` **7** (siguiente libre; frogger = 5 implementado, missile-command = 6 propuesto en `specs/game-jam/missile-command/`), dificultad 3, tags `CLÁSICO` y `AVIONES`, 1 jugador, teclado. Canvas **480×640** (3:4, vertical). **3 vidas** (`initialLives: 3`), **nivel = etapa** (`showLevel: true`), stat extra `RIZOS`. Etapas infinitas (sin final del juego). Sin sonido, sin imágenes.

Como el `id` empieza por dígito, los identificadores TS son `game1942Def` y `create1942` (un identificador JS no puede empezar por número); la clave de `ENGINES` va entre comillas (`"1942"`).

Reglas definidas por este spec: ver "Reglas del juego" en Data model. No se inventan reglas en implementación.

---

## Scope

**In:**

- Motor `lib/games/1942/engine.ts`: sin globals de módulo; exporta `game1942Def: GameEngineDef` con `create1942(canvas, events) → GameController`.
- Módulo `lib/games/1942/stages.ts`: funciones puras de balance (`stageConfig(stage) → { speedMult, bulletSpeed, waveMs, bossHp }`), las 3 trayectorias de formación (`pathColumn`, `pathSweep`, `pathTurnback`, cada una `(t, startX) → { x, y }`) y constantes (`W`, `H`, `STAGE_MS`, `BOSS_ESCAPE_MS`).
- Módulo `lib/games/1942/draw.ts`: `drawSea` (fondo con desplazamiento), `drawPlayer` (incluye escala del rizo y parpadeo), `drawWingman`, `drawZero`, `drawBomber`, `drawBoss`, `drawBullet`, `drawPow`, `drawExplosion` con primitivas Canvas 2D. Todos los colores salen de una constante `PALETTE` del motor (facilita el spec de skins posterior).
- Entrada `"1942"` en `lib/games/registry.ts`.
- Clase `.cover-1942` en `app/globals.css`: mar `linear-gradient(180deg,#00304a,#0a0a18)`; `::after` silueta de avión cyan `#00f5ff` centrada (dos `linear-gradient` en cruz: fuselaje vertical 8×40 px y ala horizontal 56×8 px); `::before` tres puntos amarillos `#ffe600` sobre el avión (balas) con `radial-gradient`.
- Migración `add_game_1942`: `insert` en `games` (`published = false`), luego `update` a `true` al verificar. Registrar la migración en la tabla de `references/production/prod-setup.md`.
- Canvas lógico **480×640**.
- HUD de React: puntaje, **3 vidas**, **nivel** (= etapa) y stat extra `loops` ("RIZOS", `int`).
- Sin HUD nativo de texto en el canvas ni overlays (la barra de vida del jefe se dibuja como parte del escenario: rectángulo de 200×6 px en `y = 12`).
- Controles: `←↑→↓` y `WASD` mueven el avión; `Espacio` o `Z` disparan (mantener = ráfaga); `X` ejecuta un rizo. `P` (pausa) la maneja React.
- Leaderboard: sin cambios de código; usa `submitScore` y `scores.game_id = '1942'`.
- Actualizar `CLAUDE.md` (lista de motores y specs) y `references/implemented-games.md` (fila `1942`).

**Out of scope (para specs futuras):**

- Controles táctiles / gamepad virtual (`touch` en el def; lo añade `mobile-porter`), mouse, HiDPI.
- Skins (`skins.ts`; lo añade `skin-designer`).
- Sonido y música.
- Las 32 etapas con escenarios distintos del arcade, portaaviones de despegue/aterrizaje, power-ups de "rayo" que derriba todo y bonus de "no rizos usados".
- Selector de etapa o dificultad.
- Cambios de esquema Supabase y del contrato `GameEvents`.
- Tests automatizados (no hay runner).

---

## Data model

Fila de catálogo:

    insert into public.games
      (id, title, short, long, cat, color, cover, players_min, players_max, controls, tags, difficulty, sort_order, published)
    values
      ('1942', '1942', 'Domina el cielo del Pacífico a bordo del P-38.',
       'Vuela con las flechas o WASD y dispara con Espacio o Z contra escuadrones de cazas y bombarderos. Derriba los cinco aviones rojos de un escuadrón para obtener un POW: doble disparo, escoltas o rizos extra. Pulsa X para hacer un rizo y esquivar el fuego enemigo (tres por vida). Cada etapa termina con un gran bombardero y un bonus según tu porcentaje de derribos.',
       'SHOOTER', 'cyan', 'cover-1942', 1, 1, '{keyboard}', '{CLÁSICO,AVIONES}', 3, 7, false);

Definición del motor:

    export const game1942Def: GameEngineDef = {
      width: 480, height: 640,
      initialLives: 3,
      showLevel: true,
      stats: [{ key: "loops", label: "RIZOS", color: "cyan", format: "int" }],
      create: create1942,
    };

Estado interno (dentro de `create1942`): `player { x, y, alive, invulnMs, loopMs, fireCd }`, `keysDown: Set<string>` (movimiento y disparo), `shotLevel: 1 | 2`, `wingmen: { side: -1 | 1, alive }[]`, `loops`, `lives`, `pBullets: { x, y }[]`, `eBullets: { x, y, vx, vy }[]`, `enemies: { kind: "zero" | "red" | "bomber", x, y, hp, t, path, startX, fireCd, squadId }[]`, `squads: Map<number, { left, killed }>` (escuadrones rojos), `pows: { x, y }[]`, `boss { x, y, hp, maxHp, phase: "enter" | "fight", dir, spreadCd, aimCd, aliveMs } | null`, `explosions: { x, y, r, age }[]`, `stage`, `stageMs`, `phase: "stage" | "boss" | "intermission"`, `phaseMs`, `waveCd`, `waveIndex`, `redSpawned: Set<20000 | 45000>`, `spawnedCount`, `killedCount`, `seaOffset`, `score`, `nextLifeAt`, `respawnMs`, `paused`, `finished`, `lastTime`, `rafId`, `destroyed`.

Convenciones fijas (heredadas de SPEC 05):

- Eventos solo al cambiar el valor, nunca por frame: `onScore`, `onLives`, `onLevel` (etapa), `onStat("loops", n)`. Al iniciar/reiniciar se emiten `onScore(0)`, `onLives(3)`, `onLevel(1)`, `onStat("loops", 3)`.
- `onStat("loops", 0)` oculta el stat en el HUD (contrato de `onStat`); es el comportamiento esperado sin rizos.
- Game over: `onLives(0)` y luego `onGameOver(score)`; el motor deja de actualizar y de reaccionar a teclas. El último frame queda en el canvas.
- Se ignoran `keydown/keyup` con target `input/textarea/select`; `preventDefault` en flechas y `Espacio` solo con el juego activo y sin pausa. `X` ignora `e.repeat` (un rizo por pulsación); movimiento y disparo usan `keysDown` (continuo mientras se mantienen).
- Pausa/blur/destroy vacían `keysDown`; al reanudar se reinicia `lastTime`; `dt` capado a **50 ms**.
- `destroy()` idempotente y seguro en StrictMode; cancela rAF y listeners (`keydown`, `keyup`, `blur`). No hay recursos asíncronos: el loop arranca en `create`.
- Sin overlays de pausa, transición de etapa ni game over dentro del canvas.

**Reglas del juego:**

- **Escenario:** mar `#0a2a4a` con líneas de oleaje `#14406a` e islas (elipses `#1f5a2a` con borde `#c8a050`) generadas una vez por instancia en un canvas offscreen de 480×1280 que se desplaza hacia abajo a **60 px/s** (en bucle).
- **Jugador:** avión de 32×24 px dibujado; hitbox círculo de **radio 5** centrado. Empieza en (240, 560). Velocidad **240 px/s**; en diagonal cada eje × 0.7071. Limitado a `x ∈ [16, 464]`, `y ∈ [200, 616]`.
- **Disparo:** con `Espacio`/`Z` mantenido sale una ráfaga cada **140 ms** (la primera al pulsar). Balas de 3×10 px a **720 px/s** hacia arriba, daño 1. `shotLevel 1`: 1 bala central; `shotLevel 2`: 2 balas paralelas en `x ± 6`. Máximo **16** balas del jugador en pantalla (si se alcanza, la ráfaga de ese tick no sale). No se dispara durante un rizo.
- **Escoltas:** hasta 2 aviones pequeños (20×16, hitbox radio 6) que siguen al jugador en `x ± 32`, `y + 8`. Cada ráfaga dispara además 1 bala por escolta viva. Si una bala o un enemigo toca a un escolta, el escolta se destruye (explosión) y el jugador no pierde vida.
- **Rizo (`X`):** si `loops > 0` y no hay rizo activo: `loops − 1`, `onStat("loops", loops)`, **1200 ms** de invulnerabilidad total (balas y choques atraviesan; escoltas incluidos). Durante el rizo el avión se dibuja escalado (1 → 1.4 → 1) y no dispara. Cada vida empieza con **3** rizos.
- **Etapa `s`** (`stageConfig`):
  - `speedMult = min(1 + 0.08 × (s − 1), 1.6)` (multiplica la velocidad de todos los enemigos).
  - `bulletSpeed = min(160 + 15 × (s − 1), 280)` px/s.
  - `waveMs = max(1100, 2200 − 150 × (s − 1))`: intervalo entre oleadas; la primera sale a los 1500 ms.
  - `bossHp = 60 + 20 × (s − 1)`.
  - Duración de la fase de oleadas: **60000 ms** (`STAGE_MS`); al cumplirse, dejan de salir oleadas y, cuando no quedan enemigos normales en pantalla, entra el jefe.
- **Oleadas** (índice `waveIndex` desde 0): si `waveIndex % 4 === 3` → 1 bombardero mediano en `x` aleatoria en `[80, 400]`; si no → formación de **5 Zeros** con trayectoria elegida al azar entre las 3. Además, un **escuadrón rojo** (5 aviones rojos, trayectoria `sweep`) sale una sola vez a los **20000 ms** y otra a los **45000 ms** de la etapa.
- **Trayectorias** (tiempo `t` en s desde que nace cada avión; los 5 de una formación nacen separados 250 ms):
  - `column`: `x = startX` (aleatorio en `[60, 420]`, el mismo para los 5), `y = −20 + 180 × speedMult × t`.
  - `sweep`: `y = −20 + 140 × speedMult × t`, `x = startX + 80 × sin(π × t)` (periodo 2 s), `startX` aleatorio en `[100, 380]`.
  - `turnback`: baja recto a `200 × speedMult` px/s hasta `y = 260`, luego vira y sale hacia arriba en diagonal (`vx = ±160 × speedMult` hacia el borde más lejano, `vy = −180 × speedMult`).
  - Un enemigo que sale del área `x ∈ [−40, 520]`, `y ∈ [−60, 700]` tras haber entrado se elimina sin puntos.
- **Enemigos:**
  - **Zero** (verde `#3fbf5a`, 24×20, hitbox radio 10): 1 HP, **50** puntos. Dispara **1** bala apuntada al jugador con probabilidad 0.3 al cruzar `y = 180`.
  - **Zero rojo** (`#ff3355`, igual al Zero): 1 HP, **100** puntos, nunca dispara. Si se derriban los 5 del mismo escuadrón (ninguno escapó), suelta un **POW** en la posición del último derribado.
  - **Bombardero mediano** (`#8a9a5a`, 48×36, hitbox radio 20): **8** HP, **500** puntos. Baja recto a `60 × speedMult` px/s y dispara 1 bala apuntada cada **1500 ms** (la primera 800 ms tras aparecer).
  - Un enemigo que choca con el jugador (fuera de rizo e invulnerabilidad) muere sin dar puntos y el jugador pierde una vida. El jefe no muere por choque.
- **Balas enemigas:** círculos de radio 4 (`#ffe600` con núcleo blanco) a `bulletSpeed`, dirección fijada al disparar (hacia la posición del jugador en ese instante). Se eliminan al salir del canvas.
- **POW** (círculo de radio 12 con "POW" dibujado en trazos): cae a **80 px/s**; se recoge si su centro está a ≤ 20 px del jugador. Efecto según estado: si `shotLevel = 1` → `shotLevel = 2`; si no, si faltan escoltas → se reponen ambos; si no → `loops + 1` (máx. **5**) y **+1000** puntos. Recoger cualquier POW suma además **+500**.
- **Jefe "bombardero pesado"** (`#6a6a6a` con alas `#4a5a3a`, 160×96): entra desde `y = −100` bajando a **40 px/s** hasta `y = 140` (invulnerable al entrar); luego se mueve en horizontal entre `x = 120` y `x = 360` a **50 px/s**. Hitbox: 3 círculos de radio 30 en `x − 50`, `x`, `x + 50` (misma `y`). HP `bossHp`; cada bala resta 1. Ataques en fase `fight`: abanico de **5** balas a −30°, −15°, 0°, 15°, 30° respecto a la vertical hacia abajo cada **1800 ms** y 1 bala apuntada cada **900 ms**. Derribarlo: **5000** puntos, explosión grande (3 explosiones escalonadas 150 ms) y se eliminan todas las balas enemigas. Si sigue vivo **40000 ms** después de entrar (`BOSS_ESCAPE_MS`), escapa hacia arriba a 120 px/s sin dar puntos.
- **Fin de etapa:** tras derribar o escapar el jefe se suma el **bonus de derribos**: `pct = floor(100 × killedCount / spawnedCount)` (solo enemigos normales; el jefe no cuenta), bonus `pct × 50`, y **+5000** extra si `pct = 100`. Luego `phase = "intermission"` **3000 ms** (sin enemigos; se puede mover y disparar), `stage + 1`, `onLevel(stage)`, contadores de derribos a 0.
- **Muerte:** bala enemiga o choque con el hitbox del jugador fuera de rizo e invulnerabilidad → explosión, `lives − 1`, `onLives(lives)`. Se pierden `shotLevel` (vuelve a 1) y escoltas; `loops = 3` y `onStat("loops", 3)`. Se eliminan todas las balas enemigas; el jugador reaparece en (240, 560) tras **1000 ms** con **2000 ms** de invulnerabilidad (parpadeo cada 100 ms). La etapa, las oleadas y el jefe continúan. Si `lives = 0` → `onLives(0)` y `onGameOver(score)`.
- **Vida extra:** a los **20000** puntos y luego cada **50000** (70000, 120000, …), máximo **5** vidas; `onLives(lives)`. Si ya hay 5, no se suma pero el umbral avanza.
- **Explosiones:** círculo con gradiente radial blanco → `#ffe600` → `#ff2bd6`, radio 0 → 20 px (60 px las del jefe) en 400 ms y desvanecido; solo decorativas.
- **Dibujo del jugador:** fuselaje `#c0c8d0`, alas y doble cola `#00f5ff`; escoltas `#00b8c0`. Balas del jugador `#ffffff` con borde `#00f5ff`.

---

## Implementation plan

1. Leer `node_modules/next/dist/docs/01-app/` según `AGENTS.md` y `lib/games/snake/engine.ts` (patrón vigente, fondo offscreen). Crear `.cover-1942` en `app/globals.css`. Aplicar migración `add_game_1942` con `published = false` (`mcp__supabase__apply_migration`) y registrarla en `references/production/prod-setup.md`. Verificar: `execute_sql` `select * from games where id = '1942'` muestra la fila; `npm run build`.
2. Crear `lib/games/1942/stages.ts`. Verificar: `npm run lint`; `stageConfig(1)` da `speedMult` 1, `bulletSpeed` 160, `waveMs` 2200, `bossHp` 60; `stageConfig(9)` da `speedMult` 1.6, `bulletSpeed` 280, `waveMs` 1100, `bossHp` 220.
3. Crear `lib/games/1942/draw.ts`. Verificar: `npm run lint`.
4. Crear `lib/games/1942/engine.ts` y exportar `game1942Def`. Verificar: `npm run lint` y `npm run build`.
5. Registrar `"1942"` en `lib/games/registry.ts`. Verificar: `/games/1942/jugar` carga el canvas (con `published = false` la ficha da 404; probar `/jugar`).
6. Verificación en navegador (Playwright o manual): mover y disparar en ráfaga, derribar Zeros (50) y un bombardero (500), derribar un escuadrón rojo completo y recoger POW (doble disparo, luego escoltas), perder un escolta, usar 3 rizos y comprobar invulnerabilidad, morir (vidas y rizos), llegar al jefe a los 60 s, derribarlo o dejarlo escapar, ver bonus de derribos y paso a etapa 2, perder las 3 vidas, pausa (botón y `P`), FIN, guardar puntaje, "JUGAR DE NUEVO", consola limpia.
7. `update games set published = true where id = '1942'` (registrar también en `prod-setup.md`). Verificar: tarjeta en `/games` y home, ficha, puntaje en top 10 y pestaña en `/salon`. Borrar filas de prueba de `scores`; `get_advisors` sin advertencias nuevas.
8. Actualizar `CLAUDE.md` y `references/implemented-games.md`; `npm run lint` y `npm run build`.

---

## Acceptance criteria

- [ ] `npm run lint` y `npm run build` terminan sin errores.
- [ ] `games` contiene `1942` con `published = true` y los metadatos del spec (`sort_order` 7); `get_advisors` sin nuevas advertencias.
- [ ] La tarjeta (con `.cover-1942`), la ficha `/games/1942` y el home muestran el juego desde la BD (1 jugador, teclado, tags `CLÁSICO`/`AVIONES`, dificultad 3, color cyan, categoría SHOOTER).
- [ ] `/games/1942/jugar` muestra el canvas 3:4 sin desborde a 375 px y 1280 px.
- [ ] Flechas y `WASD` mueven el avión a 240 px/s (diagonal normalizada) sin salir de `x ∈ [16, 464]`, `y ∈ [200, 616]`; flechas y `Espacio` no hacen scroll.
- [ ] Mantener `Espacio` o `Z` dispara una ráfaga cada 140 ms; nunca hay más de 16 balas del jugador.
- [ ] Un Zero da 50, un Zero rojo 100, un bombardero mediano (8 impactos) 500 y el jefe 5000 puntos.
- [ ] Derribar los 5 aviones de un escuadrón rojo suelta un POW; si uno escapa, no hay POW. Hay escuadrón rojo a los 20 s y a los 45 s de cada etapa.
- [ ] El primer POW da doble disparo, el segundo dos escoltas, y con todo al máximo da +1 rizo (máx. 5) y +1000; cada POW suma además 500.
- [ ] Un impacto en un escolta lo destruye sin quitar vida al jugador.
- [ ] `X` gasta un rizo (RIZOS baja en el HUD) y da 1200 ms de invulnerabilidad sin disparo; con 0 rizos no hace nada; mantener `X` no encadena rizos.
- [ ] A los 60 s cesan las oleadas y entra el jefe con 60 HP en la etapa 1; dispara abanico de 5 cada 1800 ms y bala apuntada cada 900 ms; escapa sin puntos a los 40 s.
- [ ] Al terminar la etapa se suma `pct × 50` (+5000 si 100 %); tras 3000 ms la etapa del HUD sube y los enemigos son más rápidos.
- [ ] Morir resta una vida, quita doble disparo y escoltas, repone 3 rizos, limpia las balas enemigas y da 2000 ms de invulnerabilidad al reaparecer.
- [ ] Se gana una vida a los 20000 y a los 70000 puntos; nunca más de 5.
- [ ] Perder la última vida emite `onLives(0)` y luego `onGameOver` y abre el modal con el puntaje correcto.
- [ ] El HUD de React refleja puntaje, vidas (3 al empezar), nivel (etapa) y RIZOS (3 al empezar); sin eventos por frame.
- [ ] Pausa (botón y `P`) congela enemigos, balas, jefe, temporizadores de etapa y fondo; reanudar sin salto de tiempo.
- [ ] FIN y game over natural abren el modal con el puntaje correcto; teclear en el input (flechas, WASD, `Z`, `X`, espacio) no mueve ni dispara.
- [ ] Guardar inserta en `scores` con `game_id = '1942'`, nombre y puntaje; sin doble guardado.
- [ ] El puntaje aparece en `/games/1942` (top 10) y en una pestaña de `/salon`, sin reiniciar el servidor.
- [ ] "JUGAR DE NUEVO" empieza limpio (puntaje 0, 3 vidas, etapa 1, 3 rizos, disparo simple, sin escoltas, enemigos ni balas, avión en (240, 560)).
- [ ] Desmontar en juego cancela rAF y listeners; sin dos loops en StrictMode.
- [ ] Asteroids, Tetris, Arkanoid, Snake y Frogger sin regresión.
- [ ] Sin errores ni warnings de hydration en `/games/1942/jugar`.
- [ ] `CLAUDE.md` y `references/implemented-games.md` listan el nuevo juego.

---

## Decisions

- **Sí:** motor nuevo desde cero con reglas inspiradas en el arcade; **No:** portar código externo (no existe en `references/`).
- **Sí:** todo dibujado con primitivas Canvas 2D y fondo offscreen; **No:** sprites ni imágenes (sin carga asíncrona, el loop arranca en `create`).
- **Sí:** `id` `1942` (nombre real del juego); identificadores TS `game1942Def`/`create1942` y clave `"1942"` entre comillas porque un identificador no puede empezar por dígito.
- **Sí:** 3 vidas y etapa como nivel (`showLevel: true`); **Sí:** stat `RIZOS`, el recurso defensivo central de esta variante.
- **Sí:** disparo manteniendo la tecla (ráfaga a 140 ms); **No:** obligar a machacar la tecla (incómodo con teclado) ni disparo automático (es la variante 02).
- **Sí:** POW solo de escuadrones rojos completos, fiel al original; **No:** drops aleatorios de enemigos normales.
- **Sí:** etapas de 60 s con jefe y bonus por porcentaje de derribos; **No:** las 32 etapas con escenarios distintos (alcance excesivo).
- **Sí:** el jefe escapa a los 40 s para que la etapa siempre termine; **No:** jefe obligatorio que bloquee la partida.
- **Sí:** reaparecer en la misma etapa sin reiniciarla; **No:** volver al inicio de la etapa (castigo excesivo para partidas cortas).
- **Sí:** valores de balance (velocidades, cadencias, HP, puntos, vida extra) fijados en este spec, ajustables solo editándolo.
- **Sí:** `cat` SHOOTER y color cyan (mar y cielo); **Sí:** `.cover-1942` nueva.
- **Sí:** canvas 480×640 vertical (3:4, como el monitor rotado del arcade).
- **No:** sonido, táctil, mouse, HiDPI, skins (specs/subagentes aparte).
- **Sí:** publicar al final (`published = false` hasta verificar).
- **Sí:** leaderboard reutiliza `scores`/`submitScore`; **No:** tablas o columnas nuevas.
- **No:** tests automatizados; verificación manual/Playwright.

---

## Risks

| Risk                                                                              | Mitigation                                                                                                                 |
| --------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| Muchas balas y enemigos bajan el rendimiento en móviles.                          | Tope de 16 balas del jugador; arrays compactados por frame (swap-remove); fondo de mar pre-renderizado offscreen.          |
| El `id` numérico rompe identificadores o el orden de claves de `ENGINES`.         | `game1942Def`/`create1942`; clave `"1942"` entre comillas; `hasEngine` usa `in` (el orden de enumeración no importa).      |
| El jefe nunca muere y la etapa no termina.                                        | Escape a los 40000 ms; condición de entrada del jefe basada en `stageMs ≥ 60000` y array de enemigos normales vacío.       |
| Emitir `onStat("loops")` u `onLives` por frame satura React.                      | Emitir solo en rizo, POW, muerte, vida extra e inicio/reinicio.                                                            |
| `dt` grande tras pausar o cambiar de pestaña teletransporta enemigos y balas.     | `lastTime` se reinicia al reanudar y tras blur; `dt` capado a 50 ms.                                                       |
| Flechas, WASD, `Z`, `X` o espacio interfieren con el input del modal.             | Ignorar `input/textarea/select`; `preventDefault` solo con juego activo y sin pausa.                                       |
| Tecla de movimiento o disparo "pegada" tras perder foco.                          | `blur` y `pause` vacían `keysDown`.                                                                                        |
| Escuadrón rojo con un avión fuera de pantalla bloquea el POW indefinidamente.     | Al salir del área se marca el escuadrón como roto (`left − 1` sin `killed`); el POW exige `killed = 5`.                    |
| Doble loop / listeners por StrictMode.                                            | `destroy` idempotente con bandera `destroyed`; criterio de aceptación.                                                     |
| Next 16 difiere del conocimiento previo.                                          | Paso 1 consulta `node_modules/next/dist/docs/`.                                                                            |

---

## What is **not** in this spec

- Controles táctiles, gamepad virtual, mouse y móvil; HiDPI.
- Skins (classic/neon/retro).
- Sonido y música.
- Etapas con escenarios distintos, portaaviones, power-up que derriba toda la pantalla y bonus por no usar rizos.
- HUD nativo de texto dentro del canvas y overlays de pausa/transición/game over.
- Selector de etapa, dificultad o modos alternativos.
- Cambios de esquema Supabase o del contrato de motores.
- Tests automatizados.

Cada uno, si llega, va en su propio spec.

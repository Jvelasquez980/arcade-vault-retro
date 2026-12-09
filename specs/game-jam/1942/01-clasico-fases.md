# SPEC GJ-1942-01 — Juego real: 1942 (variante: clásico por fases) (motor TS nuevo + canvas en React)

> **Status:** Propuesto
> **Depends on:** SPEC 05, SPEC 06, SPEC 07
> **Date:** 2026-12-09
> **Variant:** 01 de 2 — 1942 clásico fiel: 3 vidas, loops evasivos limitados, escuadrones rojos que sueltan POW, fases de 60 s que acaban con un jefe bombardero.
> **Objective:** Crear un motor TypeScript de 1942 dibujado con primitivas, registrado en `ENGINES`, publicado en el catálogo y con leaderboard en `/games/1942` y `/salon`.

---

## Por qué existe este spec

Variante 01 de 2 de la game jam de 1942. Recrea el shmup vertical de 1984: un caza P-38 sobre el océano dispara hacia arriba, esquiva con un **loop** (voltereta invulnerable, cupo limitado) y gana mejoras al derribar **escuadrones rojos completos** (POW). La partida se divide en **fases** de 60 s de scroll más un **jefe** (bombardero gigante) con tiempo de huida. Se distingue de la variante 02 (barra de energía que se agota sola, armas temporales, ataque especial que cuesta energía, multiplicador de cadena y jefes contrarreloj): aquí el reto es **conservar vidas y loops** y completar escuadrones, con progresión por fases.

**No hay código original que portar** ni assets: `references/started-games/` solo trae Asteroids, Tetris y Arkanoid, y `references/snake-assets/` es de Snake. El motor se escribe desde cero con el patrón `createX(canvas, events) → GameController` de SPEC 05/07 (referencia vigente: `lib/games/snake/engine.ts`) y se dibuja todo con formas, líneas y gradientes. No existe clase cover para este juego en `app/globals.css`; se crea `.cover-1942`.

Decisiones fijadas por el agente (no se reabren): `id` `1942`, título `1942`, `cat` `SHOOTER`, color `green`, `sort_order` **7** (siguiente libre; frogger = 5 y `missile-command` = 6 reservado en `specs/game-jam/missile-command/`), dificultad 3, tags `CLÁSICO` y `AVIONES`, 1 jugador, teclado. Canvas **480×640** (3:4, vertical). **3 vidas**, **nivel = fase** (`showLevel: true`), stat extra `LOOPS`. Sin sonido, sin imágenes. Como el `id` empieza por dígito, los identificadores TS usan el prefijo `shmup1942` (`shmup1942Def`, `createShmup1942`).

Reglas definidas por este spec: ver "Reglas del juego" en Data model. No se inventan reglas en implementación.

---

## Scope

**In:**

- Motor `lib/games/1942/engine.ts`: sin globals de módulo; exporta `shmup1942Def: GameEngineDef` con `createShmup1942(canvas, events) → GameController`.
- Módulo `lib/games/1942/phases.ts`: funciones puras de balance (`phaseConfig(fase) → { spawnMs, bulletSpeed, bossHp, bossBonus, mediumChance }`) y constantes (`W`, `H`, `PLAYER_SPEED`, `FIRE_MS`, `PHASE_MS`, `BOSS_ESCAPE_MS`, `POW_CYCLE`).
- Módulo `lib/games/1942/draw.ts`: `drawOcean`, `drawIsland`, `drawPlayer` (normal y en loop), `drawZero`, `drawRed`, `drawMedium`, `drawBoss`, `drawBullet`, `drawPow`, `drawExplosion` con primitivas Canvas 2D. Todos los colores salen de una constante `PALETTE` del motor (facilita el spec de skins posterior).
- Entrada `"1942"` en `lib/games/registry.ts` (clave entre comillas).
- Clase `.cover-1942` en `app/globals.css`: océano `linear-gradient(180deg,#0a2a4a,#06182e)` con `::before` de isla verde (radial `#2f6b3a`) y `::after` de silueta de avión con `clip-path` en `#d8e0ff`.
- Migración `add_game_1942`: `insert` en `games` (`published = false`), luego `update` a `true` al verificar.
- Canvas lógico **480×640**.
- HUD de React: puntaje, **3 vidas**, **nivel** (= fase) y stat extra `loops` ("LOOPS", `int`).
- Sin HUD nativo de texto en el canvas ni texto de transición entre fases (sin overlays).
- Controles: `←↑→↓` y `WASD` mueven el avión; `Espacio` o `J` disparan (mantener = autodisparo); `K` o `Shift` hacen el loop. `P` (pausa) la maneja React.
- Leaderboard: sin cambios de código; usa `submitScore` y `scores.game_id = '1942'`.
- Actualizar `CLAUDE.md` (lista de motores y specs) y `references/implemented-games.md` (fila `1942`).

**Out of scope (para specs futuras):**

- Controles táctiles / gamepad virtual (`touch` en el def; lo añade `mobile-porter`), HiDPI.
- Skins (`skins.ts`; lo añade `skin-designer`).
- Sonido y música.
- Aviones escolta laterales, aterrizaje en portaaviones, mapa con fases guionizadas una a una del arcade original.
- Selector de dificultad o modos.
- Cambios de esquema Supabase y del contrato `GameEvents`.
- Tests automatizados (no hay runner).

---

## Data model

Fila de catálogo:

    insert into public.games
      (id, title, short, long, cat, color, cover, players_min, players_max, controls, tags, difficulty, sort_order, published)
    values
      ('1942', '1942', 'Pilota el P-38 y derriba la flota enemiga.',
       'Vuela sobre el Pacífico con las flechas o WASD y dispara con Espacio. Pulsa K para hacer un loop invulnerable (tres por fase). Derriba los cinco aviones de cada escuadrón rojo para soltar un POW con mejoras y vence al bombardero gigante al final de cada fase antes de que escape. Tienes tres vidas.',
       'SHOOTER', 'green', 'cover-1942', 1, 1, '{keyboard}', '{CLÁSICO,AVIONES}', 3, 7, false);

Definición del motor:

    export const shmup1942Def: GameEngineDef = {
      width: 480, height: 640,
      initialLives: 3,
      showLevel: true,
      stats: [{ key: "loops", label: "LOOPS", color: "cyan", format: "int" }],
      create: createShmup1942,
    };

Estado interno (dentro de `createShmup1942`): `player { x, y, power: 1 | 2 | 3, loopMs, invulnMs, alive, respawnMs }`, `keysDown: Set<string>`, `fireHeld`, `fireCooldown`, `loops`, `lives`, `bullets: { x, y, vx, vy }[]` (jugador), `enemyBullets: { x, y, vx, vy }[]`, `enemies: { kind: "zero" | "red" | "medium", x, y, vx, vy, hp, t, pattern, squadId?, fired }[]`, `squads: Map<number, { alive, killed, total }>`, `boss { x, y, hp, maxHp, dir, burstMs, ringMs, escapeMs, entering } | null`, `pows: { x, y, type }[]`, `powIndex`, `explosions: { x, y, r, age }[]`, `islands: { x, y, r }[]`, `scrollY`, `fase`, `phase: "flight" | "boss" | "intermission"`, `phaseMs`, `spawnTimer`, `spawned`, `killed`, `score`, `nextLifeAt`, `paused`, `finished`, `lastTime`, `rafId`, `destroyed`.

Convenciones fijas (heredadas de SPEC 05):

- Eventos solo al cambiar el valor, nunca por frame: `onScore`, `onLives`, `onLevel` (fase), `onStat("loops", n)`. Al iniciar/reiniciar se emiten `onScore(0)`, `onLives(3)`, `onLevel(1)`, `onStat("loops", 3)`.
- `onStat("loops", 0)` oculta el stat en el HUD (contrato de `onStat`); es el comportamiento esperado sin loops.
- Game over: `onLives(0)` y luego `onGameOver(score)`; el motor deja de actualizar y de reaccionar a teclas. El último frame queda en el canvas.
- Se ignoran `keydown/keyup` con target `input/textarea/select`; `preventDefault` en flechas y `Espacio` solo con el juego activo y sin pausa. El loop ignora `e.repeat` (uno por pulsación); movimiento y disparo usan `keysDown`/`fireHeld` (continuos mientras se mantienen).
- Pausa/blur/destroy vacían `keysDown` y `fireHeld`; al reanudar se reinicia `lastTime`; `dt` capado a **50 ms**.
- `destroy()` idempotente y seguro en StrictMode; cancela rAF y listeners (`keydown`, `keyup`, `blur`). No hay recursos asíncronos: el loop arranca en `create`.
- Sin overlays de pausa, transición de fase ni game over dentro del canvas.

**Reglas del juego:**

- **Escenario:** océano con scroll vertical a **40 px/s** (franjas de oleaje y hasta 3 islas circulares de radio 30–70 px que bajan a la misma velocidad y reaparecen arriba con `x` aleatoria). Puramente decorativo.
- **Jugador:** P-38 de 32×24 px dibujado; hitbox círculo de **6 px** de radio en su centro. Empieza y reaparece en (240, 560). Velocidad **240 px/s** (diagonal × 0.7071). Limitado a `x ∈ [16, 464]`, `y ∈ [40, 620]`.
- **Disparo:** con `Espacio`/`J` mantenido se dispara cada **120 ms**; balas a **600 px/s** hacia arriba, radio 3, daño 1; máximo **30** balas del jugador en pantalla (si se alcanza, se omite esa ráfaga).
  - `power 1`: 2 balas paralelas en `x ± 5`.
  - `power 2`: 4 balas paralelas en `x ± 5` y `x ± 13`.
  - `power 3`: las 4 de `power 2` más 2 diagonales a ±12° desde `x ± 13`.
- **Loop:** `K`/`Shift` con `loops > 0` y sin loop activo: `loops − 1`, `onStat("loops", n)`, **700 ms** invulnerable (no colisiona con balas ni aviones) y sin poder disparar; el avión se dibuja escalando su ancho con `cos` para simular la voltereta. Al empezar cada fase y al reaparecer tras perder vida, `loops = 3`.
- **Vidas:** 3. Al ser alcanzado (bala enemiga o choque con avión/jefe, fuera de loop e invulnerabilidad): explosión, `onLives(lives)`, `power = 1`, se borran las balas enemigas, el avión reaparece a los **1000 ms** con **2000 ms** de invulnerabilidad (parpadeo). Vida extra a los **20000** puntos y luego cada **50000** (`nextLifeAt`), `onLives` al ganarla, máximo 5.
- **Fase `f`** (`phaseConfig`):
  - Vuelo de **60000 ms** (`phase = "flight"`); cada `spawnMs = max(500, 1400 − 100 × (f − 1))` ms aparece un grupo según pesos: 3 Zeros en picado (50 %), 4 Zeros en ondulación (30 %), 1 bombardero medio (20 %; en la fase 1, 10 % y el 10 % restante pasa a picado).
  - Escuadrones rojos fijos a los **15000** y **40000** ms del vuelo.
  - Velocidad de bala enemiga: `min(180 + 15 × (f − 1), 270)` px/s.
  - Tras el vuelo, se dejan de generar aviones y entra el jefe (`phase = "boss"`) cuando no quedan enemigos normales en pantalla (o 4000 ms después, lo que ocurra antes).
- **Enemigos** (radio de hitbox entre paréntesis):
  - **Zero picado** (10 px): 1 HP, **100** pts. Nace en `y = −20`, `x` aleatoria en `[40, 440]`, baja a 160 px/s y se desplaza en `x` hacia el jugador a 60 px/s mientras `y < player.y − 120`.
  - **Zero ondulación** (10 px): 1 HP, **100** pts. Grupo de 4 separados 40 px en vertical; `x = x0 + 80 × sin(2t)`, baja a 120 px/s.
  - Cada Zero dispara **una** bala apuntada al jugador con probabilidad **0.3** al cruzar `y = 160`.
  - **Escuadrón rojo** (10 px): 5 aviones rojos en fila separados 36 px, entran por un lateral (alterna izquierda/derecha) en `y = 120` a 180 px/s, bajan en zigzag de 80 px al cruzar `x = 240` y salen por el otro lado. 1 HP, **100** pts cada uno. Si se derriban los 5, el último suelta un POW en su posición y se suman **1000** pts de bonus.
  - **Bombardero medio** (rect 40×30): 6 HP, **500** pts. Baja a 60 px/s desde `y = −30`; dispara un abanico de 3 balas (−15°, 0°, +15° respecto al jugador) cada **1500 ms** mientras `y ∈ [0, 400]`. Al morir suelta un POW con probabilidad 0.25.
  - Los aviones que salen de la pantalla desaparecen sin puntos.
  - Chocar con un avión normal mata al jugador y destruye ese avión sin dar puntos.
- **Jefe (bombardero gigante):** rect de hitbox 120×50 (dibujo 140×80). Entra desde `y = −80` a 60 px/s hasta `y = 120`, luego se mueve en `x` a 50 px/s rebotando entre 100 y 380. HP `60 + 20 × (f − 1)`; no recibe daño mientras entra. Ataques: ráfaga de 5 balas apuntadas separadas 120 ms cada **2000 ms** y anillo de 12 balas cada **4000 ms**. Derribarlo da `5000 + 1000 × (f − 1)` pts. Si a los **45000 ms** de llegar a `y = 120` sigue vivo, sube a 80 px/s y escapa sin puntos. Chocar con él mata al jugador; él no recibe daño por choque.
- **POW:** caen a 60 px/s; se recogen si el centro del jugador está a ≤ **20 px** (también durante el loop). El tipo sigue el ciclo fijo `POW_CYCLE = ["W", "B", "W", "L"]` (`powIndex` global de la partida):
  - `W`: `power + 1` (máx. 3); si ya es 3, **1000** pts.
  - `B` (bomba): destruye todos los aviones normales en pantalla sumando sus puntos y borra las balas enemigas; al jefe le quita 10 HP.
  - `L`: `loops + 1` (máx. 5), `onStat("loops", n)`.
- **Fin de fase:** al derribar o escapar el jefe, se suma **1000** por cada loop sin usar y el bonus de derribo `floor(100 × killed / spawned) × 50` (máx. 5000; `killed`/`spawned` cuentan solo aviones normales de la fase). `phase = "intermission"` durante **2500 ms** (sin enemigos; el jugador se mueve y dispara), luego `fase + 1`, `onLevel(fase)`, `loops = 3`, `onStat("loops", 3)`.
- **Dibujo:** océano `#0a2a4a` → `#06182e`, oleaje `#1d4f7a`; islas `#2f6b3a` con orilla `#c9b56a`. Jugador `#d8e0ff` con cabina `#00f5ff`. Zeros `#3fbf6a`, escuadrón rojo `#ff3355`, bombardero medio `#5f7f3a`, jefe `#4a6a2a` con motores `#ffe600`. Balas del jugador `#ffe600`; enemigas `#ff2bd6` con núcleo blanco. POW: círculo `#ff3355` con letra blanca. Explosiones: gradiente radial blanco → `#ffe600` → transparente, radio 0 → 24 px en 400 ms (jefe: 80 px en 900 ms).

---

## Implementation plan

1. Leer `node_modules/next/dist/docs/01-app/` según `AGENTS.md` y `lib/games/snake/engine.ts` (patrón vigente). Crear `.cover-1942` en `app/globals.css`. Aplicar migración `add_game_1942` con `published = false` (`mcp__supabase__apply_migration`) y registrarla en la tabla de `references/production/prod-setup.md`. Verificar: `execute_sql` `select * from games where id = '1942'` muestra la fila; `npm run build`.
2. Crear `lib/games/1942/phases.ts`. Verificar: `npm run lint`; `phaseConfig(1)` da `spawnMs` 1400, bala 180 px/s, jefe 60 HP y 5000 pts; `phaseConfig(10)` da 500 ms, 270 px/s, 240 HP y 14000 pts.
3. Crear `lib/games/1942/draw.ts`. Verificar: `npm run lint`.
4. Crear `lib/games/1942/engine.ts` y exportar `shmup1942Def`. Verificar: `npm run lint` y `npm run build`.
5. Registrar `"1942"` en `lib/games/registry.ts`. Verificar: `/games/1942/jugar` carga el canvas (con `published = false` la ficha da 404; probar `/jugar`).
6. Verificación en navegador (Playwright o manual): mover y autodisparar, loop (invulnerable, sin disparo, LOOPS baja), completar un escuadrón rojo (POW + 1000), recoger `W`/`B`/`L`, perder una vida (power vuelve a 1, reaparición invulnerable), llegar al jefe, derribarlo y dejarlo escapar, bonus de fin de fase y paso a fase 2, perder las 3 vidas, pausa (botón y `P`), FIN, guardar puntaje, "JUGAR DE NUEVO", consola limpia.
7. `update games set published = true where id = '1942'`. Verificar: tarjeta en `/games` y home, ficha, puntaje en top 10 y pestaña en `/salon`. Borrar filas de prueba de `scores`; `get_advisors` sin advertencias nuevas.
8. Actualizar `CLAUDE.md` y `references/implemented-games.md`; `npm run lint` y `npm run build`.

---

## Acceptance criteria

- [ ] `npm run lint` y `npm run build` terminan sin errores.
- [ ] `games` contiene `1942` con `published = true` y los metadatos del spec (`sort_order` 7); `get_advisors` sin nuevas advertencias.
- [ ] La tarjeta (con `.cover-1942`), la ficha `/games/1942` y el home muestran el juego desde la BD (1 jugador, teclado, tags `CLÁSICO`/`AVIONES`, dificultad 3, color verde, categoría SHOOTER).
- [ ] `/games/1942/jugar` muestra el canvas vertical 3:4 sin desborde a 375 px y 1280 px.
- [ ] Flechas y `WASD` mueven el avión a 240 px/s dentro de `x ∈ [16, 464]`, `y ∈ [40, 620]`; las flechas y `Espacio` no hacen scroll.
- [ ] Mantener `Espacio` dispara cada 120 ms: 2 balas con power 1, 4 con power 2 y 6 con power 3.
- [ ] `K` hace un loop de 700 ms invulnerable y sin disparo; LOOPS baja de 3 a 0 y vuelve a 3 al reaparecer y al empezar fase; mantener `K` no encadena loops.
- [ ] Zero y avión rojo valen 100, bombardero medio 500; derribar los 5 rojos de un escuadrón suelta un POW y suma 1000.
- [ ] Los POW siguen el ciclo `W`, `B`, `W`, `L`: `W` sube el power (o da 1000 en power 3), `B` limpia la pantalla y quita 10 HP al jefe, `L` suma un loop (máx. 5).
- [ ] Ser alcanzado resta una vida, devuelve power a 1, borra las balas enemigas y reaparece en (240, 560) con 2000 ms de invulnerabilidad.
- [ ] A los 60 s de vuelo aparece el jefe con 60 HP en la fase 1; derribarlo da 5000; si pasan 45 s sin derribarlo escapa sin puntos.
- [ ] El fin de fase suma 1000 por loop sin usar más el bonus de derribo (máx. 5000); tras 2500 ms el nivel del HUD sube.
- [ ] Vida extra a 20000 y cada 50000 (máx. 5 vidas).
- [ ] Perder la última vida emite `onLives(0)` y luego `onGameOver` y abre el modal con el puntaje correcto.
- [ ] El HUD de React refleja puntaje, vidas, nivel (fase) y LOOPS; sin eventos por frame.
- [ ] Pausa (botón y `P`) congela aviones, balas, scroll, jefe y temporizadores; reanudar sin salto de tiempo.
- [ ] FIN y game over natural abren el modal con el puntaje correcto; teclear en el input (flechas, WASD, `J`, `K`, espacio) no mueve ni dispara.
- [ ] Guardar inserta en `scores` con `game_id = '1942'`, nombre y puntaje; sin doble guardado.
- [ ] El puntaje aparece en `/games/1942` (top 10) y en una pestaña de `/salon`, sin reiniciar el servidor.
- [ ] "JUGAR DE NUEVO" empieza limpio (puntaje 0, 3 vidas, fase 1, 3 loops, power 1, ciclo POW desde `W`, sin enemigos ni balas).
- [ ] Desmontar en juego cancela rAF y listeners; sin dos loops en StrictMode.
- [ ] Asteroids, Tetris, Arkanoid, Snake y Frogger sin regresión.
- [ ] Sin errores ni warnings de hydration en `/games/1942/jugar`.
- [ ] `CLAUDE.md` y `references/implemented-games.md` listan el nuevo juego.

---

## Decisions

- **Sí:** motor nuevo desde cero con reglas del arcade clásico; **No:** portar código externo (no existe en `references/`).
- **Sí:** todo dibujado con primitivas Canvas 2D; **No:** sprites ni imágenes (sin carga asíncrona, el loop arranca en `create`).
- **Sí:** `id` `1942` (como el original) con identificadores TS `shmup1942*`; **No:** un id con prefijo (`air-1942`) que se aleje del nombre conocido.
- **Sí:** canvas vertical 480×640 (los shmups verticales usan monitor girado).
- **Sí:** 3 vidas + loops como stat; el loop es la mecánica distintiva de 1942. **No:** barra de energía (es la variante 02).
- **Sí:** fases de 60 s con generación por pesos y escuadrones rojos fijos; **No:** guionizar las 32 fases del original (alcance excesivo para un motor).
- **Sí:** ciclo de POW determinista (`W`, `B`, `W`, `L`) para que el leaderboard sea justo; **No:** POW aleatorio.
- **Sí:** jefe con huida a los 45 s para que la partida no se estanque.
- **Sí:** `cat` SHOOTER y color verde (militar/islas; distingue de Asteroids, cyan); **Sí:** `.cover-1942` nueva.
- **Sí:** valores de balance (velocidades, cadencias, HP, puntos, bonus) fijados en este spec, ajustables solo editándolo.
- **No:** sonido, táctil, HiDPI, skins (specs/subagentes aparte).
- **Sí:** publicar al final (`published = false` hasta verificar).
- **Sí:** leaderboard reutiliza `scores`/`submitScore`; **No:** tablas o columnas nuevas.
- **No:** tests automatizados; verificación manual/Playwright.

---

## Risks

| Risk                                                                           | Mitigation                                                                                                            |
| ------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------- |
| Muchas balas y aviones a la vez bajan el rendimiento en móviles.               | Tope de 30 balas del jugador; arrays filtrados in-place al salir de pantalla; océano con gradiente cacheado por instancia. |
| `id` numérico: `1942Def` no es un identificador válido y la clave se reordena. | Identificadores `shmup1942*`; clave `"1942"` entre comillas en `ENGINES` (el orden de claves no importa, solo el lookup). |
| El escuadrón rojo se da por incompleto por un avión que sale de pantalla.      | `squads` lleva `killed`/`total`; el POW solo se suelta si `killed === 5`, salir de pantalla cuenta como no derribado. |
| Emitir `onStat("loops")` o `onLives` por frame satura React.                   | Emitir solo en loop, POW `L`, reaparición, inicio de fase y cambio de vidas.                                           |
| `dt` grande tras pausar o cambiar de pestaña teletransporta balas.             | `lastTime` se reinicia al reanudar y tras blur; `dt` capado a 50 ms.                                                   |
| Flechas, WASD, `J`/`K` o espacio interfieren con el input del modal.           | Ignorar `input/textarea/select`; `preventDefault` solo con juego activo y sin pausa.                                   |
| Disparo o dirección "pegados" tras perder foco.                                | `blur` y `pause` vacían `keysDown` y `fireHeld`.                                                                       |
| Doble loop / listeners por StrictMode.                                         | `destroy` idempotente con bandera `destroyed`; criterio de aceptación.                                                 |
| Next 16 difiere del conocimiento previo.                                       | Paso 1 consulta `node_modules/next/dist/docs/`.                                                                        |

---

## What is **not** in this spec

- Controles táctiles, gamepad virtual y móvil; HiDPI.
- Skins (classic/neon/retro).
- Sonido y música.
- Aviones escolta, portaaviones, fases guionizadas del original.
- HUD nativo de texto dentro del canvas y overlays de pausa/transición/game over.
- Selector de dificultad o modos alternativos.
- Cambios de esquema Supabase o del contrato de motores.
- Tests automatizados.

Cada uno, si llega, va en su propio spec.

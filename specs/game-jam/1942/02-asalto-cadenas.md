# SPEC GJ-1942-02 — Juego real: 1942 (variante: asalto continuo con cadenas) (motor TS nuevo + canvas en React)

> **Status:** Propuesto
> **Depends on:** SPEC 05, SPEC 06, SPEC 07
> **Date:** 2026-12-18
> **Variant:** 02 de 2 — 1942 moderno: disparo automático, modo preciso con `Shift`, blindaje de 5 puntos sin reaparición, armas de 5 niveles y bombas por drops, cadenas de multiplicador con roce de balas y amenaza creciente cada 30 s con jefe cada 90 s.
> **Objective:** Crear un motor TypeScript de 1942 dibujado con primitivas, registrado en `ENGINES`, publicado en el catálogo y con leaderboard en `/games/1942` y `/salon`.

---

## Por qué existe este spec

Variante 02 de 2 de la game jam de 1942. Reinterpreta el clásico como un shmup moderno de puntuación: el avión **dispara solo**, el jugador elige entre movimiento rápido con disparo abierto o **modo preciso** (`Shift`: lento y con disparo concentrado), sobrevive con un **blindaje de 5 puntos** (cada impacto resta 1 y baja el arma un nivel; no hay muerte ni reaparición) y puntúa encadenando derribos: la **cadena** sube el multiplicador hasta ×8 y el **roce** de balas enemigas la mantiene viva. No hay etapas: la **amenaza** sube cada 30 s y cada 90 s llega una **fortaleza volante** con patrones de balas en espiral. Se distingue de la variante 01 (disparo manual, rizos, 3 vidas con reaparición, POW solo de escuadrones rojos, etapas de 60 s con bonus de derribos): aquí el reto es **arriesgar cerca de las balas para mantener la cadena** con una dificultad continua.

**No hay código original que portar** ni assets: `references/started-games/` solo trae Asteroids, Tetris y Arkanoid, y `references/snake-assets/` es de Snake. El motor se escribe desde cero con el patrón `createX(canvas, events) → GameController` de SPEC 05/07 (referencia vigente: `lib/games/snake/engine.ts`) y se dibuja todo con formas, trazos y gradientes. No existe clase cover para este juego en `app/globals.css`; se crea `.cover-1942`.

Decisiones fijadas por el agente (no se reabren): `id` `1942`, título `1942`, `cat` `SHOOTER`, color `magenta`, `sort_order` **7** (siguiente libre; frogger = 5 implementado, missile-command = 6 propuesto en `specs/game-jam/missile-command/`), dificultad 4, tags `MODERNO` y `CADENAS`, 1 jugador, teclado. Canvas **400×600** (2:3, vertical). **Blindaje = vidas** (`initialLives: 5`), **nivel = amenaza** (`showLevel: true`), stats extra `CADENA`, `ARMA` y `BOMBAS`. Partida sin final (termina al agotar el blindaje). Sin sonido, sin imágenes.

Como el `id` empieza por dígito, los identificadores TS son `game1942Def` y `create1942` (un identificador JS no puede empezar por número); la clave de `ENGINES` va entre comillas (`"1942"`).

Reglas definidas por este spec: ver "Reglas del juego" en Data model. No se inventan reglas en implementación.

---

## Scope

**In:**

- Motor `lib/games/1942/engine.ts`: sin globals de módulo; exporta `game1942Def: GameEngineDef` con `create1942(canvas, events) → GameController`.
- Módulo `lib/games/1942/threat.ts`: funciones puras de balance (`threatConfig(T) → { spawnMs, zeroSpeed, bulletSpeed, weights }`, `bossHp(n)`, `chainMult(chain)`) y constantes (`W`, `H`, `THREAT_MS`, `BOSS_EVERY_MS`, `CHAIN_WINDOW_MS`, `GRAZE_R`).
- Módulo `lib/games/1942/weapons.ts`: función pura `shotPattern(level, focus) → { dx, angle }[]` con los 5 niveles de arma (tabla abajo).
- Módulo `lib/games/1942/draw.ts`: `drawSky` (dos capas de nubes con paralaje y estrellas), `drawPlayer` (incluye hitbox visible en modo preciso y parpadeo), `drawZero`, `drawGunship`, `drawHeavy`, `drawBoss`, `drawBullet`, `drawItem`, `drawBombWave`, `drawExplosion` con primitivas Canvas 2D. Todos los colores salen de una constante `PALETTE` del motor (facilita el spec de skins posterior).
- Entrada `"1942"` en `lib/games/registry.ts`.
- Clase `.cover-1942` en `app/globals.css`: cielo nocturno `radial-gradient(circle at 50% 30%, #2a0030, #0a0a18)`; `::after` silueta de avión magenta `#ff2bd6` centrada (dos `linear-gradient` en cruz: fuselaje vertical 8×40 px y ala horizontal 56×8 px); `::before` anillo de 8 puntos amarillos `#ffe600` alrededor (patrón de balas) con `radial-gradient`.
- Migración `add_game_1942`: `insert` en `games` (`published = false`), luego `update` a `true` al verificar. Registrar la migración en la tabla de `references/production/prod-setup.md`.
- Canvas lógico **400×600**.
- HUD de React: puntaje, **5 de blindaje** (vidas), **nivel** (= amenaza) y stats extra `chain` ("CADENA", `int`), `weapon` ("ARMA", `int`) y `bombs` ("BOMBAS", `int`).
- Sin HUD nativo de texto en el canvas ni overlays (la barra de vida del jefe se dibuja como parte del escenario: rectángulo de 240×6 px en `y = 10`).
- Controles: `←↑→↓` y `WASD` mueven el avión; `Shift` mantenido activa el modo preciso; `X` o `Espacio` lanzan una bomba. El disparo es automático. `P` (pausa) la maneja React.
- Leaderboard: sin cambios de código; usa `submitScore` y `scores.game_id = '1942'`.
- Actualizar `CLAUDE.md` (lista de motores y specs) y `references/implemented-games.md` (fila `1942`).

**Out of scope (para specs futuras):**

- Controles táctiles / gamepad virtual (`touch` en el def; lo añade `mobile-porter`), mouse, HiDPI.
- Skins (`skins.ts`; lo añade `skin-designer`).
- Sonido y música.
- Rizos, escoltas, medallas, armas alternativas (láser, misiles teledirigidos) y continúes.
- Etapas con escenario propio, selector de dificultad o modos.
- Cambios de esquema Supabase y del contrato `GameEvents`.
- Tests automatizados (no hay runner).

---

## Data model

Fila de catálogo:

    insert into public.games
      (id, title, short, long, cat, color, cover, players_min, players_max, controls, tags, difficulty, sort_order, published)
    values
      ('1942', '1942', 'Encadena derribos entre lluvias de balas.',
       'Tu caza dispara solo: muévete con las flechas o WASD y mantén Shift para volar en modo preciso con el disparo concentrado. Derriba enemigos seguidos para subir la cadena y el multiplicador hasta x8, y roza las balas para que no se corte. Recoge W para mejorar el arma, B para bombas (X o Espacio) y + para reparar el blindaje. La amenaza crece cada 30 segundos y cada 90 llega una fortaleza volante; la partida termina cuando tu blindaje llega a cero.',
       'SHOOTER', 'magenta', 'cover-1942', 1, 1, '{keyboard}', '{MODERNO,CADENAS}', 4, 7, false);

Definición del motor:

    export const game1942Def: GameEngineDef = {
      width: 400, height: 600,
      initialLives: 5,
      showLevel: true,
      stats: [
        { key: "chain", label: "CADENA", color: "magenta", format: "int" },
        { key: "weapon", label: "ARMA", color: "yellow", format: "int" },
        { key: "bombs", label: "BOMBAS", color: "cyan", format: "int" },
      ],
      create: create1942,
    };

Estado interno (dentro de `create1942`): `player { x, y, invulnMs, fireCd }`, `keysDown: Set<string>` (movimiento y `Shift`), `focus` (derivado de `Shift`), `armor`, `weapon` (1–5), `bombs` (0–3), `bombMs`, `pBullets: { x, y, vx, vy }[]`, `eBullets: { x, y, vx, vy, grazed }[]`, `enemies: { kind: "zero" | "gunship" | "heavy", x, y, hp, t, pattern, startX, targetY, hoverMs, fireCd, fired }[]`, `items: { kind: "W" | "B" | "+", x, y }[]`, `boss { x, y, hp, maxHp, phase: "enter" | "fight" | "leave", t, spiralAngle, spiralCd, fanCd, aliveMs } | null`, `bossCount`, `explosions: { x, y, r, age }[]`, `threat`, `threatMs`, `playMs` (tiempo sin jefe acumulado), `spawnCd`, `chain`, `chainMs`, `cloudOffsets: [number, number]`, `score`, `paused`, `finished`, `lastTime`, `rafId`, `destroyed`.

Convenciones fijas (heredadas de SPEC 05):

- Eventos solo al cambiar el valor, nunca por frame: `onScore`, `onLives` (blindaje), `onLevel` (amenaza), `onStat("chain" | "weapon" | "bombs", n)`. Al iniciar/reiniciar se emiten `onScore(0)`, `onLives(5)`, `onLevel(1)`, `onStat("chain", 0)`, `onStat("weapon", 1)`, `onStat("bombs", 2)`.
- `onStat(key, 0)` oculta el stat en el HUD (contrato de `onStat`); es el comportamiento esperado con cadena 0 o sin bombas.
- Game over: `onLives(0)` y luego `onGameOver(score)`; el motor deja de actualizar y de reaccionar a teclas. El último frame queda en el canvas.
- Se ignoran `keydown/keyup` con target `input/textarea/select`; `preventDefault` en flechas y `Espacio` solo con el juego activo y sin pausa. `X`/`Espacio` ignoran `e.repeat` (una bomba por pulsación); movimiento y `Shift` usan `keysDown`.
- Pausa/blur/destroy vacían `keysDown` (sale del modo preciso); al reanudar se reinicia `lastTime`; `dt` capado a **50 ms**.
- `destroy()` idempotente y seguro en StrictMode; cancela rAF y listeners (`keydown`, `keyup`, `blur`). No hay recursos asíncronos: el loop arranca en `create`.
- Sin overlays de pausa, aviso de jefe ni game over dentro del canvas.

**Reglas del juego:**

- **Escenario:** cielo `#0a0a18` con estrellas fijas y dos capas de nubes (elipses translúcidas `#2a1a40` al 40 % y `#3a2050` al 60 %) generadas una vez por instancia en canvas offscreen de 400×1200, desplazadas hacia abajo a **40 px/s** y **90 px/s** (en bucle).
- **Jugador:** caza de 28×28 px dibujado; hitbox círculo de **radio 3** centrado (en modo preciso se dibuja el punto del hitbox en blanco). Empieza en (200, 520). Velocidad **260 px/s** normal y **120 px/s** en modo preciso; en diagonal cada eje × 0.7071. Limitado a `x ∈ [14, 386]`, `y ∈ [40, 586]`.
- **Disparo automático:** mientras la partida está activa sale una ráfaga cada **120 ms** según `shotPattern(weapon, focus)`. Balas de 3×12 px a **800 px/s**, daño 1. Máximo **80** balas del jugador en pantalla (si se alcanza, la ráfaga no sale).
- **Niveles de arma** (`dx` desplazamiento horizontal en px, ángulo respecto a la vertical; en modo preciso todos los ángulos pasan a 0° y los `dx` se reducen a la mitad):

  | Nivel | Balas por ráfaga                                       |
  | ----- | ------------------------------------------------------ |
  | 1     | `dx 0`                                                 |
  | 2     | `dx −6`, `dx +6`                                       |
  | 3     | `dx 0`, `dx −8 @ −10°`, `dx +8 @ +10°`                 |
  | 4     | `dx −6`, `dx 0`, `dx +6`, `dx −10 @ −15°`, `dx +10 @ +15°` |
  | 5     | `dx −14`, `dx −6`, `dx +6`, `dx +14`, `dx −10 @ −20°`, `dx +10 @ +20°`, `dx 0 @ 0°` (7 balas) |

- **Bomba (`X`/`Espacio`):** si `bombs > 0` y no hay bomba activa: `bombs − 1`, `onStat("bombs", n)`; elimina todas las balas enemigas (cada una **+10** puntos, sin multiplicador), inflige **40** de daño a cada enemigo en pantalla y al jefe (si no está en fase `enter`), y da **1500 ms** de invulnerabilidad. Se dibuja un anillo blanco que crece de 0 a 360 px en 500 ms. Empiezas con **2** bombas; máximo **3**.
- **Amenaza `T`** (`threatConfig`): empieza en 1 y sube **+1 cada 30000 ms** de `threatMs` (`onLevel(T)`); `threatMs` no avanza mientras hay jefe.
  - `spawnMs = max(350, 1000 − 60 × (T − 1))`: intervalo entre apariciones; la primera a los 1000 ms.
  - `zeroSpeed = min(200 + 10 × (T − 1), 400)` px/s.
  - `bulletSpeed = min(150 + 12 × (T − 1), 300)` px/s.
  - Pesos de aparición: `T = 1` → zero 100 %; `T ∈ [2, 3]` → zero 75 %, gunship 25 %; `T ≥ 4` → zero 60 %, gunship 28 %, heavy 12 %.
- **Enemigos:**
  - **Zero** (`#3fbf5a`, 22×18, hitbox radio 10): cada aparición es un grupo de **3** en V (`x0` aleatorio en `[50, 350]`, laterales en `x0 ± 36` y 30 px más arriba). Baja a `zeroSpeed`; patrón al azar por grupo: recto (50 %) o senoidal `x = startX + 60 × sin(2π × t / 1.5)` (50 %). HP 1, **100** puntos. Desde `T ≥ 3` cada Zero dispara 1 bala apuntada con probabilidad 0.25 al cruzar `y = 150`.
  - **Gunship** (`#c08a2a`, 40×32, hitbox radio 18): entra desde arriba a 160 px/s hasta `targetY` aleatorio en `[80, 200]`, permanece **3000 ms** disparando un anillo de **8** balas cada **1200 ms** (el anillo alterna un giro de 22.5°), luego baja a 120 px/s. HP `6 + T`, **400** puntos.
  - **Heavy** (`#7a8a9a`, 64×48, hitbox radio 30): baja recto a 50 px/s; cada **1000 ms** dispara 3 balas apuntadas al jugador (−12°, 0°, +12°). HP `20 + 4 × T`, **1200** puntos.
  - Enemigos que salen por abajo (`y > 660`) se eliminan sin puntos ni efecto en la cadena.
- **Balas enemigas:** círculos de radio 4 (`#ffe600` con núcleo blanco) a `bulletSpeed`, dirección fija al disparar. Se eliminan al salir del canvas.
- **Jefe "fortaleza volante"** (`#5a5a6a` con detalles `#ff2bd6`, 200×90): llega cada vez que `playMs` alcanza un múltiplo de **90000** (`BOSS_EVERY_MS`). Dejan de aparecer enemigos normales (los presentes siguen). Entra desde `y = −100` a **60 px/s** hasta `y = 120` (invulnerable en `enter`); luego `x = 200 + 100 × sin(π × t / 4)`. Hitbox: 3 círculos de radio 35 en `x − 60`, `x`, `x + 60`. HP `bossHp(n) = 400 + 200 × (n − 1)` (n = número de jefe). Ataques: espiral de 2 brazos opuestos, 1 bala por brazo cada **80 ms**, ángulo que gira **140°/s**, a `0.8 × bulletSpeed`; con HP ≤ 50 % añade un abanico apuntado de **5** balas (−20°, −10°, 0°, 10°, 20°) cada **1200 ms**. Derribarlo: **5000 × n** puntos (sin multiplicador), cuenta como derribo para la cadena, suelta un `W` y un `+` y elimina todas las balas enemigas. Si sigue vivo **45000 ms** tras entrar, se retira hacia arriba a 120 px/s sin puntos. Al terminar (derribo o retirada) se reanudan `playMs`, `threatMs` y las apariciones.
- **Cadena y multiplicador:** derribar un enemigo con `chainMs > 0` hace `chain + 1`; si no, `chain = 1`. Cada derribo pone `chainMs = 1200` (`CHAIN_WINDOW_MS`), que baja con el tiempo; al llegar a 0 → `chain = 0`. `mult = min(1 + floor(chain / 8), 8)` (cadena 0–7 ×1, 8–15 ×2, …, 56+ ×8). Puntos de cada enemigo normal = base × `mult` (con el `mult` resultante tras sumar el derribo). `onStat("chain", chain)` en cada cambio.
- **Roce:** la primera vez que una bala enemiga pasa con su centro a ≤ **14 px** (`GRAZE_R`) del centro del jugador sin impactarlo (`grazed = false` → `true`): **+5 × mult** puntos y, si `chain > 0`, `chainMs = 1200` (no incrementa la cadena). Sin roce durante invulnerabilidad.
- **Items** (cuadrado de 16 px con la letra en trazos; `W` `#ffe600`, `B` `#00f5ff`, `+` `#ff2bd6`): caen a **90 px/s**, se recogen a ≤ 18 px del jugador y desaparecen al salir por abajo. Drops al derribar: Zero 3 % `W`; Gunship 25 % (de ese 25 %: `W` 60 %, `B` 20 %, `+` 20 %); Heavy 100 % (`W` 50 %, `B` 25 %, `+` 25 %).
  - `W`: `weapon + 1` (máx. 5; al máximo **+2000** puntos), `onStat("weapon", n)`.
  - `B`: `bombs + 1` (máx. 3; al máximo **+1000**), `onStat("bombs", n)`.
  - `+`: `armor + 1` (máx. 5; al máximo **+1000**), `onLives(armor)`.
- **Impacto:** bala enemiga dentro del hitbox o choque de hitbox con un enemigo/jefe fuera de invulnerabilidad → `armor − 1`, `onLives(armor)`; `weapon − 1` (mín. 1, `onStat` si cambia); `chain = 0` y `chainMs = 0` (`onStat("chain", 0)`); se eliminan las balas enemigas a ≤ **120 px** del jugador; **1500 ms** de invulnerabilidad (parpadeo cada 100 ms). Un enemigo normal que choca recibe 10 de daño. No hay muerte ni reaparición: el avión sigue en su sitio. Si `armor = 0` → `onLives(0)` y `onGameOver(score)`.
- **Explosiones:** círculo con gradiente radial blanco → `#ffe600` → `#ff2bd6`, radio 0 → 18 px (70 px las del jefe, 3 escalonadas cada 150 ms) en 400 ms y desvanecido; solo decorativas.
- **Dibujo del jugador:** fuselaje `#e0e0f0`, alas `#ff2bd6` con borde brillante (`shadowBlur` 8 solo en el jugador); balas del jugador `#ffffff` con borde `#ff2bd6`; en modo preciso las balas se dibujan `#00f5ff`.

---

## Implementation plan

1. Leer `node_modules/next/dist/docs/01-app/` según `AGENTS.md` y `lib/games/snake/engine.ts` (patrón vigente, fondo offscreen). Crear `.cover-1942` en `app/globals.css`. Aplicar migración `add_game_1942` con `published = false` (`mcp__supabase__apply_migration`) y registrarla en `references/production/prod-setup.md`. Verificar: `execute_sql` `select * from games where id = '1942'` muestra la fila; `npm run build`.
2. Crear `lib/games/1942/threat.ts` y `lib/games/1942/weapons.ts`. Verificar: `npm run lint`; `threatConfig(1)` da `spawnMs` 1000, `zeroSpeed` 200, `bulletSpeed` 150; `threatConfig(12)` da 350, 310, 282; `threatConfig(14)` da `bulletSpeed` 300; `chainMult(7) = 1`, `chainMult(8) = 2`, `chainMult(100) = 8`; `shotPattern(5, false)` devuelve 7 balas y `shotPattern(3, true)` 3 balas con ángulo 0.
3. Crear `lib/games/1942/draw.ts`. Verificar: `npm run lint`.
4. Crear `lib/games/1942/engine.ts` y exportar `game1942Def`. Verificar: `npm run lint` y `npm run build`.
5. Registrar `"1942"` en `lib/games/registry.ts`. Verificar: `/games/1942/jugar` carga el canvas (con `published = false` la ficha da 404; probar `/jugar`).
6. Verificación en navegador (Playwright o manual): disparo automático, modo preciso (`Shift`: lento, balas rectas, hitbox visible), encadenar derribos hasta ×2, rozar balas, dejar caducar la cadena, recoger `W`/`B`/`+`, lanzar bomba, recibir impactos (blindaje y arma bajan), ver subir la amenaza a los 30 s, enfrentar al jefe a los 90 s (espiral, abanico bajo 50 %, derribo o retirada a los 45 s), agotar el blindaje, pausa (botón y `P`), FIN, guardar puntaje, "JUGAR DE NUEVO", consola limpia.
7. `update games set published = true where id = '1942'` (registrar también en `prod-setup.md`). Verificar: tarjeta en `/games` y home, ficha, puntaje en top 10 y pestaña en `/salon`. Borrar filas de prueba de `scores`; `get_advisors` sin advertencias nuevas.
8. Actualizar `CLAUDE.md` y `references/implemented-games.md`; `npm run lint` y `npm run build`.

---

## Acceptance criteria

- [ ] `npm run lint` y `npm run build` terminan sin errores.
- [ ] `games` contiene `1942` con `published = true` y los metadatos del spec (`sort_order` 7); `get_advisors` sin nuevas advertencias.
- [ ] La tarjeta (con `.cover-1942`), la ficha `/games/1942` y el home muestran el juego desde la BD (1 jugador, teclado, tags `MODERNO`/`CADENAS`, dificultad 4, color magenta, categoría SHOOTER).
- [ ] `/games/1942/jugar` muestra el canvas 2:3 sin desborde a 375 px y 1280 px.
- [ ] Flechas y `WASD` mueven el avión a 260 px/s (120 px/s con `Shift`) sin salir de `x ∈ [14, 386]`, `y ∈ [40, 586]`; flechas y `Espacio` no hacen scroll.
- [ ] El avión dispara solo cada 120 ms; con `Shift` todas las balas salen rectas y más juntas y se ve el hitbox; soltar `Shift` restaura el patrón abierto.
- [ ] Los niveles de arma 1–5 disparan 1, 2, 3, 5 y 7 balas por ráfaga; `W` al nivel 5 da 2000 puntos.
- [ ] Un Zero da 100, un Gunship 400 y un Heavy 1200 puntos × multiplicador; el jefe n da 5000 × n sin multiplicador.
- [ ] Derribos separados por menos de 1200 ms suben CADENA; a los 8 derribos encadenados el multiplicador pasa a ×2; sin derribos en 1200 ms la cadena vuelve a 0 y el stat se oculta.
- [ ] Rozar una bala (≤ 14 px sin impacto) suma 5 × mult una sola vez por bala y renueva la ventana de cadena.
- [ ] La bomba borra todas las balas enemigas (+10 cada una), quita 40 HP a los enemigos en pantalla, da 1500 ms de invulnerabilidad y baja BOMBAS; con 0 bombas no hace nada; mantener la tecla no encadena bombas.
- [ ] Un impacto resta 1 de blindaje (HUD de vidas), baja el arma un nivel (mín. 1), corta la cadena, limpia balas a ≤ 120 px y da 1500 ms de invulnerabilidad; el avión no reaparece en otro sitio.
- [ ] El ítem `+` sube el blindaje hasta 5; `B` sube BOMBAS hasta 3; al máximo dan 1000 puntos.
- [ ] La amenaza (nivel del HUD) sube cada 30 s de juego sin jefe; con amenaza ≥ 2 aparecen Gunships y con ≥ 4 Heavies.
- [ ] A los 90 s de juego sin jefe aparece la fortaleza (400 HP la primera, 600 la segunda), con espiral desde el inicio y abanico apuntado bajo 50 % de HP; se retira sin puntos a los 45 s.
- [ ] Llegar a blindaje 0 emite `onLives(0)` y luego `onGameOver` y abre el modal con el puntaje correcto.
- [ ] El HUD de React refleja puntaje, blindaje (5 al empezar), nivel (amenaza), CADENA, ARMA (1) y BOMBAS (2); sin eventos por frame.
- [ ] Pausa (botón y `P`) congela enemigos, balas, jefe, cadena, temporizadores de amenaza y fondo; reanudar sin salto de tiempo ni pérdida de cadena.
- [ ] FIN y game over natural abren el modal con el puntaje correcto; teclear en el input (flechas, WASD, `X`, `Shift`, espacio) no mueve ni lanza bombas.
- [ ] Guardar inserta en `scores` con `game_id = '1942'`, nombre y puntaje; sin doble guardado.
- [ ] El puntaje aparece en `/games/1942` (top 10) y en una pestaña de `/salon`, sin reiniciar el servidor.
- [ ] "JUGAR DE NUEVO" empieza limpio (puntaje 0, blindaje 5, amenaza 1, cadena 0, arma 1, 2 bombas, sin enemigos, balas, ítems ni jefe, avión en (200, 520)).
- [ ] Desmontar en juego cancela rAF y listeners; sin dos loops en StrictMode.
- [ ] Asteroids, Tetris, Arkanoid, Snake y Frogger sin regresión.
- [ ] Sin errores ni warnings de hydration en `/games/1942/jugar`.
- [ ] `CLAUDE.md` y `references/implemented-games.md` listan el nuevo juego.

---

## Decisions

- **Sí:** motor nuevo desde cero con reglas de shmup moderno; **No:** portar código externo (no existe en `references/`).
- **Sí:** todo dibujado con primitivas Canvas 2D y fondo offscreen; **No:** sprites ni imágenes (sin carga asíncrona, el loop arranca en `create`).
- **Sí:** `id` `1942` (nombre real del juego); identificadores TS `game1942Def`/`create1942` y clave `"1942"` entre comillas porque un identificador no puede empezar por dígito.
- **Sí:** disparo automático y modo preciso con `Shift`; la decisión del jugador es dónde estar, no cuándo disparar. **No:** tecla de disparo (es la variante 01).
- **Sí:** blindaje de 5 como vidas (`initialLives: 5`) sin reaparición; reutiliza el HUD y respeta `onLives(0)` → `onGameOver`. **No:** rizos ni vidas con respawn.
- **Sí:** cadena con multiplicador hasta ×8 y roce de balas; es el eje de puntuación competitiva de esta variante. **Sí:** stats `CADENA`, `ARMA`, `BOMBAS`.
- **Sí:** amenaza continua cada 30 s como nivel y jefe cada 90 s; **No:** etapas cerradas ni bonus de fin de etapa.
- **Sí:** bajar un nivel de arma por impacto (castigo moderado sin muerte); **No:** perder el arma entera.
- **Sí:** el jefe se retira a los 45 s para que el flujo siempre avance; **No:** jefe obligatorio que bloquee la partida.
- **Sí:** valores de balance (velocidades, cadencias, HP, puntos, drops, ventana de cadena) fijados en este spec, ajustables solo editándolo.
- **Sí:** `cat` SHOOTER y color magenta (estética neón; distingue de Asteroids, cyan); **Sí:** `.cover-1942` nueva.
- **Sí:** canvas 400×600 vertical (2:3).
- **No:** sonido, táctil, mouse, HiDPI, skins (specs/subagentes aparte).
- **Sí:** publicar al final (`published = false` hasta verificar).
- **Sí:** leaderboard reutiliza `scores`/`submitScore`; **No:** tablas o columnas nuevas.
- **No:** tests automatizados; verificación manual/Playwright.

---

## Risks

| Risk                                                                                  | Mitigation                                                                                                                       |
| ------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| Espiral del jefe + arma 5 generan cientos de objetos y bajan el rendimiento.          | Tope de 80 balas del jugador; arrays compactados por frame (swap-remove); `shadowBlur` solo en el jugador; fondo offscreen.      |
| `onStat("chain")` cambia muy a menudo y satura React.                                 | Se emite solo en derribo, caducidad e impacto (nunca por frame); como máximo unas pocas veces por segundo.                      |
| Puntuación desbocada con ×8 sostenido supera el límite de `scores` (10 000 000).      | Balance fijado (bases 100–1200); verificar en paso 6 que una partida larga queda muy por debajo; ajustar solo editando el spec.  |
| El `id` numérico rompe identificadores o el orden de claves de `ENGINES`.             | `game1942Def`/`create1942`; clave `"1942"` entre comillas; `hasEngine` usa `in` (el orden de enumeración no importa).            |
| `Shift` "pegado" o modo preciso activo tras perder foco o al escribir en el modal.    | `blur` y `pause` vacían `keysDown`; teclas ignoradas en `input/textarea/select`.                                                 |
| `dt` grande tras pausar o cambiar de pestaña teletransporta balas o caduca la cadena. | `lastTime` se reinicia al reanudar y tras blur; `dt` capado a 50 ms; `chainMs` solo avanza con el loop activo.                   |
| Flechas, WASD, `X` o espacio interfieren con el input del modal.                      | Ignorar `input/textarea/select`; `preventDefault` solo con juego activo y sin pausa.                                             |
| Hitbox de 3 px se percibe injusto o invisible.                                        | Punto blanco del hitbox visible en modo preciso; colisión círculo-círculo exacta con radio de bala 4.                            |
| Doble loop / listeners por StrictMode.                                                | `destroy` idempotente con bandera `destroyed`; criterio de aceptación.                                                           |
| Next 16 difiere del conocimiento previo.                                              | Paso 1 consulta `node_modules/next/dist/docs/`.                                                                                  |

---

## What is **not** in this spec

- Controles táctiles, gamepad virtual, mouse y móvil; HiDPI.
- Skins (classic/neon/retro).
- Sonido y música.
- Rizos, escoltas, medallas, armas alternativas y continúes.
- Etapas con escenario propio, selector de dificultad o modos alternativos.
- HUD nativo de texto dentro del canvas y overlays de pausa/aviso de jefe/game over.
- Cambios de esquema Supabase o del contrato de motores.
- Tests automatizados.

Cada uno, si llega, va en su propio spec.

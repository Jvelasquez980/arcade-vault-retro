# SPEC GJ-centipede-01 — Juego real: CENTIPEDE (variante: clásico por oleadas) (motor TS nuevo + canvas en React)

> **Status:** Propuesto
> **Depends on:** SPEC 05, SPEC 06, SPEC 07
> **Date:** 2026-12-21
> **Variant:** 01 de 2 — Centipede clásico fiel: un solo disparo en pantalla, ciempiés de 12 segmentos que se parte al dispararle, hongos de 4 golpes, araña y pulga, oleadas con cabezas sueltas y vida extra cada 12000 puntos.
> **Objective:** Crear un motor TypeScript de Centipede dibujado con primitivas, registrado en `ENGINES`, publicado en el catálogo y con leaderboard en `/games/centipede` y `/salon`.

---

## Por qué existe este spec

Variante 01 de 2 de la game jam de Centipede. Recrea el arcade de 1981: el jugador mueve un cañón en la franja inferior y dispara **una sola bala a la vez** contra un ciempiés que baja zigzagueando entre hongos; cada segmento abatido se convierte en hongo y parte al ciempiés en dos. La partida se organiza en **oleadas** (al limpiar el ciempiés llega otro con más cabezas sueltas) y al morir el campo de hongos se repara. Se distingue de la variante 02 (flujo continuo sin oleadas, ráfaga con sobrecalentamiento, combo multiplicador, power-ups y respawn sin reinicio): aquí el reto es la **precisión de una bala** y gestionar el campo de hongos, con ritmo por oleadas.

**No hay código original que portar** ni assets: `references/started-games/` solo trae Asteroids, Tetris y Arkanoid, y `references/snake-assets/` es de Snake. El motor se escribe desde cero con el patrón `createX(canvas, events) → GameController` de SPEC 05/07 (referencia vigente: `lib/games/snake/engine.ts`) y se dibuja todo con formas y gradientes. No existe clase cover para este juego en `app/globals.css`; se crea `.cover-centipede`.

Decisiones fijadas por el agente (no se reabren): `id` `centipede`, título `CENTIPEDE`, `cat` `SHOOTER`, color `green`, `sort_order` **7** (siguiente libre; frogger = 5 y `missile-command` tiene reservado el 6 en sus specs propuestos), dificultad 3, tags `CLÁSICO` y `CIEMPIÉS`, 1 jugador, teclado. Canvas **480×560** (rejilla de **24 columnas × 28 filas de 20 px**). **3 vidas** (`initialLives: 3`), **nivel = oleada** (`showLevel: true`), sin stats extra. Sin sonido, sin imágenes. El escorpión del original queda fuera.

Reglas definidas por este spec: ver "Reglas del juego" en Data model. No se inventan reglas en implementación.

---

## Scope

**In:**

- Motor `lib/games/centipede/engine.ts`: sin globals de módulo; exporta `centipedeDef: GameEngineDef` con `createCentipede(canvas, events) → GameController`.
- Módulo `lib/games/centipede/rules.ts`: constantes (`COLS`, `ROWS`, `CELL`, `PLAYER_TOP_ROW`, puntos, velocidades) y funciones puras `waveConfig(wave) → { heads, chainLen, stepMs }` y `stepChain(chain, mushrooms) → chain` (movimiento de rejilla de un ciempiés).
- Módulo `lib/games/centipede/draw.ts`: `drawField`, `drawMushroom` (según golpes restantes), `drawSegment` (cabeza/cuerpo), `drawPlayer`, `drawBullet`, `drawSpider`, `drawFlea`, `drawBurst` con primitivas Canvas 2D. Todos los colores salen de una constante `PALETTE` del motor (facilita el spec de skins posterior).
- Entrada `centipede` en `lib/games/registry.ts`.
- Clase `.cover-centipede` en `app/globals.css`: fondo `linear-gradient(180deg,#002a14,#0a0a18)`, `::before` con hongos (semicírculos radiales verde/magenta repetidos) y `::after` con una fila de círculos verdes encadenados (el ciempiés).
- Migración `add_game_centipede`: `insert` en `games` (`published = false`), luego `update` a `true` al verificar.
- Canvas lógico **480×560**.
- HUD de React: puntaje, **3 vidas**, **nivel** (= oleada). Sin stats extra.
- Sin HUD nativo de texto en el canvas; sin overlays.
- Controles: `←↑→↓` y `WASD` mueven el cañón; `Espacio` dispara (mantenerlo dispara en cuanto la bala anterior desaparece). `P` (pausa) la maneja React.
- Leaderboard: sin cambios de código; usa `submitScore` y `scores.game_id = 'centipede'`.
- Actualizar `CLAUDE.md` (lista de motores y specs) y `references/implemented-games.md` (fila `centipede`).

**Out of scope (para specs futuras):**

- Controles táctiles / gamepad virtual (`touch` en el def; lo añade `mobile-porter`), mouse/trackball, HiDPI.
- Skins (`skins.ts`; lo añade `skin-designer`).
- Sonido y música.
- Escorpión y hongos envenenados; cabezas extra que entran por los lados al llegar al fondo.
- Selector de dificultad o modos.
- Cambios de esquema Supabase y del contrato `GameEvents`.
- Tests automatizados (no hay runner).

---

## Data model

Fila de catálogo:

    insert into public.games
      (id, title, short, long, cat, color, cover, players_min, players_max, controls, tags, difficulty, sort_order, published)
    values
      ('centipede', 'CENTIPEDE', 'Frena al ciempiés entre los hongos.',
       'Mueve tu cañón con las flechas o WASD por la franja inferior y dispara con Espacio: solo hay una bala en pantalla. El ciempiés baja zigzagueando y rebota en cada hongo; cada segmento abatido se vuelve hongo y lo parte en dos. Cuidado con la araña y la pulga. Tienes 3 vidas y una extra cada 12000 puntos.',
       'SHOOTER', 'green', 'cover-centipede', 1, 1, '{keyboard}', '{CLÁSICO,CIEMPIÉS}', 3, 7, false);

Definición del motor:

    export const centipedeDef: GameEngineDef = {
      width: 480, height: 560,
      initialLives: 3,
      showLevel: true,
      create: createCentipede,
    };

Estado interno (dentro de `createCentipede`): `player { x, y }` (centro, px), `keysDown: Set<string>`, `fireHeld`, `bullet { x, y } | null`, `mushrooms: Map<number, number>` (clave `row * COLS + col` → golpes restantes 1–4), `chains: { segs: { col, row }[], dirX: 1 | -1, dirY: 1 | -1, inZone: boolean }[]` (`segs[0]` = cabeza), `stepMs`, `stepAcc`, `spider { x, y, vx, vy, turnMs } | null`, `spiderTimer`, `flea { col, y, speed, hits, lastRow } | null`, `fleaTimer`, `bursts: { x, y, age }[]`, `wave`, `waveDelayMs`, `phase: "play" | "dying" | "waveStart"`, `phaseMs`, `lives`, `score`, `nextLifeAt`, `paused`, `finished`, `lastTime`, `rafId`, `destroyed`.

Convenciones fijas (heredadas de SPEC 05):

- Eventos solo al cambiar el valor, nunca por frame: `onScore`, `onLives`, `onLevel`. Al iniciar/reiniciar se emiten `onScore(0)`, `onLives(3)`, `onLevel(1)`.
- Game over: `onLives(0)` y luego `onGameOver(score)`; el motor deja de actualizar y de reaccionar a teclas. El último frame queda en el canvas.
- Se ignoran `keydown/keyup` con target `input/textarea/select`; `preventDefault` en flechas y `Espacio` solo con el juego activo y sin pausa. Movimiento por `keysDown` (continuo mientras se mantiene); `Espacio` por `fireHeld`.
- Pausa/blur/destroy vacían `keysDown` y `fireHeld`; al reanudar se reinicia `lastTime` y `stepAcc = 0`; `dt` capado a **50 ms**.
- `destroy()` idempotente y seguro en StrictMode; cancela rAF y listeners (`keydown`, `keyup`, `blur`). No hay recursos asíncronos: el loop arranca en `create`.
- Sin overlays de pausa, transición de oleada ni game over dentro del canvas.

**Reglas del juego:**

- **Rejilla:** 24 columnas × 28 filas de 20 px. Celda `(col, row)` ocupa `[col·20, col·20+20) × [row·20, row·20+20)`. **Zona del jugador:** filas **22–27** (`y ∈ [440, 560)`).
- **Hongos:** al iniciar la partida se colocan **45** en celdas distintas al azar en filas **2–23**, nunca en la columna 11–12 de las filas 22–23 (sobre la salida del cañón). Cada hongo tiene **4** golpes; cada bala que lo toca resta 1 y la bala desaparece; a 0 se elimina y suma **1** punto. El tamaño dibujado es 100 %/75 %/50 %/25 % según golpes 4/3/2/1. Los hongos persisten entre oleadas.
- **Cañón:** cuadro de colisión **16×16** centrado en `player`; empieza en (240, 530). Se mueve **240 px/s** por eje (diagonal sin normalizar) con flechas/WASD, limitado a `x ∈ [8, 472]`, `y ∈ [448, 552]`. No puede solaparse con hongos: el movimiento se resuelve por eje y se cancela el eje que entraría en una celda con hongo.
- **Bala:** máximo **1** en pantalla. Con `Espacio` pulsado y sin bala, nace en `(player.x, player.y − 8)`; rectángulo 2×10 que sube a **900 px/s**. Impacta lo primero que solape en este orden por frame: segmento, araña, pulga, hongo. Sale por `y < 0` y desaparece.
- **Oleada `w`** (`waveConfig`): `heads = min(w − 1, 6)` cabezas sueltas de 1 segmento y una cadena principal de `chainLen = 12 − heads` segmentos (siempre 12 en total). `stepMs = max(50, 90 − 5 × (w − 1))` (cada segmento avanza una celda por paso). La cadena principal aparece en la fila 0 con la cabeza en la columna 11, `dirX = +1`, y el cuerpo en las columnas 10, 9, … (`11 − i` para el segmento `i`, siempre ≥ 0); cada cabeza suelta entra por la fila 0 en una columna aleatoria 0–23 con `dirX` aleatoria.
- **Movimiento del ciempiés** (`stepChain`, una vez por `stepMs`): la cabeza intenta ir a `(col + dirX, row)`. Si esa celda está fuera de columnas 0–23 o tiene hongo, la cabeza baja (o sube) una fila según `dirY` e invierte `dirX`. `dirY` empieza en `+1`; al llegar a la fila **27** cambia a `−1` y `inZone = true`; con `inZone`, al llegar a la fila **22** subiendo vuelve a `+1` (rebota dentro de la zona del jugador para siempre). Los demás segmentos ocupan la posición previa del segmento de delante. El movimiento vertical ignora hongos y los segmentos se atraviesan entre sí.
- **Disparo al ciempiés:** cabeza **100** puntos, cuerpo **10**. El segmento abatido se elimina y deja un hongo de 4 golpes en su celda (si está dentro de la rejilla y vacía). La cadena se parte: los segmentos delante siguen como cadena (si hay alguno) y los de detrás forman una cadena nueva cuya cabeza es el siguiente segmento, con `dirX = sign(colPrevio − colCabezaNueva)` (si es 0, el `dirX` invertido de la original), el mismo `dirY` e `inZone`.
- **Fin de oleada:** sin segmentos vivos → `phase = "waveStart"` durante **800 ms** (cañón móvil, sin disparo nuevo), luego `wave + 1`, `onLevel(wave)` y entra el nuevo ciempiés. Araña y pulga siguen activas durante la transición.
- **Araña:** como máximo 1. Aparece cuando `spiderTimer` llega a 0 (aleatorio **5000–8000 ms**, que se reinicia cuando la araña muere o sale; no corre durante los primeros **3000 ms** de cada oleada). Entra por el borde izquierdo o derecho (al azar) con `y` aleatoria en `[400, 544]`, `vx = ±120 px/s` hacia el otro lado y `vy = ±160 px/s`; rebota verticalmente entre `y = 400` y `544` y cada **600–1200 ms** (aleatorio) invierte `vy`. Cuadro 28×16. Elimina sin puntos los hongos cuyas celdas solape. Sale por el lado opuesto. Puntos al abatirla según distancia vertical al cañón `d = |spider.y − player.y|`: `d ≤ 40` → **900**, `d ≤ 80` → **600**, si no **300**.
- **Pulga:** desde la oleada **2**. Cada **2000 ms** se comprueba: si no hay pulga y hay **menos de 5** hongos en las filas 22–27, cae una desde la fila 0 en una columna aleatoria a **300 px/s**. Cada vez que entra en una fila nueva entre 1 y 26 coloca un hongo de 4 golpes con probabilidad **0.3** si la celda está vacía. Cuadro 14×16. Primer impacto: no muere, `speed = 600 px/s`, sin puntos; segundo impacto: muere, **200** puntos. Sale por abajo.
- **Muerte:** un segmento, la araña o la pulga solapa el cuadro del cañón. `lives − 1`, `onLives(lives)`. Si `lives = 0` → `onLives(0)` y `onGameOver(score)`. Si no, `phase = "dying"` **1000 ms** (todo congelado salvo la explosión del cañón); luego: cada hongo con menos de 4 golpes vuelve a 4 y suma **5** puntos (un único `onScore` con el total), se eliminan araña, pulga, bala y ciempiés, el cañón vuelve a (240, 530) y la **misma oleada** reaparece completa (sin `onLevel`). Si al volver hay un hongo en la celda del cañón, se elimina sin puntos.
- **Vida extra:** cada **12000** puntos (`nextLifeAt` 12000, 24000, …) `lives + 1` hasta un máximo de **6**, `onLives(lives)`.
- **Dibujo:** fondo `#05050f`; línea tenue `#103020` en `y = 440` marcando la zona. Hongos: sombrero semicircular `#39ff14` con borde `#ff2bd6` y pie `#1fae0c`. Ciempiés: círculos de 18 px, cabeza `#ffe600` con ojos, cuerpo `#ff2bd6`. Cañón: cabeza triangular `#00f5ff` sobre base redondeada. Bala `#ffffff`. Araña: cuerpo ovalado `#ff8800` con 8 patas. Pulga: gota `#ff3355`. Explosiones: círculo con gradiente radial blanco → `#ffe600`, 300 ms.

---

## Implementation plan

1. Leer `node_modules/next/dist/docs/01-app/` según `AGENTS.md` y `lib/games/snake/engine.ts` (patrón vigente). Crear `.cover-centipede` en `app/globals.css`. Aplicar migración `add_game_centipede` con `published = false` (`mcp__supabase__apply_migration`). Verificar: `execute_sql` `select * from games where id = 'centipede'` muestra la fila; `npm run build`.
2. Crear `lib/games/centipede/rules.ts`. Verificar: `npm run lint`; `waveConfig(1)` = `{ heads: 0, chainLen: 12, stepMs: 90 }`, `waveConfig(4)` = `{ heads: 3, chainLen: 9, stepMs: 75 }`, `waveConfig(20)` = `{ heads: 6, chainLen: 6, stepMs: 50 }`.
3. Crear `lib/games/centipede/draw.ts`. Verificar: `npm run lint`.
4. Crear `lib/games/centipede/engine.ts` y exportar `centipedeDef`. Verificar: `npm run lint` y `npm run build`.
5. Registrar `centipede` en `lib/games/registry.ts`. Verificar: `/games/centipede/jugar` carga el canvas (con `published = false` la ficha da 404; probar `/jugar`).
6. Verificación en navegador (Playwright o manual): mover el cañón (bloqueo por hongos y límites), disparar y gastar un hongo (4 golpes, +1), abatir cabeza y cuerpo (partición, hongo nuevo), completar oleada 1 (nivel 2 con cabeza suelta), araña (puntos por distancia, come hongos), pulga en oleada 2+ (dos impactos), morir (reparación de hongos +5 c/u, oleada reaparece), vida extra a 12000, game over, pausa (botón y `P`), FIN, guardar puntaje, "JUGAR DE NUEVO", consola limpia.
7. `update games set published = true where id = 'centipede'`. Verificar: tarjeta en `/games` y home, ficha, puntaje en top 10 y pestaña en `/salon`. Borrar filas de prueba de `scores`; `get_advisors` sin advertencias nuevas.
8. Actualizar `CLAUDE.md` y `references/implemented-games.md`; `npm run lint` y `npm run build`.

---

## Acceptance criteria

- [ ] `npm run lint` y `npm run build` terminan sin errores.
- [ ] `games` contiene `centipede` con `published = true` y los metadatos del spec (`sort_order` 7); `get_advisors` sin nuevas advertencias.
- [ ] La tarjeta (con `.cover-centipede`), la ficha `/games/centipede` y el home muestran el juego desde la BD (1 jugador, teclado, tags `CLÁSICO`/`CIEMPIÉS`, dificultad 3, color verde, categoría SHOOTER).
- [ ] `/games/centipede/jugar` muestra el canvas 480×560 (6:7) sin desborde a 375 px y 1280 px.
- [ ] La partida empieza con 45 hongos en filas 2–23, cañón en (240, 530) y ciempiés de 12 segmentos entrando por la fila 0.
- [ ] Flechas y WASD mueven el cañón a 240 px/s solo dentro de `y ∈ [448, 552]`; no atraviesa hongos; flechas y `Espacio` no hacen scroll.
- [ ] Nunca hay más de 1 bala en pantalla; mantener `Espacio` dispara de nuevo en cuanto la anterior desaparece.
- [ ] Un hongo aguanta exactamente 4 balas, se encoge a cada impacto y suma 1 punto al desaparecer.
- [ ] El ciempiés avanza una celda cada 90 ms en la oleada 1, baja una fila e invierte dirección al tocar un hongo o un borde, y al llegar a la fila 27 rebota entre las filas 22 y 27.
- [ ] Abatir la cabeza suma 100 y un segmento de cuerpo 10; el segmento deja un hongo y el ciempiés se parte en dos cadenas con cabeza propia.
- [ ] Al limpiar todos los segmentos, tras 800 ms el nivel del HUD sube y entra la oleada siguiente (oleada 2: cadena de 11 + 1 cabeza suelta, 85 ms por paso).
- [ ] La araña aparece en la zona inferior, come hongos y da 900/600/300 puntos según distancia vertical (≤ 40 / ≤ 80 / resto).
- [ ] Desde la oleada 2, con menos de 5 hongos en filas 22–27, cae una pulga que siembra hongos; el primer impacto la acelera a 600 px/s y el segundo da 200 puntos.
- [ ] Morir resta una vida, congela 1000 ms, repara cada hongo dañado sumando 5 por hongo y reinicia la misma oleada (el nivel no cambia).
- [ ] A los 12000 puntos se gana una vida (máximo 6 en el HUD).
- [ ] Perder la última vida emite `onLives(0)` y luego `onGameOver` y abre el modal con el puntaje correcto.
- [ ] El HUD de React refleja puntaje, vidas y nivel (oleada); sin eventos por frame.
- [ ] Pausa (botón y `P`) congela ciempiés, bala, araña, pulga y temporizadores; reanudar sin salto ni paso doble.
- [ ] FIN y game over natural abren el modal con el puntaje correcto; teclear en el input (flechas, WASD, espacio) no mueve el cañón ni dispara.
- [ ] Guardar inserta en `scores` con `game_id = 'centipede'`, nombre y puntaje; sin doble guardado.
- [ ] El puntaje aparece en `/games/centipede` (top 10) y en una pestaña de `/salon`, sin reiniciar el servidor.
- [ ] "JUGAR DE NUEVO" empieza limpio (puntaje 0, 3 vidas, oleada 1, 45 hongos nuevos, sin araña ni pulga).
- [ ] Desmontar en juego cancela rAF y listeners; sin dos loops en StrictMode.
- [ ] Asteroids, Tetris, Arkanoid, Snake y Frogger sin regresión.
- [ ] Sin errores ni warnings de hydration en `/games/centipede/jugar`.
- [ ] `CLAUDE.md` y `references/implemented-games.md` listan el nuevo juego.

---

## Decisions

- **Sí:** motor nuevo desde cero con reglas del arcade clásico; **No:** portar código externo (no existe en `references/`).
- **Sí:** todo dibujado con primitivas Canvas 2D; **No:** sprites ni imágenes (sin carga asíncrona, el loop arranca en `create`).
- **Sí:** ciempiés en rejilla con paso discreto (`stepMs`) y cadena que sigue a la cabeza; **No:** movimiento sub-celda (más complejo y sin ganancia de juego en 20 px).
- **Sí:** una sola bala en pantalla (seña del original y lo que distingue esta variante de la 02).
- **Sí:** araña y pulga; **No:** escorpión y hongos envenenados (más reglas; spec aparte).
- **Sí:** al morir se reparan hongos (+5) y se repite la oleada completa; **No:** conservar el ciempiés parcial (simplifica el estado y evita casos raros de cadenas en la zona).
- **Sí:** oleada como nivel (`showLevel: true`) y 3 vidas con extra cada 12000 (máx. 6); **No:** stats extra.
- **Sí:** `cat` SHOOTER y color verde (hongos; Asteroids ya es cyan y la variante 02 usa magenta); `.cover-centipede` nueva.
- **Sí:** canvas vertical 480×560 (el original es vertical); **No:** 4:3 horizontal.
- **Sí:** valores de balance (velocidades, puntos, temporizadores, 45 hongos) fijados en este spec, ajustables solo editándolo.
- **No:** sonido, táctil, mouse, HiDPI, skins (specs/subagentes aparte).
- **Sí:** publicar al final (`published = false` hasta verificar).
- **Sí:** leaderboard reutiliza `scores`/`submitScore`; **No:** tablas o columnas nuevas.
- **No:** tests automatizados; verificación manual/Playwright.

---

## Risks

| Risk                                                                                     | Mitigation                                                                                                           |
| ---------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------- |
| Partir cadenas deja cadenas vacías o cabezas con dirección incoherente.                  | Regla de `dirX` fijada en el spec; se descartan cadenas sin segmentos tras cada impacto; probar en paso 6.           |
| Bala a 900 px/s atraviesa un segmento o hongo sin detectarlo en un frame lento.          | Con `dt` ≤ 50 ms avanza ≤ 45 px; comprobar colisión por barrido de las celdas recorridas en el frame, no solo el final. |
| El cañón queda encerrado entre hongos y no puede moverse.                                | Siempre puede disparar para abrirse paso; al reaparecer se elimina el hongo de su celda.                             |
| La araña come demasiados hongos y la pulga satura el campo.                              | Probabilidad 0.3 por fila y umbral de 5 hongos fijados; ajustables solo editando el spec.                            |
| Emitir `onScore` por cada hongo reparado (hasta decenas) satura React.                   | Un único `onScore` con el total de la reparación; resto de eventos solo al cambiar.                                  |
| `dt` grande tras pausar o cambiar de pestaña provoca varios pasos de ciempiés seguidos.  | `lastTime` y `stepAcc` se reinician al reanudar y tras blur; `dt` capado a 50 ms.                                    |
| Flechas, WASD o espacio interfieren con el input del modal.                              | Ignorar `input/textarea/select`; `preventDefault` solo con juego activo y sin pausa.                                 |
| Doble loop / listeners por StrictMode.                                                   | `destroy` idempotente con bandera `destroyed`; criterio de aceptación.                                               |
| Next 16 difiere del conocimiento previo.                                                 | Paso 1 consulta `node_modules/next/dist/docs/`.                                                                      |

---

## What is **not** in this spec

- Controles táctiles, gamepad virtual, mouse/trackball y móvil; HiDPI.
- Skins (classic/neon/retro).
- Sonido y música.
- Escorpión, hongos envenenados y cabezas que entran por los lados.
- HUD nativo de texto dentro del canvas y overlays de pausa/transición/game over.
- Selector de dificultad o modos alternativos.
- Cambios de esquema Supabase o del contrato de motores.
- Tests automatizados.

Cada uno, si llega, va en su propio spec.

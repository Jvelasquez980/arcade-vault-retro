# SPEC GJ-robotron-2084-01 — Juego real: ROBOTRON 2084 (variante: clásico por oleadas) (motor TS nuevo + canvas en React)

> **Status:** Propuesto
> **Depends on:** SPEC 05, SPEC 06, SPEC 07
> **Date:** 2026-12-14
> **Variant:** 01 de 2 — Robotron clásico fiel: arena cerrada, oleadas con Grunts, Electrodos, Hulks indestructibles y Enforcers, rescate de la última familia humana con bonus creciente, 3 vidas y vida extra por puntos.
> **Objective:** Crear un motor TypeScript de Robotron 2084 dibujado con primitivas, registrado en `ENGINES`, publicado en el catálogo y con leaderboard en `/games/robotron-2084` y `/salon`.

---

## Por qué existe este spec

Variante 01 de 2 de la game jam de Robotron 2084 (sugerencia de `references/game-suggestions-todo.md`: SHOOTER, WASD + disparo en 8 direcciones, 3 vidas, oleadas). Recrea el arcade de 1982: el jugador se mueve con `WASD` y dispara de forma independiente en **8 direcciones** con las flechas ("doble stick" de teclado) dentro de una arena cerrada. Cada **oleada** empieza con todos los enemigos colocados lejos del jugador y termina cuando no queda ningún enemigo destruible. Los **humanos** que deambulan por la arena dan un bonus creciente al rescatarlos (1000, 2000, … 5000). Se distingue de la variante 02 (supervivencia continua sin oleadas, 1 vida, bombas y multiplicador): aquí el reto es **limpiar oleadas discretas**, priorizar a quién salvar y esquivar a los Hulks indestructibles, con 3 vidas y reinicio de la oleada al morir.

**No hay código original que portar** ni assets: `references/started-games/` solo trae Asteroids, Tetris y Arkanoid, y `references/snake-assets/` es de Snake. El motor se escribe desde cero con el patrón `createX(canvas, events) → GameController` de SPEC 05/07 (referencia vigente: `lib/games/snake/engine.ts` y `lib/games/frogger/engine.ts`) y se dibuja todo con rectángulos, círculos, líneas y gradientes. No existe clase cover para este juego en `app/globals.css`; se crea `.cover-robotron-2084`.

Decisiones fijadas por el agente (no se reabren): `id` `robotron-2084`, título `ROBOTRON 2084`, `cat` `SHOOTER`, color `magenta`, `sort_order` **7** (siguiente libre: frogger = 5 implementado y `missile-command` reserva el 6 en sus specs propuestos), dificultad 4, tags `CLÁSICO` y `OLEADAS`, 1 jugador, teclado. Canvas **640×480** (4:3, como el monitor del arcade). **3 vidas** (`initialLives: 3`), el **nivel es la oleada** (`showLevel: true`) y hay stat extra `HUMANOS`. Sin sonido, sin imágenes.

Reglas definidas por este spec: ver "Reglas del juego" en Data model. No se inventan reglas en implementación.

---

## Scope

**In:**

- Motor `lib/games/robotron-2084/engine.ts`: sin globals de módulo; exporta `robotronDef: GameEngineDef` con `createRobotron(canvas, events) → GameController`.
- Módulo `lib/games/robotron-2084/waves.ts`: funciones puras de balance (`waveConfig(wave) → { grunts, electrodes, hulks, enforcers, humans, gruntSpeed }`), `rescuePoints(k)` y constantes (`ARENA`, `PLAYER_SPEED`, `BULLET_SPEED`, `FIRE_MS`, `SAFE_RADIUS`, `EXTRA_LIFE_EVERY`).
- Módulo `lib/games/robotron-2084/draw.ts`: `drawArena`, `drawPlayer`, `drawGrunt`, `drawElectrode`, `drawHulk`, `drawEnforcer`, `drawHuman`, `drawBullet`, `drawSpark` (bala enemiga), `drawSkull`, `drawPopup` (texto de bonus de rescate, parte del escenario) con primitivas Canvas 2D. Todos los colores salen de una constante `PALETTE` del motor (facilita el spec de skins posterior).
- Entrada `"robotron-2084"` en `lib/games/registry.ts` (clave entre comillas).
- Clase `.cover-robotron-2084` en `app/globals.css`: fondo `radial-gradient(circle at 50% 50%, #1a0024, #0a0a18)`, `::before` con un marco rectangular magenta (borde de arena) y `::after` con un círculo cyan central (jugador), cuatro cuadrados rojos alrededor (Grunts) y dos líneas amarillas cortas (disparos), con `drop-shadow` magenta.
- Migración `add_game_robotron_2084`: `insert` en `games` (`published = false`), luego `update` a `true` al verificar.
- Canvas lógico **640×480**.
- HUD de React: puntaje, **3 vidas**, **nivel** (= oleada) y stat extra `humans` ("HUMANOS", `int`, humanos vivos sin rescatar en la oleada).
- Sin HUD nativo de texto en el canvas (salvo los popups de bonus "1000"… sobre el punto de rescate, que son parte del escenario). Sin texto de transición entre oleadas.
- Controles: `W`/`A`/`S`/`D` mueven; `↑`/`↓`/`←`/`→` disparan (combinaciones de dos flechas = diagonal). `P` (pausa) la maneja React.
- Leaderboard: sin cambios de código; usa `submitScore` y `scores.game_id = 'robotron-2084'`.
- Actualizar `CLAUDE.md` (lista de motores y specs) y `references/implemented-games.md` (fila `robotron-2084`).

**Out of scope (para specs futuras):**

- Controles táctiles / gamepad virtual (`touch` en el def; lo añade `mobile-porter`), mouse, gamepad físico, HiDPI.
- Skins (`skins.ts`; lo añade `skin-designer`).
- Sonido y música.
- Brains (reprogramación de humanos en Progs), Spheroids, Quarks, Tanks y Cruise missiles del arcade.
- Oleadas temáticas (oleada de Brains, de Tanks…) y efectos de transición entre oleadas.
- Selector de dificultad o modos.
- Cambios de esquema Supabase y del contrato `GameEvents`.
- Tests automatizados (no hay runner).

---

## Data model

Fila de catálogo:

    insert into public.games
      (id, title, short, long, cat, color, cover, players_min, players_max, controls, tags, difficulty, sort_order, published)
    values
      ('robotron-2084', 'ROBOTRON 2084', 'Salva a la última familia humana.',
       'Muévete con WASD y dispara en ocho direcciones con las flechas dentro de una arena cerrada. Cada oleada trae Grunts que te persiguen, Electrodos mortales, Hulks indestructibles que aplastan humanos y Enforcers que disparan. Rescata a los humanos para ganar bonus crecientes de 1000 a 5000 puntos y limpia la oleada para pasar a la siguiente. Tienes tres vidas.',
       'SHOOTER', 'magenta', 'cover-robotron-2084', 1, 1, '{keyboard}', '{CLÁSICO,OLEADAS}', 4, 7, false);

Definición del motor:

    export const robotronDef: GameEngineDef = {
      width: 640, height: 480,
      initialLives: 3,
      showLevel: true,
      stats: [{ key: "humans", label: "HUMANOS", color: "green", format: "int" }],
      create: createRobotron,
    };

Estado interno (dentro de `createRobotron`): `player { x, y, faceX, faceY }`, `moveKeys: Set<string>` (`KeyW/KeyA/KeyS/KeyD`), `fireKeys: Set<string>` (flechas), `fireCooldown`, `bullets: { x, y, vx, vy }[]`, `grunts: { x, y, jitterMs, dx, dy }[]`, `electrodes: { x, y, shape }[]`, `hulks: { x, y, dx, dy, turnMs }[]`, `enforcers: { x, y, vx, vy, retargetMs, shootMs }[]`, `sparks: { x, y, vx, vy, ttl }[]` (balas enemigas), `humans: { x, y, dx, dy, turnMs, kind }[]`, `popups: { x, y, text, ttl }[]`, `skulls: { x, y, ttl }[]`, `wave`, `waveMs` (tiempo dentro de la oleada, para la aceleración de Grunts), `rescueCount` (rescates en la oleada desde la última muerte), `phase: "play" | "respawn" | "intermission"`, `phaseMs`, `lives`, `score`, `nextLifeAt`, `paused`, `finished`, `lastTime`, `rafId`, `destroyed`.

Convenciones fijas (heredadas de SPEC 05):

- Eventos solo al cambiar el valor, nunca por frame: `onScore`, `onLives`, `onLevel` (oleada), `onStat("humans", n)`. Al iniciar/reiniciar se emiten `onScore(0)`, `onLives(3)`, `onLevel(1)`, `onStat("humans", 4)`.
- `onStat("humans", 0)` oculta el stat en el HUD (contrato de `onStat`); es el comportamiento esperado cuando no quedan humanos en la oleada.
- Game over: `onLives(0)` y luego `onGameOver(score)`; el motor deja de actualizar y de reaccionar a teclas. El último frame queda en el canvas.
- Las teclas se leen por `e.code` (`KeyW`, `KeyA`, `KeyS`, `KeyD`, `ArrowUp`, `ArrowDown`, `ArrowLeft`, `ArrowRight`) para no depender del layout ni de mayúsculas. Se ignoran `keydown/keyup` con target `input/textarea/select`; `preventDefault` en flechas solo con el juego activo y sin pausa. No se filtra `e.isTrusted` (SPEC 11).
- Pausa/blur/destroy vacían `moveKeys` y `fireKeys`; al reanudar se reinicia `lastTime`; `dt` capado a **50 ms**. `blur` no emite eventos.
- `destroy()` idempotente y seguro en StrictMode; cancela rAF y listeners (`keydown`, `keyup`, `blur`). No hay recursos asíncronos: el loop arranca en `create`.
- Sin overlays de pausa, transición de oleada ni game over dentro del canvas.

**Reglas del juego:**

- **Arena:** borde de 4 px en el rectángulo `x ∈ [8, 632]`, `y ∈ [8, 472]`. Ninguna entidad sale de ese rectángulo (se recorta su posición al radio). Colisiones por círculos (distancia entre centros `≤ r1 + r2`).
- **Jugador:** radio **7 px**, empieza en el centro (320, 240). Velocidad **150 px/s**; diagonal normalizada (150 px/s total). `faceX/faceY` guarda la última dirección de movimiento para dibujar.
- **Disparo:** mientras haya flechas en `fireKeys`, la dirección es la suma de los vectores de las flechas pulsadas (opuestas se anulan; si el resultado es (0, 0) no se dispara), normalizada → 8 direcciones. Cadencia **1 bala cada 110 ms**, máximo **6** balas en pantalla (si hay 6, se espera). Bala: segmento de 10 px, velocidad **600 px/s**, nace en el centro del jugador, desaparece al salir de la arena o al impactar algo.
- **Grunt** (cuadrado rojo con casco, radio **7 px**): persigue al jugador en línea recta; cada **300 ms** recalcula su dirección hacia el jugador con un desvío aleatorio de ±20°. Velocidad base `gruntSpeed = min(40 + 4 × (w − 1), 80)` px/s, multiplicada por `min(1 + 0.05 × floor(waveMs / 5000), 1.5)` (aceleran cada 5 s, máx. ×1.5). Muere de un disparo: **100** puntos. Si toca un Electrodo mueren ambos sin puntos.
- **Electrodo** (forma estática de color variable, radio **8 px**): no se mueve; mata al jugador al tocarlo. Un disparo lo destruye: **25** puntos. No cuenta para terminar la oleada. No daña humanos (los humanos rebotan en él).
- **Hulk** (bloque verde de 22×26 px, radio **11 px**): **indestructible**. Deambula a **30 px/s** en una de 4 direcciones cardinales; cambia de dirección al azar cada 1000–2000 ms (uniforme) o al chocar con el borde; si hay un humano a menos de 120 px, se dirige hacia él. Cada impacto de bala lo empuja **6 px** en la dirección de la bala (la bala desaparece). Mata humanos al tocarlos (calavera 800 ms, sin puntos, `onStat("humans")`) y al jugador. No cuenta para terminar la oleada.
- **Enforcer** (rombo azul, radio **8 px**): se mueve a **70 px/s** hacia un punto aleatorio a ≤ 80 px del jugador, recalculado cada 800 ms. Dispara cada 1500–2500 ms (uniforme) una chispa dirigida al jugador a **180 px/s**, que vive **2500 ms**; máximo **2** chispas propias en pantalla. Muere de un disparo: **150** puntos. Una chispa enemiga mata al jugador; el jugador puede destruirla de un disparo: **25** puntos.
- **Humanos** (familia: mamá, papá, niño; figura de 6 px de radio, `kind` aleatorio): deambulan a **25 px/s** en 8 direcciones, cambiando cada 1000–3000 ms o al chocar con el borde. El jugador los rescata al tocarlos: `rescueCount + 1`, puntos `rescuePoints(k) = min(1000 × k, 5000)` con `k = rescueCount` (1000, 2000, 3000, 4000, 5000, 5000…), popup del valor 1000 ms, `onStat("humans", vivos)`. Los Grunts y Enforcers no los dañan; los Hulks sí. Las balas del jugador los atraviesan.
- **Oleada `w`** (`waveConfig`):
  - Grunts: `min(15 + 5 × (w − 1), 60)`.
  - Electrodos: `min(5 + (w − 1), 12)`.
  - Hulks: `0` en w = 1; `min(w − 1, 6)` desde w = 2.
  - Enforcers: `0` en w ≤ 2; `min(2 + (w − 3), 8)` desde w = 3.
  - Humanos: `min(4 + (w − 1), 10)`.
- **Colocación:** al empezar la oleada (y tras morir), el jugador vuelve a (320, 240) y cada entidad se coloca con posición aleatoria dentro de la arena a distancia **≥ 140 px** del jugador (`SAFE_RADIUS`) y a ≥ 20 px de otras entidades ya colocadas (hasta 30 intentos; si no, se acepta la última posición válida respecto al jugador).
- **Fin de oleada:** cuando no quedan Grunts ni Enforcers vivos. Se borran balas y chispas, `phase = "intermission"` durante **1500 ms** (todo congelado salvo el dibujo; los humanos y electrodos restantes desaparecen sin puntos), luego `wave + 1`, `onLevel(wave)`, `rescueCount = 0`, `waveMs = 0`, se crea la oleada nueva y `onStat("humans", n)`.
- **Muerte:** al tocar Grunt, Electrodo, Hulk, Enforcer o chispa: `lives − 1`, `onLives(lives)`. Si `lives = 0` → `onGameOver(score)` tras el `onLives(0)`. Si no: `rescueCount = 0`, se borran balas y chispas, la oleada **continúa con los supervivientes** recolocados según la regla de colocación (los humanos rescatados o muertos no vuelven), `waveMs = 0`, `phase = "respawn"` durante **1000 ms** (todo congelado; el jugador parpadea) y luego `"play"`.
- **Vida extra:** cada **25000** puntos (`nextLifeAt` 25000, 50000, …) `lives + 1` (máximo **9**), `onLives(lives)`.
- **Dibujo:** fondo `#05050f`; borde de arena `#ff2bd6` de 4 px con brillo (`shadowBlur` 8). Jugador: figura cyan `#00f5ff` con cabeza blanca. Grunts: `#ff3355` con casco `#ffe600`. Electrodos: formas (cruz, rombo o cuadrado hueco, según `shape`) cuyo color cicla por oleada entre `#ffe600`, `#00f5ff` y `#ff2bd6`. Hulks: `#22cc66` con visor `#ff3355`. Enforcers: rombo `#3b82ff` con núcleo blanco. Chispas: estrella de 4 puntas `#ffffff`. Balas del jugador: segmento `#ffe600` de 2 px. Humanos: `#ff9ad5` (mamá), `#7fd4ff` (papá), `#ffd27f` (niño). Calavera: `#ffffff`. Popups: texto `bold 12px monospace` `#00ff88`.

---

## Implementation plan

1. Leer `node_modules/next/dist/docs/01-app/` según `AGENTS.md` y `lib/games/snake/engine.ts` / `lib/games/frogger/engine.ts` (patrón vigente). Crear `.cover-robotron-2084` en `app/globals.css`. Aplicar migración `add_game_robotron_2084` con `published = false` (`mcp__supabase__apply_migration`) y registrarla en la tabla de `references/production/prod-setup.md`. Verificar: `execute_sql` `select * from games where id = 'robotron-2084'` muestra la fila con `sort_order = 7`; `npm run build`.
2. Crear `lib/games/robotron-2084/waves.ts`. Verificar: `npm run lint`; `waveConfig(1)` da 15 Grunts, 5 Electrodos, 0 Hulks, 0 Enforcers, 4 humanos, 40 px/s; `waveConfig(10)` da 60 Grunts, 12 Electrodos, 6 Hulks, 8 Enforcers, 10 humanos, 76 px/s; `rescuePoints(6) = 5000`.
3. Crear `lib/games/robotron-2084/draw.ts`. Verificar: `npm run lint`.
4. Crear `lib/games/robotron-2084/engine.ts` y exportar `robotronDef`. Verificar: `npm run lint` y `npm run build`.
5. Registrar `"robotron-2084"` en `lib/games/registry.ts`. Verificar: `/games/robotron-2084/jugar` carga el canvas (con `published = false` la ficha da 404; probar `/jugar`).
6. Verificación en navegador (Playwright o manual): moverse con `WASD` (diagonal a la misma velocidad), disparar en las 8 direcciones con flechas, cadencia y tope de 6 balas, matar Grunts (100), rescatar humanos (1000, 2000…), ver un Hulk aplastar un humano y ser empujado por balas, Electrodo mata al tocar, limpiar oleada 1 (paso a oleada 2 tras 1500 ms), Enforcers y chispas desde la oleada 3, morir (recolocación y 1000 ms de respawn), perder las 3 vidas, pausa (botón y `P`), FIN, guardar puntaje, "JUGAR DE NUEVO", consola limpia.
7. `update games set published = true where id = 'robotron-2084'`. Verificar: tarjeta en `/games` y home, ficha, puntaje en top 10 y pestaña en `/salon`. Borrar filas de prueba de `scores`; `get_advisors` sin advertencias nuevas.
8. Actualizar `CLAUDE.md` y `references/implemented-games.md`; `npm run lint` y `npm run build`.

---

## Acceptance criteria

- [ ] `npm run lint` y `npm run build` terminan sin errores.
- [ ] `games` contiene `robotron-2084` con `published = true` y los metadatos del spec (`sort_order` 7); `get_advisors` sin nuevas advertencias.
- [ ] La tarjeta (con `.cover-robotron-2084`), la ficha `/games/robotron-2084` y el home muestran el juego desde la BD (1 jugador, teclado, tags `CLÁSICO`/`OLEADAS`, dificultad 4, color magenta, categoría SHOOTER).
- [ ] `/games/robotron-2084/jugar` muestra el canvas 4:3 sin desborde a 375 px y 1280 px.
- [ ] `WASD` mueve al jugador a 150 px/s, también en diagonal (normalizado), sin salir de la arena; las flechas no hacen scroll.
- [ ] Las flechas disparan en 8 direcciones (dos flechas = diagonal; opuestas no disparan) a 1 bala cada 110 ms, con máximo 6 balas en pantalla a 600 px/s; moverse y disparar en direcciones distintas a la vez funciona.
- [ ] La oleada 1 tiene 15 Grunts, 5 Electrodos, 4 humanos y ningún Hulk ni Enforcer; la oleada 2 añade 1 Hulk; la oleada 3 tiene 2 Enforcers que disparan chispas.
- [ ] Ninguna entidad aparece a menos de 140 px del jugador al empezar una oleada o tras morir.
- [ ] Grunt destruido suma 100, Enforcer 150, Electrodo 25 y chispa 25; un Grunt que toca un Electrodo los elimina a ambos sin puntos.
- [ ] Los Grunts aceleran un 5 % cada 5 s dentro de la oleada hasta ×1.5.
- [ ] El Hulk no muere con disparos (retrocede 6 px por bala), aplasta humanos (calavera, HUMANOS baja) y mata al jugador.
- [ ] Rescatar humanos suma 1000, 2000, 3000, 4000, 5000, 5000… con popup; la secuencia se reinicia al morir y al cambiar de oleada.
- [ ] Sin Grunts ni Enforcers vivos la oleada termina, tras 1500 ms empieza la siguiente y el nivel del HUD sube.
- [ ] Morir baja una vida, recoloca a los supervivientes, congela 1000 ms y la oleada continúa con los enemigos que quedaban.
- [ ] Cada 25000 puntos se gana una vida (máximo 9).
- [ ] Perder la 3.ª vida emite `onLives(0)` y luego `onGameOver` y abre el modal con el puntaje correcto.
- [ ] El HUD de React refleja puntaje, vidas, nivel (oleada) y HUMANOS; sin eventos por frame.
- [ ] Pausa (botón y `P`) congela jugador, enemigos, balas, chispas, temporizadores y aceleración de Grunts; reanudar sin salto de tiempo ni movimiento o disparo residual.
- [ ] FIN y game over natural abren el modal con el puntaje correcto; teclear en el input (letras `WASD`, flechas) no mueve ni dispara.
- [ ] Guardar inserta en `scores` con `game_id = 'robotron-2084'`, nombre y puntaje; sin doble guardado.
- [ ] El puntaje aparece en `/games/robotron-2084` (top 10) y en una pestaña de `/salon`, sin reiniciar el servidor.
- [ ] "JUGAR DE NUEVO" empieza limpio (puntaje 0, 3 vidas, oleada 1, HUMANOS 4, jugador en (320, 240), sin balas ni chispas).
- [ ] Desmontar en juego cancela rAF y listeners; sin dos loops en StrictMode.
- [ ] Asteroids, Tetris, Arkanoid, Snake y Frogger sin regresión.
- [ ] Sin errores ni warnings de hydration en `/games/robotron-2084/jugar`.
- [ ] `CLAUDE.md` y `references/implemented-games.md` listan el nuevo juego.

---

## Decisions

- **Sí:** motor nuevo desde cero con reglas del arcade clásico; **No:** portar código externo (no existe en `references/`).
- **Sí:** todo dibujado con primitivas Canvas 2D; **No:** sprites ni imágenes (sin carga asíncrona, el loop arranca en `create`).
- **Sí:** `WASD` mueve y flechas disparan (doble stick en teclado, fiel al original); **No:** disparar hacia donde se mira con una sola tecla (pierde la esencia del juego).
- **Sí:** lectura por `e.code`; **No:** `e.key` (mayúsculas con Bloq Mayús y layouts AZERTY rompen `WASD`).
- **Sí:** oleadas discretas como nivel (`showLevel: true`) y stat `HUMANOS`; el rescate es la decisión de riesgo central.
- **Sí:** Grunts, Electrodos, Hulks y Enforcers; **No:** Brains, Progs, Spheroids, Quarks ni Tanks (más IA y tipos; spec aparte).
- **Sí:** al morir la oleada continúa con los supervivientes (fiel al original); **No:** reiniciar la oleada completa.
- **Sí:** bonus de rescate 1000→5000 reiniciado al morir y por oleada (fiel al original).
- **Sí:** 3 vidas y vida extra cada 25000 (máx. 9); **No:** vidas ilimitadas.
- **Sí:** valores de balance (velocidades, cantidades, cadencia, puntos) fijados en este spec, ajustables solo editándolo.
- **Sí:** `cat` SHOOTER y color magenta (distingue de Asteroids, cyan, y de la propuesta de Missile Command); **Sí:** `.cover-robotron-2084` nueva.
- **Sí:** canvas 640×480 (4:3).
- **No:** sonido, táctil, mouse, HiDPI, skins (specs/subagentes aparte).
- **Sí:** publicar al final (`published = false` hasta verificar).
- **Sí:** leaderboard reutiliza `scores`/`submitScore`; **No:** tablas o columnas nuevas.
- **No:** tests automatizados; verificación manual/Playwright.

---

## Risks

| Risk                                                                                     | Mitigation                                                                                                                  |
| ---------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------- |
| Hasta 60 Grunts + balas por frame con colisiones O(n·m) bajan el rendimiento.            | Máx. 6 balas y ~100 entidades: O(n·m) basta; eliminar entidades con `filter` una vez por frame, no `splice` en bucles.      |
| Ghosting de teclado: algunas combinaciones de `WASD` + 2 flechas no se registran.        | Diagonales de disparo con 2 flechas son opcionales para jugar; documentado como limitación de hardware, sin workaround.      |
| Colocación aleatoria encierra al jugador o encima entidades.                             | Radio seguro de 140 px y separación de 20 px con 30 intentos; verificar en oleadas altas (paso 6).                           |
| La oleada no termina por un contador mal llevado.                                        | Condición de fin basada en arrays `grunts` y `enforcers` vacíos, no en contadores derivados.                                 |
| Emitir `onStat("humans")` o `onScore` por frame satura React.                            | Emitir solo en rescate, muerte de humano, inicio de oleada y cambio de puntaje/vidas.                                       |
| `dt` grande tras pausar o cambiar de pestaña teletransporta enemigos sobre el jugador.   | `lastTime` se reinicia al reanudar y tras blur; `dt` capado a 50 ms.                                                        |
| `WASD` o flechas interfieren con el input del modal de puntaje.                          | Ignorar `input/textarea/select`; `preventDefault` solo con juego activo y sin pausa.                                        |
| Tecla "pegada" (movimiento o disparo continuo) tras perder el foco.                      | `blur` y `pause` vacían `moveKeys` y `fireKeys`.                                                                            |
| Doble loop / listeners por StrictMode.                                                   | `destroy` idempotente con bandera `destroyed`; criterio de aceptación.                                                      |
| El id con guion y dígitos requiere comillas y nombres coherentes.                        | Clave `"robotron-2084"` entre comillas; carpeta `lib/games/robotron-2084/`; migración `add_game_robotron_2084`.             |
| Next 16 difiere del conocimiento previo.                                                 | Paso 1 consulta `node_modules/next/dist/docs/`.                                                                             |

---

## What is **not** in this spec

- Controles táctiles, gamepad virtual, gamepad físico, mouse y móvil; HiDPI.
- Skins (classic/neon/retro).
- Sonido y música.
- Brains, Progs, Spheroids, Quarks, Tanks y oleadas temáticas.
- HUD nativo de texto dentro del canvas y overlays de pausa/transición/game over.
- Selector de dificultad o modos alternativos.
- Cambios de esquema Supabase o del contrato de motores.
- Tests automatizados.

Cada uno, si llega, va en su propio spec.

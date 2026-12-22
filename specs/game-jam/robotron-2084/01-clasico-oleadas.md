# SPEC GJ-robotron-2084-01 — Juego real: ROBOTRON 2084 (variante: clásico por oleadas) (motor TS nuevo + canvas en React)

> **Status:** Propuesto
> **Depends on:** SPEC 05, SPEC 06, SPEC 07
> **Date:** 2026-12-22
> **Variant:** 01 de 2 — Robotron clásico: moverse y disparar en direcciones independientes, 3 vidas, oleadas que se limpian matando robots y familia que se rescata por contacto.
> **Objective:** Crear un motor TypeScript de Robotron 2084 dibujado con primitivas, registrado en `ENGINES`, publicado en el catálogo y con leaderboard en `/games/robotron-2084` y `/salon`.

---

## Por qué existe este spec

Variante 01 de 2 de la game jam de Robotron 2084. Recrea el arcade de 1982: arena cerrada de una pantalla, **movimiento y disparo independientes en 8 direcciones** y decenas de robots persiguiendo al jugador. Una oleada termina al destruir todos los robots destructibles; rescatar a la familia da cada vez más puntos. La variante 02 cambia el objetivo: allí no hay vidas ni oleadas que limpiar, sino un reloj que se alimenta escoltando humanos hasta un portal, y se apunta hacia donde se camina. Aquí el reto es **despejar la pantalla sin quedar rodeado**.

**No hay código original que portar** ni assets: `references/started-games/` solo trae Asteroids, Tetris y Arkanoid, y `references/snake-assets/` es de Snake. El motor se escribe desde cero con el patrón `createX(canvas, events) → GameController` de SPEC 05/07 (referencia: `lib/games/snake/engine.ts`).

Decisiones fijadas por el agente (no se reabren): `id` `robotron-2084`, título `ROBOTRON 2084`, `cat` `SHOOTER`, color `magenta`, `sort_order` **7** (frogger = 5; 6 está reservado por los specs de `missile-command`), dificultad 4, tags `CLÁSICO` y `OLEADAS`, 1 jugador, teclado. Canvas **800×600** (4:3). **3 vidas**, el **nivel es la oleada**, stat extra `FAMILIA`. Sin sonido, sin imágenes.

Reglas definidas por este spec: ver "Reglas del juego" en Data model. No se inventan reglas en implementación.

---

## Scope

**In:**

- Motor `lib/games/robotron-2084/engine.ts`: sin globals mutables de módulo; exporta `robotronDef: GameEngineDef` con `createRobotron(canvas, events) → GameController`.
- Módulo `lib/games/robotron-2084/waves.ts`: función pura `waveConfig(w)` y constantes de balance.
- Módulo `lib/games/robotron-2084/draw.ts`: dibujo de arena, jugador y entidades con primitivas Canvas 2D. Todos los colores salen de una constante `PALETTE` (facilita el spec de skins).
- Entrada `"robotron-2084"` en `lib/games/registry.ts`.
- Clase `.cover-robotron-2084` en `app/globals.css`: fondo `radial-gradient(circle at 50% 50%, #2a0018, #0a0a18)`, `::after` con marco magenta interior y `::before` con un cuadrado blanco central rodeado de cuadrados magenta y cyan (`box-shadow` múltiple).
- Migración `add_game_robotron_2084`: `insert` en `games` (`published = false`), luego `update` a `true` al verificar.
- Canvas lógico **800×600**; arena estática en canvas offscreen por instancia y rAF detenido en pausa (técnicas de SPEC 13).
- HUD de React: puntaje, **vidas**, **nivel** (oleada) y stat `family` ("FAMILIA", `int`, humanos por rescatar).
- Controles: `WASD` mueve, flechas disparan (mantener = fuego continuo, dos teclas = diagonal). `Espacio` mantenido dispara hacia la última dirección de movimiento. `P` (pausa) la maneja React.
- Leaderboard: sin cambios de código; usa `submitScore` y `scores.game_id = 'robotron-2084'`.
- Actualizar `CLAUDE.md` (motores y specs), `references/implemented-games.md` (fila nueva) y la tabla de migraciones de `references/production/prod-setup.md`.

**Out of scope (para specs futuras):**

- Gamepad táctil (`touch` en el def; lo añade `mobile-porter`, que puede mapear cruz = `WASD` y A = `Espacio`), mouse, mando físico, HiDPI.
- Skins (`skins.ts`; las añade `skin-designer`).
- Sonido y música.
- Cerebros, humanos reprogramados, tanques y misiles teledirigidos del original.
- Selector de dificultad o modos.
- Cambios de esquema Supabase y del contrato `GameEvents`.
- Tests automatizados (no hay runner).

---

## Data model

Fila de catálogo:

    insert into public.games
      (id, title, short, long, cat, color, cover, players_min, players_max, controls, tags, difficulty, sort_order, published)
    values
      ('robotron-2084', 'ROBOTRON 2084', 'Dispara en 8 direcciones y salva a la familia.',
       'Muévete con WASD y dispara con las flechas en cualquier dirección. Destruye a todos los robots para pasar de oleada, esquiva a los Hulks indestructibles y rescata a la última familia humana: cada rescate seguido vale más, hasta 5000 puntos. Tienes 3 vidas y ganas otra cada 25000 puntos.',
       'SHOOTER', 'magenta', 'cover-robotron-2084', 1, 1, '{keyboard}', '{CLÁSICO,OLEADAS}', 4, 7, false);

Definición del motor:

    export const robotronDef: GameEngineDef = {
      width: 800, height: 600,
      initialLives: 3,
      showLevel: true,
      stats: [{ key: "family", label: "FAMILIA", color: "cyan", format: "int" }],
      create: createRobotron,
    };

Estado interno (dentro de `createRobotron`): `phase` (`"spawn" | "play" | "dying" | "intermission"`), `phaseMs`, `wave`, `waveMs`, `score`, `lives`, `nextLifeAt`, `rescueStreak`, `player { x, y, faceX, faceY, invulnMs, fireMs }`, `bullets[]`, `grunts[] { x, y, factor }`, `hulks[] { x, y, dirX, dirY, turnMs }`, `electrodes[]`, `spheroids[] { x, y, vx, vy, dropMs, dropped }`, `enforcers[] { x, y, shootMs }`, `sparks[] { x, y, vx, vy, lifeMs }`, `humans[] { x, y, dirX, dirY, turnMs }`, `keysDown: Set<string>` (por `e.code`), `statsDirty`, `paused`, `finished`, `destroyed`, `lastTime`, `rafId`, `bg`.

Convenciones fijas (heredadas de SPEC 05):

- Eventos solo al cambiar el valor, nunca por frame: `onScore`, `onLives`, `onLevel`, `onStat("family", n)`. Al iniciar/reiniciar se emiten `onScore(0)`, `onLives(3)`, `onLevel(1)`.
- `onStat("family", 3)` inicial se emite en el **primer frame del loop** (`statsDirty`), no dentro de `restart()`: `GamePlayer` llama a `restart()` y después vacía sus stats, así que un valor emitido de forma síncrona se perdería. Con `family = 0` el HUD oculta el stat; es lo esperado.
- Game over: `onLives(0)` y luego `onGameOver(score)`; el motor deja de actualizar y de reaccionar a teclas. El último frame queda en el canvas.
- Se ignoran `keydown/keyup` con target `input/textarea/select`. `preventDefault` en flechas y `Espacio` (en `keydown` y `keyup`, para no re-pulsar un botón enfocado) solo con el juego activo y sin pausa.
- Pausa/blur/destroy vacían `keysDown`; al reanudar y tras blur se reinicia `lastTime`; `dt` capado a **50 ms**. Pausar cancela el rAF.
- `destroy()` idempotente y seguro en StrictMode; cancela rAF y listeners (`keydown`, `keyup`, `blur`). No hay recursos asíncronos: el loop arranca en `create`.
- Sin overlays de pausa, transición de oleada ni game over dentro del canvas.

**Reglas del juego:**

- **Simulación:** cada frame divide `dt` en subpasos de máximo **16,67 ms** (una bala avanza ≤ 10 px por subpaso y no atraviesa enemigos). Todos los temporizadores son tiempo de juego. Las colisiones son círculo contra círculo.
- **Arena:** centros de entidades limitados a `x ∈ [20, 780]`, `y ∈ [20, 580]`. Sin wrap.
- **Radios (px):** jugador 9, bala 3, grunt 10, hulk 15, electrodo 9, esferoide 12, enforcer 10, chispa 5, humano 8.
- **Jugador:** empieza en (400, 300) mirando a la derecha. **200 px/s**, diagonal normalizada. Teclas opuestas se anulan.
- **Disparo:** una bala cada **110 ms** mientras haya dirección de disparo; **600 px/s**, máximo **10** en pantalla, desaparece al salir de la arena o al primer impacto. Las flechas tienen prioridad; sin dirección de flechas, `Espacio` usa la última dirección de movimiento.
- **Oleada `w`** (`waveConfig(w)`):

| Dato                      | Fórmula                                       | w=1 | w=2 | w=3 | w=10 |
| ------------------------- | --------------------------------------------- | --- | --- | --- | ---- |
| Grunts                    | `min(12 + 4(w − 1), 48)`                      | 12  | 16  | 20  | 48   |
| Electrodos                | `min(5 + 2(w − 1), 20)`                       | 5   | 7   | 9   | 20   |
| Hulks                     | `min(w − 1, 8)`                               | 0   | 1   | 2   | 8    |
| Esferoides                | `min(floor((w − 1) / 2), 4)`                  | 0   | 0   | 1   | 4    |
| Humanos                   | `min(2 + w, 9)`                               | 3   | 4   | 5   | 9    |
| Velocidad de grunt (px/s) | `min(50 + 6(w − 1), 110)`                     | 50  | 56  | 62  | 104  |

- **Colocación:** posiciones aleatorias a ≥ **150 px** del centro (humanos a ≥ **60 px**). Hasta 50 intentos por entidad; si ninguno cumple, se usa el candidato más lejano.
- **Fases:** `spawn` 800 ms (nada se mueve ni dispara, las entidades aparecen en fundido) → `play` → `intermission` 1000 ms (el jugador se mueve, sin balas) → `w + 1`, `onLevel(w)`, jugador al centro.
- **Fin de oleada:** no quedan grunts, esferoides ni enforcers. Hulks, electrodos, chispas y humanos no cuentan: se retiran sin puntos.
- **Grunt:** persigue al jugador en línea recta a `(velocidad + furia) × factor`; `factor` uniforme en `[0.85, 1.15]` por grunt; `furia = min(2 × segundos de oleada en play, 40)`. Un grunt que toca un electrodo muere junto con él, sin puntos. Ignora a los humanos.
- **Hulk:** indestructible, **50 px/s** en los 4 ejes; cambia de dirección cada 1000–2000 ms: 50 % hacia el humano más cercano (eje de mayor distancia), 50 % al azar. Cada bala lo empuja **12 px** en la dirección del disparo. Mata a los humanos que toca.
- **Electrodo:** fijo; mata al jugador al contacto; una bala lo destruye (0 puntos).
- **Esferoide:** **140 px/s** en dirección aleatoria, rebota en los bordes. Suelta el primer enforcer a los 3000 ms de `play` y otro cada 2000 ms; tras el 4.º desaparece sin puntos.
- **Enforcer:** persigue al jugador a **70 px/s**. Dispara una chispa hacia él cada 1500–3000 ms (aleatorio) a **220 px/s**, vida 2500 ms; máximo **12** chispas en pantalla. La chispa muere al tocar el borde o una bala.
- **Humano:** camina a **30 px/s**, cambia de dirección al azar cada 1500 ms. Se rescata al tocarlo.
- **Puntuación:** grunt **100**, enforcer **150**, esferoide **1000**, chispa **25**. Rescates: **1000, 2000, 3000, 4000, 5000** y 5000 cada uno a partir del quinto. La racha vuelve a 1000 al empezar oleada y al perder una vida.
- **Vida extra:** cada **25000** puntos, hasta un máximo de **6** vidas; si ya hay 6, el umbral se consume sin premio.
- **Muerte:** contacto con grunt, hulk, electrodo, esferoide, enforcer o chispa. `lives − 1` y `onLives(lives)`. Si queda 0 → `onGameOver(score)` inmediato. Si no: `dying` 1200 ms (todo congelado, explosión de 24 partículas), se borran balas y chispas, el jugador vuelve al centro, las entidades supervivientes se recolocan con las reglas de colocación y se pasa a `spawn`; al entrar en `play` hay **1000 ms** de invulnerabilidad (parpadeo). La furia y los temporizadores de suelta se conservan.
- **Orden por subpaso:** movimiento → balas contra enemigos → rescates → hulks contra humanos → enemigos contra jugador → fin de oleada. Si el último robot muere en el mismo subpaso en que tocaría al jugador, gana el jugador.
- **Dibujo:** fondo `#05050a` con borde magenta `#ff006e` de 4 px. Jugador: figura blanca `#ffffff` con visor cyan. Grunt: robot rojo `#ff4d4d`. Hulk: bloque verde `#00d26a`. Electrodo: rombo amarillo `#f5ff00` pulsante. Esferoide: anillos concéntricos `#ff5fa2`. Enforcer: robot azul `#5aa9ff`. Chispa: cruz blanca giratoria. Humanos: figuras cyan `#00f5ff` y amarillas con cabeza circular. Balas: trazo blanco de 8 px. Al rescatar, el valor en puntos flota 800 ms. Explosiones de enemigos: 6 partículas durante 300 ms, máximo 150 partículas en total.

---

## Implementation plan

1. Leer `node_modules/next/dist/docs/01-app/` según `AGENTS.md`, `lib/games/snake/engine.ts` y `lib/games/frogger/engine.ts`. Crear `.cover-robotron-2084` en `app/globals.css`. Aplicar la migración `add_game_robotron_2084` con `published = false` (`mcp__supabase__apply_migration`) y registrarla en `prod-setup.md`. Verificar: `execute_sql` `select * from games where id = 'robotron-2084'` muestra la fila; `npm run build`.
2. Crear `lib/games/robotron-2084/waves.ts`. Verificar: `npm run lint`; los valores para w = 1, 2, 3 y 10 coinciden con la tabla.
3. Crear `lib/games/robotron-2084/draw.ts`. Verificar: `npm run lint`.
4. Crear `lib/games/robotron-2084/engine.ts` con jugador, balas, grunts, electrodos, fases, muerte y vidas; exportar `robotronDef`. Verificar: `npm run lint` y `npm run build`.
5. Registrar `"robotron-2084"` en `lib/games/registry.ts`. Verificar en navegador: `/games/robotron-2084/jugar` carga y la oleada 1 se puede completar. `getGame` filtra por `published`, así que ficha y `/jugar` dan 404 con `published = false`: poner `true` solo en dev durante los pasos 5–7 y devolverlo a `false` al terminar.
6. Añadir humanos, hulks, esferoides, enforcers y chispas. Verificar en navegador: oleadas 1–3 completas, con rescates y muertes.
7. Verificación completa en navegador (Playwright o manual): perder las 3 vidas, pausa (botón y `P`), FIN, guardar puntaje, "JUGAR DE NUEVO", consola limpia.
8. `update games set published = true where id = 'robotron-2084'`. Verificar: tarjeta en `/games` y home, ficha, puntaje en top 10 y pestaña en `/salon`. Borrar filas de prueba de `scores`; `get_advisors` sin advertencias nuevas.
9. Actualizar `CLAUDE.md` y `references/implemented-games.md`; `npm run lint` y `npm run build`.

---

## Acceptance criteria

- [ ] `npm run lint` y `npm run build` terminan sin errores.
- [ ] `games` contiene `robotron-2084` con `published = true` y los metadatos del spec (`sort_order` 7); `get_advisors` sin nuevas advertencias.
- [ ] La tarjeta (con `.cover-robotron-2084`), la ficha `/games/robotron-2084` y el home muestran el juego desde la BD (1 jugador, teclado, tags `CLÁSICO`/`OLEADAS`, dificultad 4, magenta, SHOOTER).
- [ ] `/games/robotron-2084/jugar` muestra el canvas 4:3 sin desborde a 375 px y 1280 px.
- [ ] `WASD` mueve a 200 px/s en 8 direcciones (la diagonal no es más rápida) y las flechas disparan en 8 direcciones sin cambiar el movimiento.
- [ ] `Espacio` mantenido dispara hacia la última dirección de movimiento; si hay flechas pulsadas, mandan las flechas.
- [ ] Flechas y `Espacio` no hacen scroll ni activan el botón PAUSA aunque tenga el foco.
- [ ] El fuego mantenido lanza una bala cada 110 ms y nunca hay más de 10 en pantalla.
- [ ] La oleada 1 tiene 12 grunts, 5 electrodos y 3 humanos; la 2 añade 1 hulk; la 3 añade 1 esferoide.
- [ ] Grunt suma 100, enforcer 150, esferoide 1000, chispa 25; electrodo 0.
- [ ] Los rescates de una oleada suman 1000, 2000, 3000, 4000, 5000 y 5000 en adelante; la racha se reinicia en cada oleada y al morir.
- [ ] Los hulks no mueren, retroceden 12 px por bala y matan humanos; una oleada termina aunque queden hulks y electrodos.
- [ ] Al perder una vida, el jugador reaparece en el centro sin enemigos a menos de 150 px y con 1000 ms de invulnerabilidad; los enemigos ya destruidos no vuelven.
- [ ] Al cruzar 25000 puntos se gana una vida (máximo 6).
- [ ] Perder la última vida emite `onLives(0)` y luego `onGameOver`, y abre el modal con el puntaje correcto.
- [ ] El HUD de React refleja puntaje, vidas, nivel y FAMILIA; sin eventos por frame.
- [ ] Pausa (botón y `P`) congela todo y detiene el rAF; reanudar sin salto ni teclas pegadas.
- [ ] FIN abre el modal con el puntaje correcto; teclear en el input (WASD, flechas, espacio) no mueve ni dispara.
- [ ] Guardar inserta en `scores` con `game_id = 'robotron-2084'`, nombre y puntaje; sin doble guardado.
- [ ] El puntaje aparece en `/games/robotron-2084` (top 10) y en una pestaña de `/salon`, sin reiniciar el servidor.
- [ ] "JUGAR DE NUEVO" empieza limpio (puntaje 0, 3 vidas, oleada 1) y FAMILIA muestra 3 desde el principio.
- [ ] Desmontar en juego cancela rAF y listeners; sin dos loops en StrictMode.
- [ ] Asteroids, Tetris, Arkanoid, Snake y Frogger sin regresión.
- [ ] Sin errores ni warnings de hydration en `/games/robotron-2084/jugar`.
- [ ] `CLAUDE.md`, `references/implemented-games.md` y `prod-setup.md` actualizados.

---

## Decisions

- **Sí:** motor desde cero con las reglas del arcade; **No:** portar código externo (no existe en `references/`).
- **Sí:** `WASD` + flechas, el equivalente en teclado de los dos joysticks originales; **No:** apuntar con mouse, que cambiaría la dificultad entre jugadores del mismo leaderboard.
- **Sí:** `Espacio` como disparo de una mano; permite jugar con teclados con ghosting y mapear después el gamepad táctil, que solo tiene una cruz y dos botones.
- **Sí:** grunts, hulks, electrodos, esferoides y enforcers; **No:** cerebros y tanques. Son dos IA más y la presión ya crece hasta la oleada 11 sin ellos.
- **Sí:** furia de los grunts; evita alargar una oleada para esperar rescates.
- **Sí:** recolocar a los supervivientes al morir; **No:** reiniciar la oleada completa (permitiría repetir puntos).
- **Sí:** tope de 6 vidas; limita la duración y mantiene legible el HUD de corazones.
- **Sí:** subpasos de 16,67 ms; las balas a 600 px/s atravesarían chispas con `dt` de 50 ms.
- **Sí:** `cat` SHOOTER y color magenta (Asteroids, el otro SHOOTER, es cyan); `.cover-robotron-2084` nueva.
- **Sí:** todos los valores de balance quedan fijados aquí, ajustables solo editando el spec.
- **No:** sonido, táctil, HiDPI ni skins (specs o subagentes aparte).
- **Sí:** publicar al final (`published = false` hasta verificar).
- **Sí:** leaderboard reutiliza `scores`/`submitScore`; **No:** tablas o columnas nuevas.
- **No:** tests automatizados; verificación manual/Playwright.

---

## Risks

| Risk | Mitigation |
| --- | --- |
| Teclados con ghosting pierden la cuarta tecla (dos de `WASD` + dos flechas). | `Espacio` como disparo alternativo reduce a tres teclas; probar diagonales en el paso 7. |
| Hasta 48 grunts, 10 balas y 150 partículas bajan el rendimiento. | Colisiones círculo a círculo (cientos por subpaso), fondo offscreen, topes de entidades, sin `shadowBlur` por entidad. |
| El jugador reaparece rodeado y pierde varias vidas seguidas. | Recolocación a ≥ 150 px, fase `spawn` de 800 ms e invulnerabilidad de 1000 ms. |
| La oleada no termina por contadores desincronizados. | Fin basado en arrays vacíos; los esferoides desaparecen tras su 4.º enforcer. |
| El stat FAMILIA se pierde al reiniciar porque `GamePlayer` vacía los stats tras `restart()`. | Emisión inicial en el primer frame del loop (`statsDirty`); criterio de aceptación. |
| Teclas pegadas tras perder el foco o pausar. | `blur` y `pause` vacían `keysDown`. |
| `dt` grande tras cambiar de pestaña. | `lastTime` se reinicia y `dt` se capa a 50 ms. |
| El id con guion y número exige comillas. | Clave `"robotron-2084"` en `ENGINES`; migración con `_`; identificadores TS `robotronDef`/`createRobotron`. |
| Doble loop o listeners por StrictMode. | `destroy` idempotente con bandera `destroyed`; criterio de aceptación. |
| Next 16 difiere del conocimiento previo. | El paso 1 consulta `node_modules/next/dist/docs/`. |

---

## What is **not** in this spec

- Controles táctiles, mouse y mando físico; HiDPI.
- Skins (classic/neon/retro).
- Sonido y música.
- Cerebros, humanos reprogramados, tanques y misiles teledirigidos.
- Reloj, portal y escolta de humanos (variante 02).
- Overlays de pausa, transición o game over dentro del canvas.
- Selector de dificultad o modos alternativos.
- Cambios de esquema Supabase o del contrato de motores.
- Tests automatizados.

Cada uno, si llega, va en su propio spec.

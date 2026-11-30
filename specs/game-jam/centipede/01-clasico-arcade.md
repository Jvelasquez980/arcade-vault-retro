# SPEC GJ-centipede-01 — Juego real: CENTIPEDE (variante: clásico arcade) (motor TS nuevo + canvas en React)

> **Status:** Propuesto
> **Depends on:** SPEC 05, SPEC 06, SPEC 07
> **Date:** 2026-11-30
> **Variant:** 01 de 2 — Centipede clásico fiel: campo de hongos, ciempiés que se divide al dispararle, araña y pulga, 3 vidas y oleadas infinitas.
> **Objective:** Crear un motor TypeScript de Centipede dibujado con primitivas, registrado en `ENGINES`, publicado en el catálogo y con leaderboard en `/games/centipede` y `/salon`.

---

## Por qué existe este spec

Variante 01 de 2 de la game jam de Centipede. Recrea el arcade de 1981: el jugador es un tirador que se mueve libremente en una **zona inferior** de 6 filas y dispara **un solo proyectil a la vez** hacia un **campo de hongos**. Un **ciempiés de 12 segmentos** baja zigzagueando: cada hongo o borde lo hace bajar una fila y girar; cada segmento abatido se convierte en hongo y **parte el ciempiés en dos**. Una **araña** merodea la zona del jugador y una **pulga** cae sembrando hongos. Hay **3 vidas** y **oleadas infinitas**. Se distingue de la variante 02 (contrarreloj de 90 s, 1 vida, disparo múltiple, combos y power-ups, sin araña ni pulga): aquí el reto es **supervivencia** con un disparo único, enemigos secundarios y gestión del campo de hongos.

**No hay código original que portar** ni assets: `references/started-games/` solo trae Asteroids, Tetris y Arkanoid, y `references/snake-assets/` es de Snake. El motor se escribe desde cero con el patrón `createX(canvas, events) → GameController` de SPEC 05/07 (referencia vigente: `lib/games/snake/engine.ts`) y se dibuja todo con formas, arcos y gradientes. No existe clase cover para este juego en `app/globals.css`; se crea `.cover-centipede`.

Decisiones fijadas por el agente (no se reabren): `id` `centipede`, título `CENTIPEDE`, `cat` `SHOOTER`, color `green`, `sort_order` **7** (siguiente libre; frogger = 5 implementado y missile-command = 6 reservado en sus specs de game jam), dificultad 3, tags `CLÁSICO` y `INSECTOS`, 1 jugador, teclado. Canvas **480×512**, rejilla de **30 columnas × 32 filas de 16 px**. **3 vidas** (`initialLives: 3`), **nivel = oleada** (`showLevel: true`), stat extra `SEGMENTOS`. El ciempiés avanza **a saltos de celda** (sin interpolación). Sin sonido, sin imágenes.

Reglas definidas por este spec: ver "Reglas del juego" en Data model. No se inventan reglas en implementación.

---

## Scope

**In:**

- Motor `lib/games/centipede/engine.ts`: sin globals de módulo; exporta `centipedeDef: GameEngineDef` con `createCentipede(canvas, events) → GameController`.
- Módulo `lib/games/centipede/rules.ts`: constantes (`COLS`, `ROWS`, `CELL`, `PLAYER_ZONE_TOP`) y funciones puras de balance (`waveConfig(wave) → { chainLength, soloHeads, stepMs }`, `spiderPoints(dist)`).
- Módulo `lib/games/centipede/draw.ts`: `drawBackground`, `drawMushroom` (según vida restante), `drawSegment` (cabeza/cuerpo), `drawPlayer`, `drawShot`, `drawSpider`, `drawFlea`, `drawExplosion` con primitivas Canvas 2D. Todos los colores salen de una constante `PALETTE` del motor (facilita el spec de skins posterior).
- Entrada `centipede` en `lib/games/registry.ts`.
- Clase `.cover-centipede` en `app/globals.css`: fondo `linear-gradient(180deg,#0a1a0a,#0a0a18)`, `::before` con 6 hongos como `radial-gradient` magenta/verde dispersos y `::after` con una fila de 5 círculos verdes encadenados (el ciempiés).
- Migración `add_game_centipede`: `insert` en `games` (`published = false`), luego `update` a `true` al verificar.
- Canvas lógico **480×512**.
- HUD de React: puntaje, **3 vidas**, **nivel** (oleada) y stat extra `segments` ("SEGMENTOS", `int`, segmentos de ciempiés vivos).
- Sin HUD nativo de texto en el canvas.
- Controles: `←↑→↓` y `WASD` mueven al tirador; `Espacio` dispara (mantenerlo dispara automáticamente en cuanto no hay proyectil en pantalla). `P` (pausa) la maneja React.
- Leaderboard: sin cambios de código; usa `submitScore` y `scores.game_id = 'centipede'`.
- Actualizar `CLAUDE.md` (lista de motores y specs) y `references/implemented-games.md` (fila `centipede`).

**Out of scope (para specs futuras):**

- Controles táctiles / gamepad virtual (`touch` en el def; lo añade `mobile-porter`), mouse/trackball, HiDPI.
- Skins (`skins.ts`; lo añade `skin-designer`).
- Sonido y música.
- Escorpión y hongos envenenados, cambio de paleta por oleada del arcade.
- Animación suave del ciempiés entre celdas.
- Selector de dificultad o modos.
- Cambios de esquema Supabase y del contrato `GameEvents`.
- Tests automatizados (no hay runner).

---

## Data model

Fila de catálogo:

    insert into public.games
      (id, title, short, long, cat, color, cover, players_min, players_max, controls, tags, difficulty, sort_order, published)
    values
      ('centipede', 'CENTIPEDE', 'Frena al ciempiés antes de que te alcance.',
       'Muévete por la franja inferior con las flechas o WASD y dispara con Espacio. El ciempiés baja zigzagueando entre los hongos y cada segmento que abates se convierte en hongo y lo parte en dos. Cuidado con la araña que salta por tu zona y con la pulga que cae sembrando hongos. Tienes tres vidas y las oleadas no terminan.',
       'SHOOTER', 'green', 'cover-centipede', 1, 1, '{keyboard}', '{CLÁSICO,INSECTOS}', 3, 7, false);

Definición del motor:

    export const centipedeDef: GameEngineDef = {
      width: 480, height: 512,
      initialLives: 3,
      showLevel: true,
      stats: [{ key: "segments", label: "SEGMENTOS", color: "green", format: "int" }],
      create: createCentipede,
    };

Estado interno (dentro de `createCentipede`): `mushrooms: Map<number, number>` (clave `row * COLS + col` → vida 1–4), `segments: { col, row, dx: 1 | -1, dy: 1 | -1, head: boolean }[]` (agrupados en cadenas por orden: cada cadena es un tramo contiguo que empieza en una cabeza), `stepAcc`, `player { x, y }`, `shot { x, y } | null`, `spider { x, y, vx, vy } | null`, `spiderTimer`, `flea { x, y, vy, hp } | null`, `fleaTimer`, `edgeHeadTimer`, `explosions: { x, y, age }[]`, `keysDown: Set<string>`, `wave`, `lives`, `score`, `nextLifeAt`, `phase: "play" | "dying"`, `phaseMs`, `paused`, `finished`, `lastTime`, `rafId`, `destroyed`.

Convenciones fijas (heredadas de SPEC 05):

- Eventos solo al cambiar el valor, nunca por frame: `onScore`, `onLives`, `onLevel` (oleada), `onStat("segments", n)`. Al iniciar/reiniciar se emiten `onScore(0)`, `onLives(3)`, `onLevel(1)`, `onStat("segments", 12)`.
- `onStat("segments", 0)` oculta el stat en el HUD (contrato de `onStat`); ocurre solo durante el instante entre limpiar una oleada y generar la siguiente.
- Game over: `onLives(0)` y luego `onGameOver(score)`; el motor deja de actualizar y de reaccionar a teclas. El último frame queda en el canvas.
- Se ignoran `keydown/keyup` con target `input/textarea/select`; `preventDefault` en flechas y `Espacio` solo con el juego activo y sin pausa. Movimiento y disparo usan `keysDown` (estado mantenido); `e.repeat` se ignora.
- Pausa/blur/destroy vacían `keysDown`; al reanudar se reinicia `lastTime` y `stepAcc = 0`; `dt` capado a **50 ms**. `blur` vacía `keysDown` (no emite eventos).
- `destroy()` idempotente y seguro en StrictMode; cancela rAF y listeners (`keydown`, `keyup`, `blur`). No hay recursos asíncronos: el loop arranca en `create`.
- Sin overlays de pausa, transición de oleada ni game over dentro del canvas.

**Reglas del juego:**

- **Rejilla:** 30 columnas × 32 filas de 16 px (`col` 0–29, `row` 0–31). La **zona del jugador** son las filas **26–31** (`y ∈ [416, 512)`).
- **Hongos:** al iniciar la partida se colocan **45** hongos en celdas aleatorias distintas de las filas **1–25**. Cada hongo tiene **4** de vida; cada impacto resta 1 (se dibuja más pequeño: 16/13/10/7 px de diámetro de sombrero) y a 0 desaparece y suma **1** punto. Los hongos persisten entre oleadas.
- **Tirador:** caja de colisión 12×12 px, empieza centrado en (240, 488). Se mueve a **180 px/s** en cada eje (diagonales sin normalizar), limitado a `x ∈ [6, 474]`, `y ∈ [422, 506]`. No atraviesa hongos: el movimiento se resuelve por eje y se cancela en el eje que solaparía un hongo.
- **Disparo:** **un único proyectil** en pantalla. Con `Espacio` mantenido y sin proyectil activo, sale uno desde la punta del tirador. Proyectil de 2×8 px a **900 px/s** hacia arriba. Impacta lo primero que toque (hongo, segmento, pulga o araña) y desaparece; si sale por arriba, desaparece.
- **Oleada `w`** (`waveConfig`):
  - `soloHeads = min(w − 1, 6)` y `chainLength = 12 − soloHeads` (siempre 12 segmentos en total).
  - La cadena aparece en la fila 0 con la cabeza en `col 15` moviéndose a la derecha (`dx = 1`, `dy = 1`) y el cuerpo extendido hacia la izquierda fuera del borde, entrando celda a celda. Cada cabeza suelta aparece en la fila 0 en una columna aleatoria con `dx` aleatorio.
  - Paso: todos los segmentos avanzan **una celda** cada `stepMs = max(40, 70 − 5 × (w − 1))` ms (oleada 1: 70 ms, oleada 7+: 40 ms).
- **Movimiento del ciempiés:** cada cabeza intenta avanzar a `col + dx`. Si esa celda está fuera de la rejilla o tiene hongo, en su lugar se mueve a `row + dy` (misma columna) e invierte `dx`. Si `row + dy` sale de los límites de su rango vertical, invierte `dy` antes de moverse: hacia abajo baja hasta la fila 31; una vez en la zona del jugador rebota entre las filas **26 y 31**. Los segmentos de cuerpo ocupan en cada paso la celda anterior del segmento que les precede en su cadena.
- **Cabezas de refuerzo:** mientras algún segmento esté en la zona del jugador, cada **5000 ms** entra una cabeza suelta por el borde izquierdo o derecho (aleatorio) en la fila 26, moviéndose hacia el interior. Cuenta en `segments`.
- **Impacto en segmento:** el segmento muere, en su celda aparece un hongo nuevo de vida 4 (si la celda ya tenía uno, no cambia) y el segmento que lo seguía (si existe) pasa a ser cabeza con su `dx`/`dy` actual, formando una cadena nueva. Puntos: cabeza **100**, cuerpo **10**. `onStat("segments", vivos)`.
- **Fin de oleada:** al morir el último segmento, `wave + 1`, `onLevel(wave)`, se genera la oleada siguiente de inmediato y `onStat("segments", 12)`. Araña y pulga activas siguen.
- **Araña:** la primera aparece **4000 ms** después de empezar la partida; luego **6000 ms** después de que la anterior muera o salga. Entra por el borde izquierdo o derecho (aleatorio) en `y = 440`, con `vx` **120 px/s** hacia el interior y `vy` **140 px/s** que se invierte al tocar `y = 420` o `y = 500` (zigzag). Caja 20×12 px. Elimina sin puntos los hongos que toca. Sale al cruzar el borde opuesto. Al abatirla (1 impacto): **900** si la distancia entre centros araña–tirador es `< 32 px`, **600** si es `< 64 px`, **300** en otro caso (`spiderPoints`).
- **Pulga:** solo desde la oleada **2**. Cada **3000 ms**, si no hay pulga y hay menos de **5** hongos en la zona del jugador, aparece una en `y = 0` en una columna aleatoria y cae a **320 px/s**. Al entrar en cada celda de las filas 1–30 sin hongo, con probabilidad **25 %** deja un hongo de vida 4. Caja 12×12 px. Necesita **2** impactos: el primero duplica su velocidad a 640 px/s; el segundo la mata y suma **200**. Desaparece al salir por abajo.
- **Muerte del tirador:** contacto (solape de cajas; segmento = caja de 14×14 centrada en su celda) con un segmento, la araña o la pulga. `lives − 1`, `onLives(lives)`. Si `lives = 0` → `onGameOver(score)` inmediatamente. Si no, `phase = "dying"` durante **1500 ms** (todo congelado salvo la explosión del tirador, 16 partículas que se expanden). Después: cada hongo con vida < 4 se restaura a 4 y suma **5** puntos; los segmentos vivos (n) se reemplazan por una sola cadena de n segmentos en la fila 0 como al empezar oleada; se eliminan araña, pulga y proyectil; se reinician `spiderTimer` (6000 ms) y `fleaTimer`; el tirador vuelve a (240, 488).
- **Vida extra:** cada **12000** puntos (`nextLifeAt` 12000, 24000, …) `lives + 1`, máximo **6**; `onLives(lives)`.
- **Dibujo:** fondo `#000`. Hongos: sombrero semicircular `#ff2bd6` con borde `#39ff14` y tallo `#39ff14`. Cabeza `#ffe600` con ojos `#000`; cuerpo círculos `#39ff14` de 14 px con borde `#1fae0c`. Tirador: cabeza redonda `#00f5ff` de 12 px con punta blanca. Proyectil `#ffffff`. Araña: cuerpo elíptico `#ff8800` con 8 patas de línea. Pulga: gota `#00f5ff`. Explosiones: círculos `#ffffff` → `#ffe600` que se desvanecen en 300 ms.

---

## Implementation plan

1. Leer `node_modules/next/dist/docs/01-app/` según `AGENTS.md` y `lib/games/snake/engine.ts` (patrón vigente). Crear `.cover-centipede` en `app/globals.css`. Aplicar migración `add_game_centipede` con `published = false` (`mcp__supabase__apply_migration`) y registrarla en la tabla de `references/production/prod-setup.md`. Verificar: `execute_sql` `select * from games where id = 'centipede'` muestra la fila; `npm run build`.
2. Crear `lib/games/centipede/rules.ts`. Verificar: `npm run lint`; `waveConfig(1)` da cadena 12, 0 sueltas, 70 ms; `waveConfig(8)` da cadena 6, 6 sueltas, 40 ms; `spiderPoints(20)` = 900, `spiderPoints(50)` = 600, `spiderPoints(100)` = 300.
3. Crear `lib/games/centipede/draw.ts`. Verificar: `npm run lint`.
4. Crear `lib/games/centipede/engine.ts` y exportar `centipedeDef`. Verificar: `npm run lint` y `npm run build`.
5. Registrar `centipede` en `lib/games/registry.ts`. Verificar: `/games/centipede/jugar` carga el canvas (con `published = false` la ficha da 404; probar `/jugar`).
6. Verificación en navegador (Playwright o manual): moverse y chocar con hongos, disparar (un solo proyectil), romper un hongo en 4 impactos, partir el ciempiés, limpiar la oleada 1 (nivel 2 y aparece una cabeza suelta), abatir araña a distintas distancias, ver pulga en oleada 2, morir (restauración de hongos +5 c/u y reaparición del ciempiés arriba), perder las 3 vidas, pausa (botón y `P`), FIN, guardar puntaje, "JUGAR DE NUEVO", consola limpia.
7. `update games set published = true where id = 'centipede'`. Verificar: tarjeta en `/games` y home, ficha, puntaje en top 10 y pestaña en `/salon`. Borrar filas de prueba de `scores`; `get_advisors` sin advertencias nuevas.
8. Actualizar `CLAUDE.md` y `references/implemented-games.md`; `npm run lint` y `npm run build`.

---

## Acceptance criteria

- [ ] `npm run lint` y `npm run build` terminan sin errores.
- [ ] `games` contiene `centipede` con `published = true` y los metadatos del spec (`sort_order` 7); `get_advisors` sin nuevas advertencias.
- [ ] La tarjeta (con `.cover-centipede`), la ficha `/games/centipede` y el home muestran el juego desde la BD (1 jugador, teclado, tags `CLÁSICO`/`INSECTOS`, dificultad 3, color verde, categoría SHOOTER).
- [ ] `/games/centipede/jugar` muestra el canvas 480×512 sin desborde a 375 px y 1280 px.
- [ ] La partida empieza con 45 hongos en las filas 1–25, un ciempiés de 12 segmentos entrando por la fila 0 y el tirador en (240, 488).
- [ ] Flechas y `WASD` mueven al tirador a 180 px/s solo dentro de las filas 26–31, sin atravesar hongos; flechas y `Espacio` no hacen scroll.
- [ ] Nunca hay más de un proyectil en pantalla; mantener `Espacio` dispara de nuevo en cuanto el anterior desaparece.
- [ ] Un hongo desaparece al 4.º impacto y suma 1 punto.
- [ ] Al chocar con hongo o borde, la cabeza baja una fila y gira; en la zona del jugador rebota entre las filas 26 y 31.
- [ ] Abatir una cabeza suma 100 y un cuerpo 10; el segmento deja un hongo y el ciempiés se parte en dos cadenas con cabeza propia.
- [ ] Al limpiar la oleada 1 el nivel del HUD pasa a 2 y la nueva oleada trae cadena de 11 + 1 cabeza suelta, a 65 ms por paso; SEGMENTOS vuelve a 12.
- [ ] La araña aparece a los 4000 ms, zigzaguea entre `y = 420` y `500`, se come hongos y vale 900/600/300 según la distancia (< 32, < 64, resto).
- [ ] La pulga solo aparece desde la oleada 2 con menos de 5 hongos en la zona del jugador, siembra hongos, acelera al primer impacto y vale 200 al segundo.
- [ ] Tocar un segmento, la araña o la pulga quita una vida; tras 1500 ms los hongos dañados se restauran (+5 c/u) y el ciempiés restante reaparece arriba.
- [ ] Cada 12000 puntos se gana una vida (máximo 6).
- [ ] Perder la 3.ª vida emite `onLives(0)` y luego `onGameOver` y abre el modal con el puntaje correcto.
- [ ] El HUD de React refleja puntaje, vidas, nivel (oleada) y SEGMENTOS; sin eventos por frame.
- [ ] Pausa (botón y `P`) congela ciempiés, araña, pulga, proyectil y temporizadores; reanudar sin salto ni pasos dobles.
- [ ] FIN y game over natural abren el modal con el puntaje correcto; teclear en el input (flechas, `WASD`, espacio) no mueve ni dispara.
- [ ] Guardar inserta en `scores` con `game_id = 'centipede'`, nombre y puntaje; sin doble guardado.
- [ ] El puntaje aparece en `/games/centipede` (top 10) y en una pestaña de `/salon`, sin reiniciar el servidor.
- [ ] "JUGAR DE NUEVO" empieza limpio (puntaje 0, 3 vidas, oleada 1, 45 hongos nuevos, 12 segmentos, sin araña ni pulga).
- [ ] Desmontar en juego cancela rAF y listeners; sin dos loops en StrictMode.
- [ ] Asteroids, Tetris, Arkanoid, Snake y Frogger sin regresión.
- [ ] Sin errores ni warnings de hydration en `/games/centipede/jugar`.
- [ ] `CLAUDE.md` y `references/implemented-games.md` listan el nuevo juego.

---

## Decisions

- **Sí:** motor nuevo desde cero con reglas del arcade clásico; **No:** portar código externo (no existe en `references/`).
- **Sí:** todo dibujado con primitivas Canvas 2D; **No:** sprites ni imágenes (sin carga asíncrona, el loop arranca en `create`).
- **Sí:** un solo proyectil en pantalla con autofire al mantener `Espacio`; es la restricción que da tensión al original. **No:** disparo múltiple (es la variante 02).
- **Sí:** ciempiés a saltos de celda sobre la rejilla; **No:** interpolación suave (colisiones con hongos triviales y deterministas).
- **Sí:** araña y pulga; **No:** escorpión ni hongos envenenados (más reglas de movimiento; spec aparte).
- **Sí:** 3 vidas, vida extra cada 12000 (máx. 6) y restauración de hongos al morir, como el original.
- **Sí:** oleada como nivel (`showLevel: true`) y stat `SEGMENTOS` (cuánto queda de la oleada).
- **Sí:** 12 segmentos por oleada con cabezas sueltas crecientes y paso más corto; valores fijados en este spec, ajustables solo editándolo.
- **Sí:** `cat` SHOOTER y color verde (ciempiés; distingue de Asteroids, cyan); **Sí:** `.cover-centipede` nueva.
- **Sí:** canvas 480×512 (rejilla 30×32 de 16 px, proporción vertical del arcade).
- **No:** sonido, táctil, mouse/trackball, HiDPI, skins (specs/subagentes aparte).
- **Sí:** publicar al final (`published = false` hasta verificar).
- **Sí:** leaderboard reutiliza `scores`/`submitScore`; **No:** tablas o columnas nuevas.
- **No:** tests automatizados; verificación manual/Playwright.

---

## Risks

| Risk                                                                                   | Mitigation                                                                                                              |
| -------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| El ciempiés queda atascado (hongo bajo la cabeza al bajar, o cadena encerrada).        | Al bajar se ignora el hongo de la celda destino (la cabeza puede bajar sobre un hongo); solo el avance horizontal bloquea. |
| Las cadenas se desincronizan al partir el ciempiés.                                    | Cada segmento guarda su celda previa; la nueva cabeza hereda `dx`/`dy` y el resto de su tramo la sigue sin recálculos.    |
| El tirador queda atrapado entre hongos de su zona.                                     | Hongos iniciales solo en filas 1–25; la araña se come hongos y la pulga solo aparece si hay menos de 5 en la zona.        |
| Emitir `onStat("segments")` o `onScore` por frame satura React.                        | Emitir solo en impactos, cambio de oleada, cabezas de refuerzo, muerte y vida extra.                                     |
| `dt` grande tras pausar o cambiar de pestaña provoca varios pasos del ciempiés de golpe. | `lastTime` y `stepAcc` se reinician al reanudar y tras blur; `dt` capado a 50 ms.                                       |
| Flechas, `WASD` o espacio interfieren con el input del modal.                          | Ignorar `input/textarea/select`; `preventDefault` solo con juego activo y sin pausa.                                    |
| Tecla "pegada" tras perder foco.                                                       | `blur` y `pause` vacían `keysDown`.                                                                                     |
| Doble loop / listeners por StrictMode.                                                 | `destroy` idempotente con bandera `destroyed`; criterio de aceptación.                                                  |
| Next 16 difiere del conocimiento previo.                                               | Paso 1 consulta `node_modules/next/dist/docs/`.                                                                         |

---

## What is **not** in this spec

- Controles táctiles, gamepad virtual, mouse/trackball y móvil; HiDPI.
- Skins (classic/neon/retro).
- Sonido y música.
- Escorpión, hongos envenenados y cambios de paleta por oleada.
- Animación suave del ciempiés entre celdas.
- HUD nativo de texto dentro del canvas y overlays de pausa/transición/game over.
- Selector de dificultad o modos alternativos.
- Cambios de esquema Supabase o del contrato de motores.
- Tests automatizados.

Cada uno, si llega, va en su propio spec.

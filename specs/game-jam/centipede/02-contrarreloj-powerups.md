# SPEC GJ-centipede-02 — Juego real: CENTIPEDE (variante: contrarreloj con power-ups) (motor TS nuevo + canvas en React)

> **Status:** Propuesto
> **Depends on:** SPEC 05, SPEC 06, SPEC 07
> **Date:** 2026-11-30
> **Variant:** 02 de 2 — Centipede moderno contrarreloj: 90 s y 1 vida, disparo múltiple, multiplicador por racha de aciertos, power-ups que sueltan las cabezas y segundos extra por ciempiés eliminado.
> **Objective:** Crear un motor TypeScript de Centipede dibujado con primitivas, registrado en `ENGINES`, publicado en el catálogo y con leaderboard en `/games/centipede` y `/salon`.

---

## Por qué existe este spec

Variante 02 de 2 de la game jam de Centipede. Conserva el núcleo reconocible (campo de hongos, ciempiés que baja zigzagueando y se parte al dispararle, segmentos que se vuelven hongos) pero cambia el objetivo: la partida es una **carrera contra un reloj de 90 s**. Cada ciempiés eliminado entero **suma 8 s** y trae uno más largo y rápido; los aciertos seguidos suben un **multiplicador ×1–×5** que se pierde al fallar un disparo; las cabezas abatidas pueden soltar **power-ups** (ráfaga, disparo triple, congelar, reloj). Hay **1 sola vida**: tocar el ciempiés termina la partida. Se distingue de la variante 01 (supervivencia clásica con 3 vidas, un único proyectil, araña y pulga, oleadas infinitas): aquí el reto es **velocidad y precisión** para exprimir el tiempo, sin enemigos secundarios.

**No hay código original que portar** ni assets: `references/started-games/` solo trae Asteroids, Tetris y Arkanoid, y `references/snake-assets/` es de Snake. El motor se escribe desde cero con el patrón `createX(canvas, events) → GameController` de SPEC 05/07 (referencia vigente: `lib/games/snake/engine.ts`) y se dibuja todo con formas, arcos y gradientes. No existe clase cover para este juego en `app/globals.css`; se crea `.cover-centipede`.

Decisiones fijadas por el agente (no se reabren): `id` `centipede`, título `CENTIPEDE`, `cat` `ARCADE`, color `magenta`, `sort_order` **7** (siguiente libre; frogger = 5 implementado y missile-command = 6 reservado en sus specs de game jam), dificultad 3, tags `CONTRARRELOJ` y `POWER-UPS`, 1 jugador, teclado. Canvas **600×600**, rejilla de **25 columnas × 25 filas de 24 px**. **1 vida** (`initialLives: 1`), **nivel = número de ciempiés en curso** (`showLevel: true`), stats extra `TIEMPO` y `COMBO`. El ciempiés avanza **a saltos de celda**. Sin sonido, sin imágenes.

Reglas definidas por este spec: ver "Reglas del juego" en Data model. No se inventan reglas en implementación.

---

## Scope

**In:**

- Motor `lib/games/centipede/engine.ts`: sin globals de módulo; exporta `centipedeDef: GameEngineDef` con `createCentipede(canvas, events) → GameController`.
- Módulo `lib/games/centipede/rules.ts`: constantes (`COLS`, `ROWS`, `CELL`, `PLAYER_ZONE_TOP`, `START_TIME`, `MAX_TIME`) y funciones puras de balance (`centipedeConfig(n) → { length, stepMs }`, `comboMult(streak)`, `POWERUPS` con duración de cada uno).
- Módulo `lib/games/centipede/draw.ts`: `drawBackground`, `drawMushroom` (según vida restante), `drawSegment` (cabeza/cuerpo, tinte azul si está congelado), `drawPlayer` (aura según power-up activo), `drawShot`, `drawCapsule` (letra del power-up), `drawPopup` (texto flotante de puntos, parte del escenario), `drawExplosion` con primitivas Canvas 2D. Todos los colores salen de una constante `PALETTE` del motor (facilita el spec de skins posterior).
- Entrada `centipede` en `lib/games/registry.ts`.
- Clase `.cover-centipede` en `app/globals.css`: fondo `radial-gradient(circle at 50% 30%,#2a0030,#0a0a18)`, `::before` con 6 hongos como `radial-gradient` verde/magenta dispersos y `::after` con una fila de 5 círculos magenta encadenados y un anillo amarillo (reloj).
- Migración `add_game_centipede`: `insert` en `games` (`published = false`), luego `update` a `true` al verificar.
- Canvas lógico **600×600**.
- HUD de React: puntaje, **1 vida**, **nivel** (ciempiés en curso) y stats extra `time` ("TIEMPO", `int`, segundos restantes redondeados hacia arriba) y `combo` ("COMBO", `int`, multiplicador actual 1–5).
- Sin HUD nativo de texto en el canvas, salvo los textos flotantes de puntos (`+50`, `+8s`) que forman parte del escenario.
- Controles: `←↑→↓` y `WASD` mueven al tirador; `Espacio` dispara (mantenerlo dispara en ráfaga según la cadencia). `P` (pausa) la maneja React.
- Leaderboard: sin cambios de código; usa `submitScore` y `scores.game_id = 'centipede'`.
- Actualizar `CLAUDE.md` (lista de motores y specs) y `references/implemented-games.md` (fila `centipede`).

**Out of scope (para specs futuras):**

- Controles táctiles / gamepad virtual (`touch` en el def; lo añade `mobile-porter`), mouse, HiDPI.
- Skins (`skins.ts`; lo añade `skin-designer`).
- Sonido y música.
- Araña, pulga, escorpión y hongos envenenados.
- Más de una vida, escudos o power-ups de invulnerabilidad.
- Animación suave del ciempiés entre celdas.
- Selector de dificultad o duración.
- Cambios de esquema Supabase y del contrato `GameEvents`.
- Tests automatizados (no hay runner).

---

## Data model

Fila de catálogo:

    insert into public.games
      (id, title, short, long, cat, color, cover, players_min, players_max, controls, tags, difficulty, sort_order, published)
    values
      ('centipede', 'CENTIPEDE', 'Caza ciempiés contra el reloj.',
       'Tienes 90 segundos y una sola vida. Muévete por la franja inferior con las flechas o WASD y dispara con Espacio al ciempiés que baja entre los hongos: cada segmento abatido se vuelve hongo y lo parte en dos. Encadena aciertos para subir el combo hasta x5, recoge los power-ups que sueltan las cabezas y elimina ciempiés enteros para ganar 8 segundos. Si te toca, se acabó.',
       'ARCADE', 'magenta', 'cover-centipede', 1, 1, '{keyboard}', '{CONTRARRELOJ,POWER-UPS}', 3, 7, false);

Definición del motor:

    export const centipedeDef: GameEngineDef = {
      width: 600, height: 600,
      initialLives: 1,
      showLevel: true,
      stats: [
        { key: "time", label: "TIEMPO", color: "yellow", format: "int" },
        { key: "combo", label: "COMBO", color: "magenta", format: "int" },
      ],
      create: createCentipede,
    };

Estado interno (dentro de `createCentipede`): `mushrooms: Map<number, number>` (clave `row * COLS + col` → vida 1–3), `segments: { col, row, dx: 1 | -1, dy: 1 | -1, head: boolean }[]` (agrupados en cadenas contiguas que empiezan en una cabeza), `stepAcc`, `player { x, y }`, `shots: { x, y, vx }[]`, `fireCooldown`, `capsules: { x, y, kind }[]`, `power: { kind: "rapid" | "triple", msLeft } | null`, `freezeMs`, `popups: { x, y, text, age }[]`, `explosions: { x, y, age }[]`, `keysDown: Set<string>`, `centipedeN` (nivel), `timeLeftMs`, `lastTimeSec` (último valor emitido de TIEMPO), `streak`, `combo`, `regrowTimer`, `score`, `paused`, `finished`, `lastTime`, `rafId`, `destroyed`.

Convenciones fijas (heredadas de SPEC 05):

- Eventos solo al cambiar el valor, nunca por frame: `onScore`, `onLives`, `onLevel`, `onStat("time", s)` (solo cuando cambia `Math.ceil(timeLeftMs / 1000)`), `onStat("combo", m)`. Al iniciar/reiniciar se emiten `onScore(0)`, `onLives(1)`, `onLevel(1)`, `onStat("time", 90)`, `onStat("combo", 1)`.
- `onStat("time", 0)` oculta el stat en el HUD (contrato de `onStat`); coincide con el fin de partida.
- Game over por contacto: `onLives(0)` y luego `onGameOver(score)`. Game over por tiempo agotado: `onStat("time", 0)` y luego `onGameOver(score)` sin cambiar vidas (como la victoria de Snake). En ambos casos el motor deja de actualizar y de reaccionar a teclas; el último frame queda en el canvas.
- Se ignoran `keydown/keyup` con target `input/textarea/select`; `preventDefault` en flechas y `Espacio` solo con el juego activo y sin pausa. Movimiento y disparo usan `keysDown` (estado mantenido); `e.repeat` se ignora.
- Pausa/blur/destroy vacían `keysDown`; al reanudar se reinicia `lastTime` y `stepAcc = 0`; `dt` capado a **50 ms**. El reloj de partida, los power-ups y la congelación solo descuentan tiempo mientras el juego corre (en pausa no corren).
- `destroy()` idempotente y seguro en StrictMode; cancela rAF y listeners (`keydown`, `keyup`, `blur`). No hay recursos asíncronos: el loop arranca en `create`.
- Sin overlays de pausa, transición ni game over dentro del canvas.

**Reglas del juego:**

- **Rejilla:** 25 columnas × 25 filas de 24 px (`col` 0–24, `row` 0–24). La **zona del jugador** son las filas **19–24** (`y ∈ [456, 600)`).
- **Reloj:** empieza en **90 s** (`START_TIME`), baja en tiempo real; máximo **99 s** (`MAX_TIME`, el excedente se pierde). A 0 termina la partida.
- **Hongos:** al iniciar la partida se colocan **40** hongos en celdas aleatorias distintas de las filas **1–18**. Cada hongo tiene **3** de vida; cada impacto resta 1 (sombrero 22/16/10 px) y a 0 desaparece y suma **1** punto (sin multiplicador). **Rebrote:** cada **10000 ms** aparecen **3** hongos nuevos en celdas libres aleatorias de las filas 1–18 (sin ocupar celdas con segmento).
- **Tirador:** caja de colisión 16×16 px, empieza centrado en (300, 576). Se mueve a **240 px/s** en cada eje (diagonales normalizadas a 240 px/s), limitado a `x ∈ [8, 592]`, `y ∈ [464, 592]`. No atraviesa hongos (movimiento resuelto por eje).
- **Disparo:** con `Espacio` mantenido sale un proyectil cada **150 ms** (`fireCooldown`), máximo **3** en pantalla (si hay 3, se espera). Proyectil de 3×10 px a **960 px/s** hacia arriba. Impacta lo primero que toque (hongo o segmento) y desaparece.
- **Ciempiés `n`** (`centipedeConfig`): `length = min(10 + (n − 1), 16)` segmentos y paso `stepMs = max(45, 90 − 5 × (n − 1))` ms (ciempiés 1: 10 segmentos a 90 ms; ciempiés 10+: 45 ms). Aparece en la fila 0 con la cabeza en `col 12` hacia la derecha y el cuerpo entrando desde el borde izquierdo. Solo hay un ciempiés (con sus fragmentos) a la vez.
- **Movimiento del ciempiés:** cada cabeza intenta avanzar a `col + dx`. Si esa celda está fuera de la rejilla o tiene hongo, se mueve a `row + dy` (misma columna, aunque haya hongo) e invierte `dx`. Hacia abajo llega a la fila 24; en la zona del jugador rebota entre las filas **19 y 24** invirtiendo `dy`. Los segmentos de cuerpo ocupan en cada paso la celda anterior del segmento que les precede.
- **Impacto en segmento:** el segmento muere, en su celda aparece un hongo de vida 3 (si ya había uno, no cambia) y el que lo seguía pasa a ser cabeza con su `dx`/`dy`. Puntos: cabeza **50 × combo**, cuerpo **10 × combo**; `streak + 1`.
- **Combo:** `comboMult(streak) = min(1 + Math.floor(streak / 5), 5)` (5 aciertos ×2, 10 ×3, 15 ×4, 20+ ×5). Solo cuentan como acierto los impactos en segmentos; un impacto en hongo no suma ni rompe la racha. Un proyectil que **sale por arriba** sin impactar pone `streak = 0` (combo ×1). `onStat("combo", m)` solo cuando cambia `m`.
- **Ciempiés eliminado:** al morir el último segmento: **+8 s** de reloj (con tope 99), bonus **500 × combo**, popup `+8s`, `centipedeN + 1`, `onLevel(centipedeN)` y el siguiente aparece tras **800 ms**.
- **Power-ups:** al abatir una **cabeza**, probabilidad **20 %** de soltar una cápsula (círculo de 16 px con letra) en su posición, que cae a **120 px/s** y desaparece al salir por abajo. Tipo uniforme entre 4. Recogerla (solape con el tirador) suma **50** puntos (sin multiplicador) y aplica:
  - `R` **Ráfaga** (`rapid`): cadencia 70 ms y máximo 6 proyectiles en pantalla durante **8000 ms**.
  - `T` **Triple** (`triple`): cada disparo lanza 3 proyectiles con `vx` −240, 0 y +240 px/s durante **8000 ms** (el máximo en pantalla sube a 9; cada uno de los 3 cuenta por separado para la racha).
  - `C` **Congelar**: el ciempiés no avanza durante **3000 ms** (`freezeMs`; los segmentos se dibujan con tinte `#66ccff`). El contacto sigue siendo mortal.
  - `+` **Reloj**: **+5 s** al instante (tope 99), popup `+5s`.
  - Ráfaga y Triple son excluyentes: recoger uno reemplaza al activo y reinicia su duración. Congelar recogido con congelación activa reinicia a 3000 ms.
- **Muerte:** solape de la caja del tirador con un segmento (caja 20×20 centrada en su celda) → `onLives(0)` y `onGameOver(score)` inmediatamente.
- **Dibujo:** fondo `#08000c` con rejilla tenue `#1a0a22` y franja de la zona del jugador `#120018`. Hongos: sombrero `#39ff14` con borde `#ff2bd6` y tallo `#ff2bd6`. Cabeza `#ffe600` con ojos `#000`; cuerpo círculos `#ff2bd6` de 20 px con borde `#a0008a`. Tirador: nave triangular `#00f5ff` (aura `#ffe600` con Ráfaga, `#39ff14` con Triple). Proyectiles `#ffffff`. Cápsulas: círculo `#00f5ff` con letra negra en `bold 12px monospace`. Popups en `#ffe600`, suben 30 px y se desvanecen en 600 ms. Explosiones: círculos `#ffffff` → `#ff2bd6` en 300 ms.

---

## Implementation plan

1. Leer `node_modules/next/dist/docs/01-app/` según `AGENTS.md` y `lib/games/snake/engine.ts` (patrón vigente). Crear `.cover-centipede` en `app/globals.css`. Aplicar migración `add_game_centipede` con `published = false` (`mcp__supabase__apply_migration`) y registrarla en la tabla de `references/production/prod-setup.md`. Verificar: `execute_sql` `select * from games where id = 'centipede'` muestra la fila; `npm run build`.
2. Crear `lib/games/centipede/rules.ts`. Verificar: `npm run lint`; `centipedeConfig(1)` da 10 segmentos a 90 ms, `centipedeConfig(10)` da 16 a 45 ms; `comboMult(4)` = 1, `comboMult(5)` = 2, `comboMult(30)` = 5.
3. Crear `lib/games/centipede/draw.ts`. Verificar: `npm run lint`.
4. Crear `lib/games/centipede/engine.ts` y exportar `centipedeDef`. Verificar: `npm run lint` y `npm run build`.
5. Registrar `centipede` en `lib/games/registry.ts`. Verificar: `/games/centipede/jugar` carga el canvas (con `published = false` la ficha da 404; probar `/jugar`).
6. Verificación en navegador (Playwright o manual): moverse sin atravesar hongos, disparo en ráfaga (máx. 3), romper un hongo en 3 impactos, partir el ciempiés, subir combo a ×2 con 5 aciertos y perderlo con un fallo, recoger cada power-up (forzar `Math.random` en consola si hace falta), eliminar un ciempiés (+8 s, nivel 2, siguiente más largo), rebrote de hongos, agotar el tiempo (game over sin perder vida), morir por contacto (vidas 0), pausa (botón y `P`) sin que corra el reloj, FIN, guardar puntaje, "JUGAR DE NUEVO", consola limpia.
7. `update games set published = true where id = 'centipede'`. Verificar: tarjeta en `/games` y home, ficha, puntaje en top 10 y pestaña en `/salon`. Borrar filas de prueba de `scores`; `get_advisors` sin advertencias nuevas.
8. Actualizar `CLAUDE.md` y `references/implemented-games.md`; `npm run lint` y `npm run build`.

---

## Acceptance criteria

- [ ] `npm run lint` y `npm run build` terminan sin errores.
- [ ] `games` contiene `centipede` con `published = true` y los metadatos del spec (`sort_order` 7); `get_advisors` sin nuevas advertencias.
- [ ] La tarjeta (con `.cover-centipede`), la ficha `/games/centipede` y el home muestran el juego desde la BD (1 jugador, teclado, tags `CONTRARRELOJ`/`POWER-UPS`, dificultad 3, color magenta, categoría ARCADE).
- [ ] `/games/centipede/jugar` muestra el canvas 1:1 sin desborde a 375 px y 1280 px.
- [ ] La partida empieza con 90 s, 40 hongos en las filas 1–18, un ciempiés de 10 segmentos a 90 ms por paso y el tirador en (300, 576).
- [ ] Flechas y `WASD` mueven al tirador a 240 px/s solo dentro de las filas 19–24, sin atravesar hongos; flechas y `Espacio` no hacen scroll.
- [ ] Mantener `Espacio` dispara cada 150 ms con un máximo de 3 proyectiles en pantalla.
- [ ] Un hongo desaparece al 3.er impacto; cada 10 s brotan 3 hongos nuevos en las filas 1–18.
- [ ] Abatir una cabeza suma 50 × combo y un cuerpo 10 × combo; el segmento deja un hongo y el ciempiés se parte.
- [ ] El combo pasa a ×2 tras 5 aciertos seguidos y llega como máximo a ×5; un proyectil que sale por arriba lo devuelve a ×1; impactar un hongo no lo cambia.
- [ ] Eliminar el ciempiés entero suma 500 × combo y 8 s (tope 99), sube el nivel del HUD y el siguiente aparece tras 800 ms con un segmento más y 5 ms menos por paso.
- [ ] Las cápsulas caen a 120 px/s; Ráfaga (70 ms, máx. 6) y Triple (3 proyectiles abiertos) duran 8 s y se reemplazan entre sí; Congelar detiene el ciempiés 3 s; Reloj suma 5 s; cada cápsula suma 50.
- [ ] Llegar a 0 s emite `onStat("time", 0)` y `onGameOver` sin cambiar vidas; tocar un segmento emite `onLives(0)` y luego `onGameOver`; ambos abren el modal con el puntaje correcto.
- [ ] El HUD de React refleja puntaje, vida, nivel, TIEMPO (un evento por segundo) y COMBO (solo al cambiar); sin eventos por frame.
- [ ] Pausa (botón y `P`) congela ciempiés, proyectiles, cápsulas, reloj y duraciones de power-ups; reanudar sin salto de tiempo.
- [ ] FIN y game over natural abren el modal con el puntaje correcto; teclear en el input (flechas, `WASD`, espacio) no mueve ni dispara.
- [ ] Guardar inserta en `scores` con `game_id = 'centipede'`, nombre y puntaje; sin doble guardado.
- [ ] El puntaje aparece en `/games/centipede` (top 10) y en una pestaña de `/salon`, sin reiniciar el servidor.
- [ ] "JUGAR DE NUEVO" empieza limpio (puntaje 0, 1 vida, nivel 1, 90 s, combo ×1, 40 hongos nuevos, sin power-ups ni cápsulas).
- [ ] Desmontar en juego cancela rAF y listeners; sin dos loops en StrictMode.
- [ ] Asteroids, Tetris, Arkanoid, Snake y Frogger sin regresión.
- [ ] Sin errores ni warnings de hydration en `/games/centipede/jugar`.
- [ ] `CLAUDE.md` y `references/implemented-games.md` listan el nuevo juego.

---

## Decisions

- **Sí:** motor nuevo desde cero; **No:** portar código externo (no existe en `references/`).
- **Sí:** todo dibujado con primitivas Canvas 2D; **No:** sprites ni imágenes (sin carga asíncrona, el loop arranca en `create`).
- **Sí:** reloj de 90 s con +8 s por ciempiés y tope 99; partidas cortas y puntajes comparables. **No:** oleadas infinitas sin límite (es la variante 01).
- **Sí:** 1 vida (`initialLives: 1`, como Snake/Tetris); el contacto es el riesgo y el reloj el límite. **No:** vidas extra.
- **Sí:** disparo múltiple con cadencia fija y tope en pantalla; **No:** proyectil único del original.
- **Sí:** combo por racha que se rompe al fallar; premia precisión, no spam. **No:** romper la racha al dar a hongos (son inevitables en el campo).
- **Sí:** 4 power-ups con duraciones fijas; **No:** escudos o invulnerabilidad (quitan la tensión de la vida única).
- **Sí:** rebrote de hongos cada 10 s para mantener el campo vivo sin araña/pulga; **No:** enemigos secundarios (spec aparte).
- **Sí:** nivel = ciempiés en curso (`showLevel: true`) y stats `TIEMPO` (`int`, un evento por segundo) y `COMBO`.
- **Sí:** popups de puntos dibujados como parte del escenario; **No:** overlays de estado (pausa/game over) en el canvas.
- **Sí:** valores de balance (tiempos, cadencias, probabilidades, puntos) fijados en este spec, ajustables solo editándolo.
- **Sí:** `cat` ARCADE y color magenta (distingue de Tetris por categoría y de la variante 01); **Sí:** `.cover-centipede` nueva.
- **Sí:** canvas 600×600 (rejilla 25×25 de 24 px, celdas grandes para un ritmo rápido).
- **No:** sonido, táctil, mouse, HiDPI, skins (specs/subagentes aparte).
- **Sí:** publicar al final (`published = false` hasta verificar).
- **Sí:** leaderboard reutiliza `scores`/`submitScore`; **No:** tablas o columnas nuevas.
- **No:** tests automatizados; verificación manual/Playwright.

---

## Risks

| Risk                                                                                     | Mitigation                                                                                                     |
| ---------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- |
| Emitir TIEMPO cada frame satura React.                                                   | Emitir solo cuando cambia `Math.ceil(timeLeftMs / 1000)` (≤ 1 evento/s) y COMBO solo al cambiar el multiplicador. |
| El reloj sigue corriendo en pausa o tras cambiar de pestaña.                             | `timeLeftMs` solo se descuenta con el `dt` del loop activo; `lastTime` se reinicia al reanudar y tras blur; `dt` ≤ 50 ms. |
| Triple + Ráfaga dan demasiados proyectiles y la racha se infla sin esfuerzo.             | Son excluyentes; tope de proyectiles en pantalla; cada proyectil que sale por arriba rompe la racha.            |
| El ciempiés queda atascado o el campo se satura de hongos por el rebrote.                | Bajar ignora el hongo destino; el rebrote solo usa filas 1–18 y celdas libres, nunca la zona del jugador.       |
| Las cadenas se desincronizan al partir el ciempiés.                                      | Cada segmento guarda su celda previa; la nueva cabeza hereda `dx`/`dy`.                                         |
| Dos game over distintos (tiempo/contacto) rompen el orden de eventos.                    | Contacto: `onLives(0)` → `onGameOver`; tiempo: `onStat("time", 0)` → `onGameOver`; bandera `finished` evita dobles. |
| Flechas, `WASD` o espacio interfieren con el input del modal.                            | Ignorar `input/textarea/select`; `preventDefault` solo con juego activo y sin pausa.                           |
| Tecla "pegada" tras perder foco.                                                         | `blur` y `pause` vacían `keysDown`.                                                                            |
| Doble loop / listeners por StrictMode.                                                   | `destroy` idempotente con bandera `destroyed`; criterio de aceptación.                                         |
| Next 16 difiere del conocimiento previo.                                                 | Paso 1 consulta `node_modules/next/dist/docs/`.                                                                |

---

## What is **not** in this spec

- Controles táctiles, gamepad virtual, mouse y móvil; HiDPI.
- Skins (classic/neon/retro).
- Sonido y música.
- Araña, pulga, escorpión y hongos envenenados.
- Vidas extra, escudos e invulnerabilidad.
- Animación suave del ciempiés entre celdas.
- HUD nativo de texto dentro del canvas y overlays de pausa/transición/game over.
- Selector de dificultad o duración de partida.
- Cambios de esquema Supabase o del contrato de motores.
- Tests automatizados.

Cada uno, si llega, va en su propio spec.

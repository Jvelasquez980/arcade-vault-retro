# SPEC GJ-nucleo-prisma-01 — Juego real: NÚCLEO PRISMA (variante: núcleo giratorio) (motor TS nuevo + canvas en React)

> **Status:** Propuesto
> **Depends on:** SPEC 05, SPEC 06, SPEC 07
> **Date:** 2026-12-23
> **Variant:** 01 de 2 — Precisión y supervivencia: una sonda orbita un reactor que gira, dispara cristales hacia dentro y une tríos antes de que el racimo rompa la contención.
> **Objective:** Crear un motor TypeScript de NÚCLEO PRISMA (variante núcleo giratorio) dibujado con primitivas, registrado en `ENGINES`, publicado en el catálogo y con leaderboard en `/games/nucleo-prisma` y `/salon`.

---

## Por qué existe este spec

La petición de la game jam era "Puzzle Bobble". En lugar de recrear ese juego, este spec define un **juego original** de puntería y color, con nombre, reglas, arte y niveles propios: el campo es **radial**, no hay techo ni cañón fijo ni personajes, y el racimo **gira** alrededor de un reactor. La carpeta conserva el nombre de la petición; el `id` del juego es `nucleo-prisma`.

Se distingue de la variante 02 (tinte contrarreloj): aquí se **añaden** cristales, se apunta, hay 3 vidas y niveles que se limpian; allí se **recolorean** los existentes, el núcleo está quieto y manda un reloj.

**No hay código que portar ni assets**: el motor se escribe desde cero con el patrón `createX(canvas, events) → GameController` de SPEC 05/07 (referencia: `lib/games/snake/engine.ts`).

Decisiones fijadas por el agente (no se reabren): `id` `nucleo-prisma`, título `NÚCLEO PRISMA`, `cat` `PUZZLE`, color `cyan`, `sort_order` **7** (frogger = 5; 6 está reservado por los specs de `missile-command`), dificultad 3, tags `CRISTALES` y `PUNTERÍA`, 1 jugador. Canvas **640×640**. **3 vidas**, niveles infinitos, stats `CADENA` y `PULSO EN`. Sin sonido ni imágenes.

Las reglas las define este spec (ver "Reglas del juego"); no se inventan en implementación.

---

## Scope

**In:**

- Motor `lib/games/nucleo-prisma/engine.ts`: sin globals mutables de módulo; exporta `nucleoPrismaDef: GameEngineDef` con `createNucleoPrisma(canvas, events) → GameController`.
- Módulo `lib/games/nucleo-prisma/hex.ts`: funciones puras de rejilla hexagonal (`toPixel`, `neighbors`, `ring`, `sameColorGroup`, `disconnected`).
- Módulo `lib/games/nucleo-prisma/balance.ts`: `levelConfig(n)`, `groupPoints(k)` y constantes.
- Módulo `lib/games/nucleo-prisma/draw.ts`: fondo, reactor, cristales, sonda, guía y efectos. Todos los colores salen de un objeto `PALETTE`.
- Entrada `"nucleo-prisma"` en `lib/games/registry.ts`.
- Clase `.cover-nucleo-prisma` en `app/globals.css`: fondo `radial-gradient(circle at 50% 50%, #003344, #0a0a18)`, `::before` con anillo de contención cian y `::after` con reactor blanco central y seis rombos de colores alrededor.
- Migración `add_game_nucleo_prisma`: `insert` en `games` (`published = false`), luego `update` a `true` al verificar. Registrarla en la tabla de `references/production/prod-setup.md`.
- HUD de React: puntaje, vidas, nivel y stats `chain` ("CADENA") y `pulse` ("PULSO EN").
- Controles de teclado y `touch` en el def (dpad + 2 acciones). `P` la maneja React.
- Leaderboard: sin cambios de código; usa `submitScore` y `scores.game_id = 'nucleo-prisma'`.
- Actualizar `CLAUDE.md` y `references/implemented-games.md`.

**Out of scope (para specs futuras):**

- Mouse, swipe, HiDPI.
- Skins neón/retro (las añade `skin-designer`; aquí solo la paleta base).
- Sonido, música, power-ups, cristales especiales, selector de dificultad.
- La mecánica de tinte y el reloj de la variante 02.
- Cambios de esquema Supabase y del contrato de motores.
- Tests automatizados (no hay runner).

---

## Data model

Fila de catálogo:

    insert into public.games
      (id, title, short, long, cat, color, cover, players_min, players_max, controls, tags, difficulty, sort_order, published)
    values
      ('nucleo-prisma', 'NÚCLEO PRISMA', 'Orbita el reactor y une cristales antes de que se desborde.',
       'Pilota una sonda alrededor de un reactor giratorio y dispara cristales hacia su racimo. Une tres o más del mismo color para detonarlos y suelta los que queden sin conexión. Si el racimo rompe la contención pierdes una de tus 3 vidas.',
       'PUZZLE', 'cyan', 'cover-nucleo-prisma', 1, 1, '{keyboard,touch}', '{CRISTALES,PUNTERÍA}', 3, 7, false);

Definición del motor:

    export const nucleoPrismaDef: GameEngineDef = {
      width: 640, height: 640,
      initialLives: 3,
      showLevel: true,
      stats: [
        { key: "chain", label: "CADENA", color: "yellow", format: "int" },
        { key: "pulse", label: "PULSO EN", color: "magenta", format: "int" },
      ],
      touch: {
        dpad: {
          up: { key: "ArrowUp", code: "ArrowUp", label: "▲" },
          down: { key: "ArrowDown", code: "ArrowDown", label: "▼" },
          left: { key: "ArrowLeft", code: "ArrowLeft", label: "◀" },
          right: { key: "ArrowRight", code: "ArrowRight", label: "▶" },
        },
        actions: [
          { key: " ", code: "Space", label: "FUEGO" },
          { key: "x", code: "KeyX", label: "CAMBIO" },
        ],
      },
      create: createNucleoPrisma,
    };

Estado interno (dentro de `createNucleoPrisma`): `cells: Map<string, number>` (clave `"q,r"` → índice de color), `theta` (giro del racimo), `orbit` (ángulo de la sonda), `aim`, `current`, `next`, `shot { x, y, vx, vy, color } | null`, `shotsLeft`, `idleMs`, `freezeMs`, `chain`, `score`, `lives`, `level`, `effects[]`, `keys`, `paused`, `finished`, `lastTime`, `rafId`, `destroyed`.

Convenciones fijas (heredadas de SPEC 05):

- Eventos solo al cambiar el valor, nunca por frame. Al iniciar/reiniciar se emiten `onScore(0)`, `onLives(3)`, `onLevel(1)`, `onStat("chain", 1)` y `onStat("pulse", 8)`.
- Game over: `onLives(0)` y luego `onGameOver(score)`, una sola vez; el motor deja de actualizar y de reaccionar a teclas. El último frame queda en el canvas.
- Se ignoran `keydown/keyup` con target `input/textarea/select`; `preventDefault` en flechas y `Espacio` solo con el juego activo y sin pausa. No se filtra `e.isTrusted`.
- Pausa/blur/destroy limpian el mapa de teclas; la pausa detiene el rAF; al reanudar se reinicia `lastTime`; `dt` capado a 50 ms.
- `destroy()` idempotente y seguro en StrictMode; cancela rAF y listeners (`keydown`, `keyup`, `blur`).
- Sin overlays de pausa ni game over dentro del canvas.
- El fondo estático (estrellas y anillo de contención) se dibuja una vez por instancia en un canvas offscreen.

Reglas del juego:

- **Geometría:**
  - Centro (320,320). Rejilla hexagonal axial con centros a 30 px: `x = 30·(q + r/2)`, `y = 30·r·0.8660254`.
  - El reactor ocupa `(0,0)`: es indestructible, no tiene color y radio 15 px. El anillo `n` tiene `6n` celdas; los jugables son 1–7. El anillo 8 es la **zona de ruptura**, y no existen celdas más allá.
  - Cristal: rombo con radio de colisión 13 px.
- **Giro:** el racimo gira a `min(8 + 4·(nivel − 1), 40)` °/s, horario en niveles impares y antihorario en pares.
- **Sonda:**
  - Orbita a radio 290 px y empieza abajo (90°), a 120 °/s. `→`/`D` = horario, `←`/`A` = antihorario.
  - Apunta al centro más un desvío `aim` entre −40° y +40°, a 90 °/s: `↑`/`W` lo aumenta y `↓`/`S` lo reduce. Empieza en 0 y se conserva entre disparos.
  - La guía es una línea de puntos recta de 120 px.
- **Disparo:**
  - `Espacio` lanza `current` a 520 px/s; una pulsación, un disparo (se ignora `e.repeat`). Solo hay un cristal en vuelo.
  - Tras **8 s** sin disparar, con la sonda lista, se dispara solo. El contador se reinicia con cada disparo.
  - `X` intercambia `current` y `next`; no se permite con un cristal en vuelo.
  - `current` y `next` se eligen al azar entre los colores presentes en el racimo. Tras cada resolución, si uno ya no está presente se vuelve a sortear.
- **Impacto:**
  - El vuelo avanza en subpasos de 6 px como máximo. Cada subpaso convierte la posición al sistema girado del racimo.
  - Hay impacto si la distancia al reactor o a un cristal es menor de 26 px. El cristal se fija en la celda libre de los anillos 1–8, vecina de una ocupada, con el centro más cercano (empate: menor `q`, luego menor `r`).
  - Si sale a más de 300 px del centro sin impactar, se pierde: cuenta como disparo y reinicia la cadena, sin quitar vida.
- **Detonación:** si el grupo conectado del mismo color que contiene el cristal fijado tiene **3 o más**, desaparece. Después se sueltan todos los cristales sin camino hasta el reactor.
- **Puntos:**
  - Grupo de `k`: `30 + 20·(k − 3)`. Cada cristal suelto: **30**.
  - Ambos se multiplican por la cadena: ×1 en la primera detonación y +1 por cada disparo consecutivo que detone, máximo **×5**. Un disparo sin detonación la devuelve a ×1.
  - Limpiar el nivel: **500 × nivel**, sin multiplicar.
- **Pulso del reactor:**
  - Cada `max(8 − floor((nivel − 1)/2), 4)` disparos, el reactor hace crecer `min(3 + nivel, 9)` cristales.
  - Cada uno ocupa una celda libre de los anillos 1–7 vecina de una ocupada, en el anillo más bajo disponible (al azar entre empates).
  - El color se sortea entre los del nivel que no formen un grupo de 3 o más; si todos lo forman, entre todos. El pulso nunca detona por sí mismo.
- **Ruptura:**
  - Ocurre si un cristal queda en el anillo 8 tras resolver la detonación, o si el pulso no encuentra celdas suficientes.
  - Resta 1 vida. Si quedan vidas, se eliminan los anillos 5–8 y lo que quede desconectado (sin puntos), la cadena vuelve a ×1, el contador de pulso se reinicia y el juego se congela **800 ms**.
- **Orden de resolución:** fijar → detonar → soltar → nivel limpio → ruptura → contar disparo → pulso → ruptura por pulso. Si el nivel queda limpio, se omite el resto.
- **Niveles:**
  - Se limpia al no quedar cristales. Se congela 800 ms y carga el siguiente; se conservan puntaje, vidas y cadena.
  - Inicio con los anillos `1..min(2 + floor((nivel − 1)/2), 4)` llenos: 18, 36 o 60 cristales.
  - Colores: `min(4 + floor((nivel − 1)/3), 6)`. Cada cristal inicial copia el color de un vecino ya colocado con probabilidad 45 %; si no, es aleatorio.
- **Dibujo:**
  - Fondo `#05060f`. Colores: `#00e5ff`, `#ff3df0`, `#ffd400`, `#39ff88`, `#ff7a3d`, `#b48cff`. Cada color lleva una **marca interior distinta** (punto, barra, cruz, triángulo, anillo, doble barra).
  - Reactor blanco con halo que late una vez por segundo; contención como círculo discontinuo de radio 225 px.
  - Detonación: destello de 180 ms. Los sueltos salen hacia fuera a 400 px/s y se desvanecen en 500 ms. Son efectos visuales; la lógica ya está resuelta.
  - `next` se dibuja a escala 0.6 junto a la sonda.

---

## Implementation plan

1. Leer `node_modules/next/dist/docs/01-app/` según `AGENTS.md` y `lib/games/snake/engine.ts`. Añadir `.cover-nucleo-prisma` y la migración con `published = false` (`mcp__supabase__apply_migration`); registrarla en `prod-setup.md`. Verificar: `execute_sql` muestra la fila con `sort_order` 7; `npm run build`.
2. Crear `hex.ts` y `balance.ts`. Verificar: `npm run lint`; el anillo `n` devuelve `6n` celdas y `levelConfig(1)` da 18 cristales, 4 colores, 8 °/s y pulso cada 8.
3. Crear `draw.ts` y `engine.ts`; exportar `nucleoPrismaDef`. Verificar: `npm run lint` y `npm run build`.
4. Registrar en `lib/games/registry.ts`. Verificar: `/games/nucleo-prisma/jugar` carga el canvas (con `published = false` la ficha da 404).
5. Verificar en navegador: órbita, puntería, cambio, detonación, sueltos, pulso, ruptura, limpieza de nivel, pausa (botón y `P`), FIN, guardado y "JUGAR DE NUEVO"; consola limpia.
6. Verificar con emulación táctil a 375 px que el gamepad acciona las seis entradas.
7. `update public.games set published = true where id = 'nucleo-prisma'`. Verificar: tarjeta en `/games`, ficha, top 10 y pestaña en `/salon`. Borrar las filas de prueba de `scores`.
8. Actualizar `CLAUDE.md` y `references/implemented-games.md`. Verificar: `npm run lint` y `npm run build`.

---

## Acceptance criteria

- [ ] `npm run lint` y `npm run build` terminan sin errores.
- [ ] `games` contiene `nucleo-prisma` con `published = true` y los metadatos del spec; `get_advisors` sin nuevas advertencias.
- [ ] La tarjeta y la ficha muestran el juego desde la BD (PUZZLE, cian, dificultad 3, tags `CRISTALES`/`PUNTERÍA`).
- [ ] El canvas se ve 1:1 sin desborde a 375 px y 1280 px.
- [ ] `←/→` y `A/D` orbitan a 120 °/s; `↑/↓` y `W/S` ajustan la puntería sin pasar de ±40°; la página no hace scroll.
- [ ] Mantener `Espacio` lanza un solo cristal; a los 8 s sin disparar se lanza solo.
- [ ] `X` intercambia actual y siguiente, y no hace nada con un cristal en vuelo.
- [ ] El cristal se fija en una celda contigua sin solaparse, también con el racimo girando a 40 °/s.
- [ ] Un grupo de 3 suma 30 y uno de 5 suma 70 con cadena ×1; cada suelto suma 30.
- [ ] La cadena sube de ×1 a ×5 como máximo y vuelve a ×1 al fallar.
- [ ] En el nivel 1 el pulso llega cada 8 disparos y añade 4 cristales; `PULSO EN` lo refleja.
- [ ] Un cristal en el anillo 8 que detona no quita vida; si no detona, resta 1 y vacía los anillos 5–8.
- [ ] Limpiar el nivel 1 suma 500 y carga el nivel 2 con giro antihorario a 12 °/s.
- [ ] Perder la tercera vida emite `onLives(0)`, luego `onGameOver`, y abre el modal con el puntaje correcto.
- [ ] Pausa (botón y `P`) congela giro, vuelo y contador de 8 s; reanudar sin salto.
- [ ] Teclear en el input del modal (flechas, WASD, `X`, espacio) no afecta al juego.
- [ ] Guardar inserta en `scores` con `game_id = 'nucleo-prisma'`, sin doble envío, y aparece en el top 10 y en `/salon`.
- [ ] "JUGAR DE NUEVO" empieza limpio (puntaje 0, 3 vidas, nivel 1, cadena 1, pulso 8).
- [ ] El gamepad táctil mueve, apunta, dispara y cambia.
- [ ] Desmontar cancela rAF y listeners; sin dos loops en StrictMode.
- [ ] Asteroids, Tetris, Arkanoid, Snake y Frogger sin regresión.
- [ ] Sin errores ni warnings de hydration en `/games/nucleo-prisma/jugar`.
- [ ] `CLAUDE.md` e `implemented-games.md` listan el juego.

---

## Decisions

- **Sí:** juego original con campo radial giratorio. **No:** recrear Puzzle Bobble ni usar su nombre, personajes, arte o niveles.
- **Sí:** desvío de puntería de ±40°, porque el tiro puramente radial solo dejaría elegir el momento. **No:** rebotes, que no encajan en un campo sin paredes.
- **Sí:** disparo automático a los 8 s; evita partidas detenidas sin riesgo.
- **Sí:** colores sorteados entre los presentes, para que siempre haya jugada útil al final del nivel.
- **Sí:** detonar antes de comprobar la ruptura; premia la salvada de último momento.
- **Sí:** marca interior por color, para no depender solo del tono.
- **Sí:** niveles generados por fórmula. **No:** niveles dibujados a mano.
- **No:** sonido, imágenes ni skins adicionales en este spec.
- **Sí:** publicar al final y reutilizar `scores`/`submitScore`. **No:** tablas o columnas nuevas.
- **No:** implementar también la variante 02; comparten `id` y migración, y son excluyentes.

---

## Risks

| Risk | Mitigation |
| ---- | ---------- |
| El cristal atraviesa el racimo a 520 px/s. | Subpasos de 6 px como máximo frente a un umbral de impacto de 26 px. |
| Errores al convertir entre el sistema fijo y el girado. | Una única función de conversión; criterio de aceptación a 40 °/s. |
| Seis entradas resultan difíciles en móvil. | Órbita y puntería se pueden usar por separado; con `aim = 0` se juega solo con órbita y disparo. |
| Partidas largas de jugadores expertos. | Pulso más frecuente, más colores y giro más rápido por nivel; disparo automático. |
| Colores parecidos para personas con daltonismo. | Marca interior distinta por color. |
| Efectos de detonación grandes bajan los FPS. | Fondo offscreen, sin `shadowBlur` por cristal y efectos de 500 ms como máximo. |
| `dt` grande tras pausar o cambiar de pestaña. | Reiniciar `lastTime` y capar `dt` a 50 ms. |
| Doble loop o listeners por StrictMode. | `destroy` idempotente; criterio de aceptación. |
| Next 16 difiere del conocimiento previo. | El paso 1 consulta `node_modules/next/dist/docs/`. |

---

## What is **not** in this spec

- Mouse, swipe y HiDPI.
- Skins neón/retro, sonido y música.
- Power-ups, cristales especiales y selector de dificultad.
- Tinte de cristales y modo contrarreloj (variante 02).
- Cambios de esquema Supabase o del contrato de motores.
- Tests automatizados.

Cada uno, si llega, va en su propio spec.

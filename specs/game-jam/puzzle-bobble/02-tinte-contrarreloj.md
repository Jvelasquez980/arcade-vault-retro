# SPEC GJ-nucleo-prisma-02 — Juego real: NÚCLEO PRISMA (variante: tinte contrarreloj) (motor TS nuevo + canvas en React)

> **Status:** Propuesto
> **Depends on:** SPEC 05, SPEC 06, SPEC 07
> **Date:** 2026-12-23
> **Variant:** 02 de 2 — Planificación contra el reloj: los pulsos no añaden cristales, recolorean grupos enteros para fusionarlos y detonar 6 o más.
> **Objective:** Crear un motor TypeScript de NÚCLEO PRISMA (variante tinte contrarreloj) dibujado con primitivas, registrado en `ENGINES`, publicado en el catálogo y con leaderboard en `/games/nucleo-prisma` y `/salon`.

---

## Por qué existe este spec

La petición de la game jam era "Puzzle Bobble". En lugar de recrear ese juego, este spec define un **juego original** con nombre, reglas, arte y niveles propios. La carpeta conserva el nombre de la petición; el `id` del juego es `nucleo-prisma`.

Aquí la sonda no lanza piezas: emite **pulsos de tinte**. Un pulso cambia el color del grupo alcanzado; si al fusionarse con sus vecinos suma 6 o más, detona. El reto es decidir qué grupos unir y cuándo cobrar, con 90 segundos de reloj.

Se distingue de la variante 01 (núcleo giratorio): sin puntería, sin giro del racimo, sin vidas ni ruptura. La partida acaba por tiempo.

**No hay código que portar ni assets**: el motor se escribe desde cero con el patrón `createX(canvas, events) → GameController` de SPEC 05/07 (referencia: `lib/games/snake/engine.ts`).

Decisiones fijadas por el agente (no se reabren): `id` `nucleo-prisma`, título `NÚCLEO PRISMA`, `cat` `PUZZLE`, color `magenta`, `sort_order` **7** (frogger = 5; 6 está reservado por los specs de `missile-command`), dificultad 2, tags `CRISTALES` y `CONTRARRELOJ`, 1 jugador. Canvas **640×640**. Sin vidas, con nivel, stats `TIEMPO` y `MEJOR GRUPO`. Sin sonido ni imágenes.

Las reglas las define este spec (ver "Reglas del juego"); no se inventan en implementación.

---

## Scope

**In:**

- Motor `lib/games/nucleo-prisma/engine.ts`: sin globals mutables de módulo; exporta `nucleoPrismaDef: GameEngineDef` con `createNucleoPrisma(canvas, events) → GameController`.
- Módulo `lib/games/nucleo-prisma/hex.ts`: funciones puras de rejilla hexagonal (`toPixel`, `neighbors`, `ring`, `sameColorGroup`, `disconnected`).
- Módulo `lib/games/nucleo-prisma/balance.ts`: `levelConfig(n)`, `groupPoints(k)`, `timeBonus(k)` y constantes.
- Módulo `lib/games/nucleo-prisma/draw.ts`: fondo, reactor, cristales, sonda, cola de tintes, previsualización y efectos. Todos los colores salen de un objeto `PALETTE`.
- Entrada `"nucleo-prisma"` en `lib/games/registry.ts`.
- Clase `.cover-nucleo-prisma` en `app/globals.css`: fondo `radial-gradient(circle at 50% 50%, #33002e, #0a0a18)`, `::before` con un arco de reloj magenta y `::after` con reactor blanco y un haz que tiñe medio racimo.
- Migración `add_game_nucleo_prisma`: `insert` en `games` (`published = false`), luego `update` a `true` al verificar. Registrarla en la tabla de `references/production/prod-setup.md`.
- HUD de React: puntaje, nivel y stats `time` ("TIEMPO") y `best` ("MEJOR GRUPO"). Sin vidas.
- Controles de teclado y `touch` en el def (izquierda/derecha + 2 acciones). `P` la maneja React.
- Leaderboard: sin cambios de código; usa `submitScore` y `scores.game_id = 'nucleo-prisma'`.
- Actualizar `CLAUDE.md` y `references/implemented-games.md`.

**Out of scope (para specs futuras):**

- Mouse, swipe, HiDPI.
- Skins neón/retro (las añade `skin-designer`; aquí solo la paleta base).
- Sonido, música, power-ups, selector de duración, reto diario con semilla.
- Giro del racimo, puntería, vidas y ruptura de la variante 01.
- Cambios de esquema Supabase y del contrato de motores.
- Tests automatizados (no hay runner).

---

## Data model

Fila de catálogo:

    insert into public.games
      (id, title, short, long, cat, color, cover, players_min, players_max, controls, tags, difficulty, sort_order, published)
    values
      ('nucleo-prisma', 'NÚCLEO PRISMA', 'Tiñe cristales, fusiona grupos y gana tiempo.',
       'Orbita el reactor y lanza pulsos de tinte que cambian el color de grupos enteros. Fusiona seis o más cristales para detonarlos; cuanto mayor el grupo, más puntos y más segundos. Empiezas con 90 segundos y el reactor no deja de regenerarse.',
       'PUZZLE', 'magenta', 'cover-nucleo-prisma', 1, 1, '{keyboard,touch}', '{CRISTALES,CONTRARRELOJ}', 2, 7, false);

Definición del motor:

    export const nucleoPrismaDef: GameEngineDef = {
      width: 640, height: 640,
      showLevel: true,
      stats: [
        { key: "time", label: "TIEMPO", color: "yellow", format: "int" },
        { key: "best", label: "MEJOR GRUPO", color: "cyan", format: "int" },
      ],
      touch: {
        dpad: {
          left: { key: "ArrowLeft", code: "ArrowLeft", label: "◀" },
          right: { key: "ArrowRight", code: "ArrowRight", label: "▶" },
        },
        actions: [
          { key: " ", code: "Space", label: "PULSO" },
          { key: "x", code: "KeyX", label: "CAMBIO" },
        ],
      },
      create: createNucleoPrisma,
    };

Estado interno (dentro de `createNucleoPrisma`): `cells: Map<string, number>` (clave `"q,r"` → índice de color), `orbit`, `queue: number[]` (3 tintes visibles), `bag: number[]`, `pulse { dist, angle, color } | null`, `cooldownMs`, `timeMs`, `elapsedMs`, `regenMs`, `freezeMs`, `score`, `level`, `best`, `effects[]`, `keys`, `paused`, `finished`, `lastTime`, `rafId`, `destroyed`.

Convenciones fijas (heredadas de SPEC 05):

- Eventos solo al cambiar el valor, nunca por frame. Al iniciar/reiniciar se emiten `onScore(0)`, `onLevel(1)`, `onStat("time", 90)` y `onStat("best", 0)` (el valor 0 oculta el stat). `time` se emite como `ceil(timeMs / 1000)` solo cuando cambia ese entero.
- Fin de partida: `onStat("time", 0)` y luego `onGameOver(score)`, una sola vez. No se emite `onLives` porque el juego no tiene vidas (el orden `onLives(0)` → `onGameOver` de SPEC 05 no aplica). El motor deja de actualizar y de reaccionar a teclas; el último frame queda en el canvas.
- Se ignoran `keydown/keyup` con target `input/textarea/select`; `preventDefault` en flechas y `Espacio` solo con el juego activo y sin pausa. No se filtra `e.isTrusted`.
- Pausa/blur/destroy limpian el mapa de teclas; la pausa detiene el rAF y con él el reloj; al reanudar se reinicia `lastTime`; `dt` capado a 50 ms.
- `destroy()` idempotente y seguro en StrictMode; cancela rAF y listeners (`keydown`, `keyup`, `blur`).
- Sin overlays de pausa ni game over dentro del canvas.
- El fondo estático se dibuja una vez por instancia en un canvas offscreen.

Reglas del juego:

- **Geometría:**
  - Centro (320,320). Rejilla hexagonal axial con centros a 30 px: `x = 30·(q + r/2)`, `y = 30·r·0.8660254`.
  - El reactor ocupa `(0,0)`, es indestructible y no tiene color. Anillos jugables 1–5: **90 celdas**. El racimo no gira.
- **Sonda:** orbita a radio 230 px y empieza abajo (90°), a 180 °/s. `→`/`D` = horario, `←`/`A` = antihorario. Siempre apunta al centro.
- **Tintes:**
  - Se ven tres: el actual y los dos siguientes. Salen de una bolsa con un tinte de cada color activo, barajada y repuesta al vaciarse.
  - `X` intercambia el actual con el siguiente; no se permite con un pulso en vuelo.
  - Al subir de nivel con un color nuevo, se rehace la bolsa y se conservan los tres visibles.
- **Pulso:**
  - `Espacio` lo emite hacia el centro a 900 px/s, en subpasos de 6 px como máximo. Una pulsación, un pulso (se ignora `e.repeat`). Solo hay uno en vuelo, con **250 ms** de espera tras resolverse.
  - Alcanza el primer cristal cuyo centro quede a menos de 21 px (si hay varios en el mismo subpaso, el más cercano; empate: menor `q`, luego menor `r`), o el reactor a menos de 21 px.
- **Resolución:** sea `S` el grupo conectado del mismo color que contiene el cristal alcanzado.
  - Tinte distinto del color de `S`: todo `S` cambia al tinte. Se calcula el grupo `G` resultante; si tiene **6 o más**, detona. Si no, queda teñido sin penalización.
  - Tinte igual al color de `S`: si `S` tiene 6 o más, detona. Si no, es **fallo**: −1 s.
  - Pulso que llega al reactor: **fallo**, −1 s.
  - Tras detonar, se sueltan los cristales sin camino hasta el reactor.
- **Previsualización:** el primer cristal en la línea de la sonda y su grupo `S` se muestran con contorno blanco. No se indica si detonará.
- **Puntos:** grupo de `k`: `10·k + 2·(k − 6)²` (6 → 60, 10 → 132, 20 → 592). Cada suelto: **25**. `MEJOR GRUPO` guarda el mayor `k`, sin contar sueltos.
- **Reloj:**
  - Empieza en **90 s**, con máximo de **99 s**.
  - Detonar 10–14 cristales suma **2 s**; 15 o más, **4 s**. Menos de 10 no suma tiempo.
  - **Límite duro:** la partida termina a los **240 s** jugados aunque quede reloj. Pausas y congelaciones no cuentan.
  - Al llegar a 0, un pulso en vuelo se descarta.
- **Regeneración:** cada `max(6000 − 500·(nivel − 1), 3000)` ms aparecen **6** cristales, o los que quepan, en celdas libres vecinas de una ocupada o del reactor. Se llena primero el anillo más bajo (al azar entre empates), con color aleatorio. No detona por sí misma, aunque forme un grupo de 6 o más.
- **Purga y nivel:**
  - Si tras una detonación quedan **10 cristales o menos**, se purgan: 25 puntos cada uno, **+500 × nivel** y **+8 s**.
  - Se congela 600 ms, sube el nivel y se rellenan los 90 huecos.
  - Colores: 4 en niveles 1–2, 5 en 3–4 y 6 desde el 5.
- **Relleno:** por anillos de dentro a fuera; cada cristal copia el color de un vecino ya colocado con probabilidad 35 %; si no, es aleatorio.
- **Dibujo:**
  - Fondo `#0a0512`. Colores: `#00e5ff`, `#ff3df0`, `#ffd400`, `#39ff88`, `#ff7a3d`, `#b48cff`. Cristales como hexágonos facetados de 13 px, con una **marca interior distinta** por color.
  - El reloj se dibuja además como arco de radio 300 px que se vacía; pasa a rojo con 10 s o menos.
  - El tinte se propaga visualmente desde el impacto a 40 ms por paso de distancia, 240 ms como máximo. La lógica se resuelve al instante.
  - Detonación: destello de 180 ms. Los sueltos se alejan a 400 px/s y se desvanecen en 500 ms.

---

## Implementation plan

1. Leer `node_modules/next/dist/docs/01-app/` según `AGENTS.md` y `lib/games/snake/engine.ts`. Añadir `.cover-nucleo-prisma` y la migración con `published = false` (`mcp__supabase__apply_migration`); registrarla en `prod-setup.md`. Verificar: `execute_sql` muestra la fila con `sort_order` 7; `npm run build`.
2. Crear `hex.ts` y `balance.ts`. Verificar: `npm run lint`; los anillos 1–5 suman 90 celdas, `groupPoints(10)` = 132 y `timeBonus(15)` = 4.
3. Crear `draw.ts` y `engine.ts`; exportar `nucleoPrismaDef`. Verificar: `npm run lint` y `npm run build`.
4. Registrar en `lib/games/registry.ts`. Verificar: `/games/nucleo-prisma/jugar` carga el canvas (con `published = false` la ficha da 404).
5. Verificar en navegador: teñir, fusionar, detonar, fallar, sueltos, regeneración, purga, fin por tiempo, pausa (botón y `P`), FIN, guardado y "JUGAR DE NUEVO"; consola limpia.
6. Verificar con emulación táctil a 375 px que el gamepad acciona las cuatro entradas.
7. `update public.games set published = true where id = 'nucleo-prisma'`. Verificar: tarjeta en `/games`, ficha, top 10 y pestaña en `/salon`. Borrar las filas de prueba de `scores`.
8. Actualizar `CLAUDE.md` y `references/implemented-games.md`. Verificar: `npm run lint` y `npm run build`.

---

## Acceptance criteria

- [ ] `npm run lint` y `npm run build` terminan sin errores.
- [ ] `games` contiene `nucleo-prisma` con `published = true` y los metadatos del spec; `get_advisors` sin nuevas advertencias.
- [ ] La tarjeta y la ficha muestran el juego desde la BD (PUZZLE, magenta, dificultad 2, tags `CRISTALES`/`CONTRARRELOJ`).
- [ ] El canvas se ve 1:1 sin desborde a 375 px y 1280 px.
- [ ] La partida empieza con 90 cristales, 4 colores, nivel 1 y 90 s; el HUD no muestra vidas.
- [ ] `←/→` y `A/D` orbitan a 180 °/s; la página no hace scroll.
- [ ] Mantener `Espacio` emite un solo pulso; `X` intercambia los dos primeros tintes.
- [ ] Un tinte distinto recolorea todo el grupo alcanzado y solo ese grupo.
- [ ] Una fusión de 5 no detona y no penaliza; una de 6 detona y suma 60.
- [ ] Un grupo de 10 suma 132 puntos y 2 s; uno de 15 suma 312 puntos y 4 s; el reloj no pasa de 99 s.
- [ ] Repetir el color en un grupo menor de 6, o alcanzar el reactor, resta 1 s.
- [ ] Cada cristal suelto suma 25 y no cuenta para `MEJOR GRUPO`.
- [ ] En el nivel 1 aparecen 6 cristales cada 6 s si hay hueco, siempre conectados y dentro del anillo 5.
- [ ] Quedar con 10 cristales o menos tras detonar purga el resto, suma 500 × nivel y 8 s, y carga 90 cristales nuevos.
- [ ] La partida termina al llegar el reloj a 0 o a los 240 s jugados, y abre el modal una sola vez con el puntaje correcto.
- [ ] Pausa (botón y `P`) congela reloj, regeneración y pulso; reanudar sin salto.
- [ ] Teclear en el input del modal (flechas, A/D, `X`, espacio) no afecta al juego.
- [ ] Guardar inserta en `scores` con `game_id = 'nucleo-prisma'`, sin doble envío, y aparece en el top 10 y en `/salon`.
- [ ] "JUGAR DE NUEVO" empieza limpio (puntaje 0, nivel 1, 90 s, sin `MEJOR GRUPO`).
- [ ] El gamepad táctil mueve, emite y cambia.
- [ ] Desmontar cancela rAF y listeners; sin dos loops en StrictMode.
- [ ] Asteroids, Tetris, Arkanoid, Snake y Frogger sin regresión.
- [ ] Sin errores ni warnings de hydration en `/games/nucleo-prisma/jugar`.
- [ ] `CLAUDE.md` e `implemented-games.md` listan el juego.

---

## Decisions

- **Sí:** juego original basado en teñir y fusionar. **No:** recrear Puzzle Bobble ni usar su nombre, personajes, arte o niveles.
- **Sí:** mínimo de 6 para detonar. Con 3 bastaría casi cualquier tinte y no habría planificación.
- **Sí:** puntos cuadráticos por tamaño; compensan gastar pulsos en preparar un grupo grande.
- **Sí:** tiempo extra solo desde 10 cristales. **No:** tiempo por cualquier detonación, que alargaría la partida sin riesgo.
- **Sí:** límite duro de 240 s; mantiene comparables los puntajes del leaderboard.
- **Sí:** bolsa de tintes en vez de azar puro; evita rachas injustas.
- **Sí:** purga con 10 o menos, porque los restos pequeños rara vez llegan a 6.
- **Sí:** resaltar el grupo apuntado. **No:** anunciar si detonará; esa lectura es del jugador.
- **No:** `initialLives`; el reloj es la única condición de fin.
- **Sí:** publicar al final y reutilizar `scores`/`submitScore`. **No:** tablas o columnas nuevas.
- **No:** implementar también la variante 01; comparten `id` y migración, y son excluyentes.

---

## Risks

| Risk | Mitigation |
| ---- | ---------- |
| La mecánica de tinte no se entiende a la primera. | Contorno del grupo apuntado, propagación visible del color y descripción en la ficha. |
| Un grupo enorme domina el leaderboard. | Regeneración constante, reloj con tope de 99 s y límite de 240 s; el coste de prepararlo son pulsos y tiempo. |
| El jugador apunta a un cristal y alcanza otro. | La previsualización usa la misma función de alcance que el pulso. |
| El reloj emite eventos en cada frame. | Solo se emite al cambiar el segundo entero. |
| Colores parecidos para personas con daltonismo. | Marca interior distinta por color. |
| Recorrer 90 celdas para la previsualización en cada frame. | Recalcular solo si cambian `orbit` o `cells`. |
| `dt` grande tras pausar o cambiar de pestaña. | Reiniciar `lastTime` y capar `dt` a 50 ms. |
| Doble loop o listeners por StrictMode. | `destroy` idempotente; criterio de aceptación. |
| Next 16 difiere del conocimiento previo. | El paso 1 consulta `node_modules/next/dist/docs/`. |

---

## What is **not** in this spec

- Mouse, swipe y HiDPI.
- Skins neón/retro, sonido y música.
- Power-ups, selector de duración y reto diario.
- Giro del racimo, puntería, vidas y ruptura (variante 01).
- Cambios de esquema Supabase o del contrato de motores.
- Tests automatizados.

Cada uno, si llega, va en su propio spec.

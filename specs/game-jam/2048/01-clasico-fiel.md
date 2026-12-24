# SPEC GJ-2048-01 — Juego real: 2048 (variante: clásico fiel) (motor TS nuevo + canvas en React)

> **Status:** Propuesto
> **Depends on:** SPEC 05, SPEC 06, SPEC 07
> **Date:** 2026-12-24
> **Variant:** 01 de 2 — 2048 clásico fiel: tablero 4×4 por turnos, sin reloj ni ayudas; se juega hasta quedarse sin movimientos.
> **Objective:** Crear un motor TypeScript de 2048 dibujado con primitivas, registrado en `ENGINES`, publicado en el catálogo y con leaderboard en `/games/2048` y `/salon`.

---

## Por qué existe este spec

Variante 01 de 2 de la game jam de 2048. Recrea las reglas originales: deslizar todas las fichas en una dirección, fusionar pares iguales y sobrevivir hasta que el tablero se bloquee. Es un juego **por turnos**: pensar no cuesta nada y el puntaje mide planificación. Se distingue de la variante 02 (contrarreloj con cadena multiplicadora, niveles y purga), donde el reloj obliga a decidir rápido y hay una habilidad activa.

**No hay código original que portar** ni assets: `references/started-games/` solo trae Asteroids, Tetris y Arkanoid, y `references/snake-assets/` es de Snake. El motor se escribe desde cero con el patrón `createX(canvas, events) → GameController` (referencia vigente: `lib/games/snake/engine.ts`). No existe clase cover para este juego; se crea `.cover-2048`.

Decisiones fijadas por el agente (no se reabren): `id` `2048`, título `2048`, `cat` `PUZZLE`, color `yellow`, `sort_order` **7** (frogger = 5; 6 está reservado por los specs de `missile-command`), dificultad 2, tags `CLÁSICO` y `NÚMEROS`, 1 jugador, teclado. Canvas **480×480**. 1 vida, sin niveles, stat extra `FICHA MÁX`. Llegar a 2048 no termina la partida. Sin sonido ni imágenes.

Las reglas están en "Reglas del juego" (Data model). No se inventan reglas en implementación.

---

## Scope

**In:**

- Motor `lib/games/2048/engine.ts`: sin globals de módulo; exporta `game2048Def: GameEngineDef` con `create2048(canvas, events) → GameController`.
- Módulo `lib/games/2048/board.ts`: funciones puras `slideLine`, `move`, `canMove` y `emptyCells`, sin canvas ni eventos.
- Módulo `lib/games/2048/draw.ts`: fondo, fichas y tamaños de fuente con primitivas Canvas 2D; colores en una constante `PALETTE` (facilita las skins posteriores).
- Entrada `"2048"` en `lib/games/registry.ts`.
- Clase `.cover-2048` en `app/globals.css`: fondo `linear-gradient(135deg,#2a2000,#0a0a18)`, `::before` con el texto `2048` centrado en `var(--yellow)` y `::after` con rejilla 4×4 tenue.
- Migración `add_game_2048`: `insert` en `games` con `published = false`; `update` a `true` al verificar. Registrarla en la tabla de `references/production/prod-setup.md`.
- Canvas lógico **480×480**.
- HUD de React: puntaje, **1 vida** (baja a 0 al bloquearse) y stat extra `max` ("FICHA MÁX", `int`). Sin nivel.
- Sin HUD nativo: el canvas solo muestra tablero y fichas.
- Controles: `←↑→↓` y `WASD` deslizan. `P` (pausa) la maneja React.
- Gamepad virtual existente (SPEC 11): `touch.dpad` con las cuatro flechas, sin `repeat` ni acciones.
- Leaderboard: sin cambios de código; usa `submitScore` y `scores.game_id = '2048'`.
- Actualizar `CLAUDE.md` y `references/implemented-games.md`.

**Out of scope (para specs futuras):**

- Gestos swipe, mouse y HiDPI.
- Skins (`skins.ts`; las añade `skin-designer`).
- Sonido y música.
- Deshacer, guardar la partida y otros tamaños de tablero.
- Reloj, niveles, multiplicadores y habilidades (son de la variante 02).
- Cambios de esquema Supabase, de `GamePlayer` y del contrato `GameEvents`.
- Tests automatizados (no hay runner).

---

## Data model

Fila de catálogo:

    insert into public.games
      (id, title, short, long, cat, color, cover, players_min, players_max, controls, tags, difficulty, sort_order, published)
    values
      ('2048', '2048', 'Desliza, fusiona y llega a la ficha 2048.',
       'Desliza todas las fichas del tablero 4×4 con las flechas o WASD. Dos fichas iguales que chocan se fusionan y suman su nuevo valor a tu puntaje; tras cada movimiento aparece una ficha nueva. Al llegar a 2048 puedes seguir jugando: la partida termina cuando no queda ningún movimiento posible.',
       'PUZZLE', 'yellow', 'cover-2048', 1, 1, '{keyboard}', '{CLÁSICO,NÚMEROS}', 2, 7, false);

Definición del motor:

    export const game2048Def: GameEngineDef = {
      width: 480, height: 480,
      initialLives: 1,
      stats: [{ key: "max", label: "FICHA MÁX", color: "yellow", format: "int" }],
      touch: {
        dpad: {
          up: { key: "ArrowUp", code: "ArrowUp", label: "▲" },
          left: { key: "ArrowLeft", code: "ArrowLeft", label: "◀" },
          right: { key: "ArrowRight", code: "ArrowRight", label: "▶" },
          down: { key: "ArrowDown", code: "ArrowDown", label: "▼" },
        },
      },
      create: create2048,
    };

Estado interno (dentro de `create2048`): `grid: number[16]` (0 = vacía, índice `fila × 4 + columna`), `score`, `maxTile`, `anim { moves: { from, to, value }[], merged: number[], spawned: number | null, elapsed } | null`, `statsPending`, `ending` (tablero bloqueado, falta acabar la animación), `paused`, `finished`, `destroyed`, `lastTime`, `rafId`.

Convenciones fijas (heredadas de SPEC 05):

- Eventos solo al cambiar el valor, nunca por frame. Al iniciar/reiniciar se emiten `onScore(0)` y `onLives(1)` de forma síncrona, y `onStat("max", maxTile)` en el **primer frame** del loop: `GamePlayer` vacía `stats` justo después de llamar a `restart()`, así que una emisión síncrona se perdería.
- Game over: `onLives(0)` y luego `onGameOver(score)`, al acabar la animación del último movimiento. El motor deja de actualizar y de reaccionar a teclas; el último frame queda en el canvas.
- Se ignoran `keydown` con target `input/textarea/select` y los que llevan `ctrlKey`, `metaKey` o `altKey`. `preventDefault` en flechas (también en repeticiones) solo con el juego activo y sin pausa.
- `e.repeat` no mueve: una pulsación, un movimiento. No se filtra `e.isTrusted` (rompería el gamepad virtual).
- **rAF bajo demanda:** el loop solo corre mientras hay animación o `statsPending`; en reposo no hay `requestAnimationFrame` activo.
- Pausa detiene el rAF y conserva la animación; reanudar pone `lastTime = null` y continúa. `blur` también pone `lastTime = null`. `dt` capado a **50 ms**.
- `destroy()` idempotente y seguro en StrictMode; cancela rAF y listeners (`keydown`, `blur`). No hay carga asíncrona.
- Sin overlays de pausa, victoria ni game over dentro del canvas.

**Reglas del juego:**

- **Inicio:** tablero 4×4 vacío con **2 fichas** en celdas libres al azar. Toda ficha nueva vale **2** (probabilidad 0,9) o **4** (0,1).
- **Movimiento:** todas las fichas se deslizan hasta el borde o hasta otra ficha. Cada línea se resuelve empezando por el borde de destino.
- **Fusión:** dos fichas iguales que quedan contiguas en el sentido del movimiento forman una del doble. Cada ficha se fusiona **como máximo una vez por movimiento**. Ejemplos hacia la izquierda: `[2,2,2,2] → [4,4,0,0]`, `[2,2,2,0] → [4,2,0,0]`, `[4,2,2,0] → [4,4,0,0]`, `[2,0,0,2] → [4,0,0,0]`. Hacia la derecha: `[2,2,2,0] → [0,0,2,4]`.
- **Movimiento nulo:** si nada cambia de celda ni se fusiona, no aparece ficha, no cambia el puntaje y no se emite nada.
- **Ficha nueva:** tras cada movimiento válido aparece exactamente **1** en una celda libre al azar.
- **Puntaje:** cada fusión suma el valor de la ficha resultante. `[2,2,2,2]` suma 8. No hay otros puntos.
- **Ficha máxima:** `onStat("max", n)` cuando aparece una ficha mayor que `maxTile`.
- **Llegar a 2048:** la partida sigue; no se emite evento especial. No hay ficha tope.
- **Fin:** tras aparecer la ficha nueva, si no hay celdas vacías ni pares iguales contiguos (horizontal o vertical), termina la partida.
- **Estado y animación:** el tablero y los eventos de puntaje se actualizan al pulsar; la animación es solo visual. Si llega otra dirección a mitad de animación, esta salta a su final y se aplica el movimiento nuevo. Con `ending = true` se ignoran las teclas.
- **Tiempos:** deslizamiento **100 ms** (interpolación lineal). Después, a la vez: fusión con escala 1 → 1,15 → 1 en **80 ms** y ficha nueva con escala 0 → 1 en **120 ms**. Total 220 ms.
- **Geometría:** margen y separación de **16 px**, celdas de **100×100 px**, esquinas de radio 8. Origen de la celda `i` en cada eje: `16 + i × 116`.
- **Dibujo:** fondo `#0a0a18`, celda vacía `#17172a`. Texto `bold <N>px monospace` centrado, con N = 48 (1–2 dígitos), 40 (3), 32 (4), 26 (5), 22 (6).

| Valor     | Relleno   | Texto     |
| --------- | --------- | --------- |
| 2         | `#1f3b4d` | `#e8faff` |
| 4         | `#1f5a73` | `#e8faff` |
| 8         | `#00b8d4` | `#0a0a18` |
| 16        | `#00e5a0` | `#0a0a18` |
| 32        | `#39ff14` | `#0a0a18` |
| 64        | `#c6ff00` | `#0a0a18` |
| 128       | `#ffe600` | `#0a0a18` |
| 256       | `#ffb000` | `#0a0a18` |
| 512       | `#ff7a00` | `#0a0a18` |
| 1024      | `#ff4d6d` | `#0a0a18` |
| 2048      | `#ff2bd6` | `#0a0a18` |
| 4096 o más | `#ffffff` | `#0a0a18` |

Las fichas 2 y 4 llevan borde de 2 px `#4fc3e0` para separarse del fondo. Las de 2048 o más llevan `shadowBlur` 16 de su color.

---

## Implementation plan

1. Leer `node_modules/next/dist/docs/01-app/` según `AGENTS.md` y `lib/games/snake/engine.ts`. Crear `.cover-2048`. Aplicar la migración `add_game_2048` con `published = false` (`mcp__supabase__apply_migration`) y anotarla en `references/production/prod-setup.md`. Verificar: `execute_sql` con `select * from games where id = '2048'` muestra la fila; `npm run build`.
2. Crear `lib/games/2048/board.ts`. Verificar: `npm run lint`; los cinco ejemplos de fusión dan el resultado del spec (script temporal, no se versiona).
3. Crear `lib/games/2048/draw.ts`. Verificar: `npm run lint`.
4. Crear `lib/games/2048/engine.ts` y exportar `game2048Def`. Verificar: `npm run lint` y `npm run build`.
5. Registrar `"2048"` en `lib/games/registry.ts`. Verificar: `/games/2048/jugar` carga el canvas (con `published = false` la ficha da 404; probar `/jugar`).
6. Verificar en navegador (Playwright o manual): las cuatro direcciones con flechas y WASD, movimiento nulo, pulsaciones rápidas, tecla mantenida, gamepad virtual, pausa (botón y `P`), bloqueo del tablero, FIN, guardar puntaje, "JUGAR DE NUEVO" y consola limpia.
7. `update games set published = true where id = '2048'`. Verificar: tarjeta en `/games` y home, ficha, top 10 y pestaña en `/salon`; `get_advisors` sin advertencias nuevas. Borrar las filas de prueba de `scores`.
8. Actualizar `CLAUDE.md` y `references/implemented-games.md`. Verificar: `npm run lint` y `npm run build`.

---

## Acceptance criteria

- [ ] `npm run lint` y `npm run build` terminan sin errores.
- [ ] `games` contiene `2048` con `published = true` y los metadatos del spec (`sort_order` 7); `get_advisors` sin nuevas advertencias.
- [ ] La tarjeta (con `.cover-2048`), la ficha `/games/2048` y el home muestran el juego desde la BD (PUZZLE, amarillo, dificultad 2, tags `CLÁSICO`/`NÚMEROS`, 1 jugador, teclado).
- [ ] `/games/2048/jugar` muestra el canvas 1:1 sin desborde a 375 px y 1280 px.
- [ ] La partida empieza con exactamente 2 fichas, cada una de valor 2 o 4.
- [ ] Flechas y `WASD` deslizan en las cuatro direcciones; las flechas no hacen scroll; mantener una tecla mueve una sola vez.
- [ ] `[2,2,2,2]` a la izquierda da `[4,4,0,0]` y suma 8; `[4,2,2,0]` da `[4,4,0,0]` y suma 4.
- [ ] `[2,2,2,0]` da `[4,2,0,0]` a la izquierda y `[0,0,2,4]` a la derecha.
- [ ] Un movimiento nulo no añade ficha ni cambia el puntaje; uno válido añade exactamente 1 ficha.
- [ ] Dos direcciones pulsadas en menos de 100 ms se aplican ambas, en orden.
- [ ] FICHA MÁX muestra el valor inicial (2 o 4) y sube al crear una ficha mayor.
- [ ] Llegar a 2048 no termina la partida.
- [ ] Con el tablero lleno y algún par contiguo igual se sigue jugando; sin pares, la vida pasa a 0 y se abre el modal con el puntaje correcto.
- [ ] En reposo no hay `requestAnimationFrame` activo.
- [ ] Pausa (botón y `P`) bloquea los movimientos y congela la animación; al reanudar continúa sin salto.
- [ ] FIN y game over natural abren el modal con el puntaje correcto; escribir en el input (incluidas flechas y WASD) no mueve fichas.
- [ ] El gamepad virtual mueve una vez por toque en un dispositivo táctil.
- [ ] Guardar inserta en `scores` con `game_id = '2048'`, nombre y puntaje; sin doble envío.
- [ ] El puntaje aparece en `/games/2048` (top 10) y en una pestaña de `/salon`, sin reiniciar el servidor.
- [ ] "JUGAR DE NUEVO" empieza limpio: puntaje 0, 1 vida, 2 fichas y FICHA MÁX visible sin tener que mover.
- [ ] Desmontar en juego cancela rAF y listeners; en StrictMode no hay doble loop y cada tecla mueve una sola vez.
- [ ] Los demás juegos de `ENGINES` siguen sin regresión.
- [ ] Sin errores ni warnings de hydration en `/games/2048/jugar`.
- [ ] `CLAUDE.md` y `references/implemented-games.md` listan el juego; la migración consta en `prod-setup.md`.

---

## Decisions

- **Sí:** reglas originales (4×4, 90/10, una fusión por ficha y movimiento). Son conocidas y hacen comparables los puntajes.
- **Sí:** seguir jugando tras 2048. **No:** terminar ahí; todos los buenos jugadores quedarían con puntajes parecidos.
- **No:** deshacer. Permitiría repetir la ficha aleatoria hasta que convenga y falsearía el leaderboard.
- **Sí:** `initialLives: 1`, como Snake y Tetris, para mantener el orden `onLives(0)` → `onGameOver`. **No:** `showLevel`; no hay niveles.
- **Sí:** stat `FICHA MÁX`, la medida con la que se comparan los jugadores además del puntaje.
- **Sí:** aplicar el movimiento al pulsar y saltar la animación anterior. **No:** cola de movimientos; añade retraso al jugar rápido.
- **Sí:** rAF bajo demanda. Es un juego por turnos y no hay nada que animar en reposo.
- **Sí:** emitir el stat inicial en el primer frame. **No:** modificar `GamePlayer`, que es genérico.
- **Sí:** declarar `touch`; son cuatro flechas sobre un componente que ya existe. **No:** swipe, que exige entrada nueva.
- **Sí:** `controls = {keyboard}`, igual que Snake y Frogger, que también declaran `touch`.
- **Sí:** `sort_order` 7. **No:** 6, reservado por `missile-command`.
- **Sí:** publicar al final y reutilizar `scores`/`submitScore`. **No:** tablas o columnas nuevas.
- **No:** sonido, skins ni HiDPI (specs o subagentes aparte).

---

## Risks

| Risk | Mitigation |
| ---- | ---------- |
| Una partida experta puede ser larga: no hay reloj. | FIN permite terminar y guardar en cualquier momento. Si se prefieren partidas acotadas, elegir la variante 02. |
| Fusiones dobles o en orden incorrecto en alguna dirección. | Una sola función `slideLine` para las cuatro direcciones y los ejemplos del spec como comprobación en el paso 2. |
| El stat inicial desaparece al pulsar "JUGAR DE NUEVO". | Se emite en el primer frame (`statsPending`); hay criterio de aceptación. |
| Con rAF bajo demanda, el loop no arranca tras mover o reanudar. | Una única función `requestFrame()` que no hace nada si ya hay `rafId`; la llaman mover, reanudar y reiniciar. |
| Pausar durante la última animación pierde el game over. | `ending` se conserva en pausa y se resuelve al reanudar. |
| Atajos como Ctrl+W o Ctrl+S se interpretan como movimiento. | Se ignoran las teclas con `ctrlKey`, `metaKey` o `altKey`. |
| Números de 5–6 dígitos se salen de la ficha. | Tamaño de fuente por número de dígitos; comprobar 16384 y 131072 forzando el tablero en desarrollo. |
| Doble listener por StrictMode: cada tecla movería dos veces. | `destroy` idempotente que retira listeners; criterio de aceptación. |
| Un id numérico se trata como número. | Clave `"2048"` en `ENGINES` e id `'2048'` entre comillas en SQL; la clase CSS empieza por letra (`cover-2048`). |
| Next 16 difiere del conocimiento previo. | El paso 1 consulta `node_modules/next/dist/docs/`. |

---

## What is **not** in this spec

- Reloj, niveles, cadena multiplicadora y purga (variante 02).
- Deshacer, guardar la partida y otros tamaños de tablero.
- Gestos swipe, mouse y HiDPI.
- Skins (classic/neon/retro).
- Sonido y música.
- Overlays de pausa, victoria o game over dentro del canvas.
- Cambios de esquema Supabase, de `GamePlayer` o del contrato de motores.
- Tests automatizados.

Cada uno, si llega, va en su propio spec.

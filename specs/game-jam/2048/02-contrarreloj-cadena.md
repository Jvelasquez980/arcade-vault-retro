# SPEC GJ-2048-02 — Juego real: 2048 (variante: contrarreloj con cadena) (motor TS nuevo + canvas en React)

> **Status:** Propuesto
> **Depends on:** SPEC 05, SPEC 06, SPEC 07
> **Date:** 2026-12-24
> **Variant:** 02 de 2 — 2048 contrarreloj: un reloj que se vacía cada vez más rápido, fusiones que devuelven tiempo, multiplicador por encadenar fusiones y una purga de fichas pequeñas.
> **Objective:** Crear un motor TypeScript de 2048 contrarreloj dibujado con primitivas, registrado en `ENGINES`, publicado en el catálogo y con leaderboard en `/games/2048` y `/salon`.

---

## Por qué existe este spec

Variante 02 de 2 de la game jam de 2048. Mantiene el deslizamiento y la fusión en 4×4, pero convierte el puzzle en un juego de **ritmo**: el reloj baja, las fusiones grandes lo recargan y cada 30 s se vacía más rápido. Se distingue de la variante 01 (clásico por turnos, sin reloj ni ayudas) en tres reglas: **tiempo**, **cadena multiplicadora** y **purga**. Aquí el tablero lleno no es la única forma de perder, y el puntaje premia fusionar en todos los movimientos.

**No hay código original que portar** ni assets: `references/started-games/` solo trae Asteroids, Tetris y Arkanoid, y `references/snake-assets/` es de Snake. El motor se escribe desde cero con el patrón `createX(canvas, events) → GameController` (referencia vigente: `lib/games/snake/engine.ts`). No existe clase cover para este juego; se crea `.cover-2048`.

Decisiones fijadas por el agente (no se reabren): `id` `2048`, título `2048`, `cat` `ARCADE`, color `cyan`, `sort_order` **7** (frogger = 5; 6 está reservado por los specs de `missile-command`), dificultad 3, tags `CONTRARRELOJ` y `NÚMEROS`, 1 jugador, teclado. Canvas **480×560**. 1 vida, nivel por tiempo jugado, stats extra `TIEMPO` y `MULTI`. Sin sonido ni imágenes.

Las reglas están en "Reglas del juego" (Data model). No se inventan reglas en implementación.

---

## Scope

**In:**

- Motor `lib/games/2048/engine.ts`: sin globals de módulo; exporta `game2048Def: GameEngineDef` con `create2048(canvas, events) → GameController`.
- Módulo `lib/games/2048/board.ts`: funciones puras `slideLine`, `move`, `canMove`, `emptyCells` y `purge`, sin canvas ni eventos.
- Módulo `lib/games/2048/rules.ts`: funciones puras de balance `timeGain(value)`, `drain(level)`, `levelAt(playedMs)` y `multiplier(chain)`.
- Módulo `lib/games/2048/draw.ts`: franja superior, tablero, fichas y aviso de tiempo con primitivas Canvas 2D; colores en una constante `PALETTE`.
- Entrada `"2048"` en `lib/games/registry.ts`.
- Clase `.cover-2048` en `app/globals.css`: fondo `linear-gradient(135deg,#002a3a,#0a0a18)`, `::before` con el texto `2048` centrado en `var(--cyan)` y `::after` con una barra horizontal cyan a magenta (el reloj).
- Migración `add_game_2048`: `insert` en `games` con `published = false`; `update` a `true` al verificar. Registrarla en la tabla de `references/production/prod-setup.md`.
- Canvas lógico **480×560**: franja de 80 px y tablero de 480×480.
- HUD de React: puntaje, **1 vida**, **nivel** y stats `time` ("TIEMPO", `int`, segundos hacia arriba) y `mult` ("MULTI", `int`).
- HUD nativo en la franja: barra de tiempo, 2 indicadores de carga de purga y aviso de tiempo ganado (`+1.5s`).
- Controles: `←↑→↓` y `WASD` deslizan; `X` usa la purga. `P` (pausa) la maneja React.
- Gamepad virtual existente (SPEC 11): `touch.dpad` con las cuatro flechas y una acción `PURGA`, sin `repeat`.
- Leaderboard: sin cambios de código; usa `submitScore` y `scores.game_id = '2048'`.
- Actualizar `CLAUDE.md` y `references/implemented-games.md`.

**Out of scope (para specs futuras):**

- Gestos swipe, mouse y HiDPI.
- Skins (`skins.ts`; las añade `skin-designer`).
- Sonido y música.
- Otras habilidades, fichas especiales, otros tamaños de tablero y deshacer.
- Modo sin reloj (es la variante 01) y selector de modo.
- Cambios de esquema Supabase, de `GamePlayer` y del contrato `GameEvents`.
- Tests automatizados (no hay runner).

---

## Data model

Fila de catálogo:

    insert into public.games
      (id, title, short, long, cat, color, cover, players_min, players_max, controls, tags, difficulty, sort_order, published)
    values
      ('2048', '2048', 'Fusiona fichas antes de que acabe el tiempo.',
       'Desliza las fichas con las flechas o WASD y fusiona las iguales contra el reloj. Las fusiones de 16 o más devuelven segundos, encadenar movimientos con fusión multiplica tus puntos hasta ×5 y la tecla X purga las fichas de 2 y 4. Cada 30 segundos el reloj corre más rápido: la partida termina cuando llega a cero o el tablero se bloquea.',
       'ARCADE', 'cyan', 'cover-2048', 1, 1, '{keyboard}', '{CONTRARRELOJ,NÚMEROS}', 3, 7, false);

Definición del motor:

    export const game2048Def: GameEngineDef = {
      width: 480, height: 560,
      initialLives: 1,
      showLevel: true,
      stats: [
        { key: "time", label: "TIEMPO", color: "cyan", format: "int" },
        { key: "mult", label: "MULTI", color: "yellow", format: "int" },
      ],
      touch: {
        dpad: {
          up: { key: "ArrowUp", code: "ArrowUp", label: "▲" },
          left: { key: "ArrowLeft", code: "ArrowLeft", label: "◀" },
          right: { key: "ArrowRight", code: "ArrowRight", label: "▶" },
          down: { key: "ArrowDown", code: "ArrowDown", label: "▼" },
        },
        actions: [{ key: "x", code: "KeyX", label: "PURGA" }],
      },
      create: create2048,
    };

Estado interno (dentro de `create2048`): `grid: number[16]` (0 = vacía, índice `fila × 4 + columna`), `score`, `clock` (segundos, decimal), `started`, `playedMs`, `level`, `chain`, `charges`, `anim { moves: { from, to, value }[], merged: number[], spawned: number[], purged: number[], elapsed } | null`, `gainPopup { seconds, age } | null`, `lastStats { time, mult }` (últimos valores emitidos), `statsPending`, `paused`, `finished`, `destroyed`, `lastTime`, `rafId`.

Convenciones fijas (heredadas de SPEC 05):

- Eventos solo al cambiar el valor, nunca por frame: `onStat("time", ceil(clock))` se emite cuando cambia el entero, no el decimal.
- Al iniciar/reiniciar se emiten `onScore(0)`, `onLives(1)` y `onLevel(1)` de forma síncrona, y `onStat("time", 45)` y `onStat("mult", 1)` en el **primer frame** del loop: `GamePlayer` vacía `stats` justo después de llamar a `restart()`, así que una emisión síncrona se perdería.
- Game over por tiempo: `onStat("time", 0)`, `onLives(0)`, `onGameOver(score)`. Por bloqueo: `onLives(0)`, `onGameOver(score)`. El HUD oculta un stat con valor 0 (comportamiento del contrato).
- Al terminar, la animación en curso salta a su final, se dibuja un último frame y el motor deja de actualizar y de reaccionar a teclas.
- Se ignoran `keydown` con target `input/textarea/select` y los que llevan `ctrlKey`, `metaKey` o `altKey`. `preventDefault` en flechas (también en repeticiones) solo con el juego activo y sin pausa.
- `e.repeat` no mueve ni purga. No se filtra `e.isTrusted` (rompería el gamepad virtual).
- Pausa detiene rAF y reloj y dibuja un frame con las **fichas ocultas** (todas las celdas ocupadas en `#26263f`, sin número). Reanudar vuelve a mostrarlas y pone `lastTime = null`.
- `blur` pone `lastTime = null` pero no pausa: si la ventana sigue visible, el reloj corre. `dt` capado a **50 ms**.
- `destroy()` idempotente y seguro en StrictMode; cancela rAF y listeners (`keydown`, `blur`). No hay carga asíncrona.
- Sin overlays de pausa ni game over dentro del canvas.

**Reglas del juego:**

- **Inicio:** tablero 4×4 con **2 fichas** en celdas libres al azar, reloj en **45 s**, nivel 1, cadena 0 y **1** carga de purga. Toda ficha nueva vale **2** (probabilidad 0,9) o **4** (0,1).
- **Arranque del reloj:** está parado hasta el primer movimiento válido o la primera purga.
- **Movimiento y fusión:** todas las fichas se deslizan hasta el borde o hasta otra ficha, resolviendo cada línea desde el borde de destino. Dos iguales contiguas forman una del doble; cada ficha se fusiona **como máximo una vez por movimiento**. Hacia la izquierda: `[2,2,2,2] → [4,4,0,0]`, `[2,2,2,0] → [4,2,0,0]`, `[4,2,2,0] → [4,4,0,0]`.
- **Movimiento nulo:** si nada cambia, no aparece ficha, no arranca el reloj y no se rompe la cadena.
- **Ficha nueva:** tras cada movimiento válido aparece exactamente **1** en una celda libre al azar.
- **Nivel:** `level = 1 + floor(playedMs / 30000)`, donde `playedMs` cuenta solo con el reloj en marcha. Sin máximo.
- **Vaciado del reloj:** `1 + 0,1 × (level − 1)` segundos de reloj por segundo real (nivel 1: 1,0; nivel 5: 1,4; nivel 11: 2,0). Sin máximo.
- **Tiempo ganado** por cada fusión, según la ficha resultante; las de un mismo movimiento se suman y el reloj nunca pasa de **60 s**:

| Ficha resultante | Segundos |
| ---------------- | -------- |
| 4 u 8            | 0        |
| 16               | 0,5      |
| 32               | 1        |
| 64               | 1,5      |
| 128              | 2        |
| 256              | 3        |
| 512 o más        | 4        |

- **Cadena:** un movimiento válido con al menos una fusión suma 1 a `chain`; uno sin fusión la pone a 0. `mult = min(1 + floor(chain / 3), 5)`: ×2 con 3, ×3 con 6, ×4 con 9 y ×5 con 12 o más.
- **Puntaje:** suma de las fichas resultantes del movimiento × `mult`, calculado **después** de actualizar la cadena. Ejemplo: el tercer movimiento seguido con fusión, si crea un 8, suma 16. El tiempo restante no da puntos.
- **Purga (`X`):** gasta 1 carga y elimina todas las fichas de valor **2 y 4**. No da puntos ni tiempo, no añade ficha nueva y pone la cadena a 0. Si el tablero queda vacío, aparecen 2 fichas. Sin cargas o sin fichas de 2 o 4, no hace nada ni gasta carga.
- **Cargas:** cada fusión que crea una ficha de **128 o más** da 1 carga, con un máximo de **2**; las sobrantes se pierden.
- **Fin por tiempo:** `clock ≤ 0`.
- **Fin por bloqueo:** tras aparecer la ficha nueva, no hay movimientos posibles **y** la purga no se puede usar (0 cargas o ninguna ficha de 2 o 4). Si se puede usar, la partida sigue y los indicadores de carga parpadean cada 250 ms.
- **Estado y animación:** tablero, reloj y puntaje se actualizan al pulsar; la animación es solo visual. Una pulsación a mitad de animación la salta a su final y se aplica.
- **Tiempos:** deslizamiento **70 ms**; después, a la vez, fusión con escala 1 → 1,15 → 1 y ficha nueva con escala 0 → 1, ambas en **80 ms**. Las fichas purgadas se encogen a 0 en **150 ms**.
- **Franja (y de 0 a 80):** barra en (16, 16) de 448×24 px, con relleno proporcional a `clock / 60`: `#00ff88` por encima de 20 s, `#ffe600` de 10 a 20 s y `#ff2bd6` por debajo de 10 s. Cargas: círculos de radio 10 centrados en (26, 60) y (58, 60), llenos `#00f5ff` o con solo borde. Aviso de tiempo: `bold 20px monospace`, `#00ff88`, alineado a la derecha en (464, 60), visible **600 ms**.
- **Tablero (y de 80 a 560):** margen y separación de **16 px**, celdas de **100×100 px**, esquinas de radio 8. Origen de cada celda: `x = 16 + columna × 116`, `y = 96 + fila × 116`.
- **Dibujo:** fondo `#0a0a18`, celda vacía `#17172a`. Texto `bold <N>px monospace` centrado, con N = 48 (1–2 dígitos), 40 (3), 32 (4), 26 (5), 22 (6).

| Valor      | Relleno   | Texto     |
| ---------- | --------- | --------- |
| 2          | `#1f3b4d` | `#e8faff` |
| 4          | `#1f5a73` | `#e8faff` |
| 8          | `#00b8d4` | `#0a0a18` |
| 16         | `#00e5a0` | `#0a0a18` |
| 32         | `#39ff14` | `#0a0a18` |
| 64         | `#c6ff00` | `#0a0a18` |
| 128        | `#ffe600` | `#0a0a18` |
| 256        | `#ffb000` | `#0a0a18` |
| 512        | `#ff7a00` | `#0a0a18` |
| 1024       | `#ff4d6d` | `#0a0a18` |
| 2048       | `#ff2bd6` | `#0a0a18` |
| 4096 o más | `#ffffff` | `#0a0a18` |

Las fichas 2 y 4 llevan borde de 2 px `#4fc3e0` para separarse del fondo.

---

## Implementation plan

1. Leer `node_modules/next/dist/docs/01-app/` según `AGENTS.md` y `lib/games/snake/engine.ts`. Crear `.cover-2048`. Aplicar la migración `add_game_2048` con `published = false` (`mcp__supabase__apply_migration`) y anotarla en `references/production/prod-setup.md`. Verificar: `execute_sql` con `select * from games where id = '2048'` muestra la fila; `npm run build`.
2. Crear `lib/games/2048/board.ts` y `lib/games/2048/rules.ts`. Verificar: `npm run lint`; los ejemplos de fusión dan el resultado del spec, `drain(5)` = 1,4, `multiplier(3)` = 2, `multiplier(30)` = 5, `timeGain(8)` = 0 y `timeGain(1024)` = 4 (script temporal, no se versiona).
3. Crear `lib/games/2048/draw.ts`. Verificar: `npm run lint`.
4. Crear `lib/games/2048/engine.ts` y exportar `game2048Def`. Verificar: `npm run lint` y `npm run build`.
5. Registrar `"2048"` en `lib/games/registry.ts`. Verificar: `/games/2048/jugar` carga el canvas (con `published = false` la ficha da 404; probar `/jugar`).
6. Verificar en navegador (Playwright o manual): las cuatro direcciones, pulsaciones rápidas, tiempo ganado, cadena y su ruptura, purga con y sin carga, subida de nivel, fin por tiempo, fin por bloqueo, pausa con fichas ocultas, gamepad virtual, FIN, guardar puntaje, "JUGAR DE NUEVO" y consola limpia. Jugar además 5 partidas completas y anotar su duración.
7. `update games set published = true where id = '2048'`. Verificar: tarjeta en `/games` y home, ficha, top 10 y pestaña en `/salon`; `get_advisors` sin advertencias nuevas. Borrar las filas de prueba de `scores`.
8. Actualizar `CLAUDE.md` y `references/implemented-games.md`. Verificar: `npm run lint` y `npm run build`.

---

## Acceptance criteria

- [ ] `npm run lint` y `npm run build` terminan sin errores.
- [ ] `games` contiene `2048` con `published = true` y los metadatos del spec (`sort_order` 7); `get_advisors` sin nuevas advertencias.
- [ ] La tarjeta (con `.cover-2048`), la ficha `/games/2048` y el home muestran el juego desde la BD (ARCADE, cyan, dificultad 3, tags `CONTRARRELOJ`/`NÚMEROS`, 1 jugador, teclado).
- [ ] `/games/2048/jugar` muestra el canvas 480×560 sin deformar ni desbordar a 375 px y 1280 px.
- [ ] La partida empieza con 2 fichas, TIEMPO 45, MULTI 1, nivel 1 y 1 carga; el reloj no baja hasta el primer movimiento válido o purga.
- [ ] Flechas y `WASD` deslizan en las cuatro direcciones; las flechas no hacen scroll; mantener una tecla mueve una sola vez.
- [ ] `[2,2,2,2]` a la izquierda da `[4,4,0,0]`; `[4,2,2,0]` da `[4,4,0,0]`; un movimiento nulo no cambia nada.
- [ ] Tras un único movimiento y sin tocar nada más, la partida termina por tiempo a los 43,6 s (±0,5 s): 30 s a ritmo 1,0 y el resto a 1,1.
- [ ] El nivel sube cada 30 s de reloj en marcha.
- [ ] Crear un 16 devuelve 0,5 s, un 64 devuelve 1,5 s y un 512 devuelve 4 s; el reloj no pasa de 60 s.
- [ ] El tercer movimiento seguido con fusión puntúa ×2 y el duodécimo ×5; un movimiento válido sin fusión devuelve MULTI a 1.
- [ ] `X` elimina todas las fichas de 2 y 4, gasta 1 carga y no suma puntos; sin cargas o sin fichas de 2 o 4 no hace nada.
- [ ] Crear una ficha de 128 o más da 1 carga; nunca hay más de 2.
- [ ] Con el tablero bloqueado y purga utilizable, la partida sigue y los indicadores parpadean; sin purga utilizable, termina.
- [ ] Ambos finales dejan la vida en 0 y abren el modal una sola vez con el puntaje correcto.
- [ ] TIEMPO se emite como máximo cuando cambia el segundo entero, no en cada frame.
- [ ] Pausa (botón y `P`) detiene el reloj y oculta los números; al reanudar vuelven el tablero y el tiempo exactos.
- [ ] FIN y game over natural abren el modal con el puntaje correcto; escribir en el input (flechas, WASD y `X`) no afecta al juego.
- [ ] El gamepad virtual mueve una vez por toque y el botón A purga en un dispositivo táctil.
- [ ] Guardar inserta en `scores` con `game_id = '2048'`, nombre y puntaje; sin doble envío.
- [ ] El puntaje aparece en `/games/2048` (top 10) y en una pestaña de `/salon`, sin reiniciar el servidor.
- [ ] "JUGAR DE NUEVO" empieza limpio: puntaje 0, nivel 1, 1 vida, 1 carga, reloj parado en 45, con TIEMPO y MULTI visibles sin tener que mover.
- [ ] Desmontar en juego cancela rAF y listeners; en StrictMode no hay doble loop (el reloj no baja al doble de velocidad).
- [ ] Los demás juegos de `ENGINES` siguen sin regresión.
- [ ] Sin errores ni warnings de hydration en `/games/2048/jugar`.
- [ ] `CLAUDE.md` y `references/implemented-games.md` listan el juego; la migración consta en `prod-setup.md`.

---

## Decisions

- **Sí:** reloj recargable con vaciado creciente y sin máximo. Garantiza que incluso un jugador muy rápido termine perdiendo.
- **Sí:** solo devuelven tiempo las fusiones de 16 o más. **No:** premiar también 4 y 8; bastaría con pulsar al azar para sobrevivir.
- **Sí:** cadena que se rompe con un movimiento sin fusión. **No:** ventana de tiempo para la cadena; el reloj ya presiona.
- **Sí:** purga con cargas que se ganan creando 128. Da salida a un tablero bloqueado y obliga a decidir cuándo perder la cadena.
- **Sí:** tecla `X` para la purga. **No:** `Espacio`, que también activa el botón de la interfaz que tenga el foco.
- **Sí:** ocultar las fichas en pausa. La capa de pausa de React es semitransparente y dejaría pensar con el reloj parado.
- **Sí:** el reloj empieza con la primera acción, para no gastar tiempo mientras carga la página.
- **Sí:** `initialLives: 1` para mantener el orden `onLives(0)` → `onGameOver`, y `showLevel: true` porque el nivel marca el ritmo del reloj.
- **Sí:** TIEMPO en segundos enteros y barra en el canvas para el detalle. **No:** décimas en React; provocarían diez renders por segundo.
- **Sí:** emitir los stats iniciales en el primer frame. **No:** modificar `GamePlayer`, que es genérico.
- **Sí:** `cat` ARCADE, porque manda el ritmo. **No:** PUZZLE, que corresponde a la variante 01.
- **Sí:** `controls = {keyboard}`, igual que Snake y Frogger, que también declaran `touch`.
- **Sí:** `sort_order` 7. **No:** 6, reservado por `missile-command`.
- **Sí:** publicar al final y reutilizar `scores`/`submitScore`. **No:** tablas o columnas nuevas.
- **No:** sonido, skins ni HiDPI (specs o subagentes aparte).

---

## Risks

| Risk | Mitigation |
| ---- | ---------- |
| El balance del reloj es una estimación sin probar: se esperan partidas de 1 a 5 minutos. | Medir 5 partidas en el paso 6. Si quedan fuera de ese rango, cambiar los números en este spec antes que en `rules.ts`. |
| Emitir el tiempo en cada frame satura React. | Comparar con `lastStats` y emitir solo si cambia el entero. |
| Tiempo agotado y tablero bloqueado en el mismo frame: doble game over. | Una sola función `finish()` protegida por `finished`. |
| Pausar para pensar da ventaja en el leaderboard. | Fichas ocultas en pausa; criterio de aceptación. |
| `dt` grande tras pausa o cambio de pestaña vacía el reloj de golpe. | `lastTime = null` al reanudar y en `blur`; `dt` capado a 50 ms. |
| Los stats iniciales desaparecen al pulsar "JUGAR DE NUEVO". | Se emiten en el primer frame (`statsPending`); hay criterio de aceptación. |
| La purga vacía el tablero y deja al jugador sin movimientos. | Si queda vacío aparecen 2 fichas; si queda alguna ficha, siempre hay hueco para mover. |
| Atajos como Ctrl+W o Ctrl+X se interpretan como acciones. | Se ignoran las teclas con `ctrlKey`, `metaKey` o `altKey`. |
| Doble loop por StrictMode: el reloj bajaría al doble de velocidad. | `destroy` idempotente que cancela rAF y listeners; criterio de aceptación. |
| Un id numérico se trata como número. | Clave `"2048"` en `ENGINES` e id `'2048'` entre comillas en SQL; la clase CSS empieza por letra (`cover-2048`). |
| Next 16 difiere del conocimiento previo. | El paso 1 consulta `node_modules/next/dist/docs/`. |

---

## What is **not** in this spec

- Modo clásico sin reloj (variante 01) y selector de modo.
- Otras habilidades, fichas especiales, otros tamaños de tablero y deshacer.
- Gestos swipe, mouse y HiDPI.
- Skins (classic/neon/retro).
- Sonido y música.
- Overlays de pausa o game over dentro del canvas.
- Cambios de esquema Supabase, de `GamePlayer` o del contrato de motores.
- Tests automatizados.

Cada uno, si llega, va en su propio spec.

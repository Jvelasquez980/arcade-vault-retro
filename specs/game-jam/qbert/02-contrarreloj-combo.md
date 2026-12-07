# SPEC GJ-qbert-02 — Juego real: Q\*BERT (variante: contrarreloj de combos) (motor TS nuevo + canvas en React)

> **Status:** Propuesto
> **Depends on:** SPEC 05, SPEC 06, SPEC 07
> **Date:** 2026-12-07
> **Variant:** 02 de 2 — Contrarreloj moderno: sin vidas, el tiempo es el recurso; pirámides encadenadas que crecen de 5 a 7 filas, combos por avanzar sin pausas, relojes que dan segundos y solo bolas como peligro.
> **Objective:** Crear un motor TypeScript de Q\*bert (variante contrarreloj de combos) dibujado con primitivas, registrado en `ENGINES`, publicado en el catálogo y con leaderboard en `/games/qbert` y `/salon`.

---

## Por qué existe este spec

Variante 02 de 2 de la game jam de Q\*bert. Conserva el núcleo (saltos diagonales en una pirámide isométrica cambiando el color de los cubos) pero cambia la estructura de partida: **no hay vidas**, hay un **reloj** de 45 s que solo se recarga completando pirámides o recogiendo relojes; golpes y caídas **restan tiempo** en vez de matar. Las pirámides se suceden sin fin y **crecen** (5 → 6 → 7 filas) mientras la regla de color se endurece. La puntuación premia la **ruta**: cada aterrizaje que avanza un cubo sube un **combo** que multiplica los puntos, y quedarse 1,5 s sin avanzar o retroceder un cubo lo rompe. No hay Coily, discos, bola verde ni Sam: el peligro son bolas rojas y rápidas cada vez más densas. Se distingue de la variante 01 (clásica: 3 vidas, pirámide fija de 28 cubos, rondas, Coily, discos y auxiliares).

**No hay código original que portar** ni assets: `references/started-games/` solo trae Asteroids, Tetris y Arkanoid, y `references/snake-assets/` es de Snake. El motor se escribe desde cero con el patrón `createX(canvas, events, skin?) → GameController` de SPEC 05/07 (referencia vigente: `lib/games/snake/engine.ts`) y todo se dibuja con polígonos, arcos y gradientes. No existe `.cover-qbert` en `app/globals.css`; se crea.

Decisiones fijadas por el agente (no se reabren): `id` `qbert`, título `Q*BERT`, `cat` `ARCADE`, color `cyan`, `sort_order` **7** (siguiente libre; frogger = 5 y `missile-command` reserva el 6 en su game jam), dificultad 3, tags `CONTRARRELOJ` y `COMBOS`, 1 jugador, teclado. Canvas **600×540**. **Sin vidas** (sin `initialLives`), **nivel = número de pirámide** (`showLevel: true`), stats extra `TIEMPO` y `COMBO`. Salto con animación de arco de **220 ms**. Sin sonido, sin imágenes.

Reglas definidas por este spec: ver "Reglas del juego" en Data model. No se inventan reglas en implementación.

---

## Scope

**In:**

- Motor `lib/games/qbert/engine.ts`: sin globals de módulo; exporta `qbertDef: GameEngineDef` con `createQbert(canvas, events, skin?) → GameController` (el parámetro `skin` se acepta y se ignora hasta el spec de skins).
- Módulo `lib/games/qbert/pyramid.ts`: geometría y reglas puras (`pyramidRows(n)`, `cubeCenter(rows, r, c)`, `onPyramid(rows, r, c)`, `step(r, c, dir)`, `applyLanding(state, rule)`, `ruleFor(n)`, `isComplete(states, rule)`).
- Módulo `lib/games/qbert/balance.ts`: funciones puras (`spawnMs(n)`, `ballMs(n)`, `maxBalls(n)`, `comboPoints(combo)`, `pyramidBonus(n, secondsLeft)`, `addTime(ms, delta)`) y la tabla `PYRAMID_COLORS`.
- Módulo `lib/games/qbert/draw.ts`: `drawBackground`, `drawCube`, `drawQbert` (con parpadeo de invulnerabilidad), `drawBall`, `drawClock`, `drawTimePopup`, `drawTargetIndicator` con Canvas 2D. Todo color sale de una constante `PALETTE` del motor (facilita el spec de skins posterior).
- Entrada `qbert` en `lib/games/registry.ts`.
- Clase `.cover-qbert` en `app/globals.css`: fondo `radial-gradient(circle at 50% 30%,#002a3a,#0a0a18)`; `::after` con una pirámide de 3 filas de rombos cian/magenta (`linear-gradient` con `clip-path: polygon(50% 0,100% 100%,0 100%)`) y `::before` con un anillo de reloj `#ffe600` de 16 px (`radial-gradient` con hueco) arriba a la derecha, `filter: drop-shadow(0 0 6px rgba(0,245,255,0.6))`.
- Migración `add_game_qbert`: `insert` en `games` (`published = false`), luego `update` a `true` al verificar. Registrar ambas en la tabla de `references/production/prod-setup.md`.
- Canvas lógico **600×540**.
- HUD de React: puntaje, **nivel** (pirámide) y stats extra `time` ("TIEMPO", `int`, color `cyan`) y `combo` ("COMBO", `int`, color `magenta`). Sin vidas.
- En el canvas solo hay elementos de juego: el **indicador de color objetivo** (cubo pequeño arriba a la izquierda, sin texto) y los textos efímeros `+3s` / `−5s` sobre Q\*bert. Sin HUD de texto ni overlays.
- Controles: saltos diagonales con flechas rotadas, `WASD` equivalente y `Q/E/Z/C` literales. `P` (pausa) la maneja React.
- Leaderboard: sin cambios de código; usa `submitScore` y `scores.game_id = 'qbert'`.
- Actualizar `CLAUDE.md` (lista de motores y specs) y `references/implemented-games.md` (fila `qbert`).

**Out of scope (para specs futuras):**

- Controles táctiles / gamepad virtual (`touch` en el def; lo añade `mobile-porter`), mouse, HiDPI.
- Skins (`skins.ts`; lo añade `skin-designer`).
- Sonido y música.
- Vidas, Coily, discos, bola verde, Sam y cualquier enemigo perseguidor.
- Power-ups distintos del reloj (congelar, escudo, multiplicadores).
- Selector de dificultad, duración configurable o modos.
- Cambios de esquema Supabase y del contrato `GameEvents`.
- Tests automatizados (no hay runner).

---

## Data model

Fila de catálogo:

    insert into public.games
      (id, title, short, long, cat, color, cover, players_min, players_max, controls, tags, difficulty, sort_order, published)
    values
      ('qbert', 'Q*BERT', 'Pinta pirámides contra el reloj.',
       'Salta en diagonal para cambiar todos los cubos de la pirámide al color objetivo antes de que se acabe el tiempo. Cada pirámide completada suma 10 segundos y la siguiente es más grande y exigente. Encadena cubos sin pausas para subir el combo y multiplicar los puntos; recoge relojes para ganar segundos y esquiva las bolas: cada golpe o caída te cuesta 5 segundos.',
       'ARCADE', 'cyan', 'cover-qbert', 1, 1, '{keyboard}', '{CONTRARRELOJ,COMBOS}', 3, 7, false);

Definición del motor:

    export const qbertDef: GameEngineDef = {
      width: 600, height: 540,
      showLevel: true,
      stats: [
        { key: "time", label: "TIEMPO", color: "cyan", format: "int" },
        { key: "combo", label: "COMBO", color: "magenta", format: "int" },
      ],
      create: createQbert,
    };

Estado interno (dentro de `createQbert`): `n` (pirámide actual), `rows`, `rule`, `cubes: number[]` (estados 0 = inicio, 1 = intermedio, 2 = objetivo; índice `r*(r+1)/2 + c`), `qbert { r, c, fromR, fromC, t, mode: "idle" | "jump" | "fall" }`, `invulnMs`, `buffered: Dir | null`, `held: Set<Dir>`, `balls: { fast, r, c, fromR, fromC, t, timer, mode: "drop" | "idle" | "jump" | "fall" }[]`, `clock { r, c, ms } | null`, `clockTimer`, `spawnTimer`, `popups: { text, x, y, ms }[]`, `timeLeftMs`, `combo`, `sinceProgressMs`, `flashMs`, `score`, `lastTimeEmitted`, `paused`, `finished`, `lastTime`, `rafId`, `destroyed`.

Convenciones fijas (heredadas de SPEC 05):

- Eventos solo al cambiar el valor, nunca por frame: `onScore`, `onLevel`, `onStat("time", s)`, `onStat("combo", k)`. Al iniciar/reiniciar se emiten `onScore(0)`, `onLevel(1)`, `onStat("time", 45)`, `onStat("combo", 0)` (valor 0 oculta el stat; esperado al inicio).
- `onStat("time", s)` con `s = Math.ceil(timeLeftMs / 1000)`, emitido solo cuando `s` cambia (una vez por segundo o al sumar/restar tiempo).
- Game over: esta variante **no tiene vidas**, así que no se emite `onLives`; al agotarse el tiempo se emite `onStat("time", 0)` y luego `onGameOver(score)`; el motor deja de actualizar y de reaccionar a teclas. El último frame queda en el canvas.
- Se ignoran `keydown/keyup` con target `input/textarea/select`; `preventDefault` en flechas solo con el juego activo y sin pausa. No se filtra `e.isTrusted` (SPEC 11).
- Pausa/blur/destroy vacían `held` y `buffered`; al reanudar se reinicia `lastTime`; `dt` capado a **50 ms**. El reloj de juego no avanza en pausa.
- `destroy()` idempotente y seguro en StrictMode; cancela rAF y listeners (`keydown`, `keyup`, `blur`). No hay recursos asíncronos: el loop arranca en `create`.
- Sin overlays de pausa ni game over dentro del canvas.

**Reglas del juego:**

- **Tamaño de pirámide** (`pyramidRows(n)`): pirámides 1–2 → **5 filas** (15 cubos); 3–5 → **6 filas** (21); 6 en adelante → **7 filas** (28).
- **Geometría:** cara superior en rombo de **64×32 px**, caras laterales de **32 px**. `cubeCenter(rows, r, c) = (300 + (c − r/2) × 64, 120 + 24 × (7 − rows) + 48 × r)`; con 7 filas `(0,0) = (300,120)` y `(6,6) = (492,408)`; con 5 filas `(0,0) = (300,168)`. Cubos dibujados fila a fila de atrás hacia delante.
- **Saltos** (dirección → celda destino):
  - arriba-derecha: `(r − 1, c)` — `↑`, `W`, `E`
  - abajo-derecha: `(r + 1, c + 1)` — `→`, `D`, `C`
  - abajo-izquierda: `(r + 1, c)` — `↓`, `S`, `Z`
  - arriba-izquierda: `(r − 1, c − 1)` — `←`, `A`, `Q`
- **Movimiento de Q\*bert:** cada salto dura **220 ms** con arco parabólico de **22 px**. Una pulsación durante un salto se guarda en `buffered` (solo la última). Al aterrizar: si hay `buffered`, salta en esa dirección; si no, si hay una tecla mantenida (`held`), salta en la última pulsada; si no, queda quieto. `e.repeat` se ignora.
- **Reglas de color por pirámide** (`ruleFor(n)`):
  - 1–2 `uno`: inicio → objetivo; el objetivo se queda.
  - 3–4 `dos`: inicio → intermedio → objetivo; el objetivo se queda.
  - ≥ 5 impar `alterna`: inicio ↔ objetivo en cada aterrizaje.
  - ≥ 6 par `dos-alterna`: inicio → intermedio → objetivo; aterrizar en objetivo lo devuelve a intermedio.
- **Colores** (`PYRAMID_COLORS`, cicla por `n`; `inicio / intermedio / objetivo`): P1 `#1b2a6b / #ff2bd6 / #00f5ff`; P2 `#4a1b6b / #ffe600 / #39ff14`; P3 `#1b5a4a / #00f5ff / #ffe600`; P4 `#6b1b3a / #39ff14 / #ff2bd6`. Caras laterales fijas: izquierda `#2a3a66`, derecha `#141c3a`.
- **Combo y puntos por aterrizaje:**
  - **Avance** (0→1, 1→2 o 0→2): `combo + 1` (sin tope) → suma `comboPoints(combo) = 10 × min(combo, 10)` (10, 20, … 100) y `sinceProgressMs = 0`.
  - **Sin cambio** (cubo ya en objetivo en `uno`/`dos`): no suma ni rompe el combo.
  - **Retroceso** (objetivo → inicio en `alterna`, objetivo → intermedio en `dos-alterna`): `combo = 0`, 0 puntos.
  - El combo también vuelve a 0 si `sinceProgressMs` llega a **1500 ms**, al recibir un golpe o al caer.
  - `onStat("combo", combo)` solo cuando cambia.
- **Tiempo:** `timeLeftMs` empieza en **45000** y baja con `dt` mientras se juega (también durante caídas e invulnerabilidad; no durante pausa ni el destello de pirámide completa). `addTime(ms, delta)` limita el resultado a **[0, 60000]**. Al llegar a 0 → game over.
- **Pirámide completa** (todos los cubos en objetivo tras un aterrizaje): suma `pyramidBonus(n, s) = 250 × n + 20 × s` con `s = Math.ceil(timeLeftMs / 1000)` antes de recargar; luego **+10000 ms** (tope 60000) con popup `+10s`. Destello de **1000 ms** (cubos parpadean cada 125 ms; teclas ignoradas, reloj de juego detenido), se eliminan bolas y reloj, `n + 1` → `onLevel(n)`, nueva pirámide con `pyramidRows(n)` en estado inicio y Q\*bert quieto en `(0,0)`. El combo **se conserva** entre pirámides (si no vence por los 1500 ms; el destello no cuenta para ese plazo).
- **Caída:** saltar fuera de la pirámide → caída de **500 ms** → **−5000 ms** (popup `−5s`), `combo = 0`, reaparece quieto en `(0,0)` con **1500 ms** de invulnerabilidad. Las bolas no se eliminan. No hay discos.
- **Bolas** (único peligro):
  - Caen desde `y = 0` sobre `(1, 0)` o `(1, 1)` al azar en **400 ms** (inofensivas mientras caen); luego saltan abajo-izquierda o abajo-derecha al azar cada `ballMs(n) = max(380, 650 − 25 × (n − 1))` ms (salto de 200 ms). Al saltar desde la última fila caen fuera y desaparecen.
  - **Roja** `#ff3355` (radio 9). **Rápida** `#ff8a00` (radio 8): desde la pirámide 4, con probabilidad **0.3** al aparecer; su intervalo es `round(0.7 × ballMs(n))`.
  - Aparición: la primera **1500 ms** tras empezar cada pirámide; luego cada `spawnMs(n) = max(700, 2000 − 150 × (n − 1))` ms, solo si las bolas vivas son menos que `maxBalls(n) = min(2 + floor((n − 1) / 2), 6)` (si no, el temporizador se reinicia sin crear bola).
- **Golpe:** distancia entre los "pies" (centro de cara superior con el arco aplicado) de Q\*bert y una bola **< 22 px**, con la bola fuera de `drop`/`fall`, Q\*bert fuera de `fall` y `invulnMs ≤ 0` → **−5000 ms** (popup `−5s`), `combo = 0`, `invulnMs = 1500` (Q\*bert parpadea cada 100 ms). Q\*bert **no** se detiene ni vuelve a la cima y la bola sigue su camino.
- **Relojes:** `clockTimer` suma `dt` solo cuando no hay reloj; al llegar a **8000 ms** aparece un reloj en un cubo al azar distinto de la celda actual y de la de destino de Q\*bert, y dura **4000 ms** (parpadea en los últimos 1000 ms). Aterrizar en su cubo: **+3000 ms** (popup `+3s`) y **+50** puntos (no afecta al combo). Al desaparecer o recogerse, `clockTimer = 0`.
- **Popups:** texto 16 px monoespaciado (`+Ns` `#39ff14`, `−5s` `#ff3355`) que sube 24 px y se desvanece en 700 ms.
- **Indicador de objetivo:** cubo de 32×16 px en `(48, 40)` con la cara superior del color objetivo (en `dos`/`dos-alterna` se añade a la derecha un cubo con el intermedio y una flecha).
- **Dibujo:** fondo `#020a12` con gradiente radial `#002a3a` detrás de la pirámide. Q\*bert: cuerpo `#ff8a00` (círculo de radio 12), hocico tubular, ojos blancos con pupila negra, orientado según la última dirección. Reloj: círculo `#ffe600` de radio 10 con dos manecillas negras.

---

## Implementation plan

1. Leer `node_modules/next/dist/docs/01-app/` según `AGENTS.md` y `lib/games/snake/engine.ts` (patrón vigente). Crear `.cover-qbert` en `app/globals.css`. Aplicar migración `add_game_qbert` con `published = false` (`mcp__supabase__apply_migration`) y anotarla en `references/production/prod-setup.md`. Verificar: `execute_sql` `select * from games where id = 'qbert'` muestra la fila; `npm run build`.
2. Crear `lib/games/qbert/pyramid.ts`. Verificar: `npm run lint`; `pyramidRows(2) = 5`, `pyramidRows(3) = 6`, `pyramidRows(6) = 7`, `cubeCenter(5,0,0) = (300,168)`, `cubeCenter(7,6,6) = (492,408)`, `onPyramid(5,5,0) = false`, `ruleFor(5) = "alterna"`, `ruleFor(6) = "dos-alterna"`.
3. Crear `lib/games/qbert/balance.ts`. Verificar: `npm run lint`; `spawnMs(1) = 2000`, `spawnMs(10) = 700`, `ballMs(1) = 650`, `ballMs(20) = 380`, `maxBalls(1) = 2`, `maxBalls(9) = 6`, `comboPoints(3) = 30`, `comboPoints(15) = 100`, `pyramidBonus(2, 30) = 1100`, `addTime(58000, 10000) = 60000`, `addTime(3000, −5000) = 0`.
4. Crear `lib/games/qbert/draw.ts`. Verificar: `npm run lint`.
5. Crear `lib/games/qbert/engine.ts` y exportar `qbertDef`. Verificar: `npm run lint` y `npm run build`.
6. Registrar `qbert` en `lib/games/registry.ts`. Verificar: `/games/qbert/jugar` carga el canvas (con `published = false` la ficha da 404; probar `/jugar`).
7. Verificación en navegador (Playwright o manual): los 4 saltos con flechas, WASD y QEZC; buffer y mantenido; combo subiendo (10, 20, 30…) y rompiéndose a los 1,5 s sin avanzar; completar las pirámides 1–3 (bonus, +10 s, cambio a 6 filas y regla `dos`); recoger un reloj; golpe de bola (−5 s, parpadeo, sin detenerse); caída por el borde; agotar el tiempo; pausa (botón y `P`), FIN, guardar puntaje, "JUGAR DE NUEVO", consola limpia.
8. `update games set published = true where id = 'qbert'` (anotarla también en `prod-setup.md`). Verificar: tarjeta en `/games` y home, ficha, puntaje en top 10 y pestaña en `/salon`. Borrar filas de prueba de `scores`; `get_advisors` sin advertencias nuevas.
9. Actualizar `CLAUDE.md` y `references/implemented-games.md`; `npm run lint` y `npm run build`.

---

## Acceptance criteria

- [ ] `npm run lint` y `npm run build` terminan sin errores.
- [ ] `games` contiene `qbert` con `published = true` y los metadatos del spec (`sort_order` 7); `get_advisors` sin nuevas advertencias.
- [ ] La tarjeta (con `.cover-qbert`), la ficha `/games/qbert` y el home muestran el juego desde la BD (1 jugador, teclado, tags `CONTRARRELOJ`/`COMBOS`, dificultad 3, color cian, categoría ARCADE).
- [ ] `/games/qbert/jugar` muestra el canvas 600×540 sin desborde a 375 px y 1280 px; el HUD no muestra vidas.
- [ ] `↑/W/E` salta arriba-derecha, `→/D/C` abajo-derecha, `↓/S/Z` abajo-izquierda y `←/A/Q` arriba-izquierda; las flechas no hacen scroll.
- [ ] Cada salto dura 220 ms; una pulsación durante el salto se ejecuta al aterrizar; mantener una tecla encadena saltos.
- [ ] La partida empieza con TIEMPO 45, pirámide 1 de 5 filas, regla `uno`, Q\*bert en `(0,0)`.
- [ ] Aterrizajes con avance consecutivos suman 10, 20, 30… hasta 100 por aterrizaje y el COMBO del HUD sube; 1,5 s sin avanzar, un retroceso, un golpe o una caída lo ponen a 0.
- [ ] Pisar un cubo ya en objetivo en `uno`/`dos` no suma ni rompe el combo.
- [ ] Completar una pirámide suma `250 × n + 20 × segundos restantes`, añade 10 s (tope 60), sube el nivel del HUD y genera la siguiente; la 3.ª tiene 6 filas y regla `dos`, la 6.ª tiene 7 filas y regla `dos-alterna`, la 5.ª `alterna`.
- [ ] La primera bola aparece a los 1500 ms de cada pirámide; luego cada `max(700, 2000 − 150 × (n − 1))` ms sin superar `maxBalls(n)`; desde la pirámide 4 aparecen bolas rápidas naranjas.
- [ ] Un golpe resta 5 s, muestra `−5s`, hace parpadear a Q\*bert 1500 ms (sin nuevos golpes) y no lo detiene ni lo devuelve a la cima.
- [ ] Caer por el borde resta 5 s y reaparece en `(0,0)` con invulnerabilidad; las bolas siguen.
- [ ] Cada 8 s sin reloj aparece uno durante 4 s; recogerlo suma 3 s y 50 puntos.
- [ ] TIEMPO baja 1 por segundo de juego y se detiene en pausa y durante el destello de 1000 ms.
- [ ] Al llegar TIEMPO a 0 se emite `onGameOver` (sin `onLives`) y se abre el modal con el puntaje correcto.
- [ ] El HUD de React refleja puntaje, nivel, TIEMPO y COMBO; sin eventos por frame.
- [ ] Pausa (botón y `P`) congela saltos, bolas, reloj de juego, relojes y combo; reanudar sin salto de tiempo ni tecla pegada.
- [ ] FIN y game over natural abren el modal con el puntaje correcto; teclear en el input (flechas, WASD, QEZC) no mueve a Q\*bert.
- [ ] Guardar inserta en `scores` con `game_id = 'qbert'`, nombre y puntaje; sin doble guardado.
- [ ] El puntaje aparece en `/games/qbert` (top 10) y en una pestaña de `/salon`, sin reiniciar el servidor.
- [ ] "JUGAR DE NUEVO" empieza limpio (puntaje 0, pirámide 1 de 5 filas, TIEMPO 45, COMBO 0, sin bolas ni reloj).
- [ ] Desmontar en juego cancela rAF y listeners; sin dos loops en StrictMode.
- [ ] Asteroids, Tetris, Arkanoid, Snake y Frogger sin regresión.
- [ ] Sin errores ni warnings de hydration en `/games/qbert/jugar`.
- [ ] `CLAUDE.md`, `references/implemented-games.md` y `references/production/prod-setup.md` actualizados.

---

## Decisions

- **Sí:** motor nuevo desde cero con reglas propias de esta variante; **No:** portar código externo (no existe en `references/`).
- **Sí:** todo con primitivas Canvas 2D; **No:** sprites ni imágenes (sin carga asíncrona; el loop arranca en `create`).
- **Sí:** tiempo como único recurso (sin `initialLives`); es la diferencia central con la variante 01 y da partidas de duración acotada (≈ 1–4 min). **No:** vidas ni continuaciones.
- **Sí:** golpes y caídas restan 5 s en lugar de matar, con 1500 ms de invulnerabilidad; **No:** limpiar enemigos tras un golpe (mantiene el ritmo).
- **Sí:** combo por avance con caducidad de 1500 ms y multiplicador con tope ×10; premia planificar rutas. **Sí:** retroceso rompe el combo y no suma (evita granjear en `alterna`).
- **Sí:** pirámide creciente 5 → 6 → 7 filas y regla cada 2 pirámides; **No:** rondas de 4 ni niveles con vida extra.
- **Sí:** relojes como único power-up. **No:** Coily, discos, bola verde ni Sam (son de la variante 01).
- **Sí:** stats `TIEMPO` (entero, segundos restantes) y `COMBO`; **Sí:** `showLevel` como número de pirámide.
- **Sí:** flechas rotadas 45° más `Q/E/Z/C` literales; encaja con el dpad táctil futuro sin cambiar el motor.
- **Sí:** valores de balance fijados en este spec, ajustables solo editándolo.
- **Sí:** color `cyan` y `.cover-qbert` nueva.
- **No:** sonido, táctil, mouse, HiDPI, skins (specs/subagentes aparte).
- **Sí:** publicar al final (`published = false` hasta verificar).
- **Sí:** leaderboard reutiliza `scores`/`submitScore`; **No:** tablas o columnas nuevas.
- **No:** tests automatizados; verificación manual/Playwright.

---

## Risks

| Risk                                                                                     | Mitigation                                                                                                              |
| ---------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| `GamePlayer` u otro componente asume que existen vidas.                                  | `initialLives` es opcional en el contrato (sin él no se muestra el HUD de vidas); verificar el HUD en el paso 7.         |
| Emitir `onStat("time")` por frame satura React.                                          | Emitir solo cuando cambia `Math.ceil(timeLeftMs / 1000)`.                                                               |
| Partidas infinitas si los relojes y bonus superan el gasto de tiempo.                    | Tope de 60 s, relojes cada 8 s con 4 s de vida y bolas más densas por pirámide; ajustar solo editando el spec.           |
| Flechas rotadas confunden al jugador nuevo.                                              | `Q/E/Z/C` literales y descripción en `long`; Q\*bert se orienta según la última dirección.                              |
| Orden de dibujo isométrico incorrecto con pirámides de distinto tamaño.                  | `cubeCenter` recibe `rows`; cubos fila a fila y entidades después, ordenadas por `y` de los pies.                       |
| Golpes encadenados por varias bolas en el mismo frame restan 10 s o más.                 | Tras el primer golpe `invulnMs = 1500` se fija antes de evaluar la siguiente bola.                                      |
| `dt` grande tras pausar o cambiar de pestaña consume tiempo o salta pasos.               | `lastTime` se reinicia al reanudar y tras blur; `dt` capado a 50 ms; el reloj de juego no avanza en pausa.              |
| Teclas WASD/QEZC interfieren con el input del modal.                                     | Ignorar `input/textarea/select`; `preventDefault` solo con juego activo y sin pausa.                                    |
| Tecla mantenida "pegada" tras perder foco.                                               | `blur` y `pause` vacían `held` y `buffered`.                                                                            |
| Doble loop / listeners por StrictMode.                                                   | `destroy` idempotente con bandera `destroyed`; criterio de aceptación.                                                  |
| Next 16 difiere del conocimiento previo.                                                 | Paso 1 consulta `node_modules/next/dist/docs/`.                                                                         |

---

## What is **not** in this spec

- Controles táctiles, gamepad virtual, mouse y móvil; HiDPI.
- Skins (classic/neon/retro).
- Sonido y música.
- Vidas, Coily, discos, bola verde, Sam y otros enemigos.
- Power-ups distintos del reloj.
- HUD nativo de texto dentro del canvas y overlays de pausa/game over.
- Selector de dificultad, duración configurable o modos alternativos.
- Cambios de esquema Supabase o del contrato de motores.
- Tests automatizados.

Cada uno, si llega, va en su propio spec.

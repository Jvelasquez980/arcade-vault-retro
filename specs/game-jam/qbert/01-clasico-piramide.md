# SPEC GJ-qbert-01 — Juego real: Q\*BERT (variante: clásico de pirámide) (motor TS nuevo + canvas en React)

> **Status:** Propuesto
> **Depends on:** SPEC 05, SPEC 06, SPEC 07
> **Date:** 2026-12-07
> **Variant:** 01 de 2 — Clásico arcade fiel: pirámide fija de 28 cubos, 3 vidas, niveles de 4 rondas con reglas de color cada vez más duras, Coily que persigue, discos de escape y enemigos auxiliares (bola roja, bola verde, Sam).
> **Objective:** Crear un motor TypeScript de Q\*bert (variante clásica) dibujado con primitivas, registrado en `ENGINES`, publicado en el catálogo y con leaderboard en `/games/qbert` y `/salon`.

---

## Por qué existe este spec

Variante 01 de 2 de la game jam de Q\*bert. Es la versión **fiel al arcade**: el jugador salta en diagonal sobre una pirámide isométrica de 7 filas para cambiar el color de la cara superior de cada cubo al color objetivo, mientras esquiva bolas rojas y a **Coily** (serpiente que nace de una bola morada y lo persigue). Tiene **vidas**, **discos** laterales que lo devuelven a la cima y sirven para hacer caer a Coily, y **niveles de 4 rondas** donde la regla de color se endurece (un paso → dos pasos → alterna → dos pasos alternando). Se distingue de la variante 02 (contrarreloj sin vidas, sin Coily ni discos, pirámide que crece, combos y relojes de tiempo).

**No hay código original que portar** ni assets: `references/started-games/` solo trae Asteroids, Tetris y Arkanoid, y `references/snake-assets/` es de Snake. El motor se escribe desde cero con el patrón `createX(canvas, events, skin?) → GameController` de SPEC 05/07 (referencia vigente: `lib/games/snake/engine.ts`) y todo se dibuja con polígonos, arcos y gradientes. No existe `.cover-qbert` en `app/globals.css`; se crea.

Decisiones fijadas por el agente (no se reabren): `id` `qbert`, título `Q*BERT`, `cat` `ARCADE`, color `yellow`, `sort_order` **7** (siguiente libre; frogger = 5 y `missile-command` reserva el 6 en su game jam), dificultad 4, tags `CLÁSICO` e `ISOMÉTRICO`, 1 jugador, teclado. Canvas **600×540**. **3 vidas** (`initialLives: 3`), **nivel** en el HUD (`showLevel: true`), stat extra `RONDA`. Salto con animación de arco de **300 ms**. Sin sonido, sin imágenes.

Reglas definidas por este spec: ver "Reglas del juego" en Data model. No se inventan reglas en implementación.

---

## Scope

**In:**

- Motor `lib/games/qbert/engine.ts`: sin globals de módulo; exporta `qbertDef: GameEngineDef` con `createQbert(canvas, events, skin?) → GameController` (el parámetro `skin` se acepta y se ignora hasta el spec de skins).
- Módulo `lib/games/qbert/pyramid.ts`: geometría y reglas puras (`ROWS = 7`, `cubeCenter(r, c)`, `onPyramid(r, c)`, `step(r, c, dir)`, `applyLanding(state, rule)`, `ruleForLevel(level)`, `isComplete(states, rule)`).
- Módulo `lib/games/qbert/balance.ts`: funciones puras de balance (`roundIndex(level, round)`, `spawnMs(ri)`, `ballMs(ri)`, `coilyMs(level)`, `maxReds(level)`, `roundBonus(ri)`, `discRows(round)`) y la tabla `ROUND_COLORS`.
- Módulo `lib/games/qbert/draw.ts`: `drawBackground`, `drawCube`, `drawDisc`, `drawQbert`, `drawBall`, `drawCoily`, `drawSam`, `drawCurse`, `drawTargetIndicator` con Canvas 2D. Todo color sale de una constante `PALETTE` del motor (facilita el spec de skins posterior).
- Entrada `qbert` en `lib/games/registry.ts`.
- Clase `.cover-qbert` en `app/globals.css`: fondo `radial-gradient(circle at 50% 30%,#2a1a00,#0a0a18)`; `::after` con una pirámide de 3 filas de rombos amarillos/azules (`linear-gradient` con `clip-path: polygon(50% 0,100% 100%,0 100%)`) y `::before` con un círculo naranja `#ff8a00` de 14 px (Q\*bert) sobre la cima, `filter: drop-shadow(0 0 6px rgba(255,230,0,0.6))`.
- Migración `add_game_qbert`: `insert` en `games` (`published = false`), luego `update` a `true` al verificar. Registrar ambas en la tabla de `references/production/prod-setup.md`.
- Canvas lógico **600×540**.
- HUD de React: puntaje, **3 vidas**, **nivel** y stat extra `round` ("RONDA", `int`, color `yellow`).
- En el canvas solo hay elementos de juego: el **indicador de color objetivo** (cubo pequeño arriba a la izquierda, sin texto) y el bocadillo de maldición `@!#?@!` al ser alcanzado. Sin HUD de texto ni overlays.
- Controles: saltos diagonales con flechas rotadas, `WASD` equivalente y `Q/E/Z/C` literales. `P` (pausa) la maneja React.
- Leaderboard: sin cambios de código; usa `submitScore` y `scores.game_id = 'qbert'`.
- Actualizar `CLAUDE.md` (lista de motores y specs) y `references/implemented-games.md` (fila `qbert`).

**Out of scope (para specs futuras):**

- Controles táctiles / gamepad virtual (`touch` en el def; lo añade `mobile-porter`), mouse, HiDPI.
- Skins (`skins.ts`; lo añade `skin-designer`).
- Sonido, música y voz sintetizada.
- Slick, Ugg, Wrongway y las demás criaturas no listadas en las reglas.
- Atracción/demo, pantalla de "nivel N" intermedia y animación de introducción.
- Selector de dificultad o modos.
- Cambios de esquema Supabase y del contrato `GameEvents`.
- Tests automatizados (no hay runner).

---

## Data model

Fila de catálogo:

    insert into public.games
      (id, title, short, long, cat, color, cover, players_min, players_max, controls, tags, difficulty, sort_order, published)
    values
      ('qbert', 'Q*BERT', 'Salta la pirámide y pinta cada cubo.',
       'Salta en diagonal por una pirámide de 28 cubos para cambiarlos todos al color objetivo. Esquiva las bolas rojas y a Coily, la serpiente que te persigue; usa los discos de los lados para escapar a la cima y hacer que Coily caiga al vacío. Cada nivel tiene cuatro rondas y reglas de color más exigentes. Tres vidas.',
       'ARCADE', 'yellow', 'cover-qbert', 1, 1, '{keyboard}', '{CLÁSICO,ISOMÉTRICO}', 4, 7, false);

Definición del motor:

    export const qbertDef: GameEngineDef = {
      width: 600, height: 540,
      initialLives: 3,
      showLevel: true,
      stats: [{ key: "round", label: "RONDA", color: "yellow", format: "int" }],
      create: createQbert,
    };

Estado interno (dentro de `createQbert`): `cubes: number[]` (28 estados 0 = inicio, 1 = intermedio, 2 = objetivo; índice `r*(r+1)/2 + c`), `level`, `round`, `rule`, `qbert { r, c, fromR, fromC, t, jumping, mode: "idle" | "jump" | "disc" | "fall" | "curse" }`, `buffered: Dir | null`, `held: Set<Dir>`, `discs: { side: "L" | "R", row, used }[]`, `lureCell { r, c, dir } | null`, `enemies: { kind: "red" | "purple" | "coily" | "green" | "sam", r, c, fromR, fromC, t, timer, mode: "drop" | "idle" | "jump" | "hatch" | "fall" }[]`, `spawnTimer`, `spawnCount`, `freezeMs`, `curseMs`, `flashMs`, `score`, `lives`, `paused`, `finished`, `lastTime`, `rafId`, `destroyed`.

Convenciones fijas (heredadas de SPEC 05):

- Eventos solo al cambiar el valor, nunca por frame: `onScore`, `onLives`, `onLevel`, `onStat("round", n)`. Al iniciar/reiniciar se emiten `onScore(0)`, `onLives(3)`, `onLevel(1)`, `onStat("round", 1)`.
- Game over: `onLives(0)` y luego `onGameOver(score)`; el motor deja de actualizar y de reaccionar a teclas. El último frame queda en el canvas.
- Se ignoran `keydown/keyup` con target `input/textarea/select`; `preventDefault` en flechas solo con el juego activo y sin pausa. No se filtra `e.isTrusted` (SPEC 11).
- Pausa/blur/destroy vacían `held` y `buffered`; al reanudar se reinicia `lastTime`; `dt` capado a **50 ms**.
- `destroy()` idempotente y seguro en StrictMode; cancela rAF y listeners (`keydown`, `keyup`, `blur`). No hay recursos asíncronos: el loop arranca en `create`.
- Sin overlays de pausa ni game over dentro del canvas.

**Reglas del juego:**

- **Geometría:** pirámide de **7 filas** (`r` 0–6, `c` 0–`r`, 28 cubos). Cara superior en rombo de **64×32 px**, caras laterales de **32 px** de alto. Centro de la cara superior: `cubeCenter(r, c) = (300 + (c − r/2) × 64, 120 + 48 × r)`; así `(0,0) = (300,120)`, `(6,0) = (108,408)`, `(6,6) = (492,408)`. Los cubos se dibujan de atrás hacia delante (fila 0 primero).
- **Saltos** (dirección → celda destino):
  - arriba-derecha: `(r − 1, c)` — `↑`, `W`, `E`
  - abajo-derecha: `(r + 1, c + 1)` — `→`, `D`, `C`
  - abajo-izquierda: `(r + 1, c)` — `↓`, `S`, `Z`
  - arriba-izquierda: `(r − 1, c − 1)` — `←`, `A`, `Q`
- **Movimiento de Q\*bert:** cada salto dura **300 ms** con arco parabólico de **28 px** de altura. Una pulsación durante un salto se guarda en `buffered` (solo la última). Al aterrizar: si hay `buffered`, salta en esa dirección; si no, si hay una tecla de dirección mantenida (`held`), salta en la última pulsada; si no, queda quieto. `e.repeat` se ignora (el mantenido lo gestiona `held`).
- **Aterrizaje en cubo:** aplica la regla de color del nivel (`applyLanding`). **+25** puntos solo si el cubo avanza hacia el objetivo (0→1, 1→2 o 0→2); los retrocesos no suman.
- **Reglas de color por nivel** (`ruleForLevel`):
  - Nivel 1 `uno`: inicio → objetivo; el objetivo se queda.
  - Nivel 2 `dos`: inicio → intermedio → objetivo; el objetivo se queda.
  - Nivel 3 `alterna`: inicio ↔ objetivo en cada aterrizaje.
  - Nivel ≥ 4 `dos-alterna`: inicio → intermedio → objetivo; aterrizar en objetivo lo devuelve a intermedio.
- **Colores por ronda** (`ROUND_COLORS`, cicla por ronda 1–4; `inicio / intermedio / objetivo`): R1 `#2b59ff / #ff2bd6 / #ffe600`; R2 `#7a7a7a / #00f5ff / #39ff14`; R3 `#b84cff / #ffe600 / #00f5ff`; R4 `#1fae0c / #ff8a00 / #ff2bd6`. Caras laterales fijas: izquierda `#3a3a66`, derecha `#1c1c3a`. El intermedio solo se usa en reglas `dos` y `dos-alterna`.
- **Ronda completa:** cuando los 28 cubos están en objetivo tras un aterrizaje. Suma `roundBonus(ri) = min(1000 + 250 × (ri − 1), 5000)` con `ri = (level − 1) × 4 + round`, más **50** por cada disco no usado. Animación de **1500 ms** (los cubos parpadean entre inicio y objetivo cada 150 ms; teclas ignoradas, enemigos eliminados). Luego `round + 1` → `onStat("round", n)`; si pasa de 4: `round = 1`, `level + 1` → `onLevel(level)` y **+1 vida** (tope **5**) → `onLives(lives)`. Q\*bert empieza cada ronda quieto en `(0,0)` (ese cubo no cambia hasta que aterrice en él).
- **Discos:** 2 por ronda, uno a cada lado. Disco izquierdo de la fila `k` en la posición `(k, −1)` (se alcanza saltando arriba-izquierda desde `(k + 1, 0)`); derecho en `(k, k + 1)` (se alcanza saltando arriba-derecha desde `(k + 1, k + 1)`). Filas `discRows(round)` (izquierda/derecha): R1 3/3, R2 1/4, R3 4/2, R4 2/2. Se dibujan como elipses de 36×12 px que giran de color. Al subir a uno, Q\*bert es invulnerable, viaja en **1500 ms** en línea recta hasta `(300, 60)` y cae sobre `(0,0)` (aterrizaje normal). El disco desaparece.
- **Caída:** saltar a una posición fuera de la pirámide sin disco → animación de caída de **700 ms** (sigue la parábola y cae fuera del canvas) → pierde 1 vida → tras **500 ms** reaparece quieto en `(0,0)`; todos los enemigos eliminados y `spawnTimer` reiniciado.
- **Enemigos** (`ri` = índice de ronda global; intervalos entre saltos):
  - **Bola roja:** cae desde `y = 0` sobre `(1, 0)` o `(1, 1)` al azar en **400 ms** (inofensiva mientras cae); luego salta abajo-izquierda o abajo-derecha al azar cada `ballMs(ri) = max(450, 800 − 30 × (ri − 1))` ms (salto de 250 ms). Al saltar desde la fila 6 cae fuera y desaparece. Tocarla mata.
  - **Bola morada:** igual que la roja; al llegar a la fila 6 se queda **500 ms** (eclosión) y se convierte en **Coily** en ese cubo. Tocarla mata.
  - **Coily:** salta cada `coilyMs(level) = max(400, 700 − 50 × (level − 1))` ms hacia el cubo válido (de los 4 diagonales) cuyo centro esté más cerca del destino de Q\*bert (si salta, su celda destino); empate → orden arriba-derecha, abajo-derecha, abajo-izquierda, arriba-izquierda. Si `lureCell` está activo, persigue `lureCell`; al llegar a él salta en `lureCell.dir`, cae y muere: **+500**. Tocarlo mata. Máximo 1 bola morada/Coily a la vez.
  - **Bola verde** (desde `ri ≥ 2`, máx. 1): se mueve como la roja. Tocarla: **+100** y congela a los demás enemigos **3000 ms** (no se mueven, no matan y `spawnTimer` no avanza). Desaparece al tocarla.
  - **Sam** (desde nivel 2, máx. 1): se mueve como la roja (verde `#39ff14`, figura distinta). Cada cubo en que aterriza retrocede un estado (2→1→0 en `dos`/`dos-alterna`; 2→0 en `uno`/`alterna`). Tocarlo: **+300** y desaparece. No mata.
  - `lureCell = { r: k + 1, c, dir }` se fija al subir Q\*bert a un disco (celda desde la que saltó y su dirección) y se limpia al usarlo Coily, al morir Q\*bert o al acabar la ronda.
- **Aparición:** primer enemigo **1500 ms** tras empezar la ronda o reaparecer; luego cada `spawnMs(ri) = max(1300, 3000 − 150 × (ri − 1))` ms. En cada aparición, en este orden: si `spawnCount ≥ 1` y no hay bola morada ni Coily → bola morada; si no, si `ri ≥ 2`, no hay verde y `rand < 0.12` → verde; si no, si `level ≥ 2`, no hay Sam y `rand < 0.15` → Sam; si no, si las rojas vivas son menos que `maxReds(level) = min(2 + floor((level − 1) / 2), 4)` → roja; si no, nada. `spawnCount` se reinicia a 0 al empezar la ronda y al reaparecer tras perder una vida, así que la primera aparición tras ello es siempre una roja.
- **Colisión:** cada frame, distancia entre los "pies" (centro de la cara superior desplazado por el arco) de Q\*bert y de cada enemigo **< 22 px**, con ambos fuera de `drop`/`fall`, Q\*bert fuera de `disc`/`fall` y sin congelación. Con bola roja, morada o Coily: Q\*bert queda en su cubo, se dibuja el bocadillo `@!#?@!` durante **1200 ms** (juego detenido), pierde 1 vida, se eliminan todos los enemigos y `spawnTimer` se reinicia.
- **Vidas y game over:** al perder una vida `onLives(lives)`; si llega a 0 → `onLives(0)` y `onGameOver(score)` en ese momento (sin esperar la animación).
- **Indicador de objetivo:** cubo de 32×16 px en `(48, 40)` con la cara superior del color objetivo de la ronda (en reglas `dos`/`dos-alterna` se dibuja además, a la derecha, un cubo con el intermedio y una flecha).
- **Dibujo:** fondo `#05050f`. Q\*bert: cuerpo `#ff8a00` (círculo de radio 12), hocico tubular, ojos blancos con pupila negra, orientado según la última dirección. Bolas: círculos de radio 9 (`#ff3355` roja, `#b84cff` morada, `#39ff14` verde) con brillo blanco. Coily: muelle morado `#b84cff` de 3 segmentos con cabeza y ojos amarillos. Sam: figura verde con gafas oscuras. Discos: arcoíris giratorio. Bocadillo: rectángulo redondeado blanco con texto `@!#?@!` negro 14 px monoespaciado.

---

## Implementation plan

1. Leer `node_modules/next/dist/docs/01-app/` según `AGENTS.md` y `lib/games/snake/engine.ts` (patrón vigente). Crear `.cover-qbert` en `app/globals.css`. Aplicar migración `add_game_qbert` con `published = false` (`mcp__supabase__apply_migration`) y anotarla en `references/production/prod-setup.md`. Verificar: `execute_sql` `select * from games where id = 'qbert'` muestra la fila; `npm run build`.
2. Crear `lib/games/qbert/pyramid.ts`. Verificar: `npm run lint`; `cubeCenter(6,0) = (108,408)`, `onPyramid(3,4) = false`, `step(2,1,"downRight") = (3,2)`, `applyLanding(2,"dos-alterna") = 1`, `applyLanding(0,"uno") = 2`.
3. Crear `lib/games/qbert/balance.ts`. Verificar: `npm run lint`; `roundIndex(2,3) = 7`, `spawnMs(1) = 3000`, `spawnMs(20) = 1300`, `ballMs(1) = 800`, `ballMs(20) = 450`, `coilyMs(7) = 400`, `maxReds(1) = 2`, `maxReds(9) = 4`, `roundBonus(1) = 1000`, `roundBonus(30) = 5000`.
4. Crear `lib/games/qbert/draw.ts`. Verificar: `npm run lint`.
5. Crear `lib/games/qbert/engine.ts` y exportar `qbertDef`. Verificar: `npm run lint` y `npm run build`.
6. Registrar `qbert` en `lib/games/registry.ts`. Verificar: `/games/qbert/jugar` carga el canvas (con `published = false` la ficha da 404; probar `/jugar`).
7. Verificación en navegador (Playwright o manual): los 4 saltos con flechas, WASD y QEZC; buffer y mantenido; caer por el borde; completar ronda 1 (bonus + 2 discos sin usar); usar un disco con Coily cerca y verlo caer (+500); bola verde (congela 3 s); llegar al nivel 2 (regla `dos`, aparece Sam, +1 vida); colisión con bocadillo; perder las vidas; pausa (botón y `P`), FIN, guardar puntaje, "JUGAR DE NUEVO", consola limpia.
8. `update games set published = true where id = 'qbert'` (anotarla también en `prod-setup.md`). Verificar: tarjeta en `/games` y home, ficha, puntaje en top 10 y pestaña en `/salon`. Borrar filas de prueba de `scores`; `get_advisors` sin advertencias nuevas.
9. Actualizar `CLAUDE.md` y `references/implemented-games.md`; `npm run lint` y `npm run build`.

---

## Acceptance criteria

- [ ] `npm run lint` y `npm run build` terminan sin errores.
- [ ] `games` contiene `qbert` con `published = true` y los metadatos del spec (`sort_order` 7); `get_advisors` sin nuevas advertencias.
- [ ] La tarjeta (con `.cover-qbert`), la ficha `/games/qbert` y el home muestran el juego desde la BD (1 jugador, teclado, tags `CLÁSICO`/`ISOMÉTRICO`, dificultad 4, color amarillo, categoría ARCADE).
- [ ] `/games/qbert/jugar` muestra el canvas 600×540 sin desborde a 375 px y 1280 px.
- [ ] `↑/W/E` salta arriba-derecha, `→/D/C` abajo-derecha, `↓/S/Z` abajo-izquierda y `←/A/Q` arriba-izquierda; las flechas no hacen scroll.
- [ ] Cada salto dura 300 ms; una pulsación durante el salto se ejecuta al aterrizar; mantener una tecla encadena saltos.
- [ ] Nivel 1: un aterrizaje pone el cubo en objetivo y suma 25; volver a pisarlo no suma ni lo cambia.
- [ ] Nivel 2 requiere dos aterrizajes (25 + 25); nivel 3 alterna (pisar un cubo en objetivo lo devuelve al inicio sin puntos); nivel 4 devuelve el objetivo a intermedio.
- [ ] Completar los 28 cubos suma `min(1000 + 250 × (ri − 1), 5000)` + 50 por disco sin usar, parpadea 1500 ms y avanza la RONDA en el HUD; tras la ronda 4 sube el nivel y se gana 1 vida (máx. 5).
- [ ] Hay 2 discos por ronda en las filas fijadas; subir a uno lleva a Q\*bert a `(0,0)` en 1500 ms sin que nada lo mate, y el disco desaparece.
- [ ] Con un disco usado, Coily va a la celda de salto, se lanza al vacío y suma 500.
- [ ] Saltar fuera de la pirámide sin disco hace caer a Q\*bert, resta 1 vida y lo devuelve a `(0,0)` sin enemigos.
- [ ] La primera aparición de cada ronda (y tras perder una vida) es una bola roja a los 1500 ms; luego aparecen la bola morada (máx. 1), que eclosiona en Coily en la fila 6, y rojas hasta `maxReds`.
- [ ] Coily persigue saltando cada `max(400, 700 − 50 × (level − 1))` ms hacia la celda de Q\*bert.
- [ ] La bola verde (desde la ronda 2) suma 100 y congela a los enemigos 3 s (no se mueven ni matan).
- [ ] Sam (desde el nivel 2) retrocede los cubos que pisa y atraparlo suma 300 sin matar.
- [ ] Tocar bola roja, morada o Coily muestra `@!#?@!` 1200 ms, resta 1 vida y limpia los enemigos; Q\*bert sigue en su cubo.
- [ ] Perder la última vida emite `onLives(0)` y luego `onGameOver` y abre el modal con el puntaje correcto.
- [ ] El HUD de React refleja puntaje, vidas, nivel y RONDA; sin eventos por frame.
- [ ] Pausa (botón y `P`) congela saltos, enemigos, temporizadores y animaciones; reanudar sin salto de tiempo ni tecla pegada.
- [ ] FIN y game over natural abren el modal con el puntaje correcto; teclear en el input (flechas, WASD, QEZC) no mueve a Q\*bert.
- [ ] Guardar inserta en `scores` con `game_id = 'qbert'`, nombre y puntaje; sin doble guardado.
- [ ] El puntaje aparece en `/games/qbert` (top 10) y en una pestaña de `/salon`, sin reiniciar el servidor.
- [ ] "JUGAR DE NUEVO" empieza limpio (puntaje 0, 3 vidas, nivel 1, RONDA 1, cubos en inicio, sin enemigos, Q\*bert en `(0,0)`).
- [ ] Desmontar en juego cancela rAF y listeners; sin dos loops en StrictMode.
- [ ] Asteroids, Tetris, Arkanoid, Snake y Frogger sin regresión.
- [ ] Sin errores ni warnings de hydration en `/games/qbert/jugar`.
- [ ] `CLAUDE.md`, `references/implemented-games.md` y `references/production/prod-setup.md` actualizados.

---

## Decisions

- **Sí:** motor nuevo desde cero con reglas clásicas fijadas aquí; **No:** portar código externo (no existe en `references/`).
- **Sí:** todo con primitivas Canvas 2D; **No:** sprites ni imágenes (sin carga asíncrona; el loop arranca en `create`).
- **Sí:** flechas rotadas 45° (como el joystick girado del arcade) más `Q/E/Z/C` literales; cubre a quien prefiere diagonales explícitas y encaja con el dpad táctil futuro sin cambiar el motor.
- **Sí:** 3 vidas, +1 por nivel completado (tope 5); **No:** vidas por puntaje (el bonus de ronda ya escala).
- **Sí:** 4 reglas de color por nivel; es la progresión que da identidad a la variante. **Sí:** puntos solo por avance (no por retroceso) para evitar granjear puntos en `alterna`.
- **Sí:** Coily, discos y señuelo (+500); **Sí:** bola verde y Sam como auxiliares. **No:** Slick, Ugg ni Wrongway (alcance de un motor).
- **Sí:** colisión por distancia de 22 px entre pies; más simple y justa que por celda lógica durante el salto.
- **Sí:** stat `RONDA` porque el nivel solo cambia cada 4 rondas. **No:** HUD de texto en el canvas; el indicador de objetivo es un cubo sin texto.
- **Sí:** valores de balance fijados en este spec, ajustables solo editándolo.
- **Sí:** color `yellow` y `.cover-qbert` nueva.
- **No:** sonido, táctil, mouse, HiDPI, skins (specs/subagentes aparte).
- **Sí:** publicar al final (`published = false` hasta verificar).
- **Sí:** leaderboard reutiliza `scores`/`submitScore`; **No:** tablas o columnas nuevas.
- **No:** tests automatizados; verificación manual/Playwright.

---

## Risks

| Risk                                                                                   | Mitigation                                                                                                               |
| -------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| Flechas rotadas confunden al jugador nuevo.                                            | `Q/E/Z/C` literales y descripción en `long`; el indicador de orientación de Q\*bert muestra la última dirección.         |
| Orden de dibujo isométrico incorrecto (enemigos tapados por cubos de delante).         | Dibujar cubos fila a fila y las entidades después, ordenadas por `y` de los pies; las que caen fuera, al final.          |
| Coily injusto en niveles altos (400 ms vs salto de 300 ms).                            | Discos como escape y tope de 400 ms; verificar nivel 4+ en el paso 7 y ajustar solo editando el spec.                    |
| Colisión durante el arco mata "a través" de un salto que esquiva.                      | Distancia entre pies con el arco aplicado y umbral 22 px (< 64 px entre cubos).                                          |
| Señuelo de Coily que nunca se resuelve (Q\*bert ya en la cima).                        | `lureCell` se limpia al usarlo, al morir o al acabar la ronda; Coily solo lo persigue mientras exista.                   |
| `dt` grande tras pausar o cambiar de pestaña completa saltos o apariciones de golpe.    | `lastTime` se reinicia al reanudar y tras blur; `dt` capado a 50 ms.                                                     |
| Teclas WASD/QEZC interfieren con el input del modal.                                   | Ignorar `input/textarea/select`; `preventDefault` solo con juego activo y sin pausa.                                     |
| Tecla mantenida "pegada" tras perder foco.                                             | `blur` y `pause` vacían `held` y `buffered`.                                                                             |
| Doble loop / listeners por StrictMode.                                                 | `destroy` idempotente con bandera `destroyed`; criterio de aceptación.                                                   |
| El título con `*` rompe algún estilo o URL.                                            | El `id` es `qbert` (sin símbolos); el `*` solo aparece en `title` como texto.                                            |
| Next 16 difiere del conocimiento previo.                                               | Paso 1 consulta `node_modules/next/dist/docs/`.                                                                          |

---

## What is **not** in this spec

- Controles táctiles, gamepad virtual, mouse y móvil; HiDPI.
- Skins (classic/neon/retro).
- Sonido, música y voz.
- Slick, Ugg, Wrongway y otras criaturas; modo demo e intros.
- HUD nativo de texto dentro del canvas y overlays de pausa/game over.
- Selector de dificultad o modos alternativos.
- Cambios de esquema Supabase o del contrato de motores.
- Tests automatizados.

Cada uno, si llega, va en su propio spec.

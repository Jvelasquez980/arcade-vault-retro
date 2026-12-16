# SPEC GJ-helicopter-02 — Juego real: HELICOPTER (variante: sectores con combustible) (motor TS nuevo + canvas en React)

> **Status:** Propuesto
> **Depends on:** SPEC 05, SPEC 06, SPEC 07
> **Date:** 2026-12-16
> **Variant:** 02 de 2 — Moderno por sectores: 3 vidas con reaparición invulnerable, combustible que se gasta al subir, latas y cristales recogibles, minas oscilantes y niveles por sector con bonus.
> **Objective:** Crear un motor TypeScript de Helicopter (variante sectores con combustible) dibujado con primitivas, registrado en `ENGINES`, publicado en el catálogo y con leaderboard en `/games/helicopter` y `/salon`.

---

## Por qué existe este spec

Variante 02 de 2 de la game jam de Helicopter. Mantiene el control de un botón (mantener = sube) pero añade **gestión de recursos y riesgo/recompensa**: subir gasta **combustible** (sin combustible el rotor no empuja y el helicóptero cae), hay que desviarse para recoger **latas** de combustible y **cristales** de puntos, y la cueva se divide en **sectores** de 4000 px: cada sector sube el nivel, la velocidad y el estrechamiento, y paga un bonus. Hay **3 vidas** con reaparición invulnerable y, desde el nivel 3, **minas** que oscilan en vertical. Se distingue de la variante 01 (clásico puro: 1 vida, sin recursos ni recogibles, dificultad continua por distancia y puntaje solo por distancia).

**No hay código original que portar** ni assets: `references/started-games/` solo trae Asteroids, Tetris y Arkanoid, y `references/snake-assets/` es de Snake. El motor se escribe desde cero con el patrón `createX(canvas, events) → GameController` de SPEC 05/07 (referencia vigente: `lib/games/snake/engine.ts`) y se dibuja todo con formas y gradientes. No existe clase cover para este juego en `app/globals.css`; se crea `.cover-helicopter`.

Decisiones fijadas por el agente (no se reabren): `id` `helicopter`, título `HELICOPTER`, `cat` `ARCADE`, color `cyan`, `sort_order` **7** (siguiente libre: frogger = 5 implementado y `missile-command` = 6 reservado por sus specs de game jam), dificultad 3, tags `COMBUSTIBLE` y `SECTORES`, 1 jugador, teclado. Canvas **720×480** (3:2). **3 vidas** (`initialLives: 3`), **nivel = sector** (`showLevel: true`), stats extra `COMBUSTIBLE` y `CRISTALES`. La partida empieza en estado **listo** hasta la primera pulsación de subir. Sin sonido, sin imágenes.

Reglas definidas por este spec: ver "Reglas del juego" en Data model. No se inventan reglas en implementación.

---

## Scope

**In:**

- Motor `lib/games/helicopter/engine.ts`: sin globals de módulo; exporta `helicopterDef: GameEngineDef` con `createHelicopter(canvas, events) → GameController`.
- Módulo `lib/games/helicopter/balance.ts`: funciones puras y constantes (`levelAt(d)`, `speedFor(level)`, `gapFor(level)`, `maxStepFor(level)`, `obstacleGapFor(level)`, `nextColumn(prev, level, rand)`, `FUEL`, `SECTOR_PX`, `COL_W`, `HELI`).
- Módulo `lib/games/helicopter/draw.ts`: `drawBackground`, `drawCave`, `drawSectorGate`, `drawBlock`, `drawMine`, `drawFuelCan`, `drawCrystal`, `drawHeli` (rotor animado, parpadeo de invulnerabilidad, aviso de combustible bajo), `drawSmoke`, `drawCrash` con primitivas Canvas 2D. Todos los colores salen de una constante `PALETTE` del motor (facilita el spec de skins posterior).
- Entrada `helicopter` en `lib/games/registry.ts`.
- Clase `.cover-helicopter` en `app/globals.css`: fondo `linear-gradient(180deg,#001a24,#0a0a18)` con `::after` que dibuja techo y suelo cian (`var(--cyan)`), un helicóptero amarillo (`var(--yellow)`) y dos rombos magenta (`var(--magenta)`) de cristal, con `drop-shadow` cian.
- Migración `add_game_helicopter`: `insert` en `games` (`published = false`), luego `update` a `true` al verificar.
- Canvas lógico **720×480**.
- HUD de React: puntaje, **3 vidas**, **nivel** (sector), stats extra `fuel` ("COMBUSTIBLE", `int`) y `gems` ("CRISTALES", `int`).
- Sin HUD nativo de texto en el canvas (la puerta de sector es una línea, no texto).
- Controles: mantener `Espacio`, `↑` o `W` para subir; soltar para caer. `P` (pausa) la maneja React.
- Leaderboard: sin cambios de código; usa `submitScore` y `scores.game_id = 'helicopter'`.
- Actualizar `CLAUDE.md` (lista de motores y specs) y `references/implemented-games.md` (fila `helicopter`).

**Out of scope (para specs futuras):**

- Controles táctiles / gamepad virtual (`touch` en el def; lo añade `mobile-porter`), mouse, HiDPI.
- Skins (`skins.ts`; lo añade `skin-designer`).
- Sonido y música.
- Disparo, escudos u otros power-ups distintos de latas y cristales; jefes.
- Selector de dificultad, sector inicial o modos.
- Cambios de esquema Supabase y del contrato `GameEvents`.
- Tests automatizados (no hay runner).

---

## Data model

Fila de catálogo:

    insert into public.games
      (id, title, short, long, cat, color, cover, players_min, players_max, controls, tags, difficulty, sort_order, published)
    values
      ('helicopter', 'HELICOPTER', 'Vuela la cueva sin quedarte sin combustible.',
       'Mantén pulsado Espacio, la flecha arriba o W para subir y suelta para caer, pero cada impulso gasta combustible: recoge latas para repostar y cristales para sumar puntos. Cada sector de la cueva es más rápido y estrecho, y desde el tercero aparecen minas que suben y bajan. Tienes tres vidas; cada metro recorrido suma un punto.',
       'ARCADE', 'cyan', 'cover-helicopter', 1, 1, '{keyboard}', '{COMBUSTIBLE,SECTORES}', 3, 7, false);

Definición del motor:

    export const helicopterDef: GameEngineDef = {
      width: 720, height: 480,
      initialLives: 3,
      showLevel: true,
      stats: [
        { key: "fuel", label: "COMBUSTIBLE", color: "yellow", format: "int" },
        { key: "gems", label: "CRISTALES", color: "cyan", format: "int" },
      ],
      create: createHelicopter,
    };

Estado interno (dentro de `createHelicopter`): `phase: "ready" | "playing" | "over"`, `heliY`, `vy`, `thrust` (tecla mantenida), `fuel`, `distance` (px), `level`, `columns: { top, bottom }[]`, `scrollOffset`, `currentGap`, `obstacles: { kind: "block" | "mine", x, y, h, baseY, phaseMs }[]`, `pickups: { kind: "fuel" | "gem", x, y }[]`, `nextObstacleIn`, `nextFuelIn`, `nextGemIn` (px), `gates: number[]` (x de puertas de sector visibles), `invulnMs`, `lives`, `gems`, `bonus`, `score`, `smoke: { x, y, age }[]`, `smokeTimer`, `rotorAngle`, `crash: { x, y, ms } | null`, `paused`, `lastTime`, `rafId`, `destroyed`.

Convenciones fijas (heredadas de SPEC 05):

- Eventos solo al cambiar el valor, nunca por frame: `onScore`, `onLives`, `onLevel`, `onStat("fuel", n)`, `onStat("gems", n)`. Al iniciar/reiniciar se emiten `onScore(0)`, `onLives(3)`, `onLevel(1)`, `onStat("fuel", 100)`, `onStat("gems", 0)`.
- `onStat("fuel", n)` se emite solo cuando cambia `Math.ceil(fuel)`; con combustible 0 el stat se oculta (contrato de `onStat`), lo que es la señal de "sin combustible". `CRISTALES` en 0 queda oculto al inicio (esperado).
- Game over: `onLives(0)` y luego `onGameOver(score)`; el motor deja de actualizar y de reaccionar a teclas. El último frame (con el choque dibujado) queda en el canvas.
- Se ignoran `keydown/keyup` con target `input/textarea/select`; `preventDefault` en `Espacio` y flechas solo con el juego activo y sin pausa. `keydown` con `e.repeat` no cambia nada.
- Pausa/blur/destroy ponen `thrust = false`; al reanudar se reinicia `lastTime`; `dt` capado a **50 ms**.
- `destroy()` idempotente y seguro en StrictMode; cancela rAF y listeners (`keydown`, `keyup`, `blur`). No hay recursos asíncronos: el loop arranca en `create`.
- Sin overlays de pausa, listo, sector ni game over dentro del canvas.

**Reglas del juego:**

- **Escenario:** canvas 720×480. Cueva de columnas de **`COL_W = 24` px** (30 visibles + 1 de margen), cada una con `top` y `bottom`.
- **Helicóptero:** `x` fijo en **150**. Caja de colisión **40×20 px**. Inicio y reinicio: `heliY = 230`, `vy = 0`, `fuel = 100`.
- **Estado listo:** al crear/reiniciar, `phase = "ready"`: todo quieto salvo el rotor, sin consumo. El primer `keydown` de subir pasa a `"playing"` con `thrust = true`.
- **Física (en `playing`):** gravedad `+1000 px/s²`; con tecla mantenida **y** `fuel > 0`, `−1400 px/s²`; `vy` limitado a `[−360, +400]` px/s.
- **Combustible:** máximo **100**. Consumo **3/s** siempre en `playing` y **+9/s** extra mientras se empuja (12/s total). Con `fuel = 0` la tecla no empuja (el helicóptero cae) y el cuerpo parpadea en rojo; con `fuel < 20` el cuerpo parpadea en naranja cada 250 ms.
- **Sectores / nivel:** `SECTOR_PX = 4000`; `level = 1 + Math.floor(distance / 4000)` (sin tope). Al subir: `onLevel(level)`, `bonus += 200 × level` y se dibuja una puerta (línea vertical discontinua cian de alto completo) que entra por la derecha y se desplaza con el scroll.
- **Velocidad:** `speedFor(level) = min(430, 220 + 30 × (level − 1))` px/s, constante dentro del sector.
- **Hueco:** objetivo `gapFor(level) = max(130, 320 − 20 × (level − 1))` px; `currentGap` se acerca al objetivo como máximo **2 px por columna**.
- **Generación de columnas:** las **30 primeras** columnas son rectas con centro 240 y hueco 320. Después, `center = prevCenter + δ`, `δ` uniforme en `[−s, +s]` con `s = maxStepFor(level) = min(14, 5 + level)` px; `center` acotado a `[currentGap/2 + 10, 480 − currentGap/2 − 10]`.
- **Obstáculos:** desde el nivel **2** (`distance ≥ 4000`). Separación `obstacleGapFor(level)` = uniforme en `[max(400, 760 − 60 × (level − 2)), max(560, 1000 − 60 × (level − 2))]` px. Nacen en `x = 720`.
  - `block` (bloque **24×60 px**): `y` superior uniforme en `[top + 40, bottom − 40 − 60]` (si el rango es negativo, `top + 40`).
  - `mine` (desde nivel **3**, probabilidad **0.4** de que el obstáculo sea mina): círculo de radio **12**, `baseY` = centro del hueco de su columna, oscila `y = baseY + 40 × sin(2π × phaseMs / 2000)` (amplitud 40 px, periodo 2000 ms; `phaseMs` solo avanza en `playing`).
- **Recogibles** (nacen en `x = 720`, `y` = centro del hueco ± uniforme hasta `currentGap/2 − 30`; si nacen solapando un obstáculo se desplazan +60 px en `x`; se descartan al salir por la izquierda):
  - **Lata** (rect **16×20**): separación uniforme en **[1200, 1800] px**. Al tocarla: `fuel = min(100, fuel + 35)` y `bonus += 20`.
  - **Cristal** (rombo **14×14**): separación uniforme en **[400, 700] px**. Al tocarlo: `gems += 1` y `bonus += 50`.
  - La recogida usa la caja del helicóptero contra el rectángulo del recogible y está activa también durante la invulnerabilidad.
- **Puntaje:** `score = Math.floor(distance / 25) + bonus` (1 punto por metro = 25 px; bonus de sector, latas y cristales). `onScore` solo cuando cambia.
- **Choque:** caja del helicóptero contra techo/suelo de las columnas que solapan `[150, 190]`, contra un bloque (AABB) o una mina (círculo vs caja). Si `invulnMs > 0` no hay choque: contra techo/suelo se recoloca `heliY` dentro del hueco y `vy = 0`; los obstáculos se atraviesan.
- **Perder vida:** `lives −= 1` → `onLives(lives)`; se dibuja el choque (círculos `#ffe600`/`#ff8a00`/`#ff3355`, 400 ms). Si `lives = 0`: `phase = "over"`, `onGameOver(score)` tras `onLives(0)` (sin esperar la animación; el último frame la muestra). Si quedan vidas: `heliY` = centro del hueco de su columna − 10, `vy = 0`, `fuel = max(fuel, 60)`, se eliminan los obstáculos con `x < 150 + 400`, `invulnMs = 2000` (el helicóptero parpadea cada 100 ms); el scroll no se detiene.
- **Humo:** cada **60 ms** en `playing` nace una partícula en la cola que vive **600 ms**; no nace con `fuel = 0`. Puramente visual.
- **Dibujo:** fondo `#02060f` con gradiente vertical a `#06142a`; roca `#0a2a3a` con borde `#00f5ff` de 2 px; bloques `#00f5ff` con borde `#bff9ff`; minas `#ff3355` con 6 púas y núcleo `#ffe600`; latas `#ffe600` con franja `#ff8a00`; cristales `#ff2bd6` con brillo blanco; helicóptero cuerpo `#ffe600`, cabina `#00f5ff`, rotor y cola `#ffffff`; puerta de sector `rgba(0,245,255,0.6)` discontinua 8/8.

---

## Implementation plan

1. Leer `node_modules/next/dist/docs/01-app/` según `AGENTS.md` y `lib/games/snake/engine.ts` (patrón vigente). Crear `.cover-helicopter` en `app/globals.css`. Aplicar migración `add_game_helicopter` con `published = false` (`mcp__supabase__apply_migration`). Verificar: `execute_sql` `select * from games where id = 'helicopter'` muestra la fila (`sort_order` 7); `npm run build`.
2. Crear `lib/games/helicopter/balance.ts`. Verificar: `npm run lint`; `levelAt(0) = 1`, `levelAt(4000) = 2`, `speedFor(1) = 220`, `speedFor(8) = 430`, `gapFor(1) = 320`, `gapFor(11) = 130`, `maxStepFor(1) = 6`, `maxStepFor(12) = 14`.
3. Crear `lib/games/helicopter/draw.ts`. Verificar: `npm run lint`.
4. Crear `lib/games/helicopter/engine.ts` y exportar `helicopterDef`. Verificar: `npm run lint` y `npm run build`.
5. Registrar `helicopter` en `lib/games/registry.ts`. Verificar: `/games/helicopter/jugar` carga el canvas (con `published = false` la ficha da 404; probar `/jugar`).
6. Verificación en navegador (Playwright o manual): estado listo, consumo de combustible (mantener ~8 s vacía el tanque), caída sin combustible, recoger lata y cristal, paso a sector 2 con bonus y bloques, minas en sector 3, perder una vida y reaparecer invulnerable, perder las 3, pausa (botón y `P`), FIN, guardar puntaje, "JUGAR DE NUEVO", consola limpia.
7. `update games set published = true where id = 'helicopter'`. Verificar: tarjeta en `/games` y home, ficha, puntaje en top 10 y pestaña en `/salon`. Borrar filas de prueba de `scores`; `get_advisors` sin advertencias nuevas.
8. Actualizar `CLAUDE.md`, `references/implemented-games.md` y la tabla de migraciones de `references/production/prod-setup.md`; `npm run lint` y `npm run build`.

---

## Acceptance criteria

- [ ] `npm run lint` y `npm run build` terminan sin errores.
- [ ] `games` contiene `helicopter` con `published = true` y los metadatos del spec (`sort_order` 7); `get_advisors` sin nuevas advertencias.
- [ ] La tarjeta (con `.cover-helicopter`), la ficha `/games/helicopter` y el home muestran el juego desde la BD (1 jugador, teclado, tags `COMBUSTIBLE`/`SECTORES`, dificultad 3, color cian, categoría ARCADE).
- [ ] `/games/helicopter/jugar` muestra el canvas 3:2 sin desborde a 375 px y 1280 px.
- [ ] Al cargar y tras "JUGAR DE NUEVO" todo está quieto (rotor girando) y el combustible no baja hasta pulsar `Espacio`, `↑` o `W`.
- [ ] Mantener `Espacio`/`↑`/`W` eleva el helicóptero (−1400 px/s²) y soltar lo deja caer (+1000 px/s²), `vy` entre −360 y +400 px/s; `Espacio` y flechas no hacen scroll.
- [ ] COMBUSTIBLE baja 3/s sin empujar y 12/s empujando; en 0 el stat se oculta, la tecla no empuja y el helicóptero cae.
- [ ] Una lata suma 35 de combustible (tope 100) y 20 puntos; un cristal suma 50 puntos y +1 a CRISTALES.
- [ ] Cada 4000 px sube el nivel en el HUD, se suma 200 × nivel, aparece la puerta de sector y la velocidad sube 30 px/s (220 → … → 430 máx.); el hueco se estrecha 20 px por nivel (320 → … → 130 mín.) de forma gradual (≤ 2 px por columna).
- [ ] No hay obstáculos en el sector 1; bloques de 24×60 desde el sector 2 y minas oscilantes (±40 px, 2 s) desde el sector 3.
- [ ] El puntaje es `floor(distancia / 25)` + bonus de sector, latas y cristales.
- [ ] Chocar resta una vida en el HUD; el helicóptero reaparece en el centro del hueco con al menos 60 de combustible, sin obstáculos en los 400 px siguientes, parpadeando e invulnerable 2 s (las paredes no matan, lo recolocan).
- [ ] Perder la 3.ª vida emite `onLives(0)` y luego `onGameOver` y abre el modal con el puntaje correcto.
- [ ] El HUD de React refleja puntaje, vidas (3 → 0), nivel, COMBUSTIBLE y CRISTALES; sin eventos por frame con el mismo valor.
- [ ] Pausa (botón y `P`) congela cueva, minas, combustible, invulnerabilidad y humo; reanudar sin salto y sin empuje residual.
- [ ] FIN y game over natural abren el modal con el puntaje correcto; teclear en el input (espacio, `W`, flechas) no mueve el helicóptero.
- [ ] Guardar inserta en `scores` con `game_id = 'helicopter'`, nombre y puntaje; sin doble guardado.
- [ ] El puntaje aparece en `/games/helicopter` (top 10) y en una pestaña de `/salon`, sin reiniciar el servidor.
- [ ] "JUGAR DE NUEVO" empieza limpio (puntaje 0, 3 vidas, nivel 1, COMBUSTIBLE 100, CRISTALES 0, cueva recta, sin obstáculos ni recogibles en pantalla).
- [ ] Desmontar en juego cancela rAF y listeners; sin dos loops en StrictMode.
- [ ] Asteroids, Tetris, Arkanoid, Snake y Frogger sin regresión.
- [ ] Sin errores ni warnings de hydration en `/games/helicopter/jugar`.
- [ ] `CLAUDE.md` y `references/implemented-games.md` listan el nuevo juego.

---

## Decisions

- **Sí:** motor nuevo desde cero con reglas propias de esta variante; **No:** portar código externo (no existe en `references/`).
- **Sí:** todo dibujado con primitivas Canvas 2D; **No:** sprites ni imágenes (sin carga asíncrona, el loop arranca en `create`).
- **Sí:** combustible ligado al empuje; convierte el "mantener pulsado" en una decisión y es la diferencia central con la variante 01.
- **Sí:** latas (+35, +20 pts) y cristales (+50 pts); desviarse a por ellos es el riesgo/recompensa que amplía el rango del leaderboard.
- **Sí:** 3 vidas con reaparición invulnerable de 2 s sin detener el scroll; **No:** reinicio de sector (haría la distancia no comparable).
- **Sí:** niveles por sector de 4000 px con velocidad/hueco constantes dentro del sector y bonus 200 × nivel; **No:** dificultad continua (eso es la variante 01).
- **Sí:** minas oscilantes desde el sector 3; **No:** disparo, escudos ni jefes.
- **Sí:** stats `COMBUSTIBLE` y `CRISTALES`; el combustible es imprescindible en el HUD porque no hay HUD nativo. `COMBUSTIBLE` oculto en 0 es aceptable (señal de vacío).
- **Sí:** valores de balance (gravedad, empuje, consumo, sectores, separaciones, puntos) fijados en este spec, ajustables solo editándolo.
- **Sí:** canvas 720×480 (3:2), algo más alto que la variante 01 para dejar sitio a minas y recogibles; **Sí:** `.cover-helicopter` nueva.
- **Sí:** `sort_order` 7 para no chocar con `missile-command` (6) aunque aún no esté implementado.
- **No:** sonido, táctil, mouse, HiDPI, skins (specs/subagentes aparte).
- **Sí:** publicar al final (`published = false` hasta verificar).
- **Sí:** leaderboard reutiliza `scores`/`submitScore`; **No:** tablas o columnas nuevas.
- **No:** tests automatizados; verificación manual/Playwright.

---

## Risks

| Risk                                                                                 | Mitigation                                                                                                                  |
| ------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------- |
| Combustible demasiado escaso o abundante rompe el balance.                           | Valores fijados (100, 3+9/s, lata +35 cada 1200–1800 px); verificar sectores 1–5 en el paso 6 y ajustar solo editando el spec. |
| Mina oscilante o bloque deja el hueco sin paso.                                       | Margen de 40 px en bloques; amplitud de mina 40 px alrededor del centro con hueco mínimo 130 px; separación mínima 400 px.     |
| Recolocar contra paredes durante la invulnerabilidad produce temblores.              | Recolocar `heliY` al borde interior del hueco y `vy = 0` en el mismo frame; parpadeo visual oculta el ajuste.                |
| `onScore` y `onStat("fuel")` cambian varias veces por segundo.                       | Emitir solo cuando cambia el entero (`floor`/`ceil`), nunca por frame sin cambio.                                           |
| `dt` grande tras pausar o cambiar de pestaña consume combustible o atraviesa paredes. | `lastTime` se reinicia al reanudar y tras blur; `dt` capado a 50 ms.                                                        |
| Tecla de subir "pegada" tras perder foco o pausar.                                   | `blur` y `pause` ponen `thrust = false`.                                                                                    |
| Espacio, `W` o flechas interfieren con el input del modal.                           | Ignorar `input/textarea/select`; `preventDefault` solo con juego activo y sin pausa.                                        |
| Doble loop / listeners por StrictMode.                                               | `destroy` idempotente con bandera `destroyed`; criterio de aceptación.                                                      |
| Crecimiento sin límite de `obstacles`/`pickups`/`smoke`/`gates`.                      | Descartar elementos que salen por la izquierda; `columns` mantiene solo 31 entradas.                                        |
| Next 16 difiere del conocimiento previo.                                             | Paso 1 consulta `node_modules/next/dist/docs/`.                                                                             |

---

## What is **not** in this spec

- Controles táctiles, gamepad virtual, mouse y móvil; HiDPI.
- Skins (classic/neon/retro).
- Sonido y música.
- Disparo, escudos, otros power-ups y jefes.
- HUD nativo de texto dentro del canvas y overlays de listo/pausa/sector/game over.
- Selector de dificultad, sector inicial o modos alternativos.
- Cambios de esquema Supabase o del contrato de motores.
- Tests automatizados.

Cada uno, si llega, va en su propio spec.

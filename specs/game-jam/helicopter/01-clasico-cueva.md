# SPEC GJ-helicopter-01 — Juego real: HELICOPTER (variante: clásico de cueva) (motor TS nuevo + canvas en React)

> **Status:** Propuesto
> **Depends on:** SPEC 05, SPEC 06, SPEC 07
> **Date:** 2026-12-16
> **Variant:** 01 de 2 — Clásico fiel: un botón (mantener para subir), 1 vida, cueva infinita que se estrecha y acelera con la distancia, bloques sueltos y puntaje solo por distancia.
> **Objective:** Crear un motor TypeScript de Helicopter (variante clásico de cueva) dibujado con primitivas, registrado en `ENGINES`, publicado en el catálogo y con leaderboard en `/games/helicopter` y `/salon`.

---

## Por qué existe este spec

Variante 01 de 2 de la game jam de Helicopter. Es el juego "Helicopter Game" clásico en su forma más pura: **una sola tecla** (mantener = sube, soltar = cae por gravedad), **una vida**, cueva de scroll horizontal infinita cuyo hueco **se estrecha** y cuya velocidad **aumenta** con la distancia, y **bloques** sueltos en mitad del túnel. El puntaje es **solo la distancia recorrida**: no hay recogibles, combustible, vidas extra ni sectores. Se distingue de la variante 02 (sectores con combustible: 3 vidas, combustible que se gasta al subir, recogibles, minas móviles y niveles por sector).

**No hay código original que portar** ni assets: `references/started-games/` solo trae Asteroids, Tetris y Arkanoid, y `references/snake-assets/` es de Snake. El motor se escribe desde cero con el patrón `createX(canvas, events) → GameController` de SPEC 05/07 (referencia vigente: `lib/games/snake/engine.ts`) y se dibuja todo con formas y gradientes. No existe clase cover para este juego en `app/globals.css`; se crea `.cover-helicopter`.

Decisiones fijadas por el agente (no se reabren): `id` `helicopter`, título `HELICOPTER`, `cat` `ARCADE`, color `green`, `sort_order` **7** (siguiente libre: frogger = 5 implementado y `missile-command` = 6 reservado por sus specs de game jam), dificultad 2, tags `CLÁSICO` y `CUEVA`, 1 jugador, teclado. Canvas **800×450** (16:9). **1 vida** (`initialLives: 1`), sin nivel, stat extra `TIEMPO`. La partida empieza en estado **listo** (todo quieto) hasta la primera pulsación de subir. Sin sonido, sin imágenes.

Reglas definidas por este spec: ver "Reglas del juego" en Data model. No se inventan reglas en implementación.

---

## Scope

**In:**

- Motor `lib/games/helicopter/engine.ts`: sin globals de módulo; exporta `helicopterDef: GameEngineDef` con `createHelicopter(canvas, events) → GameController`.
- Módulo `lib/games/helicopter/cave.ts`: funciones puras y constantes de balance (`gapAt(d)`, `speedAt(d)`, `maxStepAt(d)`, `nextColumn(prev, d, rand)`, `COL_W`, `HELI`) y generador de bloques (`nextBlockGap(rand)`).
- Módulo `lib/games/helicopter/draw.ts`: `drawBackground`, `drawCave`, `drawBlock`, `drawHeli` (con rotor animado), `drawSmoke`, `drawCrash` con primitivas Canvas 2D. Todos los colores salen de una constante `PALETTE` del motor (facilita el spec de skins posterior).
- Entrada `helicopter` en `lib/games/registry.ts`.
- Clase `.cover-helicopter` en `app/globals.css`: fondo `linear-gradient(180deg,#00140c,#0a0a18)` con `::after` que dibuja techo y suelo dentados verdes (`var(--green)`) y un helicóptero (rectángulo redondeado amarillo `var(--yellow)` + rotor) en el centro, con `drop-shadow` verde.
- Migración `add_game_helicopter`: `insert` en `games` (`published = false`), luego `update` a `true` al verificar.
- Canvas lógico **800×450**.
- HUD de React: puntaje (= distancia en metros), **1 vida** (baja a 0 al chocar) y stat extra `time` ("TIEMPO", `seconds`). Sin nivel.
- Sin HUD nativo de texto en el canvas.
- Controles: mantener `Espacio`, `↑` o `W` para subir; soltar para caer. `P` (pausa) la maneja React.
- Leaderboard: sin cambios de código; usa `submitScore` y `scores.game_id = 'helicopter'`.
- Actualizar `CLAUDE.md` (lista de motores y specs) y `references/implemented-games.md` (fila `helicopter`).

**Out of scope (para specs futuras):**

- Controles táctiles / gamepad virtual (`touch` en el def; lo añade `mobile-porter`), mouse, HiDPI.
- Skins (`skins.ts`; lo añade `skin-designer`).
- Sonido y música.
- Combustible, recogibles, vidas extra, niveles/sectores, obstáculos móviles.
- Selector de dificultad o modos.
- Cambios de esquema Supabase y del contrato `GameEvents`.
- Tests automatizados (no hay runner).

---

## Data model

Fila de catálogo:

    insert into public.games
      (id, title, short, long, cat, color, cover, players_min, players_max, controls, tags, difficulty, sort_order, published)
    values
      ('helicopter', 'HELICOPTER', 'Mantén para subir y no toques la cueva.',
       'Mantén pulsado Espacio, la flecha arriba o W para elevar el helicóptero y suelta para dejarlo caer. La cueva avanza cada vez más rápido y se estrecha, con bloques en mitad del túnel. Un solo roce termina la partida: cada metro recorrido es un punto.',
       'ARCADE', 'green', 'cover-helicopter', 1, 1, '{keyboard}', '{CLÁSICO,CUEVA}', 2, 7, false);

Definición del motor:

    export const helicopterDef: GameEngineDef = {
      width: 800, height: 450,
      initialLives: 1,
      stats: [{ key: "time", label: "TIEMPO", color: "cyan", format: "seconds" }],
      create: createHelicopter,
    };

Estado interno (dentro de `createHelicopter`): `phase: "ready" | "playing" | "over"`, `heliY`, `vy`, `thrust` (tecla mantenida), `distance` (px recorridos), `columns: { top, bottom }[]` (cola de columnas visibles + 1 de margen), `scrollOffset` (px dentro de la columna actual), `blocks: { x, y, h }[]`, `nextBlockIn` (px), `smoke: { x, y, age }[]`, `smokeTimer`, `rotorAngle`, `elapsedMs`, `score`, `lastSecondEmitted`, `paused`, `lastTime`, `rafId`, `destroyed`.

Convenciones fijas (heredadas de SPEC 05):

- Eventos solo al cambiar el valor, nunca por frame: `onScore`, `onLives`, `onStat("time", s)`. Al iniciar/reiniciar se emiten `onScore(0)`, `onLives(1)`, `onStat("time", 0)`.
- `onScore` se emite solo cuando cambia `Math.floor(distance / 25)`; `onStat("time", s)` solo cuando cambia `Math.floor(elapsedMs / 1000)`. Valor 0 oculta el stat (contrato de `onStat`); esperado al inicio.
- Game over: `onLives(0)` y luego `onGameOver(score)`; el motor deja de actualizar y de reaccionar a teclas. El último frame (con el choque dibujado) queda en el canvas.
- Se ignoran `keydown/keyup` con target `input/textarea/select`; `preventDefault` en `Espacio` y flechas solo con el juego activo y sin pausa. `keydown` con `e.repeat` no cambia nada (el estado `thrust` ya es `true`).
- Pausa/blur/destroy ponen `thrust = false`; al reanudar se reinicia `lastTime`; `dt` capado a **50 ms**.
- `destroy()` idempotente y seguro en StrictMode; cancela rAF y listeners (`keydown`, `keyup`, `blur`). No hay recursos asíncronos: el loop arranca en `create`.
- Sin overlays de pausa, listo ni game over dentro del canvas.

**Reglas del juego:**

- **Escenario:** canvas 800×450. La cueva se compone de columnas de **`COL_W = 20` px** (41 columnas visibles). Cada columna tiene `top` (alto del techo desde `y = 0`) y `bottom` (`y` donde empieza el suelo).
- **Helicóptero:** `x` fijo en **160** (borde izquierdo de la caja). Caja de colisión **40×20 px**; dibujo: cuerpo elipse 40×20, cola 18 px, rotor de 34 px que oscila. Inicio: `heliY = 215` (caja de 215 a 235), `vy = 0`.
- **Estado listo:** al crear/reiniciar, `phase = "ready"`: cueva y helicóptero quietos, el rotor gira, no corre `elapsedMs`. El primer `keydown` de subir pasa a `"playing"` con `thrust = true`.
- **Física (en `playing`):** aceleración vertical `+1100 px/s²` (gravedad) sin tecla y `−1300 px/s²` con tecla mantenida; `vy` limitado a `[−380, +420]` px/s; `heliY += vy × dt`.
- **Velocidad de scroll:** `speedAt(d) = min(420, 240 + d / 100)` px/s, con `d = distance` en px. Llega al tope a los 18 000 px.
- **Hueco de la cueva:** `gapAt(d) = max(150, 340 − 10 × Math.floor(d / 500))` px (de 340 baja 10 cada 500 px hasta 150 a los 9 500 px).
- **Generación de columnas:** las **40 primeras** columnas son rectas con centro 225 y hueco 340. Después, cada columna nueva toma `center = prevCenter + δ`, `δ` uniforme en `[−s, +s]` con `s = maxStepAt(d) = 6 + min(10, d / 2000)` px; se limita `center` a `[gap/2 + 10, 450 − gap/2 − 10]`; `top = center − gap/2`, `bottom = center + gap/2`.
- **Bloques:** desde `d ≥ 1600` px. Distancia entre bloques uniforme en **[560, 900] px**. Cada bloque mide **24×70 px**, entra por el borde derecho (`x = 800`) y su `y` superior se sortea uniforme en `[top + 40, bottom − 40 − 70]` de la columna donde nace (si el rango es negativo, se usa `top + 40`). Se mueve con el scroll y se descarta al salir por la izquierda.
- **Puntaje:** `score = Math.floor(distance / 25)` (1 punto = 1 metro = 25 px). Sin bonus.
- **Choque (muerte):** la caja del helicóptero toca el techo o el suelo de cualquier columna que solape su rango `x` (`[160, 200]`), toca un bloque, o sale por `y < 0` / `y + 20 > 450`. Al chocar: `phase = "over"`, se dibuja una explosión (3 círculos concéntricos `#ffe600` / `#ff8a00` / `#ff3355` de radios 30/20/10 centrados en la caja), `onLives(0)` y `onGameOver(score)`.
- **Humo:** en `playing`, cada **60 ms** nace una partícula en la cola (`x = 156`, centro vertical de la caja) que se desplaza con el scroll y vive **600 ms** (radio 4 → 10, alfa 0.5 → 0). Puramente visual.
- **Tiempo:** `elapsedMs` suma `dt` solo en `playing` (no en listo, pausa ni tras game over).
- **Dibujo:** fondo `#020a06`; techo y suelo relleno `#0b3d1f` con borde `#39ff14` de 2 px siguiendo el perfil de columnas; bloques `#39ff14` con borde `#a6ff8f`; helicóptero cuerpo `#ffe600`, cabina `#00f5ff`, rotor y cola `#ffffff`; humo `rgba(200,200,200,α)`.

---

## Implementation plan

1. Leer `node_modules/next/dist/docs/01-app/` según `AGENTS.md` y `lib/games/snake/engine.ts` (patrón vigente). Crear `.cover-helicopter` en `app/globals.css`. Aplicar migración `add_game_helicopter` con `published = false` (`mcp__supabase__apply_migration`). Verificar: `execute_sql` `select * from games where id = 'helicopter'` muestra la fila (`sort_order` 7); `npm run build`.
2. Crear `lib/games/helicopter/cave.ts`. Verificar: `npm run lint`; `gapAt(0) = 340`, `gapAt(9500) = 150`, `gapAt(20000) = 150`, `speedAt(0) = 240`, `speedAt(18000) = 420`, `maxStepAt(0) = 6`, `maxStepAt(40000) = 16`.
3. Crear `lib/games/helicopter/draw.ts`. Verificar: `npm run lint`.
4. Crear `lib/games/helicopter/engine.ts` y exportar `helicopterDef`. Verificar: `npm run lint` y `npm run build`.
5. Registrar `helicopter` en `lib/games/registry.ts`. Verificar: `/games/helicopter/jugar` carga el canvas (con `published = false` la ficha da 404; probar `/jugar`).
6. Verificación en navegador (Playwright o manual): estado listo hasta la primera pulsación, subir/caer, chocar con techo, suelo y bloque, estrechamiento y aceleración visibles tras ~30 s, pausa (botón y `P`), FIN, guardar puntaje, "JUGAR DE NUEVO", consola limpia.
7. `update games set published = true where id = 'helicopter'`. Verificar: tarjeta en `/games` y home, ficha, puntaje en top 10 y pestaña en `/salon`. Borrar filas de prueba de `scores`; `get_advisors` sin advertencias nuevas.
8. Actualizar `CLAUDE.md`, `references/implemented-games.md` y la tabla de migraciones de `references/production/prod-setup.md`; `npm run lint` y `npm run build`.

---

## Acceptance criteria

- [ ] `npm run lint` y `npm run build` terminan sin errores.
- [ ] `games` contiene `helicopter` con `published = true` y los metadatos del spec (`sort_order` 7); `get_advisors` sin nuevas advertencias.
- [ ] La tarjeta (con `.cover-helicopter`), la ficha `/games/helicopter` y el home muestran el juego desde la BD (1 jugador, teclado, tags `CLÁSICO`/`CUEVA`, dificultad 2, color verde, categoría ARCADE).
- [ ] `/games/helicopter/jugar` muestra el canvas 16:9 sin desborde a 375 px y 1280 px.
- [ ] Al cargar y tras "JUGAR DE NUEVO" la cueva y el helicóptero están quietos (rotor girando) y TIEMPO no corre hasta pulsar `Espacio`, `↑` o `W`.
- [ ] Mantener `Espacio`/`↑`/`W` eleva el helicóptero (−1300 px/s²) y soltar lo deja caer (+1100 px/s²), con `vy` entre −380 y +420 px/s; `Espacio` y flechas no hacen scroll.
- [ ] La cueva arranca recta con hueco 340 px y velocidad 240 px/s; el hueco baja 10 px cada 500 px hasta 150 y la velocidad sube hasta 420 px/s.
- [ ] No aparecen bloques antes de 1600 px; después aparecen cada 560–900 px, de 24×70 px, siempre dentro del hueco.
- [ ] El puntaje es `floor(distancia / 25)` y crece de forma continua; el HUD no recibe eventos repetidos con el mismo valor.
- [ ] Tocar techo, suelo, bloque o salir por arriba/abajo emite `onLives(0)` y luego `onGameOver`, dibuja la explosión y abre el modal con el puntaje correcto.
- [ ] El HUD de React refleja puntaje, vida (1 → 0) y TIEMPO (1 por segundo de juego).
- [ ] Pausa (botón y `P`) congela cueva, helicóptero, humo y TIEMPO; reanudar sin salto y sin subida residual aunque la tecla se soltara durante la pausa.
- [ ] FIN y game over natural abren el modal con el puntaje correcto; teclear en el input (espacio, `W`, flechas) no mueve el helicóptero.
- [ ] Guardar inserta en `scores` con `game_id = 'helicopter'`, nombre y puntaje; sin doble guardado.
- [ ] El puntaje aparece en `/games/helicopter` (top 10) y en una pestaña de `/salon`, sin reiniciar el servidor.
- [ ] "JUGAR DE NUEVO" empieza limpio (puntaje 0, vida 1, TIEMPO 0, `heliY` 215, cueva recta, sin bloques ni humo).
- [ ] Desmontar en juego cancela rAF y listeners; sin dos loops en StrictMode.
- [ ] Asteroids, Tetris, Arkanoid, Snake y Frogger sin regresión.
- [ ] Sin errores ni warnings de hydration en `/games/helicopter/jugar`.
- [ ] `CLAUDE.md` y `references/implemented-games.md` listan el nuevo juego.

---

## Decisions

- **Sí:** motor nuevo desde cero con reglas del clásico; **No:** portar código externo (no existe en `references/`).
- **Sí:** todo dibujado con primitivas Canvas 2D; **No:** sprites ni imágenes (sin carga asíncrona, el loop arranca en `create`).
- **Sí:** una sola acción (mantener para subir); **No:** disparo, combustible ni recogibles (eso es la variante 02).
- **Sí:** 1 vida (`initialLives: 1`) y puntaje solo por distancia; el leaderboard compara exactamente lo mismo para todos.
- **Sí:** estado listo hasta la primera pulsación; evita perder la partida mientras el jugador aún no tiene el foco en el juego.
- **Sí:** dificultad continua por distancia (hueco y velocidad); **No:** niveles ni `showLevel`.
- **Sí:** stat `TIEMPO`; **No:** stat de distancia (ya es el puntaje).
- **Sí:** columnas de 20 px con paseo aleatorio limitado; da el perfil dentado clásico y la colisión es trivial (rango de columnas).
- **Sí:** valores de balance (gravedad, empuje, velocidades, hueco, bloques) fijados en este spec, ajustables solo editándolo.
- **Sí:** canvas 800×450 (16:9), apaisado como el original; **Sí:** `.cover-helicopter` nueva.
- **Sí:** `sort_order` 7 para no chocar con `missile-command` (6) aunque aún no esté implementado.
- **No:** sonido, táctil, mouse, HiDPI, skins (specs/subagentes aparte).
- **Sí:** publicar al final (`published = false` hasta verificar).
- **Sí:** leaderboard reutiliza `scores`/`submitScore`; **No:** tablas o columnas nuevas.
- **No:** tests automatizados; verificación manual/Playwright.

---

## Risks

| Risk                                                                                   | Mitigation                                                                                                              |
| -------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| `onScore` cambia ~10–17 veces por segundo y puede saturar React.                       | Se emite solo cuando cambia `floor(distance / 25)` (nunca por frame sin cambio); verificar fluidez en el paso 6.        |
| El paseo aleatorio genera un tramo imposible (salto de centro mayor que lo alcanzable). | `maxStepAt` ≤ 16 px por columna de 20 px, `center` acotado y pasos aleatorios que se compensan; probar distancias > 20 000 px en el paso 6 y ajustar solo editando el spec.          |
| Un bloque nace donde el hueco no deja paso.                                            | Margen de 40 px arriba y abajo del bloque; con hueco mínimo 150 px queda paso ≥ 40 px (> 20 px del helicóptero).        |
| `dt` grande tras pausar o cambiar de pestaña hace atravesar paredes o morir de golpe.  | `lastTime` se reinicia al reanudar y tras blur; `dt` capado a 50 ms.                                                    |
| Tecla de subir "pegada" tras perder foco o pausar.                                     | `blur` y `pause` ponen `thrust = false`.                                                                                |
| Espacio, `W` o flechas interfieren con el input del modal.                             | Ignorar `input/textarea/select`; `preventDefault` solo con juego activo y sin pausa.                                    |
| Doble loop / listeners por StrictMode.                                                 | `destroy` idempotente con bandera `destroyed`; criterio de aceptación.                                                  |
| Crecimiento sin límite de `blocks`/`smoke`/`columns`.                                  | Descartar elementos que salen por la izquierda; `columns` mantiene solo 42 entradas.                                    |
| Next 16 difiere del conocimiento previo.                                               | Paso 1 consulta `node_modules/next/dist/docs/`.                                                                         |

---

## What is **not** in this spec

- Controles táctiles, gamepad virtual, mouse y móvil; HiDPI.
- Skins (classic/neon/retro).
- Sonido y música.
- Combustible, recogibles, vidas extra, sectores/niveles y obstáculos móviles.
- HUD nativo de texto dentro del canvas y overlays de listo/pausa/game over.
- Selector de dificultad o modos alternativos.
- Cambios de esquema Supabase o del contrato de motores.
- Tests automatizados.

Cada uno, si llega, va en su propio spec.

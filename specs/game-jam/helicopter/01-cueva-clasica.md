# SPEC GJ-helicopter-01 — Juego real: HELICOPTER (variante: cueva clásica de un botón) (motor TS nuevo + canvas en React)

> **Status:** Propuesto
> **Depends on:** SPEC 05, SPEC 06, SPEC 07
> **Date:** 2026-12-10
> **Variant:** 01 de 2 — Clásico fiel de un solo botón: mantener para subir, soltar para caer, cueva que se estrecha y acelera con la distancia, bloques fijos, 1 vida y puntaje = distancia.
> **Objective:** Crear un motor TypeScript de Helicopter (variante cueva clásica) dibujado con primitivas, registrado en `ENGINES`, publicado en el catálogo y con leaderboard en `/games/helicopter` y `/salon`.

---

## Por qué existe este spec

Variante 01 de 2 de la game jam de Helicopter. Reproduce el "Helicopter Game" clásico: **un solo botón** (mantener para subir, soltar para caer por gravedad), una cueva con techo y suelo que serpentean y se estrechan, y bloques fijos dentro del túnel. **Una vida**, sin disparos, sin power-ups: el puntaje es la **distancia recorrida en metros**. Se distingue de la variante 02 (artillero: disparo, drones, 3 vidas, niveles y puntos por bajas).

**No hay código original que portar** ni assets: `references/started-games/` solo trae Asteroids, Tetris y Arkanoid, y `references/snake-assets/` es de Snake. El motor se escribe desde cero con el patrón `createX(canvas, events) → GameController` de SPEC 05/07 (referencia vigente: `lib/games/snake/engine.ts` y `lib/games/frogger/engine.ts`), y todo se dibuja con rectángulos, trazos y gradientes. No existe clase cover para este juego en `app/globals.css`; se crea `.cover-helicopter`.

Decisiones fijadas por el agente (no se reabren): `id` `helicopter`, título `HELICOPTER`, `cat` `ARCADE`, color `yellow`, `sort_order` **7** (siguiente libre; frogger = 5 implementado y 6 queda reservado por las variantes propuestas de `missile-command`), dificultad 3, tags `CLÁSICO` y `UN BOTÓN`, 1 jugador, teclado. Canvas **800×450** (16:9). **1 vida** (`initialLives: 1`), **sin nivel** (la dificultad es continua e interna), stat extra `TIEMPO`. Sin sonido, sin imágenes.

Reglas definidas por este spec: ver "Reglas del juego" en Data model. No se inventan reglas en implementación.

---

## Scope

**In:**

- Motor `lib/games/helicopter/engine.ts`: sin globals de módulo; exporta `helicopterDef: GameEngineDef` con `createHelicopter(canvas, events) → GameController`.
- Módulo `lib/games/helicopter/cave.ts`: funciones puras y constantes de la cueva (`COL_W`, `gapFor(meters)`, `speedFor(meters)`, `blockIntervalFor(meters)`, `blockHeightFor(meters, gap)`, `nextColumn(prev, gap, rand)`), sin estado de módulo.
- Módulo `lib/games/helicopter/draw.ts`: `drawBackground`, `drawCave`, `drawBlock`, `drawHelicopter`, `drawSmoke`, `drawCrash` con primitivas Canvas 2D. Todos los colores salen de una constante `PALETTE` del motor (facilita el spec de skins posterior).
- Entrada `helicopter` en `lib/games/registry.ts`.
- Clase `.cover-helicopter` en `app/globals.css`: fondo `linear-gradient(180deg,#0a0a18,#05050c)`, `::before` con franjas verdes (`var(--green)`) dentadas arriba y abajo (cueva) y `::after` con el helicóptero amarillo (`var(--yellow)`) centrado a la izquierda y `drop-shadow` amarillo.
- Migración `add_game_helicopter`: `insert` en `games` (`published = false`), luego `update` a `true` al verificar.
- Canvas lógico **800×450**.
- HUD de React: puntaje (metros), **1 vida** (1 → 0 al chocar) y stat extra `time` ("TIEMPO", `seconds`). Sin nivel.
- Sin HUD nativo de texto en el canvas.
- Controles: mantener `Espacio`, `↑` o `W` hace subir; soltar deja caer. `P` (pausa) la maneja React.
- Leaderboard: sin cambios de código; usa `submitScore` y `scores.game_id = 'helicopter'`.
- Actualizar `CLAUDE.md` (lista de motores y specs) y `references/implemented-games.md` (fila `helicopter`).

**Out of scope (para specs futuras):**

- Controles táctiles / gamepad virtual (`touch` en el def; lo añade `mobile-porter`), mouse/clic, HiDPI.
- Skins (`skins.ts`; lo añade `skin-designer`).
- Sonido y música.
- Disparos, enemigos, power-ups, combustible, vidas extra o niveles visibles.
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
       'Mantén pulsado Espacio, la flecha arriba o W para que el helicóptero suba y suéltalo para caer. La cueva serpentea, se estrecha y se acelera a medida que avanzas, y aparecen bloques que debes esquivar. Un solo choque termina la partida: cada metro recorrido es un punto.',
       'ARCADE', 'yellow', 'cover-helicopter', 1, 1, '{keyboard}', '{CLÁSICO,UN BOTÓN}', 3, 7, false);

Definición del motor:

    export const helicopterDef: GameEngineDef = {
      width: 800, height: 450,
      initialLives: 1,
      stats: [{ key: "time", label: "TIEMPO", color: "yellow", format: "seconds" }],
      create: createHelicopter,
    };

Estado interno (dentro de `createHelicopter`): `phase: "ready" | "playing" | "over"`, `heliY`, `vy`, `holding` (tecla mantenida), `distPx`, `meters`, `columns: { x, top, bottom }[]` (alto de techo y de suelo por columna), `gapCenter`, `warmupCols`, `blocks: { x, y, w, h }[]`, `nextBlockAt` (en `distPx`), `smoke: { x, y, age }[]`, `smokeTimer`, `rotorTimer`, `rotorFrame`, `elapsedMs`, `lastSecondEmitted`, `score`, `paused`, `lastTime`, `rafId`, `destroyed`.

Convenciones fijas (heredadas de SPEC 05):

- Eventos solo al cambiar el valor, nunca por frame: `onScore`, `onLives`, `onStat("time", s)`. Al iniciar/reiniciar se emiten `onScore(0)`, `onLives(1)`, `onStat("time", 0)`.
- `onScore` solo cuando cambia `meters`; `onStat("time", s)` solo cuando cambia `Math.floor(elapsedMs / 1000)`. Valor 0 oculta el stat (contrato de `onStat`); esperado al inicio.
- Game over: `onLives(0)` y luego `onGameOver(score)`; el motor deja de actualizar y de reaccionar a teclas. Se dibuja una vez el frame de choque y queda en el canvas.
- Se ignoran `keydown/keyup` con target `input/textarea/select`; `preventDefault` en `Espacio` y flechas solo con el juego activo y sin pausa. `e.repeat` no cambia nada (`holding` es un booleano). No filtrar `e.isTrusted`.
- Pausa/blur/destroy ponen `holding = false`; al reanudar se reinicia `lastTime`; `dt` capado a **50 ms**.
- `destroy()` idempotente y seguro en StrictMode; cancela rAF y listeners (`keydown`, `keyup`, `blur`). No hay recursos asíncronos: el loop arranca en `create`.
- Sin overlays de pausa ni game over dentro del canvas.

**Reglas del juego:**

- **Unidades:** 1 metro = **20 px** de desplazamiento. `meters = Math.floor(distPx / 20)`. `score = meters`.
- **Helicóptero:** fijo en `x`; se dibuja de 44×20 px con su esquina izquierda en `x = 160`. Hitbox de **36×14 px** centrada en (182, `heliY`). `heliY` inicial **225**, `vy = 0`.
- **Estado `ready`:** al iniciar/reiniciar el helicóptero flota en `heliY = 225` (dibujado con oscilación de ±3 px, periodo 1000 ms, solo visual), la cueva no se mueve y `elapsedMs` no corre. La primera pulsación de `Espacio`/`↑`/`W` pasa a `playing` con `holding = true`.
- **Física (`playing`):** aceleración vertical `−1100 px/s²` mientras `holding`, `+900 px/s²` si no. `vy` limitada a `[−380, +420]` px/s. `heliY += vy · dt`.
- **Velocidad de avance:** `speedFor(m) = min(220 + 10 × floor(m / 100), 460)` px/s. `distPx += speed · dt`; la cueva y los bloques se desplazan a la izquierda esa misma cantidad.
- **Cueva:** columnas de **20 px** de ancho; siempre existen las necesarias para cubrir `x ∈ [0, 820]`; al salir una por la izquierda se añade otra a la derecha.
  - Hueco: `gapFor(m) = max(130, 280 − 5 × floor(m / 100))` px.
  - Calentamiento: las primeras **40** columnas generadas son planas con centro 225 y hueco 280.
  - Después, cada columna nueva mueve `gapCenter` un valor aleatorio uniforme en `[−14, +14]` px, limitado a `[gap/2 + 20, 450 − gap/2 − 20]`. `top = gapCenter − gap/2`, `bottom = 450 − (gapCenter + gap/2)` (alto de cada pared; ambos ≥ 20).
- **Bloques:** rectángulos de **26 px** de ancho.
  - El primero aparece cuando `distPx ≥ 900`; los siguientes cada `blockIntervalFor(m) = max(320, 560 − 20 × floor(m / 100))` px de avance.
  - Alto: `blockHeightFor(m, gap) = min(60 + 5 × floor(m / 100), 100, gap − 90)` px.
  - Nacen en `x = 820`, con `y` aleatoria tal que el bloque quede entero dentro del hueco de la columna donde nace. Se eliminan al salir por la izquierda.
- **Colisión (muerte):** la hitbox toca una pared de cualquier columna que la solape en `x` (`y < top` o `y > 450 − bottom`), toca un bloque, o sale por `y < 0` o `y > 450`.
- **Humo:** cada **80 ms** en `playing` nace una bocanada en la cola (156, `heliY`); se desplaza con la cueva, radio 3 → 8 px y opacidad 0.5 → 0 en 600 ms. Máximo 12 vivas. Solo visual.
- **Rotor:** alterna entre 2 frames (ancho 40 y 24 px) cada 60 ms, también en `ready`.
- **Tiempo:** `elapsedMs` suma `dt` solo en `playing` (no en `ready`, pausa ni tras game over).
- **Choque:** al morir se dibuja un estallido (8 rayos `#ff2bd6`/`#ffe600` de 18 px desde el centro de la hitbox) en el último frame.
- **Dibujo:** fondo `#04060a` con degradado a `#0a0a18` en el centro; paredes de la cueva rellenas de `#0d2a0d` con borde de 2 px `#39ff14` en el lado del hueco; bloques `#39ff14` con interior `#0d2a0d`. Helicóptero: cuerpo `#ffe600`, cabina `#00f5ff`, cola y patines `#ffe600`, rotor `#ffffff`. Humo `rgba(200,200,200,α)`.

---

## Implementation plan

1. Leer `node_modules/next/dist/docs/01-app/` según `AGENTS.md` y `lib/games/snake/engine.ts` / `lib/games/frogger/engine.ts` (patrón vigente). Crear `.cover-helicopter` en `app/globals.css`. Aplicar migración `add_game_helicopter` con `published = false` (`mcp__supabase__apply_migration`) y registrarla en `references/production/prod-setup.md`. Verificar: `execute_sql` `select * from games where id = 'helicopter'` muestra la fila; `npm run build`.
2. Crear `lib/games/helicopter/cave.ts`. Verificar: `npm run lint`; `gapFor(0) = 280`, `gapFor(3000) = 130`, `speedFor(0) = 220`, `speedFor(2500) = 460`, `blockIntervalFor(0) = 560`, `blockIntervalFor(1500) = 320`, `blockHeightFor(0, 280) = 60`, `blockHeightFor(900, 160) = 70`.
3. Crear `lib/games/helicopter/draw.ts`. Verificar: `npm run lint`.
4. Crear `lib/games/helicopter/engine.ts` y exportar `helicopterDef`. Verificar: `npm run lint` y `npm run build`.
5. Registrar `helicopter` en `lib/games/registry.ts`. Verificar: `/games/helicopter/jugar` carga el canvas (con `published = false` la ficha da 404; probar `/jugar`).
6. Verificación en navegador (Playwright o manual): estado `ready` sin avance, arrancar con `Espacio`, subir/caer, calentamiento plano, primer bloque a 900 px, morir contra techo, suelo y bloque, salir por arriba/abajo, TIEMPO por segundo, pausa (botón y `P`), FIN, guardar puntaje, "JUGAR DE NUEVO", consola limpia.
7. `update games set published = true where id = 'helicopter'`. Verificar: tarjeta en `/games` y home, ficha, puntaje en top 10 y pestaña en `/salon`. Borrar filas de prueba de `scores`; `get_advisors` sin advertencias nuevas.
8. Actualizar `CLAUDE.md` y `references/implemented-games.md`; `npm run lint` y `npm run build`.

---

## Acceptance criteria

- [ ] `npm run lint` y `npm run build` terminan sin errores.
- [ ] `games` contiene `helicopter` con `published = true` y los metadatos del spec (`sort_order` 7); `get_advisors` sin nuevas advertencias.
- [ ] La tarjeta (con `.cover-helicopter`), la ficha `/games/helicopter` y el home muestran el juego desde la BD (1 jugador, teclado, tags `CLÁSICO`/`UN BOTÓN`, dificultad 3, color amarillo, categoría ARCADE).
- [ ] `/games/helicopter/jugar` muestra el canvas 16:9 sin desborde a 375 px y 1280 px.
- [ ] Al cargar, el helicóptero flota en `y = 225` sin avanzar ni contar tiempo; la primera pulsación de `Espacio`, `↑` o `W` inicia la partida.
- [ ] Mantener la tecla sube (−1100 px/s², tope −380 px/s) y soltarla cae (+900 px/s², tope 420 px/s); `Espacio` y flechas no hacen scroll.
- [ ] La cueva avanza a 220 px/s al inicio y suma 10 px/s cada 100 m hasta 460 px/s.
- [ ] Las primeras 40 columnas son planas (hueco 280 centrado); luego el hueco serpentea y se estrecha 5 px cada 100 m hasta 130 px.
- [ ] El primer bloque aparece a los 900 px; después cada 560 px (bajando 20 px cada 100 m hasta 320); alto 60 px creciendo 5 px cada 100 m, máximo 100 y nunca más que `hueco − 90`.
- [ ] El puntaje es exactamente `floor(distancia_px / 20)` y el HUD solo cambia cuando cambia el metro.
- [ ] Tocar techo, suelo o un bloque, o salir del canvas, emite `onLives(0)` y luego `onGameOver` y abre el modal con el puntaje correcto; el último frame muestra el estallido.
- [ ] El HUD de React refleja puntaje, vida (1 → 0) y TIEMPO (sube 1 por segundo de juego); sin eventos por frame.
- [ ] Pausa (botón y `P`) congela cueva, helicóptero, humo y TIEMPO; reanudar sin salto ni subida residual (soltar durante la pausa no deja `holding` pegado).
- [ ] FIN y game over natural abren el modal con el puntaje correcto; teclear en el input (espacio, flechas, `W`) no mueve el helicóptero.
- [ ] Guardar inserta en `scores` con `game_id = 'helicopter'`, nombre y puntaje; sin doble guardado.
- [ ] El puntaje aparece en `/games/helicopter` (top 10) y en una pestaña de `/salon`, sin reiniciar el servidor.
- [ ] "JUGAR DE NUEVO" empieza limpio (estado `ready`, puntaje 0, vida 1, TIEMPO 0, cueva plana, sin bloques ni humo).
- [ ] Desmontar en juego cancela rAF y listeners; sin dos loops en StrictMode.
- [ ] Asteroids, Tetris, Arkanoid, Snake y Frogger sin regresión.
- [ ] Sin errores ni warnings de hydration en `/games/helicopter/jugar`.
- [ ] `CLAUDE.md` y `references/implemented-games.md` listan el nuevo juego.

---

## Decisions

- **Sí:** motor nuevo desde cero con las reglas del clásico; **No:** portar código externo (no existe en `references/`).
- **Sí:** todo dibujado con primitivas Canvas 2D; **No:** sprites ni imágenes (sin carga asíncrona, el loop arranca en `create`).
- **Sí:** un solo botón (`Espacio`/`↑`/`W` equivalentes); es la esencia del clásico y la diferencia central con la variante 02. **No:** disparo ni segundo botón.
- **Sí:** 1 vida y puntaje = metros; partida corta y leaderboard directo de distancia. **No:** vidas extra ni bonus.
- **Sí:** estado `ready` antes del primer toque; evita morir al cargar la página sin haber reaccionado.
- **Sí:** dificultad continua por distancia (hueco, velocidad, bloques); **No:** `showLevel` (no hay niveles discretos).
- **Sí:** calentamiento de 40 columnas planas para que el arranque sea justo.
- **Sí:** bloques con alto `≤ hueco − 90` para garantizar siempre un paso; valores de balance fijados aquí y ajustables solo editando el spec.
- **Sí:** stat `TIEMPO` (el puntaje ya es la distancia).
- **Sí:** `cat` ARCADE y color amarillo (helicóptero amarillo sobre cueva verde); `sort_order` 7 sin chocar con la propuesta de `missile-command` (6).
- **Sí:** canvas 800×450 (16:9), apaisado para ver la cueva con anticipación.
- **No:** sonido, táctil, mouse, HiDPI, skins (specs/subagentes aparte).
- **Sí:** publicar al final (`published = false` hasta verificar).
- **Sí:** leaderboard reutiliza `scores`/`submitScore`; **No:** tablas o columnas nuevas.
- **No:** tests automatizados; verificación manual/Playwright.

---

## Risks

| Risk                                                                                   | Mitigation                                                                                                           |
| -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------- |
| La cueva genera un tramo imposible (pared que salta más de lo que el helicóptero sube). | Paso máximo de ±14 px por columna de 20 px y `vy` de −380/+420 px/s; verificar en el paso 6 a 460 px/s y ajustar solo editando el spec. |
| Un bloque tapa todo el hueco.                                                           | Alto limitado a `hueco − 90`; nace entero dentro del hueco de su columna.                                            |
| `onScore` demasiado frecuente a velocidad máxima (~23/s).                               | Solo se emite al cambiar el metro (20 px); nunca por frame.                                                          |
| `holding` queda pegado si se suelta la tecla con la ventana sin foco o en pausa.        | `blur`, `pause` y `destroy` ponen `holding = false`.                                                                 |
| `dt` grande tras pausar o cambiar de pestaña atraviesa una pared.                       | `lastTime` se reinicia al reanudar y tras blur; `dt` capado a 50 ms (máx. 23 px por frame, menor que una columna + hitbox). |
| `Espacio`, flechas o `W` interfieren con el input del modal.                            | Ignorar `input/textarea/select`; `preventDefault` solo con juego activo y sin pausa.                                 |
| Doble loop / listeners por StrictMode.                                                  | `destroy` idempotente con bandera `destroyed`; criterio de aceptación.                                               |
| Next 16 difiere del conocimiento previo.                                                | Paso 1 consulta `node_modules/next/dist/docs/`.                                                                      |

---

## What is **not** in this spec

- Controles táctiles, gamepad virtual, mouse y móvil; HiDPI.
- Skins (classic/neon/retro).
- Sonido y música.
- Disparos, enemigos, power-ups, combustible, vidas extra y niveles visibles.
- HUD nativo de texto dentro del canvas y overlays de pausa/game over.
- Selector de dificultad o modos alternativos.
- Cambios de esquema Supabase o del contrato de motores.
- Tests automatizados.

Cada uno, si llega, va en su propio spec.

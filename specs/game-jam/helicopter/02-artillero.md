# SPEC GJ-helicopter-02 — Juego real: HELICOPTER (variante: artillero) (motor TS nuevo + canvas en React)

> **Status:** Propuesto
> **Depends on:** SPEC 05, SPEC 06, SPEC 07
> **Date:** 2026-12-10
> **Variant:** 02 de 2 — Shooter de cueva: además de mantener para subir, el helicóptero dispara contra barreras destructibles, drones y kamikazes; 3 vidas con reaparición, niveles por distancia y puntos por bajas.
> **Objective:** Crear un motor TypeScript de Helicopter (variante artillero) dibujado con primitivas, registrado en `ENGINES`, publicado en el catálogo y con leaderboard en `/games/helicopter` y `/salon`.

---

## Por qué existe este spec

Variante 02 de 2 de la game jam de Helicopter. Conserva el vuelo de un botón (mantener para subir, soltar para caer) pero añade un **segundo botón de disparo**: las barreras del túnel tienen **3 puntos de vida** y se pueden romper, y aparecen **drones** (ondulan) y, desde el nivel 3, **kamikazes** (persiguen la altura del jugador). Hay **3 vidas** con reaparición segura, **vida extra** cada 5000 puntos, **niveles discretos** cada 400 m que aceleran y estrechan la cueva, y el puntaje suma distancia + bajas + bonus de nivel. Se distingue de la variante 01 (clásica: un solo botón, 1 vida, bloques indestructibles, puntaje = distancia).

**No hay código original que portar** ni assets: `references/started-games/` solo trae Asteroids, Tetris y Arkanoid, y `references/snake-assets/` es de Snake. El motor se escribe desde cero con el patrón `createX(canvas, events) → GameController` de SPEC 05/07 (referencia vigente: `lib/games/snake/engine.ts` y `lib/games/frogger/engine.ts`), y todo se dibuja con formas, trazos y gradientes. No existe clase cover para este juego en `app/globals.css`; se crea `.cover-helicopter`.

Decisiones fijadas por el agente (no se reabren): `id` `helicopter`, título `HELICOPTER`, `cat` `SHOOTER`, color `magenta`, `sort_order` **7** (siguiente libre; frogger = 5 implementado y 6 queda reservado por las variantes propuestas de `missile-command`), dificultad 4, tags `DISPARO` y `CUEVA`, 1 jugador, teclado. Canvas **720×480** (3:2). **3 vidas** (`initialLives: 3`, máximo 5), **nivel** visible (`showLevel: true`), stats extra `DISTANCIA` y `BAJAS`. Sin sonido, sin imágenes.

Reglas definidas por este spec: ver "Reglas del juego" en Data model. No se inventan reglas en implementación.

---

## Scope

**In:**

- Motor `lib/games/helicopter/engine.ts`: sin globals de módulo; exporta `helicopterDef: GameEngineDef` con `createHelicopter(canvas, events) → GameController`.
- Módulo `lib/games/helicopter/balance.ts`: funciones puras y constantes (`COL_W`, `levelFor(meters)`, `speedFor(level)`, `gapFor(level)`, `driftFor(level)`, `barrierIntervalFor(level)`, `barrierHeightFor(level, gap)`, `droneSpawnMsFor(level)`, `nextColumn(prev, gap, drift, rand)`), sin estado de módulo.
- Módulo `lib/games/helicopter/draw.ts`: `drawBackground`, `drawCave`, `drawBarrier`, `drawDrone`, `drawKamikaze`, `drawBullet`, `drawHelicopter` (con parpadeo de invulnerabilidad), `drawParticles` con primitivas Canvas 2D. Todos los colores salen de una constante `PALETTE` del motor (facilita el spec de skins posterior).
- Entrada `helicopter` en `lib/games/registry.ts`.
- Clase `.cover-helicopter` en `app/globals.css`: fondo `radial-gradient(circle at 30% 50%,#2a0030,#0a0a18)`, `::before` con paredes de cueva magenta (`var(--magenta)`) arriba y abajo y `::after` con helicóptero cian (`var(--cyan)`), dos trazos de bala amarillos (`var(--yellow)`) y un dron magenta, con `drop-shadow` magenta.
- Migración `add_game_helicopter`: `insert` en `games` (`published = false`), luego `update` a `true` al verificar.
- Canvas lógico **720×480**.
- HUD de React: puntaje, **vidas** (3, máx. 5), **nivel**, stats extra `dist` ("DISTANCIA", `int`, metros) y `kills` ("BAJAS", `int`).
- Sin HUD nativo de texto en el canvas.
- Controles: mantener `↑`, `W` o `Espacio` hace subir; mantener `X` o `J` dispara en ráfaga. `P` (pausa) la maneja React.
- Leaderboard: sin cambios de código; usa `submitScore` y `scores.game_id = 'helicopter'`.
- Actualizar `CLAUDE.md` (lista de motores y specs) y `references/implemented-games.md` (fila `helicopter`).

**Out of scope (para specs futuras):**

- Controles táctiles / gamepad virtual (`touch` en el def; lo añade `mobile-porter`), mouse, HiDPI.
- Skins (`skins.ts`; lo añade `skin-designer`).
- Sonido y música.
- Enemigos que disparan, jefes, power-ups de arma, combustible o munición limitada.
- Selector de dificultad o modos.
- Cambios de esquema Supabase y del contrato `GameEvents`.
- Tests automatizados (no hay runner).

---

## Data model

Fila de catálogo:

    insert into public.games
      (id, title, short, long, cat, color, cover, players_min, players_max, controls, tags, difficulty, sort_order, published)
    values
      ('helicopter', 'HELICOPTER', 'Vuela la cueva y abre paso a tiros.',
       'Mantén la flecha arriba, W o Espacio para subir y suelta para caer; mantén X o J para disparar. Rompe las barreras del túnel, derriba drones y kamikazes y no toques las paredes. Cada 400 metros sube el nivel: la cueva se estrecha y acelera. Tienes 3 vidas y ganas una extra cada 5000 puntos.',
       'SHOOTER', 'magenta', 'cover-helicopter', 1, 1, '{keyboard}', '{DISPARO,CUEVA}', 4, 7, false);

Definición del motor:

    export const helicopterDef: GameEngineDef = {
      width: 720, height: 480,
      initialLives: 3,
      showLevel: true,
      stats: [
        { key: "dist", label: "DISTANCIA", color: "cyan", format: "int" },
        { key: "kills", label: "BAJAS", color: "magenta", format: "int" },
      ],
      create: createHelicopter,
    };

Estado interno (dentro de `createHelicopter`): `phase: "ready" | "playing" | "respawn" | "over"`, `heliY`, `vy`, `holdUp`, `holdFire`, `fireCooldownMs`, `invulnMs`, `respawnMs`, `distPx`, `meters`, `level`, `columns: { x, top, bottom }[]`, `gapCenter`, `warmupCols`, `barriers: { x, y, w, h, hp }[]`, `nextBarrierAt`, `drones: { x, baseY, y, t }[]`, `kamikazes: { x, y }[]`, `droneTimer`, `bullets: { x, y }[]`, `particles: { x, y, vx, vy, age, color }[]`, `lives`, `kills`, `score`, `nextLifeAt`, `rotorTimer`, `rotorFrame`, `paused`, `lastTime`, `rafId`, `destroyed`.

Convenciones fijas (heredadas de SPEC 05):

- Eventos solo al cambiar el valor, nunca por frame: `onScore`, `onLives`, `onLevel`, `onStat("dist", m)`, `onStat("kills", n)`. Al iniciar/reiniciar se emiten `onScore(0)`, `onLives(3)`, `onLevel(1)`, `onStat("dist", 0)`, `onStat("kills", 0)`.
- `onStat("dist")` solo cuando cambia `meters`; `onStat("kills")` solo al sumar una baja. Valor 0 oculta el stat (contrato de `onStat`); esperado al inicio.
- Game over: `onLives(0)` y luego `onGameOver(score)`; el motor deja de actualizar y de reaccionar a teclas. El último frame queda en el canvas.
- Se ignoran `keydown/keyup` con target `input/textarea/select`; `preventDefault` en flechas y `Espacio` solo con el juego activo y sin pausa. `e.repeat` no cambia nada (`holdUp`/`holdFire` son booleanos). No filtrar `e.isTrusted`.
- Pausa/blur/destroy ponen `holdUp = holdFire = false`; al reanudar se reinicia `lastTime`; `dt` capado a **50 ms**.
- `destroy()` idempotente y seguro en StrictMode; cancela rAF y listeners (`keydown`, `keyup`, `blur`). No hay recursos asíncronos: el loop arranca en `create`.
- Sin overlays de pausa ni game over dentro del canvas.

**Reglas del juego:**

- **Unidades:** 1 metro = **20 px** de avance. `meters = Math.floor(distPx / 20)`.
- **Nivel:** `levelFor(m) = 1 + floor(m / 400)` (sin tope). Al subir: `onLevel(level)` y +**200 × level** puntos.
- **Helicóptero:** fijo en `x`; se dibuja de 42×20 px con su esquina izquierda en `x = 120`. Hitbox de **34×14 px** centrada en (141, `heliY`). `heliY` inicial **240**, `vy = 0`.
- **Estado `ready`:** al iniciar/reiniciar el helicóptero flota en `heliY = 240` y nada avanza. La primera pulsación de `↑`/`W`/`Espacio` pasa a `playing` con `holdUp = true` (disparar en `ready` no hace nada).
- **Física (`playing`):** aceleración vertical `−1000 px/s²` con `holdUp`, `+850 px/s²` sin él. `vy` limitada a `[−360, +400]` px/s.
- **Velocidad de avance:** `speedFor(level) = min(200 + 20 × (level − 1), 340)` px/s.
- **Cueva:** columnas de **24 px**; siempre existen las necesarias para cubrir `x ∈ [0, 744]`.
  - Hueco: `gapFor(level) = max(170, 300 − 15 × (level − 1))` px.
  - Deriva: `driftFor(level) = min(10 + 2 × (level − 1), 20)`; cada columna nueva mueve `gapCenter` un valor uniforme en `[−drift, +drift]`, limitado a `[gap/2 + 24, 480 − gap/2 − 24]`.
  - Calentamiento: las primeras **36** columnas generadas son planas con centro 240 y hueco 300.
  - Las paredes son indestructibles; las balas que las tocan desaparecen.
- **Disparo:** mientras `holdFire` y `fireCooldownMs ≤ 0`, sale una bala desde (163, `heliY + 2`) y `fireCooldownMs = 200`; la primera sale al instante de pulsar. Bala de 12×3 px a **640 px/s** hacia la derecha; máximo **5** en pantalla (si hay 5 no se dispara y el cooldown no se reinicia). Se elimina al salir por `x > 720` o al impactar.
- **Barreras:** 28 px de ancho, alto `barrierHeightFor(level, gap) = min(80 + 10 × (level − 1), gap − 80)`, **3 HP**. La primera aparece a `distPx ≥ 1000`; luego cada `barrierIntervalFor(level) = max(360, 640 − 40 × (level − 1))` px. Nacen en `x = 744` enteras dentro del hueco de su columna, con `y` aleatoria. Cada bala resta 1 HP (color por HP: 3 `#ff2bd6`, 2 `#ff8a3d`, 1 `#ffe600`); al llegar a 0 se destruyen: +**30** puntos y +1 baja.
- **Drones:** círculo de radio **12**. El primero a los **2000 ms** de juego; luego cada `droneSpawnMsFor(level) = max(900, 2600 − 200 × (level − 1))` ms. Nacen en `x = 740`, `baseY` = centro del hueco en esa columna + aleatorio en `[−40, +40]`. Velocidad horizontal en pantalla `−(speed + 70)` px/s; `y = baseY + 28 · sin(2π · t / 1600)` (`t` en ms desde su nacimiento). Atraviesan las paredes (no chocan con ellas). 1 HP: +**50** puntos y +1 baja.
- **Kamikazes** (desde nivel 3): cada aparición de dron es un kamikaze con probabilidad **0.3**. Triángulo de 20 px que nace igual que un dron, avanza a `−(speed + 120)` px/s y corrige su `y` hacia `heliY` a un máximo de **110 px/s**. 1 HP: +**80** puntos y +1 baja.
- **Enemigos que escapan:** drones, kamikazes y barreras que salen por `x < −30` se eliminan sin penalización.
- **Distancia:** +1 punto por metro (cada vez que sube `meters`).
- **Vida extra:** al alcanzar `nextLifeAt` (5000, 10000, …) se suma 1 vida si `lives < 5` → `onLives(lives)`; si ya hay 5, el umbral se consume sin efecto.
- **Colisión (perder vida):** la hitbox toca una pared, sale por `y < 0` o `y > 480` (siempre mortal), o toca una barrera, dron o kamikaze (ignorado mientras `invulnMs > 0`). El enemigo/barrera tocado se destruye sin dar puntos.
- **Perder vida:** `lives −1` → `onLives(lives)`. Si `lives = 0`: `onGameOver(score)`. Si no: fase `respawn` de **1000 ms** en la que el mundo no avanza, se eliminan balas, drones y kamikazes y las barreras con `x < 400`; `heliY` = centro del hueco en la columna del helicóptero, `vy = 0`, entrada ignorada. Al terminar vuelve a `playing` con `invulnMs = 1000` (total 2000 ms de parpadeo cada 100 ms contando la fase `respawn`).
- **Partículas:** cada baja genera 8 partículas (velocidad 80–160 px/s, 400 ms, color del enemigo); máximo 60 vivas. Solo visual.
- **Rotor:** alterna entre 2 frames (ancho 38 y 22 px) cada 60 ms, también en `ready` y `respawn`.
- **Dibujo:** fondo `#07000d` con degradado a `#12001f`; paredes de la cueva `#1a0024` con borde de 2 px `#ff2bd6`. Helicóptero: cuerpo `#00f5ff`, cabina `#ffffff`, rotor `#ffffff`. Balas `#ffe600`. Drones `#ff2bd6` con núcleo blanco; kamikazes `#ff3355`.

---

## Implementation plan

1. Leer `node_modules/next/dist/docs/01-app/` según `AGENTS.md` y `lib/games/snake/engine.ts` / `lib/games/frogger/engine.ts` (patrón vigente). Crear `.cover-helicopter` en `app/globals.css`. Aplicar migración `add_game_helicopter` con `published = false` (`mcp__supabase__apply_migration`) y registrarla en `references/production/prod-setup.md`. Verificar: `execute_sql` `select * from games where id = 'helicopter'` muestra la fila; `npm run build`.
2. Crear `lib/games/helicopter/balance.ts`. Verificar: `npm run lint`; `levelFor(399) = 1`, `levelFor(400) = 2`, `speedFor(1) = 200`, `speedFor(9) = 340`, `gapFor(1) = 300`, `gapFor(10) = 170`, `driftFor(6) = 20`, `barrierIntervalFor(8) = 360`, `barrierHeightFor(1, 300) = 80`, `barrierHeightFor(9, 180) = 100`, `droneSpawnMsFor(1) = 2600`, `droneSpawnMsFor(10) = 900`.
3. Crear `lib/games/helicopter/draw.ts`. Verificar: `npm run lint`.
4. Crear `lib/games/helicopter/engine.ts` y exportar `helicopterDef`. Verificar: `npm run lint` y `npm run build`.
5. Registrar `helicopter` en `lib/games/registry.ts`. Verificar: `/games/helicopter/jugar` carga el canvas (con `published = false` la ficha da 404; probar `/jugar`).
6. Verificación en navegador (Playwright o manual): estado `ready`, vuelo, ráfaga con cadencia 200 ms y tope de 5 balas, barrera rota en 3 impactos, dron y kamikaze (nivel 3) derribados, perder una vida contra barrera y contra pared, fase `respawn` sin avance y parpadeo, vida extra a 5000, subida de nivel a 400 m con bonus, game over, pausa (botón y `P`), FIN, guardar puntaje, "JUGAR DE NUEVO", consola limpia.
7. `update games set published = true where id = 'helicopter'`. Verificar: tarjeta en `/games` y home, ficha, puntaje en top 10 y pestaña en `/salon`. Borrar filas de prueba de `scores`; `get_advisors` sin advertencias nuevas.
8. Actualizar `CLAUDE.md` y `references/implemented-games.md`; `npm run lint` y `npm run build`.

---

## Acceptance criteria

- [ ] `npm run lint` y `npm run build` terminan sin errores.
- [ ] `games` contiene `helicopter` con `published = true` y los metadatos del spec (`sort_order` 7); `get_advisors` sin nuevas advertencias.
- [ ] La tarjeta (con `.cover-helicopter`), la ficha `/games/helicopter` y el home muestran el juego desde la BD (1 jugador, teclado, tags `DISPARO`/`CUEVA`, dificultad 4, color magenta, categoría SHOOTER).
- [ ] `/games/helicopter/jugar` muestra el canvas 3:2 sin desborde a 375 px y 1280 px.
- [ ] Al cargar, nada avanza hasta pulsar `↑`, `W` o `Espacio`; `X`/`J` en `ready` no dispara.
- [ ] Mantener `↑`/`W`/`Espacio` sube (−1000 px/s², tope −360 px/s) y soltar cae (+850 px/s², tope 400 px/s); flechas y `Espacio` no hacen scroll.
- [ ] Mantener `X`/`J` dispara una bala al instante y luego una cada 200 ms, a 640 px/s, nunca más de 5 en pantalla; las balas desaparecen al tocar pared.
- [ ] Una barrera cambia de color con cada impacto y se rompe al tercero (+30 puntos, BAJAS +1).
- [ ] Un dron muere de un disparo (+50); desde nivel 3 aparecen kamikazes que siguen la altura del jugador y valen +80.
- [ ] Cada metro (20 px) suma 1 punto y actualiza DISTANCIA; a los 400 m sube a nivel 2 con +400 puntos, la cueva acelera 20 px/s y el hueco se estrecha 15 px.
- [ ] Tocar pared o salir del canvas siempre quita una vida; tocar barrera/dron/kamikaze quita una vida salvo con invulnerabilidad.
- [ ] Tras perder una vida, el mundo se congela 1000 ms, el helicóptero reaparece centrado en el hueco y parpadea 2000 ms en total; no hay enemigos ni barreras a menos de 400 px.
- [ ] A los 5000 y 10000 puntos se gana una vida (máximo 5 en el HUD).
- [ ] Perder la última vida emite `onLives(0)` y luego `onGameOver` y abre el modal con el puntaje correcto.
- [ ] El HUD de React refleja puntaje, vidas (3, hasta 5), nivel, DISTANCIA y BAJAS; sin eventos por frame.
- [ ] Pausa (botón y `P`) congela cueva, enemigos, balas, cooldowns y fase `respawn`; reanudar sin salto ni subida o ráfaga residual.
- [ ] FIN y game over natural abren el modal con el puntaje correcto; teclear en el input (flechas, `W`, `X`, `J`, espacio) no mueve ni dispara.
- [ ] Guardar inserta en `scores` con `game_id = 'helicopter'`, nombre y puntaje; sin doble guardado.
- [ ] El puntaje aparece en `/games/helicopter` (top 10) y en una pestaña de `/salon`, sin reiniciar el servidor.
- [ ] "JUGAR DE NUEVO" empieza limpio (estado `ready`, puntaje 0, 3 vidas, nivel 1, DISTANCIA 0, BAJAS 0, cueva plana, sin balas, enemigos ni partículas).
- [ ] Desmontar en juego cancela rAF y listeners; sin dos loops en StrictMode.
- [ ] Asteroids, Tetris, Arkanoid, Snake y Frogger sin regresión.
- [ ] Sin errores ni warnings de hydration en `/games/helicopter/jugar`.
- [ ] `CLAUDE.md` y `references/implemented-games.md` listan el nuevo juego.

---

## Decisions

- **Sí:** motor nuevo desde cero con reglas propias de esta variante; **No:** portar código externo (no existe en `references/`).
- **Sí:** todo dibujado con primitivas Canvas 2D; **No:** sprites ni imágenes (sin carga asíncrona, el loop arranca en `create`).
- **Sí:** segundo botón de disparo con ráfaga mantenida; es la diferencia central con la variante 01. **No:** munición limitada ni sobrecalentamiento (dos recursos a la vez saturan un juego de un botón).
- **Sí:** barreras destructibles de 3 HP; convierten el obstáculo en decisión (romper o esquivar). **No:** paredes destructibles (rompería la lectura de la cueva).
- **Sí:** 3 vidas, máximo 5, vida extra cada 5000; con disparo las partidas duran más y los errores no deben ser terminales.
- **Sí:** fase `respawn` con mundo congelado e invulnerabilidad parcial (no frente a paredes); evita muertes encadenadas sin volver la pared inofensiva.
- **Sí:** niveles discretos cada 400 m con `showLevel` y bonus 200 × nivel; **No:** dificultad continua invisible (esa es la variante 01).
- **Sí:** puntaje = distancia + bajas + bonus de nivel; amplía el rango del leaderboard y premia el riesgo de disparar.
- **Sí:** stats `DISTANCIA` y `BAJAS`, las dos fuentes de puntos.
- **Sí:** `cat` SHOOTER y color magenta; `sort_order` 7 sin chocar con la propuesta de `missile-command` (6).
- **Sí:** canvas 720×480 (3:2), algo más alto que la variante 01 para dar espacio a esquivar enemigos.
- **Sí:** valores de balance (física, velocidades, huecos, HP, puntos, cadencias) fijados en este spec, ajustables solo editándolo.
- **No:** sonido, táctil, mouse, HiDPI, skins (specs/subagentes aparte).
- **Sí:** publicar al final (`published = false` hasta verificar).
- **Sí:** leaderboard reutiliza `scores`/`submitScore`; **No:** tablas o columnas nuevas.
- **No:** tests automatizados; verificación manual/Playwright.

---

## Risks

| Risk                                                                                        | Mitigation                                                                                                                        |
| ------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| Una barrera junto a un estrechamiento deja un paso imposible si no se rompe a tiempo.       | Alto `≤ hueco − 80`, siempre queda paso; además es destructible. Verificar en nivel 6+ y ajustar solo editando el spec.          |
| Reaparecer dentro de una pared o justo antes de una curva cerrada.                          | `heliY` = centro del hueco de su columna, mundo congelado 1000 ms y barreras a menos de 400 px eliminadas.                         |
| `onStat("dist")` y `onScore` frecuentes a 340 px/s (~17/s).                                 | Solo se emiten al cambiar el metro; nunca por frame.                                                                              |
| Demasiadas entidades (balas, partículas, enemigos) en niveles altos.                         | Tope de 5 balas y 60 partículas; enemigos eliminados al salir por la izquierda; aparición mínima cada 900 ms.                     |
| `holdUp`/`holdFire` pegados tras perder foco o pausar.                                       | `blur`, `pause` y `destroy` los ponen a `false`.                                                                                  |
| `dt` grande tras pausar o cambiar de pestaña hace atravesar paredes o enemigos.             | `lastTime` se reinicia al reanudar y tras blur; `dt` capado a 50 ms (máx. 17 px de avance por frame, menor que una columna).     |
| Flechas, `W`, `X`, `J` o espacio interfieren con el input del modal.                         | Ignorar `input/textarea/select`; `preventDefault` solo con juego activo y sin pausa.                                              |
| Doble loop / listeners por StrictMode.                                                       | `destroy` idempotente con bandera `destroyed`; criterio de aceptación.                                                            |
| Next 16 difiere del conocimiento previo.                                                     | Paso 1 consulta `node_modules/next/dist/docs/`.                                                                                   |

---

## What is **not** in this spec

- Controles táctiles, gamepad virtual, mouse y móvil; HiDPI.
- Skins (classic/neon/retro).
- Sonido y música.
- Enemigos que disparan, jefes, power-ups de arma, combustible y munición limitada.
- HUD nativo de texto dentro del canvas y overlays de pausa/game over.
- Selector de dificultad o modos alternativos.
- Cambios de esquema Supabase o del contrato de motores.
- Tests automatizados.

Cada uno, si llega, va en su propio spec.

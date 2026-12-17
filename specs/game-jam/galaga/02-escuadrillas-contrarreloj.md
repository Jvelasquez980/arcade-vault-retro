# SPEC GJ-galaga-02 — Juego real: GALAGA (variante: escuadrillas contrarreloj) (motor TS nuevo + canvas en React)

> **Status:** Propuesto
> **Depends on:** SPEC 05, SPEC 06, SPEC 07
> **Date:** 2026-12-17
> **Variant:** 02 de 2 — Score attack de 90 s: escuadrillas de 5 cruzan la pantalla en curvas y se descuelgan en picada; autodisparo, combo multiplicador y +3 s y bonus por escuadrilla completa.
> **Objective:** Crear un motor TypeScript de Galaga contrarreloj dibujado con primitivas, registrado en `ENGINES`, publicado en el catálogo y con leaderboard en `/games/galaga` y `/salon`.

---

## Por qué existe este spec

Variante 02 de 2 de la game jam de Galaga. Toma la parte más espectacular del arcade (las escuadrillas que entran en curva y los enemigos que se lanzan en picada, como en las fases de desafío) y la convierte en una partida **contrarreloj** de ritmo constante: **no hay formación que limpiar**. Llegan sin parar **escuadrillas de 5** que recorren una trayectoria y salen de pantalla; algunos miembros se **descuelgan en picada** contra la nave. El jugador mantiene **autodisparo**, encadena derribos para subir un **combo ×1–×5** y, si derriba la escuadrilla **completa**, gana bonus y **+3 s**. La partida acaba al agotarse el tiempo o las **3 vidas**. Se distingue de la variante 01 (formación persistente de 40, rayo tractor, nave doble, fases que se limpian): aquí el reto es **velocidad y puntería sostenidas** con presión de reloj, partidas de ~1,5–3 min muy comparables en el leaderboard. Frente a Space Invaders, no hay bloque que desciende: todo el ataque es en curvas y picadas.

**No hay código original que portar** ni assets: `references/started-games/` solo trae Asteroids, Tetris y Arkanoid, y `references/snake-assets/` es de Snake. El motor se escribe desde cero con el patrón `createX(canvas, events) → GameController` de SPEC 05/07 (referencia vigente: `lib/games/snake/engine.ts`) y se dibuja todo con formas y rellenos. No existe clase cover para este juego en `app/globals.css`; se crea `.cover-galaga`.

Decisiones fijadas por el agente (no se reabren): `id` `galaga`, título `GALAGA`, `cat` `SHOOTER`, color `magenta`, `sort_order` **7** (siguiente libre: frogger = 5 y el 6 queda reservado a la game jam de `missile-command`, propuesta sin implementar), dificultad 3, tags `CONTRARRELOJ` y `NAVES`, 1 jugador, teclado. Canvas **480×640** (3:4). **3 vidas**, **nivel = tramo** de 20 s (`showLevel: true`), stats extra `TIEMPO` y `COMBO`. Sin rayo tractor, sin nave doble por captura, sin formación. Sin sonido, sin imágenes.

Reglas definidas por este spec: ver "Reglas del juego" en Data model. No se inventan reglas en implementación.

---

## Scope

**In:**

- Motor `lib/games/galaga/engine.ts`: sin globals de módulo; exporta `galagaDef: GameEngineDef` con `createGalaga(canvas, events) → GameController`.
- Módulo `lib/games/galaga/squadrons.ts`: funciones puras sin estado: las 6 plantillas de trayectoria (`SW_L`, `SW_R`, `LOOP_L`, `LOOP_R`, `DROP_L`, `DROP_R` como waypoints), `sampleCatmullRom(points, segmentsPerSpan) → {x,y}[]`, `advanceAlong(polyline, dist) → {x, y, angle, done}`, `tierConfig(L) → { spawnMs, pathSpeed, peel, diveSpeed, bulletSpeed, pathFire }` y `rollSquadron(L, rnd) → "bee" | "butterfly" | "boss"`.
- Módulo `lib/games/galaga/draw.ts`: `drawStars`, `drawPlayer` (con parpadeo de invulnerabilidad y cañón doble), `drawBee`, `drawButterfly`, `drawBoss`, `drawCapsule`, `drawBullet`, `drawExplosion`, `drawPerfectRing` con primitivas Canvas 2D. Todos los colores salen de una constante `PALETTE` del motor (facilita el spec de skins posterior).
- Entrada `galaga` en `lib/games/registry.ts`.
- Clase `.cover-galaga` en `app/globals.css`: fondo `linear-gradient(180deg, #1a0028, #05050f)`; `::before` con estrellas en estela (`repeating-linear-gradient` vertical de trazos blancos tenues) y `::after` con un arco de 5 puntos magenta/amarillo (escuadrilla) sobre una nave triangular blanca, solo CSS.
- Migración `add_game_galaga`: `insert` en `games` (`published = false`), luego `update` a `true` al verificar. Registrar la migración en la tabla de `references/production/prod-setup.md` (regla de `CLAUDE.md`).
- Canvas lógico **480×640**.
- HUD de React: puntaje, **3 vidas**, **nivel** (= tramo) y stats extra `time` ("TIEMPO", `seconds`, color `cyan`) y `combo` ("COMBO", `int`, color `magenta`).
- Sin HUD nativo de texto en el canvas. Sin overlays de pausa, game over ni "PERFECT" con texto (el bonus se señala con un anillo de partículas).
- Controles: `←`/`→` y `A`/`D` mueven la nave; **mantener** `Espacio` o `Z` dispara en automático. `P` (pausa) la maneja React.
- Leaderboard: sin cambios de código; usa `submitScore` y `scores.game_id = 'galaga'`.
- Actualizar `CLAUDE.md` (lista de motores y specs) y `references/implemented-games.md` (fila `galaga`).

**Out of scope (para specs futuras):**

- Controles táctiles / gamepad virtual (`touch` en el def; lo añade `mobile-porter`), HiDPI.
- Skins (`skins.ts`; lo añade `skin-designer`).
- Sonido y música.
- Formación persistente, rayo tractor, captura/rescate y nave doble por rescate (son la variante 01).
- Más power-ups que la cápsula de disparo doble (escudo, bomba, ralentizar).
- Selector de duración o dificultad.
- Cambios de esquema Supabase y del contrato `GameEvents`.
- Tests automatizados (no hay runner).

---

## Data model

Fila de catálogo:

    insert into public.games
      (id, title, short, long, cat, color, cover, players_min, players_max, controls, tags, difficulty, sort_order, published)
    values
      ('galaga', 'GALAGA', 'Derriba escuadrillas en picada contra el reloj.',
       'Mueve tu nave con las flechas o A/D y mantén Espacio para disparar sin parar. Escuadrillas de cinco alienígenas cruzan la pantalla en curvas y algunos se lanzan en picada contra ti. Encadena derribos para multiplicar hasta ×5 y acaba con escuadrillas completas para ganar bonus y 3 segundos extra. Tienes 90 segundos y 3 vidas.',
       'SHOOTER', 'magenta', 'cover-galaga', 1, 1, '{keyboard}', '{CONTRARRELOJ,NAVES}', 3, 7, false);

Definición del motor:

    export const galagaDef: GameEngineDef = {
      width: 480, height: 640,
      initialLives: 3,
      showLevel: true,
      stats: [
        { key: "time", label: "TIEMPO", color: "cyan", format: "seconds" },
        { key: "combo", label: "COMBO", color: "magenta", format: "int" },
      ],
      create: createGalaga,
    };

Estado interno (dentro de `createGalaga`): `player { x, alive, respawnMs, invulnMs, doubleMs, fireCd }`, `keysDown: Set<string>` (movimiento y disparo), `shots: { x, y }[]`, `squadrons: { id, path, kind, spawned, alive, escaped, fired, done }[]`, `enemies: { squadId, kind: "bee" | "butterfly" | "boss", hp, mode: "path" | "dive", dist, x, y, angle, vx, peelChecked, fired }[]`, `enemyShots: { x, y, vx, vy }[]`, `capsules: { x, y }[]`, `explosions: { x, y, age, ring: boolean }[]`, `spawnTimer`, `lastPath`, `elapsedMs`, `timeLeftMs`, `lastTimeSec`, `tier`, `chain`, `comboMs`, `mult`, `score`, `lives`, `stars: { x, y, v, c }[]`, `paused`, `finished`, `lastTime`, `rafId`, `destroyed`.

Convenciones fijas (heredadas de SPEC 05):

- Eventos solo al cambiar el valor, nunca por frame: `onScore`, `onLives`, `onLevel` (tramo), `onStat("time", s)` solo cuando cambia `Math.ceil(timeLeftMs / 1000)` (una vez por segundo), `onStat("combo", mult)`. Al iniciar/reiniciar se emiten `onScore(0)`, `onLives(3)`, `onLevel(1)`, `onStat("time", 90)`, `onStat("combo", 1)`.
- Game over por vidas: `onLives(0)` y luego `onGameOver(score)`. Fin por tiempo: `onStat("time", 0)` (oculta el stat), suma del bonus de vidas con `onScore`, y `onGameOver(score)` **sin** cambiar vidas (como la victoria de SPEC 10). En ambos casos el motor deja de actualizar y de reaccionar a teclas; el último frame queda en el canvas.
- Se ignoran `keydown/keyup` con target `input/textarea/select`; `preventDefault` en flechas y `Espacio` solo con el juego activo y sin pausa. Movimiento y disparo con `keysDown` (el autodisparo no depende de `e.repeat`).
- Pausa/blur/destroy vacían `keysDown` (deja de disparar); al reanudar se reinicia `lastTime`; `dt` capado a **50 ms**. El reloj de partida solo avanza con el loop activo (la pausa lo congela).
- `destroy()` idempotente y seguro en StrictMode; cancela rAF y listeners (`keydown`, `keyup`, `blur`). No hay recursos asíncronos: el loop arranca en `create`.
- Sin overlays de pausa ni game over dentro del canvas.

**Reglas del juego:**

- **Escenario:** fondo `#05050f` con **80 estrellas** que bajan a velocidad aleatoria en `[60, 180]` px/s (sensación de avance), colores al azar entre blanco, `#ff2bd6`, `#ffe600` y `#00f5ff`. Al salir por abajo reaparecen arriba con `x` aleatoria.
- **Nave:** centro en `y = 600`, hitbox 22×20. `x` inicial 240, velocidad **300 px/s**, limitada a `[20, 460]`. Dibujo: flecha blanca con cabina magenta y alas cyan.
- **Autodisparo:** mientras `Espacio` o `Z` estén en `keysDown` y la nave viva, dispara una bala 3×12 a **700 px/s** cada **160 ms** (`fireCd`; el primer disparo sale al pulsar). Máximo **5** balas en pantalla; si no cabe, espera al siguiente ciclo. Con **disparo doble** activo salen 2 balas por ciclo (en `x ± 8`) y el máximo es **10**.
- **Reloj:** empieza en **90 s**; baja en tiempo de juego (también durante la reaparición). Máximo **99 s**. Al llegar a 0 termina la partida (fin por tiempo).
- **Tramos:** `tier = min(1 + Math.floor(elapsedMs / 20000), 8)`; `onLevel(tier)` al cambiar. `tierConfig(L)`:
  - `spawnMs = max(1100, 2400 − 200 × (L − 1))`.
  - `pathSpeed = min(220 + 15 × (L − 1), 325)` px/s.
  - `peel = min(0.10 + 0.04 × (L − 1), 0.38)`.
  - `diveSpeed = min(200 + 15 × (L − 1), 305)` px/s.
  - `bulletSpeed = min(260 + 10 × (L − 1), 330)` px/s.
  - `pathFire = L ≥ 2`.
- **Escuadrillas:** la primera sale a los **1000 ms**; luego una cada `spawnMs`, siempre que haya menos de **4** vivas (si hay 4, el temporizador espera). Trayectoria al azar entre las 6, distinta de la anterior. 5 miembros que salen con **150 ms** de separación y recorren la trayectoria a `pathSpeed` (waypoints con Catmull-Rom, 20 segmentos por tramo, avance por longitud de arco). Al terminar la trayectoria el enemigo sale de pantalla y se elimina como **escapado**. Plantillas:
  - `SW_L` (barrido alto): (−30,120) (120,200) (240,260) (360,200) (510,120). `SW_R`: espejo (`x' = 480 − x`).
  - `LOOP_L` (rizo): (−30,300) (140,260) (220,160) (140,80) (90,170) (240,320) (510,300). `LOOP_R`: espejo.
  - `DROP_L` (caída en S): (120,−30) (120,160) (300,260) (300,380) (120,420) (−30,360). `DROP_R`: espejo.
- **Tipo de escuadrilla** (`rollSquadron`, `r` uniforme en `[0, 1)`): si `L ≥ 3` y `r < 0.25` → **jefe + 4 abejas** (el jefe va primero); si no, si `L ≥ 2` y `r < 0.65` → **5 mariposas**; si no → **5 abejas**.
- **Enemigos:** hitbox abeja y mariposa 24×20, jefe 28×24. Abeja y mariposa 1 impacto; jefe **2** (primer impacto: de verde `#39ff14` a morado `#b04cff`, 0 puntos).
- **Picada (descuelgue):** cada abeja o mariposa, al alcanzar el 50 % de la longitud de su trayectoria, se descuelga con probabilidad `peel` (se evalúa una vez). En picada: `vy = diveSpeed`, `vx = clamp((player.x − x) × 1.2, −130, 130)`; las mariposas añaden `70 × sin(2π · t / 1000)` a `vx`. Dispara **1** bala al cruzar `y = 300`, apuntada a la `x` del jugador (`vx` de la bala limitada a ±140 px/s), a `bulletSpeed`. Al pasar `y > 660` se elimina como escapado. Los jefes nunca se descuelgan.
- **Disparo en trayectoria:** si `pathFire`, cuando el primer miembro de la escuadrilla alcanza el 50 % de la trayectoria, un miembro vivo al azar que siga en trayectoria dispara 1 bala apuntada (mismas reglas). Una vez por escuadrilla.
- Balas enemigas 3×8 `#ff2bd6`; máximo **10** en pantalla (si no cabe, no dispara).
- **Puntuación** (base × `mult`):
  - Abeja **100** (en picada **200**); mariposa **150** (en picada **300**); jefe **300** (segundo impacto).
  - **Escuadrilla completa:** si sus 5 miembros mueren sin que escape ninguno → **+500 × L** (sin multiplicador, `L` = tramo en el momento del último derribo) y **+3 s** al reloj (tope 99). Se dibuja un anillo de 16 partículas magenta/amarillo en la posición del último derribo, 500 ms.
- **Combo:** cada derribo hace `chain + 1` y reinicia `comboMs = 1500`. Si `comboMs` llega a 0 o el jugador muere, `chain = 0`. `mult = min(1 + Math.floor(chain / 5), 5)` (derribos 1–4 ×1… desde el 20.º encadenado ×5); el multiplicador aplicado a un derribo es el calculado **antes** de sumarlo a la cadena. `onStat("combo", mult)` al cambiar.
- **Cápsula de disparo doble:** cada jefe derribado suelta una cápsula (rombo 14×14 cyan/blanco que gira) que cae a **120 px/s**. Si toca la nave viva → `doubleMs = 8000` (si ya estaba activo, se reinicia a 8000). Al salir por abajo se pierde. El disparo doble se pierde al morir.
- **Muerte del jugador:** bala enemiga o contacto con cualquier enemigo (en trayectoria o en picada), salvo durante invulnerabilidad. El enemigo chocado muere y da sus puntos. `lives − 1`, `onLives(lives)`, `chain = 0` (`onStat("combo", 1)` si cambia), `doubleMs = 0`, explosión. Si `lives = 0` → `onLives(0)` y `onGameOver(score)`. Si no, la nave reaparece en `x = 240` tras **1500 ms** con **2000 ms** de invulnerabilidad (parpadeo cada 100 ms); el reloj y las escuadrillas siguen.
- **Fin por tiempo:** al llegar `timeLeftMs` a 0: `onStat("time", 0)`, `score += 1000 × lives` y `onScore(score)` (si `lives > 0`), luego `onGameOver(score)`.
- **Dibujo:** abejas amarillo `#ffe600` con alas azules; mariposas rojo `#ff3355` con alas blancas; jefe verde `#39ff14` (dañado `#b04cff`); aleteo de 2 cuadros cada 250 ms y rotación según `angle` de la trayectoria. Balas del jugador blancas con punta cyan. Explosiones: 8 chispas radiales que se expanden 24 px en 400 ms.

---

## Implementation plan

1. Leer `node_modules/next/dist/docs/01-app/` según `AGENTS.md` y `lib/games/snake/engine.ts` (patrón vigente). Crear `.cover-galaga` en `app/globals.css`. Aplicar migración `add_game_galaga` con `published = false` (`mcp__supabase__apply_migration`) y registrarla en `references/production/prod-setup.md`. Verificar: `execute_sql` `select * from games where id = 'galaga'` muestra la fila con `sort_order = 7`; `npm run build`.
2. Crear `lib/games/galaga/squadrons.ts` (plantillas, Catmull-Rom, `advanceAlong`, `tierConfig`, `rollSquadron`). Verificar: `npm run lint`; `tierConfig(1)` da `spawnMs` 2400, `pathSpeed` 220, `peel` 0.10, `diveSpeed` 200, `pathFire` false; `tierConfig(8)` da `spawnMs` 1100, `pathSpeed` 325, `peel` 0.38, `diveSpeed` 305, `bulletSpeed` 330; cada plantilla `_R` es el espejo exacto de su `_L`.
3. Crear `lib/games/galaga/draw.ts`. Verificar: `npm run lint`.
4. Crear `lib/games/galaga/engine.ts` y exportar `galagaDef`. Verificar: `npm run lint` y `npm run build`.
5. Registrar `galaga` en `lib/games/registry.ts`. Verificar: `/games/galaga/jugar` carga el canvas (con `published = false` la ficha da 404; probar `/jugar`).
6. Verificación en navegador (Playwright o manual): autodisparo al mantener `Espacio`, las 6 trayectorias, descuelgues en picada, escuadrilla completa (+500 y +3 s), combo hasta ×2 o más y su caída tras 1,5 s sin derribos, jefe de 2 impactos y cápsula de disparo doble (8 s), morir por bala y por choque (invulnerabilidad), tramo 2 a los 20 s, fin por tiempo (bonus por vidas) y por vidas, pausa (botón y `P`) congelando el reloj, FIN, guardar puntaje, "JUGAR DE NUEVO", consola limpia.
7. `update games set published = true where id = 'galaga'`. Verificar: tarjeta en `/games` y home, ficha, puntaje en top 10 y pestaña en `/salon`. Borrar filas de prueba de `scores`; `get_advisors` sin advertencias nuevas.
8. Actualizar `CLAUDE.md` y `references/implemented-games.md`; `npm run lint` y `npm run build`.

---

## Acceptance criteria

- [ ] `npm run lint` y `npm run build` terminan sin errores.
- [ ] `games` contiene `galaga` con `published = true` y los metadatos del spec (`sort_order` 7); `get_advisors` sin nuevas advertencias; la migración figura en `references/production/prod-setup.md`.
- [ ] La tarjeta (con `.cover-galaga`), la ficha `/games/galaga` y el home muestran el juego desde la BD (1 jugador, teclado, tags `CONTRARRELOJ`/`NAVES`, dificultad 3, color magenta, categoría SHOOTER).
- [ ] `/games/galaga/jugar` muestra el canvas 3:4 sin desborde a 375 px y 1280 px.
- [ ] `←`/`→` y `A`/`D` mueven la nave a 300 px/s dentro de `[20, 460]`; flechas y `Espacio` no hacen scroll.
- [ ] Mantener `Espacio` o `Z` dispara una bala cada 160 ms, con máximo 5 en pantalla (10 con disparo doble); soltar detiene el fuego.
- [ ] La primera escuadrilla sale al segundo; en el tramo 1 sale una cada 2400 ms, con 5 abejas a 220 px/s, y nunca hay más de 4 escuadrillas vivas.
- [ ] Mariposas aparecen desde el tramo 2 y escuadrillas con jefe desde el tramo 3; el jefe necesita 2 impactos y suelta una cápsula que da disparo doble durante 8 s.
- [ ] Algunos enemigos se descuelgan en picada a mitad de trayectoria, persiguen la nave y disparan 1 bala; los jefes nunca se descuelgan.
- [ ] Abeja 100/200, mariposa 150/300 y jefe 300, multiplicados por el combo; el combo sube a ×2 al 5.º derribo encadenado, llega como máximo a ×5 y vuelve a ×1 tras 1500 ms sin derribos o al morir.
- [ ] Derribar los 5 de una escuadrilla suma 500 × tramo (sin multiplicador) y +3 s al TIEMPO (máximo 99); si escapa uno, no hay bonus.
- [ ] TIEMPO empieza en 90 y baja una vez por segundo; el nivel del HUD sube cada 20 s hasta 8.
- [ ] Morir baja una vida, reinicia el combo, quita el disparo doble y la nave reaparece en `x = 240` tras 1500 ms, parpadeando e invulnerable 2000 ms.
- [ ] Perder la última vida emite `onLives(0)` y luego `onGameOver`; agotar el tiempo suma 1000 por vida restante y emite `onGameOver` sin cambiar vidas; ambos abren el modal con el puntaje correcto.
- [ ] El HUD de React refleja puntaje, vidas (3 → 0), nivel (tramo), TIEMPO y COMBO; sin eventos por frame.
- [ ] Pausa (botón y `P`) congela reloj, escuadrillas, balas, cápsulas, estrellas y temporizadores; reanudar sin salto de tiempo ni disparo pegado.
- [ ] FIN y game over natural abren el modal con el puntaje correcto; teclear en el input (flechas, `A`, `D`, `Z`, espacio) no mueve ni dispara.
- [ ] Guardar inserta en `scores` con `game_id = 'galaga'`, nombre y puntaje; sin doble guardado.
- [ ] El puntaje aparece en `/games/galaga` (top 10) y en una pestaña de `/salon`, sin reiniciar el servidor.
- [ ] "JUGAR DE NUEVO" empieza limpio (puntaje 0, 3 vidas, tramo 1, TIEMPO 90, COMBO 1, sin enemigos, balas ni cápsulas, nave en `x = 240`).
- [ ] Desmontar en juego cancela rAF y listeners; sin dos loops en StrictMode.
- [ ] Asteroids, Tetris, Arkanoid, Snake y Frogger sin regresión.
- [ ] Sin errores ni warnings de hydration en `/games/galaga/jugar`.
- [ ] `CLAUDE.md` y `references/implemented-games.md` listan el nuevo juego.

---

## Decisions

- **Sí:** motor nuevo desde cero; **No:** portar código externo (no existe en `references/`).
- **Sí:** todo dibujado con primitivas Canvas 2D; **No:** sprites ni imágenes (sin carga asíncrona, el loop arranca en `create`).
- **Sí:** contrarreloj de 90 s con +3 s por escuadrilla completa: partidas cortas y comparables; premia la precisión con más tiempo. **No:** partida infinita.
- **Sí:** 3 vidas además del reloj (contexto del TODO) y bonus de 1000 por vida al acabar el tiempo, para que sobrevivir cuente.
- **Sí:** autodisparo manteniendo la tecla (ritmo alto, sin fatiga); **No:** disparo por pulsación (es la variante 01).
- **Sí:** combo ×1–×5 con ventana de 1500 ms; **No:** multiplicador sobre el bonus de escuadrilla (evita puntuaciones desbocadas).
- **Sí:** un único power-up (disparo doble 8 s) ligado al jefe; **No:** escudo o bomba (spec aparte).
- **Sí:** invulnerabilidad de 2000 ms al reaparecer (el flujo es continuo, no se espera a que se vacíe la pantalla). **No:** reaparición condicionada como en la 01.
- **Sí:** `cat` SHOOTER y color magenta (distingue de Asteroids, cyan); `sort_order` 7 para no chocar con el 6 reservado a `missile-command`.
- **Sí:** `onStat("time")` en segundos enteros (1 evento/s); **No:** décimas (10 eventos/s sin valor añadido).
- **Sí:** valores de balance (velocidades, probabilidades, puntos, tiempos) fijados aquí, ajustables solo editando el spec.
- **No:** sonido, táctil, HiDPI, skins (specs/subagentes aparte).
- **Sí:** publicar al final (`published = false` hasta verificar).
- **Sí:** leaderboard reutiliza `scores`/`submitScore`; **No:** tablas o columnas nuevas.
- **No:** tests automatizados; verificación manual/Playwright.

---

## Risks

| Risk                                                                                  | Mitigation                                                                                                                    |
| ------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| El reloj avanza durante la pausa o tras cambiar de pestaña y regala/roba tiempo.      | El reloj solo se descuenta en el `update` del loop con `dt` capado a 50 ms; pausa y blur detienen el loop o reinician `lastTime`. |
| Saturación de enemigos y balas en tramos altos (rendimiento y dificultad).            | Máximo 4 escuadrillas (20 enemigos), 10 balas enemigas y 10 propias; `spawnMs` mínimo 1100; verificar tramo 6+ en el paso 6.   |
| Bonus de escuadrilla mal contado (miembro escapado, muerto por choque, jefe).         | Cada escuadrilla lleva `alive`/`escaped`; el bonus se evalúa al eliminar el último miembro: `escaped === 0`.                    |
| Autodisparo "pegado" si se pierde el `keyup` (blur, modal, gamepad).                  | `blur` y `pause` vacían `keysDown`; el disparo depende de `keysDown`, no de `e.repeat`.                                         |
| Emitir `onStat("time")` u `onStat("combo")` por frame satura React.                   | Emitir solo cuando cambian el segundo entero y el multiplicador.                                                               |
| Trayectorias con velocidad irregular o rotación que tiembla.                          | Muestreo a polilínea y avance por longitud de arco (`advanceAlong`); `angle` del segmento actual.                              |
| Flechas, `A`/`D`, `Z` o espacio interfieren con el input del modal.                   | Ignorar `input/textarea/select`; `preventDefault` solo con juego activo y sin pausa.                                           |
| Doble loop / listeners por StrictMode.                                                | `destroy` idempotente con bandera `destroyed`; criterio de aceptación.                                                         |
| Next 16 difiere del conocimiento previo.                                              | Paso 1 consulta `node_modules/next/dist/docs/`.                                                                                |

---

## What is **not** in this spec

- Controles táctiles, gamepad virtual y móvil; HiDPI.
- Skins (classic/neon/retro).
- Sonido y música.
- Formación persistente, rayo tractor, captura y rescate.
- Power-ups adicionales (escudo, bomba, ralentizar).
- HUD nativo de texto dentro del canvas y overlays de pausa/game over.
- Selector de duración, dificultad o modos alternativos.
- Cambios de esquema Supabase o del contrato de motores.
- Tests automatizados.

Cada uno, si llega, va en su propio spec.

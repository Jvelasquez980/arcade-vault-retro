# SPEC GJ-centipede-02 — Juego real: CENTIPEDE (variante: enjambre continuo con power-ups) (motor TS nuevo + canvas en React)

> **Status:** Propuesto
> **Depends on:** SPEC 05, SPEC 06, SPEC 07
> **Date:** 2026-12-21
> **Variant:** 02 de 2 — Centipede moderno de supervivencia: ciempiés que llegan sin pausa por tiempo, ráfaga con sobrecalentamiento, combo multiplicador, power-ups (triple, perforante, escudo), hongos que vuelven a crecer y respawn sin reiniciar el campo.
> **Objective:** Crear un motor TypeScript de Centipede dibujado con primitivas, registrado en `ENGINES`, publicado en el catálogo y con leaderboard en `/games/centipede` y `/salon`.

---

## Por qué existe este spec

Variante 02 de 2 de la game jam de Centipede. Conserva el núcleo (cañón en la franja inferior, ciempiés que zigzaguea entre hongos y se parte al dispararle) pero cambia el ritmo: **no hay oleadas**; los ciempiés entran sin parar en un flujo que se acelera con el tiempo de supervivencia, y el jugador dispara **ráfagas** limitadas por un **medidor de calor**. Las bajas encadenadas suben un **combo ×1–×5** y las cabezas pueden soltar **power-ups**. Al morir el campo no se reinicia: el cañón reaparece con invulnerabilidad. Se distingue de la variante 01 (una sola bala, oleadas con transición, araña por distancia, pulga, reparación de hongos al morir): aquí el reto es **gestionar calor y combo** bajo presión continua.

**No hay código original que portar** ni assets: `references/started-games/` solo trae Asteroids, Tetris y Arkanoid, y `references/snake-assets/` es de Snake. El motor se escribe desde cero con el patrón `createX(canvas, events) → GameController` de SPEC 05/07 (referencia vigente: `lib/games/snake/engine.ts`) y se dibuja todo con formas y gradientes. No existe clase cover para este juego en `app/globals.css`; se crea `.cover-centipede`.

Decisiones fijadas por el agente (no se reabren): `id` `centipede`, título `CENTIPEDE`, `cat` `SHOOTER`, color `magenta`, `sort_order` **7** (siguiente libre; frogger = 5 y `missile-command` tiene reservado el 6 en sus specs propuestos), dificultad 4, tags `CIEMPIÉS` y `POWER-UPS`, 1 jugador, teclado. Canvas **600×600** (rejilla de **25×25 celdas de 24 px**). **3 vidas** sin vidas extra (`initialLives: 3`), **nivel** sube cada 40 s de supervivencia (`showLevel: true`), stats extra `COMBO`, `CALOR` y `POWER`. Sin sonido, sin imágenes. Sin pulga ni escorpión.

Reglas definidas por este spec: ver "Reglas del juego" en Data model. No se inventan reglas en implementación.

---

## Scope

**In:**

- Motor `lib/games/centipede/engine.ts`: sin globals de módulo; exporta `centipedeDef: GameEngineDef` con `createCentipede(canvas, events) → GameController`.
- Módulo `lib/games/centipede/rules.ts`: constantes (`COLS`, `ROWS`, `CELL`, `PLAYER_TOP_ROW`, puntos, calor, duraciones) y funciones puras `levelConfig(level) → { stepMs, spawnMs, chainLen }`, `comboMult(chainKills) → number` y `stepChain(chain, mushrooms) → chain`.
- Módulo `lib/games/centipede/draw.ts`: `drawField`, `drawMushroom`, `drawSegment`, `drawPlayer` (con escudo y parpadeo), `drawHeatBar`, `drawBullet`, `drawSpider`, `drawCapsule`, `drawBurst` con primitivas Canvas 2D. Todos los colores salen de una constante `PALETTE` del motor (facilita el spec de skins posterior).
- Entrada `centipede` en `lib/games/registry.ts`.
- Clase `.cover-centipede` en `app/globals.css`: fondo `radial-gradient(circle at 50% 80%,#2a0030,#0a0a18)`, `::before` con hongos (semicírculos radiales cyan/magenta repetidos) y `::after` con una fila ondulada de círculos magenta (el ciempiés) y un destello amarillo (power-up).
- Migración `add_game_centipede`: `insert` en `games` (`published = false`), luego `update` a `true` al verificar.
- Canvas lógico **600×600** (1:1).
- HUD de React: puntaje, **3 vidas**, **nivel** y stats extra `combo` ("COMBO", `int`), `heat` ("CALOR", `int`) y `power` ("POWER", `int`, segundos restantes).
- Sin HUD nativo de texto en el canvas; la barra de calor bajo el cañón y el icono del power-up activo junto a él son parte del escenario. Sin overlays.
- Controles: `←↑→↓` y `WASD` mueven el cañón; `Espacio` mantenido dispara en ráfaga. `P` (pausa) la maneja React.
- Leaderboard: sin cambios de código; usa `submitScore` y `scores.game_id = 'centipede'`.
- Actualizar `CLAUDE.md` (lista de motores y specs) y `references/implemented-games.md` (fila `centipede`).

**Out of scope (para specs futuras):**

- Controles táctiles / gamepad virtual (`touch` en el def; lo añade `mobile-porter`), mouse, HiDPI.
- Skins (`skins.ts`; lo añade `skin-designer`).
- Sonido y música.
- Pulga, escorpión, hongos envenenados, jefes y más tipos de power-up.
- Vidas extra, selector de dificultad o modos.
- Cambios de esquema Supabase y del contrato `GameEvents`.
- Tests automatizados (no hay runner).

---

## Data model

Fila de catálogo:

    insert into public.games
      (id, title, short, long, cat, color, cover, players_min, players_max, controls, tags, difficulty, sort_order, published)
    values
      ('centipede', 'CENTIPEDE', 'Sobrevive al enjambre de ciempiés.',
       'Mueve tu cañón con las flechas o WASD y mantén Espacio para disparar en ráfaga sin sobrecalentarlo. Los ciempiés no dejan de llegar y cada 40 segundos son más rápidos y largos. Encadena bajas para subir el combo hasta x5 y recoge power-ups de disparo triple, balas perforantes y escudo. Los hongos vuelven a crecer; tienes 3 vidas.',
       'SHOOTER', 'magenta', 'cover-centipede', 1, 1, '{keyboard}', '{CIEMPIÉS,POWER-UPS}', 4, 7, false);

Definición del motor:

    export const centipedeDef: GameEngineDef = {
      width: 600, height: 600,
      initialLives: 3,
      showLevel: true,
      stats: [
        { key: "combo", label: "COMBO", color: "magenta", format: "int" },
        { key: "heat", label: "CALOR", color: "yellow", format: "int" },
        { key: "power", label: "POWER", color: "cyan", format: "int" },
      ],
      create: createCentipede,
    };

Estado interno (dentro de `createCentipede`): `player { x, y }`, `keysDown: Set<string>`, `fireHeld`, `fireCooldown`, `heat`, `overheated`, `bullets: { x, y, vx, vy, hitsLeft }[]`, `mushrooms: Map<number, number>` (clave `row * COLS + col` → golpes 1–3), `regrowTimer`, `chains: { segs: { col, row }[], dirX: 1 | -1, dirY: 1 | -1, inZone: boolean }[]`, `stepAcc`, `spawnTimer`, `spider { x, y, vx, vy, turnMs } | null`, `spiderTimer`, `capsules: { x, y, type }[]`, `weapon: { type: "triple" | "pierce", ms } | null`, `shieldMs`, `invulnMs`, `chainKills`, `comboMs`, `elapsed`, `level`, `bursts: { x, y, age }[]`, `phase: "play" | "dying"`, `phaseMs`, `lives`, `score`, últimos valores emitidos de `combo`/`heat`/`power`, `paused`, `finished`, `lastTime`, `rafId`, `destroyed`.

Convenciones fijas (heredadas de SPEC 05):

- Eventos solo al cambiar el valor, nunca por frame: `onScore`, `onLives`, `onLevel`, `onStat("combo")`, `onStat("heat")`, `onStat("power")`. El motor guarda el último valor emitido de cada stat y solo emite si cambia. Al iniciar/reiniciar se emiten `onScore(0)`, `onLives(3)`, `onLevel(1)`, `onStat("combo", null)`, `onStat("heat", null)`, `onStat("power", null)`.
- Valores de stats: `combo` = multiplicador actual, `null` si es ×1; `heat` = `floor(heat / 10) × 10` (0–100), `null` si es 0; `power` = `ceil(weapon.ms / 1000)`, `null` sin arma activa. Así cambian como mucho unas pocas veces por segundo.
- Game over: `onLives(0)` y luego `onGameOver(score)`; el motor deja de actualizar y de reaccionar a teclas. El último frame queda en el canvas.
- Se ignoran `keydown/keyup` con target `input/textarea/select`; `preventDefault` en flechas y `Espacio` solo con el juego activo y sin pausa. Movimiento por `keysDown`; disparo por `fireHeld`.
- Pausa/blur/destroy vacían `keysDown` y `fireHeld`; al reanudar se reinicia `lastTime` y `stepAcc = 0`; `dt` capado a **50 ms**. Todos los temporizadores (`elapsed`, combo, arma, escudo, invulnerabilidad, rebrote, aparición) avanzan solo con `dt` del loop activo.
- `destroy()` idempotente y seguro en StrictMode; cancela rAF y listeners (`keydown`, `keyup`, `blur`). No hay recursos asíncronos: el loop arranca en `create`.
- Sin overlays de pausa ni game over dentro del canvas.

**Reglas del juego:**

- **Rejilla:** 25×25 celdas de 24 px. **Zona del jugador:** filas **20–24** (`y ∈ [480, 600)`).
- **Hongos:** al iniciar se colocan **50** en celdas distintas al azar en filas **2–19**. Cada uno aguanta **3** golpes (dibujo 100 %/66 %/33 %); a 0 se elimina y suma **1** punto (sin multiplicador). **Rebrote** cada **10000 ms**: cada hongo dañado recupera 1 golpe (máx. 3) y aparecen **4** hongos nuevos en celdas libres al azar de las filas 2–18, sin superar **70** hongos en total.
- **Cañón:** cuadro **20×20**; empieza en (300, 570). Se mueve **300 px/s** por eje (sin normalizar) con flechas/WASD, limitado a `x ∈ [10, 590]`, `y ∈ [490, 590]`. No se solapa con hongos (resolución por eje).
- **Ráfaga y calor:** con `Espacio` mantenido, no sobrecalentado y `fireCooldown ≤ 0`, dispara y `fireCooldown = 110 ms`. Bala 3×12 a **720 px/s** desde `(player.x, player.y − 10)`. Máximo **4** balas en pantalla (**12** con TRIPLE); si se alcanzaría el máximo no dispara. Cada disparo suma **12** de calor (una salva TRIPLE cuenta como un disparo). El calor baja **40/s** siempre. Al llegar a **100** → `overheated = true` (no dispara) hasta que baje a **30**. La barra bajo el cañón pasa de cyan a rojo y parpadea sobrecalentada.
- **Impacto de bala:** toca lo primero que solape (segmento, araña, hongo). Bala normal: desaparece. Con PERFORANTE la bala tiene `hitsLeft = 3`: cada impacto lo reduce y desaparece al llegar a 0 (un mismo objetivo solo cuenta una vez por bala).
- **Nivel:** `level = 1 + floor(elapsed / 40000)` (`elapsed` solo cuenta en `phase = "play"`); `onLevel(level)` al cambiar. `levelConfig(L)`: `stepMs = max(45, 100 − 6 × (L − 1))`, `spawnMs = max(6000, 14000 − 1000 × (L − 1))`, `chainLen = 8 + min(L − 1, 6)`.
- **Aparición de ciempiés:** el primero entra al empezar; luego uno nuevo cada `spawnMs`, y además a los **1000 ms** si no queda ningún segmento vivo (reinicia `spawnTimer`). Si los segmentos vivos más `chainLen` superan **60**, la aparición se pospone al siguiente intervalo. Entra con la cabeza en la fila 0, columna aleatoria 4–20, `dirX` aleatoria y el cuerpo en `col − dirX × i` de la fila 0 (los segmentos con columna fuera de 0–24 no se dibujan ni reciben impactos hasta entrar).
- **Movimiento del ciempiés** (`stepChain`, todos a la vez cada `stepMs` del nivel actual): la cabeza intenta `(col + dirX, row)`; si sale de columnas 0–24 o hay hongo, se mueve una fila según `dirY` e invierte `dirX`. `dirY` empieza en `+1`; en la fila **24** pasa a `−1` e `inZone = true`; con `inZone`, al llegar a la fila **20** subiendo vuelve a `+1`. El resto sigue la posición previa del segmento de delante; el movimiento vertical ignora hongos y los segmentos se atraviesan entre sí.
- **Disparo al ciempiés:** cabeza **100**, cuerpo **10**, ambos × combo. El segmento deja un hongo de 3 golpes en su celda (si está en la rejilla y vacía) y la cadena se parte: los de delante siguen; los de detrás forman cadena nueva con cabeza en el siguiente segmento, `dirX = sign(colPrevio − colCabezaNueva)` (si es 0, el `dirX` invertido de la original), mismo `dirY` e `inZone`.
- **Combo:** cada baja de segmento o araña hace `chainKills + 1` y `comboMs = 1500`. `comboMult = min(1 + floor(chainKills / 5), 5)` (×2 a las 5 bajas, ×5 a las 20). Si `comboMs` llega a 0 o el jugador muere, `chainKills = 0`. Los hongos no cuentan.
- **Power-ups:** al abatir una cabeza (de cualquier cadena), probabilidad **0.15** de soltar una cápsula 16×16 en su posición que cae a **120 px/s** y desaparece por abajo; las balas la atraviesan. Tipo uniforme entre tres. Se recoge al solapar el cuadro del cañón:
  - **TRIPLE** (8000 ms): cada disparo lanza 3 balas a −12°, 0° y +12° de la vertical.
  - **PERFORANTE** (8000 ms): balas con `hitsLeft = 3`.
  - **ESCUDO** (hasta **15000 ms** o hasta usarse): absorbe la siguiente colisión mortal; el enemigo que la provoca muere y puntúa normal, y el cañón queda **1000 ms** invulnerable.
  - TRIPLE y PERFORANTE son excluyentes: recoger una sustituye a la activa y reinicia a 8000 ms. El escudo es independiente; recoger otro reinicia sus 15000 ms. Al recoger cualquiera: **+50** puntos (sin multiplicador).
- **Araña:** como máximo 1; aparece cada **6000–9000 ms** (aleatorio, cuenta tras morir o salir la anterior). Entra por un lateral al azar con `y` aleatoria en `[440, 576]`, `vx = ±150 px/s`, `vy = ±180 px/s`; rebota entre `y = 440` y `576` e invierte `vy` cada **500–1000 ms**. Cuadro 32×20. Elimina sin puntos los hongos que solapa. Sale por el lado opuesto. Abatirla: **300** × combo.
- **Muerte:** un segmento o la araña solapa el cañón sin escudo ni invulnerabilidad. `lives − 1`, `onLives(lives)`. Si `lives = 0` → `onLives(0)` y `onGameOver(score)`. Si no, `phase = "dying"` **1200 ms** (todo congelado salvo la explosión); luego: se eliminan sin puntos los segmentos que estén en filas 20–24 (las cadenas se parten igual que con un disparo, sin dejar hongo), se eliminan araña, balas y cápsulas, combo a ×1, arma y escudo perdidos, calor 0, cañón en (300, 570) con **2000 ms** de invulnerabilidad (parpadeo a 8 Hz). El resto de ciempiés, los hongos, el nivel y `elapsed` se conservan. Si hay un hongo en la celda del cañón, se elimina sin puntos. Sin vidas extra.
- **Dibujo:** fondo `#07020f` con línea `#2a0a3a` en `y = 480`. Hongos: sombrero `#00f5ff` con borde `#ff2bd6`, pie `#0a8a99`. Ciempiés: círculos de 22 px, cabeza `#ffe600` con ojos y antenas, cuerpo `#ff2bd6` con brillo radial. Cañón `#ffffff` con núcleo `#00f5ff`; escudo: anillo `#39ff14` de 18 px de radio. Barra de calor 24×3 px bajo el cañón. Balas `#ffe600`. Araña `#ff8800`. Cápsulas: rombo con letra T/P/E (`#00f5ff`/`#ff2bd6`/`#39ff14`). Explosiones con gradiente radial blanco → `#ff2bd6`, 300 ms.

---

## Implementation plan

1. Leer `node_modules/next/dist/docs/01-app/` según `AGENTS.md` y `lib/games/snake/engine.ts` (patrón vigente). Crear `.cover-centipede` en `app/globals.css`. Aplicar migración `add_game_centipede` con `published = false` (`mcp__supabase__apply_migration`). Verificar: `execute_sql` `select * from games where id = 'centipede'` muestra la fila; `npm run build`.
2. Crear `lib/games/centipede/rules.ts`. Verificar: `npm run lint`; `levelConfig(1)` = `{ stepMs: 100, spawnMs: 14000, chainLen: 8 }`, `levelConfig(5)` = `{ stepMs: 76, spawnMs: 10000, chainLen: 12 }`, `levelConfig(12)` = `{ stepMs: 45, spawnMs: 6000, chainLen: 14 }`; `comboMult(4) = 1`, `comboMult(5) = 2`, `comboMult(40) = 5`.
3. Crear `lib/games/centipede/draw.ts`. Verificar: `npm run lint`.
4. Crear `lib/games/centipede/engine.ts` y exportar `centipedeDef`. Verificar: `npm run lint` y `npm run build`.
5. Registrar `centipede` en `lib/games/registry.ts`. Verificar: `/games/centipede/jugar` carga el canvas (con `published = false` la ficha da 404; probar `/jugar`).
6. Verificación en navegador (Playwright o manual): mover el cañón, ráfaga hasta sobrecalentar (deja de disparar hasta calor 30), hongo de 3 golpes, abatir cabeza y cuerpo (partición), combo ×2 a las 5 bajas y reinicio tras 1.5 s, recoger los tres power-ups (HUD POWER cuenta atrás, escudo absorbe un golpe), araña, rebrote a los 10 s, nivel 2 a los 40 s, morir (segmentos en la zona eliminados, campo conservado, invulnerabilidad), game over, pausa (botón y `P`), FIN, guardar puntaje, "JUGAR DE NUEVO", consola limpia.
7. `update games set published = true where id = 'centipede'`. Verificar: tarjeta en `/games` y home, ficha, puntaje en top 10 y pestaña en `/salon`. Borrar filas de prueba de `scores`; `get_advisors` sin advertencias nuevas.
8. Actualizar `CLAUDE.md` y `references/implemented-games.md`; `npm run lint` y `npm run build`.

---

## Acceptance criteria

- [ ] `npm run lint` y `npm run build` terminan sin errores.
- [ ] `games` contiene `centipede` con `published = true` y los metadatos del spec (`sort_order` 7); `get_advisors` sin nuevas advertencias.
- [ ] La tarjeta (con `.cover-centipede`), la ficha `/games/centipede` y el home muestran el juego desde la BD (1 jugador, teclado, tags `CIEMPIÉS`/`POWER-UPS`, dificultad 4, color magenta, categoría SHOOTER).
- [ ] `/games/centipede/jugar` muestra el canvas 1:1 sin desborde a 375 px y 1280 px.
- [ ] La partida empieza con 50 hongos en filas 2–19, cañón en (300, 570) y un ciempiés de 8 segmentos que avanza una celda cada 100 ms.
- [ ] Flechas y WASD mueven el cañón a 300 px/s solo dentro de `y ∈ [490, 590]` y sin atravesar hongos; flechas y `Espacio` no hacen scroll.
- [ ] Mantener `Espacio` dispara cada 110 ms con máximo 4 balas; cada disparo sube CALOR y al llegar a 100 deja de disparar hasta bajar a 30.
- [ ] Un hongo aguanta 3 balas y suma 1 punto; cada 10 s los hongos dañados recuperan un golpe y aparecen 4 nuevos (máximo 70).
- [ ] Abatir cabeza suma 100 × combo y cuerpo 10 × combo; el segmento deja un hongo y el ciempiés se parte.
- [ ] COMBO aparece en el HUD como 2 a las 5 bajas seguidas, llega a 5 como máximo y se oculta 1500 ms después de la última baja o al morir.
- [ ] Una cápsula recogida suma 50; TRIPLE dispara 3 balas en abanico, PERFORANTE atraviesa hasta 3 objetivos y POWER cuenta 8 → 1 antes de ocultarse; ESCUDO absorbe una colisión.
- [ ] Llega un ciempiés nuevo cada 14 s en el nivel 1 (o 1 s después de limpiar la pantalla) sin superar 60 segmentos vivos.
- [ ] A los 40 s de juego el nivel del HUD pasa a 2 y los ciempiés nuevos tienen 9 segmentos y paso de 94 ms.
- [ ] La araña recorre la zona inferior, come hongos y da 300 × combo.
- [ ] Morir resta una vida, congela 1200 ms, elimina los segmentos de las filas 20–24, conserva hongos, nivel y resto de ciempiés y deja el cañón 2000 ms invulnerable (parpadeando).
- [ ] Perder la 3.ª vida emite `onLives(0)` y luego `onGameOver` y abre el modal con el puntaje correcto.
- [ ] El HUD de React refleja puntaje, vidas, nivel, COMBO, CALOR (en decenas) y POWER; sin eventos por frame.
- [ ] Pausa (botón y `P`) congela ciempiés, balas, araña, cápsulas, calor, combo y todos los temporizadores; reanudar sin salto ni paso doble.
- [ ] FIN y game over natural abren el modal con el puntaje correcto; teclear en el input (flechas, WASD, espacio) no mueve el cañón ni dispara.
- [ ] Guardar inserta en `scores` con `game_id = 'centipede'`, nombre y puntaje; sin doble guardado.
- [ ] El puntaje aparece en `/games/centipede` (top 10) y en una pestaña de `/salon`, sin reiniciar el servidor.
- [ ] "JUGAR DE NUEVO" empieza limpio (puntaje 0, 3 vidas, nivel 1, 50 hongos nuevos, sin combo, calor ni power-up).
- [ ] Desmontar en juego cancela rAF y listeners; sin dos loops en StrictMode.
- [ ] Asteroids, Tetris, Arkanoid, Snake y Frogger sin regresión.
- [ ] Sin errores ni warnings de hydration en `/games/centipede/jugar`.
- [ ] `CLAUDE.md` y `references/implemented-games.md` listan el nuevo juego.

---

## Decisions

- **Sí:** motor nuevo desde cero; **No:** portar código externo (no existe en `references/`).
- **Sí:** todo dibujado con primitivas Canvas 2D; **No:** sprites ni imágenes (el loop arranca en `create`).
- **Sí:** flujo continuo de ciempiés con nivel por tiempo; **No:** oleadas con transición (es lo que distingue a la variante 01).
- **Sí:** ráfaga con calor; **No:** una sola bala ni disparo ilimitado (lo primero es la 01; lo segundo trivializa el juego).
- **Sí:** combo ×1–×5 y tres power-ups con duraciones fijas; **No:** más tipos ni mejoras permanentes (balance abierto).
- **Sí:** al morir se conserva el campo y se limpian solo los segmentos de la zona del jugador, con 2000 ms de invulnerabilidad; **No:** reiniciar la oleada ni reparar hongos.
- **Sí:** 3 vidas sin vidas extra (supervivencia pura, puntajes comparables); **No:** vida cada N puntos.
- **Sí:** stats `COMBO`, `CALOR` (en decenas) y `POWER` (segundos enteros) para que el HUD informe sin emitir por frame.
- **Sí:** araña con puntaje fijo; **No:** pulga ni escorpión (el rebrote de hongos cubre su papel).
- **Sí:** `cat` SHOOTER y color magenta (distinto de Asteroids cyan y de la variante 01 verde); `.cover-centipede` nueva.
- **Sí:** canvas 600×600 (1:1, como Snake) con celdas de 24 px, más legible con muchos objetos.
- **Sí:** valores de balance fijados en este spec, ajustables solo editándolo.
- **No:** sonido, táctil, mouse, HiDPI, skins (specs/subagentes aparte).
- **Sí:** publicar al final (`published = false` hasta verificar).
- **Sí:** leaderboard reutiliza `scores`/`submitScore`; **No:** tablas o columnas nuevas.
- **No:** tests automatizados; verificación manual/Playwright.

---

## Risks

| Risk                                                                                   | Mitigation                                                                                                              |
| -------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| Emitir CALOR, POWER o COMBO por frame satura React.                                    | Se emiten valores cuantizados (decenas, segundos enteros, multiplicador) y solo si difieren del último emitido.         |
| Demasiados segmentos y balas (TRIPLE) bajan el rendimiento.                            | Tope de 60 segmentos vivos, 12 balas y 70 hongos; colisiones por celda usando el `Map` de hongos.                       |
| Partir cadenas (por disparo o al morir) deja cadenas vacías o direcciones incoherentes. | Regla de `dirX` fijada; se descartan cadenas sin segmentos; probar en paso 6.                                           |
| El jugador queda encerrado por hongos que rebrotan.                                    | Rebrote solo en filas 2–18 (nunca en la zona del jugador); al reaparecer se elimina el hongo de su celda.               |
| La partida se alarga sin fin con buen juego y escudo.                                  | `spawnMs` y `stepMs` bajan hasta 6000/45 ms y la cadena sube a 14; escudo solo por cápsula (15 %) y dura 15 s máximo.   |
| Muerte encadenada al reaparecer sobre un ciempiés.                                     | Se eliminan los segmentos de la zona al morir y hay 2000 ms de invulnerabilidad.                                        |
| `dt` grande tras pausar o cambiar de pestaña provoca pasos múltiples o saltos de calor. | `lastTime` y `stepAcc` se reinician al reanudar y tras blur; `dt` capado a 50 ms.                                       |
| Flechas, WASD o espacio interfieren con el input del modal.                            | Ignorar `input/textarea/select`; `preventDefault` solo con juego activo y sin pausa.                                    |
| Doble loop / listeners por StrictMode.                                                 | `destroy` idempotente con bandera `destroyed`; criterio de aceptación.                                                  |
| Next 16 difiere del conocimiento previo.                                               | Paso 1 consulta `node_modules/next/dist/docs/`.                                                                         |

---

## What is **not** in this spec

- Controles táctiles, gamepad virtual, mouse y móvil; HiDPI.
- Skins (classic/neon/retro).
- Sonido y música.
- Pulga, escorpión, hongos envenenados, jefes y power-ups adicionales.
- Vidas extra, oleadas con transición, selector de dificultad o modos.
- HUD nativo de texto dentro del canvas y overlays de pausa/game over.
- Cambios de esquema Supabase o del contrato de motores.
- Tests automatizados.

Cada uno, si llega, va en su propio spec.

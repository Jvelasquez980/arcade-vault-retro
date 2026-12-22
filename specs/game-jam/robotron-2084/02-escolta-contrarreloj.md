# SPEC GJ-robotron-2084-02 — Juego real: ROBOTRON 2084 (variante: escolta contrarreloj) (motor TS nuevo + canvas en React)

> **Status:** Propuesto
> **Depends on:** SPEC 05, SPEC 06, SPEC 07
> **Date:** 2026-12-22
> **Variant:** 02 de 2 — Contrarreloj sin vidas: los humanos te siguen en fila, los entregas en un portal para ganar puntos y segundos, y cada golpe resta tiempo.
> **Objective:** Crear un motor TypeScript de Robotron 2084 (variante escolta contrarreloj) dibujado con primitivas, registrado en `ENGINES`, publicado en el catálogo y con leaderboard en `/games/robotron-2084` y `/salon`.

---

## Por qué existe este spec

Variante 02 de 2 de la game jam de Robotron 2084. Conserva la arena, los robots y la familia, pero cambia el objetivo: **rescatar es el juego y disparar es la defensa**. Los humanos recogidos forman una **fila vulnerable** detrás del jugador y solo puntúan al llegar a un **portal**. Una fila larga vale mucho más, pero frena al jugador y atrae cazadores. No hay vidas ni oleadas: un **reloj** marca la partida, las entregas suman segundos y los golpes los restan. La variante 01 es el arcade clásico (disparo independiente del movimiento, 3 vidas, oleadas que se limpian y rescate instantáneo). Aquí se juega con una mano de dirección y dos botones.

**No hay código original que portar** ni assets: `references/started-games/` solo trae Asteroids, Tetris y Arkanoid, y `references/snake-assets/` es de Snake. El motor se escribe desde cero con el patrón `createX(canvas, events) → GameController` de SPEC 05/07 (referencia: `lib/games/snake/engine.ts`).

Decisiones fijadas por el agente (no se reabren): `id` `robotron-2084`, título `ROBOTRON 2084`, `cat` `ARCADE`, color `cyan`, `sort_order` **7** (frogger = 5; 6 está reservado por los specs de `missile-command`), dificultad 3, tags `CONTRARRELOJ` y `RESCATE`, 1 jugador, teclado. Canvas **640×640** (1:1). **Sin vidas**, el **nivel** sube cada 20 s, stats extra `TIEMPO` y `FILA`. Sin sonido, sin imágenes.

Reglas definidas por este spec: ver "Reglas del juego" en Data model. No se inventan reglas en implementación.

---

## Scope

**In:**

- Motor `lib/games/robotron-2084/engine.ts`: sin globals mutables de módulo; exporta `robotronDef: GameEngineDef` con `createRobotron(canvas, events) → GameController`.
- Módulo `lib/games/robotron-2084/balance.ts`: funciones puras `levelAt(elapsedMs)`, `levelConfig(k)`, `deliveryPoints(n)`, `deliveryMs(n, k)` y constantes (`PORTALS`, radios, velocidades).
- Módulo `lib/games/robotron-2084/draw.ts`: dibujo de arena, portal, jugador, fila y robots con primitivas Canvas 2D. Todos los colores salen de una constante `PALETTE` (facilita el spec de skins).
- Entrada `"robotron-2084"` en `lib/games/registry.ts`.
- Clase `.cover-robotron-2084` en `app/globals.css`: fondo `radial-gradient(circle at 75% 30%, #003a4a, #0a0a18)`, `::before` con un portal de anillos concéntricos cyan y `::after` con una fila diagonal de cuadrados blancos y amarillos (`box-shadow` múltiple).
- Migración `add_game_robotron_2084`: `insert` en `games` (`published = false`), luego `update` a `true` al verificar.
- Canvas lógico **640×640**; arena estática en canvas offscreen por instancia y rAF detenido en pausa (técnicas de SPEC 13).
- HUD de React: puntaje, **nivel**, stats `time` ("TIEMPO", `int`, segundos) y `chain` ("FILA", `int`). Sin HUD de vidas.
- Controles: flechas o `WASD` mueven en 8 direcciones; `Espacio` mantenido dispara y **fija la puntería**; `X` lanza el pulso. `P` (pausa) la maneja React.
- Leaderboard: sin cambios de código; usa `submitScore` y `scores.game_id = 'robotron-2084'`.
- Actualizar `CLAUDE.md` (motores y specs), `references/implemented-games.md` (fila nueva) y la tabla de migraciones de `references/production/prod-setup.md`.

**Out of scope (para specs futuras):**

- Gamepad táctil (`touch` en el def; lo añade `mobile-porter`: cruz = flechas, A = `Espacio`, B = `X`), mouse, mando físico, HiDPI.
- Skins (`skins.ts`; las añade `skin-designer`).
- Sonido y música.
- Vidas, oleadas que se limpian, electrodos, esferoides y enforcers.
- Selector de dificultad o modos.
- Cambios de esquema Supabase y del contrato `GameEvents`.
- Tests automatizados (no hay runner).

---

## Data model

Fila de catálogo:

    insert into public.games
      (id, title, short, long, cat, color, cover, players_min, players_max, controls, tags, difficulty, sort_order, published)
    values
      ('robotron-2084', 'ROBOTRON 2084', 'Escolta a la familia al portal antes de que acabe el tiempo.',
       'Recoge humanos, que te seguirán en fila, y llévalos al portal para ganar puntos y segundos. Cuanto más larga la fila, más vale la entrega, pero más lento te mueves. Dispara con Espacio, que también fija la puntería, y usa X para lanzar un pulso que cuesta 5 segundos. Cada golpe resta 10 segundos: cuando el reloj llega a cero, se acabó.',
       'ARCADE', 'cyan', 'cover-robotron-2084', 1, 1, '{keyboard}', '{CONTRARRELOJ,RESCATE}', 3, 7, false);

Definición del motor:

    export const robotronDef: GameEngineDef = {
      width: 640, height: 640,
      showLevel: true,
      stats: [
        { key: "time", label: "TIEMPO", color: "yellow", format: "int" },
        { key: "chain", label: "FILA", color: "cyan", format: "int" },
      ],
      create: createRobotron,
    };

Estado interno (dentro de `createRobotron`): `clockMs`, `elapsedMs`, `level`, `score`, `player { x, y, faceX, faceY, invulnMs, fireMs, pulseMs }`, `trail: { x, y }[]`, `chain: Human[]` (índice 0 = el más cercano al jugador), `loose: Human[] { x, y, dirX, dirY, turnMs, graceMs }`, `portal` (índice en `PORTALS`), `bullets[]`, `robots[] { kind: "grunt" | "hunter", x, y }`, `hulks[] { x, y, dirX, dirY, turnMs, stunMs, cutMs }`, `warnings[] { x, y, kind, ms }`, `spawnMs`, `humanMs`, `keysDown: Set<string>` (por `e.code`), `statsDirty`, `lastTimeShown`, `paused`, `finished`, `destroyed`, `lastTime`, `rafId`, `bg`.

Convenciones fijas (heredadas de SPEC 05):

- Eventos solo al cambiar el valor, nunca por frame: `onScore`, `onLevel`, `onStat("chain", n)` y `onStat("time", s)` con `s = ceil(clockMs / 1000)`, solo cuando cambia `s`. Al iniciar/reiniciar se emiten `onScore(0)` y `onLevel(1)`.
- Los stats iniciales (`time` = 60, `chain` = 0) se emiten en el **primer frame del loop** (`statsDirty`), no dentro de `restart()`: `GamePlayer` llama a `restart()` y después vacía sus stats, así que un valor emitido de forma síncrona se perdería. Con valor 0 el HUD oculta el stat; es lo esperado.
- Game over: `onStat("time", 0)` y luego `onGameOver(score)`; el motor deja de actualizar y de reaccionar a teclas. El último frame queda en el canvas. El orden heredado `onLives(0)` → `onGameOver` no aplica: esta variante no define `initialLives` ni emite `onLives`.
- Se ignoran `keydown/keyup` con target `input/textarea/select`. `preventDefault` en flechas y `Espacio` (en `keydown` y `keyup`, para no re-pulsar un botón enfocado) solo con el juego activo y sin pausa. `X` ignora `e.repeat`.
- Pausa/blur/destroy vacían `keysDown`; al reanudar y tras blur se reinicia `lastTime`; `dt` capado a **50 ms**. Pausar cancela el rAF.
- `destroy()` idempotente y seguro en StrictMode; cancela rAF y listeners (`keydown`, `keyup`, `blur`). No hay recursos asíncronos: el loop arranca en `create`.
- Sin overlays de pausa ni game over dentro del canvas.

**Reglas del juego:**

- **Simulación:** cada frame divide `dt` en subpasos de máximo **16,67 ms**. Todos los temporizadores son tiempo de juego. Las colisiones son círculo contra círculo.
- **Arena:** centros de entidades limitados a `x ∈ [20, 620]`, `y ∈ [20, 620]`. Sin wrap.
- **Radios (px):** jugador 9, bala 3, grunt 10, cazador 9, hulk 15, humano 8, portal 26.
- **Reloj:** empieza en **60 s**, máximo **90 s**, baja en tiempo real. Al llegar a 0 termina la partida.
- **Nivel:** `k = 1 + floor(elapsedMs / 20000)`; depende del tiempo jugado, no del reloj. `levelConfig(k)`:

| Dato                       | Fórmula                          | k=1  | k=2  | k=5  | k=11 |
| -------------------------- | -------------------------------- | ---- | ---- | ---- | ---- |
| Aparición de robots (ms)   | `max(1400 − 100(k − 1), 450)`    | 1400 | 1300 | 1000 | 450  |
| Velocidad de grunt (px/s)  | `min(60 + 6(k − 1), 120)`        | 60   | 66   | 84   | 120  |
| Velocidad de cazador (px/s)| `min(90 + 6(k − 1), 150)`        | 90   | 96   | 114  | 150  |
| Probabilidad de cazador    | `min(0.08(k − 1), 0.4)`          | 0    | 0.08 | 0.32 | 0.4  |
| Segundos por humano        | `max(2 − 0.15(k − 1), 0.5)`      | 2    | 1.85 | 1.4  | 0.5  |

- **Jugador:** empieza en (320, 320) mirando a la derecha. Velocidad `190 − 8 × fila` px/s (126 con 8 humanos), diagonal normalizada. Teclas opuestas se anulan.
- **Disparo:** `Espacio` mantenido lanza una bala cada **130 ms** a **520 px/s**, máximo **8** en pantalla. La dirección es la última de movimiento y queda **fijada mientras se mantiene `Espacio`**, lo que permite retroceder disparando; al soltar, vuelve a seguir al movimiento. La bala desaparece al salir de la arena o al primer impacto, y atraviesa a los humanos.
- **Pulso (`X`):** destruye grunts y cazadores a ≤ **140 px** del jugador (con sus puntos) y aturde **2000 ms** a los hulks en ese radio. Cuesta **5 s** de reloj, recarga **3000 ms**. Con 5 s o menos en el reloj no se activa.
- **Humanos sueltos:** 4 al empezar. Cada **2500 ms** aparece uno si sueltos + fila < **8**; si no, ese turno se pierde. Nacen a ≥ **80 px** del jugador, en `[40, 600]` por eje (hasta 50 intentos; si ninguno cumple, el más lejano). Caminan a **30 px/s** y cambian de dirección cada 1500 ms. Solo los hulks matan a los sueltos.
- **Fila:** tocar un humano suelto lo añade al final. El humano `i` (desde 1) ocupa el punto a `22 × i` px sobre el recorrido del jugador (`trail`, un punto cada 2 px, se descarta lo que exceda 180 px) y va hacia ese punto a un máximo de 400 px/s. Si el recorrido es más corto, usa el punto más antiguo.
- **Corte de fila:** si un robot toca al humano `i`, ese humano muere y los de detrás quedan sueltos. El grunt o cazador que corta también muere, sin puntos; el hulk no, y no puede volver a cortar en 500 ms.
- **Humanos liberados** (por corte o por golpe): 700 ms de gracia en los que no se pueden recoger ni matar.
- **Portal:** posiciones (320, 320), (110, 110), (530, 110), (110, 530), (530, 530); empieza en (530, 110). Tocarlo con `n ≥ 1` humanos entrega toda la fila y mueve el portal a otra de las 4 posiciones restantes al azar.
- **Puntos por entrega:** `100 × n(n + 1) / 2`: 1 → 100, 3 → 600, 5 → 1500, 8 → 3600.
- **Tiempo por entrega:** `n × segundos por humano`, más **3 s** si `n ≥ 5`.
- **Robots:** aparecen en un punto aleatorio del borde tras un aviso parpadeante de **800 ms** (sin colisión); máximo **40** vivos entre grunts y cazadores, avisos incluidos. **Grunt** (50 puntos): persigue al jugador. **Cazador** (100 puntos): persigue al último humano de la fila; sin fila, al jugador.
- **Hulk:** indestructible, **50 px/s** en los 4 ejes, cambia de dirección al azar cada 1000–2000 ms; cada bala lo empuja **10 px**. Entra uno al empezar los niveles **3, 5, 7 y 9** (máximo 4), con el mismo aviso de borde.
- **Golpe:** cualquier robot que toca al jugador resta **10 s**, libera toda la fila, destruye sin puntos los grunts y cazadores a ≤ **90 px** y da **1500 ms** de invulnerabilidad (parpadeo). Durante ella, la fila sí puede ser cortada. Si el reloj llega a 0, game over.
- **Final garantizado:** entran como máximo 0,4 humanos por segundo, así que desde el nivel 2 ni la entrega perfecta compensa el reloj. Una partida ideal dura unos 5–6 minutos; una normal, 1–3.
- **Orden por subpaso:** reloj y nivel → movimiento → balas → recogida → entrega → cortes de fila → golpes al jugador. Si el reloj llega a 0, la partida termina antes de resolver la entrega.
- **Dibujo:** fondo `#05050a` con rejilla tenue `rgba(0,245,255,0.08)` y borde cyan `#00f5ff` de 4 px. Portal: tres anillos cyan giratorios. Jugador: figura blanca `#ffffff` con marca de puntería cyan a 16 px. Humanos: figuras amarillas `#f5ff00` con cabeza circular. Grunt: robot rojo `#ff4d4d`. Cazador: triángulo magenta `#ff5fa2` orientado a su objetivo. Hulk: bloque verde `#00d26a` (gris `#9aa0a6` aturdido). Pulso: anillo blanco que crece a 140 px en 250 ms. Al entregar, los puntos flotan 800 ms sobre el portal. Con 10 s o menos, el borde parpadea en rojo a 2 Hz. Explosiones: 6 partículas durante 300 ms, máximo 150 en total.

---

## Implementation plan

1. Leer `node_modules/next/dist/docs/01-app/` según `AGENTS.md`, `lib/games/snake/engine.ts` y `lib/games/frogger/engine.ts`. Crear `.cover-robotron-2084` en `app/globals.css`. Aplicar la migración `add_game_robotron_2084` con `published = false` (`mcp__supabase__apply_migration`) y registrarla en `prod-setup.md`. Verificar: `execute_sql` `select * from games where id = 'robotron-2084'` muestra la fila; `npm run build`.
2. Crear `lib/games/robotron-2084/balance.ts`. Verificar: `npm run lint`; `levelConfig` coincide con la tabla para k = 1, 2, 5 y 11; `deliveryPoints(8)` = 3600; `deliveryMs(5, 1)` = 13000.
3. Crear `lib/games/robotron-2084/draw.ts`. Verificar: `npm run lint`.
4. Crear `lib/games/robotron-2084/engine.ts` con reloj, jugador, humanos, fila y portal; exportar `robotronDef`. Verificar: `npm run lint` y `npm run build`.
5. Registrar `"robotron-2084"` en `lib/games/registry.ts`. Verificar en navegador: `/games/robotron-2084/jugar` carga, la fila sigue el recorrido y el portal paga. `getGame` filtra por `published`, así que ficha y `/jugar` dan 404 con `published = false`: poner `true` solo en dev durante los pasos 5–7 y devolverlo a `false` al terminar.
6. Añadir disparo, pulso, grunts, cazadores, hulks, cortes y golpes. Verificar en navegador: llegar al nivel 3 y comprobar cada interacción.
7. Verificación completa en navegador (Playwright o manual): agotar el reloj, pausa (botón y `P`), FIN, guardar puntaje, "JUGAR DE NUEVO", consola limpia.
8. `update games set published = true where id = 'robotron-2084'`. Verificar: tarjeta en `/games` y home, ficha, puntaje en top 10 y pestaña en `/salon`. Borrar filas de prueba de `scores`; `get_advisors` sin advertencias nuevas.
9. Actualizar `CLAUDE.md` y `references/implemented-games.md`; `npm run lint` y `npm run build`.

---

## Acceptance criteria

- [ ] `npm run lint` y `npm run build` terminan sin errores.
- [ ] `games` contiene `robotron-2084` con `published = true` y los metadatos del spec (`sort_order` 7); `get_advisors` sin nuevas advertencias.
- [ ] La tarjeta (con `.cover-robotron-2084`), la ficha `/games/robotron-2084` y el home muestran el juego desde la BD (1 jugador, teclado, tags `CONTRARRELOJ`/`RESCATE`, dificultad 3, cyan, ARCADE).
- [ ] `/games/robotron-2084/jugar` muestra el canvas 1:1 sin desborde a 375 px y 1280 px.
- [ ] Flechas y `WASD` mueven en 8 direcciones a 190 px/s sin fila y a 126 px/s con 8 humanos.
- [ ] `Espacio` mantenido dispara cada 130 ms y conserva la dirección aunque el jugador se mueva en otra; al soltarlo, la puntería vuelve a seguir al movimiento.
- [ ] Flechas y `Espacio` no hacen scroll ni activan el botón PAUSA aunque tenga el foco.
- [ ] Los humanos recogidos siguen el recorrido del jugador separados 22 px; nunca hay más de 8 entre sueltos y fila.
- [ ] Entregar 1, 3, 5 y 8 humanos suma 100, 600, 1500 y 3600 puntos; el portal cambia de sitio tras cada entrega.
- [ ] En el nivel 1, entregar 3 suma 6 s y entregar 5 suma 13 s; el reloj nunca pasa de 90.
- [ ] Un robot que toca la fila mata a ese humano y suelta a los de detrás; los liberados no se pueden recoger durante 700 ms.
- [ ] Un golpe al jugador resta 10 s, libera la fila y da 1500 ms de invulnerabilidad.
- [ ] `X` resta 5 s y destruye grunts y cazadores a ≤ 140 px; no se activa durante la recarga de 3000 ms ni con 5 s o menos.
- [ ] Grunt suma 50 y cazador 100; los cazadores aparecen desde el nivel 2 y los hulks en los niveles 3, 5, 7 y 9.
- [ ] El nivel sube cada 20 s de juego, sin contar pausas.
- [ ] Con el reloj a 0 se emite `onGameOver` una sola vez y se abre el modal con el puntaje correcto.
- [ ] El HUD de React muestra puntaje, nivel, TIEMPO y FILA (oculta con 0), sin bloque de vidas; `onStat("time")` se emite como máximo una vez por cambio de segundo.
- [ ] Pausa (botón y `P`) congela reloj y robots y detiene el rAF; reanudar sin salto ni teclas pegadas.
- [ ] FIN abre el modal con el puntaje correcto; teclear en el input (WASD, `X`, flechas, espacio) no afecta al juego.
- [ ] Guardar inserta en `scores` con `game_id = 'robotron-2084'`, nombre y puntaje; sin doble guardado.
- [ ] El puntaje aparece en `/games/robotron-2084` (top 10) y en una pestaña de `/salon`, sin reiniciar el servidor.
- [ ] "JUGAR DE NUEVO" empieza limpio (puntaje 0, nivel 1, 4 humanos, portal en (530, 110)) y TIEMPO muestra 60 desde el principio.
- [ ] Desmontar en juego cancela rAF y listeners; sin dos loops en StrictMode.
- [ ] Asteroids, Tetris, Arkanoid, Snake y Frogger sin regresión.
- [ ] Sin errores ni warnings de hydration en `/games/robotron-2084/jugar`.
- [ ] `CLAUDE.md`, `references/implemented-games.md` y `prod-setup.md` actualizados.

---

## Decisions

- **Sí:** el reloj sustituye a las vidas; un solo recurso para golpes, pulso y entregas. **No:** `initialLives`; mostraría un contador sin función.
- **Sí:** puntos crecientes por fila y jugador más lento al cargar; la decisión central es entregar ya o arriesgarse a por uno más.
- **Sí:** el tiempo por humano baja con el nivel; garantiza que la partida termina. **No:** segundos por matar robots, que permitirían jugar sin rescatar.
- **Sí:** puntería fijada con `Espacio`; permite disparar en retirada con una sola cruz de dirección. **No:** doble stick en teclado (es la variante 01).
- **Sí:** el robot que corta la fila muere; sin esto, un solo cazador la eliminaría entera en un instante.
- **Sí:** portal móvil; evita quedarse a defender un punto fijo.
- **Sí:** TIEMPO en segundos enteros; **No:** décimas, que provocarían 10 renders de React por segundo.
- **Sí:** `cat` ARCADE (el objetivo es escoltar, no destruir) y color cyan (portal); `.cover-robotron-2084` nueva.
- **Sí:** todos los valores de balance quedan fijados aquí, ajustables solo editando el spec.
- **No:** sonido, táctil, HiDPI ni skins (specs o subagentes aparte).
- **Sí:** publicar al final (`published = false` hasta verificar).
- **Sí:** leaderboard reutiliza `scores`/`submitScore`; **No:** tablas o columnas nuevas.
- **No:** tests automatizados; verificación manual/Playwright.

---

## Risks

| Risk | Mitigation |
| --- | --- |
| El objetivo no se entiende al empezar (no hay tutorial en pantalla). | `short` y `long` lo explican; portal animado visible desde el inicio y 4 humanos sueltos. |
| La fila se amontona cuando el jugador está quieto o recién arranca. | Posiciones sobre el recorrido, no sobre el tiempo; con recorrido corto se usa el punto más antiguo. |
| Robots que aparecen en el borde golpean sin aviso. | Aviso de 800 ms sin colisión; 1500 ms de invulnerabilidad tras un golpe. |
| El reloj emite eventos por frame y satura React. | `onStat("time")` solo cuando cambia `ceil(clockMs / 1000)`. |
| TIEMPO se pierde al reiniciar porque `GamePlayer` vacía los stats tras `restart()`. | Emisión inicial en el primer frame del loop (`statsDirty`); criterio de aceptación. |
| Perder el foco no pausa: el reloj sigue corriendo si la pestaña es visible. | Mismo comportamiento que los demás motores; con la pestaña oculta el navegador detiene el rAF y `dt` se capa a 50 ms. |
| Teclas pegadas tras perder el foco o pausar. | `blur` y `pause` vacían `keysDown`. |
| El id con guion y número exige comillas. | Clave `"robotron-2084"` en `ENGINES`; migración con `_`; identificadores TS `robotronDef`/`createRobotron`. |
| Doble loop o listeners por StrictMode. | `destroy` idempotente con bandera `destroyed`; criterio de aceptación. |
| Next 16 difiere del conocimiento previo. | El paso 1 consulta `node_modules/next/dist/docs/`. |

---

## What is **not** in this spec

- Controles táctiles, mouse y mando físico; HiDPI.
- Skins (classic/neon/retro).
- Sonido y música.
- Vidas, oleadas y disparo independiente del movimiento (variante 01).
- Electrodos, esferoides, enforcers, cerebros y tanques.
- Overlays de pausa o game over y tutorial dentro del canvas.
- Selector de dificultad o modos alternativos.
- Cambios de esquema Supabase o del contrato de motores.
- Tests automatizados.

Cada uno, si llega, va en su propio spec.

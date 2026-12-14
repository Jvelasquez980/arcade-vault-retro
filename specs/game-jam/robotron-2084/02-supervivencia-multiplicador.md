# SPEC GJ-robotron-2084-02 — Juego real: ROBOTRON 2084 (variante: supervivencia con multiplicador) (motor TS nuevo + canvas en React)

> **Status:** Propuesto
> **Depends on:** SPEC 05, SPEC 06, SPEC 07
> **Date:** 2026-12-14
> **Variant:** 02 de 2 — Robotron moderno de supervivencia continua: sin oleadas, enemigos que entran sin parar por portales en los bordes, 1 sola vida, bombas de área y un multiplicador que sube rescatando humanos y baja si se pierden.
> **Objective:** Crear un motor TypeScript de Robotron 2084 en modo supervivencia dibujado con primitivas, registrado en `ENGINES`, publicado en el catálogo y con leaderboard en `/games/robotron-2084` y `/salon`.

---

## Por qué existe este spec

Variante 02 de 2 de la game jam de Robotron 2084 (sugerencia de `references/game-suggestions-todo.md`: SHOOTER, WASD + disparo en 8 direcciones). Conserva el núcleo del original (mover con `WASD`, disparar en **8 direcciones** con las flechas, arena cerrada, humanos que rescatar) pero cambia la estructura: **no hay oleadas**, los enemigos entran **de forma continua** por portales en los bordes con intensidad creciente cada 30 s, la partida es de **1 sola vida**, el jugador tiene **bombas de área** limitadas y el puntaje depende de un **multiplicador** que sube al rescatar humanos y baja cuando un humano desaparece sin rescatar. Se distingue de la variante 01 (oleadas discretas, 3 vidas, Hulks indestructibles, Electrodos y bonus de rescate 1000→5000): aquí el reto es **aguantar el mayor tiempo posible** y arriesgarse a cruzar la arena para mantener el multiplicador alto, con partidas más cortas e intensas (estilo twin-stick moderno).

**No hay código original que portar** ni assets: `references/started-games/` solo trae Asteroids, Tetris y Arkanoid, y `references/snake-assets/` es de Snake. El motor se escribe desde cero con el patrón `createX(canvas, events) → GameController` de SPEC 05/07 (referencia vigente: `lib/games/snake/engine.ts` y `lib/games/frogger/engine.ts`) y se dibuja todo con formas, líneas y gradientes radiales. No existe clase cover para este juego en `app/globals.css`; se crea `.cover-robotron-2084`.

Decisiones fijadas por el agente (no se reabren): `id` `robotron-2084`, título `ROBOTRON 2084`, `cat` `SHOOTER`, color `green`, `sort_order` **7** (siguiente libre: frogger = 5 implementado y `missile-command` reserva el 6 en sus specs propuestos), dificultad 3, tags `SUPERVIVENCIA` y `MULTIPLICADOR`, 1 jugador, teclado. Canvas **600×600** (1:1). **1 vida** (`initialLives: 1`), **nivel** sube cada 30 s (`showLevel: true`), stats extra `TIEMPO`, `MULT` y `BOMBAS`. Sin sonido, sin imágenes.

Reglas definidas por este spec: ver "Reglas del juego" en Data model. No se inventan reglas en implementación.

---

## Scope

**In:**

- Motor `lib/games/robotron-2084/engine.ts`: sin globals de módulo; exporta `robotronDef: GameEngineDef` con `createRobotron(canvas, events) → GameController`.
- Módulo `lib/games/robotron-2084/balance.ts`: funciones puras (`spawnInterval(level)`, `groupSize(level)`, `gruntSpeed(level)`, `unlockedTypes(level)`, `pickType(level, rnd)`) y constantes (`ARENA`, `PLAYER_SPEED`, `BULLET_SPEED`, `FIRE_MS`, `MAX_ENEMIES`, `BOMB_RADIUS`, `MAX_MULT`, `LEVEL_MS`).
- Módulo `lib/games/robotron-2084/draw.ts`: `drawArena`, `drawPortal`, `drawPlayer`, `drawGrunt`, `drawDasher` (con línea de aviso), `drawShooter`, `drawSplitter`, `drawSpark`, `drawHuman` (con parpadeo al expirar), `drawBullet`, `drawShockwave`, `drawPopup` (texto "×N" o puntos, parte del escenario) con primitivas Canvas 2D. Todos los colores salen de una constante `PALETTE` del motor (facilita el spec de skins posterior).
- Entrada `"robotron-2084"` en `lib/games/registry.ts` (clave entre comillas).
- Clase `.cover-robotron-2084` en `app/globals.css`: fondo `radial-gradient(circle at 50% 50%, #002a14, #0a0a18)`, `::before` con un anillo verde central (onda de bomba) y `::after` con un punto cyan (jugador), cuatro arcos magenta en los bordes (portales) y tres cuadrados rojos (enemigos), con `drop-shadow` verde.
- Migración `add_game_robotron_2084`: `insert` en `games` (`published = false`), luego `update` a `true` al verificar.
- Canvas lógico **600×600**.
- HUD de React: puntaje, **1 vida**, **nivel** y stats extra `time` ("TIEMPO", `int`, segundos sobrevividos), `mult` ("MULT", `int`) y `bombs` ("BOMBAS", `int`).
- Sin HUD nativo de texto en el canvas (salvo los popups de puntos/multiplicador sobre el punto del evento, parte del escenario).
- Controles: `W`/`A`/`S`/`D` mueven; `↑`/`↓`/`←`/`→` disparan (combinaciones de dos flechas = diagonal); `Espacio` lanza una bomba. `P` (pausa) la maneja React.
- Leaderboard: sin cambios de código; usa `submitScore` y `scores.game_id = 'robotron-2084'`.
- Actualizar `CLAUDE.md` (lista de motores y specs) y `references/implemented-games.md` (fila `robotron-2084`).

**Out of scope (para specs futuras):**

- Controles táctiles / gamepad virtual (`touch` en el def; lo añade `mobile-porter`), mouse, gamepad físico, HiDPI.
- Skins (`skins.ts`; lo añade `skin-designer`).
- Sonido y música.
- Power-ups de arma (disparo triple, láser…), jefes y enemigos del arcade (Hulks, Electrodos, Brains, Tanks).
- Oleadas discretas o modo clásico (es la variante 01).
- Selector de dificultad o modos.
- Cambios de esquema Supabase y del contrato `GameEvents`.
- Tests automatizados (no hay runner).

---

## Data model

Fila de catálogo:

    insert into public.games
      (id, title, short, long, cat, color, cover, players_min, players_max, controls, tags, difficulty, sort_order, published)
    values
      ('robotron-2084', 'ROBOTRON 2084', 'Sobrevive a la invasión de robots.',
       'Muévete con WASD y dispara en ocho direcciones con las flechas mientras los robots entran sin parar por los bordes de la arena. Rescata humanos para subir el multiplicador hasta ×8, pero si dejas que desaparezcan baja. Usa Espacio para lanzar una bomba que limpia todo a tu alrededor; ganas una cada 45 segundos. Tienes una sola vida: aguanta todo lo que puedas.',
       'SHOOTER', 'green', 'cover-robotron-2084', 1, 1, '{keyboard}', '{SUPERVIVENCIA,MULTIPLICADOR}', 3, 7, false);

Definición del motor:

    export const robotronDef: GameEngineDef = {
      width: 600, height: 600,
      initialLives: 1,
      showLevel: true,
      stats: [
        { key: "time", label: "TIEMPO", color: "cyan", format: "int" },
        { key: "mult", label: "MULT", color: "green", format: "int" },
        { key: "bombs", label: "BOMBAS", color: "yellow", format: "int" },
      ],
      create: createRobotron,
    };

Estado interno (dentro de `createRobotron`): `player { x, y, faceX, faceY }`, `moveKeys: Set<string>` (`KeyW/KeyA/KeyS/KeyD`), `fireKeys: Set<string>` (flechas), `fireCooldown`, `bullets: { x, y, vx, vy }[]`, `portals: { x, y, type, count, ms }[]`, `enemies: { kind: "grunt" | "dasher" | "shooter" | "splitter", x, y, vx, vy, r, stateMs, mode, aimX, aimY }[]`, `sparks: { x, y, vx, vy, ttl }[]`, `humans: { x, y, dx, dy, turnMs, ttl }[]`, `popups: { x, y, text, ttl }[]`, `shockwave { x, y, ms } | null`, `elapsedMs`, `level`, `spawnTimer`, `humanTimer`, `nextBombAt`, `bombCooldown`, `bombs`, `mult`, `score`, `secondsShown`, `paused`, `finished`, `lastTime`, `rafId`, `destroyed`.

Convenciones fijas (heredadas de SPEC 05):

- Eventos solo al cambiar el valor, nunca por frame: `onScore`, `onLives`, `onLevel`, `onStat("time", s)`, `onStat("mult", m)`, `onStat("bombs", b)`. Al iniciar/reiniciar se emiten `onScore(0)`, `onLives(1)`, `onLevel(1)`, `onStat("time", 0)`, `onStat("mult", 1)`, `onStat("bombs", 2)`.
- `onStat("time", s)` se emite solo cuando cambia `Math.floor(elapsedMs / 1000)` (una vez por segundo). Valor 0 oculta el stat (contrato de `onStat`): esperado para TIEMPO al inicio y para BOMBAS sin bombas. MULT nunca baja de 1.
- Game over: `onLives(0)` y luego `onGameOver(score)`; el motor deja de actualizar y de reaccionar a teclas. El último frame queda en el canvas.
- Las teclas se leen por `e.code` (`KeyW`, `KeyA`, `KeyS`, `KeyD`, flechas, `Space`). Se ignoran `keydown/keyup` con target `input/textarea/select`; `preventDefault` en flechas y `Espacio` solo con el juego activo y sin pausa. La bomba ignora `e.repeat` (una por pulsación). No se filtra `e.isTrusted` (SPEC 11).
- Pausa/blur/destroy vacían `moveKeys` y `fireKeys`; al reanudar se reinicia `lastTime`; `dt` capado a **50 ms**. `blur` no emite eventos.
- `destroy()` idempotente y seguro en StrictMode; cancela rAF y listeners (`keydown`, `keyup`, `blur`). No hay recursos asíncronos: el loop arranca en `create`.
- Sin overlays de pausa, subida de nivel ni game over dentro del canvas.

**Reglas del juego:**

- **Arena:** borde de 4 px en el rectángulo `x ∈ [8, 592]`, `y ∈ [8, 592]`. Ninguna entidad sale de ese rectángulo (se recorta su posición al radio). Colisiones por círculos (distancia entre centros `≤ r1 + r2`).
- **Jugador:** radio **7 px**, empieza en el centro (300, 300). Velocidad **170 px/s**; diagonal normalizada. **Invulnerable los primeros 1500 ms** de la partida (parpadea).
- **Disparo:** mientras haya flechas en `fireKeys`, la dirección es la suma de los vectores de las flechas pulsadas (opuestas se anulan; si el resultado es (0, 0) no se dispara), normalizada → 8 direcciones. Cadencia **1 bala cada 90 ms**, máximo **8** balas en pantalla. Bala: segmento de 10 px a **700 px/s**, desaparece al salir de la arena o al impactar un enemigo o chispa.
- **Nivel:** `level = 1 + floor(elapsedMs / 30000)` (`LEVEL_MS`); al subir, `onLevel(level)` y **+100 × level** puntos (sin multiplicador).
- **Supervivencia:** +**10** puntos por cada segundo completo sobrevivido (sin multiplicador), sumados cuando cambia `floor(elapsedMs / 1000)`.
- **Portales y aparición:** cada `spawnInterval(L) = max(350, 1400 − 100 × (L − 1))` ms se abre un portal en un punto aleatorio de uno de los 4 bordes (a 20 px del borde, a ≥ 160 px del jugador; hasta 10 intentos, si no, el borde más lejano). El portal se ve como un anillo que crece durante **600 ms** (inofensivo) y luego suelta `groupSize(L) = min(1 + floor((L − 1) / 2), 4)` enemigos del mismo tipo `pickType(L)`, separados 14 px. La primera apertura ocurre 800 ms tras empezar. Si hay **80** enemigos vivos (`MAX_ENEMIES`), el portal se omite.
- **Tipos y pesos** (`pickType`, aleatorio ponderado entre los desbloqueados): Grunt peso 6 (siempre), Dasher peso 2 (desde L ≥ 2), Shooter peso 1 (desde L ≥ 3), Splitter peso 2 (desde L ≥ 4).
- **Grunt** (cuadrado rojo, radio **7 px**): persigue al jugador en línea recta cada frame a `gruntSpeed(L) = min(60 + 5 × (L − 1), 110)` px/s. Base **50** puntos.
- **Dasher** (triángulo naranja, radio **8 px**): deriva hacia el jugador a 20 px/s; cada **2500 ms** fija la dirección hacia el jugador, avisa **500 ms** con una línea discontinua de 120 px en esa dirección y luego embiste a **320 px/s** durante **600 ms** en línea recta (rebota en el borde). Base **100** puntos.
- **Shooter** (hexágono azul, radio **9 px**): a más de 220 px del jugador se acerca a 60 px/s; a menos de 160 px se aleja a 60 px/s; entre ambos se mueve perpendicular al jugador a 60 px/s (sentido aleatorio al nacer). Cada **2000 ms** dispara una chispa dirigida al jugador a **160 px/s** que vive **3000 ms**. Base **150** puntos. Una chispa destruida por bala da **10** puntos (sin multiplicador).
- **Splitter** (círculo violeta, radio **12 px**): persigue al jugador a 40 px/s. Al recibir una bala se divide en **2 Grunts** colocados a ±12 px en perpendicular a la bala. Base **75** puntos.
- **Puntos por enemigo:** base × `mult`, con popup del valor 600 ms.
- **Humanos** (figura rosa, radio **6 px**): aparece uno cada **7000 ms** (el primero a los 3000 ms) en un punto aleatorio a ≥ 120 px del jugador y del borde; máximo **2** a la vez (si hay 2, ese turno se omite). Deambulan a **25 px/s** cambiando de dirección cada 1000–3000 ms. Viven **10000 ms** (parpadean los últimos 3000 ms). Los enemigos no los dañan.
  - **Rescate** (el jugador los toca): **+500 × mult** puntos (con el `mult` previo al rescate) y luego `mult = min(mult + 1, 8)`, `onStat("mult")`, popup "×N".
  - **Expiración** sin rescatar: `mult = max(mult − 1, 1)`, `onStat("mult")`, popup "−1".
- **Bombas:** empieza con **2**. `Espacio` con `bombs > 0` y `bombCooldown = 0`: `bombs − 1`, `onStat("bombs")`, onda expansiva de radio 0 → **200 px** en 400 ms centrada en el jugador; destruye al instante todos los enemigos, chispas y portales en apertura cuyo centro esté a ≤ 200 px (los Splitters mueren sin dividirse). Cada enemigo destruido así da su base **sin multiplicador**. `bombCooldown` **1000 ms**. Se gana **1 bomba cada 45 s** de partida (`nextBombAt` 45000, 90000, …), máximo **5**.
- **Muerte (1 vida):** tocar cualquier enemigo o chispa fuera de la invulnerabilidad inicial → `onLives(0)` y `onGameOver(score)` inmediatamente.
- **Dibujo:** fondo `#05050f` con rejilla `#0f1f18` cada 40 px; borde de arena `#00ff88` de 4 px con brillo (`shadowBlur` 8). Jugador: figura cyan `#00f5ff` con cabeza blanca. Portales: anillo `#ff2bd6`. Grunt `#ff3355`, Dasher `#ff8a00` (línea de aviso `#ff8a00` discontinua), Shooter `#3b82ff`, Splitter `#a855f7`. Chispas `#ffffff`. Balas `#ffe600`. Humanos `#ff9ad5`. Onda de bomba: anillo con gradiente radial `#00ff88` → transparente. Popups: `bold 12px monospace`, `#00ff88` para multiplicador y `#ffe600` para puntos.

---

## Implementation plan

1. Leer `node_modules/next/dist/docs/01-app/` según `AGENTS.md` y `lib/games/snake/engine.ts` / `lib/games/frogger/engine.ts` (patrón vigente). Crear `.cover-robotron-2084` en `app/globals.css`. Aplicar migración `add_game_robotron_2084` con `published = false` (`mcp__supabase__apply_migration`) y registrarla en la tabla de `references/production/prod-setup.md`. Verificar: `execute_sql` `select * from games where id = 'robotron-2084'` muestra la fila con `sort_order = 7`; `npm run build`.
2. Crear `lib/games/robotron-2084/balance.ts`. Verificar: `npm run lint`; `spawnInterval(1) = 1400`, `spawnInterval(12) = 350`; `groupSize(1) = 1`, `groupSize(3) = 2`, `groupSize(9) = 4`; `gruntSpeed(1) = 60`, `gruntSpeed(11) = 110`; `unlockedTypes(1)` solo Grunt y `unlockedTypes(4)` los 4.
3. Crear `lib/games/robotron-2084/draw.ts`. Verificar: `npm run lint`.
4. Crear `lib/games/robotron-2084/engine.ts` y exportar `robotronDef`. Verificar: `npm run lint` y `npm run build`.
5. Registrar `"robotron-2084"` en `lib/games/registry.ts`. Verificar: `/games/robotron-2084/jugar` carga el canvas (con `published = false` la ficha da 404; probar `/jugar`).
6. Verificación en navegador (Playwright o manual): moverse con `WASD`, disparar en las 8 direcciones, portales con aviso de 600 ms, Grunts desde el inicio, Dasher en nivel 2 (línea de aviso y embestida), Shooter y chispas en nivel 3, Splitter que se divide en nivel 4, rescatar humanos (MULT sube hasta 8), dejar expirar uno (MULT baja), bomba con `Espacio` (BOMBAS baja, onda de 200 px, cooldown), bomba ganada a los 45 s, TIEMPO sube 1/s, morir al primer contacto, pausa (botón y `P`), FIN, guardar puntaje, "JUGAR DE NUEVO", consola limpia.
7. `update games set published = true where id = 'robotron-2084'`. Verificar: tarjeta en `/games` y home, ficha, puntaje en top 10 y pestaña en `/salon`. Borrar filas de prueba de `scores`; `get_advisors` sin advertencias nuevas.
8. Actualizar `CLAUDE.md` y `references/implemented-games.md`; `npm run lint` y `npm run build`.

---

## Acceptance criteria

- [ ] `npm run lint` y `npm run build` terminan sin errores.
- [ ] `games` contiene `robotron-2084` con `published = true` y los metadatos del spec (`sort_order` 7); `get_advisors` sin nuevas advertencias.
- [ ] La tarjeta (con `.cover-robotron-2084`), la ficha `/games/robotron-2084` y el home muestran el juego desde la BD (1 jugador, teclado, tags `SUPERVIVENCIA`/`MULTIPLICADOR`, dificultad 3, color verde, categoría SHOOTER).
- [ ] `/games/robotron-2084/jugar` muestra el canvas 1:1 sin desborde a 375 px y 1280 px.
- [ ] `WASD` mueve al jugador a 170 px/s, también en diagonal (normalizado), sin salir de la arena; flechas y `Espacio` no hacen scroll.
- [ ] Las flechas disparan en 8 direcciones (dos flechas = diagonal; opuestas no disparan) a 1 bala cada 90 ms, máximo 8 balas a 700 px/s; moverse y disparar en direcciones distintas a la vez funciona.
- [ ] Los portales se abren en los bordes a ≥ 160 px del jugador, avisan 600 ms y sueltan el grupo; en nivel 1 cada 1400 ms con 1 Grunt; nunca hay más de 80 enemigos vivos.
- [ ] Dasher aparece desde nivel 2 (aviso de 500 ms y embestida a 320 px/s durante 600 ms); Shooter desde nivel 3 (mantiene 160–220 px y dispara cada 2000 ms); Splitter desde nivel 4 (se divide en 2 Grunts al recibir una bala).
- [ ] Matar Grunt/Dasher/Shooter/Splitter suma 50/100/150/75 × MULT; chispa destruida suma 10.
- [ ] Cada segundo sobrevivido suma 10 puntos y TIEMPO sube 1; a los 30 s el nivel pasa a 2 y suma 200 puntos.
- [ ] Rescatar un humano suma 500 × MULT y sube MULT en 1 (máximo 8); un humano no rescatado en 10 s desaparece y MULT baja en 1 (mínimo 1).
- [ ] `Espacio` con bombas lanza la onda de 200 px que destruye enemigos, chispas y portales en ese radio (puntos sin multiplicador), baja BOMBAS y respeta 1000 ms de cooldown; mantener `Espacio` no lanza varias.
- [ ] Se gana 1 bomba a los 45 s, 90 s, … sin pasar de 5.
- [ ] Durante los primeros 1500 ms el jugador no muere; después, el primer contacto con un enemigo o chispa emite `onLives(0)` y luego `onGameOver` y abre el modal con el puntaje correcto.
- [ ] El HUD de React refleja puntaje, vida, nivel, TIEMPO, MULT y BOMBAS; sin eventos por frame (TIEMPO una vez por segundo).
- [ ] Pausa (botón y `P`) congela jugador, enemigos, portales, humanos (y su caducidad), chispas, TIEMPO, nivel y aparición; reanudar sin salto de tiempo ni movimiento o disparo residual.
- [ ] FIN y game over natural abren el modal con el puntaje correcto; teclear en el input (letras `WASD`, flechas, espacio) no mueve, dispara ni lanza bombas.
- [ ] Guardar inserta en `scores` con `game_id = 'robotron-2084'`, nombre y puntaje; sin doble guardado.
- [ ] El puntaje aparece en `/games/robotron-2084` (top 10) y en una pestaña de `/salon`, sin reiniciar el servidor.
- [ ] "JUGAR DE NUEVO" empieza limpio (puntaje 0, 1 vida, nivel 1, TIEMPO 0, MULT 1, BOMBAS 2, jugador en (300, 300), sin enemigos, portales, humanos ni chispas).
- [ ] Desmontar en juego cancela rAF y listeners; sin dos loops en StrictMode.
- [ ] Asteroids, Tetris, Arkanoid, Snake y Frogger sin regresión.
- [ ] Sin errores ni warnings de hydration en `/games/robotron-2084/jugar`.
- [ ] `CLAUDE.md` y `references/implemented-games.md` listan el nuevo juego.

---

## Decisions

- **Sí:** motor nuevo desde cero con estructura de supervivencia continua; **No:** portar código externo (no existe en `references/`).
- **Sí:** todo dibujado con primitivas Canvas 2D; **No:** sprites ni imágenes (sin carga asíncrona, el loop arranca en `create`).
- **Sí:** `WASD` mueve y flechas disparan (doble stick en teclado, como el original); **Sí:** `Espacio` para bomba (se pulsa con el pulgar de la mano de `WASD` sin soltar el disparo).
- **Sí:** lectura por `e.code`; **No:** `e.key` (Bloq Mayús y layouts AZERTY rompen `WASD`).
- **Sí:** 1 vida con 1500 ms de invulnerabilidad inicial y bombas como colchón; **No:** varias vidas (eso es la variante 01; aquí la tensión es una sola partida continua).
- **Sí:** portales con aviso de 600 ms; **No:** enemigos que aparecen de golpe (muertes injustas sin vidas de reserva).
- **Sí:** multiplicador ligado a humanos (sube al rescatar, baja al expirar); **No:** bonus fijo creciente del arcade (variante 01).
- **Sí:** cuatro tipos de enemigo nuevos (Grunt, Dasher, Shooter, Splitter) desbloqueados por nivel; **No:** Hulks ni Electrodos (bloquean una arena que se llena sin fin).
- **Sí:** puntos por tiempo y por subir de nivel sin multiplicador, para que aguantar siempre puntúe.
- **Sí:** stats `TIEMPO`, `MULT` y `BOMBAS`; reflejan las tres decisiones de la variante.
- **Sí:** valores de balance (intervalos, pesos, velocidades, puntos, bombas) fijados en este spec, ajustables solo editándolo.
- **Sí:** `cat` SHOOTER y color verde (distingue de Asteroids, cyan); **Sí:** `.cover-robotron-2084` nueva.
- **Sí:** canvas 600×600 (1:1, arena simétrica para los portales de los 4 bordes).
- **No:** sonido, táctil, mouse, HiDPI, skins (specs/subagentes aparte).
- **Sí:** publicar al final (`published = false` hasta verificar).
- **Sí:** leaderboard reutiliza `scores`/`submitScore`; **No:** tablas o columnas nuevas.
- **No:** tests automatizados; verificación manual/Playwright.

---

## Risks

| Risk                                                                                       | Mitigation                                                                                                                   |
| ------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------- |
| Con 80 enemigos, 8 balas y chispas las colisiones y el dibujo bajan el rendimiento.         | Tope `MAX_ENEMIES` = 80; colisiones O(n·m) con m ≤ 8 balas; eliminar con `filter` una vez por frame; sin `shadowBlur` por entidad (solo en el borde). |
| La aparición continua se vuelve imposible en niveles altos y las partidas son siempre iguales. | Intervalo con suelo de 350 ms y grupo máx. 4; bombas cada 45 s; verificar en paso 6 que nivel 4–5 (2–2.5 min) es jugable.   |
| Ghosting de teclado con `WASD` + 2 flechas + `Espacio`.                                     | Las diagonales de disparo y la bomba no se necesitan a la vez; limitación de hardware documentada, sin workaround.            |
| Emitir `onStat("time")` u `onScore` por frame satura React.                                 | TIEMPO solo al cambiar el segundo entero; puntaje solo al sumar; MULT y BOMBAS solo al cambiar.                             |
| `dt` grande tras pausar o cambiar de pestaña lanza varios portales o caduca humanos de golpe. | `lastTime` se reinicia al reanudar y tras blur; `dt` capado a 50 ms; los temporizadores avanzan con el `dt` capado.         |
| `WASD`, flechas o `Espacio` interfieren con el input del modal de puntaje.                  | Ignorar `input/textarea/select`; `preventDefault` solo con juego activo y sin pausa.                                         |
| Tecla "pegada" (movimiento o disparo continuo) tras perder el foco.                         | `blur` y `pause` vacían `moveKeys` y `fireKeys`.                                                                             |
| Doble loop / listeners por StrictMode.                                                      | `destroy` idempotente con bandera `destroyed`; criterio de aceptación.                                                       |
| El id con guion y dígitos requiere comillas y nombres coherentes.                           | Clave `"robotron-2084"` entre comillas; carpeta `lib/games/robotron-2084/`; migración `add_game_robotron_2084`.              |
| Next 16 difiere del conocimiento previo.                                                    | Paso 1 consulta `node_modules/next/dist/docs/`.                                                                              |

---

## What is **not** in this spec

- Controles táctiles, gamepad virtual, gamepad físico, mouse y móvil; HiDPI.
- Skins (classic/neon/retro).
- Sonido y música.
- Power-ups de arma, jefes y enemigos del arcade (Hulks, Electrodos, Brains, Tanks).
- Oleadas discretas o modo clásico.
- HUD nativo de texto dentro del canvas y overlays de pausa/nivel/game over.
- Selector de dificultad o modos alternativos.
- Cambios de esquema Supabase o del contrato de motores.
- Tests automatizados.

Cada uno, si llega, va en su propio spec.

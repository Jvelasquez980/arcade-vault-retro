# SPEC GJ-sokoban-01 — Juego real: SOKOBAN (variante: almacén clásico) (motor TS nuevo + canvas en React)

> **Status:** Propuesto
> **Depends on:** SPEC 05, SPEC 06, SPEC 07
> **Date:** 2026-12-04
> **Variant:** 01 de 2: Sokoban clásico fiel, con 10 niveles fijos diseñados a mano y verificados, deshacer ilimitado, 3 vidas, límite de tiempo por nivel y bonus por acercarse al mínimo de movimientos.
> **Objective:** Crear un motor TypeScript de Sokoban dibujado con primitivas, registrado en `ENGINES`, publicado en el catálogo y con leaderboard en `/games/sokoban` y `/salon`.

---

## Por qué existe este spec

Variante 01 de 2 de la game jam de Sokoban. Recrea el puzzle clásico: el almacenista empuja cajas (nunca tira de ellas) hasta colocarlas todas sobre las metas. Hay **10 niveles fijos** escritos en este spec en formato XSB, todos con solución comprobada por búsqueda exhaustiva (BFS) y con su **mínimo de movimientos (par)** fijado aquí. El reto es pensar: se puede **deshacer** sin límite y la puntuación premia acercarse al par. Se distingue de la variante 02 (contrarreloj con almacenes generados al azar, reloj global, sin deshacer y con auto-repetición de tecla): aquí los niveles son siempre los mismos, todos los jugadores compiten sobre el mismo recorrido y el tiempo es un límite por nivel, no el eje del juego.

**No hay código original que portar** ni assets: `references/started-games/` solo trae Asteroids, Tetris y Arkanoid, y `references/snake-assets/` es de Snake. El motor se escribe desde cero con el patrón `createX(canvas, events) → GameController` de SPEC 05/07 (referencia vigente: `lib/games/snake/engine.ts`) y se dibuja todo con rectángulos, líneas y gradientes. No existe clase cover para este juego en `app/globals.css`; se crea `.cover-sokoban`.

Decisiones fijadas por el agente (no se reabren): `id` `sokoban`, título `SOKOBAN`, `cat` `PUZZLE`, color `yellow`, `sort_order` **7** (siguiente libre: frogger = 5 está implementado y el 6 lo reservan los specs propuestos de `missile-command`), dificultad 3, tags `CLÁSICO` y `LÓGICA`, 1 jugador, teclado. Canvas **640×480** (4:3), celda **48 px**, tablero máximo 13×10 celdas centrado. **3 vidas** (`initialLives: 3`), **nivel** visible (`showLevel: true`), stats extra `MOVIMIENTOS` y `TIEMPO`. Un paso por pulsación (se ignora `e.repeat`). Sin sonido, sin imágenes.

Reglas definidas por este spec: ver "Reglas del juego" y "Niveles" en Data model. No se inventan reglas ni niveles en implementación.

---

## Scope

**In:**

- Motor `lib/games/sokoban/engine.ts`: sin globals de módulo; exporta `sokobanDef: GameEngineDef` con `createSokoban(canvas, events) → GameController`.
- Módulo `lib/games/sokoban/levels.ts`: los 10 niveles literales de este spec (`LEVELS: { map: string[]; par: number; time: number }[]`) y `parseLevel(map) → { cols, rows, walls, goals, boxes, player, exterior }` (función pura, sin estado de módulo mutable).
- Módulo `lib/games/sokoban/draw.ts`: `drawFloor`, `drawWall`, `drawGoal`, `drawBox` (con estado "en meta"), `drawPlayer` (orientado según la última dirección) con primitivas Canvas 2D. Todos los colores salen de una constante `PALETTE` del motor (facilita el spec de skins posterior).
- Entrada `sokoban` en `lib/games/registry.ts`.
- Clase `.cover-sokoban` en `app/globals.css`: fondo `linear-gradient(180deg,#1a1400,#0a0a18)`, `::after` con una caja amarilla (cuadrado 28 % con borde `#ffd23f` y aspa interior mediante `linear-gradient`) y `::before` con un rombo-meta amarillo tenue desplazado a su derecha.
- Migración `add_game_sokoban`: `insert` en `games` (`published = false`), luego `update` a `true` al verificar. Registrar la migración en la tabla de `references/production/prod-setup.md`.
- Canvas lógico **640×480**.
- HUD de React: puntaje, **3 vidas**, **nivel** (1–10) y stats extra `moves` ("MOVIMIENTOS", `int`) y `time` ("TIEMPO", `int`, segundos restantes del nivel).
- Sin HUD nativo de texto en el canvas; sin overlays de transición.
- Controles: `←↑→↓` y `WASD` mueven al almacenista; `U` o `Z` deshacen; `R` reinicia el nivel (cuesta 1 vida). `P` (pausa) la maneja React.
- Leaderboard: sin cambios de código; usa `submitScore` y `scores.game_id = 'sokoban'`.
- Actualizar `CLAUDE.md` (lista de motores y specs) y `references/implemented-games.md` (fila `sokoban`).

**Out of scope (para specs futuras):**

- Controles táctiles / gamepad virtual (`touch` en el def; lo añade `mobile-porter`), mouse/clic para moverse, HiDPI.
- Skins (`skins.ts`; lo añade `skin-designer`).
- Sonido y música.
- Editor de niveles, niveles importados, selector de nivel, guardar progreso entre sesiones.
- Detección automática de bloqueos (deadlocks).
- Animación interpolada entre celdas.
- Cambios de esquema Supabase y del contrato `GameEvents`.
- Tests automatizados (no hay runner).

---

## Data model

Fila de catálogo:

    insert into public.games
      (id, title, short, long, cat, color, cover, players_min, players_max, controls, tags, difficulty, sort_order, published)
    values
      ('sokoban', 'SOKOBAN', 'Empuja las cajas hasta su sitio.',
       'Mueve al almacenista con las flechas o WASD y empuja cada caja hasta una meta: solo puedes empujar, nunca tirar, y nunca dos cajas a la vez. Diez almacenes de dificultad creciente, cada uno con su tiempo límite. Deshaz con U o Z; reiniciar con R o agotar el tiempo cuesta una vida. Cuantos menos movimientos uses, más puntos.',
       'PUZZLE', 'yellow', 'cover-sokoban', 1, 1, '{keyboard}', '{CLÁSICO,LÓGICA}', 3, 7, false);

Definición del motor:

    export const sokobanDef: GameEngineDef = {
      width: 640, height: 480,
      initialLives: 3,
      showLevel: true,
      stats: [
        { key: "moves", label: "MOVIMIENTOS", format: "int" },
        { key: "time", label: "TIEMPO", color: "yellow", format: "int" },
      ],
      create: createSokoban,
    };

Estado interno (dentro de `createSokoban`): `levelIndex` (0–9), `cols`, `rows`, `walls: Set<number>`, `goals: Set<number>`, `boxes: Set<number>` (índice `y * cols + x`), `exterior: Set<number>`, `player {x,y}`, `facing`, `history: { player, movedBox: [from, to] | null }[]` (máx. 500), `moves`, `timeLeftMs`, `lastSecShown`, `lives`, `score`, `transitionMs` (pausa breve tras resolver), `paused`, `finished`, `lastTime`, `rafId`, `destroyed`.

Convenciones fijas (heredadas de SPEC 05):

- Eventos solo al cambiar el valor, nunca por frame: `onScore`, `onLives`, `onLevel`, `onStat("moves", n)`, `onStat("time", s)` (se emite solo cuando cambia `Math.ceil(timeLeftMs / 1000)`). Al iniciar/reiniciar se emiten `onScore(0)`, `onLives(3)`, `onLevel(1)`, `onStat("moves", 0)`, `onStat("time", 69)`.
- Game over: `onLives(0)` y luego `onGameOver(score)`; el motor deja de actualizar y de reaccionar a teclas. El último frame queda en el canvas.
- Victoria (nivel 10 resuelto): se suma el bonus final y `onGameOver(score)` sin cambiar vidas; mismo comportamiento de parada.
- Se ignoran `keydown` con target `input/textarea/select`; `preventDefault` en flechas solo con el juego activo y sin pausa. Se ignoran eventos con `e.repeat === true` (un paso por pulsación). **No** se filtra `e.isTrusted`.
- Pausa/blur/destroy congelan el reloj; al reanudar se reinicia `lastTime`; `dt` capado a **50 ms**.
- `destroy()` idempotente y seguro en StrictMode; cancela rAF y listeners (`keydown`, `blur`).
- Sin overlays de pausa, transición ni game over dentro del canvas.

### Niveles

Formato XSB: `#` muro, `-` suelo, `.` meta, `$` caja, `*` caja sobre meta, `@` jugador, `+` jugador sobre meta. Las filas se rellenan con `-` hasta el ancho máximo del nivel. Las celdas de suelo alcanzables desde el borde exterior del rectángulo sin cruzar muros son **exterior** (no se dibujan ni son transitables). El nivel se centra en el canvas: `offsetX = (640 − cols·48) / 2`, `offsetY = (480 − rows·48) / 2`. `par` = mínimo de movimientos comprobado por BFS; `time` = `60 + 3·par` segundos.

    Nivel 1 (1 caja, par 3, 69 s)      Nivel 2 (2 cajas, par 9, 87 s)
    #######                            ######
    #@-$-.#                            #-.--#
    #######                            #-$$-#
                                       #@-.-#
                                       ######

    Nivel 3 (3 cajas, par 12, 96 s)    Nivel 4 (2 cajas, par 16, 108 s)
    ######                             -#####
    #-.@-#                             -#@--#
    #-$$-#                             -#-$-#
    ##-#-#                             ##-#-##
    #.-$-#                             #.-$--#
    #-##.#                             #.----#
    #----#                             #######
    ######

    Nivel 5 (3 cajas, par 22, 126 s)   Nivel 6 (2 cajas, par 23, 129 s)
    ########                           --#####
    #--#-@-#                           ###---#
    #---$.$#                           #-$-.$#
    #-##-#-#                           #-#-#-#
    #------#                           #-----###
    #-#--#-#                           ###-#@--#
    #.$---.#                           --#---.-#
    ########                           --#######

    Nivel 7 (3 cajas, par 25, 135 s)   Nivel 8 (4 cajas, par 30, 150 s)
    -#######                           #########
    -#-----#                           #--.#---#
    ##-#-#-#                           #-.-----#
    #------#                           #-#-#-#-#
    #-#-##-#                           #-------#
    #-$.--$##                          #-#-#-#-#
    ###*#--+#                          #@$$$.*-#
    --#-----#                          #---#---#
    --#######                          #########

    Nivel 9 (4 cajas, par 33, 159 s)   Nivel 10 (4 cajas, par 45, 195 s)
    #######                            ##########
    #.---.#                            #----#---#
    #-$#$-#                            #-##.--#-#
    #--@--#                            #--$.#--@#
    #-$#$-#                            ##-#-$-#-#
    #.---.#                            #--$-#---#
    #######                            #-#$-#.#-#
                                       #-.------#
                                       ##########

En `levels.ts` cada mapa se escribe como `string[]` (una fila por elemento) copiado literalmente de esta sección.

### Reglas del juego

- **Movimiento:** cada `keydown` de dirección intenta un paso. Si la celda destino es muro, no pasa nada (no cuenta movimiento). Si es caja y la celda siguiente en la misma dirección es suelo o meta libre, la caja se empuja y el jugador avanza. Si detrás de la caja hay muro u otra caja, no pasa nada. Nunca se tira de una caja. Cada paso válido suma **1** a `moves` y se guarda en `history`.
- **Deshacer (`U` o `Z`):** revierte el último paso de `history` (posición del jugador y, si hubo, la caja empujada). Ilimitado dentro del nivel (historial máx. 500; al llenarse se descarta el más antiguo). Cada deshacer **suma 1** a `moves` (no los resta). Sin historial no hace nada.
- **Nivel resuelto:** todas las cajas están sobre metas tras un paso. El reloj se detiene, se suman puntos, se espera **600 ms** (`transitionMs`, sin input) y se carga el siguiente nivel con `moves = 0`, historial vacío y reloj nuevo; se emite `onLevel(n)`.
- **Puntos al resolver el nivel n (1–10):** `100·n` + `2·floor(segundos restantes)` + `10·max(0, 2·par − moves)`. Ejemplo: nivel 1 resuelto en 3 movimientos con 65 s restantes → 100 + 130 + 30 = **260**.
- **Tiempo:** cada nivel arranca con su `time` (69…195 s). Si llega a 0: se pierde **1 vida** y el nivel se reinicia a su estado inicial con el tiempo completo (si quedan vidas).
- **Reinicio voluntario (`R`):** pierde **1 vida** y reinicia el nivel actual a su estado inicial con tiempo completo. Con 1 vida, `R` termina la partida.
- **Vidas:** 3, sin vidas extra. A 0 → game over.
- **Victoria:** al resolver el nivel 10 se suma además **500 por vida restante** y termina la partida (`onGameOver`).
- **Dibujo:** fondo `#0a0a18`; suelo `#14142a` con borde `#1e1e3a` de 1 px; muro `#3a2a5a` con dos líneas horizontales `#24183c` simulando ladrillo; meta = rombo de 14 px con trazo `#ffd23f` de 2 px; caja = cuadrado de 40 px `#c8901a` con borde `#7a5208` y aspa; caja en meta = mismo cuadrado con borde `#39ff14` de 3 px; jugador = círculo cian `#00f0ff` de radio 16 con dos ojos desplazados hacia `facing`. El exterior no se dibuja.

---

## Implementation plan

1. Leer `node_modules/next/dist/docs/01-app/` según `AGENTS.md` y `lib/games/snake/engine.ts` (patrón vigente). Aplicar la migración `add_game_sokoban` con `published = false` (`mcp__supabase__apply_migration`) y registrarla en `references/production/prod-setup.md`. Verificar: `execute_sql` muestra la fila con `sort_order` 7.
2. Añadir `.cover-sokoban` en `app/globals.css`. Verificar: `npm run build`.
3. Crear `lib/games/sokoban/levels.ts` con los 10 mapas literales, `par`, `time` y `parseLevel`. Verificar: `npm run lint`; cada nivel tiene tantas cajas como metas y exactamente un jugador.
4. Crear `lib/games/sokoban/draw.ts` (`PALETTE` + funciones de dibujo). Verificar: `npm run lint`.
5. Crear `lib/games/sokoban/engine.ts` y exportar `sokobanDef`. Verificar: `npm run lint` y `npm run build`.
6. Registrar en `lib/games/registry.ts`. Verificar: `/games/sokoban/jugar` carga el canvas (con `published = false` la ficha da 404; probar `/jugar`).
7. Verificación en navegador (Playwright o manual): resolver niveles 1–3 con el par exacto y comprobar puntos, deshacer, `R` (pierde vida), agotar tiempo (pierde vida y reinicia nivel), perder las 3 vidas, pausa (botón y `P`), FIN, guardar puntaje, "JUGAR DE NUEVO", consola limpia.
8. `update games set published = true where id = 'sokoban'` (también registrado en `prod-setup.md`). Verificar: tarjeta en `/games` y home, ficha, puntaje en top 10 y pestaña en `/salon`. Borrar filas de prueba de `scores`.
9. Actualizar `CLAUDE.md` y `references/implemented-games.md`; `npm run lint` y `npm run build`.

---

## Acceptance criteria

- [ ] `npm run lint` y `npm run build` terminan sin errores.
- [ ] `games` contiene `sokoban` con `published = true` y los metadatos del spec (`PUZZLE`, `yellow`, dificultad 3, `sort_order` 7, tags `CLÁSICO`/`LÓGICA`); `get_advisors` sin nuevas advertencias.
- [ ] La tarjeta (con `.cover-sokoban`), la ficha `/games/sokoban` y el home muestran el juego desde la BD.
- [ ] `/games/sokoban/jugar` muestra el canvas 4:3 sin desborde a 375 px y 1280 px; cada nivel aparece centrado y sin dibujar el exterior.
- [ ] `←↑→↓` y `WASD` mueven una celda por pulsación; mantener la tecla no repite; las flechas no hacen scroll.
- [ ] Empujar una caja contra un muro u otra caja no mueve nada ni suma movimiento; nunca se puede tirar de una caja.
- [ ] `U`/`Z` deshacen el último paso (incluida la caja) y suman 1 a MOVIMIENTOS.
- [ ] Resolver el nivel 1 en 3 movimientos con 65 s restantes suma exactamente 260 puntos; la fórmula `100·n + 2·seg + 10·max(0, 2·par − moves)` se cumple en los niveles probados.
- [ ] Tras resolver, el juego espera 600 ms y carga el nivel siguiente con MOVIMIENTOS 0 y TIEMPO completo (69, 87, 96… según la tabla); NIVEL sube en el HUD.
- [ ] `R` resta 1 vida y reinicia el nivel; agotar TIEMPO resta 1 vida y reinicia el nivel con el tiempo completo.
- [ ] Con 0 vidas se emite `onLives(0)` y después se abre el modal de puntaje.
- [ ] Resolver el nivel 10 suma 500 por vida restante y abre el modal sin cambiar las vidas.
- [ ] Los 10 niveles se pueden resolver en su `par` exacto (verificado al menos en 1, 2, 3 y 9 en navegador).
- [ ] Una caja sobre meta se dibuja con borde verde `#39ff14`.
- [ ] Pausa (botón y `P`) congela el reloj y el input; reanudar sin saltos de tiempo.
- [ ] FIN y game over natural abren el modal con el puntaje correcto; teclear en el input (flechas, WASD, U, Z, R) no afecta al juego.
- [ ] Guardar inserta en `scores` con `game_id = 'sokoban'`, nombre y puntaje; sin doble guardado.
- [ ] El puntaje aparece en `/games/sokoban` (top 10) y en una pestaña de `/salon`, sin reiniciar el servidor.
- [ ] "JUGAR DE NUEVO" empieza limpio (puntaje 0, 3 vidas, nivel 1, MOVIMIENTOS 0, TIEMPO 69).
- [ ] Desmontar en juego cancela rAF y listeners; sin dos loops en StrictMode.
- [ ] Asteroids, Tetris, Arkanoid, Snake y Frogger sin regresión.
- [ ] Sin errores ni warnings de hydration en `/games/sokoban/jugar`.
- [ ] `CLAUDE.md` y `references/implemented-games.md` listan el nuevo motor; la migración consta en `prod-setup.md`.

---

## Decisions

- **Sí:** motor nuevo desde cero; **No:** portar código externo (no existe en el repo).
- **Sí:** 10 niveles propios en XSB con solución y par verificados por BFS; **No:** colecciones de terceros (licencias dudosas) ni niveles generados (eso es la variante 02).
- **Sí:** deshacer ilimitado que suma movimiento; permite explorar sin anular el valor del par. **No:** deshacer gratis (haría trivial el bonus).
- **Sí:** 3 vidas consumidas por `R` o por tiempo agotado; da game over claro y partidas cortas. **No:** reintentos infinitos.
- **Sí:** tiempo por nivel `60 + 3·par` s; generoso para pensar pero acotado. **No:** reloj global.
- **Sí:** un paso por pulsación (`e.repeat` ignorado) para evitar empujes accidentales. **No:** auto-repetición.
- **Sí:** `cat` `PUZZLE`, color `yellow` (Tetris ya es magenta; distingue en catálogo).
- **Sí:** stats MOVIMIENTOS y TIEMPO como enteros, emitidos solo al cambiar.
- **Sí:** colores en `PALETTE` dentro del motor. **No:** skins en este spec (las hace `skin-designer`).
- **No:** detección de deadlocks; el jugador decide deshacer o reiniciar.
- **No:** táctil, sonido, HiDPI (specs aparte).
- **Sí:** publicar al final (`published = false` hasta verificar).
- **Sí:** leaderboard reutiliza `scores`/`submitScore`; **No:** tablas o columnas nuevas.
- **No:** tests automatizados; verificación manual/Playwright.

---

## Risks

| Risk | Mitigation |
| --- | --- |
| Un mapa mal copiado deja un nivel irresoluble. | Copiar literalmente de este spec; el paso 3 valida cajas = metas y un jugador; criterio de aceptación de par en niveles probados. |
| Mal cálculo del exterior dibuja suelo fuera de los muros (niveles 4, 6, 7). | Flood fill desde el borde del rectángulo ampliado en 1 celda; verificación visual de los 10 niveles. |
| Historial de deshacer crece sin límite. | Tope de 500 entradas; se descarta la más antigua. |
| Teclas `U`/`Z`/`R` disparan acciones mientras se escribe el nombre. | Ignorar `input/textarea/select`; el motor está `finished` con el modal abierto. |
| Input durante la transición de 600 ms carga estados raros. | Ignorar teclas mientras `transitionMs > 0`. |
| `dt` grande tras pausar o cambiar de pestaña consume tiempo de golpe. | `lastTime` se reinicia al reanudar; `dt` capado a 50 ms; blur pausa el reloj. |
| Doble loop / listeners por StrictMode. | `destroy` idempotente y bandera `destroyed`; criterio de aceptación. |
| Next 16 difiere del conocimiento previo. | Paso 1 consulta `node_modules/next/dist/docs/`. |

---

## What is **not** in this spec

- Controles táctiles, mouse y HiDPI.
- Skins (classic/neon/retro).
- Sonido y música.
- Editor, importación o selección de niveles; progreso guardado.
- Detección de bloqueos y animación interpolada.
- HUD nativo dentro del canvas y overlays de pausa/transición/game over.
- Cambios de esquema Supabase o del contrato de motores.
- Tests automatizados.

Cada uno, si llega, va en su propio spec.

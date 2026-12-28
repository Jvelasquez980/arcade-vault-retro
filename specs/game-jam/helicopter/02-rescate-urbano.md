# SPEC GJ-helicopter-02 — Juego real: HELICOPTER (variante: rescate urbano) (motor TS nuevo + canvas en React)

> **Status:** Propuesto
> **Depends on:** SPEC 05, SPEC 06, SPEC 07
> **Date:** 2026-12-28
> **Variant:** 02 de 2 — Rescate por sectores: vuelo libre en 4 direcciones, recoger supervivientes en azoteas y entregarlos en helipuertos con bonus creciente, combustible limitado, misiles y drones, 3 vidas.
> **Objective:** Crear un motor TypeScript de Helicopter de rescate dibujado con primitivas, registrado en `ENGINES`, publicado en el catálogo y con leaderboard en `/games/helicopter` y `/salon`.

---

## Por qué existe este spec

Variante 02 de 2 de la game jam de Helicopter. El helicóptero se mueve en **4 direcciones** sobre una ciudad que avanza sola; hay que quedarse sobre las azoteas para **izar supervivientes** y soltarlos en el **helipuerto** al final de cada sector. Cuantos más se entregan juntos, más vale cada uno, pero un choque pierde a todos los que van a bordo. Se distingue de la variante 01 (un botón, cueva que se estrecha, 1 vida, puntaje por distancia): aquí el puntaje sale de **objetivos y riesgo acumulado**, con gestión de combustible y enemigos; avanzar sin rescatar casi no puntúa.

**No hay código original que portar** ni assets: `references/started-games/` solo trae Asteroids, Tetris y Arkanoid, y `references/snake-assets/` es de Snake. El motor se escribe desde cero con el patrón `createX(canvas, events) → GameController` de SPEC 05/07 (referencia vigente: `lib/games/snake/engine.ts`). No existe clase cover para este juego en `app/globals.css`; se crea `.cover-helicopter`.

Decisiones fijadas por el agente (no se reabren): `id` `helicopter`, título `HELICOPTER`, `cat` `ARCADE`, color `magenta`, `sort_order` **7** (frogger = 5; el 6 está reservado por los specs de `missile-command`), dificultad 4, tags `RESCATE` y `COMBUSTIBLE`, 1 jugador, teclado. Canvas **720×480** (3:2). **3 vidas**, **nivel = sector**, stats extra `A BORDO` y `COMBUSTIBLE`. Sin disparos del jugador, sin sonido, sin imágenes.

Reglas definidas por este spec: ver "Reglas del juego" en Data model. No se inventan reglas en implementación.

---

## Scope

**In:**

- Motor `lib/games/helicopter/engine.ts`: sin globals de módulo mutables; exporta `helicopterDef: GameEngineDef` con `createHelicopter(canvas, events) → GameController`.
- Módulo `lib/games/helicopter/sectors.ts`: funciones de balance y generación. `sectorConfig(s) → { scroll, drain, maxHeight, launchers, missileSpeed, droneMs }` y `buildSector(s) → { buildings, survivors, cans, launchers, pad }` en coordenadas de mundo.
- Módulo `lib/games/helicopter/draw.ts`: `drawSky`, `drawBuilding`, `drawPad`, `drawSurvivor`, `drawCan`, `drawLauncher`, `drawMissile`, `drawDrone`, `drawHelicopter`, `drawRope`, `drawExplosion`, `drawFuelBar` con primitivas Canvas 2D. Todos los colores salen de una constante `PALETTE` (facilita el spec de skins posterior).
- Entrada `helicopter` en `lib/games/registry.ts`.
- Clase `.cover-helicopter` en `app/globals.css`: cielo `linear-gradient(180deg,#2a0030,#0a0a18)`, `::before` con tres edificios de distinta altura hechos con gradientes, y `::after` con la silueta del helicóptero en `var(--magenta)`, cuerda y superviviente amarillo, con `drop-shadow`.
- Migración `add_game_helicopter`: `insert` en `games` (`published = false`), luego `update` a `true` al verificar.
- Canvas lógico **720×480**.
- HUD de React: puntaje, **3 vidas**, **nivel** (sector) y stats extra `cargo` ("A BORDO") y `fuel` ("COMBUSTIBLE").
- En el canvas, solo una barra de combustible sin texto (arriba a la izquierda), para leerla sin apartar la vista.
- Controles: `←↑→↓` o `WASD` mueven el helicóptero. Izar y entregar son automáticos por posición. `P` (pausa) la maneja React.
- Leaderboard: sin cambios de código; usa `submitScore` y `scores.game_id = 'helicopter'`.
- Actualizar `CLAUDE.md` (lista de motores y specs), `references/implemented-games.md` (fila `helicopter`) y la tabla de migraciones de `references/production/prod-setup.md`.

**Out of scope (para specs futuras):**

- Controles táctiles / gamepad virtual (`touch` en el def; lo añade `mobile-porter`), mouse, HiDPI.
- Skins (`skins.ts`; lo añade `skin-designer`).
- Sonido y música.
- Armas del jugador, misiles teledirigidos, jefes, mejoras del helicóptero, vidas extra.
- Volver atrás en el mapa, selector de sector o de dificultad.
- Cambios de esquema Supabase y del contrato `GameEvents`.
- Tests automatizados (no hay runner).

---

## Data model

Fila de catálogo:

    insert into public.games
      (id, title, short, long, cat, color, cover, players_min, players_max, controls, tags, difficulty, sort_order, published)
    values
      ('helicopter', 'HELICOPTER', 'Rescata supervivientes y llega al helipuerto.',
       'Pilota con las flechas o WASD sobre una ciudad en ruinas. Mantente encima de las azoteas para izar supervivientes y llévalos al helipuerto de cada sector: cuantos más entregues juntos, más vale cada uno. Vigila el combustible y esquiva edificios, misiles y drones; si chocas pierdes una de tus 3 vidas y a todos los que lleves a bordo.',
       'ARCADE', 'magenta', 'cover-helicopter', 1, 1, '{keyboard}', '{RESCATE,COMBUSTIBLE}', 4, 7, false);

Definición del motor:

    export const helicopterDef: GameEngineDef = {
      width: 720, height: 480,
      initialLives: 3,
      showLevel: true,
      stats: [
        { key: "cargo", label: "A BORDO", color: "yellow", format: "int" },
        { key: "fuel", label: "COMBUSTIBLE", color: "cyan", format: "int" },
      ],
      create: createHelicopter,
    };

Estado interno (dentro de `createHelicopter`): `heli { x, y, vx, vy }` (centro, en pantalla), `scrollX` (borde izquierdo de la cámara en el mundo), `sector`, `sectors` (sector actual y siguiente ya generados), `fuel`, `emittedFuel`, `cargo`, `delivered` (entregados en la visita actual al helipuerto), `unloadMs`, `missiles: { x, y, speed }[]`, `drones: { x, y0, age }[]`, `droneTimer`, `phase: "fly" | "crash"`, `phaseMs`, `invulnMs`, `lives`, `score`, `keysDown: Set<string>` (por `e.code`), `paused`, `finished`, `lastTime`, `rafId`, `destroyed`. Cada superviviente guarda `liftMs` y `rescued`; cada lanzador, `fired`.

Convenciones fijas (heredadas de SPEC 05):

- Eventos solo al cambiar el valor, nunca por frame: `onScore`, `onLives`, `onLevel`, `onStat`. Al iniciar/reiniciar se emiten `onScore(0)`, `onLives(3)`, `onLevel(1)`, `onStat("cargo", 0)`, `onStat("fuel", 100)`.
- `onStat("fuel", v)` usa `v = ceil(fuel / 5) × 5` y solo se emite si cambia. Con valor 0 el HUD oculta el stat (contrato de `onStat`); es lo esperado tanto con 0 a bordo como sin combustible, que además se ve en la barra del canvas.
- Game over: `onLives(0)` y luego `onGameOver(score)`, en el mismo frame del último choque; el motor deja de actualizar y de reaccionar a teclas. El último frame, con la explosión dibujada, queda en el canvas.
- Se ignoran `keydown/keyup` con target `input/textarea/select`; `preventDefault` en las flechas solo con el juego activo y sin pausa. No se filtra `e.isTrusted`.
- Pausa/blur/destroy vacían `keysDown`; `blur` no pausa ni emite eventos. Al reanudar se reinicia `lastTime`; `dt` capado a **50 ms**. Todos los temporizadores avanzan con `dt` (sin `setTimeout`). En pausa se dibuja un frame y se detiene el rAF; `resume()` lo relanza.
- `destroy()` idempotente y seguro en StrictMode; cancela rAF y listeners (`keydown`, `keyup`, `blur`). No hay recursos asíncronos: el loop arranca en `create`.
- Sin overlays de pausa, cambio de sector ni game over dentro del canvas.

**Reglas del juego:**

- **Escenario:** suelo en `y = 440`. La cámara avanza sola a la derecha. Cada sector mide **3000 px** de mundo; el sector `s` empieza en `3000 × (s − 1)`. Se tienen siempre generados el sector actual y el siguiente.
- **`sectorConfig(s)`:**
  - Avance: `scroll = min(110 + 12 × (s − 1), 206)` px/s (tope en el sector 9).
  - Consumo: `drain = min(3 + 0.4 × (s − 1), 6.2)` de combustible por segundo (tope en el sector 9).
  - Altura máxima de edificio: `min(160 + 20 × (s − 1), 320)` px (tope en el sector 9).
  - Lanzadores: `min(s − 1, 3)`. Velocidad de misil: `min(160 + 10 × (s − 1), 240)` px/s.
  - Drones: ninguno en los sectores 1 y 2; desde el 3, uno cada `max(5000 − 400 × (s − 3), 2500)` ms.
- **Contenido del sector** (posiciones relativas a su inicio):
  - **10 edificios**, centrados en `x = 400 + 230 × i` (`i` de 0 a 9), ancho aleatorio 60–110 px y alto aleatorio entre 60 px y la altura máxima, con una diferencia máxima de **160 px** respecto al edificio anterior del mismo sector.
  - **5 supervivientes**, en el centro de la azotea de 5 edificios distintos al azar.
  - **2 bidones** de combustible en otros 2 edificios, flotando 60 px por encima de la azotea.
  - **Lanzadores**, en la azotea de los edificios restantes (quedan 3), elegidos al azar.
  - **Helipuerto** en el suelo, de `x = 2700` a `2860`, 8 px de alto.
- **Vuelo:** cada eje es independiente. Con tecla pulsada acelera **700 px/s²**; sin tecla (o con las dos opuestas) frena a **500 px/s²** hasta 0. Máximos: **230 px/s** horizontal, **200 px/s** vertical, relativos a la pantalla. No hay gravedad mientras quede combustible: soltar las teclas deja el helicóptero suspendido. El centro se limita a `x ∈ [30, 690]` y a `y ≥ 30`; al tocar un límite, la velocidad de ese eje pasa a 0. Empieza en (120, 60), quieto.
- **Izar:** un superviviente sube si el centro del helicóptero está a **≤ 30 px** en horizontal y la base de su caja entre **5 y 70 px** por encima de la azotea durante **250 ms** seguidos (salir de la zona pone `liftMs` a 0). Se dibuja una cuerda mientras dura. Al completarse: `cargo + 1`, **+25** puntos. Capacidad máxima **8**; con el helicóptero lleno no se iza.
- **Helipuerto:** zona de entrega sobre él, 160 px de ancho y de `y = 350` a `432`; se está dentro si el centro del helicóptero lo está en horizontal y la base de su caja en vertical. Dentro se baja un superviviente cada **250 ms** (el primero, a los 250 ms de entrar) y se recarga **40** de combustible por segundo (máximo 100). El helicóptero puede posarse: sobre el helipuerto, la base se detiene en `y = 432` sin daño.
- **Entrega:** el n-ésimo superviviente de una misma visita vale **100 × n** (100, 200, 300…; 5 juntos = 1500, 8 juntos = 3600). Salir de la zona reinicia `n`. Los no entregados siguen a bordo para el siguiente sector.
- **Fin de sector:** cuando `scrollX` llega a `3000 × s`: **+100 × s** puntos, `sector = s + 1`, `onLevel(sector)`. No hay pausa entre sectores ni sector final.
- **Combustible:** empieza en 100 y baja `drain` por segundo en `fly`, salvo dentro del helipuerto. Tocar un bidón (caja 20×24) suma **25** (máximo 100). Con 0, el motor se para: las teclas verticales no responden y cae a **400 px/s²** hasta chocar; un bidón o el helipuerto lo reactivan si se alcanzan antes.
- **Misiles:** cada lanzador dispara **una vez**, cuando su distancia horizontal por delante del helicóptero baja a **260 px** o menos. El misil (caja 8×18) sube en vertical a `missileSpeed`, sin girar, y desaparece al salir por arriba. El lanzador en sí no daña aparte de su edificio.
- **Drones:** aparecen en `x = 740` de pantalla, con altura base aleatoria entre 60 y 260, y avanzan hacia la izquierda a `scroll + 90` px/s con oscilación vertical sinusoidal de 40 px de amplitud y 2 s de periodo. Caja 24×14. Atraviesan los edificios y desaparecen en `x < −30`.
- **Choque:** la caja del helicóptero es de **48×20 px** (dibujo 56×28). Choca con edificios, suelo fuera del helipuerto, misiles y drones. Efectos: `cargo = 0`, `lives − 1`, `onLives`. Si quedan vidas, `phase = "crash"` durante **1200 ms** (avance, consumo y enemigos detenidos, explosión visible); luego reaparece en (120, 60), quieto, con combustible 100, misiles y drones eliminados e invulnerable **2000 ms** (parpadea; atraviesa edificios, pero el suelo lo detiene sin daño). Al terminar la invulnerabilidad, si solapa un edificio, choca.
- **Dibujo:** cielo `#12001a` → `#2a0a3a` con luna `#ffe9a8`; edificios `#1c1030` con borde `#ff2bd6` y ventanas `#ffe600` fijas por edificio (se calculan al generarlo). Helicóptero `#00f5ff` con cristal `#0a0a18` y rotor blanco que alterna de ancho cada 60 ms. Supervivientes `#ffe600` con brazos que se mueven cada 300 ms; bidones `#39ff14`; helipuerto blanco con "H"; lanzadores, misiles y drones `#ff3355`. Barra de combustible de 120×8 px en (16, 14): cyan por encima de 50, amarilla de 25 a 50, roja por debajo de 25.

---

## Implementation plan

1. Leer `node_modules/next/dist/docs/01-app/` según `AGENTS.md` y `lib/games/snake/engine.ts` (patrón vigente). Crear `.cover-helicopter` en `app/globals.css`. Aplicar migración `add_game_helicopter` con `published = false` (`mcp__supabase__apply_migration`) y registrarla en `references/production/prod-setup.md`. Verificar: `execute_sql` `select * from games where id = 'helicopter'` muestra la fila; `npm run build`.
2. Crear `lib/games/helicopter/sectors.ts`. Verificar: `npm run lint`; por lectura, `sectorConfig(1)` da avance 110, consumo 3, altura 160, 0 lanzadores, sin drones; `sectorConfig(9)` da 206, 6.2, 320, 3 lanzadores, misil 240, dron cada 2600 ms.
3. Crear `lib/games/helicopter/draw.ts`. Verificar: `npm run lint`.
4. Crear `lib/games/helicopter/engine.ts` con vuelo, colisiones, izado, entrega y combustible; exportar `helicopterDef`. Verificar: `npm run lint` y `npm run build`.
5. Registrar `helicopter` en `lib/games/registry.ts`. Verificar: `/games/helicopter/jugar` carga el canvas (con `published = false` la ficha da 404; probar `/jugar`) y se completa el sector 1.
6. Añadir misiles y drones al motor. Verificar: el sector 2 tiene un lanzador que dispara una vez; en el 3 aparecen drones; `npm run lint`.
7. Verificación en navegador (Playwright o manual): izar, entregar varios juntos, recoger bidón, quedarse sin combustible, chocar con edificio, misil y dron, reaparición, perder las 3 vidas, pausa (botón y `P`), FIN, guardar puntaje, "JUGAR DE NUEVO", consola limpia.
8. `update games set published = true where id = 'helicopter'` (registrar también en `prod-setup.md`). Verificar: tarjeta en `/games` y home, ficha, puntaje en top 10 y pestaña en `/salon`. Borrar filas de prueba de `scores`; `get_advisors` sin advertencias nuevas.
9. Actualizar `CLAUDE.md` y `references/implemented-games.md`; `npm run lint` y `npm run build`.

---

## Acceptance criteria

- [ ] `npm run lint` y `npm run build` terminan sin errores.
- [ ] `games` contiene `helicopter` con `published = true` y los metadatos del spec (`sort_order` 7); `get_advisors` sin nuevas advertencias.
- [ ] La tarjeta (con `.cover-helicopter`), la ficha `/games/helicopter` y el home muestran el juego desde la BD (1 jugador, teclado, tags `RESCATE`/`COMBUSTIBLE`, dificultad 4, color magenta, categoría ARCADE).
- [ ] `/games/helicopter/jugar` muestra el canvas 3:2 sin desborde a 375 px y 1280 px.
- [ ] `←↑→↓` y `WASD` mueven el helicóptero con inercia (máx. 230 px/s horizontal, 200 vertical) sin salir de `x ∈ [30, 690]`, `y ≥ 30`; sin teclas queda suspendido; las flechas no hacen scroll.
- [ ] Cada sector tiene 10 edificios, 5 supervivientes, 2 bidones y un helipuerto; el sector 1 avanza a 110 px/s y el 2 a 122 px/s.
- [ ] Mantenerse 250 ms sobre un superviviente lo iza, suma 25 puntos y sube `A BORDO` en 1; salir antes reinicia el izado; con 8 a bordo no se iza más.
- [ ] Entregar 3 supervivientes en una visita suma 100 + 200 + 300; `A BORDO` baja de uno en uno cada 250 ms.
- [ ] Al pasar un sector se suman 100 × sector y el nivel del HUD sube en 1.
- [ ] El combustible baja 3 por segundo en el sector 1, un bidón suma 25 y el helipuerto 40 por segundo, sin pasar de 100; `COMBUSTIBLE` cambia de 5 en 5.
- [ ] Con combustible 0 el helicóptero cae y pierde una vida al chocar, salvo que alcance antes un bidón o el helipuerto.
- [ ] El sector 1 no tiene enemigos; el 2 tiene un lanzador que dispara un único misil vertical; los drones aparecen desde el 3.
- [ ] Chocar resta una vida, vacía `A BORDO` y, tras 1200 ms, reaparece en (120, 60) con combustible 100 y 2000 ms de invulnerabilidad.
- [ ] Posarse en el helipuerto no causa daño; tocar el suelo fuera de él, sí.
- [ ] El tercer choque emite `onLives(0)` y luego `onGameOver` y abre el modal con el puntaje correcto.
- [ ] El HUD de React refleja puntaje, vidas (3 → 0), sector, `A BORDO` y `COMBUSTIBLE`; sin eventos por frame.
- [ ] Pausa (botón y `P`) congela vuelo, avance, combustible, enemigos y temporizadores y detiene el rAF; reanudar sin salto.
- [ ] FIN y game over natural abren el modal con el puntaje correcto; teclear en el input (incluidas flechas y letras WASD) no mueve el helicóptero.
- [ ] Guardar inserta en `scores` con `game_id = 'helicopter'`, nombre y puntaje; sin doble guardado.
- [ ] El puntaje aparece en `/games/helicopter` (top 10) y en una pestaña de `/salon`, sin reiniciar el servidor.
- [ ] "JUGAR DE NUEVO" empieza limpio (puntaje 0, 3 vidas, sector 1, combustible 100, nadie a bordo, sin enemigos).
- [ ] Desmontar en juego cancela rAF y listeners; sin dos loops en StrictMode.
- [ ] Los demás juegos publicados siguen sin regresión.
- [ ] Sin errores ni warnings de hydration en `/games/helicopter/jugar`.
- [ ] `CLAUDE.md`, `references/implemented-games.md` y `references/production/prod-setup.md` actualizados.

---

## Decisions

- **Sí:** motor nuevo desde cero; **No:** portar código externo (no existe en `references/`).
- **Sí:** vuelo libre en 4 direcciones sin gravedad; izar exige quedarse quieto sobre un punto, y con la física de un botón sería frustrante.
- **Sí:** avance automático de cámara; **No:** mapa libre con vuelta atrás. Mantiene la partida corta y evita esperar o acumular puntos sin riesgo.
- **Sí:** valor creciente por superviviente en la misma entrega (100 × n) y pérdida total al chocar. Es la decisión central: entregar ya o arriesgarse.
- **Sí:** capacidad 8 con 5 supervivientes por sector; permite acumular entre sectores, con un tope de 3600 puntos por entrega.
- **Sí:** izado y entrega automáticos por posición; **No:** tecla de acción (menos controles y port táctil directo con dpad).
- **Sí:** el consumo sube con el avance; si fuera fijo, los sectores rápidos gastarían menos combustible y serían más fáciles.
- **Sí:** misiles verticales de un solo disparo y drones de trayectoria fija, legibles y esquivables; **No:** misiles teledirigidos ni armas del jugador (acercaría el juego a SHOOTER).
- **Sí:** 3 vidas con reaparición e invulnerabilidad; **No:** vidas extra por puntaje, para acotar la duración.
- **Sí:** emitir combustible en pasos de 5 y mostrar una barra en el canvas; la barra es fluida sin re-renderizar React.
- **Sí:** `sort_order` 7; **No:** 6, ya reservado por los specs de `missile-command`.
- **Sí:** valores de balance fijados en este spec, ajustables solo editándolo.
- **No:** sonido, táctil, mouse, HiDPI, skins (specs/subagentes aparte).
- **Sí:** publicar al final (`published = false` hasta verificar).
- **Sí:** leaderboard reutiliza `scores`/`submitScore`; **No:** tablas o columnas nuevas.
- **No:** tests automatizados; verificación manual/Playwright.

---

## Risks

| Risk                                                                               | Mitigation                                                                                                              |
| ---------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| Dos edificios seguidos con mucha diferencia de altura hacen el paso imposible.     | Diferencia máxima de 160 px, techo libre de 90 px sobre el edificio más alto y margen para retroceder en pantalla.      |
| El combustible no alcanza aunque se juegue bien.                                   | Un sector gasta entre 82 y 90; hay 50 en bidones y recarga en el helipuerto. Verificar los sectores 1–3 en el paso 7.   |
| Izar resulta difícil con el avance rápido.                                         | La zona de 60 px dura 290 ms a 206 px/s sin moverse, más que los 250 ms exigidos; retroceder la alarga.                 |
| Reaparecer dentro de un edificio o de un enemigo.                                  | Aparece en `y = 60`, por encima del edificio más alto (`y = 120`); misiles y drones eliminados y 2000 ms invulnerable.  |
| Emitir combustible o carga por frame satura React.                                 | Pasos de 5 y comparación con el último valor emitido.                                                                   |
| `dt` grande tras pausar o cambiar de pestaña atraviesa obstáculos o gasta de golpe. | `lastTime` se reinicia al reanudar y tras blur; `dt` capado a 50 ms.                                                     |
| Tecla "pegada" al perder foco, o WASD que interfieren con el input del modal.      | `blur` y `pause` vacían `keysDown`; se ignoran `input/textarea/select`.                                                  |
| Muchos edificios y ventanas bajan el rendimiento.                                  | Solo se dibuja lo visible; ventanas calculadas al generar; sectores pasados se descartan.                               |
| La migración o el id ya existen porque se implementó la variante 01.               | Las variantes son excluyentes; comprobar en el paso 1 que no hay fila `helicopter` antes de migrar.                     |
| Doble loop / listeners por StrictMode.                                             | `destroy` idempotente con bandera `destroyed`; criterio de aceptación.                                                  |
| Next 16 difiere del conocimiento previo.                                           | Paso 1 consulta `node_modules/next/dist/docs/`.                                                                         |

---

## What is **not** in this spec

- Controles táctiles, gamepad virtual, mouse y móvil; HiDPI.
- Skins (classic/neon/retro).
- Sonido y música.
- Armas del jugador, misiles teledirigidos, jefes, mejoras y vidas extra.
- Volver atrás en el mapa; selector de sector o de dificultad.
- HUD de texto dentro del canvas y overlays de pausa/sector/game over.
- Cambios de esquema Supabase o del contrato de motores.
- Tests automatizados.

Cada uno, si llega, va en su propio spec.

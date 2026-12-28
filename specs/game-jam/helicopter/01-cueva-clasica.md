# SPEC GJ-helicopter-01 — Juego real: HELICOPTER (variante: cueva clásica) (motor TS nuevo + canvas en React)

> **Status:** Propuesto
> **Depends on:** SPEC 05, SPEC 06, SPEC 07
> **Date:** 2026-12-28
> **Variant:** 01 de 2 — Helicopter clásico fiel: un solo botón, mantener para subir y soltar para caer, cueva infinita que se estrecha y acelera, 1 vida y puntaje por distancia.
> **Objective:** Crear un motor TypeScript de Helicopter dibujado con primitivas, registrado en `ENGINES`, publicado en el catálogo y con leaderboard en `/games/helicopter` y `/salon`.

---

## Por qué existe este spec

Variante 01 de 2 de la game jam de Helicopter. Recrea el clásico de navegador de un solo botón: el helicóptero avanza solo por una cueva, **sube mientras se mantiene la tecla y cae al soltarla**, y cualquier roce termina la partida. Se distingue de la variante 02 (vuelo libre en 4 direcciones sobre una ciudad, combustible, rescate de supervivientes y 3 vidas): aquí no hay objetivos ni recursos, solo **control fino de la inercia** en un pasillo cada vez más estrecho y rápido.

**No hay código original que portar** ni assets: `references/started-games/` solo trae Asteroids, Tetris y Arkanoid, y `references/snake-assets/` es de Snake. El motor se escribe desde cero con el patrón `createX(canvas, events) → GameController` de SPEC 05/07 (referencia vigente: `lib/games/snake/engine.ts`). No existe clase cover para este juego en `app/globals.css`; se crea `.cover-helicopter`.

Decisiones fijadas por el agente (no se reabren): `id` `helicopter`, título `HELICOPTER`, `cat` `ARCADE`, color `cyan`, `sort_order` **7** (frogger = 5; el 6 está reservado por los specs de `missile-command`), dificultad 3, tags `CLÁSICO` y `REFLEJOS`, 1 jugador, teclado. Canvas **640×480** (4:3). **1 vida**, **nivel visible** (tramo de cueva), sin stats extra. Sin sonido, sin imágenes.

Reglas definidas por este spec: ver "Reglas del juego" en Data model. No se inventan reglas en implementación.

---

## Scope

**In:**

- Motor `lib/games/helicopter/engine.ts`: sin globals de módulo mutables; exporta `helicopterDef: GameEngineDef` con `createHelicopter(canvas, events) → GameController`.
- Módulo `lib/games/helicopter/cave.ts`: balance y generación. `levelAt(x)`, `levelConfig(level) → { speed, gap, pillarSpacing }` (puras) y `createCave() → { columns, pillars, extendTo(x), dropBefore(x) }` (estado por instancia).
- Módulo `lib/games/helicopter/draw.ts`: `drawCave`, `drawPillar`, `drawHelicopter`, `drawSmoke`, `drawExplosion`, `drawStartHint` con primitivas Canvas 2D. Todos los colores salen de una constante `PALETTE` (facilita el spec de skins posterior).
- Entrada `helicopter` en `lib/games/registry.ts`.
- Clase `.cover-helicopter` en `app/globals.css`: fondo `linear-gradient(180deg,#00202a,#0a0a18)`, `::before` con franjas de roca cyan oscuro arriba y abajo, y `::after` con la silueta del helicóptero (cabina circular, cola y rotor) hecha con gradientes en `var(--cyan)` y `drop-shadow`.
- Migración `add_game_helicopter`: `insert` en `games` (`published = false`), luego `update` a `true` al verificar.
- Canvas lógico **640×480**.
- HUD de React: puntaje, **1 vida** (baja a 0 al chocar) y **nivel**. Sin HUD nativo de texto en el canvas.
- Controles: mantener `Espacio`, `↑` o `W` para subir; soltar para caer. `P` (pausa) la maneja React.
- Leaderboard: sin cambios de código; usa `submitScore` y `scores.game_id = 'helicopter'`.
- Actualizar `CLAUDE.md` (lista de motores y specs), `references/implemented-games.md` (fila `helicopter`) y la tabla de migraciones de `references/production/prod-setup.md`.

**Out of scope (para specs futuras):**

- Controles táctiles / gamepad virtual (`touch` en el def; lo añade `mobile-porter`), mouse, HiDPI.
- Skins (`skins.ts`; lo añade `skin-designer`).
- Sonido y música.
- Power-ups, monedas, combustible, disparos, enemigos móviles, varias vidas.
- Cueva con semilla fija o diaria, selector de dificultad.
- Cambios de esquema Supabase y del contrato `GameEvents`.
- Tests automatizados (no hay runner).

---

## Data model

Fila de catálogo:

    insert into public.games
      (id, title, short, long, cat, color, cover, players_min, players_max, controls, tags, difficulty, sort_order, published)
    values
      ('helicopter', 'HELICOPTER', 'Vuela por la cueva sin rozar las paredes.',
       'Mantén pulsado Espacio, flecha arriba o W para subir y suelta para caer. El helicóptero avanza solo por una cueva infinita llena de pilares: cada 250 metros se estrecha y el vuelo se acelera. Un solo roce termina la partida; cada 10 metros recorridos suman 10 puntos.',
       'ARCADE', 'cyan', 'cover-helicopter', 1, 1, '{keyboard}', '{CLÁSICO,REFLEJOS}', 3, 7, false);

Definición del motor:

    export const helicopterDef: GameEngineDef = {
      width: 640, height: 480,
      initialLives: 1,
      showLevel: true,
      create: createHelicopter,
    };

Estado interno (dentro de `createHelicopter`): `phase: "ready" | "fly"`, `heli { y, vy }` (centro; `x` en pantalla fija), `distance` (px recorridos, coincide con el desplazamiento de la cámara), `speed`, `cave { columns: { x, top, bottom }[], pillars: { x, y, h }[] }` (coordenadas de mundo), `smoke: { x, y, age }[]`, `rotorMs`, `level`, `score`, `keysDown: Set<string>` (por `e.code`), `paused`, `finished`, `lastTime`, `rafId`, `destroyed`.

Convenciones fijas (heredadas de SPEC 05):

- Eventos solo al cambiar el valor, nunca por frame: `onScore`, `onLives`, `onLevel`. Al iniciar/reiniciar se emiten `onScore(0)`, `onLives(1)`, `onLevel(1)`.
- Game over: `onLives(0)` y luego `onGameOver(score)`, en el mismo frame del choque; el motor deja de actualizar y de reaccionar a teclas. El último frame, con la explosión dibujada, queda en el canvas.
- Se ignoran `keydown/keyup` con target `input/textarea/select`; `preventDefault` en `ArrowUp` y `Space` solo con el juego activo y sin pausa. En `Space` se aplica en `keydown` **y** `keyup`, para no activar un botón con foco (p. ej. el de pausa).
- `keysDown` contiene solo `Space`, `ArrowUp` y `KeyW`; hay empuje si no está vacío. Los `keydown` con `e.repeat` son inocuos (es un `Set`). No se filtra `e.isTrusted`.
- Pausa/blur/destroy vacían `keysDown`; `blur` no pausa ni emite eventos. Al reanudar se reinicia `lastTime`; `dt` capado a **50 ms**. En pausa se dibuja un frame y se detiene el rAF; `resume()` lo relanza.
- `destroy()` idempotente y seguro en StrictMode; cancela rAF y listeners (`keydown`, `keyup`, `blur`). No hay recursos asíncronos: el loop arranca en `create`.
- Sin overlays de pausa ni game over dentro del canvas.

**Reglas del juego:**

- **Escala:** 10 px = 1 metro. Todo se mide en px lógicos y segundos.
- **Inicio (`ready`):** helicóptero en `x = 140`, `y = 240`, flotando sin caer; la cueva no avanza y no se suma distancia. Se dibuja una flecha hacia arriba parpadeante (500 ms visible / 500 ms oculta) a 40 px sobre el helicóptero. La primera pulsación de una tecla de empuje pasa a `fly` con `vy = 0`.
- **Vuelo:** aceleración vertical de **−700 px/s²** con empuje y **+700 px/s²** sin él; `vy` limitada a **[−280, 280]** px/s. La posición horizontal en pantalla no cambia nunca.
- **Nivel:** `levelAt(x) = 1 + floor(x / 2500)`: sube cada 2500 px (250 m), sin máximo. Al cruzar cada límite, `onLevel(level)`. El nivel mostrado y la velocidad usan `distance`; el hueco y los pilares usan el `x` de mundo donde se generan.
- **`levelConfig(L)`** (los tres valores llegan a su tope en el nivel 13):
  - Velocidad objetivo: `min(220 + 15 × (L − 1), 400)` px/s. Al subir de nivel, `speed` se acerca al objetivo a **30 px/s²** (sin saltos).
  - Hueco: `max(320 − 12 × (L − 1), 180)` px.
  - Separación entre pilares: `max(520 − 15 × (L − 1), 340)` px.
- **Cueva:** columnas de **20 px** de ancho. El centro del hueco se define con nodos cada **8 columnas** (160 px): cada nodo desplaza el centro un valor uniforme en **[−48, 48]** px respecto al anterior, recortado a `[20 + hueco/2, 460 − hueco/2]`, y las columnas intermedias se interpolan linealmente (máximo 6 px por columna). `top = centro − hueco/2`, `bottom = centro + hueco/2`. Las primeras **800 px** tienen el centro fijo en 240.
- **Pilares:** rectángulos flotantes de **24 px** de ancho y alto `round(hueco × 0.3)`. El primero está en `x = 1000`; cada siguiente se coloca sumando la separación del nivel de su posición. Su centro vertical es el centro del hueco en esa columna más un desplazamiento elegido al azar entre `−hueco/4`, `0` y `+hueco/4` (1/3 cada uno). Con el hueco mínimo (180 px) queda siempre un paso de al menos 63 px.
- **Generación:** se mantiene generado hasta `distance + 960`; se descarta lo que queda por detrás de `distance − 40`.
- **Colisión:** caja del helicóptero de **44×22 px** centrada en su posición (el dibujo ocupa 52×26). Choca si solapa cualquier pilar o si su borde superior/inferior cruza `top`/`bottom` de cualquier columna que solape en horizontal. Un choque termina la partida.
- **Puntuación:** **+10** por cada **100 px** (10 m) completos: `score = floor(distance / 100) × 10`. No hay otros puntos. El nivel 2 empieza exactamente con 250 puntos.
- **Dibujo:** fondo `#05050f`; roca `#0b3a4a` con borde de 2 px `#00f5ff` en el lado del hueco, en escalones por columna (lo que se ve es lo que colisiona); pilares `#12586b` con borde `#00f5ff`. Helicóptero: cabina elíptica `#ffe600`, cristal `#0a0a18`, cola y patines `#ffe600`, rotor blanco cuyo ancho alterna entre 52 y 20 px cada 60 ms; se inclina `vy / 280 × 12°` (solo visual, la caja no rota). Humo: un círculo gris de 4 px cada 90 ms en `fly`, que se desvanece en 600 ms (máximo 7). Explosión: gradiente radial blanco → `#ffe600` → `#ff2bd6` de 34 px de radio en el punto de choque.

---

## Implementation plan

1. Leer `node_modules/next/dist/docs/01-app/` según `AGENTS.md` y `lib/games/snake/engine.ts` (patrón vigente). Crear `.cover-helicopter` en `app/globals.css`. Aplicar migración `add_game_helicopter` con `published = false` (`mcp__supabase__apply_migration`) y registrarla en `references/production/prod-setup.md`. Verificar: `execute_sql` `select * from games where id = 'helicopter'` muestra la fila; `npm run build`.
2. Crear `lib/games/helicopter/cave.ts`. Verificar: `npm run lint`; por lectura, `levelConfig(1)` da 220 px/s, hueco 320, separación 520; `levelConfig(13)` y `levelConfig(20)` dan 400, 180, 340.
3. Crear `lib/games/helicopter/draw.ts`. Verificar: `npm run lint`.
4. Crear `lib/games/helicopter/engine.ts` y exportar `helicopterDef`. Verificar: `npm run lint` y `npm run build`.
5. Registrar `helicopter` en `lib/games/registry.ts`. Verificar: `/games/helicopter/jugar` carga el canvas (con `published = false` la ficha da 404; probar `/jugar`).
6. Verificación en navegador (Playwright o manual): espera inicial, empuje con las tres teclas, choque con techo, suelo y pilar, paso a nivel 2 a los 250 puntos, pausa (botón y `P`), FIN, guardar puntaje, "JUGAR DE NUEVO", consola limpia.
7. `update games set published = true where id = 'helicopter'` (registrar también en `prod-setup.md`). Verificar: tarjeta en `/games` y home, ficha, puntaje en top 10 y pestaña en `/salon`. Borrar filas de prueba de `scores`; `get_advisors` sin advertencias nuevas.
8. Actualizar `CLAUDE.md` y `references/implemented-games.md`; `npm run lint` y `npm run build`.

---

## Acceptance criteria

- [ ] `npm run lint` y `npm run build` terminan sin errores.
- [ ] `games` contiene `helicopter` con `published = true` y los metadatos del spec (`sort_order` 7); `get_advisors` sin nuevas advertencias.
- [ ] La tarjeta (con `.cover-helicopter`), la ficha `/games/helicopter` y el home muestran el juego desde la BD (1 jugador, teclado, tags `CLÁSICO`/`REFLEJOS`, dificultad 3, color cyan, categoría ARCADE).
- [ ] `/games/helicopter/jugar` muestra el canvas 4:3 sin desborde a 375 px y 1280 px.
- [ ] Al cargar, el helicóptero flota en (140, 240) y nada avanza hasta la primera pulsación de `Espacio`, `↑` o `W`.
- [ ] Mantener cualquiera de las tres teclas sube el helicóptero con inercia (700 px/s²) y soltarla lo hace caer; `vy` nunca supera 280 px/s.
- [ ] `Espacio` y `↑` no hacen scroll; `Espacio` no activa el botón de pausa aunque tenga el foco.
- [ ] Los primeros 800 px de cueva son rectos (hueco 320 px) y el primer pilar está en `x = 1000`.
- [ ] El puntaje sube de 10 en 10, cada 100 px recorridos, sin emitir eventos por frame.
- [ ] El nivel pasa a 2 con 250 puntos, a 3 con 500; la velocidad crece de forma gradual de 220 a 235 px/s en el nivel 2 y no pasa de 400 px/s.
- [ ] El hueco baja 12 px por nivel (320 → 308 → …) y nunca es menor de 180 px; los pilares dejan siempre un paso de al menos 63 px.
- [ ] Tocar techo, suelo o pilar emite `onLives(0)` y luego `onGameOver`, dibuja la explosión y abre el modal con el puntaje correcto.
- [ ] El HUD de React refleja puntaje, vida (1 → 0) y nivel.
- [ ] Pausa (botón y `P`) congela vuelo y cueva y detiene el rAF; al reanudar no hay salto y el helicóptero cae hasta volver a pulsar.
- [ ] FIN y game over natural abren el modal con el puntaje correcto; teclear en el input (incluidos espacio y `W`) no afecta al juego y el texto se escribe completo.
- [ ] Guardar inserta en `scores` con `game_id = 'helicopter'`, nombre y puntaje; sin doble guardado.
- [ ] El puntaje aparece en `/games/helicopter` (top 10) y en una pestaña de `/salon`, sin reiniciar el servidor.
- [ ] "JUGAR DE NUEVO" empieza limpio (puntaje 0, 1 vida, nivel 1, 220 px/s, cueva nueva, en espera).
- [ ] Desmontar en juego cancela rAF y listeners; sin dos loops en StrictMode.
- [ ] Los demás juegos publicados siguen sin regresión.
- [ ] Sin errores ni warnings de hydration en `/games/helicopter/jugar`.
- [ ] `CLAUDE.md`, `references/implemented-games.md` y `references/production/prod-setup.md` actualizados.

---

## Decisions

- **Sí:** motor nuevo desde cero con las reglas del clásico de un botón; **No:** portar código externo (no existe en `references/`).
- **Sí:** 1 vida y game over inmediato, fiel al original y con partidas cortas. **No:** vidas ni escudos (son terreno de la variante 02).
- **Sí:** espera inicial hasta la primera pulsación; sin ella el helicóptero se estrella en menos de 1 s si el jugador no está listo.
- **Sí:** empuje y gravedad simétricos (±700 px/s²), fáciles de aprender y de equilibrar.
- **Sí:** puntuar de 10 en 10 cada 100 px; **No:** 1 punto por metro (22–40 re-renders de React por segundo).
- **Sí:** cueva aleatoria en cada partida; **No:** semilla fija, que permitiría memorizar el recorrido.
- **Sí:** pendiente máxima de 6 px por columna y topes en el nivel 13; garantizan que la cueva siempre se pueda pasar.
- **Sí:** terreno en escalones de 20 px como el original; la colisión coincide con lo dibujado.
- **Sí:** nivel visible (`showLevel: true`), da hitos sin añadir reglas. **No:** stat de distancia, repetiría el puntaje.
- **Sí:** emitir el game over en el frame del choque; **No:** animación previa de explosión, que podría solaparse con FIN o pausa.
- **Sí:** `sort_order` 7; **No:** 6, ya reservado por los specs de `missile-command`.
- **Sí:** valores de balance fijados en este spec, ajustables solo editándolo.
- **No:** sonido, táctil, mouse, HiDPI, skins (specs/subagentes aparte).
- **Sí:** publicar al final (`published = false` hasta verificar).
- **Sí:** leaderboard reutiliza `scores`/`submitScore`; **No:** tablas o columnas nuevas.
- **No:** tests automatizados; verificación manual/Playwright.

---

## Risks

| Risk                                                                                 | Mitigation                                                                                                    |
| ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------- |
| La generación aleatoria crea un tramo imposible.                                     | Pendiente máxima 0.3 (120 px/s a velocidad tope, menos de la mitad de `vy` máxima) y paso mínimo de 63 px.     |
| `Espacio` pulsa el botón de pausa si conserva el foco tras un clic.                  | `preventDefault` en `keydown` y `keyup` con el juego activo; criterio de aceptación.                          |
| Tecla de empuje "pegada" al perder foco o pausar.                                    | `blur` y `pause` vacían `keysDown`.                                                                           |
| `dt` grande tras pausar o cambiar de pestaña hace atravesar pilares.                 | `lastTime` se reinicia al reanudar y tras blur; con `dt` de 50 ms se avanzan 20 px, menos que un pilar (24).  |
| Memoria creciente en una partida larga.                                              | Columnas y pilares por detrás de `distance − 40` se descartan; humo limitado a 7 partículas.                  |
| La colisión se siente injusta frente al dibujo.                                      | Caja 44×22 menor que el dibujo (52×26) y sin rotar.                                                           |
| La migración o el id ya existen porque se implementó la variante 02.                 | Las variantes son excluyentes; comprobar en el paso 1 que no hay fila `helicopter` antes de migrar.           |
| Doble loop / listeners por StrictMode.                                               | `destroy` idempotente con bandera `destroyed`; criterio de aceptación.                                        |
| Next 16 difiere del conocimiento previo.                                             | Paso 1 consulta `node_modules/next/dist/docs/`.                                                               |

---

## What is **not** in this spec

- Controles táctiles, gamepad virtual, mouse y móvil; HiDPI.
- Skins (classic/neon/retro).
- Sonido y música.
- Vidas extra, power-ups, monedas, combustible, disparos o enemigos móviles.
- Cueva con semilla fija o reto diario; selector de dificultad.
- HUD nativo de texto dentro del canvas y overlays de pausa/game over.
- Cambios de esquema Supabase o del contrato de motores.
- Tests automatizados.

Cada uno, si llega, va en su propio spec.

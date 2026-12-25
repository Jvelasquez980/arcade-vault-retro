# SPEC GJ-candela-02 — Juego real: CANDELA (variante: Deshielo contrarreloj) (motor TS nuevo + canvas en React)

> **Status:** Propuesto
> **Depends on:** SPEC 05, SPEC 06, SPEC 07
> **Date:** 2026-12-25
> **Variant:** 02 de 02 — contrarreloj sin fin con 1 vida: el calor de Candela derrite el hielo que pisa.
> **Objective:** Crear un motor TypeScript de CANDELA (saltos diagonales sobre un lago helado isométrico) registrado en `ENGINES`, publicado en el catálogo y con leaderboard en `/games/candela` y `/salon`.

---

## Por qué existe este spec

La sugerencia de partida era «Q\*bert: saltos diagonales en pirámide isométrica». CANDELA es un **juego original** que solo conserva el género (saltar en diagonal por casillas isométricas): nombre, protagonista, tablero, objetivo y arte son propios. No hay pirámide de cubos, ni objetivo de colorear casillas, ni personajes, textos o sonidos de Q\*bert, y no deben añadirse al implementar. La carpeta conserva el nombre de la sugerencia (`specs/game-jam/q-bert/`); el `id` del juego es `candela`.

Candela, un farolillo de papel con patas, cruza un lago helado recogiendo pavesas que alargan su tiempo. Su calor agrieta cada placa: volver sobre los propios pasos o quedarse quieta la hunde.

Diferencia con la variante 01 (Ronda de braseros): aquí no hay enemigos, niveles con mapa ni vidas. El peligro es el suelo que el propio jugador destruye, y se añade un salto largo.

No hay código ni assets que portar. Decisiones fijadas por el agente (no se reabren): `id` `candela`, título `CANDELA`, `cat` `ARCADE`, color `cyan`, `sort_order` 7 (el 6 está propuesto para `missile-command`), dificultad 4, tags `ISOMÉTRICO` y `CONTRARRELOJ`, 1 jugador, teclado y gamepad táctil. Canvas **640×540**, tablero de **7×7**. Sin sonido. Las reglas de abajo las define este spec.

---

## Scope

**In:**

- Motor `lib/games/candela/engine.ts`: sin globals de módulo mutables; exporta `candelaDef: GameEngineDef` con `createCandela(canvas, events) → GameController`.
- Módulo `lib/games/candela/ice.ts`: estado y reglas puras de las placas (agrietar, hundir, regenerar) y elección de celda para la pavesa.
- Entrada `candela` en `lib/games/registry.ts`.
- Clase `.cover-candela` en `app/globals.css`: agua oscura, placas de hielo en rombo y un farolillo, solo con gradientes y `clip-path`.
- Migración `add_game_candela` (`published = false`), luego `update` a `true` al verificar; registrarla en la tabla de `references/production/prod-setup.md`.
- Fondo estático (agua, brújula) en un canvas offscreen por instancia; rAF detenido en pausa (técnica de SPEC 13).
- HUD de React: puntaje, 1 vida, nivel (fase) y stats `time` ("TIEMPO") y `combo` ("COMBO").
- HUD nativo mínimo en canvas: barra de tiempo, indicador de recarga del salto largo y brújula.
- Controles: flechas, `WASD` y `Q/E/Z/C`; `Espacio` para el salto largo; `touch` con dpad y un botón de acción. `P` la maneja React.
- Leaderboard sin cambios de código (`submitScore`, `scores.game_id = 'candela'`).
- Actualizar `CLAUDE.md` y `references/implemented-games.md`.

**Out of scope (para specs futuras):**

- Skins neón y retro (agente `skin-designer`); esta entrega solo tiene la paleta clásica y no añade el id a `SKINNED_GAMES`.
- Sonido, música e imágenes externas; HiDPI.
- Enemigos, otros tableros, obstáculos, selector de dificultad, 2 jugadores.
- Cambios de esquema Supabase o del contrato de motores.
- Tests automatizados (no hay runner).

---

## Data model

Fila de catálogo:

    insert into public.games
      (id, title, short, long, cat, color, cover, players_min, players_max, controls, tags, difficulty, sort_order, published)
    values
      ('candela', 'CANDELA', 'Salta antes de que el hielo ceda.',
       'Candela es un farolillo de papel perdido en un lago helado. Salta en diagonal para recoger pavesas y ganar segundos, pero tu calor agrieta cada placa que pisas. Encadena pavesas para multiplicar los puntos y usa el salto largo para cruzar huecos.',
       'ARCADE', 'cyan', 'cover-candela', 1, 1, '{keyboard,touch}', '{ISOMÉTRICO,CONTRARRELOJ}', 4, 7, false);

Definición del motor:

    export const candelaDef: GameEngineDef = {
      width: 640, height: 540,
      initialLives: 1,
      showLevel: true,
      stats: [
        { key: "time", label: "TIEMPO", color: "cyan", format: "seconds" },
        { key: "combo", label: "COMBO", color: "yellow", format: "int" },
      ],
      touch: {
        dpad: {
          up: { key: "ArrowUp", code: "ArrowUp", label: "↗" },
          right: { key: "ArrowRight", code: "ArrowRight", label: "↘" },
          down: { key: "ArrowDown", code: "ArrowDown", label: "↙" },
          left: { key: "ArrowLeft", code: "ArrowLeft", label: "↖" },
        },
        actions: [{ key: " ", code: "Space", label: "SALTO" }],
      },
      create: createCandela,
    };

Estado interno (dentro de `createCandela`): `tiles: { state: "whole" | "cracked" | "sunk"; regenMs }[]` (49), `player { row, col, hop, facing, standMs }`, `queued` (máx. 1 acción), `longCdMs`, `ember { row, col, ageMs, golden }` o `null`, `embers` (total recogido), `combo`, `sinceEmberMs`, `timeMs`, `phase`, `score`, `endingMs`, `paused`, `finished`, `lastTime`, `rafId`, `destroyed`, `bg`.

Convenciones fijas (heredadas de SPEC 05):

- Eventos solo al cambiar el valor. Al iniciar o reiniciar: `onScore(0)`, `onLives(1)`, `onLevel(1)`, `onStat("time", 45)`, `onStat("combo", 1)`.
- `time` se emite redondeado hacia arriba a décimas, solo cuando cambia la décima.
- Game over: `onLives(0)` y luego `onGameOver(score)`; el motor deja de actualizar y de reaccionar a teclas. El último frame queda en el canvas.
- Se ignoran teclas con target `input/textarea/select` y los `keydown` con `repeat`; `preventDefault` en flechas y `Espacio` solo con juego activo y sin pausa. No se filtra `e.isTrusted`.
- Pausa, `blur` y `destroy` vacían `queued`; al reanudar se reinicia `lastTime`; `dt` capado a 50 ms.
- `destroy()` idempotente y seguro en StrictMode: cancela rAF y listeners (`keydown`, `blur`).
- Sin overlays de pausa ni game over en el canvas.

### Tablero y proyección

- Lago cuadrado de 7×7 placas, todas enteras al empezar. Celda `(row, col)`, ambas 0–6.
- Centro en pantalla: `x = 320 + (col − row) × 44`, `y = 130 + (col + row) × 24`. Rombo de 88×48 px y canto inferior de 14 px. Orden de dibujo por `row + col` ascendente.
- Candela empieza en `(3, 3)` mirando abajo-derecha. La primera pavesa está en `(3, 6)`.

### Reglas

- **Saltos:** `↑`/`W`/`E` = arriba-derecha (`row − 1`); `→`/`D`/`C` = abajo-derecha (`col + 1`); `↓`/`S`/`Z` = abajo-izquierda (`row + 1`); `←`/`A`/`Q` = arriba-izquierda (`col − 1`). Duran **150 ms**, con arco de 26 px. Durante un salto se guarda como máximo **1** acción.
- **Salto largo:** `Espacio` avanza **2 celdas** en la última dirección usada, por encima de la intermedia sin tocarla. Dura **240 ms**, con arco de 44 px, y se recarga en **3000 ms** desde el despegue. Pulsarlo sin recargar no hace nada.
- **Placas:**
  - Al despegar, la placa de origen baja un estado: entera → agrietada, agrietada → hundida.
  - Quedarse quieta también derrite: cada `standLimit` ms sobre la misma placa baja un estado. El contador vuelve a 0 al aterrizar y al cambiar de estado la placa.
  - `standLimit = max(700, 1500 − 100 × (fase − 1))` ms. En su último 40 % la placa tiembla como aviso.
  - Una placa hundida vuelve a estar entera tras `min(12000, 8000 + 500 × (fase − 1))` ms; durante el último segundo se dibuja traslúcida y sigue contando como agua. Las agrietadas no se reparan solas.
- **Caer al agua** termina la partida: aterrizar fuera del 7×7, aterrizar en una placa hundida o que se hunda la placa bajo Candela. Animación de 700 ms y game over.
- **Pavesas:** hay una como máximo. Se recoge al aterrizar en su celda; pasar por encima con el salto largo no cuenta.
  - La siguiente aparece 200 ms después, en una placa entera al azar a distancia Manhattan 3–6 de Candela. Si no hay, en cualquier placa no hundida distinta de la suya. Si tampoco hay, se reintenta cada 200 ms.
  - Si no se recoge en **8000 ms**, cambia de sitio con la misma regla y el combo vuelve a 1.
- **Tiempo:** empieza en **45 s** y tiene ese mismo tope. Cada pavesa suma `max(1.4, 3.0 − 0.2 × (fase − 1))` s. Al llegar a 0 termina la partida, incluso en pleno salto.
- **Combo:** empieza en 1. Recoger una pavesa dentro de los **4000 ms** siguientes a la anterior lo sube 1, hasta **5**. Si pasan más de 4000 ms, vuelve a 1. La primera pavesa de la partida se paga con combo 1.
- **Pavesa dorada:** cada décima pavesa (10, 20, 30…) es dorada: además de sus puntos, devuelve las 49 placas al estado entero.
- **Fase:** `1 + floor(pavesas / 10)`; sube al recoger la dorada. No hay fase final ni victoria.

Puntuación:

| Acción         | Puntos                                                          |
| -------------- | --------------------------------------------------------------- |
| Pavesa normal  | 50 × combo (combo ya actualizado): de 50 a 250                  |
| Pavesa dorada  | 250 fijos; actualiza el combo igual que una normal              |
| Saltar         | 0; el puntaje solo depende de las pavesas                       |

Paleta clásica (constante `PALETTE` del motor): agua `#04101f`, hielo entero `#bfeaff`, hielo agrietado `#6fa6c9`, grietas `#12314d`, canto `#3c7ea6`, pavesa `#ff8a3d`, pavesa dorada `#ffe066`, papel de Candela `#fff1c9` con contorno `#5a2a10`.

Candela se dibuja como un óvalo de papel de 26×30 px con tres nervaduras horizontales, asa arriba, dos patas cortas y llama dentro. La placa agrietada se distingue por tres líneas quebradas además del color. La pavesa es una chispa de cuatro puntas que flota 6 px y parpadea en sus últimos 2 s.

---

## Implementation plan

1. Leer `node_modules/next/dist/docs/01-app/` según `AGENTS.md`, `lib/games/types.ts` y `lib/games/frogger/engine.ts` (patrón de saltos, offscreen y pausa). Añadir `.cover-candela` y la migración `add_game_candela` con `published = false`. Verificar: `execute_sql` muestra la fila con `sort_order` 7; `npm run build`.
2. Crear `ice.ts` con las transiciones de placa y la elección de celda. Verificar: `npm run lint`.
3. Crear `engine.ts` con tablero, saltos, salto largo y caída, y exportar `candelaDef`. Verificar: `npm run lint` y `npm run build`.
4. Registrar en `lib/games/registry.ts`. Verificar: `/games/candela/jugar` carga; pisar dos veces una placa la hunde.
5. Añadir pavesas, tiempo, combo, fases y puntuación. Verificar en navegador: combo 1→5, pavesa dorada en la décima y fin por tiempo.
6. Verificar pausa (botón y `P`), FIN, "JUGAR DE NUEVO", dpad y botón táctil, 375 y 1280 px, consola limpia.
7. `update games set published = true where id = 'candela'`. Verificar: tarjeta en `/games` y home, ficha, guardado, top 10 y pestaña en `/salon`. Borrar las filas de prueba de `scores`.
8. Actualizar `CLAUDE.md`, `references/implemented-games.md` y la tabla de `prod-setup.md`; `npm run lint` y `npm run build`.

---

## Acceptance criteria

- [ ] `npm run lint` y `npm run build` terminan sin errores.
- [ ] `games` contiene `candela` con `published = true` y los metadatos del spec; `get_advisors` sin nuevas advertencias.
- [ ] Tarjeta, ficha y home muestran el juego desde la BD (cian, dificultad 4, tags `ISOMÉTRICO`/`CONTRARRELOJ`).
- [ ] El canvas 640×540 no desborda a 375 px ni a 1280 px.
- [ ] Las cuatro direcciones coinciden con la brújula con flechas, `WASD`, `Q/E/Z/C` y dpad; flechas y `Espacio` no hacen scroll.
- [ ] La partida empieza en `(3, 3)`, con 49 placas enteras, 45 s y la pavesa en `(3, 6)`.
- [ ] Despegar agrieta una placa entera y hunde una agrietada.
- [ ] En fase 1, quedarse quieta 1500 ms agrieta la placa y 1500 ms más la hunde y termina la partida.
- [ ] Una placa hundida vuelve entera a los 8 s en fase 1; aterrizar en ella antes termina la partida.
- [ ] El salto largo avanza 2 celdas, no altera la intermedia y no se repite antes de 3000 ms.
- [ ] Salir del tablero termina la partida.
- [ ] Cinco pavesas seguidas, cada una dentro de 4000 ms, suman 50, 100, 150, 200 y 250.
- [ ] Una pavesa no recogida en 8000 ms cambia de sitio y deja el combo en 1.
- [ ] La décima pavesa es dorada: suma 250, restaura las 49 placas y sube a fase 2.
- [ ] Cada pavesa suma 3.0 s en fase 1 y 2.8 s en fase 2, sin superar 45 s ni bajar de 1.4 s por pavesa.
- [ ] Al caer o agotar el tiempo se emite `onLives(0)`, luego `onGameOver`, y se abre el modal con el puntaje correcto.
- [ ] Pausa (botón y `P`) congela reloj, placas, pavesa y saltos, sin rAF activo; reanudar no produce saltos de tiempo.
- [ ] Escribir en el modal (incluidos espacio y letras) no mueve a Candela.
- [ ] Guardar inserta una sola fila con `game_id = 'candela'`; aparece en el top 10 de la ficha y en `/salon`.
- [ ] "JUGAR DE NUEVO" empieza limpio: puntaje 0, 45 s, fase 1, combo 1 y todas las placas enteras.
- [ ] En StrictMode no hay doble loop ni listeners duplicados.
- [ ] Asteroids, Tetris, Arkanoid, Snake y Frogger sin regresión.
- [ ] Sin errores ni warnings de hydration en `/games/candela/jugar`.
- [ ] `CLAUDE.md` y `references/implemented-games.md` incluyen el juego.

---

## Decisions

- **Sí:** juego original del género de saltos isométricos; **No:** nombre, personajes, pirámide, objetivo de colorear casillas ni arte de Q\*bert, que pertenecen a sus titulares.
- **Sí:** el jugador destruye su propio suelo; genera tensión sin IA enemiga y da identidad propia.
- **Sí:** 1 vida y reloj con recompensa; partidas cortas y comparables.
- **Sí:** quedarse quieta derrite la placa; **No:** permitir esperar sin riesgo a que se regenere el lago.
- **Sí:** salto largo con recarga de 3 s; es la salida cuando las placas vecinas están hundidas.
- **Sí:** pavesa dorada que restaura el lago cada 10; evita que el azar acumule un tablero sin salida.
- **Sí:** puntos solo por pavesas; **No:** puntos por salto, premiaría dar vueltas.
- **Sí:** usar `showLevel` para la fase; **No:** ampliar el contrato con otra etiqueta.
- **Sí:** primitivas de canvas; **No:** sprites ni audio externos.
- **Sí:** `sort_order` 7; **No:** 6, ya propuesto para `missile-command`.
- **Sí:** publicar al final; **No:** tablas o columnas nuevas.

---

## Risks

| Risk                                                                 | Mitigation                                                                                          |
| -------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- |
| Las flechas rectas confunden y aquí un error es mortal.              | Brújula permanente, teclas `Q/E/Z/C` y etiquetas táctiles diagonales.                               |
| Pavesa inalcanzable por placas hundidas.                             | Salto largo, regeneración de placas y cambio de sitio a los 8 s.                                    |
| La placa se regenera justo al aterrizar y parece injusto.            | La placa es agua hasta estar entera; el último segundo se dibuja traslúcido.                        |
| Hielo entero y agrietado difíciles de distinguir.                    | Se diferencian por grietas dibujadas, no solo por color.                                            |
| Emitir el tiempo provoca demasiados renders de React.                | Se emite por décimas, como máximo 10 veces por segundo.                                             |
| `Espacio` activa un botón enfocado de la página.                     | `preventDefault` con juego activo; comprobarlo tras pulsar pausa y reanudar.                        |
| `dt` grande tras pausa o cambio de pestaña hunde la placa.           | `lastTime` reiniciado y `dt` capado a 50 ms.                                                        |
| Doble loop o listeners por StrictMode.                               | `destroy` idempotente y criterio de aceptación.                                                     |
| Next 16 difiere del conocimiento previo.                             | El paso 1 consulta `node_modules/next/dist/docs/`.                                                  |

---

## What is **not** in this spec

- Skins neón y retro; HiDPI.
- Sonido, música e imágenes externas.
- Braseros, polillas, nubes, vidas múltiples y mapas por nivel (variante 01).
- Obstáculos, otros tableros, selector de dificultad y modo de 2 jugadores.
- Cambios de esquema Supabase o del contrato de motores.
- Tests automatizados.

Cada uno, si llega, va en su propio spec.

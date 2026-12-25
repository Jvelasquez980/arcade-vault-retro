# SPEC GJ-candela-01 — Juego real: CANDELA (variante: Ronda de braseros) (motor TS nuevo + canvas en React)

> **Status:** Propuesto
> **Depends on:** SPEC 05, SPEC 06, SPEC 07
> **Date:** 2026-12-25
> **Variant:** 01 de 02 — arcade por niveles con 3 vidas: llevar fuego de la hoguera a los braseros esquivando polillas.
> **Objective:** Crear un motor TypeScript de CANDELA (saltos diagonales sobre islas isométricas) registrado en `ENGINES`, publicado en el catálogo y con leaderboard en `/games/candela` y `/salon`.

---

## Por qué existe este spec

La sugerencia de partida era «Q\*bert: saltos diagonales en pirámide isométrica». CANDELA es un **juego original** que solo conserva el género (saltar en diagonal por casillas isométricas): nombre, protagonista, enemigos, tableros, objetivo y arte son propios. No hay pirámide de cubos, ni casillas que cambian de color al pisarlas, ni personajes, textos o sonidos de Q\*bert, y no deben añadirse al implementar. La carpeta conserva el nombre de la sugerencia (`specs/game-jam/q-bert/`); el `id` del juego es `candela`.

El jugador es Candela, un farolillo de papel con patas. Su llama se gasta con cada salto: recarga en la hoguera y enciende todos los braseros de la isla antes de que acabe el tiempo.

Diferencia con la variante 02 (Deshielo): aquí hay niveles, enemigos, 3 vidas y suelo permanente; allí hay una sola vida, sin enemigos, y el propio suelo se derrite.

No hay código ni assets que portar. Decisiones fijadas por el agente (no se reabren): `id` `candela`, título `CANDELA`, `cat` `ARCADE`, color `yellow`, `sort_order` 7 (el 6 está propuesto para `missile-command`), dificultad 3, tags `ISOMÉTRICO` y `FUEGO`, 1 jugador, teclado y dpad táctil. Canvas **640×540**, tableros de **7×7**. Sin sonido. Las reglas de abajo las define este spec.

---

## Scope

**In:**

- Motor `lib/games/candela/engine.ts`: sin globals de módulo mutables; exporta `candelaDef: GameEngineDef` con `createCandela(canvas, events) → GameController`.
- Módulo `lib/games/candela/levels.ts`: los 5 mapas literales de este spec y su tipo.
- Módulo `lib/games/candela/iso.ts`: funciones puras `cellToScreen(row, col)`, vecinos transitables y BFS de distancias.
- Entrada `candela` en `lib/games/registry.ts`.
- Clase `.cover-candela` en `app/globals.css`: fondo nocturno, tres rombos isométricos y un farolillo amarillo, solo con gradientes y `clip-path`.
- Migración `add_game_candela` (`published = false`), luego `update` a `true` al verificar; registrarla en la tabla de `references/production/prod-setup.md`.
- Fondo estático (islas, brújula) en un canvas offscreen por instancia, regenerado al cambiar de nivel; rAF detenido en pausa (técnica de SPEC 13).
- HUD de React: puntaje, vidas, nivel y stat `flame` ("LLAMA").
- HUD nativo mínimo en canvas: barra de tiempo, barra de llama y brújula de direcciones.
- Controles: flechas, `WASD` y `Q/E/Z/C`; `touch` con dpad. `P` la maneja React.
- Leaderboard sin cambios de código (`submitScore`, `scores.game_id = 'candela'`).
- Actualizar `CLAUDE.md` y `references/implemented-games.md`.

**Out of scope (para specs futuras):**

- Skins neón y retro (agente `skin-designer`); esta entrega solo tiene la paleta clásica y no añade el id a `SKINNED_GAMES`.
- Sonido, música e imágenes externas; HiDPI.
- Editor de niveles, niveles aleatorios, power-ups, jefes, 2 jugadores.
- Cambios de esquema Supabase o del contrato de motores.
- Tests automatizados (no hay runner).

---

## Data model

Fila de catálogo:

    insert into public.games
      (id, title, short, long, cat, color, cover, players_min, players_max, controls, tags, difficulty, sort_order, published)
    values
      ('candela', 'CANDELA', 'Lleva el fuego y enciende la noche.',
       'Guía a Candela, un farolillo de papel, saltando en diagonal por islas flotantes. Recarga la llama en la hoguera y enciende todos los braseros antes de que acabe el tiempo. Cuidado con las polillas: persiguen la luz. Tienes 3 vidas.',
       'ARCADE', 'yellow', 'cover-candela', 1, 1, '{keyboard,touch}', '{ISOMÉTRICO,FUEGO}', 3, 7, false);

Definición del motor:

    export const candelaDef: GameEngineDef = {
      width: 640, height: 540,
      initialLives: 3,
      showLevel: true,
      stats: [{ key: "flame", label: "LLAMA", color: "yellow", format: "int" }],
      touch: {
        dpad: {
          up: { key: "ArrowUp", code: "ArrowUp", label: "↗" },
          right: { key: "ArrowRight", code: "ArrowRight", label: "↘" },
          down: { key: "ArrowDown", code: "ArrowDown", label: "↙" },
          left: { key: "ArrowLeft", code: "ArrowLeft", label: "↖" },
        },
      },
      create: createCandela,
    };

Estado interno (dentro de `createCandela`): `level`, `map`, `lit: Set<number>` (braseros encendidos), `scored: Set<number>` (braseros ya premiados), `player { row, col, hop, invulnMs }`, `queued` (máx. 1 salto), `flame`, `chain`, `moths[]`, `clouds[]`, `timeMs`, `phase` (`"play" | "dying" | "clear"`), `phaseMs`, `score`, `lives`, `extraGiven`, `paused`, `finished`, `lastTime`, `rafId`, `destroyed`, `bg`.

Convenciones fijas (heredadas de SPEC 05):

- Eventos solo al cambiar el valor. Al iniciar o reiniciar: `onScore(0)`, `onLives(3)`, `onLevel(1)`, `onStat("flame", 12)`.
- `onStat("flame", 0)` oculta el stat en React por contrato; la barra del canvas sigue visible y vacía.
- Game over: `onLives(0)` y luego `onGameOver(score)`; el motor deja de actualizar y de reaccionar a teclas. El último frame queda en el canvas.
- Se ignoran teclas con target `input/textarea/select` y los `keydown` con `repeat`; `preventDefault` en flechas solo con juego activo y sin pausa. No se filtra `e.isTrusted`.
- Pausa, `blur` y `destroy` vacían `queued`; al reanudar se reinicia `lastTime`; `dt` capado a 50 ms.
- `destroy()` idempotente y seguro en StrictMode: cancela rAF y listeners (`keydown`, `blur`).
- Sin overlays de pausa ni game over en el canvas.

### Tablero y proyección

- Celda `(row, col)`, ambas 0–6. Centro en pantalla: `x = 320 + (col − row) × 44`, `y = 130 + (col + row) × 24`. Rombo de 88×48 px y canto inferior de 22 px.
- Orden de dibujo por `row + col` ascendente.
- Leyenda: `#` suelo, `.` vacío, `H` hoguera, `B` brasero, `S` inicio. Todas menos `.` son transitables.

Mapas (nivel `n` usa el mapa `((n − 1) mod 5) + 1`):

    Mapa 1     Mapa 2     Mapa 3     Mapa 4     Mapa 5
    ..###..    B##.##B    B##B##B    B###...    B#...#B
    .##B##.    #.###.#    #..#..#    #.##.##    ##.#.##
    ###.###    ###.###    #..#..#    ####.#B    .#####.
    #B#H#B#    .##H##.    B##H##B    .##H##.    .B#H#B.
    ###.###    ###.###    #..#..#    B#.####    .#####.
    .##S##.    #.#S#.#    #..#..#    ##.##.#    ##.#.##
    ..###..    B##.##B    ###S###    ...S##B    B#.S.#B

Braseros por mapa: 3, 4, 5, 4 y 6. Todos los mapas son conexos y ningún brasero está a más de 6 saltos de la hoguera.

### Reglas

- **Saltos:** `↑`/`W`/`E` = arriba-derecha (`row − 1`); `→`/`D`/`C` = abajo-derecha (`col + 1`); `↓`/`S`/`Z` = abajo-izquierda (`row + 1`); `←`/`A`/`Q` = arriba-izquierda (`col − 1`). La brújula de la esquina inferior izquierda muestra las cuatro flechas.
- Cada salto dura **160 ms**, con arco de 26 px. Durante un salto se guarda como máximo **1** pulsación.
- Saltar al vacío no está permitido: Candela no se mueve, tiembla 120 ms, y no gasta llama ni vida.
- **Llama:** máximo **12**, valor inicial 12. Cada salto completado resta 1, mínimo 0. Caer en la hoguera la devuelve a 12 y pone `chain = 0`. Con llama 0 se puede saltar, pero no encender.
- **Encender:** al caer en un brasero apagado con llama ≥ 1 (tras restar el salto), se enciende sin coste adicional.
- **Tiempo:** `max(36, 60 − 4 × (nivel − 1))` segundos por nivel. Al llegar a 0 se pierde una vida y el reloj vuelve a su valor inicial.
- **Polillas:** saltan a una celda vecina cada `max(480, 900 − 60 × (nivel − 1))` ms, con salto de 200 ms.
  - Con llama ≥ 1 siguen el camino más corto (BFS) hacia Candela; con llama 0 eligen vecina al azar.
  - Cantidad: 1 en niveles 1–2, 2 en niveles 3–5, 3 desde el nivel 6. Aparecen a los 2, 8 y 14 s de juego del nivel (o desde el último reinicio por vida), en la celda transitable más lejana por BFS.
- **Nubes:** saltan a una vecina al azar cada 1400 ms, con salto de 300 ms. 0 en el nivel 1, 1 en niveles 2–4, 2 desde el nivel 5. Aparecen a los 5 y 11 s, en la celda más lejana.
  - Al caer en un brasero encendido lo apagan. Al tocar a Candela ponen la llama a 0 y se retiran; reaparecen a los 5 s. No quitan vidas.
- **Contacto:** hay contacto si ambos ocupan la misma celda lógica o intercambian celdas durante saltos simultáneos. La celda lógica pasa del origen al destino a mitad del salto.
- **Perder vida** (polilla o tiempo): animación de 900 ms; Candela vuelve a `S` con llama 12, `chain = 0` y **1500 ms** de invulnerabilidad frente a polillas y nubes. Se retiran los enemigos y se reinicia su calendario. Los braseros encendidos se conservan.
- **Nivel superado:** todos los braseros encendidos a la vez. Pausa de 1200 ms y siguiente nivel con llama 12. No hay nivel final.

Puntuación:

| Acción                                | Puntos                                                                                                       |
| ------------------------------------- | ------------------------------------------------------------------------------------------------------------ |
| Encender un brasero por primera vez   | 100 + 50 × `chain`; después `chain` sube 1. `chain` = braseros nuevos seguidos sin volver a la hoguera       |
| Reencender un brasero apagado         | 25 (no altera `chain`)                                                                                       |
| Nivel superado                        | 500 + 100 × min(nivel, 10)                                                                                   |
| Tiempo sobrante                       | 10 por segundo entero                                                                                        |
| Vida extra                            | Una sola vez por partida, al alcanzar 10 000 puntos; máximo 4 vidas                                          |

Paleta clásica (constante `PALETTE` del motor): fondo `#070818`, suelo `#34406b`, cantos `#1d2546` y `#151b36`, hoguera `#ff7a2f`, brasero apagado `#7c86a8`, llama `#ffd23f`, papel de Candela `#fff1c9`, polilla `#c9a6ff`, nube `#8fd3ff`.

Candela se dibuja como un óvalo de papel de 26×30 px con tres nervaduras horizontales, asa arriba, dos patas cortas y la llama visible dentro; su halo mide `18 + 3 × flame` px de radio. Polilla: dos alas triangulares que baten y cuerpo fino. Nube: tres círculos y dos gotas.

---

## Implementation plan

1. Leer `node_modules/next/dist/docs/01-app/` según `AGENTS.md`, `lib/games/types.ts` y `lib/games/frogger/engine.ts` (patrón de saltos, offscreen y pausa). Añadir `.cover-candela` y la migración `add_game_candela` con `published = false`. Verificar: `execute_sql` muestra la fila con `sort_order` 7; `npm run build`.
2. Crear `iso.ts` y `levels.ts`. Verificar: `npm run lint`; 5 mapas de 7×7 con una `H` y una `S`.
3. Crear `engine.ts` con tablero, proyección, saltos, llama y braseros, y exportar `candelaDef`. Verificar: `npm run lint` y `npm run build`.
4. Registrar en `lib/games/registry.ts`. Verificar: `/games/candela/jugar` carga y se puede completar el nivel 1 sin enemigos.
5. Añadir tiempo, polillas, nubes, vidas, niveles y puntuación. Verificar en navegador: polilla y tiempo quitan una vida; la nube solo apaga.
6. Verificar pausa (botón y `P`), FIN, "JUGAR DE NUEVO", dpad táctil, 375 y 1280 px, consola limpia.
7. `update games set published = true where id = 'candela'`. Verificar: tarjeta en `/games` y home, ficha, guardado, top 10 y pestaña en `/salon`. Borrar las filas de prueba de `scores`.
8. Actualizar `CLAUDE.md`, `references/implemented-games.md` y la tabla de `prod-setup.md`; `npm run lint` y `npm run build`.

---

## Acceptance criteria

- [ ] `npm run lint` y `npm run build` terminan sin errores.
- [ ] `games` contiene `candela` con `published = true` y los metadatos del spec; `get_advisors` sin nuevas advertencias.
- [ ] Tarjeta, ficha y home muestran el juego desde la BD (amarillo, dificultad 3, tags `ISOMÉTRICO`/`FUEGO`).
- [ ] El canvas 640×540 no desborda a 375 px ni a 1280 px.
- [ ] Las cuatro direcciones coinciden con la brújula con flechas, `WASD`, `Q/E/Z/C` y dpad; las flechas no hacen scroll.
- [ ] Saltar al vacío no mueve a Candela ni cambia llama o vidas.
- [ ] La llama empieza en 12, baja 1 por salto, no baja de 0 y vuelve a 12 en la hoguera.
- [ ] Con llama 0 no se enciende un brasero y las polillas dejan de perseguir.
- [ ] Tres braseros nuevos seguidos sin volver a la hoguera suman 100, 150 y 200; reencender suma 25.
- [ ] Superar el nivel 1 suma 600 más 10 por segundo entero sobrante y abre el nivel 2 con el mapa 2.
- [ ] El reloj dura 60 s en el nivel 1, 56 s en el 2 y nunca menos de 36 s.
- [ ] Una polilla quita exactamente 1 vida, también al cruzarse en pleno salto; hay 1500 ms de invulnerabilidad al reaparecer.
- [ ] La nube apaga braseros y deja la llama en 0 sin quitar vidas.
- [ ] La vida extra se concede una sola vez, a los 10 000 puntos.
- [ ] Al perder la última vida se emite `onLives(0)`, luego `onGameOver`, y se abre el modal con el puntaje correcto.
- [ ] Pausa (botón y `P`) congela reloj, enemigos y saltos, sin rAF activo; reanudar no produce saltos de tiempo.
- [ ] Escribir en el modal (incluidas flechas y letras) no mueve a Candela.
- [ ] Guardar inserta una sola fila con `game_id = 'candela'`; aparece en el top 10 de la ficha y en `/salon`.
- [ ] "JUGAR DE NUEVO" empieza limpio: puntaje 0, 3 vidas, nivel 1, llama 12, braseros apagados.
- [ ] En StrictMode no hay doble loop ni listeners duplicados.
- [ ] Asteroids, Tetris, Arkanoid, Snake y Frogger sin regresión.
- [ ] Sin errores ni warnings de hydration en `/games/candela/jugar`.
- [ ] `CLAUDE.md` y `references/implemented-games.md` incluyen el juego.

---

## Decisions

- **Sí:** juego original del género de saltos isométricos; **No:** nombre, personajes, pirámide, cambio de color de casillas ni arte de Q\*bert, que pertenecen a sus titulares.
- **Sí:** objetivo de transportar fuego con llama limitada; obliga a planear rutas y da identidad propia.
- **Sí:** quedarse sin llama despista a las polillas; convierte un fallo en opción táctica.
- **Sí:** el vacío bloquea el salto; **No:** caídas mortales, porque la presión ya viene del reloj y los enemigos, y las caídas son el eje de la variante 02.
- **Sí:** 5 mapas literales en bucle; **No:** generación aleatoria, para que los puntajes sean comparables.
- **Sí:** direcciones giradas 45° en sentido horario y teclas `Q/E/Z/C` como alternativa diagonal exacta.
- **Sí:** `chain` solo con braseros nuevos; **No:** premiar reencendidos con cadena, evitaría avanzar para acumular puntos.
- **Sí:** primitivas de canvas; **No:** sprites ni audio externos.
- **Sí:** `sort_order` 7; **No:** 6, ya propuesto para `missile-command`.
- **Sí:** publicar al final; **No:** tablas o columnas nuevas.

---

## Risks

| Risk                                                                   | Mitigation                                                                                        |
| ---------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| Las flechas rectas confunden en un tablero diagonal.                   | Brújula permanente en el canvas y teclas `Q/E/Z/C`; las etiquetas táctiles declaran la diagonal.  |
| Una polilla y Candela se cruzan sin detectarse.                        | Regla explícita de intercambio de celdas, además de la celda lógica compartida.                   |
| Una nube alarga el nivel apagando el último brasero.                   | Se mueve al azar cada 1400 ms, hay 2 como máximo y el reloj acota el nivel.                       |
| Acumular puntos con reencendidos.                                      | Solo 25 puntos, sin cadena y limitados por reloj y vidas.                                         |
| El stat LLAMA desaparece al valer 0.                                   | Comportamiento del contrato; la barra del canvas muestra el estado vacío.                         |
| Coste de dibujar halos y bloques cada frame.                           | Tablero en offscreen por nivel y halos con gradiente, sin `shadowBlur`.                           |
| `dt` grande tras pausa o cambio de pestaña.                            | `lastTime` reiniciado y `dt` capado a 50 ms.                                                      |
| Doble loop o listeners por StrictMode.                                 | `destroy` idempotente y criterio de aceptación.                                                   |
| Next 16 difiere del conocimiento previo.                               | El paso 1 consulta `node_modules/next/dist/docs/`.                                                |

---

## What is **not** in this spec

- Skins neón y retro; HiDPI.
- Sonido, música e imágenes externas.
- Suelo que se derrite, contrarreloj y salto largo (variante 02).
- Niveles aleatorios, editor, power-ups, jefes y modo de 2 jugadores.
- Cambios de esquema Supabase o del contrato de motores.
- Tests automatizados.

Cada uno, si llega, va en su propio spec.

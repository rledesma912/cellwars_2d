---
id: F013
type: feature
status: draft           # draft → approved → in-progress → done (as-built)
superseded_by:
links: { gdd: [G001], decisions: [D0003, D0005], spike: }
updated: 2026-12-15
---

# Feature 013: borde de plataforma

- Origen: pedido del desarrollador, 2026-12-15, con captura de Elyon parado en el aire al borde de un piso. GDD `vision.md`, pilar "Control preciso y deliberado".
- Vía: completa (toca el motor, el nodo, la animación, el arte y el debug; tiene `[feel]`)
- Spike: no hace falta. La técnica es conocida, se simuló con la física real y todo se ajusta en el `.tres`.
- Depende de F012 (PR #34): las dos tocan `player.gd` y `player_animation.gd`. La implementación empieza con F012 ya en `develop`.

## Objetivo

Que Elyon nunca quede parado en el aire al borde de una plataforma: o tiene los dos pies apoyados, o se está cayendo.

**Por qué pasa hoy.** Para Godot, Elyon es una caja de 34 px de ancho, y alcanza con que 1 px de esa caja toque el piso para que esté apoyado. Así su centro puede quedar hasta 17 px más allá del borde. Parado, los pies ocupan de 15 px atrás a 19 px adelante del centro: con el centro pasado 17 px, ninguno está sobre el piso.

## Cómo lo resuelven otros juegos

Leído en el código publicado de cada uno:

| Juego | Qué hace |
|---|---|
| Prince of Persia (SDLPoP, `seg005.c` y `seg006.c`) | Mira **un solo punto**, el del peso: si ahí no hay piso, cae. El paso cuidadoso mide la distancia y termina justo en el borde. Que lo **empujen** fuera del borde es una secuencia aparte (`kid_pushed_off_ledge`) |
| Sonic 1 (desensamblado, `01 Sonic.asm`) | Busca piso en **dos puntos**, a 9 px de cada lado. Si el centro ya está sobre el vacío y Sonic está quieto, muestra una pose de equilibrio |
| Celeste (`Player.cs`) | Caja **angosta** (8 px). Quieto al borde, muestra una pose de borde, distinta de frente y de espaldas. En algunos movimientos corre al personaje hasta 4 px para que no se trabe en una esquina |

Se toma de Prince of Persia que el centro decida si cae y que el empujón sea distinto de frenar; de Sonic, mirar el piso en dos puntos; y de Celeste, correr el cuerpo unos píxeles en la esquina. No se achica la caja: también decide el choque con paredes y hasta dónde llega un salto.

## Las reglas

**d** es cuánto pasó el centro de Elyon del borde: negativo, adentro; positivo, sobre el vacío.

1. **El jugador decide caerse.** Con la dirección apretada hacia el vacío, Elyon sigue y cae.
2. **Sin dirección hacia el vacío, el borde lo retiene.** Frena para que asome como mucho un cuarto del cuerpo, pierde el equilibrio un instante y da un paso hasta tener los dos pies en el piso. Si suelta más tarde, frena casi en seco y vuelve desde donde quedó. Si suelta cuando ya no le queda ningún pie apoyado, cae: volver desde ahí sería caminar por el aire.
3. **Lo que no controla el jugador no se retiene.** Rodar y, cuando exista, un golpe que lo empuja lo pueden tirar.
4. **Al caer sobre una esquina decide el centro.** Si casi todo el cuerpo está afuera, la roza y sigue cayendo, salvo que vaya hacia la plataforma.

| Situación | Qué pasa |
|---|---|
| Parado | Nunca queda con un pie en el aire: da un paso hacia la plataforma hasta apoyar los dos |
| Corre y suelta | Frena en el borde y acomoda los pies |
| Corre sin soltar | Cae, como hoy |
| Salta y cae en la esquina | Yendo hacia la plataforma, se sube; si no, la roza y sigue cayendo |
| Rueda | Conserva la velocidad: si llega al borde, cae girando y se endereza en el aire; si termina antes, acomoda los pies |
| Recibe un empujón (a futuro) | Fuerte, lo tira; débil, queda arriba y acomoda los pies |

## Fuera de alcance

- **El disparo enemigo que lo tira hacia atrás.** Todavía no hay enemigos ni daño. Esta feature deja lista la regla (AC06). Cuánto empuja un golpe, la pérdida de control, la pose de caer de espaldas y morir en el borde van al spike de combate (anotado en `backlog.md`).
- Pose de equilibrio al borde (el desarrollador eligió retroceder, 2026-12-15), colgarse de bordes y trepar.
- Cambiar la caja de 34 × 82, la altura del salto, la carrera, el coyote time o el jump buffer.
- El cuerpo muerto que asoma por un borde.

## Criterios de aceptación

Valores de la tabla de tuning, pasos de 1/60 s. El vacío está a la derecha; a la izquierda vale lo mismo, espejado.

Lógica pura (`game/systems/player/`):

- F013-AC01 [unit] **De qué lado falta piso.** Con piso bajo los dos pies, no hay borde. Con piso bajo uno solo, el vacío está del otro lado. Sin piso bajo ninguno de los dos pero sí bajo el centro, no hay que acomodarse.
- F013-AC02 [unit] **Retener.** Quieto, frenando o recuperándose, sin apretar hacia el vacío y con d ≤ `ledge_max_overhang`:
  - si todavía avanza, frena con su desaceleración normal, o más fuerte si hace falta para detenerse en d = `ledge_stop_overhang`, sin pasar de `run_speed` / `ledge_brake_time`; d nunca pasa de `ledge_max_overhang`;
  - de frente al vacío, ya detenido, espera `ledge_catch_time` y se desplaza hacia la plataforma a `ledge_settle_speed`, hasta d = −`ledge_foot_reach` exacto;
  - de espaldas al vacío no frena ni espera: si con su envión no alcanza a apoyar los dos pies, se desplaza a `ledge_forward_speed` (o a su velocidad, si es mayor) hasta ese mismo punto;
  - hasta 3 px de más en el pie de adelante cuentan como apoyado: no se acomoda.
- F013-AC03 [unit] **Dejar caer.** No retiene ni frena:
  - con la dirección apretada hacia el vacío;
  - si suelta con d > `ledge_max_overhang` y no se mueve hacia la plataforma.
- F013-AC04 [unit] **No quedarse flotando al salir.** Corriendo, rodando o frenando hacia el vacío con d > `ledge_max_overhang`, se desplaza al menos a `ledge_drop_speed`. Su velocidad propia no cambia: a 43 px/s sale empujado, pero cae con 43 px/s.
- F013-AC05 [unit] **Caer sobre una esquina:**
  - d = 4 → aterriza;
  - d = 5, cayendo derecho o hacia la derecha → roza: no aterriza y la altura de la caída sigue sumando;
  - d = 5, moviéndose o apretando hacia la izquierda → aterriza, y termina de subirse aunque suelte.
- F013-AC06 [unit] **Solo se retiene lo previsto.** Quieto, frenando y recuperándose son los únicos estados que se retienen. Correr, rodar, girar, preparar el salto, en el aire y morir no, y un estado nuevo, como el de un golpe, tampoco salvo que se lo agregue a propósito.
- F013-AC07 [unit] **Animación al acomodarse:** de frente al vacío, `borde_retroceder`; de espaldas, `borde_adelantar`. El cuadro sale de la **distancia que falta** y no del tiempo: el primero durante `ledge_catch_time` (`borde_adelantar` empieza directo en el segundo si se está moviendo, y si está quieto muestra el primero un solo paso de física); después uno por cada cuarto del recorrido; al llegar, el último durante 0,08 s (`borde_adelantar`, 0,05 s). Hay tres largos de paso (8, 16 y 23 px), más uno de 30 px para `borde_adelantar`, y se usa el más parecido al recorrido. Así los pies no patinan.
- F013-AC08 [unit] **Animación al caer rodando:** si dejó el piso rodando, en el aire sigue `rodar_caer` desde el cuadro que continúa la vuelta, a `roll_fall_time` / 5 por cuadro, y después `caer` (o `caer_largo`). Si recién empezaba a inclinarse (primer cuadro de `rodar`), o si dejó el piso de otra forma, va directo a `caer`.

En el juego:

- F013-AC09 [manual] **Parado:** en cualquier borde, de frente o de espaldas al vacío, Elyon termina quieto con los dos pies sobre el piso, sin temblar ni ir y venir.
- F013-AC10 [manual] **Corriendo y soltando:** si suelta con el centro a 4 px del borde o menos, no cae. Si suelta a 12 px del borde o antes, asoma como mucho un cuarto del cuerpo. Desde que suelta hasta tener los dos pies apoyados pasan menos de 0,35 s.
- F013-AC11 [manual] **Corriendo sin soltar:** cae, y desde que el centro pasa 4 px del borde tarda como mucho 5 pasos en dejar el piso, también con el stick a medias.
- F013-AC12 [manual] **Saltar desde el borde:** el salto corriendo llega igual de lejos y sale igual de tarde que antes. Acomodarse se interrumpe al instante con saltar, correr o darse vuelta, y se puede disparar mientras tanto: el tiro sale, y la pose de disparo se ve al terminar el paso, para que Elyon no patine.
- F013-AC13 [manual] **Llegar saltando:** lo que hoy se alcanza yendo hacia la plataforma se sigue alcanzando. Si toca justo en la esquina, entra de corrido: queda quieto en menos de 0,25 s. Las 3 salas de prueba se recorren enteras.
- F013-AC14 [manual] **Rozar una esquina:** al caer pegado a un borde sin ir hacia él, sigue de largo sin frenarse ni mostrar el aterrizaje.
- F013-AC15 [manual] **Rodando:** si llega al borde, cae. Si termina de rodar cerca, acomoda los pies.
- F013-AC16 [manual] **Pasar de sala:** el límite de la pantalla no es un borde. Pasar de sala, o quedarse parado justo en el paso, funciona como hoy.
- F013-AC17 [manual] **Debug:** F3 muestra de qué lado está el vacío y si se está acomodando, saliendo del borde o rozando.
- F013-AC18 [feel] Frenar y acomodarse al borde se ve natural y no se siente como que el juego le saca el control al jugador.
- F013-AC19 [feel] Caerse por un borde se siente justo: pasa cuando uno lo hizo, y nunca por frenar cerca.

Arte (ver "Arte"):

- F013-AC20 [unit] `elyon_frames.tres` tiene `borde_retroceder`, `borde_adelantar` y `rodar_caer`, con cuadros de 144 × 144.
- F013-AC21 [feel] `borde_retroceder` y `borde_adelantar` se ven como un paso con peso: cada pie se apoya y no patina, y enganchan con `quieto` sin saltos.
- F013-AC22 [feel] `rodar_caer` se ve como un solo movimiento: el giro sigue en el aire y Elyon se endereza, sin pasar de golpe de cabeza abajo a parado.
- F013-AC23 [feel] Los tres dibujos tienen la calidad del resto de Elyon: mismas proporciones, paleta, traje, mochila, manguera y arma.

## Números verificados

Simulado con el motor y la física de Godot en pasos de 1/60 s, con los valores iniciales:

| Caso | Hoy | Con la regla |
|---|---|---|
| Suelta a los −12 px | Queda con el 46 % del cuerpo afuera | Asoma 24 % y queda a 19 px del borde, en 0,20 s |
| Suelta a los −5 px | Queda con el 68 % afuera | Asoma 40 % y vuelve, en 0,23 s |
| Suelta a los +2 px | Queda con el 89 % afuera (la captura) | Asoma 61 % y vuelve, en 0,30 s |
| Salta y toca la esquina a 11 px del borde, hacia adentro | – | Queda quieto, con los dos pies apoyados, en 0,20 s |
| Suelta a los +11 px | Cae | Cae: ya no tiene ningún pie apoyado |
| Corre a 215 px/s sin soltar | 3 pasos con el centro a más de 4 px | Igual |
| Stick apenas inclinado (43 px/s) | 18 pasos | 4 pasos |
| Rueda a 215 px/s | – | Cae, 5 pasos |
| Cae derecho en la esquina, d = 5 | – | Roza y sigue cayendo |
| Empujón hacia atrás de 200 px/s, a 21 px del borde | – | Queda arriba y acomoda los pies |
| Empujón hacia atrás de 300 px/s, a 21 px del borde | – | Cae de espaldas |

Detección del borde, medida en la sala de prueba 1 con Godot 4.7.2 en la PC de desarrollo:

| Consulta | Costo | Resultado |
|---|---|---|
| Rayo hacia abajo (`RayCast2D`) | 0,3 µs | Encuentra bien los bordes y no falla en las uniones entre baldosas |
| Rayo horizontal justo debajo del nivel del piso | 0,7 µs como consulta directa | Da el borde exacto: 920,0 px |
| Probar la caja entera (`test_move`) | 5,1 µs | No distingue los pies |
| `move_and_slide()`, que ya se usa | 2,9 µs | – |

Un paso de física dura 16 667 µs: tres o cuatro rayos no pesan en el rendimiento.

La velocidad de acomodarse tiene que ser un desplazamiento aparte de la velocidad del motor. Sumada a ella, el motor la sigue frenando al llegar y Elyon se pasa, hasta 22 px con `ledge_settle_speed` en 240.

## Arte

Tres animaciones nuevas. Hoy no hay dibujos para esto: `frenar` hacia atrás se vería patinar, y pasar de rodar a `caer` salta de cabeza abajo a parado en un cuadro.

| Animación | Qué muestra | Duración |
|---|---|---|
| `borde_retroceder` | De frente al vacío: se le va el cuerpo hacia atrás, vuelve el pie que quedó en el aire y después acomoda el otro | 6 cuadros; hasta 0,06 s de desequilibrio + 0,19 s de paso + 0,08 s para asentarse |
| `borde_adelantar` | De espaldas al vacío: el pie de atrás sale del borde hacia adelante y después avanza el otro | 6 cuadros; hasta 0,13 s de paso + 0,05 s para asentarse |
| `rodar_caer` | Sigue la vuelta en el aire, se abre y empalma con `caer` | 5 cuadros en `roll_fall_time` |

- **Propuesta:** dibujada el 2026-12-15, **sin aprobar**. Ajustada ese día a pedido del desarrollador: retrocede antes (asoma 25 %) y se adelanta más rápido. Está en la branch local `elyon2/borde` de `cw2d-art`.
- **Origen:** `cw2d-art`, con el mismo proceso que el resto de Elyon (poses sobre su modelo 3D). Nada dibujado por fuera de ese proceso.
- **`rodar_caer` empalma con cualquier cuadro de `rodar`:** el borde puede llegar en cualquier momento del giro. En el aire el cuerpo gira alrededor de su centro, no apoyado en el piso.
- **Nada entra sin aprobación.** Cada animación se muestra al desarrollador en movimiento, a tamaño y velocidad de juego, al borde de una plataforma y hacia los dos lados. Entra al juego recién con su aprobación explícita.
- **Orden:** primero las reglas con animaciones provisorias que ya existen; con el movimiento probado, el arte final. Así las poses se hacen sobre distancias y tiempos definitivos. **La feature no se cierra con arte provisorio.**

## Requisitos técnicos

De la documentación de Godot 4.7 y de las medidas de arriba. El plan los baja a código:

- **Movimiento en un solo lugar:** todo en `_physics_process`, a 60 pasos por segundo, y un solo `move_and_slide()` por paso.
- **Las reglas, en lógica pura:** el nodo solo mira dónde hay piso y aplica el resultado.
- **Rayos actualizados en el momento:** `RayCast2D` se calcula una vez por paso y guarda ese resultado. Como Elyon se mueve después, hay que refrescarlo con `force_raycast_update()` o usar una consulta directa; si no, decide con la posición anterior.
- **Solo la capa 1, "mundo":** los rayos no ven proyectiles ni futuros enemigos. `hit_from_inside` va activado, porque contra una pared el rayo arranca adentro de ella.
- **Distancia exacta al borde:** el paso termina justo con los pies apoyados, sin pasarse ni temblar.
- **Nunca atravesar paredes:** correr el cuerpo en la esquina (hasta 13 px) respeta las colisiones. Si no hay lugar, no se corre.
- **Una sola caja, sin escalarla ni cambiarla** según la animación.
- **Sin trabajo de más:** los rayos se consultan solo en el piso o al tocarlo, y sin crear objetos nuevos en cada paso.

## Casos límite

- **Toca el piso antes de terminar `rodar_caer`** (un escalón bajo): pasa por `aterrizar`, no directo a `quieto`. Es solo visual: no quita el control.
- **Cae de alto después de rodar:** al tocar el piso valen las reglas de siempre, y puede volver a rodar.
- **Se frena solo antes del borde:** si la frenada normal termina con los dos pies apoyados, no pasa nada nuevo.
- **Suelta cuando el cuerpo ya dejó el piso:** cae, con el coyote time de siempre.
- **Preparar el salto en el borde:** no se retiene ni se empuja. Si el impulso lo saca del piso, vale la regla de F004.
- **Frenar para darse vuelta en el borde:** apretar hacia la plataforma cuenta como no ir al vacío, así que lo retiene y después gira.
- **Plataforma de menos de 38 px** (una baldosa): no entran los dos pies. Se acomoda hasta tener el centro sobre el piso y se queda quieto.
- **Hueco angosto bajo el cuerpo, con los dos pies apoyados a los lados:** está apoyado, no hay borde.
- **Cornisa angosta contra una pared:** retrocede hasta tocar la pared y se queda quieto.
- **Escalón hacia abajo:** cuenta como borde, aunque sea de una baldosa.
- **Caída mortal que cae en la esquina:** si roza, no muere ahí. La altura sigue sumando y decide el piso de abajo.

## Parámetros de tuning (Resource)

Grupo "Borde" nuevo en `PlayerMovementConfig`. Los valores iniciales van por defecto en el script, así no se toca `player_movement.tres`.

| Parámetro | Tipo | Valor inicial | Rango sugerido |
|---|---|---|---|
| `ledge_foot_reach` | float (px) | 19 | 16 – 24 |
| `ledge_max_overhang` | float (px) | 4 | 2 – 8 |
| `ledge_stop_overhang` | float (px) | −8,5 | −12 – −4 |
| `ledge_brake_time` | float (s) | 0,03 | 0,02 – 0,06 |
| `ledge_settle_speed` | float (px/s) | 120 | 90 – 240 |
| `ledge_forward_speed` | float (px/s) | 240 | 180 – 320 |
| `ledge_catch_time` | float (s) | 0,06 | 0 – 0,15 |
| `ledge_drop_speed` | float (px/s) | 215 | 200 – 300 |
| `roll_fall_time` | float (s) | 0,2 | 0,12 – 0,25 |

- `ledge_foot_reach`: a qué distancia del centro tiene que haber piso, de cada lado. 19 es la punta del pie de adelante en `quieto`.
- `ledge_max_overhang`: hasta dónde puede pasar el centro del borde sin caer.
- `ledge_stop_overhang`: dónde trata de detenerse al soltar. −8,5 es un cuarto de la caja de 34 px afuera (17 − 8,5).
- `ledge_brake_time`: lo mínimo que tarda en frenar desde la carrera completa. Más bajo, más en seco y asoma menos.
- `ledge_forward_speed`: velocidad al acomodarse de espaldas al vacío.
- `ledge_catch_time`: cuánto dura el desequilibrio antes del paso. Se interrumpe con cualquier acción.
- `roll_fall_time`: cuánto tarda en enderezarse al caer rodando. Caer 4 baldosas lleva 0,27 s, así que con 0,2 s llega derecho al piso.

## Preguntas abiertas

Ninguna. Resueltas por el desarrollador el 2026-12-15:

1. Parado al borde, retrocede, con arte propio sujeto a su aprobación.
2. Rodando hacia el borde, cae, también con arte propio.

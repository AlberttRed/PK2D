# Desplazamiento en cuadrícula 2D

La orientación, la animación y el cambio de celda son observables distintos. El jugador puede girarse hacia una puerta o animarse al chocar sin abandonar su posición. Los sistemas de encuentros y seguimiento deben distinguir esos casos de un paso efectivo.

## Inicio, continuidad y choque

`GridMotion` compara la dirección solicitada con la anterior y el tiempo que lleva pulsada. Su umbral inicial por defecto es 0,12 s. El objetivo funcional es permitir un toque para mirar desde reposo sin introducir una pausa nueva en cada paso sostenido.

La duración base exportada es 0,266 s y se divide por el multiplicador. Estos valores describen la configuración por defecto del componente. Una escena puede ajustarlos.

| Situación | Multiplicador con base 1 | Interpretación |
|---|---|---|
| Paso normal | 1 | 0,266 s |
| Paso inicial permitido o carrera permitida | 2 | 0,133 s. El primer gesto puede usar animación de andar. |
| Intento bloqueado | 0,5 | Animación más lenta sin traslación válida. |

La comparación histórica con el juego de referencia llevó a retirar la sospecha sobre velocidad de traslación. Revisar la cadencia visual de carrera y el fotograma al soltar por separado.

## Salir y entrar

`OverworldGrid` considera capas del terreno, ocupación y restricciones direccionales. En un movimiento hacia la derecha se contrasta el permiso de salida por la derecha en el origen con la entrada por la izquierda en destino. Una máscara cero no restringe ese lado. Otra capa con una máscara no nula puede impedir el paso. Que el suelo permita entrar no elimina la ocupación de un actor.

Al cruzar un borde, registrar mapa, celda y orientación inicial y final. Si la posición es correcta y el personaje queda detrás de una capa, investigar la representación visual por separado. La sospecha histórica sobre el orden vertical de dibujo no constituye un diagnóstico.

## Actores y animación

Jugador y NPC usan estilos de actor. El jugador 2D trabaja con su sprite animado y selecciona conjuntos de fotogramas. El NPC utiliza `ActorAnimator` y el estilo asociado a la página. Ambos reutilizan locomoción. En un NPC el intento puede originarse en comportamiento autónomo o en un comando como `MoveNPCCommand`.

**Prueba propuesta.** Desde parado, tocar una dirección distinta, mantenerla, correr, chocar y soltar. Repetir con una restricción de salida, otra de entrada y un NPC. Anotar dirección, celda, fotograma y disparador en cada caso. Comprobar también el [seguidor](exploration.md) y el [evento de colisión](../events/index.md).

Referencias · `GridMotion.requires_initial_step`, `GridMotion.get_speed_multiplier` y `OverworldGrid.can_step_to`. PBIs 69–72, 284, 285, 350, 454 y 512.

# PK2D · Alcance del juego

PK2D es un RPG en Godot en el que el jugador explora mapas, interactúa con personajes y objetos, participa en combates y desarrolla un equipo de Pokémon. El mismo ejemplar puede aprender movimientos, evolucionar, entrar en combate y volver al equipo con sus PS, PP y estado. La Pokédex, en cambio, registra especies.

## Recorrido del jugador

1. El [desplazamiento en cuadrícula](../overworld/movement.md) determina dónde está el jugador y hacia dónde mira. La interacción con el entorno puede iniciar un [evento](../events/index.md), usar una MO o generar un encuentro.
2. En un [combate](../battle/index.md) cada participante aporta su equipo. El jugador decide acciones sobre puestos activos. El resultado depende del orden de actuación, el destinatario, los efectos y las reglas del encuentro.
3. En un encuentro salvaje puede intentar una [captura](../battle/capture.md). El intento afecta a la mochila. Si se incorpora el ejemplar, el registro de la especie y el almacenamiento cambian por separado.
4. La [progresión](../progression/index.md) se aplica a los ejemplares. Los [servicios del centro y del PC](../ui/index.md) permiten recuperar el equipo y gestionar la colección.

Este recorrido describe sistemas del juego. No acredita que exista una campaña completa, una región terminada o una versión distribuida.

## Dos etapas de desarrollo

En mayo de 2025 ya había otro proyecto de la misma idea, programado personalmente por el autor. Se desconoce la fecha real de inicio. En septiembre decidió empezar de nuevo organizando el desarrollo mediante PBIs y aprovechando Cursor. La planificación aparece el 8 de septiembre, el historial del repositorio comienza el día 11 y el primer uso de Cursor documentado es del 15, con movimiento y colisiones ya desarrollados.

Según el relato del reinicio se conservaron el combate, ActionsMenu, HPBar y MessageBox. Party y el menú principal se retiraron para replantearlos. No se dispone de una comparación íntegra de los archivos del primer proyecto.

Por tanto, el origen de una mecánica puede preceder a su incorporación a PK2D. Un ejemplo del primer combate aislado explica intenciones, pero por sí solo no describe el juego actual.

## Referencias de diseño

| Ámbito | Cómo interpretar la referencia |
|---|---|
| Movimiento, interacción y combate | FRLG y Essentials sirvieron de comparación. Ante una diferencia hay que concretar el caso y la versión observada. |
| Páginas de eventos | La organización recuerda a RPG Maker. La prioridad efectiva la determina la selección de páginas de PK2D. |
| Daño | El cálculo toma la generación V como referencia. Las fórmulas concretas y redondeos se describen en [Cálculo](../battle/calculation.md). |
| Estados, efectos de campo y presentación | Hay referencias a HGSS y a la cuarta generación. El monitor del centro se estudió con referencias de tercera. |

Una decisión tomada para un subsistema no impone una generación única al juego. La documentación describe la base 2D. El prototipo 3D y el posible juego derivado tienen [alcance separado](../proposals/index.md).

## Orientación para consultar la planificación

Los hitos A y B agruparon Overworld mínimo y combate básico. Desde octubre de 2025, C designa Overworld avanzado, D los sistemas centrales de progresión y E combate avanzado. F agrupa centros, servicios y economía. Para localizar trabajo consultar Godot PKMN por ID, nombre y fecha. Un título antiguo puede conservar la distribución previa. El PBI 84 sirve de referencia de exploración y 236 y 237 cubren las demos de combate.

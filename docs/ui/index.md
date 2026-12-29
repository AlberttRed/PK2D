# Mensajes, Centro Pokémon y PC

## Mensajes y decisiones

Los textos de combate, estadísticas y estados se presentan en español. Al preparar el mensaje se distingue entre nombre propio, rival de entrenador y Pokémon salvaje. Revisar la diferencia entre «de» ante nombre propio y «del» ante un grupo que empieza por «el». El anuncio de que se usó un movimiento y la explicación de su fallo son mensajes distintos. Los identificadores internos del catálogo no sustituyen al texto visible.

| Necesidad | Comportamiento |
|---|---|
| Mensaje simple | `ShowMessageCommand` permite espera de entrada, tiempo, cierre, indicador, marco y color opcional. |
| Diálogo por páginas | `DialogueCommand` mantiene abierta la caja en las páginas intermedias y muestra indicador. La última cierra por defecto y el indicador final se configura aparte. |
| Elección | La interfaz devuelve la opción a la lógica que continúa el evento. Probar cancelar y volver a abrir sin opciones residuales. |
| Secuencia de batalla | El controlador elabora el texto y su orden. La caja presenta los mensajes. Esperar entrada, dejar visible el cuadro y cerrarlo son decisiones independientes. |

En una conversación de tres páginas, las dos primeras muestran indicador y permanecen abiertas. Con los valores por defecto la tercera termina sin icono y cierra. Si se necesita una elección inmediata, verificar el comportamiento con cierre desactivado. El marco HGSS por defecto no decide el tratamiento de sombras ni el soporte de etiquetas enriquecidas de cada pantalla.

## Curación y acceso a la colección

`PokemonCenterHealCommand` obtiene el tamaño del equipo para la secuencia visual de bolas y el monitor. El diseño prevé de una a seis bolas según los integrantes. Si no puede resolver el nodo de referencia, el comando intenta curar igualmente sin la secuencia visual. Con equipo vacío omite esa visualización. La curación usa `Party.heal_all`. Marcar el punto de retorno por derrota es otra responsabilidad.

`OpenPCCommand` separa el acceso a las cajas de Pokémon del almacenamiento de objetos del jugador. La interfaz de cajas contempla retirar, depositar y mover. El registro de especies no cambia por mover dos ejemplares de la misma especie entre cajas. Comprobar las acciones disponibles para cada opción antes de describir como operativo todo el menú.

**Casos de prueba.** Equipo con uno y seis integrantes, ausencia del nodo visual, cambio de caja, equipo lleno al retirar, cancelación y retorno al mapa. Verificar que los controles y el audio se restauran una sola vez. La cadencia precisa del monitor y la equivalencia de la transición de PC con la referencia visual siguen sin validación.

Fuentes · `BattleMessageController`, `MessageBox`, `MessageBoxFrameStyle`, `PCStorageUI` y `PCItemsUI`. PBIs 126, 531, 606 y 822–831. Los cambios de motes y etiquetas en otra rama se tratan como [estudios](../proposals/index.md).

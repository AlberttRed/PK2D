# De una página a una secuencia

`EventSystem` toma una copia profunda de la página elegida y conserva la referencia al evento de origen. El controlador trabaja con una copia de los comandos. Después de un warp la página puede seguir existiendo aunque el nodo original se haya descargado. Revisar por separado los comandos que consultan `source_event`.

## Cola principal

Los elementos ordinarios se añaden al final. Un autorun se inserta en la posición cero. Si entran A y después B mientras hay una ejecución ocupada, B queda delante de A entre los pendientes. Esta prioridad no interrumpe el comando activo. `_try_start_next` comprueba la ocupación del controlador y el bloqueo de inicio de DisplayManager. `flush_queue` vuelve a intentar el despacho y conserva el sentido de la cola.

Un comando síncrono avanza con continuación diferida. En el asíncrono el controlador marca `waiting_async` antes de ejecutar. Seguir la llamada a `continue_execution` y la rama activa antes de diagnosticar un bloqueo o una doble continuación. Comprobar el retorno de [combate](../architecture/ui.md) cuando el turno del evento depende del cierre de pantalla.

## Paralelos y entrada del jugador

`_start_parallel_page` crea un controlador separado. La seguridad para paralelo se comprueba por comando mediante `is_safe_for_parallel`. Los incompatibles se omiten con diagnóstico. El procesamiento de estos controladores es independiente de la prioridad de autorun.

El inicio de una página principal que solicita bloqueo toma los controles. Existe también una ruta de desbloqueo al iniciar otras páginas. Verificar que empezar un paralelo durante un diálogo no libere la entrada del jugador prematuramente. Para un warp, comprobar tanto continuidad del siguiente comando como validez del emisor y liberación final de controles.

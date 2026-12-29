# Pantallas, elecciones y retorno

`DisplayManager.instance` da acceso al gestor de Main. Los controladores de mochila, equipo y Pokédex coordinan interacción y selección. Para un error de navegación seguir quién abre, qué espera y quién cierra. Los métodos de guardar y recuperar contexto en pantallas concretas no demuestran una pila universal.

## Elegir una opción

- `show_choices` con cierre al terminar espera el índice de la caja. Comprobar `-1` antes de indexar una lista. Puede indicar opciones vacías o un fallo de preparación.
- Para conservar la caja, el recorrido pasa por `open_choices_keep_open` y `await_choice_keep_open`. Una nueva espera con `await_choices` requiere que la caja siga visible. `close_choices` cierra y recupera la disposición.
- En retornos anidados comprobar los contextos específicos de mensajes de esquina, equipo y PC. Probar confirmación y cancelación por separado. Un retorno de índice no acredita que el foco se haya restablecido.

## Combate iniciado desde un evento

`start_battle` recibe participantes, reglas y origen del evento. Devuelve un resultado textual. Sin instancia existe una salida vacía. Distinguirla de una victoria o derrota.

En `_on_battle_finished` se conserva el vencedor, se oscurece la pantalla con `fade_in` y se limpia la presentación de captura y la escena. Si vence el enemigo se retienen los eventos durante el traslado por derrota. El retorno incluye restauración musical, evoluciones pendientes y retirada del fundido. Tras la derrota se libera la retención y se vuelve a intentar iniciar la [cola](../events/execution.md) antes de emitir `battle_finished`.

Ante un doble diálogo, registrar quién esperaba la señal, si el evento seguía activo y cuándo dejó de bloquear el gestor. El antiguo `SignalManager.gd` permanece en disco sin registro global. Las señales locales siguen formando parte de estos recorridos.

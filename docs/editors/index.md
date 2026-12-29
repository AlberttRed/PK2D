# Editores de contenido

Los dos plugins habilitados en `project.godot` operan en el editor. La prueba de autoría completa incluye reabrir el recurso y verificar su consumo en ejecución.

## Database Editor

1. Localizar la entrada Database Editor registrada por `addons/database_editor/plugin.gd`. Seleccionar el tipo y el recurso. Hay ventanas para especies, movimientos, objetos y entrenadores.
2. En un entrenador distinguir datos del entrenador y la [definición del equipo](../architecture/data.md). El panel `pokemon_definition_editor_window.gd` pertenece a `addons/event_tools/` aunque edite una representación utilizada en más de un flujo.
3. Para comprobar un cambio en una copia de prueba seguir `trainer_editor_window._save_with_validation` hasta `ResourceSaver.save`. Revisar resultado, ruta del recurso, referencias y contenido tras reabrir. Comparar con el índice de DatabaseService y el equipo generado.

## Event Tools

En la escena de prueba localizar el nodo de evento y la acción Edit Event. `addons/event_tools/plugin.gd` difiere la apertura mediante `_open_event_editor_deferred`. Seguir `event_editor_popup.gd` para páginas y editores de comandos. Comparar condiciones, disparador, orden y parámetros después de reabrir la escena. Probar qué página elige el [sistema de eventos](../events/execution.md) y cómo trata los comandos paralelos.

Editar un evento dentro de una escena no demuestra disponibilidad de un gestor completo de mapas. La persistencia de los cambios y las operaciones de gestión requieren comprobación separada.

# Guardar, continuar y reaparecer

`Services/GameStateService.gd` mantiene la partida activa. `get_save_path` limita el mínimo del slot a cero y construye `user://saves/slot_%02d.save.json`. Seguir la petición desde `SaveMenuController` y contrastar la posición con `WorldSystem.sync_position_for_save` antes de examinar el archivo.

| Grupo | Qué contrastar después de cargar |
|---|---|
| `player_state` | Mapa actual, posición, dirección y dinero |
| Reaparición | Mapa, posición, orientación y etiqueta del punto de retorno |
| Equipo y almacén | `party`, `pc_storage`, `pc_item_storage` y reconstrucción del ejemplar con [serialización](../architecture/data.md) |
| Inventario y registro | `bag`, `pokedex` y `pokedex_registry` |
| Progreso del mundo | `global_flags`, `game_variables`, `event_self_flags` y `defeated_trainers` |

Continuar recupera el estado guardado y configura el mundo. La derrota usa los datos de reaparición dentro del flujo de retorno del combate. Para distinguir ambas rutas, guardar en un mapa diferente al punto de reaparición y comprobar también dinero, equipo y eventos.

## Qué comprueba cada operación

`has_save` comprueba existencia. `_read_save_data` requiere una estructura de diccionario y `has_valid_save` comprueba que no esté vacía. La presencia de `save_version` y la referencia a versión 1 no certifican la integridad de todos los campos ni la migración entre versiones. Inspeccionar valores por defecto y conversiones de `load_game` y distinguir un fallo de lectura del [inicio de una sesión nueva](../architecture/boot.md).

## Riesgo al reemplazar

`save_game` escribe JSON temporal y vacía el búfer. La ruta de reemplazo elimina el slot anterior antes de renombrar el temporal. Si falla el renombrado, la limpieza puede borrar también el temporal. Existe una ventana de pérdida del slot. El resultado depende del fallo concreto y no se ha reproducido. Cualquier ensayo de fallos requiere un entorno desechable con partidas sintéticas y sin acceso a las reales.

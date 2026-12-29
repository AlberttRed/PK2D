# Del catálogo al ejemplar

`DatabaseService` indexa recursos de `Resources/Data/`, entre ellos Pokemon, Moves, Types, Abilities, Weather e Items. La clase de entrenador y los datos del equipo intervienen en momentos distintos. Seguir el ID desde el editor hasta la instancia permite distinguir un error de catálogo de una mutación durante el combate.

| Representación | Qué describe | Dónde observarla |
|---|---|---|
| `PokemonData` | Especie compartida | Datos base que se tratan como catálogo. Su inmutabilidad es una expectativa de uso. |
| `PokemonDefinition` | Plantilla editable de un ejemplar | Especie, apodo, naturaleza, habilidad, IV, EV, opciones aleatorias, `custom_move_ids` y `held_item_id`. |
| `Pokemon` | Ejemplar concreto | `create_pokemon` materializa la definición. La carga puede reconstruir el ejemplar mediante `PokemonRuntimeSerde.deserialize`. |
| `BattlePokemon` | Participante con estado del encuentro | Examinar `write_persistent_state_to_runtime` para identificar qué vuelve al ejemplar. No serializar por analogía todos los modificadores de batalla. |

`MoveData` y `Move` presentan una separación equivalente entre datos del movimiento y uso en ejecución. En `TypeData.get_effectiveness_from` la comparación relevante usa el identificador entero. Dos recursos distintos pueden representar el mismo tipo. Esta comprobación local no resuelve el comportamiento general de igualdad del motor.

## Compatibilidad del equipo de entrenador

`TrainerData.party_data` conserva una entrada flexible. `_migrate_party_data` reconoce ejemplares antiguos y definiciones, y adapta el formato anterior. Existe también `MigrateTrainerPartyToDefinitions`. Una conversión en memoria no prueba que el recurso original se haya reescrito. Antes de plantear una migración masiva revisar una muestra antigua, una mixta y otra nueva.

Como comprobación, generar dos equipos de una plantilla con valores fijos. Consumir PP y modificar PS en uno. Comparar el otro equipo y el catálogo, terminar el encuentro y volver a cargar el primero. Separar una variación aleatoria prevista de una referencia compartida accidental. Ver [motivo de la separación](../decisions/modelo.md) y [guardado](../progression/save.md).

# Mundo 2D, vecindad y actividad

Tras el [arranque](../architecture/boot.md), `Overworld.gd` coordina, `Core/` contiene contexto y cuadrícula, y `Actors/` reúne Player y otros actores bajo `Scripts/Overworld/`. Para localizar una escena buscar en `Scenes/Overworld/`.

## Tres preguntas distintas

1. **¿Se conoce el mapa?** Seguir `WorldSystem._build_scene_index`, el ID y sus vecinos. Una entrada en el índice permite localizar una escena.
2. **¿Está cargado y es el actual?** Seguir `change_to_map`, la cuadrícula que consulta Player y el jugador que registra WorldSystem. `_preload_neighbors` anticipa vecinos y `_unload_non_neighbors` limita qué se retiene. Cruzar una conexión continua puede cambiar de mapa con una escena ya cargada. Un warp también necesita destino y posición válidos.
3. **¿Qué está activo?** `WorldChunkController` registra contenido de mapas por regiones en coordenadas globales. La configuración de referencia parte de 16 × 16 celdas y radio 1. Al terminar el paso, `step_finished` permite actualizar actividad de eventos y baldosas cercanas. Comprobar las propiedades de la instancia antes de asumir esos valores.

El jugador obtiene WorldSystem del contexto. Warp gestiona transiciones, MO los movimientos de campo, TileMotion el desplazamiento forzado y TileEffect los efectos del terreno. WildEncounter conecta encuentros con presentación. Para un actor invisible en un borde comprobar mapa, conversión local a global, región y página de [evento](../events/execution.md), en ese orden.

## Diagnóstico de coste

Comparar pasos interiores, cruces de región y cruces de mapa con igual densidad de actores. Registrar escenas residentes, elementos activados y tiempo por paso separando primera carga de regreso. La partición por sí sola no acredita una mejora. Ver [unificación de sistemas](../decisions/mapas.md).

## Registro de sistemas

| Clave | Nodo | Rol breve |
| --- | --- | --- |
| `World` | `WorldSystem` | Mapas, grid activo, jugador |
| `Event` | `EventSystem` | Cola y ejecución de eventos |
| `Warp` | `WarpSystem` | Transiciones entre mapas |
| `MO` | `MOSystem` | Movimientos de campo (corte, fuerza, …) |
| `TileEffect` | `TileEffectSystem` | Efectos al pisar tiles |
| `TileMotion` | `TileMotionSystem` | Movimiento forzado por tiles |
| `WildEncounter` | `WildEncounterSystem` | Encuentros → `DisplayManager.start_battle` |
| `Overlay` | capa de overlay | UI/overlays de overworld |
| `EffectsLayer` | capa de efectos | FX visuales del mundo |
| `Player` | jugador | Se registra al cargarlo `WorldSystem` |

# Arquitectura y responsabilidad del estado

La pregunta que distingue estas piezas es cuánto vive su estado. Una nueva sesión reemplaza el mundo, mientras los servicios globales siguen disponibles y los gestores de la escena principal conservan su ámbito.

| Ámbito | Propietario | Punto de acceso y límite |
|---|---|---|
| Aplicación | `CONST` | `Scripts/AutoLoads/CONST.gd` aporta constantes. Es la excepción al nombre Service entre los autoloads. |
| Aplicación | `DatabaseService` | Índices del catálogo en `Services/DatabaseService.gd`. Consultar [representaciones](data.md) antes de mutar un recurso. |
| Aplicación | `GameStateService` | Estado en memoria que se inicializa o hidrata por partida. La escritura a disco es [otra operación](../progression/save.md). |
| Escena principal | `DisplayManager` y `AudioManager` | Instancias hijas de Main. Las llamadas estáticas de presentación necesitan una instancia preparada. |
| Sesión | `GameSession` | Elige la fuente de estado y monta el coordinador. |
| Mundo | `OverworldCoordinator` y `OverworldContext` | El coordinador registra referencias. Los consumidores reciben el contexto y usan sus accesores. |

## Dependencias observables

`Scripts/Overworld/Overworld.gd` registra World, Event, Warp, MO, TileEffect, TileMotion y WildEncounter, además de las capas Overlay y EffectsLayer cuando están disponibles. World3D pertenece al estudio de rama. Para seguir un movimiento empezar en Player, localizar `get_world_system()` y comprobar qué mundo registró el coordinador. Es una ruta explícita para resolver dependencias. El beneficio de rendimiento frente a búsquedas por grupo no se ha medido.

Los sufijos Service, Manager, System, Controller y UI orientan la búsqueda. Por ejemplo, el sistema de encuentros solicita combate, [DisplayManager](ui.md) abre la escena y el controlador de turno decide el orden de las acciones. Un nombre por sí solo no concede acceso global. Hay scripts auxiliares fuera de los autoloads.

Para depurar una referencia inválida tras cambiar de partida comprobar primero si el consumidor retuvo un nodo del contexto anterior. Seguir el [ciclo de arranque](boot.md) y la [activación de mapas](../overworld/index.md) antes de añadir otro propietario.

## Ubicación del código

```text
Scripts/
  AutoLoads/     # Constantes y utilidades globales
  Battle/        # Combate (core, UI, animaciones, IA, efectos)
  Events/        # Eventos, comandos, condiciones, triggers
  Overworld/     # Mundo, actores, grid, efectos de entorno
  Resources/     # Definiciones Resource usadas en runtime
  Runtime/       # Piezas de ejecución compartidas
  Services/      # Servicios de script (además de Services/ raíz)
  UI/            # Interfaces de usuario
  Enums/         # Enumeraciones compartidas
  Tools/         # Utilidades / migraciones
```

## Flujo entre componentes

```mermaid
flowchart TB
  Main[Main] -->|nueva / continuar| GS[GameSession]
  GS -->|inicializa o carga| GSS[GameStateService]
  GS -->|instancia| OW[OverworldCoordinator]
  OW --> CTX[OverworldContext]
  OW --> WS[WorldSystem]
  OW --> ES[EventSystem]
  OW --> WES[WildEncounterSystem]
  WES -->|battle_requested| DM[DisplayManager]
  ES -->|comandos / batallas| DM
  DM -->|start_battle| Battle[BattleScene]
  DB[(DatabaseService)] -.-> WS
  DB -.-> Battle
```

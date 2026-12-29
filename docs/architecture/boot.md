# Del menú a una sesión jugable

`Scripts/Main.gd` espera un fotograma al entrar, transmite la configuración de depuración al servicio de estado y conecta el menú. El recorrido normal muestra el menú y retira el fundido. La escena de la rama 3D tiene [otra configuración](../proposals/overworld-3d.md).

```text
Main
├── DisplayManager
├── AudioManager
├── MainMenu
└── GameContainer
    └── GameSession
        └── OverworldCoordinator
            ├── OverworldContext
            ├── WorldSystem · EventSystem · WarpSystem
            └── MOSystem · TileEffectSystem · TileMotionSystem · WildEncounterSystem
```

Esquema de responsabilidades. Para el orden de inicialización seguir las esperas del script.

1. Nueva partida y continuar comparten creación de sesión. Main programa la liberación de la sesión anterior, prepara `load_existing_on_start` y añade la instancia al contenedor. `queue_free` deja una ventana hasta la liberación efectiva.
2. `GameSession._ready` espera un fotograma. La ruta de continuar intenta `load_saved_game`. Si falla, emite un aviso e inicializa partida nueva. Encontrar al jugador al inicio puede ser consecuencia de ese camino. Verificar el aviso y el slot antes de guardar.
3. `_load_overworld_scene` añade el mundo, espera a que se prepare y bloquea la interacción mediante el contexto. `configure_from_gamestate` debe resolver mapa, posición y orientación con el estado ya disponible.
4. En la salida satisfactoria se descubre la escena con `fade_out(0.25)` y se libera el bloqueo. Ante un fallo de configuración comprobar el registro de errores y el estado del fundido. El retorno jugable tras ese fallo queda por ensayar.

## Prueba aislada

`Scripts/Battle/TestBattle.gd` prepara su entorno con `_ensure_test_runtime`. Comprueba los gestores de pantalla y audio. Si falta DisplayManager, la incorporación a la raíz se difiere. Comprobar el momento en que la instancia está lista antes de diagnosticar un retorno vacío. Esta ayuda explica por qué una batalla aislada puede verse correctamente aunque el arranque completo falle.

La presencia actual de audio se comprueba en la escena. El aplazamiento histórico de otros servicios como opciones o registro no permite deducir su estado. Ver [evolución de la GUI](../decisions/gui.md).

## Secuencia de inicio satisfactoria

```mermaid
sequenceDiagram
  participant Main
  participant Menu as MainMenu
  participant GS as GameSession
  participant GSS as GameStateService
  participant OW as OverworldCoordinator
  participant CTX as OverworldContext
  participant WS as WorldSystem
  participant DM as DisplayManager

  Main->>GSS: debug_mode = Main.debug_mode
  alt debug_mode
    Main->>GS: start_new_game_session()
  else menú normal
    Main->>Menu: show + fade_out
    Menu->>Main: new_game_requested / continue_requested
    Main->>GS: start_new_game_session() / continue_game_session()
  end

  alt nueva partida
    GS->>GSS: initialize_new_game()
  else continuar
    GS->>GSS: load_saved_game()
  end

  GS->>OW: instancia Overworld.tscn
  OW->>CTX: OverworldContext.new()
  OW->>OW: register systems + inject deps
  GS->>CTX: block_player_control()
  GS->>OW: configure_from_gamestate()
  OW->>WS: change_to_map(map_id)
  OW->>WS: load_player() + position
  GS->>DM: fade_out(0.25)
  GS->>CTX: unblock_player_control()
```

## Diagnóstico de la sesión 2D

- En `Scenes/Main.tscn`, seguir `new_game_requested`, `continue_requested` y `quit_requested` hacia `Scripts/Main.gd`. En depuración se omite el menú. Comprobar `Scenes/GameSession.tscn` y `Scripts/GameSession.gd` para localizar la sesión activa y las ayudas `force_new_game` y `simulate_load_game`.
- En la base de referencia, `Services/GameStateService.gd` inicializa `Casa_Red` en (27, 4) o `Centro_Pokemon` en (−29, −10) en depuración. En ambos casos se mira hacia arriba. El [estudio 3D](../proposals/overworld-3d.md) documenta otra configuración.
- En `Scenes/Overworld/Overworld.tscn`, seguir la inyección con `set_context` o `initialize` desde `Scripts/Overworld/Overworld.gd`. Revisar la validación de World, Event, Warp y MO. En `Scripts/Overworld/Core/OverworldContext.gd` están `get_world_system`, `request_event`, `request_warp` y `request_mo`.
- Si falta Player, comprobar `change_to_map`, `load_player`, la cuadrícula activa y la sincronización de interior. Si no responde, rastrear `block_player_control` y `unblock_player_control`. Para un encuentro seguir `battle_requested` hasta `Managers/DisplayManager.gd`.

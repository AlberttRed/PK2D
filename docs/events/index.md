# Eventos, páginas y comandos

Un evento puede representar, por ejemplo, un entrenador antes y después del combate. Primero se determina qué página está vigente. Después se evalúa si la interacción la dispara. Finalmente se ejecutan sus comandos. Esas tres preguntas tienen reglas diferentes.

## Elegir la página

`Event.setup_current_page` recorre las páginas en orden inverso. De las que cumplen condiciones, gana la de índice más alto con condiciones explícitas. Solo si no hay ninguna se toma la de índice más alto sin condiciones.

**Ejemplo.** La página 0 es el diálogo normal, la 1 requiere victoria frente al entrenador y la 2 es otra página sin condiciones. Con el indicador de victoria activo gana la 1. Con el indicador inactivo gana la 2. Si el diseño buscaba volver a la 0, hay que revisar la presencia de esa segunda página incondicional.

`FlagCondition` distingue entre indicadores globales y locales del evento. `VariableCondition` permite consultar un valor. Las condiciones agrupadas pueden exigir todas o cualquiera y admitir negación. Un grupo vacío de tipo ALL es verdadero y uno ANY es falso. `SetSelfSwitchCommand` permite indicar otro evento o usar el actual y puede diferir el cambio hasta el próximo warp. Evitar confundir el interruptor propio de una puerta con un indicador global utilizado por varias.

## Disparadores y decisiones dentro de la página

| Tipo | Pregunta que resuelve |
|---|---|
| Action | ¿El jugador interactuó con el evento frontal? |
| Autorun | ¿La página debe comenzar automáticamente? Para limitar repeticiones comprobar el cambio de estado posterior. |
| Touch | ¿Entró el actor admitido en la celda del evento? |
| Collision | ¿Hubo un intento bloqueado de entrar en la celda del evento? No exige superposición. |

Touch y Collision distinguen al jugador de otros eventos mediante opciones independientes. En la configuración inicial está habilitado el jugador. Para otro evento comprobar también el origen de la señal en el mundo correspondiente.

| Comando | Resolución |
|---|---|
| `ShowChoicesCommand` | El jugador elige una rama. Admite índice de cancelación, repetición y almacenamiento opcional del resultado. |
| `ConditionalCommand` | Recorre las condiciones en orden y ejecuta la primera verdadera. Reserva la alternativa sin condición para el final si ninguna coincide. |
| `SwitchCommand` | Selecciona el primer caso cuyos valores incluyan el valor consultado. Puede recurrir a comandos por defecto. |

La mayor prioridad de página y la primera coincidencia de rama son reglas distintas. Para ejecutar dos acciones independientes cuando ambas condiciones se cumplen, usar dos comprobaciones consecutivas. Una lista excluyente no consigue ese resultado.

## Entrenadores, puertas y entregas

La detección de un entrenador distingue línea de visión, obstáculos, exclamación, aproximación e inicio del combate. Girar hacia el jugador no implica iniciar batalla. `TrainerDefeatedCondition` consulta un indicador del estado de partida. Para verificar persistencia hay que salir del mapa, volver y repetir tras guardar y cargar.

`StartBattleEventCommand` distingue datos de entrenador y lista de salvajes. Comprobar modo y presentación de entrada por separado de la detección automática del entrenador.

Una puerta combina presentación, traslado y restauración del control. El cambio de mapa puede descargar el origen. La cola de eventos permite conservar la secuencia. Probar que el fundido se completa en destino y que no se encadena de inmediato el regreso. No se presupone un identificador global de última puerta.

`GiveItemCommand` informa de las unidades incorporadas a la [mochila](../items/index.md). `GivePokemonCommand` crea el ejemplar desde una definición e intenta Party y después PC. Solo registra en Pokédex si consiguió almacenarlo.

**Riesgo en entregas.** Con ambos destinos llenos, el comando continúa. Sin mensajes, el regalo puede quedar sin almacenar y no se observa una reserva automática. Con mensajes puede anunciar la obtención antes del fallo de almacenamiento. Revisar si la página marca la entrega como realizada a pesar del fallo. Queda por decidir si se debe preservar la posibilidad de reintento sin duplicar ejemplares. La [captura](../battle/capture.md) tiene una comprobación previa distinta.

## Comprobaciones en el editor

Comprobar qué sucede con los comandos pendientes al cambiar la página activa y si un árbol cortado debe regenerarse al volver al mapa. En `addons/event_tools` preparar dos condiciones verdaderas, una alternativa y dos páginas de distinto índice. Verificar selección, cancelación, diálogo y repetición. Probar también un contacto de NPC, una colisión de jugador, una derrota de entrenador y entrega con capacidad agotada. El soporte de eventos 3D requiere comprobación independiente.

Fuentes · `Scripts/Events/`, `EventPage`, `EventController`, `EventSystem` y `StartBattleEventCommand`. PBIs 210, 211, 312, 314, 482, 545–549, 620 y 621.

## Ubicación del código

```text
Scripts/Events/
  Event.gd / EventPage.gd / EventController.gd / EventSystem.gd
  Commands/      # Comandos ejecutables (mover, diálogo, batalla, etc.)
  Conditions/    # Condiciones de página
  Triggers/      # Cómo se dispara un evento
  Enums/
```

Para crear una página, consultar [editores](../editors/index.md). Para depurar la cola, seguir [ejecución y paralelismo](execution.md).

# Combate individual y doble

Un bando reúne participantes. Cada participante aporta ejemplares propios. Un puesto es el lugar que ocupa un combatiente activo. Esta distinción permite cambiar al ocupante sin cambiar de bando y evita que un entrenador utilice reservas de otro.

## Formación del equipo

| Configuración de un bando | Admitidos en combate | Puestos activos |
|---|---|---|
| Individual con un participante | Hasta seis | Uno |
| Doble con un participante | Hasta seis | Dos para ese participante |
| Doble con dos participantes | Hasta tres por participante | Uno por participante |

`BattleSide.load_party` divide seis entre el número de participantes y toma la parte entera como máximo por propietario. No hay segunda pasada para cubrir cupos sobrantes. Con equipos de uno y cinco se admiten uno y tres. El reparto de puestos activos se calcula aparte y da el resto a los primeros participantes. Que exista un valor para triples en el código no demuestra que esa modalidad tenga el mismo alcance probado.

Un candidato debe pertenecer al equipo admitido de su propietario, estar disponible y no ocupar otra plaza. Conviene distinguir las reservas de los activos al decidir quién puede entrar tras un KO.

## Qué sucede en un turno

1. Comienza el turno global. El jugador y la IA preparan elecciones para los actores que les corresponden. La acción puede ser un movimiento, un cambio, el uso de un objeto o la huida. Sin movimientos legales existe la vía de Forcejeo.
2. Se ordenan por prioridad de la acción y después por velocidad efectiva, ambas de mayor a menor. En igualdad se usa una clave calculada con el turno y el actor. No es una preferencia fija por el jugador.
3. El controlador prepara las acciones y, al llegar el turno de cada actor, comprueba de nuevo que siga en condiciones de actuar. Una elección anterior de un Pokémon ya debilitado se omite.
4. Antes de un movimiento se procesan bloqueos y posibles cambios de elección. Se revisan los objetivos al aplicar cada resultado. Para una acción con varios destinatarios se coordina una animación común. Multigolpe puede repetirla por golpe.
5. Se atienden fin de acción, KO y sustituciones según el caso. Las fases individuales y las de final de turno global tienen relojes distintos. Véanse [efectos](effects.md) y [progresión](../progression/index.md).

## Alcance, ausencia de objetivo y fallo

Cuando la selección manual ofrece un único puesto, `BattleUI.show_target_selection` lo devuelve directamente. Con varios candidatos, el selector resalta el puesto actual y espera la elección. La pérdida de objetivo entre selección y ejecución se evalúa después.

Danza Lluvia afecta al campo completo. Cuatro puestos activos no justifican cuatro cambios de clima. Una pantalla protege a un bando. En un ataque múltiple, los destinatarios pueden tener resultados diferentes.

| Al llegar la ejecución | Comportamiento observado en el código |
|---|---|
| Falla la precisión global | Se prepara el fallo del movimiento antes de evaluar los destinos. |
| Hay un destinatario inmune o que evade | Se registra un resultado individual. Otro destinatario puede recibir daño. |
| Objetivo individual enemigo de tipo `SELECCIONAR` o `ESPECIFICO` | Se valida el destino indicado. Esta ruta no busca otro oponente automáticamente. |
| Otros tipos individuales enemigos con ocupante inválido | Se busca el primer rival activo elegible distinto del anterior. Sin candidatos se obtiene ausencia de objetivo. |

La revalidación descrita corresponde a los manejadores que alcanzan esa etapa. Un fallo previo ya puede haber producido otro resultado. Si no queda destinatario, el criterio del bug 857 es informar sin reproducir el ataque sobre el propio usuario.

## Salir del combate

El cambio voluntario usa una elección. La sustitución por debilitamiento responde a una plaza vacía. Una captura exitosa produce un desenlace propio. La huida solo se admite frente a salvajes y puede quedar bloqueada por efectos. En dobles se comprueban los rivales activos uno a uno. Para cada uno se compara la velocidad efectiva del actor con la de ese rival y se tienen en cuenta los intentos del bando. Basta fallar ante uno para que falle el intento.

## Cómo contrastarlo

En `TestBattle` usar `wildSingleBattle` y `wildDoubleBattle` como puntos de partida. Para ausencia de objetivo revisar `wildMoveFailNoTargetTestBattle`. Repetir con dos propietarios, una reserva debilitada y un objetivo que cae antes del segundo ataque. Observar selección, mensajes, animación y siguiente ocupante. Comparar un ataque de área con un efecto de campo. La regla de tratar un empate como derrota fuera del combate queda pendiente de confirmación.

El punto de entrada está en `Scripts/Battle/Battle.gd`. Consultar `BattleSide`, `BattleTurnController`, `BattleMoveHandler` y `RunEffect`. La presentación está en `Scripts/Battle/ui/` y las escenas en `Scenes/Battle/`. Referencias de trabajo 111–118, 236, 237, 413, 423, 734, 735 y 857.

## Ubicación del código

```text
Scripts/Battle/
  Battle.gd          # Entrada / orquestación
  core/              # Lógica de combate, efectos, IA
  ui/                # Interfaz de batalla
  animations/        # Animaciones
  visuals/           # Presentación visual
  experience/        # Experiencia / recompensas
  debug/             # Herramientas de depuración
```

Las escenas están en `Scenes/Battle/`. Ver [resolución de acciones](execution.md), [presentación](presentation.md) y [pruebas con TestBattle](../development/testing.md).

## Contratos técnicos

- [Animaciones y ciclo de vida](contracts/BattleAnimationContract.md)
- [Convivencia de efectos de campo](contracts/field-effects.md)
- [Precedencia de estados temporales](contracts/temporary-states-precedence.md)

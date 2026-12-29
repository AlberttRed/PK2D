# Estudio · Modificadores fuera del combate

**Pendiente de decisión.** El problema es determinar qué modifica una acción de exploración cuando intervienen a la vez habilidades, objetos, especie y estado de partida. Un efecto visual de hierba y un modificador de probabilidad de encuentro pueden coincidir sin compartir ciclo de vida.

## Preguntas que afectan al jugador

- ¿Influye solo el primer miembro del equipo, también un debilitado o cualquier miembro?
- Si una habilidad y un objeto modifican la misma tasa, ¿se acumulan, se aplica una prioridad o se limita el resultado?
- ¿Las condiciones se consultan al empezar el paso, al llegar al destino o al resolver el encuentro? ¿Qué sucede en pesca y eclosión?
- ¿Qué cambios invalidan una decisión anterior al reorganizar Party, retirar un objeto, cargar partida o cambiar de mapa?

## Alternativas a contrastar

Una consulta al resolver cada acción simplifica saber qué está activo. Mantener un conjunto calculado por adelantado puede ahorrar consultas repetidas, pero exige invalidarlo en todos los cambios pertinentes. La idea de un controlador común fue discutida. No se encontró una implementación con el nombre propuesto y no hay elección confirmada.

**Caso para decidir.** Repetir un recorrido en la misma zona con el modificador equipado, retirado y con el portador en otra posición. Registrar la probabilidad antes y después y el origen de cada modificación. Una serie corta de encuentros por sí sola no distingue azar de un dato obsoleto.

Base de comparación · [Encuentros por terreno](../overworld/exploration.md). No dar por resuelto este estudio con el entorno del PBI 449 ni con los efectos de objetos equipados en combate de 897.

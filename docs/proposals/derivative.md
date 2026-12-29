# Estudio · Posible juego derivado

**Fuera del alcance confirmado de PK2D.** Se ha considerado aprovechar la base para desarrollar otro juego. Aún no se ha acordado qué sistemas compartir ni si el segundo producto adoptaría estas mecánicas.

## Decisiones de producto pendientes

| Hipótesis | Consecuencia que habría que resolver |
|---|---|
| Máximo de seis con liberación obligatoria | Qué ocurre al capturar el séptimo, si se puede cancelar y qué pasa con los ejemplares únicos. La base actual permite cajas. |
| Curación con coste, PP gestionados desde el equipo, mochila limitada y afinidad | Cómo evitar bloqueos de progreso y qué recursos conserva el jugador tras una derrota. |
| Entrenadores adaptativos | Se expresaron reservas. Definir qué información justificaría cambiar dificultad y cómo se comunica. |
| Movimiento libre con celdas de consulta | Determinar el evento alcanzado ante dos puertas, orientación de NPC, colisiones y distancia de seguidores. El coste gráfico de diagonales sigue abierto. |
| Combate táctico con unos cuatro aliados y PS rivales ocultos | Decidir orden visible, rondas o elección conjunta y qué feedback sustituye a la barra. |

El ensayo de movimiento libre en una rama no aprueba ocho orientaciones para todos los recursos. Tampoco una modalidad del enum de batalla demuestra la viabilidad del formato táctico.

## Compartir correcciones

Se estudiaron modularización dentro del repositorio, extracción posterior de un núcleo común, submódulos y subtree. Son opciones. Antes de decidir, identificar un cambio que ambos juegos deban recibir y otro que deba quedar aislado. No se ha acordado separar equipos en Azure ni modificar repositorios.

Base de comparación · [Combate](../battle/index.md), [captura](../battle/capture.md) y [desplazamiento 2D](../overworld/movement.md).

# PK2D · Documentación del proyecto

Para identificar qué versión estás observando, empieza por [configuración y lectura local](getting-started.md). La referencia integrada de esta edición es `main` en `f689d20f`. Los estudios de rama llevan su propio alcance.

| Pregunta | Recorrido |
|---|---|
| ¿Qué persiste al cambiar de partida? | [Responsabilidades](architecture/index.md) → [arranque](architecture/boot.md) → [guardado](progression/save.md) |
| ¿Por qué una pantalla vuelve al lugar equivocado? | [Interfaz y retorno](architecture/ui.md) → [ejecución de eventos](events/execution.md) |
| ¿Cómo llega una definición de entrenador a la batalla? | [Editores](editors/index.md) → [datos](architecture/data.md) → [acciones](battle/execution.md) |
| ¿Dónde investigar un salto o un defecto visual? | [Mapas](overworld/index.md) → [reflejos y máscaras](ui/visuals.md) o [puestos y animaciones](battle/presentation.md) |
| ¿Por qué cambió esta estructura? | [Decisiones históricas](decisions/index.md) |

Para la intención jugable consulta [proyecto](project/index.md), [combate](battle/index.md), [progresión](progression/index.md), [objetos](items/index.md), [mundo](overworld/exploration.md) y [eventos](events/index.md). Las propuestas de [mundo 3D](proposals/overworld-3d.md) y [entrada de nombres](proposals/text-and-names.md) describen experimentos. Ninguna página acredita por sí sola el resultado de ejecutar una escena.

## Trabajo por PBI

Consultar el [flujo de desarrollo](development/workflow.md), la [organización del tablero](azure-devops/index.md) y la [plantilla de PBI](azure-devops/pbi-template.md). Para retomar una entrega, revisar la [guía de continuidad](development/knowledge.md).

Cada página explica cómo funciona o cómo se usa un sistema. Priorizar ejemplos breves y rutas verificables. Conservar el historial detallado de entregas en Git y Azure DevOps.

---
name: pk2d-analyze-feature
description: Analiza una idea o sistema de PK2D, compara alternativas de diseño y estima su impacto antes de decidir el alcance. Para detallar una ficha concreta usa el refinamiento de PBI.
---

# Analizar una funcionalidad

Desde la raíz de `project.godot`, consulta `AGENTS.md` y las guías indicadas. Si falta una fuente, declara el límite y trabaja con la evidencia disponible dentro del alcance autorizado.

Parte de la necesidad, el resultado que vería el jugador o autor de contenido y las restricciones expresas. Es una consulta de solo lectura.

1. Delimita el producto con `docs/project/index.md`. Busca decisiones en `docs/decisions/index.md` y alternativas en `docs/proposals/index.md`. Usa la tabla de `AGENTS.md` para seleccionar la guía funcional y su recorrido técnico. Si hay un PBI de partida, lee su revisión y alcance primero.
2. Sigue un caso de uso desde la entrada hasta el resultado en scripts, escenas y recursos. Distingue lo integrado, el trabajo de otra rama, las modificaciones locales y las observaciones en ejecución. Si falta acceso, indica qué parte del análisis depende de él.
3. Contrasta las opciones viables con el mismo escenario. Valora experiencia del jugador, reutilización, persistencia, coste de autoría, regresiones y facilidad de prueba según corresponda. Recupera el motivo de alternativas descartadas antes de reabrirlas.
4. Si el resultado depende de una incógnita medible, propone un ensayo mínimo con criterio de salida. Si depende de una decisión de producto, formula la pregunta y explica qué cambia con cada respuesta.

Entrega la recomendación razonada, fuentes concretas, decisiones confirmadas, dudas y siguiente paso posible. Sigue `docs/development/workflow.md`. Mantén las sugerencias separadas de lo aprobado. No implementes ni generes altas en Boards durante el análisis.

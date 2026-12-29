# PK2D · Instrucciones del proyecto

PK2D es un RPG en Godot y GDScript. El código vive en GitHub y el trabajo se gestiona en Azure DevOps, proyecto **Godot PKMN**. Responde en castellano salvo petición distinta. Usa como raíz la carpeta de `project.godot`.

## Antes de actuar

- Identifica el resultado pedido y el alcance autorizado. Distingue analizar, redactar, implementar, probar y publicar. Aprovecha los permisos ya concedidos para la tarea.
- Comprueba rama, revisión, cambios locales y archivos afectados. El flujo habitual parte de `main`, trabaja uno o varios PBIs en una rama temporal y vuelve a `main` mediante PR. La rama 3D es experimental. Conserva el trabajo ajeno. Al retomar otra sesión, verifica que ves la misma revisión y los cambios relevantes.
- Para un PBI, empieza por la ficha vigente y el inventario relacionado. Después lee la guía funcional y contrasta el recorrido real en scripts, escenas y recursos.
- Si una conclusión depende de Git o Boards, intenta la lectura permitida. Distingue entre fuente no consultada, herramienta no disponible, operación rechazada, consulta fallida y resultado confirmado. Ver el catálogo MCP solo demuestra que la herramienta figura en él. Indica qué comprobaste, qué quedó pendiente y si los datos proceden de una guía histórica o de una consulta actual. Continúa con la evidencia disponible.
- Para la intención de diseño, prioriza la última decisión explícita del usuario en el mismo ámbito. Para el comportamiento, distingue código integrado, rama experimental, cambios locales y pruebas ejecutadas. Si una discrepancia cambia el requisito, explica las alternativas y consulta antes de implementar.

## Qué consultar según la tarea

Lee solo las guías pertinentes. Todas las rutas parten de la raíz y distinguen mayúsculas.

|Tarea|Puntos de entrada|
|---|---|
|Origen, alcance y orientación|`docs/project/index.md`, `docs/index.md` y `docs/getting-started.md`|
|Responsabilidades, sesión y datos|`docs/architecture/index.md`, `docs/architecture/boot.md` y `docs/architecture/data.md`|
|Mapas y desplazamiento|`docs/overworld/index.md`, `docs/overworld/movement.md` y `docs/overworld/exploration.md`|
|Eventos, condiciones y comandos|`docs/events/index.md` y `docs/events/execution.md`. Para un warp, añade arranque y mapas.|
|Combate y turnos|`docs/battle/index.md` y `docs/battle/execution.md`. Para BattleTurnController, añade `docs/battle/contracts/temporary-states-precedence.md`.|
|Daño, estados y campo|`docs/battle/calculation.md`, `docs/battle/effects.md` y `docs/battle/contracts/field-effects.md`|
|Puestos y animaciones|`docs/battle/presentation.md` y `docs/battle/contracts/BattleAnimationContract.md`|
|Captura, equipo, PC y persistencia|`docs/battle/capture.md`, `docs/progression/index.md`, `docs/ui/index.md` y `docs/progression/save.md`|
|Inventario y herramientas de contenido|`docs/items/index.md` y `docs/editors/index.md`|
|Pantallas, mensajes y efectos visuales|`docs/architecture/ui.md`, `docs/ui/index.md` y `docs/ui/visuals.md`|
|Motivos y alternativas|`docs/decisions/index.md` y `docs/proposals/index.md`. Consulta `docs/proposals/overworld-3d.md` solo si interviene 3D y `docs/proposals/text-and-names.md` para motes o etiquetas. Una propuesta sigue pendiente mientras falte una decisión.|

## Cómo trabajar

- **Análisis y planificación.** Sigue `docs/development/workflow.md`. Compara primero con lo existente. Distingue decisiones, propuestas, descartes y preguntas abiertas. Respeta las pausas de validación acordadas.
- **Boards.** Consulta `docs/azure-devops/index.md`, `docs/azure-devops/refinement.md` y `docs/azure-devops/pbi-template.md`. Separa existentes, cambios y altas. Comprueba duplicados, padre, iteración, dependencias y criterios. Antes de escribir, confirma la revisión vigente. Tras una operación autorizada, relee el resultado y comunica el ID y cualquier diferencia.
- **Implementación.** Sigue `docs/development/conventions.md` y el estilo del módulo. Reutiliza componentes. Trabaja por incrementos comprobables. Revisa consumidores y compatibilidad cuando cambien contratos o datos guardados.
- **Pruebas y revisión.** Usa `docs/development/testing.md`. Aísla las partidas de prueba. Relaciona cada criterio con su resultado observado o pendiente. En una revisión, presenta hallazgos por gravedad, ubicación e impacto. Una lectura estática o un estado Done no acreditan una prueba superada.
- **Entrega.** Contrasta los IDs `AB#` con el diff, el título y el cuerpo de la PR. Resume cambios propios, comprobaciones, limitaciones y decisiones pendientes.
- **Continuidad.** Sigue `docs/development/knowledge.md`. Identifica la guía o decisión afectada y actualízala dentro del alcance autorizado. Si queda pendiente, señala el cambio necesario y el siguiente paso. No dependas de conversaciones privadas para explicar una decisión.

## Límites

El análisis, la revisión y la preparación de texto son de solo lectura salvo autorización adicional. Modifica archivos únicamente dentro del encargo. Requieren autorización expresa los cambios de rama, commits, pushes, merges, etiquetas, publicaciones y escrituras externas, incluidos creación, edición y cierre de elementos de Boards. No guardes secretos ni los incluyas en informes. No modifiques la memoria persistente sin petición expresa.

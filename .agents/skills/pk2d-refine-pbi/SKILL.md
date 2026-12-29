---
name: pk2d-refine-pbi
description: Redacta o refina el contenido de un PBI de PK2D a partir de un ID o una idea. Produce un borrador y diferencias revisables sin escribir en Azure DevOps.
---

# Refinar un PBI

Desde la raíz de `project.godot`, consulta `AGENTS.md` y las guías indicadas. Si falta una fuente, declara el límite y trabaja con la evidencia disponible dentro del alcance autorizado.

Para una petición de texto, incluso si se habla de un PBI nuevo, trabaja en conversación. Consulta `docs/azure-devops/refinement.md` y `docs/azure-devops/pbi-template.md`.

1. Lee la ficha vigente en Godot PKMN o identifica la propuesta sin ID. Busca candidatos relacionados antes de sugerir una nueva alta. Comprueba padre, revisión, iteración, dependencias, criterios propios y criterios dentro de la descripción. Si Boards no responde, usa la copia aportada e identifica los datos sin verificar.
2. Contrasta la intención aprobada con la guía y los consumidores reales. Si una rama utiliza otra solución, presenta la diferencia y pregunta por el requisito que cambiaría. Mantén intacto el requisito vigente mientras se decide.
3. Propón ampliar, separar o conservar según los resultados que puedan aceptarse por separado. Para un `[Spike]` define pregunta, prueba mínima, límites, evidencia y decisión esperada. Aplaza el desglose de tareas salvo petición.
4. Redacta solo los campos pedidos o la plantilla completa si procede. Incluye casos verificables y compatibilidad cuando afecte a datos existentes. Separa notas internas y preguntas del texto para Boards. Evita duplicar criterios en dos campos.

Para un ID existente, presenta diferencias por campo y lo que se conserva. Para una propuesta, indica padre e iteración sugeridos y las dependencias aún sin validar. Respeta las pausas de revisión acordadas. La entrega de un borrador no cambia estado, crea tareas ni autoriza su publicación.

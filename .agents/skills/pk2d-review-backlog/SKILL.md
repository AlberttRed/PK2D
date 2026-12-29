---
name: pk2d-review-backlog
description: Revisa el inventario de un hito, feature o área de Godot PKMN para detectar solapamientos, huecos y dependencias y proponer una secuencia. Solo lectura.
---

# Revisar el backlog

Desde la raíz de `project.godot`, consulta `AGENTS.md` y las guías indicadas. Si falta una fuente, declara el límite y trabaja con la evidencia disponible dentro del alcance autorizado.

Usa el ámbito solicitado, la fecha de corte y los filtros reales. Consulta `docs/azure-devops/index.md` y `docs/azure-devops/refinement.md` desde la raíz de `project.godot`.

1. Consulta Azure DevOps mediante la conexión disponible. Obtén IDs y después los campos necesarios por lotes. Agota la paginación en el ámbito solicitado o indica el límite. Deduplica por ID. Separa PBIs, bugs y tareas al contar.
2. Revisa padre, iteración y relaciones por separado. Para localizar trabajo relacionado busca también por términos anteriores, en cerrados, raíz, Backlog y otros hitos. Mantén esos resultados fuera de los totales del ámbito original cuando corresponda.
3. Compara las revisiones si una ficha parece trasladada. Contrasta los posibles duplicados por resultado y criterios, no solo por título. Confronta la documentación del sistema y la implementación antes de llamar hueco a una capacidad.
4. Ordena por dependencias verificadas y explica aparte las inferidas. Señala ciclos o decisiones que impidan priorizar.

Entrega cobertura, totales reconciliados y lista por ID con evidencia, resultado, acción sugerida y orden. Distingue conservar, ajustar, trasladar, posible duplicado, alta candidata y cuestión abierta. Si solo tienes un inventario exportado, fecha la muestra y deja pendiente la comprobación en vivo. Sin inventario, entrega el alcance de búsqueda y hallazgos locales, sin inventar cifras. No cambies fichas ni relaciones.

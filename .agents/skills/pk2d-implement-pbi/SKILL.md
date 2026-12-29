---
name: pk2d-implement-pbi
description: Implementa en el proyecto Godot PK2D un PBI o cambio de código expresamente autorizado. Para planificación, diagnóstico o revisión sin edición mantén el trabajo en lectura.
---

# Implementar un PBI

Desde la raíz de `project.godot`, consulta `AGENTS.md` y las guías indicadas. Si falta una fuente, declara el límite y trabaja con la evidencia disponible dentro del alcance autorizado.

Identifica los criterios acordados, la rama y el alcance autorizado. Consulta el elemento vigente en Godot PKMN si hay ID. Si falta acceso, usa los requisitos disponibles y señala el límite. Si un criterio decisivo es desconocido o contradictorio, acláralo antes de modificar la parte afectada.

1. Lee `docs/development/workflow.md` y `docs/development/conventions.md`. Usa `AGENTS.md` para elegir guías, decisiones y contratos. Revisa el árbol local y separa los cambios previos del trabajo propio.
2. Sigue un recorrido desde el llamante hasta el resultado. Busca implementaciones reutilizables y consumidores en scripts, señales, escenas, recursos y partidas. Comprueba si interviene una ruta experimental. Explica las consecuencias relevantes antes del cambio.
3. Implementa el incremento mínimo que permita verificar el criterio y continúa con el resto autorizado. Mantén responsabilidades, estilo y compatibilidad. Si hay una edición concurrente incompatible, preserva el trabajo ajeno y resuelve el conflicto antes de sobrescribir.
4. Comprueba el diff y los casos de `docs/development/testing.md` aplicables. Usa datos aislados. Distingue resultados ejecutados de inferencias. Evalúa el impacto documental según `docs/development/knowledge.md` y edita solo dentro del permiso recibido.

Entrega archivos modificados, cobertura por criterio, regresiones comprobadas y pendientes. El encargo de implementación por sí solo no incluye cambiar rama, hacer commit, publicar PR, actualizar Boards o marcar Done.

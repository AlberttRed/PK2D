---
name: pk2d-prepare-pr
description: Prepara título y descripción Markdown para una pull request de PK2D a partir del diff y los PBIs asociados. Solo prepara el texto, sin publicación.
---

# Preparar una PR

Desde la raíz de `project.godot`, consulta `AGENTS.md` y las guías indicadas. Si falta una fuente, declara el límite y trabaja con la evidencia disponible dentro del alcance autorizado.

Sigue `docs/development/workflow.md`. Identifica rama origen, destino y diferencias efectivas desde la base común. Distingue cambios incluidos en la rama de trabajo local aún sin integrar. Si solo hay un parche, ciñe la propuesta a ese material.

1. Reúne las referencias a elementos de Godot PKMN. Verifica ID, título y alcance contra el diff y las revisiones disponibles. Un número de PR no identifica un PBI. Si asunto y cuerpo discrepan, explica el conflicto y deja fuera del título los IDs dudosos. Si Boards está desconectado, distingue referencias locales de asociaciones remotas verificadas.
2. Resume el resultado común en castellano. Para una entrega individual usa como referencia el título de la ficha. Añade al final entre paréntesis los IDs contrastados con formato `AB#` seguido del número. Evita atribuir a la PR PBIs futuros o cambios ajenos.
3. Entrega un cuerpo Markdown listo para copiar con objetivo, cambios por ID, pruebas efectivamente realizadas, pendientes, compatibilidad y riesgos pertinentes. Marca las comprobaciones que proceden de informes ajenos. Mantén las preguntas al usuario fuera del cuerpo.
4. Si falta información para un título fiable, entrega una versión provisional con la incertidumbre explicada por separado.

Preparar texto no implica crear o modificar una PR, cambiar rama, hacer commit, push o merge ni escribir en Boards.

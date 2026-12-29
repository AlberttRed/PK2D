---
name: pk2d-update-docs
description: Determina o aplica actualizaciones de documentación de PK2D tras una decisión, entrega o cambio de contrato. Admite análisis de impacto sin edición y traspaso entre agentes.
---

# Actualizar el conocimiento

Desde la raíz de `project.godot`, consulta `AGENTS.md` y las guías indicadas. Si falta una fuente, declara el límite y trabaja con la evidencia disponible dentro del alcance autorizado.

Identifica qué cambió, en qué ámbito, cuándo y con qué evidencia. Lee `docs/development/knowledge.md`. Si solo se pide identificar el impacto, entrega destinos y cambios propuestos. Edita únicamente los documentos autorizados.

- Distingue intención aprobada, comportamiento de la revisión y comprobación en ejecución. Si se trata de una idea o ensayo, revisa `docs/proposals/index.md`. Si cambia un contrato, localiza la fuente única y sus consumidores. Para una decisión duradera revisa `docs/decisions/index.md` y conserva las alternativas y motivos relevantes.
- Mantén la explicación vigente en la guía del sistema. Cuando una decisión sustituya otra, delimita qué parte sigue válida y enlaza ambas direcciones. Reserva los estados e iteraciones para Boards. Una corrección puntual sin cambio de contrato puede bastar con la evidencia de entrega.
- Si se autorizó la edición, comprueba enlaces relativos, capitalización, anclas y navegación de `mkdocs.yml`. Mantén una fuente única en `docs/battle/contracts/` para cada contrato de combate. Antes de mover contratos comprueba consumidores y autorización. Para una construcción local autorizada consulta `docs/getting-started.md` y usa una salida temporal con el entorno disponible.
- Al cambiar de agente, identifica revisión, diff pendiente, criterio en curso, decisión y próxima acción permitida. Omite conversaciones privadas, datos personales y secretos.

Entrega archivos afectados, motivo, verificaciones y pendientes. No publiques, actualices memoria, cambies instrucciones o Skills ni amplíes el archivo histórico por iniciativa propia.

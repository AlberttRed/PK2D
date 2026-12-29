---
name: pk2d-review-changes
description: Revisa un diff, rama o PR de PK2D para localizar defectos concretos, regresiones y lagunas de prueba. Entrega hallazgos sin aplicar correcciones.
---

# Revisar cambios

Desde la raíz de `project.godot`, consulta `AGENTS.md` y las guías indicadas. Si falta una fuente, declara el límite y trabaja con la evidencia disponible dentro del alcance autorizado.

Determina qué se revisa. Para cambios locales distingue lo preparado, lo pendiente y los archivos nuevos relevantes. Para una rama o PR verifica el destino real y la base común. No cambies de rama. Si falta el diff remoto, delimita la revisión al material disponible.

- Consulta los PBIs asociados y criterios si están accesibles. Aplica `docs/development/workflow.md` y `docs/development/conventions.md` junto con las guías del sistema. Contrasta las referencias AB# del asunto y el cuerpo con el contenido efectivo.
- Lee los llamantes y consumidores de cada cambio significativo. Sigue fallos, retornos anticipados, esperas, recursos compartidos y compatibilidad con datos previos cuando proceda. Distingue defectos introducidos de problemas preexistentes y preferencias de estilo.
- Para cada hallazgo explica una condición alcanzable, el resultado esperado, la conducta observada o deducida y el impacto. Propón cómo comprobarlo siguiendo `docs/development/testing.md`. Si depende de un dato desconocido, formula una duda en lugar de afirmar un fallo.

Presenta primero hallazgos por gravedad con archivo y línea o símbolo, después dudas, cobertura y riesgos residuales. Si no hay defectos identificados, dilo y delimita lo que quedó sin comprobar. No edites, publiques comentarios, apruebes ni integres la PR.

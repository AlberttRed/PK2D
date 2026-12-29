# Flujo de trabajo compartido

## Empezar por la petición

Identificar resultado esperado, alcance autorizado, revisión y cambios locales. Consultar instrucciones aplicables, PBI vigente y documentación del sistema. Comparar primero con lo ya construido. Separar decisión del usuario, sugerencia anterior, comportamiento leído y resultado observado. Si cambia el producto o hay dos requisitos incompatibles, formular la pregunta concreta antes de implementar.

|Petición|Entrega esperada|Límite|
|---|---|---|
|Analizar una funcionalidad|Necesidad, alternativas, costes, impacto, dudas y recomendación|Sin implementación|
|Revisar backlog|Inventario, solapamientos, huecos y secuencia razonada|Consulta de Boards|
|Refinar o redactar|Borrador por ID y diferencias propuestas|El texto aprobado por sí solo no autoriza escribir|
|Crear o actualizar en Boards|Operación expresamente autorizada, relectura y resultado|No ampliar a otras fichas o estados|
|Implementar|Cambio acotado, pruebas y documentación afectada|No incluye por defecto commit, push, cambio de rama, PR ni cierre|
|Revisar cambios|Hallazgos por gravedad, ubicación, impacto y evidencia|Sin corrección automática|
|Probar|Casos, entorno, resultados y cobertura pendiente|Aislar datos y efectos secundarios|
|Preparar PR|Título y cuerpo listos para revisión|Sin publicación|
|Actualizar documentación|Cambio autorizado, motivo y comprobación de enlaces|Sin publicar ni modificar instrucciones por inferencia|

## Análisis y ejecución incremental

1. Acordar qué comportamiento se busca. Si el usuario está aprendiendo o pide firmas, ajustar el nivel de detalle. En un análisis por pasos, dejarle probar la parte indicada antes de avanzar. Una autorización para un bloque completo permite resolverlo sin pedir permisos repetidos.
2. Seguir un recorrido real desde el llamante hasta el resultado. Revisar datos, escenas, código y operaciones relacionadas. Comparar las alternativas con los mismos criterios de compatibilidad, esfuerzo, riesgo y facilidad de prueba.
3. Separar lo decidido, lo que conviene investigar y lo descartado con su motivo. Para trabajo de tablero aplicar [refinamiento](../azure-devops/refinement.md). En una migración definir lectura de datos anteriores y salida esperada.
4. Si hay autorización de desarrollo, reutilizar la estructura existente y comprobar primero el caso mínimo. El antecedente de TileMotionSystem fue ensayar el salto antes de extender el mecanismo. No extrapolar un prototipo sin evidencia.
5. Revisar el diff propio y las interacciones con cambios locales ajenos. Informar primero de pérdidas de datos, bloqueos y regresiones. Distinguir errores reproducidos de riesgos estáticos. Vincular [pruebas](testing.md) a cada criterio.
6. Cerrar el informe con archivos afectados, comprobaciones, limitaciones, decisiones pendientes y [conocimiento que cambia](knowledge.md). No atribuir modificaciones anteriores al trabajo recién realizado.

## Ramas y unidad de revisión

El flujo habitual de PK2D parte de `main`. Se crea una rama temporal para desarrollar uno o varios PBIs, se abre una PR contra `main` y se integra el cambio tras la revisión. Para la siguiente entrega se parte de la base actualizada. La rama `spike/overworld3D` sirve para experimentar con Godot 3D y queda fuera de ese flujo habitual. Comprobar el destino de cada PR y respetar los permisos del encargo.

Se describieron ramas `feature/XXX` y `bug/XXX` como pauta manual. En el repositorio también existen nombres descriptivos como `feature/nameEntryUI` y `spike/overworld3D`. Confirmar rama de trabajo y destino efectivo. Una rama encadenada puede dirigirse a otra rama de desarrollo. Comprobar la base antes de interpretar el diff.

Se expresó preferencia por proteger main, integrar mediante PR y usar squash para mantener legibilidad. La política remota actual y el cliente usado se comprueban aparte. Conservar trabajo local ajeno. No ejecutar cambios de rama, descartes, commits, pushes, merges, creación de etiquetas ni eliminación de ramas fuera del permiso recibido.

Una PR por PBI es una unidad sencilla para un cambio aislado. Reunir varios cuando resuelvan un mismo recorrido y resulte más claro revisarlos juntos. Por ejemplo, la PR 96 integró 611–615. Listar alcance y pruebas por ID. Separar cambios con riesgos o ciclos de aprobación distintos.

## Commit y PR

Para un cambio simple, partir del título del PBI y añadir su ID comprobado. Para varios, resumir el cambio común e incluir las referencias al final entre paréntesis. En Git se observa `AB#` seguido del número. Un número de PR como `#96` cumple otra función. La asociación efectiva se verifica en Boards si importa.

Ejemplo reconstruido de título para una entrega agrupada

```text
Plantillas de equipo y ampliación del editor de datos (AB#611, AB#612, AB#613, AB#614, AB#615)
```

Cuerpo sugerido para una PR en Markdown

```markdown
## Objetivo
[Resultado y motivo]

## Cambios por PBI
- AB#<id> — [cambio efectivo y límites]

## Pruebas
- [criterio, entorno, resultado y evidencia]
- [pendiente y motivo]

## Compatibilidad y riesgos
[datos anteriores, impacto, documentación y recuperación si procede]
```

Contrastar título, cuerpo, diff y fichas. En `608a3c7f` el asunto cita 569 y el cuerpo describe 589. El diff de aprendizaje justifica señalar la discrepancia. No corregir el historial ni inferir el enlace remoto. Si se autorizó una publicación, verificar después referencias y resultado dentro del alcance recibido.

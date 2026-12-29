# Godot PKMN · Cómo leer el tablero

El código de PK2D se mantiene en GitHub. Azure DevOps reúne alcance, planificación, relaciones y seguimiento del proyecto Godot PKMN. Para reconstruir una entrega hacen falta el ID y la revisión del elemento, el cambio efectivo en Git y la evidencia de prueba. Un estado por sí solo responde a la pregunta administrativa.

## Ubicar un trabajo

1. Confirmar proyecto y buscar por ID. Para una idea nueva, buscar también por resultado, nombres anteriores, clase afectada y sinónimos. Incluir cerrados, Backlog, raíz y otras iteraciones.
2. Leer tipo, padre y relaciones antes de inferir la jerarquía. El recorrido habitual es épica → feature → PBI → tareas. El PBI 84 cuelga de la épica 7. Los bugs 857 y 858 tienen como padre la feature 120. Estas excepciones importan al consultar por hijos.
3. Distinguir pertenencia funcional e iteración. El padre de 589 es la feature 37 y el de 651 la 25. Ambos PBIs pertenecen al hito D aunque esas features estén en A. Copiar la iteración del padre produciría una clasificación errónea.
4. Si el trabajo parece nuevo, revisar las revisiones del mismo ID. El PBI 326 pasó de D a E el 3 de enero de 2026. El 331 ya estaba en E desde su creación. Un traslado conserva identidad.
5. El autor comunicó que configuró Backlog como destino por defecto en una etapa. Confirmar la configuración vigente para trabajo sin hito. Para ordenar trabajo mirar backlog e iteración del equipo. Para seguir tareas bajo un PBI consultar el Taskboard correspondiente. Verificar equipo, filtros e iteración activa antes de diagnosticar ausencias. Si la consulta es parcial, delimitar la muestra.

## Hitos por nombre y fecha

Los nombres cambiaron durante la planificación. Para referencias históricas conservar nombre completo, fecha de consulta e ID. Esta tabla corresponde al contraste del 28 de diciembre de 2026 y a las etiquetas locales observadas. Las fechas son de etiqueta, sin inferir día de distribución.

|Iteración|PBIs Done / total|Referencia local y fecha|
|---|---|---|
|A — Overworld mínimo|25 / 25|Sin etiqueta identificada en el corte|
|B — Combate básico|61 / 61|`hito2-combate-basico` · 15 octubre 2025|
|C — Overworld avanzado|70 / 70|`hito3-overworld-avanzado` · 24 enero 2026|
|D — Sistemas centrales de progresión|45 / 45|`hito4-sistemas-progresion` · 1 mayo 2026|
|E — Combate avanzado|88 / 88|`hito5-combate-avanzado` · 31 agosto 2026|
|F — Hubs y economía|29 / 47|En curso en este corte|
|Raíz Godot PKMN|14 / 27|Incluye trabajo de Overworld 3D|
|Backlog|0 / 27|Verificar antes de asignar|

El nombre de una etiqueta y el texto de su anotación son datos distintos. La etiqueta de E apunta a `8391b907`. Para acreditar distribución buscar además artefacto, plataforma, versión y canal. Un ejecutable local, un tag, una publicación y una prueba de usuario son evidencias diferentes.

## Interpretar estados

New identifica trabajo registrado, Approved la aprobación registrada en Boards, Committed aparece en revisiones de trabajo asumido y Done indica cierre registrado. Son lecturas operativas del historial. No se ha establecido una secuencia obligatoria de transiciones ni una equivalencia universal con las columnas. La revisión de un PBI puede mostrar estados intermedios que ya no aparecen en la foto actual.

Por ejemplo, 890 y 891 figuraban Approved con tareas 951 y 952 In Progress. No propagar estados entre niveles ni deducir de ellos permiso de ejecución. Para decidir hoy consultar el elemento vigente, sus relaciones y el [procedimiento de refinamiento](refinement.md).

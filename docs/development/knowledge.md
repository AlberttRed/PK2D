# Conocimiento que se mantiene durante el desarrollo

El archivo de migración conserva el corte histórico. El trabajo futuro se recupera mediante documentación compartida de la revisión, PBIs y Git. Un acuerdo que solo esté en un chat puede perderse al cambiar de herramienta. Registrar la decisión duradera en su destino cuando se autorice la edición. No hace falta exportar todas las conversaciones.

## Elegir dónde actualizar

|Novedad|Destino y condición|
|---|---|
|Pregunta puntual o corrección sin cambio de contrato|PBI, prueba o diff suficiente cuando deja evidencia recuperable|
|Nueva regla jugable confirmada|Guía del sistema, con estado de implementación y caso límite|
|Cambio técnico que afecta a consumidores|Contrato o guía técnica y referencias desde el sistema|
|Decisión costosa de redescubrir|Registro en `docs/decisions/` con motivo y alternativas|
|Idea sin aprobar o rama de prueba|`docs/proposals/` con fecha, alcance e incógnitas|
|Cambio de método confirmado|Guía única de desarrollo o Boards. Revisar los procedimientos que la consultan si existen|
|Estado, iteración y relaciones|Azure DevOps. Una tabla histórica en docs lleva fecha de corte|
|Material antiguo recuperado o error de migración|Corrección específica en el archivo histórico con procedencia|

## Al cambiar una decisión

Registrar identificador, fecha y fuente de aprobación, alcance, necesidad, opciones evaluadas, motivo de la elección, consecuencias, validación y preguntas abiertas. Enlazar la decisión anterior y la nueva en ambos sentidos, explicar qué queda sustituido y conservar la motivación anterior. Actualizar el comportamiento vigente en una sola guía. Separar diseño aprobado, implementación integrada y comprobación en ejecución.

Ejemplo hipotético. Si se aprobara el paso de 2D a 3D para un conjunto de mapas, precisar los mapas y las transiciones afectadas, revisar el estudio y las guías de mundo, eventos y guardado. Conservar aparte las rutas no incluidas. Ni el prototipo ni un PBI de warp constituyen por sí mismos esa aprobación.

## Lectura en navegador

El sitio se mantiene en `docs/` con navegación explícita en `mkdocs.yml`. Para el entorno local consultar `docs/getting-started.md`. Revisar rutas relativas, mayúsculas, navegación y salida temporal antes de integrar. Los [contratos de combate](../battle/index.md#contratos-tecnicos) se mantienen en `docs/battle/contracts/`. Actualizar la fuente única y sus consumidores. Construir localmente, publicar y distribuir son acciones separadas. Excluir credenciales, conversaciones y rutas privadas del contenido compartido.

## Traspaso entre Codex y Cursor

```text
Objetivo y límite autorizado
PBI, revisión y criterio en curso
Rama, commit y cambios locales relevantes
Guía o decisión consultada y motivo
Pruebas realizadas, resultado y pruebas pendientes
Archivos en edición y responsable
Pregunta abierta y siguiente paso permitido
```

El receptor contrasta la ficha y el árbol que realmente ve. Si falta un cambio local, comunicar la diferencia antes de trabajar sobre una base distinta. Evitar ediciones concurrentes de los mismos archivos. Un resumen facilita localizar evidencia y no transmite permisos de otra sesión.

## Auditoría ligera de hito

Comparar PBIs y bugs con integración efectiva por ID, pendientes y pruebas. Revisar ramas aún abiertas, decisiones reemplazadas, propuestas que ya tengan resolución y enlaces de las páginas afectadas. Distinguir estado de Boards, etiqueta, artefacto y distribución. Entregar discrepancias y proponer ajustes acotados. La auditoría no autoriza cierres, publicación o cambios de etiquetas.

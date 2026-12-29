# Del análisis al PBI revisable

## Revisar primero lo que existe

Partir de la necesidad y de cómo se sabrá que está resuelta. Confirmar si se está analizando un sistema, ordenando un hito, refinando una ficha concreta o preparando su alta. Mantener el límite de [autorización](../development/workflow.md).

1. Obtener [inventario](index.md) por feature, hito y áreas relacionadas, incluyendo bugs y trabajo terminado. Conservar IDs, revisiones y filtros. Distinguir PBIs ya redactados de ideas pendientes de análisis. Una lista aportada por el usuario puede ser un subconjunto.
2. Leer descripción, criterios propios y embebidos, dependencias, tareas y decisiones posteriores. Revisar código, escenas, recursos y pruebas en la rama indicada. Marcar por separado lo integrado, lo que solo existe en otra rama, el cambio local y el comportamiento sin probar.
3. Devolver una tabla con ID o candidato, resultado, evidencia, diferencia, acción propuesta y dependencia. Usar las categorías conservar, modificar, trasladar, posible duplicado, alta y consulta pendiente. Una ficha ya implementada puede necesitar aclaración o validación en vez de desarrollo.
4. Ordenar por lo que desbloquea el siguiente resultado comprobable. Indicar qué relación está registrada y cuál se deduce técnicamente. Distinguir una dependencia de un elemento relacionado y de la jerarquía padre-hijo. Si B necesita que termine A, proponer A como predecesor y B como sucesor. Si A requiere B y B requiere A, aislar primero el contrato mínimo compartido.
5. Revisar por feature y detallar cada PBI en el orden acordado. Para el trabajo uno a uno entregar la siguiente [ficha](pbi-template.md) y dejar espacio para validación. Si se ha solicitado un lote, mantener los límites y el orden dentro de él. Desglosar tareas al decidir el enfoque del desarrollo, salvo petición anterior.

## Cuándo separar

|Situación|Tratamiento y precedente|
|---|---|
|Mismo resultado y mismos casos de aceptación|Ampliar la ficha y mostrar el cambio. Añadir detalle a los cinco PBIs 669–673 de animación no exigía un sexto por cada matiz. El contrato de 675 tiene un resultado documental propio.|
|Núcleo reutilizable y presentación con decisiones independientes|Separar detección y aprendizaje por nivel de la interacción para reemplazar un movimiento, como en 589 y 651. Un origen futuro como la mochila no se convierte en dependencia del primer corte.|
|Un componente tiene varios consumidores|Distinguir curación del equipo y comando genérico (822), secuencia del centro (823) y reaparición tras derrota (824). Comprobar la dirección de cada dependencia con la ficha.|
|Resultado nuevo frente a desviación|Describir una desviación reproducible respecto de un requisito aceptado como Bug. Proponer un PBI si se amplía alcance. Consultar si el requisito nunca se decidió.|
|Una entrega toca varios PBIs|La unidad de revisión en Git puede reunir resultados relacionados. Mantener trazabilidad y pruebas por ID aunque compartan PR.|

## Investigación y validación

El antecedente elegido para investigar es un PBI con prefijo `[Spike]`. Expresar pregunta, hipótesis, escenario mínimo, límites, evidencia esperada y qué decisión se podrá tomar. Una demo integrada como 84 permite comprobar la interacción de piezas ya desarrolladas. El componente reutilizable conserva su alcance de implementación. Una comparación documental puede resolverse en una nota si cubre la necesidad sin crear trabajo adicional.

En 3D, separar seleccionar el sistema por mapa (971), trasladarse dentro del mundo 3D (982), cambiar de mundo (983) y emitir una decisión (960). Un prototipo funcional no responde por sí mismo a la pregunta de adopción. Si faltan medidas, documentar la incertidumbre.

## Caso de refinamiento de 954

- **Conservar** el requisito de fidelidad de fuente y sombras. Leer el criterio de RichTextLabel y comparar la escena base con `feature/nameEntryUI`, en particular `98592e5d`.
- **Diferencia**. HPBar de la rama usa Label con sombras apiladas. Queda por determinar qué cajas necesitan texto enriquecido. Probar BBCode, recorte, escalado y sombras por pantalla.
- **Consulta de diseño**. ¿Debe conservarse RichTextLabel en todas las superficies o se admite Label en texto simple? Hasta decidirlo, mantener la tecnología pedida en la ficha y presentar la variante como alternativa. Evitar crear un duplicado, reescribir criterios o cerrar el trabajo por el aspecto de una sola barra.

## Del borrador a una operación autorizada

Distinguir aprobar el texto de autorizar un alta, una actualización o un cierre. Si la solicitud ya autoriza la operación concreta, continuar dentro de ese alcance. Antes de escribir, volver a consultar el ID y revisión o repetir la búsqueda de duplicados. Si hay cambios concurrentes, comparar y preservar las ediciones ajenas. Resolver cualquier conflicto de alcance antes de aplicar.

En una alta comprobar proyecto, tipo, padre propuesto, iteración y campos acordados. En una modificación mostrar el antes y el después de los campos afectados y conservar los demás. Evitar inventar asignaciones, fechas, estados o relaciones. Si una operación devuelve un resultado incierto, buscar primero el elemento creado. Verificar por relectura ID, revisión, relación, contenido y presentación. Informar de cualquier éxito parcial y de lo pendiente. Sin acceso o sin autorización, entregar el borrador y precisar qué sigue sin verificar.

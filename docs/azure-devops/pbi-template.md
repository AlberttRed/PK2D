# Plantilla de PBI y ejemplos

**Plantilla de referencia para nuevas fichas.** Históricamente conviven distintas estructuras. La información mínima útil responde a qué cambia, dentro de qué alcance y cómo se comprobará. La tabla distingue campos del tablero y notas para revisar en conversación.

|Contenido|Dónde se utiliza|
|---|---|
|Operación, ID y revisión de partida|Cabecera de revisión. Alta, ajuste, traslado o sustitución propuesta. Conservar el ID anterior cuando proceda.|
|Título|`System.Title`. Resultado concreto, en castellano, con nombre técnico si ayuda a localizarlo. Prefijo `[Spike]` para el ensayo convenido.|
|Feature y padre|Consultar relación real y nombre. Para nuevas fichas proponer el padre por ID. Si no está claro, dejarlo pendiente.|
|Iteración|`System.IterationPath`. Confirmar la ruta del proyecto. Explicar por separado el orden sugerido.|
|Descripción|`System.Description`. Objetivo, situación actual, alcance, exclusiones y dependencias. Añadir migración o compatibilidad si cambia un formato.|
|Criterios de aceptación|Priorizar `Microsoft.VSTS.Common.AcceptanceCriteria` al crear. Cada criterio expresa condición, acción y salida observable. En fichas antiguas comprobar también la descripción.|
|Etiquetas|`System.Tags`. Reutilizar etiquetas existentes pertinentes. Distinguir propuesta de etiquetas ya asignadas.|
|Relaciones y cuestiones abiertas|Separar relaciones verificadas de candidatas. Las dudas que cambian el alcance vuelven al usuario antes de fijar el criterio.|

## Borrador para copiar

```text
Operación e ID      [alta o cambio sobre ID y revisión]
Título              [resultado]
Padre               [tipo, ID y nombre]
Iteración           [ruta comprobada o pendiente]
Descripción
  Objetivo          [qué se consigue y para quién]
  Situación actual  [qué hay y dónde se observa]
  Incluye           [casos y límites]
  Queda fuera       [trabajo diferido y referencia]
  Dependencias      [qué debe estar disponible y por qué]
  Migración         [solo cuando corresponda]
Criterios de aceptación
  AC-01             [condición, acción, resultado]
  AC-02             [alternativa o límite]
  AC-03             [regresión relevante, si procede]
Etiquetas           [existentes o propuestas]
Para revisión       [preguntas, evidencia y cambios de alcance]
```

El número de criterios se adapta al caso. Eliminar apartados vacíos, tareas prematuras y notas para el agente del contenido que se envía al tablero. La numeración facilita enlazar [pruebas](../development/testing.md). No es un requisito histórico uniforme.

## Formato por destino

- **Conversación**. Markdown legible con diferencias respecto a la versión vigente. Si se solicita solo descripción y criterios, entregar esos campos.
- **Boards**. Verificar qué representación admite el campo y el editor utilizado. Para contenido enriquecido compatible con HTML, usar párrafos y listas sencillas. Para texto plano, líneas numeradas sin sintaxis decorativa. Evitar pegar a ciegas encabezados o asteriscos de Markdown. Comprobar lo guardado y, si hay acceso visual, lo renderizado. El PBI 303 motivó esta precaución.
- **Fichas con criterios embebidos**. Conservar una única versión coherente. Si se propone separar el campo, mostrar el cambio y comprobar que no se pierde información. No migrar automáticamente el histórico.
- **PR**. Markdown y referencias AB# según el [flujo de trabajo](../development/workflow.md).

## Ejemplos reales depurados

Son resúmenes para ilustrar el método. La revisión de Boards conserva el detalle original. Ninguno representa una solicitud de alta.

### 84 · [Spike] Validar dos mapas y un evento

Padre 7, épica Overworld y Exploración. Hito A. Etiquetas observadas `demo`, `mvp`, `spike` y `validación`.

**Objetivo**. Demostrar que movimiento, colisiones, warp y diálogo funcionan dentro de la misma sesión.

- AC-01. Al caminar sobre la cuadrícula, una celda bloqueada impide avanzar.
- AC-02. Al activar el warp se alcanza el segundo mapa.
- AC-03. Al interactuar con el evento humanoide aparece su mensaje en MessageBox.
- AC-04. El recorrido completo se realiza en una misma ejecución.

### 589 y 651 · Aprender un movimiento

El título de 589 menciona varios orígenes. El mínimo descrito se centra en subir de nivel. Padre 37, hito D. Un criterio del núcleo comprueba que al asignar especie se construye la lista de aprendizaje con movimiento, tipo y nivel. Otro comprueba la detección al alcanzar el nivel correspondiente.

En 651, padre 25 del mismo hito, el resultado es la interacción. Contrastar el caso con hueco y el caso de cuatro movimientos con decisión de reemplazo. La posibilidad de reutilizar la interfaz desde la mochila queda diferenciada del origen efectivamente probado. Ninguna de las dos fichas traía etiquetas en la muestra.

### 971 · Selección del mundo al cargar mapa

Padre 967, raíz de Godot PKMN. Etiquetas `3d`, `events`, `overworld` y `spike`. Ejemplo de criterios dentro de la descripción. El coordinador elige el sistema según el mapa al configurar la partida. Comprobar un mapa de cada tipo. Se excluye el warp entre ambos mundos. Esa capacidad se rastrea en 983. La etiqueta spike tampoco implica que el título lleve siempre el prefijo.

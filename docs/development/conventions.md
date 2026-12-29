# Convenciones de desarrollo

## Alcance de las convenciones

La configuración del repositorio, las preferencias expresas y los patrones observados tienen distinta fuerza. Los nombres siguientes orientan código nuevo en GDScript. Conservar interfaces existentes al hacer un cambio acotado. Una normalización masiva requiere su propio alcance y comprobación de consumidores.

|Elemento|Referencia para código nuevo|Evidencia y excepciones|
|---|---|---|
|Texto|UTF-8 y LF para texto normalizado|`.editorconfig` y `.gitattributes`. Revisar las excepciones binarias antes de interpretar el diff.|
|Clase con nombre|PascalCase, por ejemplo `BattleTurnController`|En main predominan nombres sin guiones bajos. `DamageCalculator_Gen5` ilustra una variante.|
|Script y escena|Mantener el nombre del componente y la carpeta de su dominio|`Scripts/Battle/TestBattle.gd` y `Scenes/Battle/TestBattle.tscn`. Los plugins incluyen scripts en snake_case. Comprobar mayúsculas y rutas `res://`.|
|Función y variable|snake_case, por ejemplo `debug_mode` o `_load_overworld_scene`|Existen funciones anteriores como `wildMoveFailNoTargetTestBattle`. El guion bajo inicial señala intención interna. No garantiza privacidad.|
|Señal|snake_case y nombre de hecho observable como `battle_finished`|Se conserva también `newMoveLearned`. Revisar emisores y conexiones de escena al modificar una señal.|
|Constante|Mayúsculas con guion bajo como `SAVE_DIR_PATH`|Las referencias a scripts y símbolos antiguos pueden seguir otra forma.|

Los recuentos se calcularon sobre Scripts y Services de main en `f689d20f`. De 4.364 declaraciones de función detectadas, 4.234 encajaban en la pauta. Es una tendencia de ese corte, no una regla automática de aceptación.

## Elegir ubicación y responsabilidad

Consultar la guía de arquitectura (`docs/architecture/index.md`) antes de añadir otro nodo o recurso. Ubicar cada cambio junto al comportamiento que modifica.

- **Service**. Datos o estado compartido de aplicación. Confirmar en `project.godot` si es autoload. CONST es una excepción global.
- **Manager**. Gestión común de Main, como pantalla y audio. Distinguir acceso estático de ciclo de vida de la instancia.
- **System**. Responsabilidad del mundo, registrada en el contexto. Localizar registro, consumidor y duración antes de proponer accesos globales.
- **Controller y UI**. Separar decisiones de interacción, presentación y retorno. Verificar quién espera el resultado y quién recupera el foco.
- **Data y Definition**. Distinguir catálogo, plantilla de autoría y objeto mutable. Consultar `docs/architecture/data.md` para el caso de Pokémon. Evitar extender automáticamente el patrón a todos los recursos.
- **Command, Handler y Effect**. Examinar la interfaz local de ejecución. Comprobar finalización y esperas. Por ejemplo, `DamageEffect.visualize` participa en la aplicación efectiva de PS. El nombre no basta para decidir qué omitir.

## Legibilidad y revisión

El autor ha valorado declarar locales con `var`, navegar a las definiciones y comentar la finalidad de métodos nuevos. Usar tipos y `class_name` cuando clarifiquen un contrato o faciliten navegación, respetando el estilo del módulo. En comentarios explicar intención, condiciones de salida, efectos secundarios y esperas relevantes. Mantener el vocabulario técnico ya usado en el código y explicar las decisiones en castellano.

Antes de cambiar un nombre buscar referencias en scripts, escenas, recursos, señales conectadas y rutas dinámicas. Si cambia un dato serializado, explicitar compatibilidad y migración en el PBI. Evitar que el cambio funcional arrastre reimportaciones, reordenaciones o renombrados sin revisar. `.gitignore` no elimina por sí solo archivos ya versionados.

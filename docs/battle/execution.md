# Resolución de acciones y efectos

## De la elección a los destinos

`BattleTurnController` ordena por prioridad y velocidad. El desempate combina turno e identidad del participante mediante hash. No garantiza repetir el orden entre procesos. `BattleMoveChoice.resolve` obtiene destinos y construye manejadores por categoría. Un fallo de precisión conduce a `MissHandler`. La ausencia de destino válido se representa con `NoTargetHandler`.

La resolución inicial se puede repetir en `handle_move_result` porque el movimiento pudo cambiar, por ejemplo por Otra Vez. Una lista renovada no vacía reemplaza la anterior. Seguir las dos llamadas antes de inferir cuántas veces se consulta la precisión. La revalidación de enemigo individual se hace justo antes de aplicar cada manejador. La redirección depende del tipo de objetivo y de la disponibilidad de sustitutos válidos.

## Orden observable en el código

1. Comunicar el movimiento utilizado. Revalidar y aplicar los manejadores. Seguir las vías especializadas como `BattleStruggleMoveHandler` cuando corresponda.
2. Reproducir la [animación](presentation.md) conjunta para destinos de una misma acción ordinaria. Esperar las visualizaciones de resultados.
3. Distinguir cálculo y mutación. `DamageEffect.apply` está vacío. `visualize` vuelve a resolver el ocupante activo y procesa `ON_INCOMING_DAMAGE_PRE` antes de reflejar la pérdida de PS. El sustituto puede interceptar el daño. Saltarse esta espera puede cambiar la partida.
4. Seguir las resoluciones pendientes de debilitamiento, experiencia y sustitución en el controlador de turno. La existencia de `BattleResultDisplay` no identifica al orquestador.

## Multigolpe

`MultiHitHandler.apply` requiere un destino Pokémon. Consulta si está debilitado antes de cada iteración, crea el manejador base, aplica y almacena en `per_hit_handlers`. En `visualize` anima cada golpe, espera su efecto, cuenta los mostrados e interrumpe la secuencia tras el KO. El resumen depende del número mostrado. Preparar varios manejadores antes del primer cambio de PS exige verificar efectos secundarios cuando el primer golpe basta para terminar.

## Efectos persistentes

Para ordenar efectos consultar `BattleEffectController` y `BattleEffectPriority`. La fuente precede a la prioridad dentro de la fase. `ON_SWITCH_IN` intercala aplicación y visualización y corta tras debilitamiento. Para reglas completas consultar [temporary-states-precedence.md](contracts/temporary-states-precedence.md) y [field-effects.md](contracts/field-effects.md).

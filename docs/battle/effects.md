# Estados, clima y efectos de bando

Aplicar veneno o invocar lluvia es una acción puntual. El veneno queda asociado al combatiente y la lluvia afecta al campo hasta su sustitución o vencimiento. Cambiar de ocupante y terminar el turno son acontecimientos diferentes.

## Qué puede coexistir

| Ámbito | Ejemplo | Regla funcional |
|---|---|---|
| Ejemplar | Quemadura, sueño, parálisis | Una condición principal. Puede coexistir con un efecto temporal como confusión. |
| Acción o combatiente | Retroceso, confusión, Otra Vez | Puede limitar la selección o impedir actuar en un momento posterior. |
| Bando | Reflejo, Pantalla Luz, Velo Sagrado, Neblina, Viento Afín | Clases distintas pueden coexistir. Reaplicar la misma pantalla activa no reinicia su duración. |
| Entrada a un bando | Trampa Rocas, Púas, Púas Tóxicas | Permanecen entre turnos, con límites propios de capas. |
| Campo | Lluvia, sol, tormenta de arena, granizo | El clima se procesa globalmente. No se repite por cada puesto. |

La etiqueta genérica de un movimiento importado no determina todos sus efectos. Incluso con el mismo alcance pueden variar bloqueo, mensaje y duración. Se usan tratamientos especializados sobre mecanismos comunes.

## Seleccionar, actuar y terminar el turno

El contrato 686 distingue el rechazo durante la selección del bloqueo inmediatamente anterior al movimiento. Durante la selección, Otra Vez, Mofa, Anulación y Tormento se comprueban por precedencia. Si no queda movimiento elegible, se ofrece Forcejeo.

Antes de actuar se comprueban sueño, congelación, parálisis, retroceso, confusión y enamoramiento en el orden del contrato. Solo el primer bloqueo que impide actuar debe explicar la interrupción. Un actor que aún no tiene el turno no adelanta su comprobación de confusión por el mero hecho de estar en campo.

El final del turno individual se separa de la fase global. Por eso las pruebas de desgaste deben incluir elecciones de objeto y cambio, además de ataques. Al retirar un efecto hay que conservar la información necesaria para mostrar su mensaje de expiración.

## Entrada, acumulación y duración

Según el contrato 704, al entrar se procesan primero Trampa Rocas, después Púas y por último Púas Tóxicas. Cada efecto se aplica y se presenta por separado. Un KO interrumpe los restantes y las habilidades de entrada posteriores. Trampa Rocas admite una instalación, Púas hasta tres capas y Púas Tóxicas hasta dos. Intentar superar el máximo falla.

Las pantallas de daño, Velo Sagrado y Neblina duran cinco turnos en ese contrato. Viento Afín dura tres. La mitigación física de Reflejo y la especial de Pantalla Luz se evalúan al recibir daño. La protección frente a estados y la protección frente a bajadas de estadísticas tienen verificaciones independientes.

## Efectos secundarios

La ruta de daño más estado recorre las entradas del movimiento si el defensor sigue en pie y el impacto no fue inefectivo. El chequeo de probabilidad usa porcentajes. Una entrada con 30 se compara como 0,30 en esa ruta. Una entrada con cero o menos se omite. La opción de depuración que fuerza estados puede alterar el resultado positivo. En un ataque como Colmillo Rayo, comprobar por separado las entradas de parálisis y retroceso, sin asumir que una excluye la otra.

**Pruebas pendientes.** Comprobar si avanza la duración de confusión cuando bloquea la parálisis. Usar dos causas de bloqueo simultáneas, repetir una pantalla, provocar KO en la primera trampa y observar Intimidación al entrar. Comprobar la frecuencia de efectos secundarios en multigolpe antes de fijar una regla general.

Para precedencias completas consultar [temporary-states-precedence.md](contracts/temporary-states-precedence.md) y [field-effects.md](contracts/field-effects.md). Contrastar las rutas en `BattleEffectController`, `BattleDamageAilmentMoveHandler` y `BattleMoveHandler`. Véase [cálculo](calculation.md).

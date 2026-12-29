# Progresión del equipo y Pokédex

La experiencia se otorga a ejemplares. La Pokédex resume especies. Conseguir dos ejemplares iguales aumenta la colección disponible sin sumar dos especies capturadas.

## Experiencia y subida de nivel

Tras el KO rival, `BattleController.grant_experience_after_enemy_ko` pide los receptores asociados a ese adversario y usa el tipo de combate al conceder experiencia. No se debe deducir que todo el equipo cobra por igual. En dobles se mantiene el reparto y el mensaje aunque no se anime la barra de experiencia.

La recompensa y la curva de crecimiento cumplen funciones diferentes. `PokemonLevelGrowth` compara la experiencia acumulada con el umbral del nivel siguiente del grupo de crecimiento de la especie. Avanza nivel a nivel hasta agotar los umbrales alcanzados o llegar a 100. En el máximo, la experiencia necesaria para subir vuelve a cero.

Se sincronizan los PS de combate antes de crecer. Al subir se recalculan atributos y se ajustan los PS actuales por la diferencia entre ambos máximos, limitándolos entre cero y el nuevo máximo. Con 18 de 30 PS y un máximo nuevo de 33, el resultado del ajuste es 21 de 33. Una subida no equivale a una curación del centro. Verificar aparte el caso de cero PS si se admite experiencia para un debilitado.

## Aprendizaje por nivel

En cada nivel atravesado se consultan los movimientos de tipo `LVL_UP`. Se omiten los ya conocidos. Hay tres resultados posibles para cada entrada válida:

- Si queda espacio, el movimiento se añade.
- Si ya hay cuatro, se registra pendiente con movimiento, nivel y tipo de aprendizaje.
- Al resolver la elección se puede olvidar uno anterior o renunciar al nuevo. La interfaz incluye confirmación y permite volver a la elección.

Ejemplo de prueba · Un ejemplar con tres movimientos sube dos niveles. Aprende dos movimientos distintos en el primero y otro en el segundo. El primero ocupa el hueco. Los dos restantes requieren resolución en orden. Comprobar la lista final tanto rechazando como aceptando reemplazos y verificar los PP tras volver al equipo.

El PBI 589 trata el aprendizaje por nivel. El 651 aporta el flujo de interfaz. Existe una llamada desde `BattleUI` a `MoveLearningFlowController`. No se ha acreditado la invocación desde Bag para MT/MO. Que la firma admita un origen no demuestra una integración completa.

## Evolución

Se evalúa la posibilidad de evolución después de calcular los niveles ganados. La decisión funcional sitúa la presentación después del combate. Comprobar la secuencia completa si coinciden sustitución de movimientos, varios niveles y evolución. La comprobación de elegibilidad no implica que ya haya cambiado la especie.

`EvolutionController` comprueba el destino. Solo la vía de subida de nivel admite cancelación en esta implementación. Al cancelar se limpia la evolución pendiente y se marca la cancelación por nivel. Deben conservarse el ejemplar y su progreso. Probar confirmación, cancelación y la siguiente subida. PBIs 578, 579 y 590.

## Registro de especies

`Pokedex` utiliza el ID de especie. Marcar capturado implica visto. Repetir la marca no duplica el contador. Una aparición rival puede marcar visto sin capturado. El diseño de consulta prevé contadores y ocultación de detalles para especies no vistas. Contrastar la navegación de la interfaz con datos vacíos, una especie vista, otra capturada y una captura duplicada.

Para revisar persistencia, comparar PS, PP, estado principal, movimientos y registro de especies antes y después del combate y al continuar una partida. Distinguir la recarga de la partida del punto de retorno por derrota. Referencias · 575–581, 584, 585, 316 y [captura](../battle/capture.md).

# Estadísticas, precisión y daño

La estadística permanente del ejemplar, las etapas temporales del combate y el resultado de un impacto se calculan en momentos distintos. El daño simple consulta el estado del objetivo cuando el manejador aplica la acción. Una bajada de Defensa anterior al golpe debe reflejarse en ese cálculo si sigue activa.

## Estadísticas y etapas

La naturaleza modifica las estadísticas correspondientes del ejemplar. Los identificadores internos permiten contrastar las etiquetas traducidas. En la comprobación histórica, Quiet se identificó como Mansa, con ataque especial mayor y velocidad menor, y Lonely como Huraña, con ataque mayor y defensa menor. Falta validar las etiquetas visibles de la versión objetivo.

Las etapas temporales se limitan entre −6 y +6. Sumar dos desde +5 deja +6. No equivale a ganar dos niveles efectivos. Con varias estadísticas conviene comprobar por separado las que cambiaron y las que ya estaban al límite.

## Precisión y evasión

`BattleMoveChoice.resolve` distingue una comprobación global del movimiento y una evaluación por destino. La precisión base positiva se multiplica por el factor de etapa del atacante. Para una etapa e de precisión o evasión, el factor vale (3 + e) / 3 si e es no negativa y 3 / (3 − e) si es negativa.

- Forcejeo supera la comprobación global. Una precisión base no positiva omite esa tirada.
- Un destino inválido produce ausencia de objetivo. Un destino válido de bando o campo supera esta comprobación individual.
- Contra un Pokémon se revisa inmunidad y, cuando procede, evasión. La comprobación de inmunidad por tipo de esta ruta excluye Forcejeo y los movimientos de estado. Otros efectos pueden bloquearlos después.
- Con evasión positiva el factor puede superar uno. Por ejemplo, con +3 vale dos y la prueba individual de evasión usa un umbral de 1/2.

**Punto que requiere prueba.** La tirada global es común a los destinos de una resolución. `execute_turn` llama a `resolve` y `handle_move_result` vuelve a resolver tras los efectos previos, por ejemplo si Otra Vez cambia el movimiento. Si la segunda lista está vacía se conserva la anterior. Instrumentar ambas llamadas antes de afirmar que solo se consume una tirada por acción. Todavía no se ha medido el efecto en partida.

## Daño simple

El cálculo de referencia en `DamageCalculator_Gen5` utiliza el ataque y la defensa modificados de la categoría física o especial, con la potencia ya ajustada. Sean N el nivel, P la potencia, A el ataque y D la defensa.

    base = ((2 × N / 5 + 2) × P × A / D) / 50 + 2
    daño inicial = suelo(base × afinidad × crítico × efectividad × variación)

La afinidad con un tipo propio aporta ×1,5 y un crítico ×2. Forcejeo omite la afinidad y usa efectividad neutra. La variación observada en esta ruta es un entero entre 217 y 255 dividido por 255. La petición histórica de presentar 16 resultados no describe esa distribución. Los 39 valores de entrada tampoco garantizan 39 cantidades finales distintas.

`DamageEffect.validate` fija un mínimo de un punto para un impacto efectivo antes de los modificadores finales. Una inmunidad sigue en cero y los modificadores posteriores pueden desviar o anular la pérdida. Por ejemplo, un sustituto puede interceptarla. El cálculo del importe y la reducción visible de PS ocurren en pasos diferentes. En esta ruta `DamageEffect.visualize` actualiza PS y barra entre las fases de daño entrante.

## Casos de comprobación

Conservar la tirada utilizada al comparar cálculo y registro. Repetir un impacto de baja potencia contra un blanco normal, otro inmune y otro con sustituto. Comprobar el importe antes de modificarlo y los PS realmente perdidos. En dobles, probar un destino que evade y otro que recibe el golpe. Separar un fallo del atacante de un rechazo individual.

Fuentes del proyecto · `StatStages`, `NatureData`, `AccuracyUtils`, `BattleDamageMoveHandler`, `DamageEffect` y `ModifierEngine`. PBIs 141–145 y 423. Incidencias 433 y 438.

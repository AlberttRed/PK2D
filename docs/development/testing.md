# Pruebas y evidencia de aceptación

## Preparar el caso

Partir de un criterio y escribir el resultado esperado antes de probar. Identificar revisión, modificaciones locales, versión real del motor, escena, modalidad, datos iniciales y pasos. Usar partidas sintéticas aisladas y registrar semilla o valores fijados cuando afecte el azar. Separar revisión estática, prueba de escena, recorrido integrado y validación del usuario.

|Campo del registro|Contenido mínimo|
|---|---|
|Referencia|PBI y revisión, AC o hipótesis concreta|
|Entorno|Fecha, rama y commit, cambios relevantes, versión, escena y flags|
|Preparación|Partida aislada, mapa, equipo, recursos y configuración reproducible|
|Acción|Secuencia ordenada, controles y objetivo|
|Resultado|Esperado y observado, incluyendo mensajes, estado final y retorno|
|Conclusión|Superada, fallida, bloqueada o no ejecutada, con evidencia y límites|

## Caso reproducible de dobles · Bug 857

Este guion deriva de `Scripts/Battle/TestBattle.gd` y de la incidencia de ataque sin destino. Resultado de esta guía pendiente de ejecución.

1. Preparar una copia de prueba de `Scenes/Battle/TestBattle.tscn`. Revisar propiedades exportadas y orden de selección en `_ready`. La escena permite bucle aleatorio. Aislar el caso `use_move_fail_no_target_test` evitando que otro escenario lo intercepte y ejecutar la escena actual. Verificar la guía que imprime `_print_move_fail_no_target_test_guide`.
2. Confirmar doble salvaje con Pikachu nivel 50 y Machop nivel 40 ante Rattata nivel 5 y Snorlax. En el primer turno dirigir Rayo de Pikachu y Placaje de Machop al mismo Rattata.
3. Comprobar que Pikachu debilita al objetivo antes de la acción de Machop. Si no sucede, registrar que no se alcanzó la precondición. Comprobar que Snorlax sigue ocupando el otro puesto.
4. Para la vía sin objetivo esperar el mensaje correspondiente y ausencia de animación del segundo ataque contra el usuario o un objetivo inexistente. Anotar cualquier redirección y contrastarla con las reglas del movimiento. Existe una observación histórica de redirección en HGSS. Documentarla como comparación externa y confirmar el requisito de PK2D antes de cambiar la lógica. No clasificar automáticamente una redirección válida como el mismo bug.
5. Repetir con destino válido y comprobar que la animación se conserva. Comparar fallo de precisión e inmunidad mediante `use_move_fail_message_test`. El bug 858 se refiere a la barra de experiencia en dobles y requiere otro criterio.

## Elegir el nivel de regresión

- **Combate**. Para 589 y 651 revisar `use_move_learn_level_up_test`, hueco libre, equipo de movimientos completo y rechazo del cambio. El escenario fijo de aprendizaje parte de Pikachu nivel 15 con cuatro movimientos, sin Quick Attack, y prevé subir a 16. Contrastar el estado tras volver al mundo. En multigolpe probar KO temprano y sustituto.
- **Sesión y eventos**. Una escena aislada prepara gestores propios. Repetir por Main y comprobar modo de depuración, bloqueo de controles, retorno tras warp y reanudación exacta de la cola.
- **Persistencia**. Separar continuar de reaparecer tras derrota. Probar datos antiguos y cargas incompletas solo con almacenamiento desechable. El reemplazo del slot tiene riesgo de pérdida si falla el renombrado.
- **Visual y rendimiento**. Mantener la misma resolución y encuadre. Separar velocidad de desplazamiento de cadencia de animación. Para rendimiento anotar carga inicial, series repetidas y comparación con una base equivalente.

Conservar lo que falta por probar. Una revisión estática puede justificar una hipótesis. Una escena aislada no demuestra el flujo completo y una aprobación visual concreta no certifica el resto de modalidades. Presentar resultados sin marcar Done por iniciativa propia.

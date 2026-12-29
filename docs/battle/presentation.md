# Puestos y animación de combate

`BattleUI` coordina el conjunto. `BattleSpot` identifica el puesto y `BattleSpotUI` dibuja su ocupante. Para diagnosticar una desviación comparar primero el puesto y sus anclajes y luego la corrección por especie. `battlerAltitude` desplaza verticalmente en sentido negativo de Y. Revisar el dato de entrada y `ImportPokemonBattlerMetricsCore` antes de modificar el origen de todos los sprites.

## Reproducción

El contrato vigente está en [BattleAnimationContract.md](contracts/BattleAnimationContract.md). Desde `BattleMoveHandler` seguir la resolución del puesto de usuario, los puestos de destino y la capa visual. `BattleAnimation.play` recibe la capa Node2D, el BattleSpot de origen y la colección de puestos. La animación se espera. La instancia temporal prepara anclajes y hooks, reproduce el clip y se limpia al terminar. Revisar las salidas por recurso, escena o clip ausente cuando el movimiento se resuelve sin efecto visible.

Separar la escena de animación, que es visual, de los [efectos que esperan su turno](execution.md). En un movimiento de área comprobar una reproducción con varios destinos. En multigolpe comprobar una por impacto mostrado. Un cambio de ocupante durante la secuencia obliga a revisar las referencias usadas al visualizar.

## Autoría y cobertura

En `BattleAnimationWorkbench.tscn` preparar un caso dirigido y otro de campo. Comparar ambos lados, plazas de dobles, alturas diferentes y limpieza al repetir. Después contrastar la escena en el flujo real del movimiento, incluidos audio, mensaje y barra. Una muestra reproducible en el banco no acredita el enlace del recurso en el catálogo.

Para medir cobertura cruzar ID de movimiento, recurso asignado, escena y clip reproducibles y resultado observado. Los ejemplos históricos y las cifras de planificación no constituyen una lista completa de animaciones entregadas.

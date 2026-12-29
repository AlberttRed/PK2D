# Objetos y mochila

La mochila mantiene cantidades de artículos organizadas por bolsillo. La ficha de catálogo aporta el identificador, bolsillo, límite de pila, categoría y efecto. La selección de un icono o el orden de una lista no determina la identidad de un objeto.

## Añadir, retirar y consultar

`Bag.add_item` busca el artículo en el catálogo, consulta las unidades existentes y respeta el límite positivo de la pila. Devuelve la cantidad admitida. Si quedan dos huecos y se piden cinco unidades, el resultado es dos. Si el ID no existe, la cantidad es cero. La entrega por evento debe informar de la cantidad efectiva, como hace `GiveItemCommand`. Para ver un bolsillo se consultan sus entradas y para retirar se busca el ID en su bolsillo actual.

Un objeto del catálogo puede estar disponible en varios contextos. La disponibilidad de su ficha no implica que sirva en combate, en el mapa o sobre cualquier miembro del equipo.

## Elegir y validar un uso

| Tipo | Objetivo válido | Qué comprobar |
|---|---|---|
| Recuperación de PS | Ejemplar en pie y herido | No superar los PS máximos ni gastar una unidad sobre un objetivo sano. |
| Reanimación | Ejemplar con cero PS | Recuperar entre uno y el máximo. El porcentaje depende del objeto. |
| Cura de estado | Ejemplar en pie con estado compatible | Conservar el resto de datos y evitar la cura de un estado distinto. |
| Poké Ball | Rival salvaje capturable y sitio disponible | Separar consumo por intento y [éxito de la captura](../battle/capture.md). |

En exploración se utiliza el contexto de uso y el efecto del artículo. En combate `BattleBagChoice` resuelve el objetivo y la categoría crea el manejador. Si falta soporte existe una ruta de objeto no admitido. Se evita asumir que todo uso procede de un movimiento o de un atacante. El resultado de uso informa de éxito y cantidad que consumir.

El manejador de batalla retira unidades si el resultado es satisfactorio, el artículo es consumible y la cantidad solicitada es positiva. En una Poké Ball el éxito de uso significa intento válido. En una poción el caso de control es una recuperación efectiva.

## Límites y comprobaciones

Probar seleccionar, cancelar, volver a la lista, agotar la pila y reabrir el bolsillo. Comprobar que al usar sobre una reserva se modifica el miembro correcto y que los PS de un activo permanecen coherentes con el combate. Revisar una entrega parcial y guardar y cargar cantidades. Los objetos equipados con efectos persistentes y la activación de MT desde Bag no se dan por disponibles por compartir catálogo.

Referencias · `Bag`, `ItemData`, `ItemUseService`, `BattleItemHandler`, `HealingItemEffect`, `ReviveItemEffect` y `StatusHealItemEffect`. PBIs 320–323, 330 y 345–349.

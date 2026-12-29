# Reflejos y transiciones

## Del terreno al sprite

Seguir `ReflectionEffectHandler` desde el terreno bajo el actor. Revisar `water_reflection` y, para eventos, la habilitación de su página. Solo después comparar sprite de origen y `ReflectionSprite`. La sincronización del frame explica la correspondencia temporal, pero una columna equivocada en el atlas puede conservar un desfase visual con el mismo índice.

Comparar actor quieto y andando, cambio de dirección, borde de agua y paso a suelo seco. Separar ausencia de reflejo, pose equivocada y recorte defectuoso. El informe histórico sobre un valor RefCounted no determina qué recurso o conversión fue responsable.

## Máscaras

`FadeLayer._run_mask_transition` consume la máscara y dirige el fundido. La referencia de puerta `DOOR_MASK_PATH` es horizontal. Para una cueva identificar primero el recurso seleccionado por el llamante y registrar qué región queda visible al inicio, a mitad y al final, en entrada y salida. La orientación de la puerta no determina el sentido de otra máscara. Comprobar el instante del cambio de mapa y la liberación de controles por separado.

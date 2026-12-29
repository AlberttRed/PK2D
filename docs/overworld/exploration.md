# Exploración, movimientos de campo y encuentros

## Interactuar con el entorno

En 2D, con el jugador quieto, control habilitado y fuera de combate, la acción de interacción comprueba primero si hay agua delante. Cuando el jugador todavía no navega, la ruta de Surf puede atender esa interacción antes que el evento frontal. Caminar contra el agua por sí solo no representa confirmar Surf.

`SurfAction` busca en el equipo un Pokémon que conozca Surf. Cuando se pide confirmación, cancelar devuelve el control sin entrar en el agua. Al aceptar se encadenan mensaje, gestos y presentación del ejemplar. La navegación y la salida a tierra se comprueban por separado. Si se coloca un evento sobre un tile de agua conviene verificar qué interacción recibe prioridad.

Los obstáculos pueden configurarse como eventos reutilizables. `UseMOCommand` permite indicar tipo, destino e interruptor local de éxito. Corte, Fuerza, Golpe Roca y Destello tienen acciones diferenciadas. Retirar un árbol, habilitar un empuje e iluminar un entorno no comparten necesariamente las mismas condiciones de finalización. No asumir activación desde Party ni cobertura de Vuelo, Torbellino o Buceo por existir el sistema base.

## Trayectoria, efectos y seguimiento

- Un salto requiere que la dirección de avance coincida con `ledge_direction` del terreno de destino. El nombre del dato observado difiere de propuestas iniciales.
- Para una escalera, `stair_dir` indica izquierda o derecha. La entrada horizontal determina el ajuste diagonal. No confundir este recurso con las rampas del ensayo 3D.
- `TileMotionSystem` interviene en la trayectoria. `TileEffectSystem` atiende efectos del terreno. Una onda o un reflejo no acredita que el actor pueda ocupar otra celda.
- `FollowerComponent` usa el historial de celdas del líder y la distancia configurada. Puede iniciar el movimiento simultáneamente. Ignora el gesto inicial, la dirección nula y el intento bloqueado. Probar una esquina, un choque y una pausa antes de evaluar si se mantiene la separación.

## Cuándo aparece un rival salvaje

1. `WildEncounterSystem` procesa la señal del terreno para el jugador. Mientras rige el intervalo de espera incrementa el contador y termina. Se cuentan señales recibidas por esta ruta, no necesariamente todas las pulsaciones.
2. Se comprueba que los encuentros estén habilitados, que exista configuración del mapa y que el tipo de zona sea válido y tenga entradas.
3. `AreaEncounter` compara una tirada con la tasa base. Después selecciona una entrada mediante probabilidades acumuladas y se determina el nivel. Si la distribución no cubre toda la tirada, la implementación recurre a la última entrada. Conviene comprobar la suma al editar.
4. Si se obtiene un rival, se reinicia la espera y comienza el [combate](../battle/index.md). Una tabla vacía o una tirada fallida no debe iniciar una batalla.

**Límite observado.** Existe un filtro horario en los datos, pero `should_trigger_encounter` todavía no lo aplica. Los [modificadores de exploración](../proposals/exploration-effects.md) son un estudio separado.

**Pruebas propuestas.** Interactuar sin Surf, cancelar, entrar y salir a tierra. Comparar un NPC en hierba con el jugador. Usar tasa cero y una tabla de una sola especie. Verificar cambio de mapa y regreso por warp sin usar la tabla anterior.

Referencias · `Player._unhandled_input`, `SurfAction`, `LedgeMotionHandler`, `StairMotionHandler` y `MapAreaEncounters`. PBIs 288, 302, 304–306, 308, 427, 529, 532 y 537.

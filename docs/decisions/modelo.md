# DT-03 · Representaciones de un Pokémon

**Alcance** · Definiciones de equipo y editor. Integración del 15 de abril de 2026, `b0a74b60`, PR 96, PBIs 611 a 615.

**Problema** · Un selector de especie deja sin expresar las propiedades variables de un ejemplar embebido en un evento o entrenador. Editar el objeto vivo mezcla configuración y estado mutable.

**Elección** · El autor prefirió el nombre PokemonDefinition y pidió edición embebida y una ventana de entrenador. La definición materializa un Pokemon y la batalla utiliza BattlePokemon. Se consideró una conversión directa a participante. Para el flujo documentado se conserva el ejemplar intermedio. No consta una decisión general que obligue a replicar el patrón en todos los recursos.

**Consecuencia** · Conservar compatibilidad al leer equipos antiguos y revisar la escritura de estado persistente al salir. Contrastar dos instancias de una plantilla y abrir un equipo mixto en el [editor](../editors/index.md). Ver [fronteras de datos](../architecture/data.md).

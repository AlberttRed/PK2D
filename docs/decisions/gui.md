# DT-01 · Presentación fuera de Overworld

**Alcance** · Interfaz común y fundidos. Integración del 11 de noviembre de 2025, `5bc946f9`, PR 66, PBIs 493, 498 y 499.

**Problema** · El menú, las transiciones y la prueba aislada de batalla necesitan presentación aun cuando el mundo no está disponible. Los recuerdos sobre ubicación corresponden a épocas diferentes. GUI era autoload el 11 de septiembre (`849dc887`) y estaba en Overworld el 23 (`539621a9`).

**Elección** · El autor aceptó extraer GUI y contempló señales inicialmente. Después comunicó Main y DisplayManager implantados y llamadas directas para GUI y fundido. La instancia bajo Main sobrevive al cambio de sesión. El contexto conserva las dependencias del mundo. El abandono del intermediario global no elimina las señales entre sistemas.

**Consecuencia** · Un arranque aislado debe preparar los gestores que usa. Comparar [TestBattle y Main](../architecture/boot.md) y comprobar el [retorno de una derrota](../architecture/ui.md) sin instancias duplicadas.

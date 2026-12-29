# DT-02 · WorldSystem asume los mapas

**Alcance** · Mundo local a la sesión. Integración del 18 de noviembre de 2025, `d92c46a4`, PR 72, PBI 503.

**Problema** · Había un WorldSystem y un MapSystem separado que contenía las escenas. Unificar la responsabilidad exigía cambiar también consumidores y referencias de contexto. El autor solicitó expresamente la absorción y mantener WorldSystem local.

**Elección** · WorldSystem gestiona mapas y Player consulta el mundo. La activación por regiones de mapas cargados quedó como trabajo separado para WorldChunkController. La existencia de llamadas antiguas durante la transición no implica dos sistemas vigentes.

**Consecuencia** · Para investigar un borde, distinguir carga de escena y activación de contenido. Ver [mapas y regiones](../overworld/index.md). Comprobar continuidad del jugador, eventos y tiempo por paso. No se dispone de una comparativa de rendimiento.

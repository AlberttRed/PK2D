# Estudio de rama · Mundo 3D

La rama es un ensayo provisional para aprender el flujo de trabajo de Godot 3D y evaluar cómo se vería y jugaría PK2D en ese entorno. La base habitual de desarrollo sigue siendo `main`. Ver el [flujo de ramas](../development/workflow.md#ramas-y-unidad-de-revision).

**Estado técnico** · `spike/overworld3D` en `f668e9f9`, 29 de octubre de 2026, diez commits por delante del corte de main. **Decisión de producto** · pendiente de confirmar. La prueba permite investigar integración con el mundo existente sin dar por sustituido el [sistema 2D](../overworld/index.md).

## Qué está en la rama

- El ensayo de modelos, texturas y colisiones evolucionó hacia integración de sistemas en `296ac9e1`. La escena Main sobrescribe el modo de depuración, el mapa `Overworld3DTest`, la celda (0, 0) y la dirección (0, 1). Este recorrido puede ocultar el menú normal.
- El contexto admite World y World3D. Comprobar qué sistema reconoce el identificador de mapa mediante `has_map` y cuál está activo. Seguir `change_to_map`, `load_player` y `place_player`. En GridMotion3D y OverworldGrid3D la celda bidimensional corresponde al plano XZ. La altura necesita tratamiento propio. La longitud de rampas y los desniveles admisibles siguen abiertos.
- `0389c431` incorpora una puerta y `8c71f8e1` trabaja sobre eventos y warp. Un destino 3D debe estar registrado. El recorrido dentro del mismo mundo y el cambio entre 2D y 3D tienen requisitos distintos de liberación, colocación y recuperación de contexto.
- `37ac886c` introduce trabajo de UV animadas. Revisar `build_uv_animated_material.gd`, el shader y el resultado tras reimportar. Comprobar sincronía entre piezas y colisión después de regenerar la biblioteca.

## Diferencia con la copia de trabajo

La edición local de `World3DSystem.gd` separa luces embebidas y usa `WorldLighting3D.gd`, archivo sin seguimiento en el corte. Hay cambios adicionales de presentación y configuración. No asumir que una copia limpia reproduce la iluminación observada localmente. La luz por franja horaria tampoco acredita conmutación por ventana ni una herramienta definitiva de modelado.

## Decisión pendiente

En el contraste de Boards, 971 y 982 figuran Done. El cambio entre mundos de 983 queda fuera del alcance de 971. El informe de decisión 960, 983 y la revisión UV 984 figuraban New. Antes de decidir, comparar una copia limpia de la rama con la prueba local, repetir ida y vuelta entre mapas y evaluar recuperación de partida, eventos, coste de autoría y rampas. Registrar por separado qué se conserva del prototipo.

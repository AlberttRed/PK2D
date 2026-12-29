# Estudio de rama · Entrada de nombres y texto

**Estado técnico** · `feature/nameEntryUI` en `2651eb62`. **Diseño pendiente** · determinar dónde hace falta texto enriquecido. Mantener separadas la entrada de apodos y la tecnología de representación.

| Corte | Evidencia y alcance |
|---|---|
| main | `Scripts/UI/Fonts/LabelHGSS.gd` conserva capas RichTextLabel. |
| 26 de septiembre de 2026 | `866a0025` incorpora teclado y solicitud de apodo. `915542ca` conecta captura y entrega por evento. Seguir la devolución del resultado al ejemplar antes de enviarlo al equipo o PC. |
| Mismo día | `98592e5d` cambia usos a Label. En `Scenes/Battle/ui/HPBar.tscn` se apilan sombras desplazadas (2, 0), (0, 2) y (2, 2). El recurso anterior sigue existiendo. |
| 15 de octubre de 2026 | `2651eb62` trata estilos y distribución de MessageBox. Revisar por separado las cajas de mensajes de equipo, mochila y PC. |

En el corte de Boards, 890 y 891 figuraban Approved. 954 seguía New y pedía RichTextLabel. Elegir Label para algunas superficies no acredita equivalencia de BBCode ni aprobación del cambio de alcance.

Probar un apodo largo y otro con acentos, cancelar y confirmar en ambos orígenes, comprobar el retorno de foco y volver a cargar el ejemplar. Comparar después una barra, una etiqueta simple y una caja con formato a 512 × 384. Registrar recorte, sombra, salto de línea y tratamiento de etiquetas antes de elegir una solución común o excepciones.

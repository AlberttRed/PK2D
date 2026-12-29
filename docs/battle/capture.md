# Captura y destino del ejemplar

La captura consta de tres resultados que se pueden comprobar por separado. El jugador puede usar la bola, el intento puede tener éxito y el ejemplar puede quedar almacenado. Consumir una bola no significa que la captura haya tenido éxito.

## Antes de lanzar

`PokeballItemEffect` requiere un combate salvaje y un blanco salvaje con datos y sin debilitar. Una criatura de entrenador no es capturable. Con equipo lleno y sin plaza en el PC, la interfaz y el efecto rechazan el uso. Si no hay servicio de cajas disponible y el equipo está lleno, `GameStateService.is_party_and_pc_full` también informa de falta de sitio.

| Caso | Inventario | Resultado esperado |
|---|---|---|
| Cancelar antes de ejecutar o uso rechazado | Sin consumo por esta ruta | No se calcula la captura. |
| Intento válido que falla | Una unidad si el objeto es consumible | Se conserva la batalla y no se marca la especie como capturada. |
| Éxito con plaza en el equipo | Mismo consumo | Se intenta incorporar a Party. |
| Éxito con equipo lleno y PC disponible | Mismo consumo | Se intenta enviar a una caja e informar del destino. |
| Falla el alta después del éxito | El consumo ya se ha procesado | El servicio puede devolver FAILED. Verificar recuperación y mensaje. |

## Cálculo y sacudidas

Una bola con captura garantizada evita las comprobaciones aleatorias una vez validado el uso. Para las demás, el valor modificado depende de los PS actuales, PS máximos, tasa de la especie, bola y estado.

    valor = (3 × PS máximos − 2 × PS actuales) / (3 × PS máximos)
            × tasa de especie × factor de bola × factor de estado

El máximo se acota al menos a uno y los PS actuales entre uno y el máximo. El factor de bola se limita por abajo a 0,1. Dormido o congelado multiplica por dos. Veneno, quemadura o parálisis multiplican por 1,5. El resto usa uno.

A partir de 255 se resuelve como éxito. Por debajo, `CaptureEffect` toma la parte entera, la limita al intervalo 1–255 y obtiene el umbral entero de 65536 dividido por (255 / valor entero acotado) elevado a 0,1875, con máximo 65535. Una tirada entre 0 y 65535 falla si alcanza o supera ese umbral.

Las tres primeras comprobaciones superadas dan lugar a las sacudidas visibles. La cuarta decide el resultado sin añadir otra sacudida. Por tanto, tres sacudidas pueden acabar tanto en éxito como en fallo. La presentación utiliza `CaptureResult` y no debería repetir la fórmula.

## Del rival salvaje a la colección

Antes de crear la copia, se sincroniza el estado de combate con el ejemplar. La copia deja de ser salvaje y registra nivel, fecha, bola y, cuando se dispone de ellos, mapa y entrenador original. El arreglo 919 hace especialmente importante comprobar PS y estado reales, además de PP.

`CaptureRegistrationService` intenta Party primero y después PC. Marca la especie como capturada tras un alta satisfactoria y distingue la primera captura de una repetición. No hay motivo para suponer que un alta fallida se guarde automáticamente en una cola provisional. Las [entregas de eventos](../events/index.md) requieren pruebas propias.

## Validación propuesta

Probar fallo inicial, fallo después de tres sacudidas, captura garantizada, captura repetida, última plaza del equipo, última plaza del PC y capacidad agotada. En cada caso registrar cantidad de bolas, desenlace, PS, PP, estado, ubicación y contadores antes y después de guardar y cargar.

Los PBIs 326 y 327 pasaron de progresión a combate avanzado. El núcleo 331 ya pertenecía a combate avanzado. Los PBIs 339 y 674 tratan la presentación. Las cajas de 825–829 concretan el destino posterior. El flujo de mote de 891 requiere comprobar la rama integrada.

---
name: pk2d-test-pbi
description: Prepara casos de aceptación o ejecuta pruebas solicitadas para un PBI de PK2D, incluidos TestBattle y regresiones. Distingue diseñar pruebas de ejecutarlas.
---

# Probar un PBI

Desde la raíz de `project.godot`, consulta `AGENTS.md` y las guías indicadas. Si falta una fuente, declara el límite y trabaja con la evidencia disponible dentro del alcance autorizado.

Lee los criterios vigentes o la copia disponible y `docs/development/testing.md`. Identifica el modo solicitado. Si se pide un guion, entrega solo el plan. Si se solicita ejecución, confirma qué entorno, motor, datos y escena están disponibles sin instalar ni alterar configuraciones por iniciativa propia.

1. Define por criterio precondición, pasos, resultado esperado y evidencia observable. Añade un límite y una regresión cuando aporten información. Separa fallo de preparación de fallo del producto.
2. Antes de ejecutar, comprueba los efectos sobre partidas, recursos, importaciones y servicios. Usa una copia desechable y almacenamiento de usuario aislado cuando pueda haber escrituras. Duplicar el proyecto por sí solo no acredita aislamiento del guardado. Sin aislamiento suficiente, deja esa prueba bloqueada y continúa con las comprobaciones seguras.
3. En combate revisa `Scenes/Battle/TestBattle.tscn`, propiedades exportadas y orden de selección en `Scripts/Battle/TestBattle.gd`. Registra modalidad, equipo, objetivos, azar y escenario realmente alcanzado. Contrasta por Main si el criterio incluye retorno o persistencia. Para otros sistemas elige el punto de entrada que ejerza el requisito.
4. Registra revisión, cambios locales relevantes, versión, escena, datos sintéticos, esperado, observado y evidencia depurada. Clasifica cada caso como superado, fallido, bloqueado o no ejecutado. Separa lectura estática de ejecución.

Informa de pruebas pendientes y limitaciones de reproducción. No corrijas código, sustituyas partidas reales ni cambies estados en Boards como parte de la prueba.

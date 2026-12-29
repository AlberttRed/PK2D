# Primeros pasos

## Identificar el proyecto

Abrir la carpeta que contiene `project.godot`. Comparar la rama y los cambios locales con el corte documentado. La configuración declara Godot 4.7, Forward Plus, GDScript y un viewport de 512 × 384. La versión instalada y la resolución física de la ventana se comprueban aparte.

1. Localizar la escena principal `Scenes/Main.tscn` y revisar las propiedades exportadas del nodo raíz. Una sobrescritura de escena prevalece sobre el valor inicial del script.
2. Distinguir ejecutar el proyecto, ejecutar una escena aislada y recuperar una partida. Consultar [arranque](architecture/boot.md) antes de atribuir la ausencia del menú a una regresión.
3. Revisar los autoloads y los dos [plugins de edición](editors/index.md). La presencia de un script en disco no implica que esté activo.
4. Buscar la composición en `Scenes/`, el comportamiento en `Scripts/`, los servicios en `Services/` y los recursos de autoría en `Resources/`. Comparar rutas respetando mayúsculas.

## Leer la documentación

Los Markdown de `docs/` se pueden leer directamente. Para el sitio se usa Python 3 con pip y `requirements-docs.txt`. En una instalación de desarrollo autorizada, la secuencia local en Linux es

```bash
python3 -m venv .venv-docs
source .venv-docs/bin/activate
python3 -m pip install -r requirements-docs.txt
mkdocs serve
```

El servidor local usa por defecto `http://127.0.0.1:8000`. Para generar `site/` se utiliza `mkdocs build`. Revisar exclusiones de entorno y salida antes de generar archivos. La navegación está declarada en `mkdocs.yml`. Los tres [contratos de combate](battle/index.md#contratos-tecnicos) se mantienen en `docs/battle/contracts/`.

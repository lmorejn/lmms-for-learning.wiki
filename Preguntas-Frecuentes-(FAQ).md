## Índice
* Arte corrupto
* Código de fuente
* Compresión de proyectos

---
## Arte corrupto
**«Tengo LMMS instalado correctamente. ¿Por qué el arte (artwork) muestra artefactos?»** Puede que tengas seleccionado un tema antiguo de LMMS en la configuración. Los temas no pueden usarse entre versiones. Un tema 1.0.x no funcionará con 1.1.x, etc.

**«¿Cómo restablezco el tema de LMMS?»** Renombrando ~/.lmmsrc.xml o configurando el tema como vacío usando Preferencias → Directorios → Directorio de temas. Ver también el issue #1187.


## Código fuente
**«Después de hacer pull termino con un submódulo modificado (“Changes not staged for commit”). ¿Qué significa eso?»** Alguien actualizó un submódulo y luego hizo commit en LMMS con el submódulo actualizado. Cuando hiciste pull de ese commit, se te muestra que debes usar una nueva versión del submódulo, pero aún tienes que actualizarlo manualmente usando:

```git submodule update --init --recursive```

**«¿Qué estándar de C++ se usa actualmente?»** _C++17_ con algunas excepciones (algunas librerías o plugins de terceros pueden usar estándares más antiguos). Si haces commit de código, debe ser compatible con C++17 y además pasar todo nuestro CI.

**«Tengo instalado el plugin Lv2 XYZ. ¿Por qué LMMS no puede cargarlo?»** Actualmente no soportamos todas las extensiones. Reinicia LMMS con la variable de entorno LMMS_LV2_DEBUG=1 establecida y observa los mensajes sobre el plugin XYZ.

## Compresión de proyectos

**«¿Qué formato de compresión se usa para comprimir proyectos?** qCompress (libz).  
**«¿Cómo descomprimir proyectos usando LMMS?** Usa  
  ```bash
  lmms -d archivoentrada.mmpz > archivo.mmp
  ```
**«¿Cómo descomprimo un proyecto usando un lenguaje de terceros, como PHP?** Mira aquí.
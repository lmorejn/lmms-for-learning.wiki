_Si quieres ayudar a desarrollar **LMMS**, has llegado al lugar indicado. Esta guía ofrece una visión general de los pasos que tienes que seguir para comenzar a contribuir al desarrollo de LMMS._

## Los Pasos 

**0. Conéctate con nuestra comunidad**: Primero que nada únete a nuestro Discord. En el canal #devtalk del  puedes hacer preguntas o discutir temas relacionados con el desarrollo del proyecto. [Discord de LMMS](https://discord.gg/lmms-203559236729438208).

**1. Elije en qué quieres trabajar**: Ya sea implementando una función nueva o corrigiendo de errores, necesitas saber exactamente cómo quieres mejorar LMMS. Hay muchos problemas existentes entre los que puedes empezar a trabajar, y algunos de ellos son buenos para principiantes. Si sabes en qué área de LMMS quieres trabajar, puedes comprobar si hay un meta-issue relevante y escoger algo de ahí. Si tienes algo específico en mente y no existe un issue para ello, puedes seguir esta guía y abrir uno tú mismo.  

**2. Compila tu propia copia de LMMS**: Para poder probar los cambios que hagas, necesitarás una copia local del código fuente de LMMS que compiles tú mismo. Decide en qué rama trabajarás. Esto puede ser complicado, así que pregunta en #devtalk si tienes dudas. En el momento de escribir esto, la rama master es la mejor opción. Compila tu rama de trabajo.  

**3. Configura tu IDE**: Para empezar a programar, necesitas configurar un entorno adecuado para el desarrollo de LMMS. Aquí te recomendamos que virtualices Linux si estas usando algún otro sistema operativo. Windows es muy popular pero es muchísimos desarrolladores dicen que les es más fluido compilar usando Linux. Si este es tu caso y quieres desarrollar en Linux, vas a necesitar instalar una software de virtualización como VirtualBox de Oracle [VirtualBox de Oracle (VBox)](https://www.virtualbox.org/wiki/Downloads).  
    Algunos puntos a tener en cuenta al usar una máquina virtual. Te recomendamos por lo menos 30 GB de almacenamiento para que tengas una buena experiencia de desarrollo, aunque VBox también ofrece la opción de que la cantidad de almacenamiento se ajuste dinámicamente según se necesite. Es probable que tu portapapeles no funcione entre el host y el invitado, aquí hay algunas soluciones:  
* Usa una cuenta de correo común. Puedes enviarte fragmentos de código o texto de un lado a otro y usarlos en host/invitado según necesites.  
* Otra solución es configurar una carpeta compartida y copiar/pegar con un archivo de texto dentro de esa carpeta compartida.  

  * Configurar el IDE:  
    - Esto es opcional, puedes usar algo tan simple como vim o gedit y la terminal para trabajar y compilar el código.  
    - Una guía completa sobre IDEs comunes está pendiente.  

**4. Familiarízate con el código relevante**  

Ahora es momento de encontrar la parte del código de LMMS relacionada con tu mejora.

  * Sobre el código:  
    - Nuestros plugins internos de efectos e instrumentos están en `lmms/plugins`.  
    - La parte gráfica está en `src/gui`.  
      + El piano roll y otros editores están, como adivinas, en `src/gui/editors`.  
    - Puedes mirar pull requests ya fusionados para ver qué archivos cambian según cada tipo de funcionalidad.  
      + Por ejemplo, añadir notas fantasma implicó muchos cambios en `PianoRoll.cpp` y `MidiClip.cpp`.  

  * Además, tenemos algunas páginas wiki sobre cómo funciona el código:  
    - **Arquitectura de LMMS** para una visión general.  
    - **Desarrollo de plugins** para instrumentos o efectos.  
    - **Internos de Automatización** para mejoras de automatización.  

**5. Implementa tu mejora**: ¡Es hora de ponerse manos a la obra!

  * Tus cambios deben seguir las convenciones de codificación de LMMS.  
    - Esto incluye escribir buenos comentarios para:  
      + Cualquier miembro no trivial que agregues (en formato Doxygen).  
      + Partes de tu código que puedan ser difíciles de entender para otros.  
      + Código existente que tuviste que descifrar mientras trabajabas en tu PR.  
  * Si es apropiado, añade pruebas unitarias.  

**6. Comprueba tu código**  

Revisa los siguientes puntos para que tu revisión pase:

  * Ejecuta las pruebas unitarias existentes y asegúrate de que pasen: `make tests && tests/tests`.  
  * Haz pruebas manuales de todo lo que tu código pueda haber afectado:  
    - ¿Funciona la nueva solución?  
    - ¿No se rompe ninguna funcionalidad anterior?  
  * Comprueba dos veces que seguiste las convenciones de codificación:  
    - A menudo se olvidan los espacios después de `if`, `else`, `for`, `while` y `switch`. Un chequeo rápido:  
      `git diff <base-version> | grep -v '^- ' | grep '[^A-Za-z]\(if\|else\|for\|while\|switch\)('`  
    - Otro error común: las llaves `{` y `}` deben ir solas en su línea de código, salvo que el bloque se cierre en la misma línea:  
      `git diff <base-version> | grep '{' | grep -v '\${' | grep -v '^- ' | grep -v '^+\?[[:space:]]*{[[:space:]]*$' | grep -v '^[^{}]*{[^{}]*}[^{}]*$'`  
  * Si quieres que tu PR se fusione mediante un merge commit, limpia todos los commits con `git rebase -i`.  
    - Los commits que no compilan o que corrigen commits anteriores deben unirse (squash).  
    - Los mensajes de commit serán visibles incluso después de la fusión. Cambia los mensajes poco informativos por algo significativo.  

**7. Crea un pull request ("PR") y espera a que te lo revisemos**  

Una vez que tus cambios funcionen en tu copia local, es momento de compartirlos.

  * Crea un PR.  
  * Investiga los fallos de CI en la página del PR.  
  * Etiqueta tu PR si tienes permiso:  
    - Mientras no esté listo para revisión, usa la etiqueta "in progress" o crea un PR como borrador.  
    - Cuando esté listo para revisión, etiqueta como "needs code review" y "needs style review".  
  * Tus cambios se revisarán conforme a esta guía. Si quieres que este paso sea más rápido, ¡puedes ayudar revisando los PR de otros!  

**8. ¡Celebra!**: Puede que recibas algunos comentarios sobre cambios que debas hacer primero. Aun así, has avanzado mucho, así que date una palmada en la espalda. ¡Una vez resueltos los problemas de tu pull request, se podrá fusionar y LMMS será mejor gracias a ti! :)

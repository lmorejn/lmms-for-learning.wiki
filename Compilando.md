## Contenido
* [Dependencias](#dependencias)
   * [Instalación Exprés de Dependencias](#instalacion-expres-de-dependencias)
   * [Avanzado - La cadena de herramientas de compilación](#cadena-de-herramientas)
   * [Avanzado - El compilador](#compilador)
   * [Avanzado - Las bibliotecas](#bibliotecas)
* [Clonando el Código Fuente](#clonar-código-fuente)
* [El Entorno de Compilación](#entorno-de-compilación)
   * [Inicio rápido con CMake](#inicio-rápido-cmake)
   * [Avanzado - Opciones de Compilación](#opciones-de-compilación)
* [Compilando](#compilar)
* [Depurando](#depurar)
* [Empaquetando](#empaquetar)

<br><!-- End Section --><br>

## Dependencias

Vas a necesitar algunos paquetes que no vienen incluidos en el proyecto para poder compilar. Dado que la mayoría de computadoras ofrecen la opción de descargar estas bibliotecas a través de repositorios de paquetes, te recomendamos que empieces por la [Guía Rápida de Dependencias](#guia-rapida-de-dependencias) para la mayoría de los casos.
En caso de que estés usando **Windows** (donde realmente no existen gestores de paquetes) para compilar LMMS, te recomendamos usar [vcpkg](https://vcpkg.io/en/index.html).
* Si tienes alguna duda, pregúntanos en el canal `#support` en [Discord](https://lmms.io/chat).
* Si algún paquete no está disponible para tu plataforma, puede que tengas que [instalarlo manualmente](#dependencias-detalladas).

### Instalación Exprés de Dependencias
Recomendadísimo empezar por aquí, te va a hacer la vida más fácil. Cada plataforma requiere un [compilador](#compilador) y varias [bibliotecas](#bibliotecas). Hemos seleccionado las configuraciones más comunes, échales un vistazo y trabaja con las que se ajusten a ti. 

**Linux:**
* [Arch y Manjaro](dependencies-arch)
* [Debian](dependencies-debian)
* [Fedora](dependencies-fedora)
* [Ubuntu y Mint](dependencies-ubuntu)
* [openSUSE](dependencies-opensuse)

**Otros sistemas operativos**
* [macOS](dependencies-macos)
* [Windows](dependencies-windows)
   * [Compilar cruzado en Linux usando MinGW](dependencies-windows#linux-cross-compile)
   * [Compilar usando MSYS2](dependencies-windows#windows-msys2)
   * [Compilar usando MSVC](dependencies-windows#windows-msvc)

¿Estás trabajando en alguna otra plataforma? Lee [esto](dependencies-foobar) para a añadirla.

* _Se requiere Qt 5.9+ en la rama `master`. Si usas **Linux** y tu distribución solo viene con versiones antiguas de Qt, instala Qt usando el instalador oficial (en https://www.qt.io/download-open-source)._

### Instalación Manual de Dependencias
Alternativamente, puedes descargar y compilar cada dependencia manualmente. Esto solo se recomienda para usuarios avanzados.

#### Cadena de herramientas de compilación
| Soportado | Toolchain | Versión | Rama |
|-----------|-----------|---------|-------|
| ✔️ | [`cmake`](https://cmake.org/) | [`3.13.0`](../blob/master/CMakeLists.txt#L1) | [`master`](../tree/master) |
| ✔️ | [`cmake`](https://cmake.org/) | [`2.8.7`](../blob/stable-1.2/CMakeLists.txt#L1) | [`stable-1.2`](../tree/stable-1.2) |
| ✔️ | [`cmake`](https://cmake.org/) | [`2.4.5`](../blob/stable-1.1/CMakeLists.txt#L1) | [`stable-1.1`](../tree/stable-1.1) |

#### Compilador
| Soportado | Compilador |
|-----------|------------|
| ✔️ | [`gcc/g++`](https://gcc.gnu.org/) |
| ✔️ | [`clang`](https://clang.llvm.org/) |
| ✔️ | [`mingw-w64`](https://sourceforge.net/projects/mingw-w64/) |
| ✔️ | [`msvc++`](https://visualstudio.com/vs/cplusplus/) |

#### Bibliotecas

| Requerido | Biblioteca | Versión | Descripción |
|-----------|------------|---------|-------------|
| ✔️ | [`Qt5`](http://qt.io) | `>=5.9` en `master`, `>=5.0` en `stable-1.2` | Toolkit de widgets para crear interfaces gráficas multiplataforma |
| ✔️ | [`libsndfile`](http://www.mega-nerd.com/libsndfile/) | `>=1.0.11` | Lectura y escritura de archivos de sonido |
| ✔️ | [`fftw3`](http://www.fftw.org/) | | Biblioteca para cálculo de transformada rápida de Fourier |
| ✔️ | [`libsamplerate`](http://www.mega-nerd.com/SRC/) | `>=0.1.7` | Conversor de frecuencia de muestreo de audio |
|   | [`libvorbis`](http://xiph.org/vorbis/) | | Biblioteca de codificación de audio |
|   | [`libogg`](http://xiph.org/ogg/) | | Formato contenedor multimedia |
|   | [`wine`](http://www.winehq.org/) | | Windows-on-Unix (necesario para soporte VST) |
|   | [`libstk`](http://ccrma.stanford.edu/software/stk/) | | Procesamiento de señal y síntesis algorítmica |
|   | [`libfluidsynth`](http://fluidsynth.sourceforge.net/) | | Biblioteca de síntesis SoundFont |
|   | [`fltk`](http://www.fltk.org/) |  | Biblioteca GUI ligera (necesaria para ZynAddSubFX) |
|   | [`jack`](http://jackaudio.org/)|  | Enrutamiento de audio software/hardware |
|   | [`sdl2`](http://www.libsdl.org/)|  | Biblioteca de interfaz de audio* |
|   | [`alsa`](http://www.alsa-project.org/) |  | Biblioteca de interfaz de audio* |
|   | [`libportaudio`](http://www.portaudio.com/)|  | Biblioteca de interfaz de audio* |
|   | [`libsoundio`](http://libsound.io/)|  | Biblioteca de interfaz de audio* |
|   | [`perl`](https://www.perl.org/)|  | Para compilar los plugins LADSPA `swh` |
|   | [`perl` `XML::Parser`](https://metacpan.org/pod/XML::Parser) |  | Para compilar los plugins LADSPA `swh` |

> \*Una o más requeridas para reproducción de audio

<br><!-- End Section --><br>

## Clonar código fuente
Antes de preparar el entorno de compilación, debes tener una copia de la [`rama`](../branches) del código fuente*.
```bash
# clonar la rama "master" (por ejemplo "stable-1.2", etc)
`git clone --recurse-submodules -b master https://github.com/lmms/lmms`

## Clonando el Código Fuente


## El Entorno de Compilación


## Compilando


## Depurando

Depurar (debug) LMMS requiere que se vuelva a ejecutar el comando `cmake`, pero con los símbolos de depuración activados. Aquí tienes un [[tutorial exhaustivo]].

## Empaquetando

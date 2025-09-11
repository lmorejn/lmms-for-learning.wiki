## Convenciones de codificación

Todos tienen su propio estilo preferido para escribir código; sin embargo, en aras de que la base de código sea más fácil de mantener, pedimos que se observen las siguientes convenciones. El código que se toma de otros proyectos no necesita ser modificado para que coincida con estas reglas: no hay que arreglar lo que no está roto.

Esta página de convenciones sigue las palabras clave de requisitos de la RFC 2119. Los requisitos se ven como palabras en MAYÚSCULAS.

La mayoría de las convenciones de LMMS siguen el Estilo de Codificación de Qt. Algunas convenciones se repiten aquí, y si no se anotan aquí PUEDEN entrar bajo el estilo Qt. Las “C++ Core Guidelines” también contienen buenos consejos y PUEDEN consultarse en situaciones no cubiertas por estas convenciones.

### Archivos de cabecera e instrucciones de inclusión

**Header Guards**

Las “header guards” NO DEBEN comenzar con un guion bajo _. Los identificadores que comienzan con un guion bajo seguido de una letra MAYÚSCULA son identificadores reservados en C++. Si editas un archivo antiguo que contiene un guard incorrecto, arréglalo para cumplir con las directrices.

Los guardias de cabecera también deben anteponer el espacio de nombres de la clase que declara el archivo. Por ejemplo:

// SongEditor.h
#ifndef LMMS_GUI_SONG_EDITOR_H
#define LMMS_GUI_SONG_EDITOR_H

namespace lmms::gui
{

class SongEditor;

} // namespace lmms::gui

#endif // LMMS_GUI_SONG_EDITOR_H

**Orden de inclusión**

El primer #include en un archivo .cpp DEBE ser su propio archivo de cabecera relacionado. Después agrupa los #include por tipo, separados por una línea en blanco y ordenados por nombre.

// MySourceFile.cpp
#include "MySourceFile.h"

#include <algorithm>
#include <vector>

#include <QMap>
#include <QString>

#include "DataFile.h"
#include "Engine.h"
#include "GuiApplication.h"

### Nombres

**Tipos**

Los tipos DEBEN comenzar con una letra mayúscula, salvo que se requiera una minúscula para que el código funcione.

class ResourcesDB;
enum class MyEnum
{
	// ...
};
using AutoModelList = std::vector<AutomatableModel*>;

struct MyCustomDeleter
{
	using pointer = int; // Correcto, unique_ptr requiere este tipo concreto
	void operator()(int);
};
using MyCustomPointer = std::unique_ptr<int, MyCustomDeleter>;

**Variables**

Las variables DEBEN usar formato camelCase, por ejemplo: nextValue.

**Miembros privados/protegidos**

- Los miembros de datos no estáticos DEBEN ir con prefijo m_
- Los miembros de datos estáticos DEBEN ir con prefijo s_

float m_currentValue;
static int s_quantization;

**Miembros públicos**

Se debe minimizar la exposición de miembros de datos eligiendo especificadores de acceso más restrictivos y proporcionando getters/setters si es necesario.

Excepciones:
- Miembros no estáticos públicos de structs POD sin funciones miembro (salvo quizá constructores). Estos variables USARÁN camelCase para reducir el ruido visual.
- Constantes estáticas públicas. Estas USARÁN UpperCamelCase.

struct MyPair
{
	static constexpr int MyPublicConstant = 123; // BIEN
	static constexpr int s_myPublicConstant = 123; // MAL
	int firstMember; // BIEN
private:
	int secondMember; // MAL
};

**Constantes globales**

En el ámbito global USAR UpperCamelCase.

**Parámetros de función**

El código antiguo prefijaba parámetros de función con guion bajo _. Los parámetros de función NO DEBERÍAN llevar guion bajo.

**Namespaces**

Los espacios de nombres DEBEN usar lower_snake_case.

### Formato

**Longitud de línea**

Cada línea de texto NO DEBERÍA superar los 120 caracteres.

**Indentación**

DEBEN usarse tabulaciones para la indentación.

**Switch**

Las etiquetas case y default DEBEN estar indentadas un nivel más que el switch y el código dentro otro nivel más.

switch (dayOfWeek)
{
	case 1:
		std::cout << "Monday" << std::endl;
		break;
	default:
		// ...
}

**Control de flujo**

Las sentencias de control (if, else if, else, for, do, while, switch) DEBEN tener un espacio entre la palabra clave y el paréntesis de apertura.

**true/false y nullptr**

Se DEBEN usar true y false en vez de macros/enteros. Se DEBE usar nullptr en vez de macros/enteros.

b = TRUE; // MAL
b = true; // BIEN
p = NULL; // MAL
p = nullptr; // BIEN

**Operador ternario**

Solo DEBERÍA usarse para seleccionar condicionalmente uno de dos valores. No para acciones con efectos secundarios.

**Espacios y llaves**

- NO DEBE haber espacios después de paréntesis o corchetes de apertura ni antes de los de cierre.
- Las sentencias de control DEBEN usar bloque explícito { }.
- Las llaves de bloque DEBERÍAN ir en su propia línea, salvo si el bloque cabe en una línea.

**Return, punto y coma y dos puntos**

- Los return NO DEBEN tener paréntesis alrededor del valor.
- NO DEBE haber espacios antes de punto y coma.
- Los dos puntos DEBEN ir con espacios en bucles for basados en rango y especificaciones de clase base, y NO DEBEN llevar espacio tras etiquetas o especificadores de acceso.

**Operadores infijos**

Se DEBEN usar espacios antes y después. Al partir líneas largas, los operadores DEBERÍAN ir al principio de la línea siguiente.

**Punteros**

El símbolo * DEBE estar junto al tipo, no al nombre.

int* myPointer; // BIEN
int *myPointer; // MAL
MainApplication(int& argc, char** argv); // BIEN
MainApplication(int &argc, char **argv); // MAL

### Comentarios Doxygen

Los comentarios de una línea DEBERÍAN usar //! ... para la línea siguiente, y //!< ... para la línea actual. Los multi-línea DEBERÍAN usar /** ... */.

Usa doxygen para documentación relevante en otros lugares del código (propósito de funciones, significado de parámetros, qué representa una clase, etc.), no para detalles internos triviales.

Al enviar un PR, convierte comentarios normales en doxygen si corresponde, pero con cuidado.

### Comentarios TODO

A veces conviene fusionar código aunque haya mejoras pendientes. En estos casos deja comentarios con palabras clave buscables como TODO, HACK, Workaround, FIXME.

### Versiones de Qt y C++

Puedes usar QT_VERSION y QT_VERSION_CHECK(MAJ, MIN, PAT) para excluir código según la versión de Qt.
Para código que podría mejorarse con un estándar C++ más nuevo, añade un comentario // TODO C++##: ...
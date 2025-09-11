## Git anónimo

Suponiendo que tienes Git instalado, primero debes obtener una copia del repositorio Git:

`git clone --recursive https://github.com/LMMS/lmms.git`

Esto clonará la rama master, que puede ser inestable y tener errores.

Si deseas cambiar a la rama estable actual (para compilar LMMS por tu cuenta):

`cd lmms`
`git checkout stable-1.2`

Para obtener instrucciones sobre cómo compilar LMMS, visita Compilando.

Si quieres actualizar tu copia simplemente escribe:

`git remote update`
`git pull`
`git submodule update --init --recursive`

dentro del directorio lmms. El primer paso normalmente se puede omitir.

## Navegar por el código Git

Para explorar el repositorio Git fácilmente también puedes usa

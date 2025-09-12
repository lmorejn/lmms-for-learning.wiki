## Git Anónimo
Asumiendo que tienes Git instalado en tu computadora, primero debes obtener una copia del repositorio Git:

`git clone --recursive https://github.com/LMMS/lmms.git`

Esto clonará la rama `master`, que puede ser inestable y tener errores, porque es la rama que encabeza la innovación en LMMS. Si deseas cambiar a la rama estable actual `stable-1.2`:

```bash
cd lmms
git checkout stable-1.2
```

Para obtener instrucciones sobre cómo compilar LMMS, visita [[Compilando]].

Si quieres actualizar tu copia simplemente escribe:

```bash
git remote update
git pull
git submodule update --init --recursive
```

dentro del directorio lmms. El primer paso normalmente se puede omitir.

## Navegar por el código Git

Para explorar el repositorio Git fácilmente también puedes usa

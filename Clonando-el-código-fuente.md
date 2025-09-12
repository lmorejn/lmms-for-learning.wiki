## Git Anónimo
Asumiendo que tienes Git instalado en tu computadora, puedes descargar una copia del repositorio de LMMS anónimamente. Para hacerlo usa el siguiente comando:
```bash
git clone --recursive https://github.com/LMMS/lmms.git
```

Esto clonará la rama `master`, que puede ser inestable y tener errores, porque es la rama que encabeza la innovación en LMMS. Si deseas cambiar a la rama estable actual `stable-1.2`:

```bash
cd lmms
git checkout stable-1.2
```

_Para obtener instrucciones sobre cómo compilar LMMS, visita [[Compilando LMMS]]._


Si quieres actualizar tu copia local del repositorio de LMMS simplemente escribe:

```bash
git remote update
git pull
git submodule update --init --recursive
```

dentro del directorio `lmms`. El primer paso normalmente se puede omitir.


## Navegando por el código Git

Para explorar el repositorio Git fácilmente también puedes usar la vista que ofrece [GitHub](https://github.com/LMMS/lmms)

## Avanzando Rápidamente por tu Copia
Una vez clonada la rama de tu elección.



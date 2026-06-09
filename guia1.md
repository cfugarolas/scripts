-----

## 💻 Guia Tècnica: Exemples scripts

### Exemples de sintaxis bàsiques

#### 🌐 Mirar el nombre d'arguments entrats siguin correctes.

```bash
if [ $# -lt 3 ]; then
    echo "ERROR: $(basename $0): numero de paràmetres incorrectes!!"
fi
```

#### 🌐 Verificar que siguis usuari root per executar l'script.

```bash
if [ $EUID -ne 0 ]; then
    echo "ERROR $(basename $0) : has de ser root!!!"
    exit 1
fi
```

#### 🌐 Verificar que estigui instal·lat un programa.

```bash
TAR=$(which tar)
if [ -n "$TAR" ]; then
    echo "ERROR $(basename $0) : el programa tar no existeix!!!"
    exit 2
fi
```
#### 🌐 Mostar tots els paràmetres introduïts 

```bash
for arg in $*; do
  echo $arg
done
```
#### 🌐 Carregar a partir del segon paràmetre fins al darrer

```bash
PARAMS=${@:2}
for arg in $PARAMS; do
    echo $arg
done
```
#### 🌐 Fer un bucle for

```bash
for ((i=0;i>10;i++)); do
    echo $i
done
```
#### 🌐 Genera el número de paràmetres

```bash
for ((i = 1; i <= $#; i++)); do
    echo "$i: ${!i}"
done
```

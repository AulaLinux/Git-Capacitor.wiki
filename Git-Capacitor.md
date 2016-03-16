> _¿Roads? Where we are going we don't need roads..._

Bien, pues con la teoría clara vamos a hacer "nuestra propia" película:

![back](https://raw.githubusercontent.com/wiki/AulaLinux/Git-Capacitor/images/back.jpg)

Lo primero que haremos es bajarnos el repositorio `https://github.com/AulaLinux/Git-Capacitor.git`. Para ello, nos situaremos en un directorio de nuestro ordenador y ejecutaremos:

`git clone https://github.com/AulaLinux/Git-Capacitor.git`, Si queremos podemos darle otro nombre a la carpeta del proyecto con un segundo parámetro, por ejemplo:
 
 `git clone https://github.com/AulaLinux/Git-Capacitor.git  Hill-Valley` y de hecho podemos cambiar el nombre a la carpeta una vez clonada, a Git le da igual.

Una vez clonado, nos meteremos dentro y veremos que existen ya los siguientes archivos:

```
George.md
Lorraine.md
Biff.md
```

Hmm, parece que aquí ya han pasado cosas, veamos qué exactamente:

```
git log

commit 9b1359e34200be20e1cf300da15febcab63bad1e
Author: Pablo <pablo.riutort@gmail.com>
Date:   Mon Mar 14 20:19:36 2016 +0100

    1985: Doc Brown inventa la máquina del tiempo

commit 8a37eac09965603ab24bb44a88db697202f47ed1
Author: Pablo <pablo.riutort@gmail.com>
Date:   Mon Mar 14 20:03:55 2016 +0100

    Concierto de encantamiento bajo el mar

commit 6c76afce5b183b3cee6ccd3f617ef1a53dd69285
Author: Pablo <pablo.riutort@gmail.com>
Date:   Mon Mar 14 20:00:16 2016 +0100

    1955: Añade a Lorraine, George y Biff

commit de908d88d56086fe7d1e78d1064de624a4290465
Author: Pablo Riutort <pablo.riutort@gmail.com>
Date:   Sat Mar 12 19:59:21 2016 +0100

    Initial commit

```

Una historia interesante, continuemos la nuestra. Crearemos a `Marty.md`:

```
Marty
=====

Marty McFly es hijo de George y Loraine McFly. 
Marty toca la guitarra y va al instituto de Hill Valley.

Marty va a ver a su amigo Doc al centro comercial de Twin Pines,
dice que es muy importante.
```

Hemos terminado de crear a Marty y estamos contentos con nuestro trabajo, por tanto haremos:

1. `git add Marty.md`

2. `git commit -m "Añade a Marty" Marty.md`

Doc le dice a Marty que ha inventado una máquina del tiempo... a partir de un DeLorean (`DeLorean.sh`). Marty configura la máquina del tiempo para viajar al commit de 1955:
```
git checkout -b 1955 HEAD~2
```

![DeLorean](https://raw.githubusercontent.com/wiki/AulaLinux/Git-Capacitor/images/delorean.jpg)

Wow! ¿Qué ha sido eso?

```
git log

commit 6c76afce5b183b3cee6ccd3f617ef1a53dd69285
Author: Pablo <pablo.riutort@gmail.com>
Date:   Mon Mar 14 20:00:16 2016 +0100

    1955: Añade a Lorraine, George y Biff

commit de908d88d56086fe7d1e78d1064de624a4290465
Author: Pablo Riutort <pablo.riutort@gmail.com>
Date:   Sat Mar 12 19:59:21 2016 +0100

    Initial commit

```

Estamos en 1955! Mejor no tocar nada...

### Whoops!

```
Lorraine
===

Lorraine es una chica que no es lo que aparenta.
Se enamoró de Marty McFly después de que su padre tuviera un accidente de coche con este.

![lorraine](https://raw.githubusercontent.com/wiki/AulaLinux/Git-Capacitor/images/1955-alt/lorraine.jpg)
```

```
George
===

George McFly es un chico tímido que escribe historias de ciencia ficción.

Le gusta subirse a los árboles para espiar a las chicas con sus prismáticos.
George es víctima de los abusos de Biff y su banda en el instituto.

![george](https://raw.githubusercontent.com/wiki/AulaLinux/Git-Capacitor/images/1955-alt/george.jpg)
```

```
Biff
===

Biff es el matón del instituto. Siempre se mete con George McFly y con otros
estudiantes más bajitos.

![biff](https://raw.githubusercontent.com/wiki/AulaLinux/Git-Capacitor/images/1955-alt/biff.jpg)
```

Si ahora ejecutamos un `git status`:
```
Cambios no preparados para el commit:
  (use «git add <archivo>...» para actualizar lo que se ejecutará)
  (use «git checkout -- <archivo>...« para descartar cambios en le directorio de trabajo)

	modificado: Biff.md
	modificado: George.md
	modificado: Lorraine.md

no hay cambios agregados al commit (use «git add» o «git commit -a»)
```

Como podemos observar los archivos han pasado al estado modificados, Git no hará nada con ellos hasta que hagamos un commit.

Para ver concretamente qué diferencias tenemos respecto a antes, podemos ejecutar `git diff`, conretamente veremos las diferencias de 
Lorraine:
```
diff --git a/Lorraine.md b/Lorraine.md
index 7a7eb1b..c2148b7 100644
--- a/Lorraine.md
+++ b/Lorraine.md
@@ -2,6 +2,6 @@ Lorraine
 ===
 
 Lorraine es una chica que no es lo que aparenta.
-Se enamoró de George McFly después de que su padre tuviera un accidente de coche con este.
+Se enamoró de Marty McFly después de que su padre tuviera un accidente de coche con este.
 
-![lorraine](https://raw.githubusercontent.com/wiki/AulaLinux/Git-Capacitor/images/1955/lorraine.jpg)
\ No newline at end of file
+![lorraine](https://raw.githubusercontent.com/wiki/AulaLinux/Git-Capacitor/images/1955-alt/lorraine.jpg)
\ No newline at end of file
```

El diff nos dice qué commits se están comparando, sigue la misma estructura del `diff` de la terminal.

Ahora que nos hemos puesto a ello y como todavía no podemos volver al presente, hagamos un commit:
```
git commit -am "Viaje a 1955 desde 1985"
```

Aquí el parámetro `a` indica que queremos _comitear_ todos los archivos. 
También podemos hacer el commit indicando el path de los ficheros que queremos incluir, por ejemplo:
```
git commit -m "Viaje a 1955 desde 1985, cambia Lorraine" Lorraine.md
```
Añadiría únicamente al commit el fichero de Lorraine, bastante útil si queremos añadir granularidad.

_* Notemos que al hacer un commit nos devuelve la rama y el hash reducido del commit, de esta manera podemos
hacer una referencia rápida_

Ahora, veamos cómo repercuten estos cambios en el presente:
```
git checkout master
git merge 1955
```

### Conflictos
Al "mergear" los archivos en master se han creado lo que se llaman conflictos, estos conflictos ocurren cuando Git detecta
cambios en la misma línea de un mismo archivo y cuyos commits se contradicen.

En este caso, recordemos que nosotros venimos de un commit anterior al estado actual de nuestra rama master que tiene el commit de "Encantamiento bajo el mar" y es el que introduce estos bonitos fallos en estos dos archivos (y no en Biff.md).

Los conflictos de Git se "leen" de la siguiente forma:
```
<<<<<<< HEAD
[...]
=======
[...]
>>>>>>> <rama>
```

Desde `<<<<<<< HEAD` hasta `=======` tenemos lo que tiene la rama destino en el HEAD, es decir, sus últimos cambios.
Desde `=======` hasta `>>>>>>> <rama>` son los cambios añadidos.

#### Solventar conflictos
Para solventarlos es tan sencillo como determinar __¿cómo quiero que se quede el archivo?__. 

* Quiero que se quede como antes del merge: En tal caso debemos eliminar desde `=======` hasta `>>>>>>> <rama>` incluidos.

* Quiero mantener los commits de mi rama: Entonces borraremos desde `<<<<<<< HEAD` hata `=======` incluidos. 

__En ningún caso__ tiene que quedar nada de lo que haya añadido Git para determinar conflictos (`<<<<<<< HEAD`, `=======`, `>>>>>>> <rama>`).

Nosotros queremos quedarnos con los cambios introducidos por nuestra rama, por tanto dejaremos los archivos como estaban en la rama origen:
```
Lorraine
===

Lorraine es una chica que no es lo que aparenta.
Se enamoró de Marty McFly después de que su padre tuviera un accidente de coche con este.

![lorraine](https://raw.githubusercontent.com/wiki/AulaLinux/Git-Capacitor/images/1955-alt/lorraine.jpg)
```

Y haremos lo mismo con George.md.

Finalmente, una vez arreglados los conflictos el protocolo es añadir los archivos y efectuar un commit nuevo:

1. `git add --all`

2. `git commit -am "1955 alternativo"`

## Cambiemos el futuro
Ahora tenemos los cambios relaizados en el pasado encima de nuestra línea temporal, pero si seguimos así... Marty nunca nacerá!

```
git checkout 1955
```

Pero, debemos recordar que nuestra rama de 1955 está __un commit por detrás__ de master. Esta situación no es mala de por sí, pero para evitar futuros conflictos, traigamos el commit que solventa los conflictos a 1955:

```
git merge master
```

```
git log

commit b08b7f3b7797b1ec92cd2651855626894f0e7f7b
Merge: 9b1359e dec4924
Author: Pablo <pablo.riutort@gmail.com>
Date:   Tue Mar 15 18:23:25 2016 +0100

    1955 alternativo

commit dec49240ccd705c28e7b88e80661b9f34bb2b0dc
Author: Pablo <pablo.riutort@gmail.com>
Date:   Tue Mar 15 18:06:15 2016 +0100

    Viaje a 1955 desde 1985
```

Perfecto, ahora hagamos que George y Lorraine vuelvan a enamorarse.
![johnny](https://raw.githubusercontent.com/wiki/AulaLinux/Git-Capacitor/images/1955-alt/johhny.jpg)

```
Lorraine
===

Lorraine es una chica que no es lo que aparenta.
Se enamoró de Marty McFly después de que su padre tuviera un accidente de coche con este, pero después de que George la defendiera ante Biff le besa en el concierto de "Encantamiento bajo el mar".

Lorraine y George ahora viven muy felices en Hill Valley.

![lorraine](https://raw.githubusercontent.com/wiki/AulaLinux/Git-Capacitor/images/1985-alt/lorraine.jpg)
```

```
George
===

George McFly es un chico tímido que escribe historias de ciencia ficción.

Le gusta subirse a los árboles para espiar a las chicas con sus prismáticos.
George se enfrenta a Biff y le tumba de un puñetazo, restaurando su confianza.

Besa a Lorraine en el concierto de "Encantamiento bajo el mar".

George ahora es un novelista de éxito.

![george](https://raw.githubusercontent.com/wiki/AulaLinux/Git-Capacitor/images/1985-alt/george.jpg)
```

```
Biff
===

Biff es el matón del instituto. Siempre se mete con George McFly y con otros
estudiantes más bajitos.

Biff es tumbado de un puñetazo por George McFly.

Biff ahora se dedica a encerar coches y tiene problemas de autoestima.

![biff](https://raw.githubusercontent.com/wiki/AulaLinux/Git-Capacitor/images/1985-alt/biff.jpg)
```

`git status`:
```
En la rama 1985
Cambios no preparados para el commit:
  (use «git add <archivo>...» para actualizar lo que se ejecutará)
  (use «git checkout -- <archivo>...« para descartar cambios en le directorio de trabajo)

	modificado: Biff.md
	modificado: George.md
	modificado: Lorraine.md

no hay cambios agregados al commit (use «git add» o «git commit -a»)
```
```
git commit -am "Encantamiento bajo el mar alternativo"
```

Y volvamos al presente para ver cómo repercuten los cambios:
```
git checkout master
git merge 1955
Updating b08b7f3..5149c0e
Fast-forward
 Biff.md     | 6 +++++-
 George.md   | 7 +++++--
 Lorraine.md | 6 ++++--
 3 files changed, 14 insertions(+), 5 deletions(-)
```

Y ya hemos terminado! En nuestra rama master tenemos la historia que queríamos.

![scott](https://raw.githubusercontent.com/wiki/AulaLinux/Git-Capacitor/images/great_scott.jpg)

## Distribución de la película
Si quisiéramos que los demás vieran nuestra película e incluso que puedan añadir sus propias ideas, debemos subirlas a un repositorio remoto.

Como hemos clonado nuestro repositorio ya tendremos configurada al menos una rama remota, típicamente `origin master`.

`origin master` indica el repositorio remoto: _origin_ es el nombre por defecto, pero se pueden añadir los que queramos e incluso cambiarles el nombre. 
Aquí `master` hace referencia a la rama del repo remoto cuya copia es sobre la que hemos estado trabajando en local.

Para sincronizar la rama local con la de master primero nos bajaremos los posibles cambios que haya habido y luego compartiremos los nuestros:

```
git pull origin master
git push origin master
````

### Gestión de ramas remotas
Podemos compartir todo tipo de ramas, no solo master. si quisiéramos compartir la rama `1955` sería tan sencillo como
```
git push origin 1955
```
En general el comando es: `git push <repo_remoto> <rama>`.

De la misma forma nos bajaremos ramas remotas con `git pull <repo_remoto> <rama>`.

Finalmente, si hemos acabado con nuestra rama podemos borrarla de nuestro repositorio local con:
```
git branch -d <nombre_rama>
```
Y del remoto con
```
git push origin :<nombre_rama>
```

### Gestión de repositorios
A veces podremos tener varias conexiones a otros repos, si quisiéramos conectar nuestro repo a otro repositorio de Git lo haremos así:
```
git remote add <nombre_repo_remoto> <url_repositorio>
```

Supongamos que queremos subir nuestra película al repositorio de `https://delorean@outatime.com:hill-valley.git`:
```
git remote add hill-valley https://delorean@outatime.com:hill-valley.git
```

Podemos ver el listado de repositorio con `git remote -v`.

Para borrar una conexión a un repositorio remoto lo haremos con:
```
git remote rm <repo_remoto>
```

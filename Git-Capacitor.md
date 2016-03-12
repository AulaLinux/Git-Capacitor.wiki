# Git Capacitor

![git](https://raw.githubusercontent.com/wiki/AulaLinux/Git-Capacitor/images/git.png)

### Qué es Git y qué no es Git
> Git, ese gran desconocido

Git es un __sistema de control de versiones__ creado por el mismísimo Linus Torvalds.

![torvalds](https://raw.githubusercontent.com/wiki/AulaLinux/Git-Capacitor/images/torvalds.gif)

Un sistema de control de versiones es básicamente un control del historial de
archivos. Dicho historial puede ser modificado mediante los comandos de Git.

[GitHub](https://github.com) es una __página web__ que hace un hosting gratuito de Git, al igual que [BitBucket](bitbucket.com)
y muchos [otros servicios web](https://git.wiki.kernel.org/index.php/GitHosting). Estas webs __no son Git__.

![github](https://raw.githubusercontent.com/wiki/AulaLinux/Git-Capacitor/images/github.jpg)

<dl>
    <dt><i>Repositorio</i></dt>
    <dd>Un sitio donde se guardan cosas.</dd>
</dl>

### Diff y Patch
> Los abuelos del control de versiones

Antiguamente no existía nada de control de versiones y los programadores tenía que trabajar bastante a pelo.
Los comandos de git están basados en programas básicos que todavía podemos encontrar en nuestra terminal.

* `diff`  - compare file line by line.

* `patch`  - apply a diff file to the original.

Ya se ve por dónde van los tiros. Si aplicamos un diff en dos archivos, este programa nos sacará las diferencias
línea a línea, por ejemplo, imaginemos que tenemos los siguientes archivos:

* `jack.txt`:
```
Mucho trabajar y poco jugar  
hacen de Jack un chico aburrido.
```

* `stewie.txt`:
```
Mucho trabajar y poco jugar
hacen de Stewie un chico aburrido.
```


Si aplicamos `diff jack.txt stewie.txt`:
```
2c2
< hacen de Jack un chico aburrido.
---
> hacen de Stewie un chico aburrido.
```


Vemos que nos saca por pantalla las __diferencias__ entre los dos textos, en este caso en la segunda línea.

La notación de `diff` incluye 2 números y un carácter entre ellos:
```
d – a line was deleted
c – a line was changed
a – a line was added
```

El número de la izquierda hace referencia a la línea del primer archivo y el número de la derecha del segundo.

Con esto sabemos encontrar las diferencias entre dos archivos, los __cambios__ que ha habido entre ellos, ahora entrará en juego el comando `patch`.

`patch` aplica los cambios de un archivo diff en el original. El archivo diff lo generamos redirigiendo la salida con `>`:
```
diff jack.txt stewie.txt > diferencias.patch
```

Ahora tenemos el resultado del `diff` en el archivo `diferencias.patch`, para aplicar estos cambios sobre `jack.txt` hacemos:
```
patch jack.txt < diferencias.patch
```


Y si finalmente abrimos el archivo `jack.txt`, veremos que se han efectuado nuestros cambios:
```
Mucho trabajar y poco jugar 
hacen de Jack un chico aburrido.
```


#### Homer.txt

* `homer.txt`:
```
Sin tele y sin cerveza Homer pierde la cabeza
```


* `diff jack.txt homer.txt > doh.patch`

* `cat doh.patch`:
```
1,2c1
< Mucho trabajar y poco jugar 
< hacen de Jack un chico aburrido.
---
> Sin tele y sin cerveza, Homer pierde la cabeza
```


_En las líneas 1 y 2 de `jack.txt` se produce un cambio de línea por la primera línea de `homer.txt`_

* `patch jack.txt < doh.patch`

* `cat jack.txt`:
```
Sin tele y sin cerveza, Homer pierde la cabeza
```


### Empezando un repo
> Instalación y primeros pasos

¡Ya estamos preparados para empezar un repositorio!

1. Instalamos Git: `sudo apt-get install git`
2. Iniciamos Git en una carpeta que deseemos trackear con `git init`
3. Configuramos nuestras credenciales: `git config user.name AulaLinux`; `git config user.email aulalinux@uib.es`.

En este punto deberíamos ver la carpeta `.git` ejecutando `ls -a`. Dentro de este directorio se encuentra todo el repositorio de Git, si se borra entonces la carpeta deja de ser un repostiorio y pasa a ser un directorio normal.

Un repo consta de dos partes, la __local__ y la __remota__.

La local es la de tu ordenador personal, la remota es de un servidor, en este caso usaremos nuestro repo de GitHub.

Git puede "sincronizar" tus cambios del repo local con el remoto, así otro programador podrá verlos o incluso tú mismo en otro ordenador y siempre tendrás una __copia en la nube__.

Para conectar nuestro repositorio local con el remoto necesitamos una url, la de este repositorio es:
``

`git remote add origin `

Lo que hace este comando es habilitar el repositorio remoto llamado _origin_ (aunque podrías llamarlo como quieras).

¡Ahora nuestro repo local y el remoto ya está conectados!

#### Clonar un repositorio
> The easy way

Si lo que queremos es bajarnos un repositorio que ya existe, lo tenemos fácil con `git clone <url_repo>`.

Y configuramos nuestras credenciales: `git config user.name AulaLinux`; `git config user.email aulalinux@uib.es`.

### Estructura de Git
> _The cake is a lie_

Git no es más que un grafo dirigido (dígrafo), en concreto un árbol.

Esta es la estructura de un repositorio cualquiera de Git:

* `commit`: Son los nodos del grafo.

* `ramas`: Es un posible recorrido del grafo a partir de un nodo. A las ramas se les ponen nombres, generalmente a la principal se la llama _master_.

* `HEAD`: Es un puntero que dice dónde está el útimo commit.

#### El commit

El commit es la __estructura más importante de Git__, un commit es el punto de referencia de los cambios que hay en el repositorio. Cada commit representa un cambio en el repositorio y en un conjunto de archivos.

Un commit sigue la siguiente estructura:

_Los commits sólo pueden ver a su commit padre._

* `hash`: Es el identificador del commit.

* `autor`: Por eso es importante crear unas credenciales, un commit tiene que tener un nombre de autor y un email.

* `fecha`: _Obviously_.

* `mensaje`: Describe el cambio que introduce el commit en el repo. Escribir comentarios útiles es quizá lo __más importante del commit__.

_Git < commit < mensaje = El mensaje es lo más importante._

### Ciclo de los archivos
> ¡Todos a escena!

Trabajar con Git es muy similar a hacer una película o una obra de teatro, hay hasta un escenario.

Un archivo puede tener 4 estados en un repositorio (_Realmente puede tener más estados, pero por ahora trabajaremos con estos_):

* `untracked`: Es el estado por defecto de un archivo. Git todava no sabe qué hacer con él.

* `staged`: El archivo está sobre el escenario.

* `unmodified`: El archivo está igual que en el último commit.

* `modified`: El archivo ha sido modificado desde el último commit.

<img src="images/lifecicle.png"/>

Los archivos están en el repositorio, luego pueden salir a escena y si han cambiado desde la última escena entonces pasan a estar modificados. Si decidimos grabar el escenario estaremos haciendo un commit y quedará registrado el cambio.

Todos estos cambios quedan registrados sobre la rama en la que se hacen

#### Ignorar archivos
A veces no queremos que nuestros archivos pertenezcan al repositorio, pero son necesarios para el proyecto: un archivo de configuración, un archivo de base de datos, un xml inútil etc.

Para que estos archivos no queden trackeados con Git, existe un archivo especial llamado `.gitignore`. En él guardamos el path de los archivos que no queramos que Git _trackee_ para que entre en el ciclo de los archivos.

`.gitignore`:
```
base_de_datos.sql
contraseñas.txt
lista_compra.md
```


_Si no existe el archivo deberemos crearlo nosotros mismos, Git sabrá qué hacer_

### Workflow

* `git status`: Comprueba el estado de un repostiorio.

* `git add <path> | --all`: Añade un archivo al repositorio para que sea trackeado y lo pasa al escenario (stage). También se pasan archivos al escenario si han sido modificados desde la última vez. `--all` añade todos los archivos no trackeados.

* `git commit -m <mensaje> <path>`: Crea un commit de lo que hay en el escenario.

Ahora introducimos comando de Git que interactúan con el repositorio remoto.

* `git push <repositorio_remoto> <rama_remota>`

<hr>

##### Cosas interesantes para aprender más sobre Git

Hasta aquí un tutorial muy básico para que puedas empezar con Git desde 0 hasta 88mph, pero Git tiene muchísimo más:

* `git --help`

* [GitInmersion](http://gitimmersion.com/)

* [gitready](http://es.gitready.com/)

* [Git Cheatsheet](http://ndpsoftware.com/git-cheatsheet.html)

__Cosas serias__

* [Git from the bottom up](https://jwiegley.github.io/git-from-the-bottom-up/)

* [GitInternals PDF](https://github.com/pluralsight/git-internals-pdf/releases)

---

##### ¿Preguntas?
Podéis preguntar ahora y también hemos habilitado los [issues](https://github.com/AulaLinux/Git-Capacitor/issues) de este repo a modo de foro para que preguntéis lo que queráis.


# Bienvenidos a la wiki de el proyecto COMETELCOCO del grupo Estarbax.

Este proyecto contiene la recreación del popular juego del _**Comecocos**_, y además, algunas funcionalidades añadidas que hemos ido implementando y que se detallarán a lo largo de esta wiki. Cuando comience el juego, nuestro objetivo será comernos la 'fruta' que tiene el símbolo `o`, y evitar a los enemigos(que tienen el símbolo `#`). Nuestro personaje será `D` y nos moveremos con la ayuda del teclado.

En un inicio, en este trabajo se utilizaron 5 librerías, 4 de ellas librerías estándar de c(_stdio.h_; _string.h_; _stdlib.h_; _time.h_); y una quinta librería (**'Funciones.h'**) local la cual contiene las funciones que hemos creado específicamente para este proyecto. 

Sin embargo hubieron ciertos problemas de compilación. El principal problema fue que utilizamos tres funciones que no eran parte de c estándar: la función `sleep()` que funciona de manera diferente dependiendo del sistema operativo y las funciones `kbhit()  y  getch();` las cuales pertenecen a la librería `conio.h`, que tanto hemos intentado evitar a lo largo del trabajo debido a que no se pueden utilizar librerías que no sean estándar de c. La razón por la cual en un inicio incluimos estas funciones es que, !no sabíamos que pertenecían a la librería no estándar `conio.h`! Y es que a la hora de compilar el proyecto en el **Dev-C++** sin ni siquiera incluir la cabecera `#include <conio.h>`, no nos mostraba ningún error de compilación. Cuando escribimos un programa con la función `printf();` (perteneciente a la librería estándar `stdio.h`), y no ponemos la cabecera `#include <stdio.h>` nos aparece un error de compilación y no nos deja continuar. Sin embargo, cuando se compilaba nuestro proyecto, incluyendo las funciones:`kbhit()  y  getch();` de `conio.h` y sin incluir la cabecera, no nos mostraba ningún error ni ninguna advertencia.

Por lo tanto, recomendamos a las generaciones venideras que tengan esto en cuanta al hacer un proyecto de informática. **El compilador de **Dev-C++** compila ciertas funciones de algunas librerías no estándar sin tener que poner la cabecera.** Aseguraos de que las funciones que se utilicen en vuestro proyecto sean todas estándar de c.

 El hecho es que las funciones `kbhit()  y  getch();` jugaban un papel muy importante en nuestro proyecto y por más que buscamos maneras de reemplazar sus funcionalidades, no encontramos una solución. Al parecer resulta imposible sustituir o emular el propósito de estas funciones(haciendo, además, que el programa sea portable); utilizando sólo librerías estándar de c. Tal vez sería posible con librerías como `termios  o  ncurses`, sin embargo no son librerías estándar. A pesar de esto, decidimos hacer dos variantes del proyecto: en una de ellas se ha incluido la cabecera `#include <conio.h>` y se han dejado las funcionalidades `kbhit() y getch()` (el programa conserva, por tanto, su relativa fluidez); en la otra se han eliminado estas funciones no estándar y, como resultan ser funciones irremplazables, hemos tenido que cambiar el funcionamiento del proyecto(no va tan fluido porque hay que esperar a que el usuario teclee una dirección para que los personajes se muevan)


Se han utilizado otros tres ficheros(aparte del que contiene las funciones específicas del proyecto): `instrucciones.txt` que contiene las instrucciones del juego; `Clasificación.txt` que contiene la clasificación de todas las personas que hayan jugado y `fichero.txt` que contiene los tres mapas del juego.

Todas las funciones que hemos definido para este proyecto están en nuestra librería local, para generar esta librería se tuvieron que crear dos archivos: `Funciones.h  y  Funciones.c` (es importante que los dos se llamen del mismo modo).
Dentro de `Funciones.h` se encuntran todas las directivas de tipo include `#include <stdio.h>  #include <strlen.h> ...`;
también se pueden encontrar todas las estructuras de datos usadas en el proyecto. 

**Versión sin `conio.h`**
![](https://github.com/aigora/twE105_1920-estarbax/blob/master/images/Sin_1.png)

**Versión con `conio.h`**
![](https://github.com/aigora/twE105_1920-estarbax/blob/master/images/Con_1.png)

 y por último, los prototipos de todas las funciones que se han creado específicamente para el trabajo.

![](https://github.com/aigora/twE105_1920-estarbax/blob/master/images/Con_2.png)


Dentro de `Funciones.c` se encuentran las definiciones de cada una de las funciones cuyos prototipos hemos escrito en el `Funciones.h`; de hecho, lo primero que tenemos que hacer es escribir `#include "Funciones.h"` para que cuando se compile el proyecto se sepa que los prototipos de las funciones que estamos definiendo se encuentran dentro de ese fichero.






El código principal está almacenado en un archivo llamado **main.c**. Dentro de este archivo se encuentran las llamadas a las funciones principales (aquellas que no están metidas dentro de otras funciones) mediante nuestra librería local **'Funciones.h'**, y además todas las interacciones principales con los ficheros.
Dentro del **main.c**, lo primero que haremos será escribir `#include "Funciones.h"`; de esta forma podremos acceder a las funciones que ya están definidas en nuestra librería local, además de que ya no será necesario reescribir las estructuras u otras directivas de tipo include porque ya están dentro de la misma.

![](https://github.com/aigora/twE105_1920-estarbax/blob/master/images/Com_3.png)

### A continuación se dará una explicación del funcionamiento básico del programa:
Dentro de un fichero llamado `fichero.txt` se encuentran los tres mapas del proyecto; lo primero que hace el programa es acceder a ese fichero, leer su contenido(los tres mapas) y almacenar cada uno de los mapas en una matriz con las dimensiones apropiadas. 


 Si se hubiera utilizado la famosa librería `conio.h` desde un principio, hubiera sido más fácil realizar el proyecto ya que esta librería declara varias funciones útiles para mejorar el rendimiento de la «entrada y salida por consola» desde un programa. Sería como si la consola se hubiera convertido en unos ejes cartesianos con el eje **y** invertido, ya que la posición superior izquierda de la consola hubiese sido el (1,1).De este modo habría sido muy fácil manipular las posiciones de la consola a nuestro antojo. Sin embargo esta librería no es estándar de c(hay que recordar que decidimos incluir la librería `conio.h` y las variaciones del proyecto días antes de entregar el trabajo, después de que nos enteráramos de los errores de compilación, por eso todo el proyecto está hecho sin ayuda de esta librería, sin incluir las funciones `kbhit() y getch()` ). Finalmente decidimos utilizar matrices porque nos pareció la manera más sencilla de emular un mapa cuyos elementos fueran fácilmente accesibles mediante coordenadas.

![](https://github.com/aigora/twE105_1920-estarbax/blob/master/images/Com_4.png)

Este bucle for se repite un total de 3 veces, una por cada mapa. Una vez que se hayan leído todos los mapas, cerramos el fichero con `fclose(pf);` siendo pf el puntero que apunta al fichero.

Después, se ejecuta nuestra función `menu();` por la cual podemos tomar 3 decisiones: Iniciar el juego; Leer las instrucciones del juego(mediante otra función `instrucciones();` que accede a otro fichero llamado `instrucciones.txt` del cual extrae las instrucciones con el objetivo de mostrarlas por pantalla); y Salir.
![](https://github.com/aigora/twE105_1920-estarbax/blob/master/images/Com_5.png)

La función `menú();` funciona mediante un bucle do-while, sólo se puede introducir un 1,2 o 3; si introduces algo diferente se repite la petición. Este bucle do-while, junto con un switch posterior para evaluar la decisión; están metidos dentro de un bucle while del cual sólo se puede salir si el usuario decide jugar(continúa el progrma) o salir(mediante la función `exit();` definida en `stdlib.h`).

Cuando el usuario decide jugar el programa pide al usuario que escriba su nombre, este nombre es el que luego se añadirá al fichero de clasificaciones junto con la puntuación que haya obtenido en el juego. Si se quiere jugar para mejorar la puntuación, bastará con que el usuario escriba el mismo nombre con el que jugó la sesión pasada, y si se supera la antigua puntuación, se actualizará en el fichero de las clasificaciones.


Además, se definen una serie de parámetros(argumento) necesarios para las posteriores llamadas de la función(`loop(...);`) que es la función principal del proyecto la cual se encarga de: movilidad de nuestro personaje, movilidad de los malos, comprobaciones( si estás muerto, si quedan frutas, si quedan malos), borrar la pantalla, imprimir por pantalla nuevamente el mapa(matriz) por el que vayamos...Todas estas funcionalidades las lleva a cabo a través de llamadas a otras funciones secundarias específicas para cada una de las tareas que acabamos de señalar. Como se puede intuir por el nombre, la función `loop(...);` es recursiva, es decir, cuando termina de ejecutarse se llama a ella misma otra vez, y así sucede ininterrumpidamente hasta que el usuario pulsa las tecla de pause 'q' (accediendo al menú que se explicó previamete) y selecciona 'Salir' o hasta que el usuario se pase el mapa o el juego o muera.

La llamada a la función `loop(...);` se realiza un total de 3 veces(una por cada mapa) y cada vez que se realiza es necesario que el argumento de la función sea distinto ya que ese argumento es el que va a determinar las posiciones iniciales de buenos y malos, el mapa que cargar, la dirección inicial de movimiento de nuestro personaje...

![](https://github.com/aigora/twE105_1920-estarbax/blob/master/images/Com_7.png)

Todas las llamadas a esta función se encuentran dentro de un bucle while el cual seguirá funcionando mientras el número de vidas sea distinto de 0 y mientras el usuario no se haya pasado los tres mapas.

![](https://github.com/aigora/twE105_1920-estarbax/blob/master/images/Com_6.png)
``
Dentro del bucle while se realizan una serie de funcionalidades: determinar las posiciones iniciales de nuestro personaje y de todos los malos, almacenar el número de veces que el usuario pulsa el teclado en la variable `teclazos`(ya que la función `loop(...);` está programada para devolver esta información);almacenar el número de frutas que le quedan a nuestro personaje por comerse en el mapa en el que se encuentra mediante las variables `contfruta1,contfruta2,contfruta3` (teniendo en cuenta de que si el usuario supera el primer mapa, el número de frutas que le quedarían por comerse sería 0);
comprobante del número de vidas(si es 0 se termina el bucle) y comprobante de si te has pasado o no el mapa con el propósito de avanzar de nivel(avanzar dentro del bucle while).


Dentro de la función `loop(...);`(cuya definición se encuentra en nuestra librería local) hay un switch que evalúa cuál de las 4 teclas direccionales hemos pulsado. Así se ve el caso en el que hemos pulsado la flecha de arriba(los otros tres casos son casi iguales, solo cambia la dirección en la que tenemos que cambiar las coordenadas):

![](https://github.com/aigora/twE105_1920-estarbax/blob/master/images/Com_8.png)

La imagen de arriba corresponde a la versión del proyecto con `conio.h`, ya que se incluye `kbhit();`(al final del while, `gecth();` está más abajo). En la versión sin `conio.h` se cambian los `while` dentro de cada caso del `switch` de `loop(...);` y además se elimina `kbiht(); y getch();`. Esto hace que el proyecto cambie de una manera importante, antes si el usuario pulsaba la tecla direccional derecha 1 vez, el personaje se movía ininterrumpidamente hasta que muriese, ganase o se encontrara con una pared; ahora sin la función `kbhit()` si el usuario pulsa 1 vez la 'd'(derecha), el personaje se mueve sólo una vez. Esto hace que la jugabilidad sea menos fluida como se anticipó antes.

Cabe destacar que el movimiento en el proyecto con `conio.h` se realiza con las teclas direccionales debido a la presencia de la función `getch();`. En la otra versión del proyecto, sin esa función no se pueden capturar las teclas direccionales y tuvimos que cambiar las teclas de movimiento: W,A,S,D(no importa si se teclean en mayúsculas o minúsculas).


Los bucles existentes dentro del switch terminan cuando se pulsa una nueva tecla gracias a la funcionalidad `!kbhit()`.Cuando se acaba el switch, llegamos a una sentencia `getch();` que sirve para registrar la tecla que se ha pulsado. Si no es alguna de las teclas direccionales o 'q'(menú de pause), la variable dir retoma su valor anterior almacenado al principio de `loop(...);` en `aux`, consecuentemente nuestro personaje proseguirá el camino con la dirección que llevaba en un comienzo. Después de `ultimo_comprobante(...);` la función `loop(...);` se vuelve a llamar a sí misma.

![](https://github.com/aigora/twE105_1920-estarbax/blob/master/images/Come_9.png)

## A continuación se van a explicar algunas funciones que están dentro de `loop(...);`:
### La función : `int cuadrante(emplazamiento pos);`
Esta función recibe en el argumento `emplazamiento pos` la posición de nuestro personaje dentro de la matriz. Si cortamos al mapa por los ejes centrales(vertical y horizontal) podemos diferenciar '**cuadrantes**' dentro del mapa(matriz). Con esta función sabremos en qué cuadrante se encuentran nuestro personaje.

![](https://github.com/aigora/twE105_1920-estarbax/blob/master/images/Com_10.png)

### La función : `void mueveMalos(emplazamiento vect[],char matriz[][ANC],int regist[],int z);`:
Se encarga del movimiento de los enemigos(#).Consiste en un bucle for que se repetirá un número de veces igual al número de enemigos que haya. Dentro del for se obtendrán direcciones que se irán almacenando en la variable dir por medio de la función `notan_aleatorio(z);` la cual recibe como argumento el cuadrante en el que se encuentra nuestro personaje y devuelve una dirección(1,2,3,4) dependiendo del cuadrante en el que nos encontremos para que los enemigos '**nos persigan**'. Dentro del bucle for de `void mueveMalos();` hay un switch que evalúa la dirección que está almacenada en `dir`, dependiendo de ésta, los enemigos se moverá a un lado u otro.**Es la función que reposiciona a los enemigos**.

![](https://github.com/aigora/twE105_1920-estarbax/blob/master/images/Com_11.png)

### La función : `void borrar();`:
Es una de las más importantes, ya que permite borrar la pantalla y así crear los 'fotogramas' del juego. Al principio esta función no estaba creada porque utilizábamos simplemente el comando `system("cls")`, que permite borrar la pantalla. El problema es que este tipo se comandos solo funcionan en Windows, entonces tuvimos que buscar otra manera de borrar la pantalla. Encontramos la solución en las secuencias de escape ANSI, que permiten controlar la posición del cursor, el color, y otras opciones en los terminales y emuladores de terminales. Tras informarnos debidamente sobre esta funcionalidad, descubrimos que Windows es el **único** sistema operativo en el que no funciona por defecto, habría que habilitarlas desde el propio ordenador. En consecuencia, ahora teníamos que buscar la forma de que el programa supiese si estábamos o no en Windows.

![](https://github.com/aigora/twE105_1920-estarbax/blob/master/images/Com_12.png)

[Uso de algnas secuencias de escape](https://www.youtube.com/watch?v=hGhlCY40jqI&t=90s)

El #ifdef es un comando del pre-procesador, y es una forma común de excluir o incluir partes del código fuente que se entrega finalmente al compilador, de manera condicional.

### La función : `void imprimirmatriz(char mat[][ANC]);`:
Sirve para mostrar por pantalla la matriz que le indiquemos en el argumento. Funciona mediante bucles for anidados.

![](https://github.com/aigora/twE105_1920-estarbax/blob/master/images/Com_13.png)

Este sería el resultado:
![](https://github.com/aigora/twE105_1920-estarbax/blob/master/images/Com_14.png)


### La función : `int comprobante(char matriz[][ANC],char com);`:
Tiene como argumento la matriz(mapa) en la que nos encontremos, y una variable de tipo char que es la que tendremos que evaluar. Esta función comprueba si la variable de tipo char que le hemos pasado en el argumento se encuentra en la matriz. Si esa variable existe como elemento de la matriz, la función devuelve 0, en caso contrario devuelve 1. El proceso de comprobación se realiza mediante bucles for anidados.

![](https://github.com/aigora/twE105_1920-estarbax/blob/master/images/Com_15.png)

Gracias a esta función el programa sabe si estamos muertos o si queda fruta por comernos, por lo tanto, gracias a esta función podemos ganar y perder.


Existen otras funciones que no son tan importantes como: `int strdown(int c);` que convierte las letras mayúsculas en minúsculas; `int ascii(char letra);` que devuelve el código ascii correspondiente a la variable letra de tipo char que le hemos pasado en el argumento; `int aleatorio(int q,int r);` que devuelve un número aleatorio(entero) entre la dos números que pongamos como argumento(lo consigue utilizando la librería `time.h` con funcionalidades como `rand();`); `int contador(char matriz[][ANC],char k);` que funciona parecido a la función comprobante, simplemente que en vez de determinar si un elemento existe dentro de una matriz, cuenta el número de veces que éste está presente; `void instrucciones();` que nos permite acceder a un fichero `instrucciones.txt` que contiene las instrucciones del juego, y las muestra por pantalla.

Esta es la función `void instrucciones();` : 


![](https://github.com/aigora/twE105_1920-estarbax/blob/master/images/Sin_2.png)


## Ahora explicaremos el método de recuento de puntos: 
-En el caso de no haber superado ningún mapa la puntuación obtenida solamente dependerá de las frutas comidas.

-En el caso de haber superado algún mapa la puntuación dependerá de las frutas comidas, de los mapas superados y de los movimientos empleados en total. A menos número de movimientos más puntuación, de ahí restar una cantidad proporcional al número de movimientos empleados. También, dependiendo del número de movimientos, comerse una fruta contará más o menos. 

![](https://github.com/aigora/twE105_1920-estarbax/blob/master/images/contador1.png)
![](https://github.com/aigora/twE105_1920-estarbax/blob/master/images/contador2.png)

## Explicación de cómo se guardan las puntuaciones en el fichero "Clasificacion.txt"
Abrimos el fichero en modo lectura primero, y hacemos que lea el número de líneas que hay en el fichero. A continuación ordenamos los datos leídos según la puntuación obtenida de cada jugador. Si el jugador actual usa un nombre que ya había sido usado previamente, no se añadirá ninguna línea al fichero, simplemente se cambiará la puntuación de dicho jugador en la clasificación si ha obtenido una mayor puntuación o se dejará la puntuación previa si la actual no ha sido mayor. En caso de ser un jugador que utiliza un nombre no usado previamente, se añadirá otra línea en el fichero y se añadirán los datos del jugador. 

![](https://github.com/aigora/twE105_1920-estarbax/blob/master/images/clasificacion1.png)
![](https://github.com/aigora/twE105_1920-estarbax/blob/master/images/clasificacion2.png)
![](https://github.com/aigora/twE105_1920-estarbax/blob/master/images/clasificacion3.png)










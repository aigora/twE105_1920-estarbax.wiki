![](https://github.com/aigora/twE105_1920-estarbax/blob/master/images/Com_9.png)# Bienvenidos a la wiki de el proyecto COMETELCOCO del grupo Estarbax.

Este proyecto contiene la recreación del popular juego del _**Comecocos**_, y además, algunas funcionalidades añadidas que hemos ido implementando y que se detallarán a lo largo de esta wiki. Asimismo, como explicaremos más adelante, hemos conseguido que el código que hemos desarrollado sea portable para todo sistema operativo, lo cual fue un gran reto desde el principio.

En este trabajo se han utilizado 5 librerías, 4 de ellas son librerías estándar de c(_stdio.h_; _string.h_; _stdlib.h_; _time.h_); y una quinta librería (**'Funciones.h'**) local la cual contiene las funciones que hemos creado específicamente para este proyecto.


Todas las funciones que hemos definido para este proyecto están en nuestra librería local, para generar esta librería se tuvieron que crear dos archivos: `Funciones.h  y  Funciones.c` (es importante que los dos se llamen del mismo modo).
Dentro de `Funciones.h` se encuntran todas las directivas de tipo include `#include <stdio.h>  #include <strlen.h> ...`;
también se pueden encontrar todas las estructuras de datos usadas en el proyecto;

![](https://github.com/aigora/twE105_1920-estarbax/blob/master/images/Com_1.png)

 y por último, los prototipos de todas las funciones que se han creado específicamente para el trabajo.

![](https://github.com/aigora/twE105_1920-estarbax/blob/master/images/Com_2.png)


Dentro de `Funciones.c` se encuentran las definiciones de cada una de las funciones cuyos prototipos hemos escrito en el `Funciones.h`; de hecho, lo primero que tenemos que hacer es escribir `#include "Funciones.h"` para que cuando se compile el proyecto se sepa que los prototipos de las funciones que estamos definiendo se encuentran dentro de ese fichero.






El código principal está almacenado en un archivo llamado **main.c**. Dentro de este archivo se encuentran las llamadas a las funciones principales (aquellas que no están metidas dentro de otras funciones) mediante nuestra librería local **'Funciones.h'**, y además todas las interacciones principales con los ficheros.
Dentro del **main.c**, lo primero que haremos será escribir `#include "Funciones.h"`; de esta forma podremos acceder a las funciones que ya están definidas en nuestra librería local, además de que ya no será necesario reescribir las estructuras u otras directivas de tipo include porque ya están dentro de la misma.

![](https://github.com/aigora/twE105_1920-estarbax/blob/master/images/Com_3.png)

### A continuación se dará una explicación del funcionamiento básico del programa:
Dentro de un fichero llamado `fichero.txt` se encuentran los tres mapas del proyecto; lo primero que hace el programa es acceder a ese fichero, leer su contenido(los tres mapas) y almacenar cada uno de los mapas en una matriz con las dimensiones apropiadas. 


 Hubiera sido más fácil utilizando la librería `conio.h` que declara varias funciones útiles para mejorar el rendimiento de la «entrada y salida por consola» desde un programa. Sería como si la consola se hubiera convertido en unos ejes cartesianos con el eje **y** invertido, ya que la posición superior izquierda de la consola hubiese sido el (1,1).De este modo habría sido muy fácil manipular las posiciones de la consola a nuestro antojo. Sin embargo esta librería no es estándar de c. Finalmente decidimos utilizar matrices porque nos pareció la manera más sencilla de emular un mapa cuyos elementos fueran fácilmente accesibles mediante coordenadas.

![](https://github.com/aigora/twE105_1920-estarbax/blob/master/images/Com_4.png)

Este bucle for se repite un total de 3 veces, una por cada mapa. Una vez que se hayan leído todos los mapas, cerramos el fichero con `fclose(pf);` siendo pf el puntero que apunta al fichero.

Después, se ejecuta nuestra función `menu();` por la cual podemos tomar 3 decisiones: Iniciar el juego; Leer las instrucciones del juego(mediante otra función `instrucciones();` que accede a otro fichero llamado `instrucciones.txt` del cual extrae las instrucciones con el objetivo de mostrarlas por pantalla); y Salir.
![](https://github.com/aigora/twE105_1920-estarbax/blob/master/images/Com_5.png)

La función `menú();` funciona mediante un bucle do-while, sólo se puede introducir un 1,2 o 3; si introduces algo diferente se repite la petición. Este bucle do-while, junto con un switch posterior para evaluar la decisión; están metidos dentro de un bucle while del cual sólo se puede salir si el usuario decide jugar(continúa el progrma) o salir(mediante la función `exit();` definida en `stdlib.h`).

Cuando el usuario decide jugar, se definen una serie de parámetros(argumento) necesarios para las posteriores llamadas de la función(`loop(...);`) que es la función principal del proyecto la cual se encarga de: movilidad de nuestro personaje, movilidad de los malos, comprobaciones( si estás muerto, si quedan frutas, si quedan malos), borrar la pantalla, imprimir por pantalla nuevamente el mapa(matriz) por el que vayamos...Todas estas funcionalidades las lleva a cabo a través de llamadas a otras funciones secundarias específicas para cada una de las tareas que acabamos de señalar. Como se puede intuir por el nombre, la función `loop(...);` es recursiva, es decir, cuando termina de ejecutarse se llama a ella misma otra vez, y así sucede ininterrumpidamente hasta que el usuario pulsa las tecla de pause 'q' (accediendo al menú que se explicó previamete) y selecciona 'Salir' o hasta que el usuario se pase el mapa o el juego o muera.

La llamada a la función `loop(...);` se realiza un total de 3 veces(una por cada mapa) y cada vez que se realiza es necesario que el argumento de la función sea distinto ya que ese argumento es el que va a determinar las posiciones iniciales de buenos y malos, el mapa que cargar, la dirección inicial de movimiento de nuestro personaje...

![](https://github.com/aigora/twE105_1920-estarbax/blob/master/images/Com_7.png)

Todas las llamadas a esta función se encuentran dentro de un bucle while el cual seguirá funcionando mientras el número de vidas sea distinto de 0 y mientras el usuario no se haya pasado los tres mapas.

![](https://github.com/aigora/twE105_1920-estarbax/blob/master/images/Com_6.png)

Dentro del bucle while se realizan una serie de funcionalidades: determinar las posiciones iniciales de nuestro personaje y de todos los malos, almacenar el número de veces que el usuario pulsa el teclado en la variable `teclazos`(ya que la función `loop(...);` está programada para devolver esta información);almacenar el número de frutas que le quedan a nuestro personaje por comerse en el mapa en el que se encuentra mediante las variables `contfruta1,contfruta2,contfruta3` (teniendo en cuenta de que si el usuario supera el primer mapa, el número de frutas que le quedarían por comerse sería 0);
comprobante del número de vidas(si es 0 se termina el bucle) y comprobante de si te has pasado o no el mapa con el propósito de avanzar de nivel(avanzar dentro del bucle while).


Dentro de la función `loop(...);`(cuya definición se encuentra en nuestra librería local) hay un switch que evalúa cuál de las 4 teclas direccionales hemos pulsado. Así se ve el caso en el que hemos pulsado la flecha de arriba(los otros tres casos son casi iguales, solo cambia la dirección en la que tenemos que cambiar las coordenadas):

![](https://github.com/aigora/twE105_1920-estarbax/blob/master/images/Com_8.png)

Los bucles existentes dentro del switch terminan cuando se pulsa una nueva tecla gracias a la funcionalidad `!kbhit()`.Cuando se acaba el switch, llegamos a una sentencia `getch();` que sirve para registrar la tecla que se ha pulsado. Si no es alguna de las teclas direccionales o q(menú de pause), la variable dir retoma su valor anterior almacenado al principio de `loop(...);` en `aux`, consecuentemente nuestro personaje proseguirá el camino con la dirección que llevaba desde un comienzo. Después `ultimo_comprobante(...);` la función `loop(...);` se vuelve a llamar a sí misma.

![](https://github.com/aigora/twE105_1920-estarbax/blob/master/images/Come_9.png)


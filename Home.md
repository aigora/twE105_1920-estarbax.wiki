# Bienvenidos a la wiki de el proyecto COMETELCOCO del grupo Estarbax.

Este proyecto contiene la recreación del popular juego del _**Comecocos**_, y además, algunas funcionalidades añadidas que hemos ido implementando y que se detallarán a lo largo de esta wiki. Asimismo, como explicaremos más adelante, hemos conseguido que el código que hemos desarrollado sea portable para todo sistema operativo, lo cual fue un gran reto desde el principio.

En este trabajo se han utilizado 5 librerías, 4 de ellas son librerías estándar de c(_stdio.h_; _string.h_; _stdlib.h_; _time.h_); y una quinta librería (**'Funciones.h'**) local la cual contiene las funciones que hemos creado específicamente para este proyecto.


Todas las funciones que hemos definido para este proyecto están en nuestra librería local, para generar esta librería se tuvieron que crear dos archivos: `Funciones.h  y  Funciones.c` (es importante que los dos se llamen del mismo modo).
Dentro de `Funciones.h` se encuntran todas las directivas de tipo include `#include <stdio.h>  #include <strlen.h> ...`;
también se peden encontrar todas las estructuras de datos usadas en el proyecto;

![](https://github.com/aigora/twE105_1920-estarbax/blob/master/images/Com_1.png)

 y por último, los prototipos de todas las funciones que se han creado específicamente para el trabajo.

![](https://github.com/aigora/twE105_1920-estarbax/blob/master/images/Com_2.png)

 Dentro del **main.c**, lo primero que haremos será escribir `#include "Funciones.h"`; de esta forma ya no será necesario reescribir las estructuras u otras directivas de tipo include porque ya están dentro de nuestra librería local.

![](https://github.com/aigora/twE105_1920-estarbax/blob/master/images/Com_3.png)



El código principal está almacenado en un archivo llamado **main.c**. Dentro de este archivo se encuentran las llamadas a las funciones principales (aquellas que no están metidas dentro de otras funciones) mediante nuestra librería local **'Funciones.h'**, y además todas las interacciones principales con los ficheros.








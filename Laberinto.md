##  Introducción.

El proyecto de laberinto, es un juego, realizado en lengua de programación C. Realizamos un menú de introducción, que nos pide el nombre  y las dificultades; el laberinto copta de 3 dificultades, Facil, Medio y Difícil, cada laberinto, esta formado por matrices, de diferentes tamaños, para la dificultad fácil de 10x10 , para la media 16x16 y la alta de 24x24. 

## Ejecución

Una ves ejecutado el Programa te sumerge en un menú, muy bonito por cierto. En el cual tienes que introducir el nombre y escoger la dificultad. como se muestra en la imagen.

![ Menu ](https://github.com/aigora/twE105_2122-desahuciados/blob/master/Menu.png)

El menu esta formado por estructuras, que guardan la información, asignándole a cada laberinto una difente.

Dependiendo de la dificultad escogida tenemos los laberintos: para la dificultad fácil, medio o difícil, tenemos los siguiente laberintos.

![# Laberinto 1](https://github.com/aigora/twE105_2122-desahuciados/blob/master/Laberinto%201.png)

![# Laberinto 2](https://github.com/aigora/twE105_2122-desahuciados/blob/master/Laberinto%202.png)
 
![# Laberinto 3](https://github.com/aigora/twE105_2122-desahuciados/blob/master/Laberinto%203.png)

## Funciones

 void imprimir_tablero(int matriz[][10],int fila,int columna);  

void partida(int tablero[][10],int coord_x,int coord_y); 

void puede_mover(int tablero[][10],int *fin,int*coord_x,int*coord_yl);
 
void refrescar_tablero(int tablero[][10],int coord_x,int coord_y);

void posicion(int tablero[][10],int coord_x,int coord_y);

La primera función es  _void imprimir_tablero(int matriz[][10],int fila,int columna);_ que consiste en una funcion tipo void que nos representa el
laberinto por pantalla,introduciendoles una matriz y sus dimensiones.
Mediante bucles a cada valor respectivo(0,1,2) le atribuye un caracter.
0--> Zonas por donde no puede ir.
1--> Camino.
2--> Posicion del final.

La función puede_mover es de tipo void y recibe como argumentos la matriz tablero, y varios punteros, dos de ellos  indican la posicion
del jugador (*coord_x y *coord_y) y por último *fin que indica cuando se acaba la partida.No solo indica si puede mover sino que hace los cambios en el tablero para el siguiente movimiento.

Dentro de la función lo primero que hace es comprobar si ha llegado a la salida. Para ello comprueba si el jugador esta en el camino del laberinto(mira si el caracter correspondiente esta asignado a la posicion del jugador,y si la posicion de x+1 e y+1 es 'f' ).
Si no ha llegado a la salida, recibe por teclado el movimiento(a,w,s,d,A,W,S,D) con un bucle do while.
Seguidamente en el caso de ;
### a-A_ Izquierda
Comprueba que la posicion sea la del jugador y a esa casilla de la un valor de ' ' y al puntero coord_x le resta uno para el siguiente movimiento. Seguidamente comprueba si donde ha movido es una casilla que no puede estar , le suma uno a coord_x para recuperar la posicion inicial.

###  d-D_ Derecha
Comprueba que la posicion sea la del jugador y a esa casilla de la un valor de ' ' y al puntero coord_x le sumo uno para el siguiente movimiento. Seguidamente comprueba si donde ha movido es una casilla que no puede estar , le resto uno a coord_x para recuperar la posicion inicial.
###  _w-W_ Arriba
Comprueba que la posicion sea la del jugador y a esa casilla de la un valor de ' ' y al puntero coord_y le resta uno para el siguiente movimiento. Seguidamente comprueba si donde ha movido es una casilla que no puede estar , le suma uno a coord_y para recuperar la posicion inicial.
###  s-S_ Abajo
Comprueba que la posicion sea la del jugador y a esa casilla de la un valor de ' ' y al puntero coord_y le suma uno para el siguiente movimiento. Seguidamente comprueba si donde ha movido es una casilla que no puede estar , le resta uno a coord_y para recuperar la posicion inicial.

La funcion refrescar_tablero recibe el tablero y coordenadas de x e y y llama a la funcion posicion.

La funcion posicion llama al tablero para que escriba el simbolo correspondiente al jugador.

La funcion partida consiste en un bucle do while que llama a las funciones imprimir_tablero,puede_mover,refrescar_tablero y no acaba hasta que el jugador (posicion) encuentra la salida.

Las funciones se han triplicado, un grupo para cada tamaño de matriz debido a no ser capaces de trabajar con matrices dinámicas.
 
## Estructuras
Definimos unas estructura para guardar el nombre de cada tablero con su respectiva dificultad y tambien el valor de coord_x y coord_y para poder utilizarlo posteriormente con puntero , y saber su posicion a la hora de comenzar el laberinto.

## Ficheros
Uso de ficheros.txt para guardar y escribir en el fichero DATOSJUGADORES.txt el nombre de cada participante del laberinto y que posteriormente se pueda leer los usuarios previos en una opción del menu.

##Librerias
Para seguir un orden y tener el codigo mas claro se han utilizado libreias para los prototipos de las funciones  (tipo.h) y la definición de las funciones(tipo.c) al igual que main (tipo.c).

## Conclusiones
Gran parte de los objetivos se han cumplido, consiguiendo así la creacion de un menu con distintas opciones como por ejemplo la dificultad de cada laberinto.En comparación a los objetivos, no se ha conseguido representar un laberinto con ayudas que no se vea por pantalla.
La investigación y tiempo dedicado al trabajo han pertimido al grupo ,la práctica y asimilación de los conceptos de la programación en c.

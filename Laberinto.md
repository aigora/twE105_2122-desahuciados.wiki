### Introducción.

El proyecto de laberinto, es un juego, realizado en lengua de programación C. Realizamos un menú de introducción, que nos pide el nombre y y las dificultades; el laberinto copta de 3 dificultades, Facil, Medio y Difícil, cada laberinto, esta formado por matrices, de diferentes tamaños, para la dificultad fácil de 10x10 , para la media 16x16 y la alta de 24x24. 

## Ejecución

Una ves ejecutado el Programa te sumerge en un menú, muy bonito por cierto. En el cual tienes que introducir el nombre y escoger la dificultad. como se muestra en la imagen.

![ Menu ](https://github.com/aigora/twE105_2122-desahuciados/blob/master/Menu.png)

El menu esta formado por estructuras, que guardan la información, asignándole a cada laberinto una difente.

Dependiendo de la dificultad escogida tenemos los laberintos: para la dificultad fácil, medio o difícil, tenemos los siguiente laberintos.


## Funciones
##  void imprimir_tablero(int matriz[][10],int fila,int columna); // Representa el tablero por pantalla
void partida(int tablero[][10],int coord_x,int coord_y); // Inicia la partida con un bucle hasta que llega al final
void puede_mover(int tablero[][10],int *fin,int*coord_x,int*coord_yl); //Recoge por teclado donde quiere mover el jugador y si puede mover o ha llegado al final
void refrescar_tablero(int tablero[][10],int coord_x,int coord_y);// Despues de cada movimiento refresca el tablero .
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
_a-A_ Izquierda
Comprueba que la posicion sea la del jugador y a esa casilla de la un valor de ' ' y al puntero coord_x le resta uno para el siguiente movimiento. Seguidamente comprueba si donde ha movido es una casilla que no puede estar , le suma uno a coord_x para recuperar la posicion inicial.

_d-D_ Derecha
Comprueba que la posicion sea la del jugador y a esa casilla de la un valor de ' ' y al puntero coord_x le sumo uno para el siguiente movimiento. Seguidamente comprueba si donde ha movido es una casilla que no puede estar , le resto uno a coord_x para recuperar la posicion inicial.
_w-W_ Arriba
Comprueba que la posicion sea la del jugador y a esa casilla de la un valor de ' ' y al puntero coord_y le resta uno para el siguiente movimiento. Seguidamente comprueba si donde ha movido es una casilla que no puede estar , le suma uno a coord_y para recuperar la posicion inicial.
_s-S_ Abajo
Comprueba que la posicion sea la del jugador y a esa casilla de la un valor de ' ' y al puntero coord_y le suma uno para el siguiente movimiento. Seguidamente comprueba si donde ha movido es una casilla que no puede estar , le resta uno a coord_y para recuperar la posicion inicial.

La funcion refrescar_tablero recibe el tablero y coordenadas de x e y y llama a la funcion posicion.
La funcion posicion llama al tablero para que escriba el simbolo correspondiente al jugador.
void partida(int tablero[][10],int coord_x,int coord_y);
La funcion partida consiste en un bucle do while que llama a las funciones imprimir_tablero,puede_mover,refrescar_tablero y no acaba hasta que el jugador (posicion) encuentra la salida.
 

![# Laberinto 1](https://github.com/aigora/twE105_2122-desahuciados/blob/master/Laberinto%201.png)

![# Laberinto 2](https://github.com/aigora/twE105_2122-desahuciados/blob/master/Laberinto%202.png)
 
![# Laberinto 3](https://github.com/aigora/twE105_2122-desahuciados/blob/master/Laberinto%203.png)
 

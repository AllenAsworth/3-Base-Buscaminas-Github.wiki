# Mejoras propuestas

## Comentario del método "calculoMinasAdjuntas"

Este método nos sirve para calcular el numero de minas que tiene alrededor una posición del tablero en concreto.

Para ello, he creado cinco variables de tipo entero, una que esta inicializada a 0 y que contará las minas que vaya encontrando cuando se recorre el perímetro de la casilla pasada por parámetros, y otras cuatro que servirán para que no busquen minas fuera del tablero poniéndole unos números máximos para cada variable.

<br></br>
## Explicación del funcionamiento del método

Nos recorremos el tablero entero para encontrar las minas necesarias para mostrar, si las partes vertical y horizontal son mayores o iguales que 0 y menores que lado_tablero, entonces comprobaran si en esa posición se encuentra una mina, si la hay, se sumará 1 a la variable que cuenta las minas. Una vez que ha acabado de recorrer el tablero, devolverá el numero de minas que tiene alrededor la casilla dada por parámetros. 
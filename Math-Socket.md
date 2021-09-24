# Descripción del problema
Math socket es un juego de mesa para dos jugadores simultáneos, la comunicación entre los dos jugadores deberá ser a través de sockets, donde un jugador será el servidor (el jugador que inicia la partida) y el otro el cliente (el jugador que se une a la partida). El juego consiste en un tablero de 4x4, dentro de dicho tablero existirán tres tipos diferentes de casillas: casilla reto, casilla túnel y casilla trampa, ganará el jugador que llegue primero al final del tablero. Cada una de las casillas tendrá una función particular:

## Casilla Reto
Este tipo de casillas son las más comunes en el tablero, y la idea es poder ponerle un reto matemático al otro jugador. Si el otro jugador falla la respuesta, él se devuelve una casilla o una posición; pero si acierta la respuesta, mantendrá su posición actual. Los retos consisten en resolver operaciones matemáticas algebraicas simples, que involucren sumas, restas, multiplicación y división de únicamente con dos operandos enteros, el cual ambos son de forma aleatoria en un rango de 1 hasta 50.

## Casilla Túnel 
Esta casilla permite avanzar al jugador una determinada cantidad de casillas hacia adelante en el tablero. La cantidad de casillas a avanzar será aleatoria, pero estará en un rango de 1 a 3. Esto significa que no se puede avanzar menos de una casilla y más de tres.

## Casilla Trampa
Esta casilla funciona igual que la casilla de túnel, pero en lugar de avanzar hacia adelante, esta retrocede ciertas posiciones.

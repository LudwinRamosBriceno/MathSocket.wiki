# Introducción
Math socket es un juego de mesa para dos jugadores simultáneos, la comunicación entre los dos jugadores deberá ser a través de sockets, donde un jugador será el servidor (el jugador que inicia la partida) y el otro el cliente (el jugador que se une a la partida). El juego consiste en un tablero de 4x4, dentro de dicho tablero existirán tres tipos diferentes de casillas: casilla reto, casilla túnel y casilla trampa. Cada una de las casillas tendrá una función particular:

## Casilla Reto
Este tipo de casillas son las más comunes en el tablero, y la idea es poder ponerle un reto matemático al otro jugador. Si el otro jugador falla la respuesta, él se devuelve una casilla o una posición; pero si acierta la respuesta, mantendrá su posición actual.

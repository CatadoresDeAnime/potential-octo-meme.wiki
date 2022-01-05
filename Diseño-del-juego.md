# Juego
![](https://i.ibb.co/0D94QRd/626e87afbaf6d954356f83bbb29d4ba8.png)

El juego consiste de un tablero de N x N dividido en 4 secciones, una seccion para cada jugador.

- Jugador Azul
- Jugador Verde
- Jugador Amarillo
- Jugadir Rojo

En el centro de cada sección esta el Rey de cada jugador con una flecha girando alrededor de el. La flecha lanzará las piezas cada que el jugador baje alguna al tablero. Gana el jugador que sobreviva, o el que tenga más casillas con vida al terminar el temporizador **GAME_TIME**.

### Destruir una casilla

Para destruir una casilla tienes que bajar toda la vida de esa casilla. Al destruir una cantidad de casillas **KILLS_TUMBADAS** obtienes una mejora. Las casillas tienen una vida igual a **HP_MAX**.

### Tablero
Las casillas fronteras son casillas que tiene al menos un color distinto adyacente.

### Mano
El jugador puede tener piezas en su mano, a lo más, una pieza de cada tipo. En la mano habrá una posición especial, la *pieza activa* que será la pieza que reciba los efectos del dado. Para obtener piezas en tu mano debes obtener *tomar pieza* en el dado.

### Piezas
Hay una pieza por cada pieza del ajedrez. Cada pieza en mano tiene una cantidad asignada. El jugador puede bajar las piezas de su mano al tablero en cualquier momento. El jugador puede cambiar la *pieza activa* en cualquier momento. Cada pieza tiene un efecto diferente cuando se baja al tablero:

|Pieza|Efecto|
|-|-|
|**Peon**|Realiza daño a las casillas enemigas|
|**Torre**|Aumenta la defensa de las casillas del jugador que se encuentran en la frontera|
|**Alfil**|Cura la vida de las casillas que se encuentran en la frontera|
|**Caballo**|Realiza daño a casillas enemigas en un area de dos casillas de radio|
|**Reina**|Realiza el mayor daño en un area de 3 casillas de radio, ignora la defensa de las casillas|

### Ruleta
La ruleta estará disponible para tirarse al iniciar el juego y cada **ROULETTE_DELAY** segundos después de la última tirada. La ruleta cuenta con los siguientes estados

|Cara|Efecto|
|-|-|
|**x2**|Multiplica por dos la cantidad de la pieza activa|
|**Tomar pieza**|Añade una pieza aleatoria a la mano del jugador (si ya tiene todas las piezas en su mano se sustituye por +100)|
|**+10%**|Suma un porcentaje de diez a la cantidad de la pieza activa|
|**-10%**|Resta un porcentaje de diez a la cantidad de la pieza activa|
|**Efecto random**|Aplica un efecto random al jugador (aumentar la velocidad de la pieza, aumentar la velocidad de giro, etc...)|
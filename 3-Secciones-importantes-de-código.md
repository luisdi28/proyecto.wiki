## Movimiento del Avatar:

El movimiento del jugador fue posible de realizar gracias a los “.binds”, los cuales están encargados de unir o relacionar las líneas de código escritas en el programa durante la ejecución del mismo, por ejemplo: mover el cursor usando el mouse, “clickear” los botones con el mouse o las teclas del teclado, entre otros. Los “binds” trabajan con 2 parámetros; Evento, el cual es usado para definir eventos los cuales van a estar ligados a la función manual ( o sea, controlada por el usuario) y la manipulación , la cual describe el evento que ocurrirá usando los elementos del evento, los cuales son llamados en la función.  En desarrollo de este proyecto, se les asignó esta característica a las teclas “a”, ”w”, ”s” y ”d”, moviendo la “a” la nave hacia la izquierda, la “w” la avatar hacia arriba, la “s” hacia abajo y la “d” a la derecha. En la figura 1, se muestra es cuando se define el enunciado que hará que detecten las teclas asignadas para el movimiento del avatar y en la figura 2, se muestra como se define la función que permite el movimiento del avatar y se sigue la sintaxis previamente mencionada.

![bind](https://user-images.githubusercontent.com/85205345/122628845-ea902b80-d075-11eb-8023-659126c8bee8.png)

Figura 1

![](https://user-images.githubusercontent.com/85205345/122628873-1dd2ba80-d076-11eb-981b-f26c2ae7ed2b.jpg)

Figura 2


## Movimiento de los cohetes (enemigos):

En el caso del movimiento de los cohetes (en nuestro caso figuras geométricas), se estableció una función “Animación”, en la cual se establecen los valores de unas variables, junto con los movimientos de cada enemigo individualmente. Anteriormente fueron cargadas las imágenes de estos, del mismo modo se trabaja con las coordenadas y se incorporan los movimientos aleatorios estipulados para el desarrollo del juego. Finalmente se incorpora el tiempo de espera para realizar dicha acción y con los “.move”, los elementos ejecutan lo que se les solicita en dicha función. Dicha acción se establece en la figura 3, la cual muestra solo el ejemplo de un movimiento, pero para todas se establece con los mismos criterios.

![](https://user-images.githubusercontent.com/85205345/122628871-190e0680-d076-11eb-961d-0d413c5c7d6a.jpg)

Figura 3

## Función Quicksort: 

La función Quicksort fue capaz de completar y ayudar a realizar el ordenamiento de los mejores 7 puntajes. En primera instancia, se creó un documento “.txt”, el cual guarda los puntajes. Mientras que la función “división” lo que hace es recibir el nombre del usuario, seguido de un guion, más la puntuación obtenida; lo que ejecuta esta función, es que parte la lista en 2 a partir del guion, obteniendo está el nombre y puntaje, pero tomamos solo el valor numérico, pero este está en un “string”, por lo tanto, se transforma de “string” a “int” y se ejecuta la función Quicksort, la cual toma como pivote el elemento 0 de la lista recibida y los ordena de manera descendiente. Finalmente, terminado el ordenamiento, cambia los datos en el documento “txt” y se muestran de manera correcta y ordenada en la Pantalla Ganadores. Todo lo anteriormente mencionado, se muestra en la figura 4.

![](https://user-images.githubusercontent.com/85205345/122628870-16131600-d076-11eb-86d6-d0c73fc0ee11.jpg)

Figura 4 




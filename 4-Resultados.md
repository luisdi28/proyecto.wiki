En la figura 5, se muestra la “Ventana de inicio”, la cual fue diseñada con la ayuda de canvas y labels. Se muestra el título del juego, una bienvenida, una instrucción que le indica al jugador que escriba su nombre, el lugar para realizar dicha acción y una pequeña frase alusiva al tema. Más abajo se encuentran unos botones de radio, en los cuales el jugador puede seleccionar el nivel que desee jugar (puede seleccionar niveles desde el 1 al 3, siendo el 1 un nivel fácil, el nivel 2 uno intermedio y el nivel 3 uno difícil) y finalmente un botón “Empezar”, el cual a partir de comandos funciona; este envía al jugador al nivel previamente seleccionado. También se muestra otro botón llamado “Pantalla About”, el cual permite acceder al usuario a dicha pantalla y en esta se le muestra un botón para regresar a la pantalla inicial. Solo con presionar el botón (sin haber escrito su nombre) se accede a la Pantalla About y hay un último botón llamado “Pantalla Ganadores”, el cual permite al jugador visualizar los mejores 7 puntajes con el nombre del respectivo jugador y el puntaje alcanzado.

![](https://user-images.githubusercontent.com/85205345/122628878-22976e80-d076-11eb-8d34-20bb8f70ed76.jpg) 
 
Figura 5 

En la Pantalla “About”, se le da la oportunidad al usuario de conocer el país en el que se produjo el juego, la universidad a la que asisten los desarrolladores de este, la carrera a la que pertenecen, el curso respectivo, al año de producción, el número de grupo del curso, al igual que el profesor que lo imparte, se muestra los estudiantes/autores del juego, unas instrucciones para el usuario y un botón el cual le permite al mismo, volver a la pantalla de inicio. Todo esto fue posible gracias al uso de canvas, comandos y para el apartado que contiene toda la información se utilizó la función de Tkinter llamada “Message”, la cual permite enseñar campos multilíneas de texto, lo cual nos permite simplificar el código, poniendo todo en una misma línea, sin tener que insertar canvas, las cuales hubieran llevado más trabajo al igual que hubieran sobrecargado el código. En la figura 6 se enseña todo lo anteriormente mencionado.

![](https://user-images.githubusercontent.com/85205345/122628875-1f03e780-d076-11eb-8a64-c9e1bb77ff13.jpg)
 
Figura 6 

A Continuación, una vez que el usuario inserto su nombre y selecciona el nivel (se da  por sentado que escoge el nivel 1),  se muestra una pantalla como la que se ve en la figura 7, la cual contiene un fondo estático alusivo al tema escogido durante el desarrollo del juego, se escucha una melodía la cual hace el juego más interactivo, el tiempo (el cual empieza a correr a partir de que el usuario ingresa a la pantalla), las vidas que posee el jugador (teniendo este 3), el puntaje que lleva (ganando un punto por cada segundo que sobrevive, en este nivel en específico), el nombre insertado en la ventana anterior y un botón ”Regresar”, el cual permite al usuario volver a la ventana de inicio. Del mismo modo se muestra el avatar del jugador (siendo este el cuadrado celeste), el cual se mueve con las teclas anteriormente mencionadas (“a”,” s”,” w” y “d”), junto con los enemigos (siendo estos las otras 3 figuras que se mueven aleatoriamente y rebotan por toda la pantalla). Cada vez que una figura impacta al usuario, se produce un sonido y le resta un punto de vida al mismo. Si el jugador es capaz de sobrevivir 1 minuto, se muestra un canvas el cual contiene un botón “Siguiente”, el cual le permite a el jugador avanzar al nivel 2, pero si pierde las 3 vidas antes del tiempo establecido, se le muestra un mensaje que dice:” Game Over” y un botón “Regresar”, el cual permite al jugador volver a la pantalla de inicio. El desarrollo de este nivel fue gracias al uso de canvas, binds, globales y funciones.

![](https://user-images.githubusercontent.com/85205345/122628879-24613200-d076-11eb-9d3b-73a89297b122.jpg)
 
Figura 7 

Si el jugador logra sobrevivir el minuto sin perder las 3 vidas, avanza a la pantalla del nivel 2, a través del botón “Siguiente”. En este nivel, como se muestra en la figura 8, la temática es la misma, pero se realizan cambios en el fondo estático de la pantalla, se le vuelven a dar las 3 vidas al jugador (en caso de que haya perdido alguna), el tiempo vuelve a empezar en 0, el puntaje se acumula (empezando este a sumar, a partir de 60 puesto que, en el nivel anterior se ganaba un punto por segundo) y se oye una melodía diferente, la cual hace el juego más interactivo. En este nivel el jugador empieza a ganar tres puntos por segundo y al igual que en el anterior, se le permite a partir del botón “Regresar”, volver a la pantalla de inicio. Del mismo modo los enemigos aumentan, siendo en el nivel anterior 3 y en el nivel actual 5, dándole esto más dificultad al juego, de la misma manera que, si logra sobrevivir otro minuto sin perder las 3 vidas, se le vuelve a mostrar el botón para pasar al siguiente nivel, de lo contrario se le mostrará el mensaje “Game Over”, junto con el botón para volver a la ventana de inicio.

![](https://user-images.githubusercontent.com/85205345/122628876-20351480-d076-11eb-98bb-19ae57142e8b.jpg)
 
Figura 8 

Luego, del mismo modo, si el jugador sobrevive un minuto sin perder todas las vidas, con el botón como el que se muestra en la figura 9, es capaz de avanzar a la pantalla del nivel 3. También, como se aprecia en la figura 10, en el nivel 3 muestra otro fondo estático alusivo al tema, se escucha una melodía diferente, la cual hace el juego más interactivo, también se muestra el tiempo (empezando este de nuevo en 0), el nombre del jugador, las vidas de este (siendo de nuevo reiniciadas a 3), del mismo modo que al ser el nivel más difícil, posee un total de 7 enemigos; los puntos se acumulan, sumando estos 60 del primer nivel más 180 del segundo, dando como resultado 240. En este nivel se es capaz de lograr 300 puntos ya que, el jugador gana 5 puntos por cada segundo que sobrevive; si el jugador logra sobrevivir el minuto, conservando más de una vida, es capaz de hacer un total de 540 puntos, siendo esta la puntuación máxima. Finalmente, si el jugador pierde las 3 vidas antes de que acabe el minuto, se le muestra el mensaje “Game Over” como se visualiza en la figura 11, al igual que un botón para regresar a la pantalla principal, de lo contrario, se muestra un botón para avanzar a la pantalla inicial, donde hay un botón “Pantalla Ganadores”, el cual como se mencionó anteriormente, le permite ver los mejores 7 puntajes.

![](https://user-images.githubusercontent.com/85205345/122628881-25925f00-d076-11eb-9103-c427df27b947.jpg)

Figura 9 

![](https://user-images.githubusercontent.com/85205345/122628877-21664180-d076-11eb-8cd0-38981eea993e.jpg)

Figura 10 

![](https://user-images.githubusercontent.com/85205345/122628872-1b706080-d076-11eb-8a6a-367ac3e77488.jpg)

Figura 11 

También, si el jugador pierde las 3 vidas en algún nivel o logra completar el juego por completo, en la pantalla de inicio, se le muestra un botón llamado “Pantalla de Ganadores”, el cual le permite acceder a una ventana, que contiene un fondo estático el cual le da una mejor estética al juego, unos labels con texto y luego se muestran las mejores 7 puntuaciones (de mayor a menor), las cuales muestran el nombre con el cual el jugador se registró y la puntuación obtenida a lo largo de los niveles. La representación de esto se muestra en la figura 12.

![](https://user-images.githubusercontent.com/85205345/122628884-27f4b900-d076-11eb-8a66-9febba59c373.jpg)

Figura 12 

Finalmente, ya sea en la pantalla para avanzar al siguiente nivel o en la pantalla que se muestra cuando el jugador pierde las 3 vidas, se muestra un canvas en la esquina como el que se muestra en la Figura 13, el cual le indica al jugador si supero los mejores 7 puntajes y si es así, la posición en la cual se encuentra.

![](https://user-images.githubusercontent.com/85205345/122662178-2f879100-d14e-11eb-8ccc-2bcda676983b.png)

Figura 13


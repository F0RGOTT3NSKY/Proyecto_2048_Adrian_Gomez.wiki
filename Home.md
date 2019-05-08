Welcome to the Proyecto_2048_Adrian_Gomez wiki!

**Descripción del problema:**

El problema trata de crear una versión modificada del juego 2048 en el que se pueda escoger la base numérica que se muestra en pantalla, que tenga un login para guardar el score en un Leaderboard y tenga un máximo de 5 min de juego, el juego deberá comportarse de manera idéntica al juego en este enlace: http://2048game.com/es/

**Historias de Usuario:**
El usuario deberá iniciar el programa presionando `F5`, luego se deberá ingresar el Nickname que puede ser cualquier nombre que el usuario desee, después debe ingresar el tipo de sistema numérico con las opciones (`1`) Decimal (`2`) Binario (`3`) Octal (`4`) Hexadecimal. Luego, se le pedirá ingresar una dirección (`w`, `a`, `s`, `d`) y presionar ENTER para que la acción se ejecute y repetir esta última hasta que logre completar el juego o pierda.


**Descripción detallada de los algoritmos desarrollados:**

-	**Función Main ():**
Esta función tiene opciones principales, cuando es un usuario nuevo y cuando quieres jugar con el mismo usuario al volver a comenzar el juego, además esta función es la encargada de empezar el juego y en esta función se dan las instrucciones de los controles para jugar.

-	**Función Juego ():**
Esta función verifica primero que todo si no se puede seguir jugando, si es el caso contrario entonces verifica cual es la tecla de dirección que escogió el usuario y llama a la función de dirección correspondiente, luego llama a la función Random para generar números, y luego imprime la información en pantalla con la función `ResMatriz()`.

-	**Función Random ():**
Esta función es la encargada de generar números en la matriz después de un movimiento. Esta función tiene la probabilidad del 90% de generar un 2 y un 10% de generar un 4.

-	**Función ResMatriz ():**
Esta función es la encargada de actualizar el Leaderboard y además de imprimir en pantalla la información actual del juego, los datos que se muestran son:
Leaderboard: se muestran los dos mejores usuarios que han jugado hasta el momento guardando los datos en archivos txt.
Información actual del usuario: se muestra el nombre del usuario actual, su score y el score mas alto de todos los usuarios.
Matriz: se muestra una tabla que representa a la matriz 4x4 del juego con los números actualizados.

-	**Función Arriba ():**
Esta función realiza el movimiento de los números hacia arriba, su funcionamiento es el siguiente: primero sube los números hasta el máximo que se pueda con la función `Aux_Arriba ()`, luego suma los números iguales hacia arriba con la función `Aux_Suma_Arriba ()`, y finalmente vuelve a subir los números lo máximo que se pueda con la función `Aux_Arriba ()`.
-	**Función Abajo ():**
Esta función realiza el movimiento de los números hacia abajo, su funcionamiento es el siguiente: primero baja los números hasta el máximo que se pueda con la función `Aux_Abajo ()`, luego suma los números iguales hacia abajo con la función `Aux_Suma_Abajo ()`, y finalmente vuelve a bajar los números lo máximo que se pueda con la función `Aux_Abajo ()`.

-	**Función Izquierda ():**
Esta función realiza el movimiento de los números hacia la izquierda, su funcionamiento es el siguiente: primero mueve hacia la izquierda los números hasta el máximo que se pueda con la función `Aux_Izquierda ()`, luego suma los números iguales hacia la izquierda con la función `Aux_Suma_Izquierda ()`, y finalmente vuelve a mover hacia la izquierda los números lo máximo que se pueda con la función `Aux_Izquierda ()`.

-	**Función Derecha ():**
Esta función realiza el movimiento de los números hacia la derecha, su funcionamiento es el siguiente: primero mueve hacia la derecha los números hasta el máximo que se pueda con la función `Aux_Derecha ()`, luego suma los números iguales hacia la derecha con la función `Aux_Suma_Derecha ()`, y finalmente vuelve a mover hacia la derecha los números lo máximo que se pueda con la función `Aux_Derecha ()`.

-	**Función juego_GameExit ():**
Esta función hace una búsqueda en la matriz del juego para verificar que se puedan hacer movimientos, si no hay movimientos posibles significa que perdiste el juego, además esta función verifica que si existe un `2048` en la matriz ganas el juego.

-	**Función Tabla_conv ():**
Esta función según la Dificultad o Base numérica escogida da como resultado un numero que se mostrara en pantalla.

-	**Función convHex ():**
Esta función realiza una conversión de un numero decimal a un número hexadecimal.

-	**Función convOct ():**
Esta función realiza una conversión de un numero decimal a un número octal.

-	**Función convBin ():**
Esta Función realiza una conversión de un numero decimal a un número binario.

**Problemas encontrados en forma de Bugs:**

-	No se pudo implementar la función con el limite de tiempo ya que hacía que el programa se pegara y ni siquiera funcionara, así que fue eliminada.
-	No se pudo implementar interfaz gráfica al juego.
-	A la hora de escoger el modo numérico si se pone un valor distinto a `1`,`2`,`3`,`4` el juego tendrá un error y no se podrá hacer las conversiones y se mostrara en pantalla la tabla con "None" en cada posición de la matriz.
-	Cuando aparece la opción de jugar de nuevo si se pone un valor distinto a `1`,`2` habrá un bug de la recursión y no se podrá continuar jugando.


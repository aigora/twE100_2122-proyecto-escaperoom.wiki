# ¡¡BIENVENIDO AL SCAPE ROOM!!
![logo](https://user-images.githubusercontent.com/80200748/170071099-f6b863b9-854f-492b-9a32-3ed01a874c18.png)

## **Descripción de la aplicación.**
El SCAPE ROOM es un juego de preguntas, en donde el jugador elige la dificultad en la cual quiera jugar, ya sea fácil, media o difícil y se le muestran unas preguntas diferentes dependiendo de la dificultad. Para obtener la victoria el jugador tiene que superar la nota establecida y una vez acabe puede elegir otra dificultad más complicada o en el caso de querer abandonar el juego finalizarlo.

## **Objetivo.**
Superar la puntuación límite de la dificultad establecida.

## **Funcionamiento.**
**1. Diagrama de flujo**

Aquí se muestra el diagrama de flujo que representa el funcionamiento del programa realizado.

![Captura de pantalla 2022-07-04 100023](https://user-images.githubusercontent.com/80200748/177109639-3ad2ddb3-fe17-49e7-97f2-0048b01e5f6b.png)

**2. Introducción**

Al abrir el programa aparece un mensaje de bienvenida.

![Captura de pantalla 2022-05-24 193404](https://user-images.githubusercontent.com/80200748/170097524-e95a1042-d3bc-4a79-893c-1b9faa6abc58.png)

**3. Menú**

El menú presenta 4 opciones:

1. Usuario ya registrado: Iniciar sesión si previamente el usuario ha sido registrado (A los tres intentos fallidos se vuelve al menú).
2. Registrar un nuevo usuario: Registra un nuevo usuario, pidiendo un nombre de usuario y una contraseña.
3. Borrar usuario: Se borra un usuario, pidiendo nombre de usuario y contraseña.
4. Salir del programa: El programa se cierra.

La función menu imprime estas cuatro opciones y permite escoger cual de ellas se desea ejecutar. La siguiente imagen muestra como se ve el menú.

![Captura de pantalla 2022-05-24 181835](https://user-images.githubusercontent.com/80200748/170084232-4f677915-9843-46e5-9950-5632fd6d8d83.png)

Para esto se ha utilizado la funcion `void Menu_Inicial ()` que hace que se impriman todas esas opciones, además de utilizar la función `void Hora()` para que en cada parte del codigo te aparezca la fecha y hora del día que estas jugando.

Una vez se inicia sesión aparece un mensaje diciendo que el juego ya ha empezado.

![Captura de pantalla 2022-05-24 182928](https://user-images.githubusercontent.com/80200748/170086373-778292dc-9f71-40b0-b520-01977311c9c0.png)

**4. Menú Juego**

Al entrar al juego se presentan 4 opciones:

1. Dificultad baja: El juego empieza con la dificultad baja.
2. Dificultad media: El juego empieza con la dificultad media.
3. Dificultad alta: El juego empieza con la dificultad alta.
4. Volver al menú principal: En caso de no querer jugar, se puede volver al menú principal.

La función menu de elección de dificultad imprime estas cuatro opciones y permite escoger cual de ellas se desea ejecutar. La siguiente imagen muestra como se ve el menú de elección de dificultad.

![Captura de pantalla 2022-05-24 184053](https://user-images.githubusercontent.com/80200748/170088218-e2c20c74-0285-4d9c-9295-cf31b237a68f.png)

**5. Jugabilidad**

Escojas las dificultad que escojas, la forma de jugar al juego es la misma. Esto se hace con un vector `char preguntas1[][100]` en donde se ponen todas las preguntas y las respuestas con otro vector `char opciones1[][100]` y así para cada dificultad, en total tres veces.

![Captura de pantalla 2022-05-24 185644](https://user-images.githubusercontent.com/80200748/170091114-c7b02b03-e758-4b4e-8855-feb02c62c57b.png)

Primero te sale un mensaje diciendo que dificultad has elegido y previamente te sale una pregunta con 4 opciones, tecleas la letra correspondiente a la respuesta que creas correcta y te dice si esta bien o mal, y a continuación sale otra pregunta y así hasta que se acaben. Una vez acabado el examen te dice si tu puntuación es apta para aprobar o para repetir el examen, como se muestra en la siguiente imagen.

![Captura de pantalla 2022-05-24 190212](https://user-images.githubusercontent.com/80200748/170091934-729ec152-4dcd-4930-8c89-e2609e9cc62c.png)

Conviene aclarar que cada respuesta incorrecta es equivalente a una respuesta correcta.





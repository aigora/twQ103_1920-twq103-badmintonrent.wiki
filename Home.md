Welcome to the twQ103_1920-twq103-badmintonrent wiki!

•	Objetivos iniciales y contenido del trabajo: 

	El objetivo principal es el de crear un programa para que cualquier vecino de una comunidad (previa identificación) pueda reservar las pistas de Badminton de su comunidad.

	Poder cambiar la reserva en caso de no poder ir.

	Visualizar que pistas están disponibles y cuales no antes de saber cuál reservar.

	Poder saber que pista tiene reservada cualquiera de tus vecinos.

	Recaudar fondos para la comunidad a través de fomentar el deporte.


•	Guía Tutorial de Utilización del programa:


	Lo primero al acceder al programa, nos mostrará diferentes opciones que podemos elegir en función de nuestras necesidades:
1.	Reservar Pista: Con esta función podremos reservar una pista de cualquiera de las que está disponible, previamente debemos de introducir el piso en el que residimos para que se sepa de quién es la reserva
2.	Ver Planificación: En esta opción se podrá ver los horarios de las dos pistas que hay y cuáles de esos horarios están disponibles para ser reservados y cuáles no.
3.	Cambiar Reserva: En esta opción se podrá cambiar una pista que ya tengamos reservado por otra. (También te debes de identificar antes)
4.	Ver Reservas: En esta opción te salen todas las reservas que hay hechas en el momento y que vecinos lo han reservado tanto en pista 1 como en pista 2 y en qué horario.
5.	Saldo cuenta de bádminton: Podemos acceder al bote de dinero que va aumentando cada vez que se reserva una pista con dos euros más.
6.	Info: Nos mostrará diferente información sobre la aplicación y reservas, además de las nuevas normativas referentes al COVID-19.
7.	Salir: Nos permite salir de la aplicación.


•	Ficheros Utilizados:

	Hemos utilizado dentro del programa dos ficheros:

1.	Fichero Pistas: Este fichero está hecho para ver la disponibilidad de las dos pistas en cada una de las horas a lo largo del día. 
2.	Fichero Vecinos: Este fichero está hecho para saber que pisos con su letra y con su número hay en la comunidad. Este fichero se relacionará con el anterior para que cuando se quiera reservar una pista, se sepa de que vecino se trata.

•	Funcionalidades Implementadas diferentes o secundarias a las opciones principales que te da el menú:


	Hemos creado una función para que si metes una hora fuera del horario de 9:00-20:00 (Es hasta las 21:00, pero solo cuenta la hora de inicio), te salga un mensaje como que no es correcta esa hora y que la debes de introducir de nuevo.  

![](https://github.com/aigora/twQ103_1920-twq103-badmintonrent/blob/master/PistaHoraIncorrecta.jpeg)


	También hemos implementado el que debas identificarte para que así se sepa de quien es la reserva antes de hacerla. 

	Si queremos reservar una pista y resulta que ya está reservada, el programa nos dirá que no está disponible y nos lleva al menú de nuevo 

![](https://github.com/aigora/twQ103_1920-twq103-badmintonrent/blob/master/PistaNoDisponible.jpeg)

	En cuanto al cambio de reserva hemos creado una función que te permite, saber si la reserva que quieres cambiar, la habías reservado previamente o no, en caso negativo, no te dejará cambiarla, solo si la has reservado antes te dejará cambiarla. 

![](https://github.com/aigora/twQ103_1920-twq103-badmintonrent/blob/master/ReservaCompletada.jpeg)

	Podemos identificar si el piso de un vecino introducido se corresponde o no con los pisos que hay en nuestra comunidad. En concreto nuestra comunidad tiene 4 plantas y 3 tipos de letra: A, B y C. Si introdujésemos cuando nos pidan la identificación, que somos del piso 5C o 2D te diría el programa que ese vecino no existe. 

![](https://github.com/aigora/twQ103_1920-twq103-badmintonrent/blob/master/VecinoErroneo.jpeg)

	Cuando nos pidan que pista queremos escoger, entre 1 y 2, cualquier cosa que escribamos diferente a esos dos números, no será correcta y deberá ponerse de nuevo. 

![](https://github.com/aigora/twQ103_1920-twq103-badmintonrent/blob/master/NumeroDePistaIncorrecto.jpeg)


Para ver conceptos mas concretos sobre el programa tenemos dentro del código comentarios específicos sobre cada una de las cosas que vamos haciendo.

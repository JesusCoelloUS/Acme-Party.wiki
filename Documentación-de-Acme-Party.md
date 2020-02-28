<h1><u>Descripción</u></h1>
<strong>Acme-Party</strong> es un sistema para organizar fiestas. Podrás registrarte como usuario y organizar o unirte a fiestas, además de subir tus propios locales en propiedad. Proporcionará información de las fiestas organizadas (precio, requisitos, fecha, aforo) y su local. Habrá sistema de mensajería, valoraciones, comentarios, elegir pago con tarjeta o efectivo, etc.

<h1><u>Perfiles</u></h1>
<strong>No registrado</strong>: ver información de las fiestas y locales; registrarse como propietario o cliente.<br>
<strong>Propietario</strong>: subir locales en propiedad para ofrecerlos para organizar fiestas. Gestionar solicitudes de fiesta.<br>
<strong>Cliente</strong>: solicitar locales, organizar y unirse a fiestas, valorar, comentar.<br>
<strong>Administrador</strong>: gestionar solicitudes de locales de propietarios; generar dashboard con estadísticas.<br>

<h1><u>Entidades</u></h1>
<strong>Usuario</strong>: habrá tres tipos de usuario registrado, aunque los no registrados también podrán usar el sistema pero de forma limitada. Los registrados son: administrador, propietario y cliente. Para cada uno el sistema registrará: nombre, apellidos, email, teléfono y foto de perfil. Los clientes podrán también registrar sus fiestas favoritas.<br><br>
<strong>Local</strong>: podrán registrarlos en el sistema los propietarios. Un administrador debe decidir si es apto para ofertarse o no. El sistema recogerá la siguiente información: dirección, aforo, condiciones, una colección de imágenes y la decisión del administrador. Una vez haya sido aceptado, será publicado y ofertado para fiestas.<br><br>
<strong>Fiesta</strong>: podrán organizarlas y unirse a ellas los usuarios registrados como Cliente. Para registrar una fiesta el usuario deberá realizar una solicitud al propietario del local seleccionado para poder realizarla. El sistema recogerá la siguiente información: descripción, precio, fecha, horario, número de asistentes, una colección de imágenes y requisitos para poder asistir, además de los datos del local donde se organiza y la decisión de su propietario. Una vez haya sido aceptada la solicitud los clientes podrán empezar a unirse.<br><br>
<strong>Solicitud</strong>: las realizarán los clientes que quieran organizar una fiesta al propietario del local en cuestión, y éste la gestionará. Debe contener un mensaje con las intenciones del cliente y la fiesta a organizar.<br><br>
<strong>Mensaje</strong>: los usuarios registrados podrán intercambiar mensajes entre ellos. De los mensajes se guardará: el asunto, cuerpo, fecha, remitente y receptor.<br><br>
<strong>Comentario</strong>: los clientes podrán comentar los locales que hayan alquilado o las fiestas a las que hayan asistido. De los comentarios se guardará: el cuerpo, la fecha y el cliente.<br><br>
<strong>Valoración</strong>: los clientes podrán valorar de 0 a 5 los locales que hayan alquilado o las fiestas a las que hayan asistido. De las valoraciones se guardará: el valor, un comentario opcional y el cliente.<br><br>

<h1><u>Historias de usuario</u></h1>

<table>
<tr>
<th align="center">ID</th>
<th align="center">Asunto</th>
</tr>
<tr>
<td align="center">1</td>
<td align="center">Consultar locales y fiestas</td>
</tr>
<tr><th colspan="2" align="center">Como</td></tr>
<tr><td colspan="2" align="center">Usuario no registrado</td></tr>
<tr><th colspan="2" align="center">Para</th></tr>
<tr><td colspan="2" align="center">Poder consultar las fiestas y locales de la aplicación</td></tr>
<tr><th colspan="2" align="center">Quiero</th></tr>
<tr><td colspan="2" align="center">Poder listar las fiestas y locales de Acme-Party</td></tr>
</table>

<table>
<tr>
<th align="center">ID</th>
<th align="center">Asunto</th>
</tr>
<tr>
<td align="center">2</td>
<td align="center">Enviar mensajes a otros usuarios</td>
</tr>
<tr><th colspan="2" align="center">Como</td></tr>
<tr><td colspan="2" align="center">Usuario registrado</td></tr>
<tr><th colspan="2" align="center">Para</th></tr>
<tr><td colspan="2" align="center">poder comunicarme conotro usuario</td></tr>
<tr><th colspan="2" align="center">Quiero</th></tr>
<tr><td colspan="2" align="center">Poder enviar mensajes a otros usuarios registrados en la aplicación Acme-Party</td></tr>
</table>

<table>
<tr>
<th align="center">ID</th>
<th align="center">Asunto</th>
</tr>
<tr>
<td align="center">4</td>
<td align="center">Registrar local</td>
</tr>
<tr><th colspan="2" align="center">Como</td></tr>
<tr><td colspan="2" align="center">Propietario</td></tr>
<tr><th colspan="2" align="center">Para</th></tr>
<tr><td colspan="2" align="center">Poder ofertar locales para fiestas</td></tr>
<tr><th colspan="2" align="center">Quiero</th></tr>
<tr><td colspan="2" align="center">Poder registrar locales en Acme-Party</td></tr>
</table>

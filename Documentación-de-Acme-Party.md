<h1><u>Descripción</u></h1>
<strong>Acme-Party</strong> es un sistema para organizar fiestas. Podrás registrarte como usuario y organizar o unirte a fiestas, además de subir tus propios locales en propiedad. Proporcionará información de las fiestas organizadas (precio, requisitos, fecha, aforo) y su local. Habrá sistema de mensajería, valoraciones, comentarios, elegir pago con tarjeta o efectivo, etc.

<h1><u>Perfiles</u></h1>
<strong>No registrado:</strong> ver información de las fiestas y locales; registrarse como propietario o cliente.<br>
<strong>Propietario:</strong> subir locales en propiedad para ofrecerlos para organizar fiestas. Gestionar solicitudes de fiesta.<br>
<strong>Cliente:</strong> solicitar locales, organizar y unirse a fiestas, valorar, comentar.<br>
<strong>Administrador:</strong> gestionar solicitudes de locales de propietarios; generar dashboard con estadísticas.<br>

<h1><u>Entidades</u></h1>
<strong>Usuario</strong> : habrá tres tipos de usuario registrado, aunque los no registrados también podrán usar el sistema pero de forma limitada. Los registrados son: administrador, propietario y cliente. Para cada uno el sistema registrará: nombre, apellidos, email, teléfono y foto de perfil. Los clientes podrán también registrar sus fiestas favoritas.<br><br>
<strong>Local</strong> : podrán registrarlos en el sistema los propietarios. Un administrador debe decidir si es apto para ofertarse o no. El sistema recogerá la siguiente información: dirección, aforo, condiciones, una colección de imágenes y la decisión del administrador. Una vez haya sido aceptado, será publicado y ofertado para fiestas.<br><br>
<strong>Fiesta</strong> : podrán organizarlas y unirse a ellas los usuarios registrados como Cliente. Para registrar una fiesta el usuario deberá realizar una solicitud al propietario del local seleccionado para poder realizarla. El sistema recogerá la siguiente información: descripción, precio, fecha, horario, número de asistentes, una colección de imágenes y requisitos para poder asistir, además de los datos del local donde se organiza y la decisión de su propietario. Una vez haya sido aceptada la solicitud los clientes podrán empezar a unirse.<br><br>
<strong>Solicitud</strong> : las realizarán los clientes que quieran organizar una fiesta al propietario del local en cuestión, y éste la gestionará. Debe contener un mensaje con las intenciones del cliente y la fiesta a organizar.<br><br>
<strong>Mensaje</strong> : los usuarios registrados podrán intercambiar mensajes entre ellos. De los mensajes se guardará: el asunto, cuerpo, fecha, remitente y receptor.<br><br>
<strong>Comentario</strong> : los clientes podrán comentar los locales que hayan alquilado o las fiestas a las que hayan asistido. De los comentarios se guardará: el cuerpo, la fecha y el cliente.<br><br>
<strong>Valoración</strong> : los clientes podrán valorar de 0 a 5 los locales que hayan alquilado o las fiestas a las que hayan asistido. De las valoraciones se guardará: el valor, un comentario opcional y el cliente.<br><br>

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

**Escenario positivo:** como usuario no registrado accedo a la lista de fiestas o locales y el sistema los muestra.<br>
**Escenario negativo:** como usuario no registrado accedo a la lista de fiestas o locales y el sistema me muestra un panic porque no puede acceder a las colecciones.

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
<tr><td colspan="2" align="center">Poder comunicarme conotro usuario</td></tr>
<tr><th colspan="2" align="center">Quiero</th></tr>
<tr><td colspan="2" align="center">Poder enviar mensajes a otros usuarios registrados en la aplicación Acme-Party</td></tr>
</table>

**Escenario positivo:** como usuario registrado accedo al formulario de envío de mensajes, lo envío y el sistema lo registra correctamente.<br>
**Escenario negativo:** como usuario registrado accedo al formulario de envío de mensajes, lo envío y el sistema me muestra un panic ya que no encuentra al usuario al que se lo quiero enviar.

<table>
<tr>
<th align="center">ID</th>
<th align="center">Asunto</th>
</tr>
<tr>
<td align="center">3</td>
<td align="center">Leer mensajes</td>
</tr>
<tr><th colspan="2" align="center">Como</td></tr>
<tr><td colspan="2" align="center">Usuario registrado</td></tr>
<tr><th colspan="2" align="center">Para</th></tr>
<tr><td colspan="2" align="center">Poder estar en contacto con otros usuarios</td></tr>
<tr><th colspan="2" align="center">Quiero</th></tr>
<tr><td colspan="2" align="center">Poder leer mis mensajes tanto recibidos como enviados</td></tr>
</table>

**Escenario positivo:** como usuario registrado entro a mi bandeja de entrada y el sistema me muestra los mensajes, separados en recibidos y enviados.<br>
**Escenario negativo:** como usuario registrado entro a mi bandeja de entrada y el sistema me muestra un panic porque no puede acceder a las colecciones.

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

**Escenario positivo:** registro el local en el sistema y su estado se establece en PENDIENTE, a la espera de que el administrador gestione la solicitud.<br>
**Escenario negativo:** registro el local en el sistema y su estado se establece en RECHAZADO, sin que el administrador haya decidido nada.

<table>
<tr>
<th align="center">ID</th>
<th align="center">Asunto</th>
</tr>
<tr>
<td align="center">5</td>
<td align="center">Aceptar o rechazar fiestas</td>
</tr>
<tr><th colspan="2" align="center">Como</td></tr>
<tr><td colspan="2" align="center">Propietario</td></tr>
<tr><th colspan="2" align="center">Para</th></tr>
<tr><td colspan="2" align="center">Para decidir sobre mis locales</td></tr>
<tr><th colspan="2" align="center">Quiero</th></tr>
<tr><td colspan="2" align="center">Poder aceptar o rechazar solicitudes de clientes para usar mis locales para fiestas</td></tr>
</table>

**Escenario positivo:** el sistema me muestra las solicitudes hechas a mis locales, elijo una y al darle a ACEPTAR el estado de la solicitud pasa a ACEPTADA.<br>
**Escenario negativo:** el sistema me muestra las solicitudes, elijo una y al darle a ACEPTAR el estado de la solicitud no cambia.

<table>
<tr>
<th align="center">ID</th>
<th align="center">Asunto</th>
</tr>
<tr>
<td align="center">6</td>
<td align="center">Comentar local</td>
</tr>
<tr><th colspan="2" align="center">Como</td></tr>
<tr><td colspan="2" align="center">Cliente</td></tr>
<tr><th colspan="2" align="center">Para</th></tr>
<tr><td colspan="2" align="center">Poder escribir una opinión respecto a un local</td></tr>
<tr><th colspan="2" align="center">Quiero</th></tr>
<tr><td colspan="2" align="center">Poder realizar comentarios sobre locales en Acme-Party</td></tr>
</table>

**Escenario positivo:** como cliente entro a la sección de locales visitados y publico un comentario de cualquiera de dichos locales.<br>
**Escenario negativo:** como cliente entro a la sección de locales visitados, y no aparece un local que he visitado y del que me gustaría dejar un comentario.

<table>
<tr>
<th align="center">ID</th>
<th align="center">Asunto</th>
</tr>
<tr>
<td align="center">7</td>
<td align="center">Comentar fiesta</td>
</tr>
<tr><th colspan="2" align="center">Como</td></tr>
<tr><td colspan="2" align="center">Cliente</td></tr>
<tr><th colspan="2" align="center">Para</th></tr>
<tr><td colspan="2" align="center">Poder escribir una opinión respecto a una fiesta</td></tr>
<tr><th colspan="2" align="center">Quiero</th></tr>
<tr><td colspan="2" align="center">Poder realizar comentarios sobre fiestas en Acme-Party</td></tr>
</table>

**Escenario positivo:** como cliente entro a la sección de fiestas que asistiré  y publico un comentario de cualquiera de dichas fiestas.<br>
**Escenario negativo:** como cliente entro a la sección de fiestas que asistiré, escribo un comentario de una de ellas, y al publicarlo, se recibe un error inesperado.

<table>
<tr>
<th align="center">ID</th>
<th align="center">Asunto</th>
</tr>
<tr>
<td align="center">8</td>
<td align="center">Valorar Local</td>
</tr>
<tr><th colspan="2" align="center">Como</td></tr>
<tr><td colspan="2" align="center">Cliente</td></tr>
<tr><th colspan="2" align="center">Para</th></tr>
<tr><td colspan="2" align="center">Poder ver las valoraciones de otros clientes sobre un local</td></tr>
<tr><th colspan="2" align="center">Quiero</th></tr>
<tr><td colspan="2" align="center">Poder valorar los locales que en los que he estado</td></tr>
</table>

**Escenario positivo:** como cliente entro a la sección de locales visitados y añado una valoración al local.<br>
**Escenario negativo:** como cliente entro a la sección de locales asistidos y al añadir una valoración al local no se refleja en el sistema

<table>
<tr>
<th align="center">ID</th>
<th align="center">Asunto</th>
</tr>
<tr>
<td align="center">9</td>
<td align="center">Valorar fiesta</td>
</tr>
<tr><th colspan="2" align="center">Como</td></tr>
<tr><td colspan="2" align="center">Cliente</td></tr>
<tr><th colspan="2" align="center">Para</th></tr>
<tr><td colspan="2" align="center">Poder ver las valoraciones de otros clientes sobre una fiesta</td></tr>
<tr><th colspan="2" align="center">Quiero</th></tr>
<tr><td colspan="2" align="center">Poder valorar los locales a las que he asistido</td></tr>
</table>

**Escenario positivo:** como cliente entro a la sección de fiestas asistidas y añado una valoración a la fiesta.<br>
**Escenario negativo:** como cliente entro a la sección de fiestas asistidas y al añadir una valoración a la fiesta no se refleja en el sistema.

<table>
<tr>
<th align="center">ID</th>
<th align="center">Asunto</th>
</tr>
<tr>
<td align="center">10</td>
<td align="center">Solicitar local</td>
</tr>
<tr><th colspan="2" align="center">Como</td></tr>
<tr><td colspan="2" align="center">Cliente</td></tr>
<tr><th colspan="2" align="center">Para</th></tr>
<tr><td colspan="2" align="center">Poder organizar una fiesta</td></tr>
<tr><th colspan="2" align="center">Quiero</th></tr>
<tr><td colspan="2" align="center">Poder solicitar un local para organizar una fiesta en él</td></tr>
</table>

**Escenario positivo:** registro la solicitud en el sistema y su estado se establece en PENDIENTE, a la espera de que el propietario gestione la solicitud.<br>
**Escenario negativo:** registro la solicitud en el sistema y su estado se establece en RECHAZADO, sin que el propietario haya decidido nada

<table>
<tr>
<th align="center">ID</th>
<th align="center">Asunto</th>
</tr>
<tr>
<td align="center">11</td>
<td align="center">Editar fiesta</td>
</tr>
<tr><th colspan="2" align="center">Como</td></tr>
<tr><td colspan="2" align="center">Cliente</td></tr>
<tr><th colspan="2" align="center">Para</th></tr>
<tr><td colspan="2" align="center">Poder gestionar correctamente mis fiestas</td></tr>
<tr><th colspan="2" align="center">Quiero</th></tr>
<tr><td colspan="2" align="center">Poder editar sus datos en cualquier momento</td></tr>
</table>

**Escenario positivo:** elijo una fiesta, modifico su capacidad de asistentes y el cambio se realiza correctamente.<br>
**Escenario negativo:** elijo una fiesta, modifico su capacidad de asistentes y el sistema me muestra un panic con el mensaje Duplicate key entry.

<table>
<tr>
<th align="center">ID</th>
<th align="center">Asunto</th>
</tr>
<tr>
<td align="center">12</td>
<td align="center">Unirse a fiestas</td>
</tr>
<tr><th colspan="2" align="center">Como</td></tr>
<tr><td colspan="2" align="center">Cliente</td></tr>
<tr><th colspan="2" align="center">Para</th></tr>
<tr><td colspan="2" align="center">Registrarme en ellas y poder asistir.</td></tr>
<tr><th colspan="2" align="center">Quiero</th></tr>
<tr><td colspan="2" align="center">Poder unirme a las fiestas que haya en el sistema</td></tr>
</table>

**Escenario positivo:** como cliente loggeado, ver un listado de fiestas disponibles y rellenar un formulario para poder asistir a alguna y que el anfitrión de la fiesta pueda aceptarme.<br>
**Escenario negativo:** no ver ninguna fiesta, no poder seleccionarla, no poder rellenar el formulario de invitación.

<table>
<tr>
<th align="center">ID</th>
<th align="center">Asunto</th>
</tr>
<tr>
<td align="center">13</td>
<td align="center">Aceptar o rechazar personas a mi fiesta.</td>
</tr>
<tr><th colspan="2" align="center">Como</td></tr>
<tr><td colspan="2" align="center">Cliente</td></tr>
<tr><th colspan="2" align="center">Para</th></tr>
<tr><td colspan="2" align="center">Poder aceptar o rechazar estas invitaciones</td></tr>
<tr><th colspan="2" align="center">Quiero</th></tr>
<tr><td colspan="2" align="center">Poder ver todas las peticiones de invitación a la fiesta que he organizado
</td></tr>
</table>

**Escenario positivo:** como cliente loggeado, ver las fiestas que he organizado y las peticiones de invitación de otros usuarios y poder aceptarlas o denegarlas.<br>
**Escenario negativo:** no ver el listado de fiestas organizadas, ninguna petición de invitación, 
error al aceptarlas o rechazarlas.

<table>
<tr>
<th align="center">ID</th>
<th align="center">Asunto</th>
</tr>
<tr>
<td align="center">14</td>
<td align="center">Aceptar o rechazar locales</td>
</tr>
<tr><th colspan="2" align="center">Como</td></tr>
<tr><td colspan="2" align="center">Administrador</td></tr>
<tr><th colspan="2" align="center">Para</th></tr>
<tr><td colspan="2" align="center">Poder controlar los locales del sistema</td></tr>
<tr><th colspan="2" align="center">Quiero</th></tr>
<tr><td colspan="2" align="center">Poder aceptar o rechazar solicitudes de registro de locales de propietarios</td></tr>
</table>

**Escenario positivo:** como administrador loggeado, ver un listado de peticiones de alta de locales, ver toda la info relacionada con el local y el usuario que solicita el alta, aceptar o rechazar el local.<br>
**Escenario negativo:** no ver el listado de peticiones de nuevos locales, error al aceptar o rechazar alguna petición.

<table>
<tr>
<th align="center">ID</th>
<th align="center">Asunto</th>
</tr>
<tr>
<td align="center">15</td>
<td align="center">Dashboard</td>
</tr>
<tr><th colspan="2" align="center">Como</td></tr>
<tr><td colspan="2" align="center">Administrador</td></tr>
<tr><th colspan="2" align="center">Para</th></tr>
<tr><td colspan="2" align="center">Tener una información generalizada del sistema</td></tr>
<tr><th colspan="2" align="center">Quiero</th></tr>
<tr><td colspan="2" align="center">Poder desplegar un dashboard con estadísticas del sistema</td></tr>
</table>

**Escenario positivo:** como administrador loggeado, ver una serie de datos correctos sobre el sistema.<br>
**Escenario negativo:** no poder ver ningún dato, o datos incorrectos.

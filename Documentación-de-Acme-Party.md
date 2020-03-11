<h1><u>Descripción</u></h1>
<strong>Acme-Party</strong> es un sistema para organizar fiestas. Podrás registrarte como usuario y organizar o unirte a fiestas, además de subir tus propios locales en propiedad. Proporcionará información de las fiestas organizadas (precio, requisitos, fecha, aforo) y su local. Habrá sistema de anuncios, mensajería, valoraciones, comentarios, elegir pago con tarjeta o efectivo, etc.

<h1><u>Perfiles</u></h1>
<strong>No registrado:</strong> ver información de las fiestas y locales; registrarse como propietario o cliente.<br>
<strong>Propietario:</strong> subir locales en propiedad para ofrecerlos para organizar fiestas. Gestionar solicitudes de fiesta.<br>
<strong>Cliente:</strong> solicitar locales, organizar y unirse a fiestas, valorar, comentar.<br>
<strong>Administrador:</strong> gestionar solicitudes de locales de propietarios; generar dashboard con estadísticas.<br>
<strong>Patrocinador:</strong> proporcionar anuncios a locales y empresas para aumentar beneficios.<br>

<h1><u>Entidades</u></h1>
<strong>Usuario</strong> : habrá cuatro tipos de usuario registrado, aunque los no registrados también podrán usar el sistema pero de forma limitada. Los registrados son: administrador, propietario, cliente y patrocinador. Para cada uno el sistema registrará: nombre, apellidos, email, teléfono y foto de perfil. De los clientes también se debe guardar una descripción de sus gustos. De los patrocinadores se debe guardar una descripción de su experiencia.<br><br>
<strong>Local</strong> : lo pueden registrar los propietarios para organizar fiestas en ellos y un administrador debe aceptarlos o rechazarlos. El sistema debe registrar: su dirección, capacidad, condiciones, imagen, la decisión del administrador (podrá ser pendiente, aceptado o rechazado) y su propietario.<br><br>
<strong>Fiesta</strong> : la pueden organizar los clientes en los locales de los propietarios y estos deben aceptarlas o rechazarlas. El sistema debe registrar: su nombre, descripción, requisitos, precio, fecha de inicio, fecha de fin, número de asistentes, imagen y la decisión del propietario (podrá ser pendiente, aceptada o rechazada)..<br><br>
<strong>Solicitud de asistencia</strong> : la harán los clientes que quieran asistir a una fiesta, y el cliente que haya organizado la fiesta decidirá si pueden asistir o no. El sistema registrará: la fiesta, el cliente que quiere asistir y la decisión (podrá ser pendiente, aceptada o rechazada).<br><br>
<strong>Mensaje</strong> : los usuarios registrados podrán intercambiar mensajes entre ellos. De los mensajes se guardará: el asunto, cuerpo, fecha, remitente y receptor.<br><br>
<strong>Comentario</strong> : los clientes podrán comentar los locales que hayan alquilado o las fiestas a las que hayan asistido. De los comentarios se guardará: el cuerpo, la fecha y el cliente.<br><br>
<strong>Valoración</strong> : los clientes podrán valorar de 0 a 5 los locales que hayan alquilado o las fiestas a las que hayan asistido. De las valoraciones se guardará: el valor, un comentario opcional y el cliente.<br><br>
<strong>Anuncio</strong> : los podrán registrar los patrocinadores para fiestas o locales, y los clientes o propietarios deberán aceptarlos o rechazarlos. El sistema debe registrar: una imagen, un porcentaje que indique el beneficio a recibir por los ingresos de la fiesta/local, el patrocinador, la fiesta o local y la decisión del cliente o propietario (podrá ser pendiente, aceptado o rechazado).<br><br>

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
<tr><td colspan="2" align="center">Cualquier usuario</td></tr>
<tr><th colspan="2" align="center">Para</th></tr>
<tr><td colspan="2" align="center">Poder consultar las fiestas y locales de la aplicación</td></tr>
<tr><th colspan="2" align="center">Quiero</th></tr>
<tr><td colspan="2" align="center">Poder listar y ver los detalles de los locales y fiestas aceptados</td></tr>
</table>

**Escenario positivo:** como cualquier usuario accedo a la lista de fiestas o locales y el sistema los muestra.<br>
**Escenario negativo:** como cualquier usuario accedo a la lista de fiestas o locales y el sistema me muestra un panic porque no puede acceder a las colecciones.

<table>
<tr>
<th align="center">ID</th>
<th align="center">Asunto</th>
</tr>
<tr>
<td align="center">2</td>
<td align="center">Buscar locales y fiestas por dirección y nombre</td>
</tr>
<tr><th colspan="2" align="center">Como</td></tr>
<tr><td colspan="2" align="center">Cualquier usuario</td></tr>
<tr><th colspan="2" align="center">Para</th></tr>
<tr><td colspan="2" align="center">Poder acceder mejor a locales y fiestas</td></tr>
<tr><th colspan="2" align="center">Quiero</th></tr>
<tr><td colspan="2" align="center">Poder poder buscar locales y fiestas aceptados mediante un buscador introduciendo la dirección o nombre respectivamente</td></tr>
</table>

**Escenario positivo:** como cualquier usuario accedo al buscador, introduzco una calle y el sistema devuelve los locales que se encuentran en esa calle.<br>
**Escenario negativo:** como cualquier usuario accedo al buscador, introduzco una calle y el sistema devuelve locales que no se encuentran en esa calle.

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
<td align="center">Enviar mensajes</td>
</tr>
<tr><th colspan="2" align="center">Como</td></tr>
<tr><td colspan="2" align="center">Usuario registrado</td></tr>
<tr><th colspan="2" align="center">Para</th></tr>
<tr><td colspan="2" align="center">Poder estar en contacto con otros usuarios</td></tr>
<tr><th colspan="2" align="center">Quiero</th></tr>
<tr><td colspan="2" align="center">Poder enviar mensajes a otros usuarios registrados</td></tr>
</table>

**Escenario positivo:** como usuario registrado relleno el formulario de mensaje, lo envío y se registra correctamente.<br>
**Escenario negativo:** como usuario registrado relleno el formulario de mensaje, lo envío y el sistema me muestra un panic porque no encuentra el usuario indicado.

<table>
<tr>
<th align="center">ID</th>
<th align="center">Asunto</th>
</tr>
<tr>
<td align="center">5</td>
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
<td align="center">6</td>
<td align="center">Consultar mis locales</td>
</tr>
<tr><th colspan="2" align="center">Como</td></tr>
<tr><td colspan="2" align="center">Propietario</td></tr>
<tr><th colspan="2" align="center">Para</th></tr>
<tr><td colspan="2" align="center">Poder tener un buen control de mis locales</td></tr>
<tr><th colspan="2" align="center">Quiero</th></tr>
<tr><td colspan="2" align="center">Poder listar y ver los detalles de mis locales</td></tr>
</table>

**Escenario positivo:** como propietario accedo a mi lista de locales y el sistema los muestra.<br>
**Escenario negativo:** como propietario accedo a mi lista de locales y el sistema me muestra un panic porque no puede acceder a la colección.

<table>
<tr>
<th align="center">ID</th>
<th align="center">Asunto</th>
</tr>
<tr>
<td align="center">7</td>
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
<td align="center">8</td>
<td align="center">Solicitar local</td>
</tr>
<tr><th colspan="2" align="center">Como</td></tr>
<tr><td colspan="2" align="center">Cliente</td></tr>
<tr><th colspan="2" align="center">Para</th></tr>
<tr><td colspan="2" align="center">Poder organizar una fiesta</td></tr>
<tr><th colspan="2" align="center">Quiero</th></tr>
<tr><td colspan="2" align="center">Poder solicitar un local para organizar una fiesta en él</td></tr>
</table>

**Escenario positivo:** registro la fiesta en el sistema y su estado se establece en PENDIENTE, a la espera de que el propietario gestione la decision.<br>
**Escenario negativo:** registro la fiesta en el sistema y su estado se establece en RECHAZADA, sin que el propietario haya decidido nada

<table>
<tr>
<th align="center">ID</th>
<th align="center">Asunto</th>
</tr>
<tr>
<td align="center">9</td>
<td align="center">Consultar las fiestas que organizo</td>
</tr>
<tr><th colspan="2" align="center">Como</td></tr>
<tr><td colspan="2" align="center">Cliente</td></tr>
<tr><th colspan="2" align="center">Para</th></tr>
<tr><td colspan="2" align="center">Poder tener un buen control de mis fiestas organizadas</td></tr>
<tr><th colspan="2" align="center">Quiero</th></tr>
<tr><td colspan="2" align="center">Poder listar y ver los detalles de mis fiestas organizadas</td></tr>
</table>

**Escenario positivo:** como cliente accedo a mi lista de fiestas organizadas y el sistema las muestra.<br>
**Escenario negativo:** como cliente accedo a mi lista de fiestas organizadas y el sistema me muestra un panic porque no puede acceder a las colecciones.

<table>
<tr>
<th align="center">ID</th>
<th align="center">Asunto</th>
</tr>
<tr>
<td align="center">10</td>
<td align="center">Editar fiesta</td>
</tr>
<tr><th colspan="2" align="center">Como</td></tr>
<tr><td colspan="2" align="center">Cliente</td></tr>
<tr><th colspan="2" align="center">Para</th></tr>
<tr><td colspan="2" align="center">Poder gestionar correctamente mis fiestas</td></tr>
<tr><th colspan="2" align="center">Quiero</th></tr>
<tr><td colspan="2" align="center">Poder editar sus datos mientras no se haya realizado ya</td></tr>
</table>

**Escenario positivo:** elijo una fiesta, modifico su capacidad de asistentes y el cambio se realiza correctamente.<br>
**Escenario negativo:** elijo una fiesta, modifico su capacidad de asistentes y el sistema me muestra un panic con el mensaje Duplicate key entry.

<table>
<tr>
<th align="center">ID</th>
<th align="center">Asunto</th>
</tr>
<tr>
<td align="center">11</td>
<td align="center">Unirse a fiestas</td>
</tr>
<tr><th colspan="2" align="center">Como</td></tr>
<tr><td colspan="2" align="center">Cliente</td></tr>
<tr><th colspan="2" align="center">Para</th></tr>
<tr><td colspan="2" align="center">Poder ir a fiestas.</td></tr>
<tr><th colspan="2" align="center">Quiero</th></tr>
<tr><td colspan="2" align="center">Poder unirme a las fiestas aceptadas que haya en el sistema</td></tr>
</table>

**Escenario positivo:** como cliente, ver un listado de fiestas disponibles y rellenar un formulario para poder asistir a alguna y que el anfitrión de la fiesta pueda aceptarme.<br>
**Escenario negativo:** no ver ninguna fiesta, no poder seleccionarla.

<table>
<tr>
<th align="center">ID</th>
<th align="center">Asunto</th>
</tr>
<tr>
<td align="center">12</td>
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

**Escenario positivo:** como cliente, ver las fiestas que he organizado y las peticiones de invitación de otros usuarios y poder aceptarlas o denegarlas.<br>
**Escenario negativo:** no ver el listado de fiestas organizadas, ninguna petición de invitación, 
error al aceptarlas o rechazarlas.

<table>
<tr>
<th align="center">ID</th>
<th align="center">Asunto</th>
</tr>
<tr>
<td align="center">13</td>
<td align="center">Consultar las fiestas a las que he asistido o asistiré</td>
</tr>
<tr><th colspan="2" align="center">Como</td></tr>
<tr><td colspan="2" align="center">Cliente</td></tr>
<tr><th colspan="2" align="center">Para</th></tr>
<tr><td colspan="2" align="center">Poder tener un buen control de las fiestas a las que he asistido o asistiré</td></tr>
<tr><th colspan="2" align="center">Quiero</th></tr>
<tr><td colspan="2" align="center">Poder listar y ver los detalles de las fiestas a las que he asistido o asistiré</td></tr>
</table>

**Escenario positivo:** como cliente accedo a mi lista de fiestas y el sistema las muestra.<br>
**Escenario negativo:** como cliente accedo a mi lista de fiestas y el sistema me muestra un panic porque no puede acceder a la colección.

<table>
<tr>
<th align="center">ID</th>
<th align="center">Asunto</th>
</tr>
<tr>
<td align="center">14</td>
<td align="center">Comentar local o fiesta</td>
</tr>
<tr><th colspan="2" align="center">Como</td></tr>
<tr><td colspan="2" align="center">Cliente</td></tr>
<tr><th colspan="2" align="center">Para</th></tr>
<tr><td colspan="2" align="center">Poder expresar mi opinión respecto a un local o fiesta</td></tr>
<tr><th colspan="2" align="center">Quiero</th></tr>
<tr><td colspan="2" align="center">Poder realizar comentarios sobre locales y fiestas</td></tr>
</table>

**Escenario positivo:** como cliente entro a la sección de locales visitados y publico un comentario de cualquiera de dichos locales.<br>
**Escenario negativo:** como cliente entro a la sección de locales visitados, y no aparece un local que he visitado y del que me gustaría dejar un comentario.

<table>
<tr>
<th align="center">ID</th>
<th align="center">Asunto</th>
</tr>
<tr>
<td align="center">15</td>
<td align="center">Valorar Local o fiesta</td>
</tr>
<tr><th colspan="2" align="center">Como</td></tr>
<tr><td colspan="2" align="center">Cliente</td></tr>
<tr><th colspan="2" align="center">Para</th></tr>
<tr><td colspan="2" align="center">Poder expresar mi satisfacción respecto a un local o fiesta</td></tr>
<tr><th colspan="2" align="center">Quiero</th></tr>
<tr><td colspan="2" align="center">Poder valorar los locales o fiestas que en los que he estado</td></tr>
</table>

**Escenario positivo:** como cliente entro a la sección de locales visitados y añado una valoración al local.<br>
**Escenario negativo:** como cliente entro a la sección de locales asistidos y al añadir una valoración al local no se refleja en el sistema

<table>
<tr>
<th align="center">ID</th>
<th align="center">Asunto</th>
</tr>
<tr>
<td align="center">16</td>
<td align="center">Aceptar o rechazar anuncios</td>
</tr>
<tr><th colspan="2" align="center">Como</td></tr>
<tr><td colspan="2" align="center">Propietario y cliente</td></tr>
<tr><th colspan="2" align="center">Para</th></tr>
<tr><td colspan="2" align="center">Para decidir sobre los anuncios de mis locales o fiestas</td></tr>
<tr><th colspan="2" align="center">Quiero</th></tr>
<tr><td colspan="2" align="center">Poder aceptar o rechazar anuncios de patrocinadores para usar mis locales o fiestas</td></tr>
</table>

**Escenario positivo:** acepto un anuncio y aparece su imagen en la parte superior de los detalles de mi fiesta o local.<br>
**Escenario negativo:** rechazo un anuncio y aparece su imagen en la parte superior de los detalles de mi fiesta o local.

<table>
<tr>
<th align="center">ID</th>
<th align="center">Asunto</th>
</tr>
<tr>
<td align="center">17</td>
<td align="center">Consultar mis anuncios</td>
</tr>
<tr><th colspan="2" align="center">Como</td></tr>
<tr><td colspan="2" align="center">Patrocinador</td></tr>
<tr><th colspan="2" align="center">Para</th></tr>
<tr><td colspan="2" align="center">Poder tener un buen control de mis anuncios</td></tr>
<tr><th colspan="2" align="center">Quiero</th></tr>
<tr><td colspan="2" align="center">Poder listar y ver los detalles de mis anuncios</td></tr>
</table>

**Escenario positivo:** como patrocinador accedo a mi lista de anuncios y el sistema los muestra.<br>
**Escenario negativo:** como patrocinador accedo a mi lista de anuncios y el sistema me muestra un panic porque no puede acceder a la colección.

<table>
<tr>
<th align="center">ID</th>
<th align="center">Asunto</th>
</tr>
<tr>
<td align="center">18</td>
<td align="center">Registrar anuncio</td>
</tr>
<tr><th colspan="2" align="center">Como</td></tr>
<tr><td colspan="2" align="center">Patrocinador</td></tr>
<tr><th colspan="2" align="center">Para</th></tr>
<tr><td colspan="2" align="center">Poder ofrecer anuncios para fiestas o locales</td></tr>
<tr><th colspan="2" align="center">Quiero</th></tr>
<tr><td colspan="2" align="center">Poder registrar anuncios</td></tr>
</table>

**Escenario positivo:** registro el anuncio en el sistema y su estado se establece en PENDIENTE, a la espera de que el propietario o cliente gestione la solicitud.<br>
**Escenario negativo:** registro el anuncio en el sistema y su estado se establece en RECHAZADO, sin que el proppietario o cliente haya decidido nada.

<table>
<tr>
<th align="center">ID</th>
<th align="center">Asunto</th>
</tr>
<tr>
<td align="center">19</td>
<td align="center">Aceptar o rechazar locales</td>
</tr>
<tr><th colspan="2" align="center">Como</td></tr>
<tr><td colspan="2" align="center">Administrador</td></tr>
<tr><th colspan="2" align="center">Para</th></tr>
<tr><td colspan="2" align="center">Poder controlar los locales del sistema</td></tr>
<tr><th colspan="2" align="center">Quiero</th></tr>
<tr><td colspan="2" align="center">Poder aceptar o rechazar solicitudes de registro de locales de propietarios</td></tr>
</table>

**Escenario positivo:** como administrador , ver un listado de peticiones de alta de locales, ver toda la info relacionada con el local y el usuario que solicita el alta, aceptar o rechazar el local.<br>
**Escenario negativo:** no ver el listado de peticiones de nuevos locales, error al aceptar o rechazar alguna petición.

<table>
<tr>
<th align="center">ID</th>
<th align="center">Asunto</th>
</tr>
<tr>
<td align="center">20</td>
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

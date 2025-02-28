# Historias de usuarios:

<table border="1">
  <tr>
    <th>IDENTIFICADOR</th>
    <td>HU001</td>
  </tr>
  <tr>
    <th>Nombre</th>
    <td>Registro de usuarios</td>
  </tr>
  <tr>
    <th>Descripción</th>
    <td>Como administrador del sistema, quiero poder registrar nuevos usuarios, para que puedan acceder a las áreas autorizadas.</td>
  </tr>
  <tr>
    <th>Criterios de aceptación</th>
    <td>
      <ul>
        <li>El administrador tendrá el poder de registrar nuevos usuarios en el sistema, ingresando su nombre, correo electrónico, rol y credenciales de acceso.</li>
        <li>Para asegurar la integridad de los datos, el sistema verificará que el correo electrónico proporcionado no haya sido registrado antes.</li>
        <li>Una vez completado el proceso de registro, se enviará un correo de confirmación al usuario para verificar su cuenta y legitimar su acceso.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <th>Mockups</th>
    <td></td>
  </tr>
  <tr>
    <th>Autor</th>
    <td>Juan José Burbano</td>
  </tr>
</table>

<br>

<table border="1">
  <tr>
    <th>IDENTIFICADOR</th>
    <td>HU002</td>
  </tr>
  <tr>
    <th>Nombre</th>
    <td>Asignación de Credenciales</td>
  </tr>
  <tr>
    <th>Descripción</th>
    <td>Como administrador, quiero asignar credenciales (tarjetas, códigos PIN o móviles) a los usuarios, para que puedan acceder a las puertas autorizadas.</td>
  </tr>
  <tr>
    <th>Criterios de aceptación</th>
    <td>
      <ul>
        <li>El administrador podrá vincular una credencial a un usuario dentro del sistema, garantizando que cada usuario tenga un acceso único.</li>
        <li>Antes de completar la vinculación, el sistema verificará que la credencial no haya sido asignada antes a otro usuario, evitando copias y/o suplantaciones.</li>
        <li>Una vez realizada la vinculación, el usuario recibirá una notificación con el entrenamiento necesario para el uso adecuado de su credencial.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <th>Mockups</th>
    <td></td>
  </tr>
  <tr>
    <th>Autor</th>
    <td>Juan José Burbano</td>
  </tr>
</table>

HU003: Registro de Invitados (Para Administrador y Personal de Seguridad)

<table border="1">
<tr>
<th>IDENTIFICADOR</th>
<td>HU003</td>
</tr>
<tr>
<th>Nombre</th>
<td>Registro de Invitados</td>
</tr>
<tr>
<th>Descripción</th>
<td>Como administrador o personal de seguridad, quiero registrar a un invitado en el sistema, para que pueda acceder al edificio por un tiempo determinado.</td>
</tr>
<tr>
<th>Criterios de aceptación</th>
<td>
<ul>
<li>El administrador y personal de seguridad pueden registrar a un invitado proporcionando su nombre, correo electrónico, motivo de visita, a quién visita, empresa, hora de entrada y salida.</li>
<li>El administrador puede habilitar las puertas necesarias para ese invitado, como salas de reuniones, cafetería, etc.</li>
<li>Al finalizar el registro, se genera un PIN o QR que el invitado podrá usar para acceder al panel.</li>
</ul>
</td>
</tr>
<tr>
<th>Mockups</th>
<td></td>
</tr>
<tr>
<th>Autor</th>
<td>Juan José Burbano</td>
</tr>
</table>

HU004: Gestión de Puertas (Para Administrador y Personal de Seguridad)

<table border="1">
<tr>
<th>IDENTIFICADOR</th>
<td>HU004</td>
</tr>
<tr>
<th>Nombre</th>
<td>Gestión de Puertas</td>
</tr>
<tr>
<th>Descripción</th>
<td>Como administrador o personal de seguridad, quiero poder gestionar las puertas del edificio, incluyendo la posibilidad de añadir, bloquear o desbloquear puertas de forma remota.</td>
</tr>
<tr>
<th>Criterios de aceptación</th>
<td>
<ul>
<li>El administrador y el personal de seguridad pueden añadir y eliminar puertas del sistema.</li>
<li>Ambos roles pueden bloquear o desbloquear puertas de manera remota desde el panel de control.</li>
<li>El sistema notificará a los usuarios cuando una puerta haya sido bloqueada o desbloqueada.</li>
</ul>
</td>
</tr>
<tr>
<th>Mockups</th>
<td></td>
</tr>
<tr>
<th>Autor</th>
<td>Juan José Burbano</td>
</tr>
</table>

HU005: Acceso de Invitados al Panel (Con PIN)

<table border="1">
<tr>
<th>IDENTIFICADOR</th>
<td>HU005</td>
</tr>
<tr>
<th>Nombre</th>
<td>Acceso de Invitados al Panel (Con PIN)</td>
</tr>
<tr>
<th>Descripción</th>
<td>Como invitado, quiero poder acceder al panel de control de mi visita usando el PIN que se me genera al registrarme, para ver las puertas a las que tengo acceso.</td>
</tr>
<tr>
<th>Criterios de aceptación</th>
<td>
<ul>
<li>El invitado recibe un PIN al momento de su registro, el cual puede usar para iniciar sesión en el panel de invitados.</li>
<li>El panel de invitados solo muestra las puertas habilitadas para ese invitado y la información relacionada con su visita.</li>
<li>El sistema no permitirá acceso a otras funcionalidades fuera de la visualización de puertas habilitadas.</li>
</ul>
</td>
</tr>
<tr>
<th>Mockups</th>
<td></td>
</tr>
<tr>
<th>Autor</th>
<td>Juan José Burbano</td>
</tr>
</table>

HU006: Gestión de Accesos por Tipo de Seguridad (Para Administrador)

<table border="1">
<tr>
<th>IDENTIFICADOR</th>
<td>HU006</td>
</tr>
<tr>
<th>Nombre</th>
<td>Gestión de Accesos por Tipo de Seguridad</td>
</tr>
<tr>
<th>Descripción</th>
<td>Como administrador, quiero poder asignar diferentes tipos de acceso (PIN, tarjeta, QR) a las puertas, para mejorar la seguridad del edificio.</td>
</tr>
<tr>
<th>Criterios de aceptación</th>
<td>
<ul>
<li>El administrador puede configurar puertas para acceder mediante PIN, tarjeta RFID, QR o incluso combinarlas todas.</li>
<li>El administrador puede cambiar el tipo de acceso de cada puerta en cualquier momento.</li>
</ul>
</td>
</tr>
<tr>
<th>Mockups</th>
<td></td>
</tr>
<tr>
<th>Autor</th>
<td>Juan José Burbano</td>
</tr>
</table>

HU007: Monitoreo del Ambiente (Para Administrador y Personal de Seguridad)

<table border="1">
<tr>
<th>IDENTIFICADOR</th>
<td>HU007</td>
</tr>
<tr>
<th>Nombre</th>
<td>Monitoreo del Ambiente</td>
</tr>
<tr>
<th>Descripción</th>
<td>Como administrador o personal de seguridad, quiero poder monitorear las condiciones ambientales del edificio, como temperatura y humedad, para garantizar la seguridad y confort de los usuarios.</td>
</tr>
<tr>
<th>Criterios de aceptación</th>
<td>
<ul>
<li>El administrador y el personal de seguridad pueden visualizar la temperatura general del edificio y por puerta.</li>
<li>El sistema notificará a los usuarios si se detectan condiciones anormales en el ambiente, como temperaturas demasiado altas o bajas.</li>
</ul>
</td>
</tr>
<tr>
<th>Mockups</th>
<td></td>
</tr>
<tr>
<th>Autor</th>
<td>Juan José Burbano</td>
</tr>
</table>

HU008: Exportación de Registros de Accesos (Para Administrador y Personal de Seguridad)

<table border="1">
<tr>
<th>IDENTIFICADOR</th>
<td>HU008</td>
</tr>
<tr>
<th>Nombre</th>
<td>Exportación de Registros de Accesos</td>
</tr>
<tr>
<th>Descripción</th>
<td>Como administrador o personal de seguridad, quiero poder exportar los registros de acceso en formatos PDF o CSV, para auditorías o análisis.</td>
</tr>
<tr>
<th>Criterios de aceptación</th>
<td>
<ul>
<li>El administrador y el personal de seguridad pueden exportar los registros de acceso filtrados por fechas, usuario o puerta.</li>
<li>Los registros exportados incluirán detalles como el usuario, la puerta, la fecha y la hora del acceso.</li>
</ul>
</td>
</tr>
<tr>
<th>Mockups</th>
<td></td>
</tr>
<tr>
<th>Autor</th>
<td>Juan José Burbano</td>
</tr>
</table>

HU009: Gestión de Contraseñas (Para Administrador)

<table border="1">
<tr>
<th>IDENTIFICADOR</th>
<td>HU009</td>
</tr>
<tr>
<th>Nombre</th>
<td>Gestión de Contraseñas</td>
</tr>
<tr>
<th>Descripción</th>
<td>Como administrador, quiero poder configurar las políticas de contraseñas, para garantizar que los usuarios utilicen contraseñas seguras.</td>
</tr>
<tr>
<th>Criterios de aceptación</th>
<td>
<ul>
<li>El administrador puede definir requisitos de contraseñas como longitud mínima, caracteres especiales y combinación de letras, números y símbolos.</li>
<li>El sistema valida si la contraseña cumple con los requisitos y proporciona un test en tiempo real.</li>
</ul>
</td>
</tr>
<tr>
<th>Mockups</th>
<td></td>
</tr>
<tr>
<th>Autor</th>
<td>Juan José Burbano</td>
</tr>
</table>

HU010: Panel de Administración (Para Administrador)

<table border="1">
<tr>
<th>IDENTIFICADOR</th>
<td>HU010</td>
</tr>
<tr>
<th>Nombre</th>
<td>Panel de Administración</td>
</tr>
<tr>
<th>Descripción</th>
<td>Como administrador, quiero tener un panel de control centralizado, para gestionar usuarios, puertas y permisos de manera eficiente.</td>
</tr>
<tr>
<th>Criterios de aceptación</th>
<td>
<ul>
<li>El administrador puede visualizar todos los usuarios, puertas y permisos desde un panel centralizado.</li>
<li>El panel incluye estadísticas de accesos y permite editar o eliminar usuarios y puertas según sea necesario.</li>
</ul>
</td>
</tr>
<tr>
<th>Mockups</th>
<td></td>
</tr>
<tr>
<th>Autor</th>
<td>Juan José Burbano</td>
</tr>
</table>

# HU1: Inicio de Sesión (Para Administrador y Personal de Seguridad)
### Como administrador o personal de seguridad, quiero poder iniciar sesión en el sistema, para poder acceder al panel de control y gestionar la seguridad del edificio.
## Criterios de aceptación:
* El administrador y el personal de seguridad pueden iniciar sesión con sus credenciales en el sistema.
* El invitado no puede iniciar sesión, solo el administrador o personal de seguridad.
![Inicio de sesión](https://github.com/SweetArctic/Mockups/blob/main/IMG-20250228-WA0004.jpg)

# HU2: Asignación de Roles (Para Administrador)
### Como administrador, quiero asignar roles a los usuarios (administrador, personal de seguridad, invitado), para gestionar los permisos de acceso de manera eficiente.
## Criterios de aceptación:
* El administrador puede asignar roles a los usuarios dentro del sistema.
* Los roles definidos son administrador, personal de seguridad, invitado.
![Image](https://github.com/user-attachments/assets/37663611-7fd0-432e-94a5-3720ca537c06)


![Image](https://github.com/user-attachments/assets/0680ce7e-db9d-4021-a1b7-fbf4f874714a)

# HU3: Registro de Invitados (Para Administrador y Personal de Seguridad)
### Como administrador o personal de seguridad, quiero registrar a un invitado en el sistema, para que pueda acceder al edificio por un tiempo determinado.
## Criterios de aceptación:
* El administrador y personal de seguridad pueden registrar a un invitado proporcionando su nombre, correo electrónico, motivo de visita, a quién visita, empresa, hora de entrada y salida.
* El administrador puede habilitar las puertas necesarias para ese invitado, como salas de reuniones, cafetería, etc.
* Al finalizar el registro, se genera un PIN o QR que el invitado podrá usar para acceder al panel.

# HU4: Gestión de Puertas (Para Administrador y Personal de Seguridad)
### Como administrador o personal de seguridad, quiero poder gestionar las puertas del edificio, incluyendo la posibilidad de añadir, bloquear o desbloquear puertas de forma remota.
## Criterios de aceptación:
* El administrador y el personal de seguridad pueden añadir y eliminar puertas del sistema.
* Ambos roles pueden bloquear o desbloquear puertas de manera remota desde el panel de control.
* El sistema notificará a los usuarios cuando una puerta haya sido bloqueada o desbloqueada.

# HU5: Acceso de Invitados al Panel (Con PIN)
### Como invitado, quiero poder acceder al panel de control de mi visita usando el PIN que se me genera al registrarme, para ver las puertas a las que tengo acceso.
## Criterios de aceptación:
* El invitado recibe un PIN al momento de su registro, el cual puede usar para iniciar sesión en el panel de invitados.
* El panel de invitados solo muestra las puertas habilitadas para ese invitado y la información relacionada con su visita.
* El sistema no permitirá acceso a otras funcionalidades fuera de la visualización de puertas habilitadas.

# HU6: Gestión de Accesos por Tipo de Seguridad (Para Administrador)
### Como administrador, quiero poder asignar diferentes tipos de acceso (PIN, tarjeta, QR) a las puertas, para mejorar la seguridad del edificio.
## Criterios de aceptación:
* El administrador puede configurar puertas para acceder mediante PIN, tarjeta RFID, QR o incluso combinarlas todas.
* El administrador puede cambiar el tipo de acceso de cada puerta en cualquier momento.

# HU7: Monitoreo del Ambiente (Para Administrador y Personal de Seguridad)
### Como administrador o personal de seguridad, quiero poder monitorear las condiciones ambientales del edificio, como temperatura y humedad, para garantizar la seguridad y confort de los usuarios.
## Criterios de aceptación:
* El administrador y el personal de seguridad pueden visualizar la temperatura general del edificio y por puerta.
* El sistema notificará a los usuarios si se detectan condiciones anormales en el ambiente, como temperaturas demasiado altas o bajas.

# HU8: Exportación de Registros de Accesos (Para Administrador y Personal de Seguridad)
### Como administrador o personal de seguridad, quiero poder exportar los registros de acceso en formatos PDF o CSV, para auditorías o análisis.
## Criterios de aceptación:
* El administrador y el personal de seguridad pueden exportar los registros de acceso filtrados por fechas, usuario o puerta.
* Los registros exportados incluirán detalles como el usuario, la puerta, la fecha y la hora del acceso.

# HU9: Gestión de Contraseñas (Para Administrador)
### Como administrador, quiero poder configurar las políticas de contraseñas, para garantizar que los usuarios utilicen contraseñas seguras.
## Criterios de aceptación:
* El administrador puede definir requisitos de contraseñas como longitud mínima, caracteres especiales y combinación de letras, números y símbolos.
* El sistema valida si la contraseña cumple con los requisitos y proporciona un test en tiempo real.

# HU10: Panel de Administración (Para Administrador)
### Como administrador, quiero tener un panel de control centralizado, para gestionar usuarios, puertas y permisos de manera eficiente.
## Criterios de aceptación:
* El administrador puede visualizar todos los usuarios, puertas y permisos desde un panel centralizado.
* El panel incluye estadísticas de accesos y permite editar o eliminar usuarios y puertas según sea necesario.

# HU11: Configuración de Idiomas (Para Administrador, Personal de Seguridad y Usuarios)
### Como usuario, administrador o personal de seguridad, quiero poder cambiar el idioma de la interfaz, para usarla en mi idioma preferido.
## Criterios de aceptación:
* El administrador, personal de seguridad y usuarios pueden seleccionar el idioma de la interfaz (como español o inglés).
* Los correos y notificaciones se enviarán en el idioma elegido por el usuario.

# HU12: Configuración de Roles (Para Administrador)
### Como administrador, quiero poder gestionar los roles de los usuarios (administrador, personal de seguridad, invitado), para tener un control detallado sobre sus permisos.
## Criterios de aceptación:
* El administrador puede asignar y modificar roles para los usuarios, estableciendo permisos específicos para cada rol (por ejemplo, invitado solo puede ver las puertas habilitadas).

# HU13: Integración con Sensores Ambientales (Para Administrador y Personal de Seguridad)
### Como administrador o personal de seguridad, quiero monitorear las condiciones ambientales, como la temperatura y humedad, para garantizar el bienestar de los usuarios.
## Criterios de aceptación:
* El sistema muestra los datos de temperatura y humedad, y genera alertas en caso de condiciones extremas.
* Toda la información de los sensores se almacena para auditorías y análisis.

# HU14: Acceso de Invitados (Para Administrador y Personal de Seguridad)
### Como administrador o personal de seguridad, quiero poder gestionar el acceso de los invitados de forma temporal, otorgando permisos a las puertas necesarias.
## Criterios de aceptación:
* El administrador o personal de seguridad puede registrar invitados, asignarles permisos de acceso y generar un PIN o QR para que puedan acceder a las áreas autorizadas.

# HU15: Personalización de Mensajes de Alerta
### Como administrador del sistema, quiero poder personalizar los mensajes de alerta, Para adaptarlos a las necesidades específicas de mi organización.
## Criterios de aceptación:
* El administrador tendrá la capacidad de personalizar el texto de los mensajes de alerta, permitiendo adaptar su contenido según las necesidades del edificio, como "Acceso no autorizado detectado".
* Además, el sistema ofrecerá opciones para modificar el formato de las alertas, incluyendo información relevante como el nombre del edificio o la puerta afectada.
* Los mensajes se enviarán en el idioma seleccionado por cada usuario, asegurando una comunicación clara y efectiva.
* Asimismo, el sistema permitirá configurar el canal de envío de alertas, ya sea a través del sistema de notificaciones de la web o al correo.
* Cualquier cambio realizado en los mensajes de alerta se aplicará en tiempo real, garantizando una actualización inmediata.

# HU16: Acceso a Áreas Restringidas
### Como usuario autorizado, quiero poder acceder a áreas restringidas (laboratorios, salas de servidores, etc.) utilizando mi credencial, para realizar mis tareas laborales.
## Criterios de aceptación:
* El sistema permitirá asignar permisos de acceso a áreas restringidas a usuarios específicos según su rol y responsabilidades.
* Al intentar acceder a un área restringida, el sistema verificará la validez de la credencial y los permisos del usuario.
* Si el usuario tiene los permisos necesarios, se le permitirá el acceso. De lo contrario, se le denegará el acceso y se registrará el intento.

# HU17: Monitoreo de Alarmas
### Como administrador del sistema y personal de seguridad, quiero poder monitorear el estado de las alarmas (incendio, robo, etc.) en tiempo real, para garantizar la seguridad del edificio y tomar acciones inmediatas en caso de emergencia.
## Criterios de aceptación:
* El sistema mostrará un panel de control con el estado de todas las alarmas (activadas, desactivadas, en alerta).
* El administrador podrá ver la ubicación de cada alarma en un mapa del edificio.
* El sistema registrará todos los eventos relacionados con las alarmas (activación, desactivación, alertas).
* El administrador recibirá notificaciones en tiempo real sobre cualquier cambio en el estado de las alarmas.

# HU18: Acceso Diferenciado por Horario
### Como administrador del sistema, quiero poder configurar diferentes horarios de acceso para cada usuario o grupo de usuarios, para restringir el acceso a ciertas áreas fuera del horario laboral o en días específicos.
## Criterios de aceptación:
* El sistema denegará el acceso a los usuarios que intenten ingresar fuera de su horario permitido.
* El administrador podrá ver los horarios de acceso configurados para cada usuario o grupo en el panel de control.

# HU19: Gestión de Visitantes con Citas Programadas (citofonía)
### Como usuario invitado, quiero poder sacar cita con anticipación, para agilizar mi ingreso al edificio y mejorar la experiencia de visita.
## Criterios de aceptación:
* El sistema permitirá registrar citas de visitantes con anticipación, ingresando sus datos personales, la persona a la que visitarán, la fecha,  hora de la cita, la hora de salida, motivo de visita, y nombre de la empresa de origen.
* Se le dará una invitación al visitante con un código QR o PIN único para agilizar su ingreso.
* El usuario podrá ver las puertas autorizadas con su hora de acceso y salida.
* El sistema generará un pase de acceso temporal para el visitante, utilizando la información de la cita programada.

# HU20: Alertas de Puertas Forzadas
### Como administrador del sistema y personal de seguridad, quiero recibir alertas en tiempo real cuando se detecte que una puerta ha sido forzada, para tomar acciones inmediatas y prevenir robos o intrusiones.
## Criterios de aceptación:
* El sistema detectará cuando una puerta ha sido forzada (abierta sin autorización, golpeada, etc.).
* Se enviará una alerta al administrador de manera inmediata por correo electrónico, SMS o notificación push.
* La alerta incluirá información detallada sobre la puerta forzada, como su ubicación y hora del incidente.
* El evento quedará registrado en el sistema, permitiendo su análisis y seguimiento.

# HU21: Bloqueo de Acceso por Intento Fallido
### Como administrador, personal de seguridad o usuario invitado, quiero que mi acceso sea bloqueado temporalmente si ingreso incorrectamente mi contraseña o código PIN varias veces, para proteger mi cuenta y la integridad del edificio de accesos no autorizados.
## Criterios de aceptación:
* El sistema bloqueará temporalmente el acceso de un usuario si ingresa incorrectamente su contraseña o código PIN un número determinado de veces.
* El usuario, el administrador y el personal de seguridad recibirán un mensaje indicando que ha habido un evento inusual en una puerta y que dicha puerta ha sido bloqueada y el tiempo que deberá esperar para volver a intentarlo.
* En dado caso de que se trate de una cuenta, el usuario primeramente se bloqueará por 5 minutos, luego le dará otros tres intentos, si vuelve a fallar en esos tres intentos, se bloqueará la cuenta por 10 minutos y así sucesivamente. 
* El sistema registrará todos los intentos de acceso fallidos.
* El administrador podrá desbloquear el acceso de un usuario manualmente en caso de ser necesario.

# HU22: Gestión de Grupos de Acceso
### Como administrador del sistema, quiero poder crear grupos de acceso para usuarios con permisos similares, para simplificar la gestión de permisos y facilitar la asignación de acceso a áreas específicas.
## Criterios de aceptación:
* El sistema permitirá crear grupos de acceso y asignarles permisos específicos.
* Se podrán agregar usuarios a los grupos de acceso.
* Los usuarios heredarán los permisos del grupo al que pertenecen.
* El administrador podrá modificar los permisos de un grupo y los cambios se aplicarán a todos los usuarios que pertenecen a él.

# HU23: Acceso con Reconocimiento Biométrico
### Como administrador o personal de seguridad del sistema, quiero poder acceder a las puertas utilizando reconocimiento biométrico (huella digital, reconocimiento facial), para mayor comodidad y seguridad.
## Criterios de aceptación:
* El sistema permitirá registrar datos biométricos de los usuarios (huellas digitales, rostros).
* Se podrán utilizar lectores biométricos para verificar la identidad de los usuarios al intentar acceder a las puertas.
* El sistema verificará la identidad del usuario mediante reconocimiento biométrico antes de permitir el acceso.
* El sistema registrará los accesos realizados mediante reconocimiento biométrico.
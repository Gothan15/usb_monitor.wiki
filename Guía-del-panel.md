# Guía del panel

El panel es la aplicación web central de USB Monitor, donde se controla toda la red. Estas son sus pestañas:

## Vista general

La vista de conjunto del sistema: los equipos vigilados, su estado y lo que está pasando en la red.

## Equipos

La lista de las PC vigiladas, con su estado y su señal (véase [[Agentes: instalación y enrolamiento]]).

- Cada equipo tiene un **botón de reiniciar el servicio**, para reiniciar el servicio del agente en esa PC desde el panel.
- Cada equipo tiene su **ficha de USB**: los dispositivos USB de ese equipo, con su estado.
- En Equipos también se genera la **«Credencial del equipo»** para enrolar una PC nueva.

## Lista blanca

El registro de los dispositivos USB conocidos.

- Al añadir un dispositivo, el campo del **serial** ofrece un **desplegable con los dispositivos conectados**: los que reportan los agentes y los pinchados en la propia PC del panel, leídos por **WMI**. Así no hay que teclear el serial a mano.
- La lista blanca es un registro de dispositivos conocidos, **no un permiso**: que un dispositivo esté en la lista no significa que se desbloquee solo. Véase «Reglas de desbloqueo» más abajo.

## Desbloqueos

Las solicitudes y los desbloqueos de dispositivos: quién pidió desbloquear qué memoria, con qué contraseña y cuándo.

## Eventos

El registro de lo que ocurre en el sistema: conexiones y extracciones, desbloqueos, intentos fallidos, equipos sin señal, credenciales revocadas y demás sucesos.

## Tareas de instalación

Las instalaciones remotas de agentes en las PC de la red: una PC cada vez, con sus credenciales de administrador. Véase [[Agentes: instalación y enrolamiento]].

## Usuarios

Las cuentas que pueden entrar al panel y sus permisos. La cuenta de administrador se crea en el asistente del instalador (véase [[Instalación del panel]]).

## Ajustes

La configuración del panel, que incluye:

- El **tamaño de la letra**, de **90 % a 130 %**.
- El **desenfoque opcional de los diálogos**: si está activado, los diálogos se muestran desenfocados.
- La subida del paquete del agente, entre otros ajustes.

## Reglas de desbloqueo

- La **lista blanca es un registro de dispositivos conocidos, no un permiso**. Estar en la lista solo dice que el dispositivo es conocido.
- Un **dispositivo conocido** se desbloquea con la **contraseña de su dueño o de un administrador**.
- Un **dispositivo desconocido no ofrece campo de contraseña ni lo puede desbloquear nadie**: ni su dueño ni un administrador. Para poder desbloquearlo, primero hay que registrarlo en la lista blanca.
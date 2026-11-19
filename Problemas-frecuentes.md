# Problemas frecuentes

## (a) El agente no se enrola y el registro dice «sin-respuesta»

«Sin-respuesta» significa que **no llega respuesta del panel**: el agente escribe al panel y no recibe nada de vuelta.

Lo primero es revisar el **cortafuegos de la PC del panel**: la regla **«USB Monitor — Panel»** debe valer para **toda la red, no solo la subred local** (véase [[Instalación del panel]]). Y comprobar que **ambas PC se ven** entre sí por la red.

## (b) La contraseña del asistente no era la que abría el panel en una instalación limpia

**Corregido en la 1.8.1.** En versiones anteriores, el panel generaba la suya propia y la dejaba en `PRIMER-ACCESO.txt`, así que la contraseña escrita en el asistente no era la que abría el panel. Desde la 1.8.1, la cuenta de administrador se crea con la contraseña que se escribe en el asistente; solo si no se escribe ninguna, el panel genera una y la deja en `PRIMER-ACCESO.txt` (véase [[Instalación del panel]]).

## (c) «Base de datos: SIN CONEXIÓN» en Estado del sistema con la base sana

**Corregido en la 1.8.1.** En versiones anteriores, el panel podía mostrar «Base de datos: SIN CONEXIÓN» en Estado del sistema aunque la base de datos estuviera sana. Desde la 1.8.1, ese estado refleja la conexión real.

## (d) Cuenta bloqueada

**7 intentos fallidos** de inicio de sesión **bloquean la cuenta 15 minutos** y dejan un **evento en el registro**. Pasados los 15 minutos, la cuenta se puede usar de nuevo. Si el bloqueo se repite, hay que revisar quién está intentando entrar con esa cuenta.

## (e) Una memoria sigue saliendo «conectada» tras extraerla

No es un error: el agente **tarda unos segundos en creerse la extracción**. Y si el dispositivo **estaba bloqueado**, espera a que su nodo **desaparezca de verdad** antes de darlo por extraído. Hay que esperar unos segundos y actualizar la vista; si al cabo de un rato sigue saliendo «conectada», entonces sí hay que mirar si el agente sigue reportando (véase [[Agentes: instalación y enrolamiento]]).
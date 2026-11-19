# Instalación del panel

El panel se instala en Windows con un instalador `.exe` (Inno Setup): doble clic, asistente en español y, al terminar, el panel queda corriendo como servicio, con su propia base de datos debajo. El equipo no necesita tener Node.js instalado: el instalador lo lleva integrado, igual que PostgreSQL y Redis.

## Las cuatro variantes del instalador

Cada Release del panel lleva estas variantes, todas de la misma versión:

| Variante | Qué lleva |
| --- | --- |
| **Ligero** | El panel, como siempre. El paquete del agente se sube después desde Ajustes, si hace falta. |
| **Completo** | Lo mismo que el ligero, con el paquete del agente dentro: el panel nace listo para instalar agentes en remoto y actualizarlos. |
| **Servidor** | El completo más el modo servidor dedicado (véase [[App de escritorio y modo servidor dedicado]]). Pensado para convertir la PC en un equipo de una sola función: solo el panel. |
| **Actualización** | Solo el programa, para aplicarlo sobre una instalación existente. Sustituye los programas y conserva la carpeta de datos, la configuración, los secretos y todas las cuentas. |

Instalar una variante sobre otra es una actualización normal: son el mismo producto y comparten la carpeta de datos.

## La cuenta de administrador

La cuenta de administrador se crea en el asistente, con la contraseña que ahí se escribe (el usuario es `admin` por defecto). **Solo si no se escribe ninguna contraseña**, el panel genera una y la deja en `PRIMER-ACCESO.txt`. En una actualización la cuenta ya existe y nadie la toca.

## PostgreSQL se ajusta solo según la RAM

El asistente lee la RAM y los núcleos del equipo y deja marcado el perfil de rendimiento de PostgreSQL que le corresponde; también se puede elegir otro:

- **Justo**: hasta 4 GB de RAM.
- **Equilibrado**: hasta 8 GB de RAM.
- **Potente**: hasta 16 GB de RAM.
- **Servidor**: más de 16 GB de RAM.

## Cómo se abre el panel

El panel se abre en una sola dirección: la **IP de la ruta por defecto** de su PC, puerto **3000** por defecto. Es decir, desde cualquier equipo de la red se entra a `http://<IP-de-la-PC-del-panel>:3000`.

## Cortafuegos

El instalador crea la regla de cortafuegos **«USB Monitor — Panel»** para toda la red: vale en todos los perfiles de red y para cualquier dirección, también de otra subred. Por eso los agentes no tienen por qué estar en la misma subred que el panel.

## Qué queda instalado

- El panel web (Next.js compilado) y su servicio `USBMonitorPanel`, automático, que se reinicia si cae.
- PostgreSQL integrado y privado, con su propio clúster y el servicio `USBMonitorPostgreSQL`.
- Redis integrado y privado, con el servicio `USBMonitorRedis`.
- La bandeja del panel, con su icono junto al reloj.
- Accesos directos («Abrir el panel») en el escritorio y en el menú Inicio.
- Una copia de seguridad semanal de la base de datos, los domingos a las 03:00, que conserva las 8 últimas.
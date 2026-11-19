# Agentes: instalación y enrolamiento

El agente es el servicio de Windows que vive en cada PC vigilada, con su compañero en la sesión del usuario. Es el que detecta las memorias USB, las bloquea y pide la contraseña para desbloquearlas. Sin agente enrolado, una PC no aparece vigilada en el panel.

## Instalación remota desde el panel

Los agentes se instalan en remoto desde el panel, en **Equipos / Tareas**:

- Se instala **una PC cada vez**.
- Cada destino lleva **su propio usuario y contraseña de administrador**: en esta red cada PC tiene los suyos, así que hay que escribir los de la PC de destino en cada tarea.
- Los destinos se pueden **guardar** para reutilizarlos: se guardan el nombre, la IP y el usuario. **Las contraseñas no se guardan nunca**; hay que escribirlas en cada instalación.

Para que la instalación remota pueda salir, el panel tiene que llevar dentro el paquete del agente: eso lo da la variante **completo** del instalador (o subir el paquete desde Ajustes). Véase [[Instalación del panel]].

## Enrolamiento: la credencial del equipo

Instalar el agente no basta: cada PC tiene que enrolarse, es decir, presentarse al panel con una credencial propia.

1. En el panel, en **Equipos**, se genera la **«Credencial del equipo»**: un código de **un solo uso**.
2. Ese código se usa al enrolar la PC. Una vez usado, ya no vale.
3. Cada PC guarda su credencial **ECDSA P-256**: genera su par de claves y **la clave privada no sale de la PC**.
4. A partir de ahí, el agente **firma sus peticiones** al panel con esa credencial. El panel solo acepta peticiones firmadas por equipos enrolados.

## Protección contra credenciales robadas

Si la misma credencial aparece **desde dos IP en 10 minutos**, el panel la **revoca sola** y salta una **alerta**. Es la señal de que esa credencial puede haberse copiado a otra PC: el equipo afectado hay que volver a enrolarlo con una credencial nueva.

## Un equipo sin señal: detección por silencio

El agente envía un **latido cada 30 segundos** al panel. Un equipo sin señal se detecta por silencio: si el panel deja de recibir sus latidos durante más tiempo que el umbral, lo marca como sin señal. El **umbral se ajusta en el panel**.

Que un equipo esté sin señal no significa que esté apagado: también puede ser que el agente se haya detenido, que la PC haya perdido la red o que algo bloquee su comunicación con el panel (véase [[Problemas frecuentes]]).
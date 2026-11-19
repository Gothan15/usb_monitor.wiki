# USB Monitor

USB Monitor es un sistema para controlar las memorias USB de una red local. Detecta las memorias que se conectan en las PC vigiladas, las bloquea hasta que su dueño las desbloquee con su contraseña y registra lo que ocurre con ellas, todo desde un panel central.

## Piezas del sistema

- **El panel**: la aplicación web central (Next.js + PostgreSQL). Corre como servicio en una PC de la red y es donde se ven los equipos, los eventos, la lista blanca, los desbloqueos y los ajustes.
- **El agente**: un servicio de Windows instalado en cada PC vigilada, con su compañero en la sesión del usuario. Es el que detecta las memorias USB, las bloquea y pide la contraseña para desbloquearlas.
- **La bandeja**: el icono junto al reloj en la PC del panel, que muestra el estado del servicio del panel.
- **La app de escritorio**: la ventana que abre el panel en la propia PC del servidor, buscando su dirección sola.

## Versiones vigentes

- Panel: **1.9.0**
- Agente: **2.1.3**

## Contenido de esta wiki

- [[Instalación del panel]]
- [[Agentes: instalación y enrolamiento]]
- [[Guía del panel]]
- [[App de escritorio y modo servidor dedicado]]
- [[Desinstalación]]
- [[Problemas frecuentes]]

El código y la documentación del proyecto están en el repositorio [Gothan15/usb_monitor](https://github.com/Gothan15/usb_monitor).
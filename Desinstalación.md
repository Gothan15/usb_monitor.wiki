# Desinstalación

El panel se desinstala como cualquier programa de Windows, desde «Aplicaciones instaladas».

## Qué hace el desinstalador del panel

- **Detiene y borra los servicios**: el del panel, el de PostgreSQL y el de Redis.
- **Cierra la bandeja y la app de escritorio**.
- **Limpia los datos por usuario**.
- **Retira la cuenta dedicada** si la creó la variante servidor (véase [[App de escritorio y modo servidor dedicado]]).
- **No deja restos en la carpeta de instalación**.

En resumen: quita todo lo que el instalador crea — programas, servicios, la regla de cortafuegos, la tarea de la copia de seguridad y la carpeta de datos entera (`C:\ProgramData\USBMonitor`), con la base de datos, los secretos, los datos de Redis, los registros y las copias.

## Desinstalar es empezar de cero

> **Desinstalar es empezar de cero: los equipos enrolados y los datos se pierden.**
>
> Si se vuelve a instalar el panel después, habrá que crear la cuenta de administrador de nuevo, volver a enrolar todos los equipos y volver a registrar la lista blanca. Por eso, antes de desinstalar, conviene guardar una copia de seguridad de la base de datos si se quiere conservar algo.

## El paquete de actualización no se desinstala por esta vía

El paquete de **actualización** es otro producto y **no se desinstala por esta vía**: no es una instalación completa, sino solo el programa para aplicar sobre una instalación existente (véase [[Instalación del panel]]).
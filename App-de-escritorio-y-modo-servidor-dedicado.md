# App de escritorio y modo servidor dedicado

## La app de escritorio

La app de escritorio es una ventana (WebView2) que abre el panel en la propia PC del servidor.

- **Busca su dirección sola**: no hay que escribir la dirección del panel; la app la encuentra por sí misma.
- **Espera a que el servicio responda**: si el servicio del panel todavía no está listo al arrancar la PC, la app espera hasta que responda y entonces muestra el panel.

## El modo servidor dedicado

El modo servidor dedicado convierte la PC en un equipo de una sola función: solo el panel.

- Se crea una **cuenta local sin privilegios** de administrador, **`PanelUSB` por defecto**, que **entra sola** al arrancar la PC.
- En esa cuenta no se abre el explorador de Windows: se arranca la **app de escritorio a pantalla completa** en vez del explorador.
- Un **vigía** la relanza si se cierra: si la app se cierra por cualquier motivo, vuelve a abrirse sola.
- La **cuenta de administrador conserva su escritorio normal**. Para entrar en ella hay que **cambiar de usuario** (Ctrl+Alt+Supr → Cambiar de usuario) y elegir la cuenta de administrador.

## Activarlo y quitarlo

El modo dedicado se activa y se quita con los scripts de `escritorio/dedicado/`:

- Activar: `escritorio/dedicado/Activar-ModoDedicado.ps1`
- Quitar: `escritorio/dedicado/Desactivar-ModoDedicado.ps1`

## La variante «servidor» del instalador

La variante **«servidor»** del instalador (véase [[Instalación del panel]]) lo deja todo hecho: es el instalador completo más el modo servidor dedicado.

Al terminar la instalación, **cierra la sesión del administrador y entra con la cuenta dedicada**: la PC vuelve a entrar sola con la cuenta `PanelUSB`, enseñando únicamente el panel a pantalla completa.
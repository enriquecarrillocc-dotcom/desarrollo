# TORRE - Prueba de menú y banco

Addon de prueba para Minecraft Bedrock 1.26.71.1.

- Objeto `torre:menu` llamado MENÚ.
- Crea el objetivo de Scoreboard `dinero` automáticamente.
- Saldo inicial configurable en `scripts/main.js` (1000 monedas).
- Menú con Banco y transferencia a jugadores conectados.
- Comprueba cantidad, saldo y desconexiones antes de transferir.

La compilación se realiza mediante GitHub Actions y publica el `.mcaddon` como artifact. Debe probarse en Minecraft; no se afirma compatibilidad verificada hasta importarlo y probarlo en el juego.


## Correcciones de la prueba 1.0.1

- El item usa un componente personalizado `torre:open_menu` registrado durante el arranque; ya no depende de consumir comida ni de `beforeEvents.itemUse`.
- La textura se referencia como `torre:menu` mediante el mapa `textures.default` y se valida como PNG durante la compilación.
- El objetivo `dinero` se crea al iniciar el script y se comprueba de nuevo al aparecer cada jugador.
- Se muestra un mensaje de diagnóstico al entrar y se informa si el inventario está lleno.

La compilación correcta no sustituye la prueba dentro de Minecraft. Hay que activar los dos packs (comportamiento y recursos) en el mundo.

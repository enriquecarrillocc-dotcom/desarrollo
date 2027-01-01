# TORRE - Prueba de menú y banco

Addon de prueba para Minecraft Bedrock 1.26.71.1.

- Objeto `torre:menu` llamado MENÚ.
- Crea el objetivo de Scoreboard `dinero` automáticamente.
- Saldo inicial configurable en `scripts/main.js` (1000 monedas).
- Menú con Banco y transferencia a jugadores conectados.
- Comprueba cantidad, saldo y desconexiones antes de transferir.

La compilación se realiza mediante GitHub Actions y publica el `.mcaddon` como artifact. Debe probarse en Minecraft; no se afirma compatibilidad verificada hasta importarlo y probarlo en el juego.

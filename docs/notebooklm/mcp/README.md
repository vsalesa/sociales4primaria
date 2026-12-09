# Gemini Notebook MCP

Configuración de referencia para el proyecto `global-run-241318` y el servidor oficial de Google. El cliente OAuth indicado para la conexión con ChatGPT se llama `notebooklm`.

## Conectar desde ChatGPT

En la configuración de una app MCP personalizada, indica el servidor y los parámetros de `conexion.json`. Usa el ID del cliente web `notebooklm` y configura su secreto solo en el campo seguro de ChatGPT. Registra en el cliente de Google Cloud la URL de redirección exacta que indique ChatGPT. Completa el consentimiento con una cuenta personal que ya haya abierto Gemini Notebook y prueba una consulta de solo lectura, como listar cuadernos.

El archivo de referencia identifica los parámetros públicos de la conexión. La autorización y la disponibilidad de las herramientas en ChatGPT se comprueban después de conectar la app.

## Alcance

El MCP gestiona cuadernos y fuentes. Los recursos de Studio, como el podcast, el vídeo y las infografías, se generan y exportan desde la interfaz de NotebookLM.

- [Documentación del servidor MCP de Google](https://developers.google.com/notebook/docs/mcp)
- [Autenticación para apps de ChatGPT](https://developers.openai.com/apps-sdk/build/auth)
client_id: 816798510140-ea8k7epf7rjlq1v28hm9ff5m1ore12ds.apps.googleusercontent.com

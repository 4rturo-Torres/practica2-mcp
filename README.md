Actividad A: Observar el protocolo con el MCP Inspector

### Datos de la inicialización
Al revisar el mensaje `INITIALIZE` en el Inspector, se obtuvieron los siguientes datos:
* Versión propuesta por el cliente: `2025-11-25`
* Versión aceptada por el servidor: `2025-11-25`
* Identidad del servidor (`serverInfo`): `secure-filesystem-server` (versión `2.4.1`)
* Capacidades del servidor: Declaró soporte para `tools` (con `listChanged: true`) y `resources` (con `listChanged: true`).
* Capacidades del cliente (Inspector): Declaró soporte para `sampling`, `elicitation`, `roots`, `tasks` y varias `extensions`.
* Mensaje del Servidor al Cliente: `roots/list` (El servidor le preguntó al cliente cuáles son sus directorios raíz permitidos, y el cliente respondió con un arreglo vacío).

### Tabla de mensajes (Historial del Inspector)
| Dirección | Método / Acción | Tipo de mensaje | ID |
| :--- | :--- | :--- | :--- |
| Cliente → Servidor | `initialize` | Solicitud | 0 |
| Servidor → Cliente | (Respuesta a initialize) | Respuesta | 0 |
| Cliente → Servidor | `notifications/initialized` | Notificación | N/A |
| Cliente → Servidor | `resources/list` | Solicitud | 1 |
| Servidor → Cliente | (Respuesta de resources) | Respuesta | 1 |
| Cliente → Servidor | `tools/list` | Solicitud | 2 |
| Servidor → Cliente | (Respuesta de tools) | Respuesta | 2 |
| Cliente → Servidor | `resources/templates/list` | Solicitud | 3 |
| Servidor → Cliente | (Respuesta de templates) | Respuesta | 3 |
| Servidor → Cliente | `roots/list` | Solicitud | 0 |
| Cliente → Servidor | (Respuesta de roots) | Respuesta | 0 |
| Cliente → Servidor | `tools/call` (list_directory) | Solicitud | 4 |
| Servidor → Cliente | (Resultado de la herramienta) | Respuesta | 4 |

![Inspector conectado](evidencias/01_conectado.png)
![Llamada a herramienta](evidencias/02_llamada_herramienta.png)
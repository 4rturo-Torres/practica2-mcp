# Práctica 2: Ver el protocolo MCP por dentro

## 1. Descripción
Esta práctica consistió en analizar el protocolo Model Context Protocol (MCP) a bajo nivel. Se utilizó el MCP Inspector para observar los mensajes JSON-RPC 2.0, y luego se desarrolló un cliente mínimo en Node.js (sin dependencias) para comunicarse directamente con un servidor `filesystem`. El sistema operativo utilizado fue Windows, con Node.js v26.13.1, el Inspector v2.17.0 y el servidor `secure-filesystem-server` v2.4.1.

## 2. Requisitos y reproducción
Para reproducir esta práctica se necesita Node.js 22.19 o superior y Git.

**Pasos:**
1. Clonar el repositorio.
2. Ejecutar `npm install` (no requiere dependencias externas, pero es buena práctica).
3. Para la Actividad A, ejecutar: `npx -y "@modelcontextprotocol/inspector" --config mcp.json`
4. Para las Actividades B y C, ejecutar: `node cliente_mcp.mjs`

## 3. Actividad A: Observar el protocolo con el MCP Inspector

### Datos de la inicialización
Al revisar el mensaje `INITIALIZE` en el Inspector, se obtuvieron los siguientes datos:
*   **Versión propuesta por el cliente:** `2025-11-25`
*   **Versión aceptada por el servidor:** `2025-11-25`
*   **Identidad del servidor (`serverInfo`):** `secure-filesystem-server` (versión `2.4.1`)
*   **Capacidades del servidor:** Declaró soporte para `tools` (con `listChanged: true`) y `resources` (con `listChanged: true`).
*   **Capacidades del cliente (Inspector):** Declaró soporte para `sampling`, `elicitation`, `roots`, `tasks` y varias `extensions`.
*   **Mensaje del Servidor al Cliente:** `roots/list` (El servidor le preguntó al cliente cuáles son sus directorios raíz permitidos, y el cliente respondió con un arreglo vacío).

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

## 4. Actividad B: Un cliente MCP mínimo

### Tabla de los 7 mensajes
| Dirección | Método / Contenido | Tipo de mensaje | ID |
| :--- | :--- | :--- | :--- |
| Cliente → Servidor | `initialize` | Solicitud | 1 |
| Servidor → Cliente | (Respuesta a initialize) | Respuesta | 1 |
| Cliente → Servidor | `notifications/initialized` | Notificación | N/A |
| Cliente → Servidor | `tools/list` | Solicitud | 2 |
| Servidor → Cliente | (Lista de herramientas) | Respuesta | 2 |
| Cliente → Servidor | `tools/call` (list_directory) | Solicitud | 3 |
| Servidor → Cliente | (Resultado con el archivo calificaciones.csv) | Respuesta | 3 |

### Descripción de la herramienta `list_directory`
*   **Descripción:** Lista los archivos y directorios que están directamente dentro de una ruta, marcando cada uno con `[FILE]` o `[DIR]`. Solo funciona dentro de los directorios permitidos.
*   **Parámetros (`inputSchema`):** Requiere un único parámetro obligatorio llamado `path` (tipo string), que es la ruta del directorio a listar (puede ser absoluta o relativa al directorio permitido).
*   **Anotaciones (`annotations`):** Indican que es una herramienta de solo lectura (`readOnlyHint: true`), idempotente (`idempotentHint: true`, es decir, ejecutarla varias veces da el mismo resultado), no destructiva (`destructiveHint: false`) y sin acceso a la red/entorno abierto (`openWorldHint: false`).

## 5. Actividad C: Ampliar la conversación

Se agregaron tres solicitudes al cliente antes de cerrar la conexión. El archivo `salida/traza.jsonl` final contiene 13 mensajes.

### Las dos respuestas fallidas (copiadas de la traza)

**1. Intento de lectura prohibida (`C:/Windows/win.ini`):**
```json
{"direccion":"SERVIDOR -> CLIENTE","mensaje":{"result":{"content":[{"type":"text","text":"Access denied - path outside allowed directories: C:\\Windows\\win.ini not in C:\\Users\\Admin\\Documents\\Universidad\\Ago - Dic 2026\\Desarrollo de Agentes Inteligentes\\Unidad 3\\practica2-mcp"}],"isError":true},"jsonrpc":"2.0","id":5}}
```

**2. Método que no existe (herramientas/inventada):
{"direccion":"SERVIDOR -> CLIENTE","mensaje":{"jsonrpc":"2.0","id":6,"error":{"code":-32601,"message":"Method not found"}}}

## 6. Actividad D: Comparar dos clientes

Característica	                                     Inspector	                                                Cliente mínimo
Nombre y versión del cliente (clientInfo)	     mcp-inspector (versión 2.17.0)	                        cliente-minimo (versión 1.0.0)
Versión del protocolo que propuso el cliente	     2025-11-25	                                                2025-06-18
Versión del protocolo que respondió el servidor	     2025-11-25	                                                2025-06-18
Capacidades que declaró el cliente	             sampling, elicitation, roots, tasks y varias extensions	{} (Ninguna capacidad especial)
¿El servidor envió una solicitud al cliente? ¿Cuál?  Sí, roots/list	                                        No envió ninguna solicitud.

** Explicación del comportamiento y el experimento
El Inspector declaró muchas capacidades (como roots), por lo que el servidor se sintió en la libertad de preguntarle cosas (como roots/list). Nuestro cliente mínimo declaró un objeto de capacidades vacío {}, por lo que el servidor supo que no debía intentar pedirle nada especial, limitándose a responder a sus solicitudes.

Experimento (Versión inexistente):
Al cambiar el protocolVersion a '1999-01-01', el servidor respondió con la versión 2025-06-18. Esto demuestra que, aunque el cliente pida una versión del protocolo que no existe, el servidor responde con la versión que él soporta. El cliente debe ser capaz de negociar o adaptarse a la versión que el servidor le impone.

## 7. Actividad E: Diagrama de Secuencia

```mermaid
sequenceDiagram
    participant C as Cliente
    participant S as Servidor

    Note over C,S: Fase 1: Inicialización
    C->>S: initialize (id 1)
    S-->>C: result (versión, capacidades, serverInfo) (id 1)
    C-)S: notifications/initialized

    Note over C,S: Fase 2: Operación (Solicitudes exitosas)
    C->>S: tools/list (id 2)
    S-->>C: result (lista de herramientas) (id 2)
    C->>S: tools/call (list_directory) (id 3)
    S-->>C: result (archivo calificaciones.csv) (id 3)
    C->>S: tools/call (read_text_file) (id 4)
    S-->>C: result (contenido del CSV) (id 4)

    Note over C,S: Fase 2.5: Operación (Errores)
    C->>S: tools/call (read_text_file, ruta prohibida) (id 5)
    S-->>C: result (con isError: true) (id 5)
    C->>S: herramientas/inventada (id 6)
    S-->>C: error (-32601, Method not found) (id 6)

    Note over C,S: Fase 3: Cierre
    C-)S: (Cierra el stdin del proceso)
    Note over S: El servidor termina su ejecución
```

## 8. Problemas encontrados

Problema: El Inspector no encontraba el archivo mcp.json al iniciar.
Solución: Se había creado por error dentro de la carpeta datos. Se movió a la carpeta raíz practica2-mcp y funcionó.

Problema: El archivo cliente_mcp.mjs no se encontraba al ejecutarlo con Node.
Solución: Se verificó que estuviera guardado en la raíz de la práctica y no dentro de subcarpetas.

## 9. Fuentes
Documentación oficial de Model Context Protocol (MCP).
Estándar JSON-RPC 2.0.

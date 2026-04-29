# Automatización multiplataforma del navegador con HuBrowser MCP Server

👉 [¿Qué es el protocolo MCP?](./what_is_mcp)

HuBrowser MCP Server permite automatización sólida y preparada para empresa tanto en escritorio como en móvil.

## Funciones clave

- **Rápido y ligero**: usa árboles de accesibilidad para automatización eficiente y fiable
- **Amigable para LLM**: acceso estructurado a datos, sin depender de visión artificial ni píxeles
- **Acciones deterministas**: evita la ambigüedad típica de los enfoques basados en capturas
- **Modos flexibles**: soporta snapshot de accesibilidad y modo vision
- **Preparado para empresa**: configuración fina, perfiles persistentes o aislados y buena gestión de sesiones

## Por qué elegir HuBrowser MCP Server

HuBrowser MCP Server lleva la automatización del navegador un paso más allá, apoyándose en lo mejor del ecosistema MCP actual.

- **Realmente local y privado**: corre íntegramente en tu máquina y no saca datos fuera del navegador
- **Integración natural**: aprovecha tu entorno actual, con sesiones, marcadores y ajustes ya presentes
- **Análisis de contenido con IA**: búsqueda semántica y extracción de texto integrada para entender páginas con contexto
- **Contexto entre pestañas**: coordina acciones entre múltiples pestañas y flujos complejos
- **HTTP con streaming**: comunicación rápida y en tiempo real entre navegador y asistentes de IA
- **IA acelerada con SIMD**: operaciones vectoriales hasta 8 veces más rápidas para matching y búsqueda semántica
- **Más de 20 herramientas de automatización**: desde capturas y red hasta marcadores e historial
- **Acceso amplio a Chrome APIs**: permite casos avanzados que van más allá de la automatización habitual

## En qué destaca frente a otras opciones

| Función                                | Otras opciones   | HuBrowser MCP Server                                  |
| -------------------------------------- | ---------------- | ----------------------------------------------------- |
| Integración con el navegador           | Proceso separado | Usa tu navegador de forma nativa                      |
| Estado de login                        | Requiere relogin | Reutiliza tu sesión                                   |
| Privacidad                             | Puede usar cloud | 100% local                                            |
| Acceso API                             | Limitado         | Chrome APIs + Extension API + API propia de HuBrowser |
| Velocidad de arranque                  | Lenta            | Inmediata                                             |
| Búsqueda semántica                     | No               | Sí                                                    |
| Análisis de contenido                  | Básico           | Impulsado por IA                                      |
| Automatización entre pestañas/ventanas | Limitada         | Sí                                                    |

## Casos de uso avanzados

- **Resumen y dibujo con IA**: deja que un LLM resuma páginas o controle herramientas como Excalidraw
- **Inyección automatizada de estilo o script**: modifica estilos o añade scripts al instante
- **Captura de peticiones de red**: monitoriza tráfico para depuración o extracción de datos
- **Análisis del historial**: usa IA para entender y resumir tu historial de navegación
- **Gestión de marcadores**: organiza, añade o elimina marcadores por código
- **Conversaciones con páginas web**: traduce, resume o interactúa con el contenido en lenguaje natural

## Preparado para evolucionar

HuBrowser MCP Server sigue evolucionando. Entre las mejoras previstas están autenticación, automatización de workflows, grabación/reproducción y soporte ampliado de navegador.

## Perfiles de usuario

- **Persistent**: guarda datos de sesión y login entre ejecuciones
- **Isolated**: cada sesión es efímera y se limpia al terminar; ideal para pruebas y automatización

## Acciones disponibles

- Cuando das permisos de administración al servidor, puedes controlar el navegador por MCP casi como si lo manejaras localmente.
- Soporta prácticamente todas las [Chrome Extension APIs](https://developer.chrome.com/docs/extensions/reference/api); en muchos casos basta con cambiar `chrome.tabs.create` por `hubrowser.tabs.create`.

### Modo árbol HTML (por defecto)

- Accede al árbol HTML igual que en la consola del navegador, sustituyendo `window.document` por `hubrowser.document`.

### Vision Mode

- Usa capturas de pantalla para interacciones visuales. Es ideal para modelos que operan con coordenadas X/Y.

### 📊 Gestión del navegador

- `navigate`: Navigate to URLs and control viewport
- `back`: Browser navigation control
- `forward`: Browser navigation control
- `get_windows`: List all browser windows
- `get_tabs`: List all browser tabs
- `close_windows`: Close specific windows
- `close_tabs`: Close specific tabs

### 📸 Capturas y modo visual

### 🌐 Monitorización de red

- `net_capture_start/stop`: webRequest API network capture
- `net_debugger_start/stop`: Debugger API with response bodies
- `net_request`: Send custom HTTP requests
- `net_requests`: Monitor network activity

### 🔍 Consulta de contenido

- Búsqueda semántica y extracción inteligente de texto (consulta la documentación de herramientas)
- `get_screenshot`: captura avanzada de pantalla en modo snapshot o vision, con soporte para elementos concretos, página completa y tamaños personalizados

### 🎯 Interacción

- `click_element`: Click elements using CSS selectors
- `fill_or_select`: Fill forms and select options
- `keyboard`: Simulate keyboard input and shortcuts
- `click`, `drag`, `hover`, `type`, `select_option`, `press_key`: Element-level actions

### 📚 Gestión de datos

- `history`: Search browser history with time filters
- `bookmark_search`: Find bookmarks by keywords
- `bookmark_add`: Add new bookmarks with folder support
- `bookmark_delete`: Delete bookmarks

### Utilidades y otras acciones

- `file_upload`, `handle_dialog`, `pdf_save`, `console_messages`, `install`, `close`, `resize`
- `screen_capture`, `screen_move_mouse`, `screen_click`, `screen_drag`, `screen_type`: Vision mode actions

### Esperas y workflow

- `wait_for`: Wait for elements or events

Cada acción está pensada para automatización robusta y de nivel empresarial, tanto en flujos basados en accesibilidad como en vision.

HuBrowser MCP aporta automatización del navegador sólida, escalable y compatible con LLM para casos empresariales reales.

---

**¿Quieres ver HuBrowser MCP en funcionamiento?**

Explora un conjunto potente de herramientas pensado para control real del navegador y extracción de datos. Si quieres la lista completa y actualizada, contáctanos.

Solicita una demo: [hi@selfreason.com](mailto:hi@selfreason.com)

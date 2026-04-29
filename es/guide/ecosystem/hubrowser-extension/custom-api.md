# 🔧 API personalizada (opcional)

**💡 Recomendado para la mayoría:** usa la [membresía de HuBrowser](https://hubrowser.com/es/guide/basics/membership). Es más rápida, más estable y suele salir mejor de precio.

**Opción avanzada:** si necesitas control total, tienes requisitos de cumplimiento o quieres experimentar, puedes configurar la extensión de HuBrowser para usar tu propia API de IA.

Haz clic en el botón **"API Config"** de la parte superior de la extensión para configurar tus claves.

## 🎯 Por qué usar tu propia API

### ✅ **Control total**

Puedes usar el proveedor que prefieras: ChatGPT, Claude, Gemini, DeepSeek o cualquier API compatible con OpenAI.

### 🔒 **Máxima privacidad**

Si usas modelos de IA locales, puedes funcionar por completo en el dispositivo y sin conexión. Además, puedes inspeccionar el tráfico de red para comprobar que las peticiones van directamente a tu proveedor y que **no pasan por nuestros servidores**.

### 💰 **Costes claros**

- **Suele costar más** que la membresía de HuBrowser, porque esa opción aprovecha optimizaciones y acuerdos de volumen.
- Aun así, normalmente **sale más barato** que usar la API con otras soluciones de IA agentiva.
- Tienes **visibilidad total** sobre tu consumo y tu coste.

### 🧪 **Pruebas y comparación**

Te permite comparar de forma objetiva distintos modelos, proveedores y soluciones según tu caso de uso.

## 🚀 Configuraciones compatibles

Puedes usar cualquiera de estos proveedores:

- **OpenAI API** - GPT-4, GPT-4o, GPT-3.5, GPT-4o-mini
- **Anthropic Claude API** - Claude 3.5 Sonnet, Claude 3 Opus, Claude 3 Haiku
- **Google Gemini API** - Gemini Pro, Gemini Ultra
- **DeepSeek API** - DeepSeek Chat, DeepSeek Coder
- **Cualquier API compatible con OpenAI** - Groq, Together AI, Perplexity, etc.
- **Modelos locales** - Ollama, LM Studio, Jan, etc.

## 🔨 Cómo configurarla

### Paso 1: consigue tu clave API

Obtén una clave API del proveedor que vayas a usar:

- **OpenAI**: [platform.openai.com](https://platform.openai.com/api-keys)
- **Anthropic**: [console.anthropic.com](https://console.anthropic.com/)
- **Google**: [aistudio.google.com](https://aistudio.google.com/app/api-keys)
- **DeepSeek**: [platform.deepseek.com](https://platform.deepseek.com/)
- La página de claves API de cualquier otro proveedor

### Paso 2: abre API Config

1. Haz clic en el icono de **HuBrowser Extension** en la barra del navegador
2. Haz clic en el botón **"API Config"** de la parte superior
3. Introduce tu configuración

### Paso 3: rellena los datos

Completa estos campos:

- **API Endpoint** - URL base de la API (por ejemplo, `https://api.openai.com/v1`)
- **API Key** - Tu clave personal
- **Model Name** - El modelo concreto que quieres usar

### Paso 4: guarda y prueba

Pulsa **Save** y lanza un comando para comprobar que todo funciona.

## 💡 Buenas prácticas

### Elige modelos recientes

- **Tareas complejas** (automatización, programación) → usa modelos grandes como GPT-5 o Claude Sonnet
- **Privacidad crítica** → usa modelos locales con Ollama

### Controla el consumo

Revisa el coste en el panel de tu proveedor. Nuestras optimizaciones ayudan a gastar menos tokens, pero el uso intensivo termina sumando.

### Límites de uso

Ten en cuenta los límites de tu proveedor. Si te topas con ellos, puedes:

- Pasarte a la membresía de HuBrowser (tenemos límites más amplios)
- Subir de plan en tu proveedor de API
- Espaciar más los comandos

## 🔐 Privacidad y seguridad

### Tus datos siguen siendo tuyos

Cuando usas tu propia API:

- Las peticiones van **directamente** a tu endpoint configurado
- **No se envían datos** a los servidores de HuBrowser
- Puedes comprobarlo tú mismo inspeccionando el tráfico de red

### Seguridad verificable

La extensión es de código abierto, así que puedes:

- Revisar el código en [GitHub](https://github.com/HuBrowser/HuBrowser-extension)
- Inspeccionar las peticiones desde las DevTools del navegador
- Confirmar que no hay transmisiones inesperadas

### Requisitos de residencia de datos

Es una buena opción si necesitas cumplir con:

- GDPR requirements
- Corporate data policies
- Government regulations
- Industry-specific compliance

## 📊 Comparativa: API personalizada vs membresía de HuBrowser

| Característica         | API personalizada         | Membresía de HuBrowser        |
| ---------------------- | ------------------------- | ----------------------------- |
| **Privacidad**         | 🟢 Máxima (local/directa) | 🟡 Estándar (cifrada)         |
| **Velocidad**          | 🟡 Depende del proveedor  | 🟢 Infraestructura optimizada |
| **Coste**              | 🟡 Pago por token         | 🟢 Precio mensual fijo        |
| **Configuración**      | 🟡 Manual                 | 🟢 Instantánea                |
| **Elección de modelo** | 🟢 Libre                  | 🟡 Selección curada           |
| **Soporte**            | 🟡 Autoservicio           | 🟢 Soporte prioritario        |

## ❓ Solución de problemas

### Error "Invalid API Key"

- Comprueba que la clave esté copiada correctamente
- Verifica que sigue activa en el panel del proveedor
- Asegúrate de tener la facturación habilitada si es una API de pago

### Error "Model Not Found"

- Comprueba que el nombre del modelo coincide exactamente
- Revisa que tu plan tenga acceso a ese modelo
- Si usas modelos locales, confirma que ya lo has descargado (`ollama list`)

### Respuestas lentas

- Revisa tu conexión si usas APIs en la nube
- Prueba un modelo más pequeño o rápido
- Si usas modelos locales, comprueba que tienes RAM suficiente

### Timeout de conexión

- Verifica que la URL del endpoint sea correcta
- Comprueba que el firewall no esté bloqueando la conexión
- Si usas Ollama, asegúrate de que está activo (`ollama serve`)

## 🤝 ¿Necesitas ayuda?

- **Documentación**: consulta la documentación oficial del proveedor
- **Soporte**: escríbenos si necesitas despliegues personalizados para empresa

---

**Si quieres tener el control total de tu IA,** configura tu propia API y usa la extensión de HuBrowser a tu manera. 🚀

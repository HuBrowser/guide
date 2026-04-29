# 📋 Productos y valor clave

## 🚀 Valor clave

Aquí tienes un resumen seleccionado de las funciones exclusivas de nuestros productos.

- **🌐 Browser**
- **👤 Usuarios generales**: un pago único para navegar más rápido y con más privacidad durante años. En la era de la IA, el valor de los datos personales sigue subiendo. El bloqueo de anuncios con IA deja las páginas más limpias y la navegación más enfocada.
- **⚙️ Usuarios avanzados**: el soporte para plugins y varias ventanas mejora mucho la productividad en teléfonos y tablets. El autocompletado con IA, las preguntas inteligentes, el aumento de volumen, el control de velocidad de video y más hacen las tareas diarias más rápidas y cómodas.
- **🔒 Organizaciones centradas en la privacidad**: el chat P2P mantiene la comunicación segura. HuBrowser pasó años limpiando a fondo el código de rastreo dentro del motor del navegador. A día de hoy es el único canal que logra una conectividad realmente sin rastreo.
- **⚡ Usuarios de automatización web**: HuBrowser controla la automatización nativa directamente desde el kernel del navegador. Las demás soluciones dependen del protocolo CDP que Google creó para pruebas hace más de una década. Tiene más límites, es más fácil de detectar y bloquear, y además resulta más lento e inestable.
- **📱 Usuarios de automatización en Android**: HuBrowser conecta el navegador con interfaces del sistema Android de forma inteligente. Por eso es la única solución universal de automatización móvil. Las demás dependen de ADB y exigen configuración compleja, hardware dedicado o permisos de desarrollador.
- **👨‍💻 Desarrolladores**: la IA permite que cualquiera cree apps, pero la distribución móvil está llena de puertas, revisiones y comisiones. HuBrowser soporta apps web y extensiones de forma nativa en móvil, así que puedes distribuirlas de inmediato a usuarios de todo el mundo sin adaptaciones especiales.
- **🔩 Usuarios de hardware**: como OS completo, puede desplegarse en teléfonos, tablets, escritorios, TVs, juguetes y más, manteniendo una experiencia unificada. Soporta plugins y apps web de forma nativa, es compatible de manera indirecta con apps Android y Linux, y puede manejar apps de Windows y Mac mediante scripting.
- **💡 SelfReason Offline AI**:
- La primera app de Android con soporte para IA multimodal offline
- En el futuro se centrará en datos sensibles, como tarjetas de crédito, para complementar a los modelos en la nube
- Permite a organizaciones centradas en la privacidad completar flujos de automatización totalmente offline
- **🛡️ Middle Monitor**:
- Instalación con un toque y visibilidad en tiempo real de a qué servidores envía datos cada app de tu Android
- El bloqueo inteligente reduce mucho la publicidad en apps móviles
- Ayuda a empresas y particulares a gestionar mejor la seguridad de sus dispositivos y datos móviles

> Si tienes dudas sobre cualquiera de estas funciones, pregúntanos cuando quieras.

## 🏗️ Vista general de productos

Haz clic en los bloques de producto para ir directamente a su presentación.

```mermaid
flowchart TB
%% Top layer - AI Services
SRAI["🧠 SelfReason Cloud"]
AWS["☁️ AWS"]

%% Inside AWS
Bedrock["Amazon Bedrock<br/>AgentCore"]
Nova["Amazon Bedrock<br/>Nova"]

AWS --> Bedrock
AWS --> Nova

%% Middle layer - Load Balancer
LB["⚖️ Load Balancer"]

LB --> SRAI
LB --> AWS

%% Web-based Applications
HBExt["🧩 HuBrowser Extension"]
HBDesktop["💻 HuBrowser Desktop<br/>(Coming Soon)"]
SRWeb["🌐 SelfReason Web App"]
SRDesktop["💻 SelfReason Desktop"]
SRBot["🤖 SelfReason Telegram Bot"]

HBExt --> LB
HBDesktop -.-> LB
SRWeb --> SRAI
SRDesktop --> SRAI
SRBot --> SRAI

%% Clickable links for web apps
click HBExt "/guide/ecosystem/hubrowser-extension" "HuBrowser Extension"
click SRWeb "/guide/ecosystem/selfreason/webapp" "SelfReason Web App"
click SRDesktop "/guide/ecosystem/selfreason/desktop" "SelfReason Desktop"
click SRBot "/guide/ecosystem/selfreason/telegram" "SelfReason Telegram Bot"

%% Android Apps Ecosystem in a grid layout
subgraph AndroidApps["📱 Android App Ecosystem (Interconnected)"]
direction TB
subgraph Row1[" "]
direction LR
HBAndroid["HuBrowser"]
SRAndroid["SelfReason Edge AI"]
MM["Middle Monitor"]
end
subgraph Row2[" "]
direction LR
Lucky["Lucky Launcher"]
Space["Space Manager"]
Parrot["Parrot Assistant"]
end
subgraph Row3[" "]
direction LR
Fantasy["Fantasy Player"]
Money["Money Downloader"]
end
end

HBAndroid --> LB
HBAndroid --> SRAndroid
SRAndroid --> SRAI

%% Clickable links for Android apps
click HBAndroid "/guide/basics" "HuBrowser"
click SRAndroid "/guide/ecosystem/selfreason/android" "SelfReason Android"
click MM "/guide/ecosystem/middle-monitor" "Middle Monitor"
click Lucky "/guide/ecosystem/lucky-launcher" "Lucky Launcher"
click Space "/guide/ecosystem/space-manager" "Space Manager"
click Parrot "/guide/features/parrot-assistant" "Parrot Assistant"
click Fantasy "/guide/ecosystem/fantasy-player" "Fantasy Player"
click Money "/guide/ecosystem/money-downloader" "Money Downloader"

%% Legend
subgraph Legend["Legend"]
direction LR
L1["🟣 Cross-platform/Desktop Apps"]
L2["🟢 Android Apps"]
end

%% Styling
classDef webApp fill:#7A56D6,stroke:#5a3ca6,color:#fff
classDef webAppComing fill:#7A56D6,stroke:#5a3ca6,color:#fff,stroke-dasharray: 5 5
classDef middleware fill:#4A90E2,stroke:#2a70c2,color:#fff
classDef ai fill:#ffffff,stroke:#000000,color:#000000
classDef cloud fill:#FF9500,stroke:#df7500,color:#fff
classDef androidApp fill:#3DDC84,stroke:#2db56e,color:#000
classDef androidAppsBox fill:#f0f0f0,stroke:#3DDC84,stroke-width:3px,color:#000
classDef legendBox fill:#f9f9f9,stroke:#ccc,color:#666
classDef invisible fill:none,stroke:none

class HBExt,SRWeb,SRDesktop,SRBot webApp
class HBDesktop webAppComing
class HBAndroid,SRAndroid,MM,Lucky,Space,Parrot,Fantasy,Money androidApp
class AndroidApps androidAppsBox
class LB middleware
class SRAI ai
class AWS,Bedrock,Nova cloud
class L1,L2 legendBox
class Row1,Row2,Row3 invisible
```

## Más información

- [🌟 Funciones en profundidad](https://hubrowser.com/es/guide/features)
- [🔖 Dynamic Bookmarks](https://hubrowser.com/es/guide/features/dynamic-bookmarks)
- [💡 IA offline (SelfReason)](https://hubrowser.com/es/guide/ecosystem/selfreason)
- [🤖 Automatización con AI Agent](https://hubrowser.com/es/guide/features/parrot-assistant/agent)
- [❓ ¿Por qué importa el navegador?](https://hubrowser.com/es/guide/how/browser-importance)
- [⚡ ¿Qué tan rápido es HuBrowser?](https://hubrowser.com/es/guide/how/fast)
- [👑 Hazte Pro](./membership)

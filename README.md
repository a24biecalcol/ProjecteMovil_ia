# VisionAI Local 📱🤖

**VisionAI Local** es una aplicación móvil híbrida e inteligente de **visión por computador on-device** (ejecución 100% local y offline). Utiliza **TensorFlow.js** para realizar inferencias en tiempo real directamente en la GPU del teléfono móvil a través de WebGL, lo que garantiza privacidad, nula latencia de red y funcionamiento sin conexión a Internet.

El proyecto está construido con un stack moderno basado en **Ionic/Vue 3**, **Vuetify**, **TypeScript** y empaquetado para plataformas móviles mediante **Capacitor**.

---

## ✨ Características Principales

1. **Detección de Objetos en Tiempo Real (COCO-SSD)**: 
   * Detecta y rastrea hasta 80 clases de objetos cotidianos simultáneamente.
   * Dibuja cajas de delimitación (*bounding boxes*) personalizadas con etiquetas de confianza sobre un *canvas overlay* responsive.
   * Utiliza la arquitectura **MobileNet v2** como extractor de características, optimizada para procesadores móviles.
2. **HUD Cyberpunk / Glassmorphic**:
   * Interfaz de usuario inmersiva con temática oscura, gradientes de color eléctrico y animaciones sutiles.
   * **Telemetría de rendimiento**: Panel superior con monitorización en tiempo real de los frames por segundo (**FPS**) y la latencia del modelo en milisegundos (**ms**).
3. **Síntesis de Voz (Text-to-Speech)**:
   * Locución automática de objetos detectados de forma inteligente (evitando bucles repetitivos de voz).
   * Soporte multilingüe seleccionable desde la interfaz para **Catalán (CAT)**, **Español (ESP)** e **Inglés (ENG)**.
4. **Galería de Capturas Local (Snapshots)**:
   * Captura escaneos instantáneos que fusionan la imagen de la cámara con el trazado de las cajas de IA.
   * Guardado automático con fecha y hora en el dispositivo con persistencia mediante `localStorage`.
   * Visualización tipo carrusel y borrado de capturas individuales.

---

## 🛠️ Stack Tecnológico

* **Frontend**: Vue 3 (Composition API), Vite, Vuetify 3 (Material Design), TypeScript, SASS.
* **Inteligencia Artificial (On-Device)**: TensorFlow.js, Modelo pre-entrenado COCO-SSD (Lite MobileNet v2).
* **Entorno Mobile**: Capacitor Core, Capacitor CLI, Capacitor Android.
* **Entorno de Compilación**: Gradle + Java OpenJDK 21.

---

## 📁 Estructura del Proyecto

```text
ProjecteIA/
├── frontend/                  # Código fuente de la aplicación Vue
│   ├── android/               # Proyecto nativo de Android (generado por Capacitor)
│   ├── jdk/                   # JDKs locales (incluye Zulu JDK 21 para compilación)
│   ├── public/                # Recursos estáticos públicos (favicon, etc.)
│   ├── src/
│   │   ├── assets/            # Logos e imágenes estáticas
│   │   ├── components/
│   │   │   ├── AIVision.vue   # Componente principal de la cámara e IA
│   │   │   └── LoginForm.vue  # Formulario de autenticación
│   │   ├── plugins/           # Configuración de Vuetify y plugins
│   │   ├── styles/            # Variables globales SASS
│   │   ├── App.vue            # Componente raíz
│   │   └── main.ts            # Punto de entrada de la aplicación
│   ├── build_apk.ps1          # Script automatizado de compilación de APK en Windows
│   ├── package.json           # Dependencias y scripts de ejecución
│   └── vite.config.mts        # Configuración de empaquetado Vite
├── PROMPTS.md                 # Registro de prompts de desarrollo e inferencia
├── SPEC.md                    # Especificación técnica y flujo de datos
└── README.md                  # Este archivo de documentación
```

---

## 🚀 Instalación y Desarrollo Local

### Requisitos Previos
* **Node.js** (v18.x o superior)
* **Android SDK** (Configurado en la ruta por defecto de tu sistema: `C:\Users\<tu-usuario>\AppData\Local\Android\Sdk`)

### 1. Clonar e Instalar Dependencias
Accede a la carpeta del frontend e instala los paquetes necesarios:
```bash
cd frontend
npm install
```

### 2. Ejecutar Servidor de Desarrollo (Navegador)
Inicia el entorno de desarrollo web en local:
```bash
npm run dev
```
*Abre la dirección `http://localhost:5173` en tu navegador. Nota: para que la cámara funcione, el navegador requiere acceso por HTTPS o mediante `localhost`.*

---

## 🤖 Compilación a Dispositivo Móvil (Generar APK)

Hemos diseñado un pipeline automatizado en Windows para que puedas compilar la aplicación a formato nativo `.apk` con un solo comando. El script configura el entorno de ejecución, sincroniza los cambios de la web y compila el binario.

Ejecuta el siguiente comando en tu terminal de PowerShell desde la carpeta `frontend/`:

```powershell
powershell -ExecutionPolicy Bypass -File build_apk.ps1
```

### ¿Qué hace este script?
1. Configura temporalmente la variable de entorno `$env:JAVA_HOME` apuntando al JDK 21 local (`/jdk/zulu21.38...`), requerido por el Gradle de Capacitor 8.
2. Compila la aplicación web (`npm run build`) para generar la carpeta de producción `/dist`.
3. Sincroniza y copia los recursos a la carpeta nativa de Android (`npx cap sync android`).
4. Compila el código nativo mediante `./gradlew assembleDebug` en la carpeta `android`.

---

## 📂 Archivo Ejecutable Generado

Una vez que la compilación termine con éxito (`BUILD SUCCESSFUL`), encontrarás el archivo ejecutable de la aplicación en la siguiente ruta:

📦 **`frontend/android/app/build/outputs/apk/debug/app-debug.apk`**

*Solo tienes que copiar este archivo `.apk` a tu dispositivo Android (o enviártelo por correo/mensajería) e instalarlo directamente en tu teléfono para probar la aplicación en tiempo real.*

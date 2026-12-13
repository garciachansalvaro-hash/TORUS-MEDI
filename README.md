# TORUS (Sistema MEDI) — Firmware ESP32 y App Android

Repositorio oficial del código fuente del proyecto **TORUS** (sistema electrónico y aplicación **MEDI**): una lámpara de escritorio telescópica orientada al estudio sin distracciones, con bloqueo físico para smartphone, iluminación circadiana adaptativa, modos de dinámica de aula y comunicación afectiva sin pantallas mediante código Morse.

---

## Estructura del repositorio

```text
.
├── firmware_esp32/                      # Firmware modular en C++ / Arduino para WeMos D1 Mini ESP32
│   ├── firmware_esp32.ino               # Bucle principal no bloqueante, servidor HTTP/WS y máquina de estados
│   ├── config.h                         # Mapa de pines verificado, límites de seguridad y paleta de colores
│   ├── types.h                          # Estructuras de datos, enums de modos y estado global
│   ├── sensors.h                        # Lectura y filtrado de HC-SR04, BH1750, Hall 3144 y encoder EC11
│   ├── light_fx.h                       # Motor de efectos y renderizado del aro WS2812B (32 LEDs)
│   ├── buzzer.h                         # Control LEDC PWM del zumbador pasivo y tonos/Morse
│   ├── storage.h                        # Persistencia de configuración en memoria no volátil (NVS)
│   ├── protocol.h                       # Protocolo JSON para telemetría y comandos WebSocket (4 Hz)
│   ├── web_ui.h                         # Interfaz Web App Progresiva (PWA) embebida en el ESP32
│   └── README_ARDUINO.md                # Guía de compilación y librerías en Arduino IDE
│
├── android_app/                         # Aplicación nativa Android (Kotlin + WebView offline)
│   ├── app/src/main/java/com/medi/lamp/MainActivity.kt
│   ├── app/src/main/assets/www/         # Interfaz PWA empaquetada para arranque offline y Modo Demo
│   ├── app/src/main/res/                # Recursos gráficos, tema y network_security_config.xml
│   ├── app/build.gradle.kts             # Configuración del módulo Android
│   └── README_ANDROID_GITHUB.md         # Guía de compilación del APK con GitHub Actions
│
├── .github/workflows/
│   └── build_apk.yml                    # Pipeline CI/CD de GitHub Actions para compilar el APK automáticamente
│
└── INSTRUCCIONES_USO_FUNCIONAMIENTO.md  # Manual completo de uso, modos y funcionamiento del prototipo
```

---

## Arquitectura del sistema

- **Microcontrolador:** WeMos D1 Mini ESP32 (Arduino ESP32 Core 3.x).
- **Red local sin nube:** SoftAP Wi-Fi `MEDI-Lampara` (clave por defecto `medilamp`, IP `192.168.4.1`), servidor HTTP en puerto `80` y telemetría/comandos en tiempo real por WebSocket en puerto `81` (4 Hz).
- **Modos operativos:**
  1. **Modo 1 — Control por Altura (`HC-SR04`):** regulación cromática continua según la altura del aro telescópico.
  2. **Modo 2 — Circadiano adaptativo (`BH1750`):** ajuste automático de temperatura de color y brillo según la luz ambiental y las rutinas horarias.
  3. **Modo 3 — Manual y escenas:** selección libre de color, brillo y escenas predefinidas.
  4. **Modo 4 — Modo Clase:** gestión visual de turnos de debate y aviso silencioso de «levantar la mano».
  - **Transversal — Bloqueo de Estudio (`Hall 3144` + `SG90`):** al cerrar la tapa magnética con el móvil dentro, el pestillo bloquea físicamente la cápsula (`0°` cerrado / `35°` abierto), con desbloqueo físico de emergencia manteniendo el encoder 7 segundos.
  - **Comunicación afectiva:** LED 32 independiente para el estado de un amigo y telégrafo Morse por luz/sonido.

---

## Mapa de pines (ESP32)

| Componente | Pin ESP32 | Notas |
| :--- | :--- | :--- |
| Aro LEDs WS2812B (32 LEDs) | `IO16` | LEDs `0..30` lámpara principal, LED `31` estado del amigo |
| Microservomotor SG90 (pestillo) | `IO17` | Recorrido seguro limitado a `0°` (cerrado) – `35°` (abierto) |
| Sensor Hall A3144 | `IO18` | `INPUT_PULLUP` (`LOW` = tapa cerrada / imán detectado) |
| Zumbador pasivo piezoeléctrico | `IO19` | Canal LEDC PWM independiente |
| Luxómetro I2C BH1750 | `IO21` (SDA), `IO22` (SCL) | Muestreo a 4 Hz |
| Sensor ultrasónico HC-SR04 | `IO23` (TRIG), `IO34` (ECHO) | Divisor resistivo `1 kΩ / 2 kΩ` en `ECHO` |
| Encoder rotativo EC11 / KY-040 | `IO25` (CLK), `IO26` (DT), `IO27` (SW) | Control físico autónomo sin pantalla |

---

## Compilación y despliegue

### 1. Firmware ESP32
Consulta la guía paso a paso en [firmware_esp32/README_ARDUINO.md](firmware_esp32/README_ARDUINO.md).

Resumen de dependencias en **Arduino IDE** (`esp32` by Espressif Systems **v3.x**, placa `WEMOS D1 MINI ESP32`):
- `Adafruit NeoPixel` (≥ 1.12.3)
- `ESP32Servo` (≥ 3.0.5)
- `BH1750` (1.3.0)
- `ArduinoJson` (7.x)
- `WebSockets` by Markus Sattler / Links2004 (≥ 2.6.1)

### 2. Aplicación Android (APK)
La carpeta `android_app/` empaqueta la interfaz en una app nativa Android con enlace forzado a la red Wi-Fi local sin internet (`bindProcessToNetwork`) y **Modo Demo** offline.

El repositorio incluye el flujo [.github/workflows/build_apk.yml](.github/workflows/build_apk.yml) que compila automáticamente el APK (`MEDI-Lampara-APK`) en **GitHub Actions** sin instalar Android Studio localmente. Consulta los pasos en [android_app/README_ANDROID_GITHUB.md](android_app/README_ANDROID_GITHUB.md).

---

## Manual de uso

Toda la documentación funcional (arranque, gestos del encoder, modos, calibración y resolución de problemas) está disponible en [INSTRUCCIONES_USO_FUNCIONAMIENTO.md](INSTRUCCIONES_USO_FUNCIONAMIENTO.md).

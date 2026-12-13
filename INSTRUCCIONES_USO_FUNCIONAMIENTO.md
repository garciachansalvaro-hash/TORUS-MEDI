# Instrucciones de uso y funcionamiento — TORUS (Proyecto MEDI)

## 1. Descripción general y filosofía de uso

**TORUS** (desarrollado en el proyecto de MEDI, cuya red local y aplicación operan bajo el identificador `MEDI-Lampara` / **MEDI**) es una lámpara de escritorio telescópica con cápsula de bloqueo físico para el smartphone. Está concebida principalmente para estudiantes de **12–13 años** tanto en el escritorio doméstico como en el aula, con cuatro objetivos integrados en un solo objeto:

1. **Concentración sin distracciones:** guarda y bloquea físicamente el teléfono móvil en su cámara interna durante las sesiones de estudio.
2. **Acompañamiento lumínico circadiano:** adapta de forma automática la temperatura de color y el brillo según la luz ambiental y los horarios de descanso y despertar.
3. **Dinámica participativa en el aula:** gestiona turnos de debate y avisos visuales de «levantar la mano» sin interrupciones sonoras.
4. **Comunicación afectiva sin pantallas:** dedica un LED independiente al estado de un amigo y permite intercambiar mensajes codificados en Morse mediante luz o sonido.

El producto está pensado para funcionar **de forma totalmente autónoma** mediante sus controles físicos (dial encoder rotatorio, guías telescópicas, tapa magnética y sensores integrados), sin necesidad de usar el teléfono. Adicionalmente, dispone de una **conexión Wi-Fi 100 % local (sin nube)** que da acceso a la **Web App Progresiva (PWA)** y a la **App nativa Android** para configurar temporizadores, rutinas, escenas, debates y diccionario Morse.

---

## 2. Anatomía del producto y componentes interactivos

La siguiente tabla detalla las siete agrupaciones funcionales de **TORUS** y su papel durante el uso diario:

| N.º | Componente | Tecnología / Detalle | Función para el usuario |
| :--- | :--- | :--- | :--- |
| **01** | **Aro difusor LED 360°** | Aro RGB **WS2812B** de **32 LEDs** con difusor satinado | Los **LEDs 1–31** emiten la luz ambiental, de enfoque y de avisos; el **LED 32** (inferior) queda reservado de forma exclusiva para mostrar el estado emocional de un amigo. |
| **02** | **Anillo portador CNC y luxómetro** | Anillo metálico con sensor I2C **BH1750** | Acopla el aro luminoso a las barras telescópicas y mide en tiempo real la iluminancia ambiental (4 Hz) para el Modo Circadiano. |
| **03** | **Tapa magnética y sensor Hall** | Tapa superior imantada + sensor **Hall 3144** | Sella la cámara del smartphone; al cerrarla en los Modos 1–3 dispara automáticamente el bloqueo de estudio. |
| **04** | **Cámara interna anti-distracción** | Cavidad vertical acolchada en el cilindro | Aloja el teléfono móvil fuera de la vista durante las sesiones de estudio. |
| **05** | **Cuerpo, guías telescópicas y sensor de altura** | Aluminio anodizado con moleteado romboidal, doble guía deslizante y sensor ultrasónico **HC-SR04** | Permite elevar o bajar el aro difusor; en Modo 1 mide la altura entre **4 y 17 cm** (10 Hz, con filtro de mediana y suavizado EMA) para variar el color de forma continua. |
| **06** | **Dial encoder rotatorio mecanizado** | Ruleta física de aluminio con pulsador integrado | Control táctil completo sin pantallas: regula el brillo, cambia entre los 4 modos, activa avisos en clase, apaga/enciende el sistema y ejecuta el desbloqueo de emergencia. |
| **07** | **Núcleo ESP32, pestillo y base** | **Wemos D1 Mini ESP32**, servomotor **SG90**, zumbador pasivo y base lastrada | Procesa la lógica local, acciona el pestillo de bloqueo (**0° bloqueado / 35° abierto**), reproduce tonos de confirmación/Morse y alimenta el sistema a **5 V DC (USB-C)**. |

---

## 3. Puesta en marcha y opciones de conexión

### 3.1. Alimentación y secuencia de arranque
1. Coloca la lámpara sobre una superficie plana y estable, y conéctala a una fuente de alimentación de **5 V DC mediante USB-C**.
2. Al recibir corriente, **TORUS** ejecuta su secuencia automática de inicio:
   - Silencia el zumbador y carga desde la memoria no volátil (**NVS**) la configuración guardada (brillo máximo, umbrales lux, ángulos del pestillo, rutinas y diccionario Morse).
   - Comprueba el luxómetro **BH1750**, el sensor **HC-SR04** y el sensor **Hall 3144**.
   - Coloca el pestillo del servomotor **SG90** en posición abierta (**35°** por defecto).
   - Arranca en **Modo 1 (Altura)** y activa el punto de acceso Wi-Fi local.

### 3.2. Uso autónomo frente a conexión inalámbrica local
- **Uso autónomo (sin móvil):** desde el primer segundo puedes ajustar el brillo, alternar los 4 modos con el dial encoder, deslizar el aro para cambiar el color en Modo 1 o cerrar la tapa magnética para iniciar una sesión de estudio con la duración guardada.
- **Conexión Wi-Fi local (100 % sin internet):** para acceder al panel completo desde un móvil, tablet u ordenador:
  1. Conéctate a la red Wi-Fi **`MEDI-Lampara`** con la contraseña **`medilamp`** (ambas modificables en *Ajustes*).
  2. El dispositivo crea una red local en la dirección **`192.168.4.1`** con servidor HTTP (puerto `80`) y telemetría en tiempo real por WebSocket (puerto `81`).

### 3.3. Acceso mediante PWA o App nativa Android
- **Web App Progresiva (PWA):** conéctate a `MEDI-Lampara`, abre el navegador (por ejemplo, Chrome) y entra en **`http://192.168.4.1`**. Desde el menú del navegador puedes pulsar **«Instalar aplicación»** para añadirla a la pantalla de inicio en modo pantalla completa.
- **App nativa Android (`MEDI-Lampara.apk`):**
  - Enlaza de forma forzada el tráfico a la red Wi-Fi local mediante `bindProcessToNetwork` (sin requerir salida a internet), evitando que Android desvíe las peticiones al 4G/5G cuando el Wi-Fi del ESP32 no tiene internet.
  - Al conectarse, **sincroniza automáticamente el reloj interno** del ESP32 con la hora local del teléfono para las rutinas circadianas.
  - Incluye **Modo Demo** integrado y offline: si activas el interruptor **Modo Demo** (o pulsas *Activar Modo Demo* en el aviso sin conexión), puedes explorar y simular todas las pantallas, sensores (altura, lux y tapa magnética) y modos sin tener la lámpara conectada.

---

## 4. Control físico sin pantallas (Dial encoder)

El dial encoder lateral permite gobernar todas las funciones esenciales con una sola mano y sin mirar ninguna pantalla:

| Gesto físico | Acción ejecutada | Detalles y restricciones |
| :--- | :--- | :--- |
| **Girar** | Regula el brillo de la luz principal | Incrementos/decrementos continuos (paso de **6 unidades** entre brillo mínimo `10` y el límite máximo configurado). En **Modo 2 (Circadiano)** aplica un ajuste temporal de **±60** sobre la curva automática; en **Modo 3 (Manual)** se memoriza. Si hay una rampa de Dormir o Despertar en curso, el giro la cancela para darte control inmediato. |
| **1 clic corto** | Cambia de modo cíclicamente | Alterna en orden **Modo 1 (Altura) → Modo 2 (Circadiano) → Modo 3 (Manual) → Modo 4 (Clase)** con un breve destello cromático identificativo y un tono de confirmación. *Bloqueado durante una sesión de estudio.* |
| **2 clics rápidos** *(≤ 340 ms)* | Atajo directo de **Modo Clase** | En **Debate**, inicia la cuenta atrás o avanza al siguiente turno. En **Levantar mano** o desde cualquier otro modo (si no hay bloqueo de estudio), levanta o baja la mano en todo el aro al instante. |
| **Mantener 3 s** | Encender / Apagar el sistema | Pone en reposo los 32 LEDs, detiene el debate o mano levantada, abre el pestillo a 35° y reproduce tono de apagado/encendido. *Inhibido durante el Bloqueo de Estudio para permitir alcanzar el gesto de emergencia.* |
| **Mantener 7 s** *(solo en Estudio)* | **Desbloqueo físico de emergencia** | Durante una sesión de estudio bloqueada, a partir de **0,6 s** de pulsación continua los LEDs 1–31 se iluminan progresivamente en rojo/ámbar como barra de progreso acompañada de pitidos crecientes cada segundo (`1` a `6 s`). Al alcanzar los **7 s**, libera el pestillo de inmediato y restaura el modo previo. |

> Si pulsas con 1 o 2 clics mientras el **Bloqueo de Estudio** está activo, la lámpara emite un tono de aviso y recuerda mantener el encoder **7 segundos** en caso de necesitar una apertura de emergencia.

---

## 5. Modos de funcionamiento

**TORUS** integra **4 modos operativos** principales más un estado transversal de **Bloqueo de Estudio** (disponible desde los Modos 1, 2 y 3).

### 5.1. Modo 1 — Control por Altura (`HC-SR04`)
Diseñado para ofrecer una interacción física intuitiva al deslizar el aro sobre las guías telescópicas (o al acercar la mano sobre el sensor ultrasónico):

1. Selecciona el **Modo 1 (Altura)** desde el encoder o la app (destello inicial violeta).
2. Desplaza el aro difusor en el rango útil de **4 a 30 cm** (muestreo a **10 Hz** con filtro de mediana de 5 lecturas y suavizado exponencial para evitar saltos):
   - **4 cm (aro bajo):** luz **roja cálida** `RGB(255, 25, 0)`.
   - **10 cm (altura intermedia):** transición progresiva hacia tonos **violeta/magenta** `RGB(170, 20, 255)`.
   - **16 cm (aro elevado):** luz **cian eléctrica** `RGB(0, 190–195, 255)`.
3. Al retirar detener el movimiento fuera del rango activo, la lámpara **congela el último color obtenido** sin cambiarlo por error. El pestillo permanece abierto (**35°**) y el sensor Hall queda activo por si decides iniciar un bloqueo de estudio.

### 5.2. Modo 2 — Ritmo Circadiano (`BH1750` y Rutinas horarias)
Acompaña la higiene lumínica diaria combinando la lectura ambiental del luxómetro **BH1750** (cada 250 ms) con la compensación de la propia luz reflejada por el aro y una programación horaria local.

#### Curva ergonómica automática de 3 zonas
El firmware calcula la luz ambiental real (`luxAmbient = max(0, luxMedido - luxSelfFactor × brilloSuavizado)`) y ajusta color y brillo de forma continua:

| Zona ambiental | Rango por defecto | Comportamiento cromático y de brillo |
| :--- | :--- | :--- |
| **Zona 1 · Noche / Oscuridad** | `≤ 15 lx` | Fija tono cálido nocturno **naranja-rojizo** `RGB(255, 25, 0)` con brillo tenue (**18**), evitando luz azul antes de dormir. |
| **Zona 2 · Interior / Escritorio** | `15 – 220 lx` | Interpola progresivamente en 2 tramos (`Noche → Lectura → Amanecer`, pasando por rojo, ámbar y blanco cálido) desde el tono nocturno (brillo **18**) hasta el tono **amanecer/luz de día** `RGB(205, 220, 255)` (brillo **115**) conforme aumenta la luz de la habitación. |
| **Zona 3 · Abundante luz natural** | `220 – 450+ lx` | Mantiene el tono claro `RGB(205, 220, 255)` y atenúa suavemente el brillo desde **115** hasta **20** para ahorrar energía cuando entra pleno sol. |

*(En **Ajustes → Calibrar luz propia (a oscuras)** puedes medir automáticamente el reflejo del aro con la habitación a oscuras para que la lámpara no se confunda con su propia iluminación).*

#### Rutinas horarias de Dormir y Despertar (solo activas en Modo 2)
1. Asegúrate de que el reloj esté sincronizado (la app lo sincroniza al conectar, o pulsa **Sinc.** junto al indicador de hora en la tarjeta *Rutina Noche / Despertar*).
2. Configura y activa los interruptores deseados:
   - **Dormir (Anochecer):** a la hora fijada, atenúa suavemente el brillo desde el estado actual hasta `0` y **apaga la lámpara en silencio**, conservando en memoria el brillo previo para el próximo encendido.
   - **Despertar (Amanecer):** a la hora fijada (incluso si la lámpara estaba apagada, encendiéndose sin pitidos bruscos), ejecuta una rampa progresiva en 2 tramos (`Noche → Lectura → Amanecer`, pasando por **rojo cálido → blanco cálido → blanco luz de día** `RGB(205, 220, 255)`, de brillo `4` a `115`, limitado por tu brillo máximo) y devuelve el control al sensor **BH1750**.
3. Elige la **duración del degradado** (`10 s Demo`, `5 min`, `15 min`, `30 min`, o configurable entre `10` y `1800 s`), realiza pruebas instantáneas de 10 s con **Probar anochecer** / **Probar despertar**, o pulsa **Cancelar transición** (también se cancela girando el encoder).

### 5.3. Modo 3 — Manual / Libre
Convierte **TORUS** en una luminaria de escritorio completamente personalizable sin sobrescrituras automáticas:

- Los sensores **HC-SR04** y **BH1750** quedan únicamente en modo **telemetría** (puedes consultar sus lecturas en la app, pero no alteran la luz).
- El usuario elige libremente cualquier tono en la **rueda cromática RGB**, ajusta el **brillo** (desde el deslizador o el encoder) o selecciona una de las **5 escenas base oficiales**:

| Escena | Color RGB | Brillo por defecto | Uso recomendado |
| :--- | :--- | :---: | :--- |
| **Noche / Anochecer** | `RGB(255, 25, 0)` | 18 | Iluminación nocturna muy cálida y tenue. |
| **Descanso cálido** | `RGB(255, 110, 20)` | 55 | Relajación o pausa tras finalizar el estudio. |
| **Lectura neutra** | `RGB(255, 165, 105)` | 80 | Lectura en papel con blanco cálido-neutro equilibrado. |
| **Amanecer pleno** | `RGB(205, 220, 255)` | 115 | Activación matinal con luz blanca de día luminosa. |
| **Estudio enfoque** | `RGB(215, 215, 255)` | 110 | Concentración intensa con blanco neutro-frío uniforme. |

- El último color y brillo elegidos en **Modo 3** quedan memorizados en RAM durante la sesión: si cambias temporalmente de modo o completas un bloqueo de estudio, al volver al Modo 3 recuperarás tu ajuste manual. El sensor Hall permanece **activo** para permitir el bloqueo del móvil.

### 5.4. Modo 4 — Modo Clase (Debate y Levantar la mano)
Orientado al uso en el aula y trabajos en grupo. En este modo el **sensor Hall permanece pasivo** (cerrar la tapa no dispara el bloqueo de estudio). Además, si al salir de Modo Clase hacia otro modo la tapa ya estaba cerrada, el sistema espera a que se abra antes de habilitar un nuevo bloqueo, evitando cierres accidentales.

#### Submodo A: Debate (Gestión visual de turnos)
- **Distribución en el aro:** admite entre **2 y 32 participantes** (4 por defecto) repartidos simétricamente alrededor de los 32 LEDs del aro.
- **Tiempos y avance:** configura la duración por turno entre **5 y 600 segundos** (accesos rápidos de `15 s`, `30 s`, `1 min` y `2 min`), y decide si el **paso automático de turno** al llegar a `00:00` está activado o en pausa manual.
- **Código cromático y acústico:**
  - **Participante activo:** LED en **verde-cian** `RGB(0, 220, 140)`.
  - **≤ 40 % del tiempo restante:** pasa a **ámbar** `RGB(255, 175, 0)`.
  - **Últimos 3 segundos:** cambia a **rojo urgente** `RGB(255, 25, 0)` parpadeante cada 250 ms acompañado de pitidos cortos (`playDebateTick`).
  - **Participantes en espera:** se muestran en **azul tenue** `RGB(70, 110, 140)`; quienes ya han intervenido quedan apagados.
- **Controles:** desde la pestaña *Clase* (*Iniciar / Pausar*, *Siguiente*, *Reiniciar*) o mediante **doble clic en el encoder** (inicia si está detenido, o pasa al siguiente participante si está corriendo).

#### Submodo B: Levantar la mano (Aviso silencioso)
- Permite pedir turno o indicar una duda en clase sin interrumpir verbalmente.
- Al activarlo desde el botón **LEVANTAR MANO** de la app, con **doble clic en el encoder** o con el pulsador externo opcional en `IO32`:
  - **Todos los 32 LEDs del aro** cambian al color de aviso seleccionado: **Participar** (amarillo dorado `RGB(255, 180, 0)`), **Tengo una duda** (magenta intenso `RGB(255, 35, 210)`) o cualquier **color personalizado**.
  - Emite un breve tono ascendente de aviso.
- Al volver a pulsar para **bajar la mano**, emite un tono descendente y **restaura automáticamente el estado previo exacto** en el que estaba la lámpara (incluyendo el aro de Debate o la luz de otro modo).

---

## 6. Bloqueo de Estudio (Función transversal en Modos 1–3)

El bloqueo físico de la cápsula protege la atención durante el estudio impidiendo acceder al smartphone hasta completar el temporizador.

### Flujo paso a paso
1. **Configura la duración:** en la pestaña **Estudio**, elige uno de los accesos rápidos (**`5 s` para demostración en vivo**, `5 min`, `25 min`) o introduce cualquier duración personalizada desde **1 segundo hasta 2 horas (7200 s)**. El valor queda guardado en NVS.
2. **Guarda el teléfono y cierra la tapa magnética:** con la lámpara encendida y situada en **Modo 1, 2 o 3**, introduce el smartphone en la cámara interior y coloca la tapa superior imantada.
   - *(También puedes pulsar **Iniciar bloqueo de estudio** en la app si la tapa ya está cerrada; si está abierta, la app te avisará para que la cierres).*
3. **Bloqueo automático:** el sensor **Hall 3144** detecta el imán (debounce de 80 ms) y ejecuta al instante:
   - Guarda en memoria el modo, color y brillo previos que estabas usando.
   - Cancela cualquier rampa circadiana o aviso de clase en curso.
   - Mueve el servomotor **SG90** a la posición de bloqueo (**0°**), cerrando mecánicamente el pestillo.
   - Fija los LEDs 1–31 en color **Estudio (blanco neutro-frío `RGB(215, 215, 255)`, brillo 110)** y reproduce la melodía de inicio de sesión. El **LED 32** sigue mostrando con total independencia el estado de tu amigo.
4. **Restricciones durante la sesión:** mientras la cuenta atrás esté activa, quedan bloqueados el cambio de modo, la alteración de color principal y el apagado estándar de 3 s. El giro del encoder sigue permitiendo ajustar el brillo.
5. **Finalización y retorno automático:** al llegar el contador a **`00:00`**:
   - Reproduce la melodía de fin de sesión.
   - Abre el pestillo del servo **SG90** a **35°**.
   - Emite un doble destello cálido de descanso (`RGB(255, 110, 20)`).
   - **Restaura automáticamente el modo previo** (en Modo Manual recupera tu color/brillo anteriores; en Modo Circadiano devuelve el control al BH1750; en Modo Altura queda en tono cálido de descanso hasta que vuelvas a mover el aro).
6. **Protección anti-rebloqueo:** tras finalizar la sesión, el sistema activa `waitingLidOpen` para evitar que vuelva a bloquearse en bucle mientras sigues sacando el móvil. Solo cuando **retiras la tapa magnética** queda listo para la siguiente sesión.
7. **Emergencia:** si necesitas extraer el teléfono antes de que termine el tiempo, **mantén pulsado el encoder durante 7 segundos continuos** hasta que se complete la barra luminosa roja/ámbar y suene la confirmación de desbloqueo.

---

## 7. Comunicación afectiva sin pantallas (LED de Amigo y Telégrafo Morse)

En la pestaña **Social** se agrupan las funciones de conexión silenciosa con un amigo o compañero de estudio:

### 7.1. Estado emocional del amigo (LED 32 exclusivo)
El último LED del aro (**LED 32**, índice 31 en firmware) es totalmente independiente de la luz principal de la lámpara (LEDs 1–31) y no se ve afectado ni por las escenas ni por los mensajes Morse.

- **Alegre:** Verde puro `RGB(0, 255, 0)` — disponible.
- **Estudiando:** Amarillo cálido `RGB(255, 190, 0)` — en foco.
- **Triste:** Rojo puro `RGB(255, 0, 0)` — necesita ánimo.
- **Personalizado o Apagado:** selector libre RGB o apagado individual del LED 32.

*(También puede actualizarse mediante comandos JSON por WebSocket/HTTP o consola serie).*

### 7.2. Telégrafo MEDI y diccionario persistente
1. **Componer un patrón:** pulsa y suelta el botón **PULSA · / —** para introducir un **punto (`.`)** con pulsación corta o un **guion (`-`)** con pulsación larga; usa **Espacio**, **Borrar 1** o **Limpiar** según necesites.
2. **Enviar mensaje:**
   - **Enviar por LUZ:** parpadea los LEDs 1–31 con el patrón (punto `180 ms`, guion `550 ms`, pausa `200 ms`, espacio `400 ms`) manteniendo intacto el LED 32 del amigo y restaurando después la luz anterior.
   - **Enviar por SONIDO:** reproduce el patrón en el zumbador pasivo (`1100 Hz`, punto `150 ms`, guion `450 ms`) sin alterar la iluminación.
3. **Diccionario guardado (hasta 20 códigos en NVS):** incluye por defecto `HOLA` (`...`), `ANIMO` (`.-.`) y `PAUSA` (`--.`). Puedes crear, almacenar y borrar tus propios códigos rápidos desde la interfaz o la consola serie.

---

## 8. Guía de la interfaz digital y configuración avanzada

La interfaz (idéntica en la **PWA** y en la **App Android**) se organiza en una **barra superior** y **5 pestañas inferiores**:

- **Barra superior:** muestra el estado de conexión (*Conectado / Modo Demo / Sin conexión*) y el botón **`? Guía`** para abrir el resumen rápido de los modos.
- **Control:** visualizador circular en vivo de los 32 LEDs, botón de encendido/apagado (`⏻ ON`), interruptor de **Modo Demo** (con simulador de distancia, lux y tapa), selector de los **4 modos**, tarjeta de **Rutina Noche / Despertar** (visible en Modo 2), rueda cromática con 5 escenas y deslizador de brillo, y panel de **telemetría en vivo** (`BH1750`, `HC-SR04`, ángulo del `SG90` y estado del `Hall`).
- **Estudio:** anillo de cuenta atrás, accesos rápidos (`5 s`, `5 min`, `25 min`), selector personalizado (hasta 2 h) e indicador de estado del pestillo.
- **Clase:** conmutador entre *Debate (Turnos)* y *Levantar mano*, gestión de participantes (`2–32`), duración por turno, avance automático y botones de aviso.
- **Social:** control del **LED 32** (amigo), pad de **telégrafo Morse** (luz/sonido) y gestor del **diccionario guardado**.
- **Ajustes:** parámetros persistentes en memoria flash **NVS** del ESP32:
  - **Conexión Wi-Fi:** botón rápido para abrir los ajustes Wi-Fi del móvil y formulario para cambiar el **SSID** (3–31 caracteres) y la **contraseña** (mín. 8 caracteres) de la red SoftAP.
  - **Brillo máximo permitido:** ajustable de **60 a 180** en la app (rango firmware `30–180`; incluye aviso de mayor consumo en el carril de 5 V por encima de `120`).
  - **Ángulos del pestillo SG90 (`0°–35°`):** calibración individual de los topes de *Bloqueo* (`0°` por defecto) y *Abierto* (`35°` por defecto) con botón **Probar** en directo.
  - **Luxómetro BH1750 (Modo 2):** edición de `Lux mínimo` (Noche), `Lux máximo` (Escritorio), `Lux día alto` (Atenuación sol), `Factor luz propia` y botón **Calibrar luz propia (a oscuras)**.

---

## 9. Seguridad, cuidados y resolución básica de incidencias

### Recomendaciones de uso seguro y mantenimiento
- Utiliza únicamente alimentación regulada de **5 V DC** por USB-C; evita superar innecesariamente el límite recomendado de brillo (`120/255`) si usas un adaptador de baja corriente.
- **No fuerces físicamente la tapa magnética** mientras el pestillo **SG90** esté bloqueado a `0°`. Utiliza siempre el temporizador o el protocolo de emergencia de **7 segundos** en el encoder.
- Mantén despejada la ventana del sensor ultrasónico **HC-SR04** y el difusor del luxómetro **BH1750** en la tapa superior; limpia el cuerpo de aluminio y el difusor únicamente con un paño seco o ligeramente humedecido (con la lámpara desconectada).

### Diagnóstico rápido

| Incidencia observada | Causa probable | Solución |
| :--- | :--- | :--- |
| El móvil no abre `192.168.4.1` o cambia a datos móviles | Android desvía el tráfico al 4G/5G porque `MEDI-Lampara` no tiene internet | Usa la **App nativa Android (`MEDI-Lampara.apk`)**, que fuerza el enlace Wi-Fi local, o desactiva temporalmente los datos móviles al usar la PWA en el navegador. |
| Al cerrar la tapa magnética no se bloquea la cápsula | La lámpara está apagada, en **Modo 4 (Clase)**, o en espera de retirada tras la sesión anterior (`waitingLidOpen`) | Cambia al **Modo 1, 2 o 3**; si acabas de terminar una sesión, retira la tapa un instante y vuelve a cerrarla. |
| Al salir de Modo Clase no bloquea aunque la tapa esté cerrada | Protección intencionada anti-bloqueo accidental al cambiar de modo | Abre la tapa y vuelve a cerrarla para iniciar una sesión de estudio de forma consciente. |
| En Modo Circadiano el brillo oscila o baja demasiado de noche | El sensor **BH1750** está midiendo el reflejo del propio aro LED | Ve a **Ajustes**, apaga la luz de la habitación dejando la lámpara encendida y pulsa **Calibrar luz propia (a oscuras)** + **Guardar calibración en NVS**. |
| Necesitas sacar el móvil antes de que acabe el temporizador | El pestillo **SG90** está bloqueado a `0°` | Mantén presionado el **botón del dial encoder durante 7 segundos continuos** hasta que se complete la barra roja/ámbar y se abra el pestillo. |

# Sistema IoT de Alerta Temprana de Deslizamientos (Challenge #2)

## Resumen

En este documento se presenta el diseño e implementación de un prototipo funcional de un sistema de Internet de las Cosas (IoT) para la detección temprana de inestabilidad en taludes y la generación de alertas frente a deslizamientos de tierra en la región Sabana Centro-Cundinamarca. El sistema propuesto mide en tiempo real cuatro variables críticas asociadas al riesgo de deslizamiento: inclinación y vibración del terreno (sensor giroscopio/acelerómetro MPU6500), intensidad de lluvia (sensor MH-RD) y humedad del suelo (sensor resistivo HW080). Mediante una lógica de fusión, el sistema combina estas señales para reducir falsas alarmas y determinar condiciones de riesgo de manera confiable.

El prototipo utiliza un microcontrolador **ESP32** como unidad de procesamiento, encargado de la adquisición de datos, la evaluación de umbrales y la activación de los actuadores de alerta. La notificación temprana se realiza de dos formas complementarias:  
1. **In situ**, a través de un buzzer acústico y un LED indicador, que garantizan una respuesta inmediata sin necesidad de infraestructura externa.  
2. **Remota local**, mediante un **tablero de control embebido en un servidor web del ESP32**, accesible exclusivamente dentro de la red inalámbrica (WLAN) ofrecida por la Alcaldía. En este tablero, las autoridades pueden visualizar en tiempo real e histórico las variables medidas, recibir notificaciones ante eventualidades y desactivar alarmas físicas.

El documento describe las etapas de diseño (identificación de requerimientos, selección de sensores y actuadores, arquitectura hardware/software), la implementación del sistema y los resultados experimentales obtenidos en pruebas de validación. Finalmente, se discuten los principales desafíos encontrados, posibles mejoras futuras y se listan las referencias consultadas en formato IEEE, incluyendo fuentes adicionales relacionadas con la integración de servidores web embebidos en microcontroladores y estrategias de visualización de datos en IoT.


---

## 1. Introducción: Contexto, Motivación y Justificación

En mayo de 2025, lluvias torrenciales provocaron múltiples deslizamientos de tierra en la región de Sabana Centro (Cundinamarca, Colombia), con especial afectación en los municipios de Tabio y Cajicá. Estos eventos ocasionaron el cierre de vías —como el sector de La Alquería—, daños en decenas de viviendas y más de 2.200 familias damnificadas, lo que llevó a declarar la calamidad pública en 19 municipios:contentReference[oaicite:1]{index=1}. Esta situación evidenció la necesidad urgente de contar con sistemas de alerta temprana (SAT) que permitan detectar condiciones de inestabilidad antes del colapso y, de este modo, proteger la vida humana y reducir pérdidas materiales en comunidades asentadas en zonas de riesgo.

La inestabilidad de taludes se origina comúnmente por la interacción de factores como precipitaciones intensas y prolongadas, saturación hídrica del suelo, vibraciones sísmicas de origen natural o antropogénico, y variaciones en la inclinación del terreno. El monitoreo continuo de estas variables es esencial para identificar señales tempranas de deslizamiento. Tal como señala Sisgeo [4], este proceso implica medir parámetros como desplazamientos, presión de agua, lluvia, vibraciones y temperatura, con el fin de implementar medidas preventivas a tiempo. Un talud, definido como una superficie inclinada respecto a la horizontal, puede ser natural o artificial y, al perder estabilidad, desencadenar un deslizamiento con consecuencias potencialmente catastróficas.

En este contexto, la aplicación de tecnologías de Internet de las Cosas (IoT) representa una alternativa innovadora para el monitoreo ambiental en tiempo real. Diversos autores han implementado prototipos basados en microcontroladores y sensores que recopilan variables críticas y generan alertas inmediatas. Por ejemplo, Córdova et al. (2024) desarrollaron una red de sensores con ESP32, pluviómetros, acelerómetros y módulos ZigBee para detectar condiciones de riesgo en Tacna (Perú), transmitiendo datos a un nodo central y activando alarmas sonoras remotas cuando los valores superaban umbrales críticos. Estos estudios demuestran el potencial del IoT en sistemas distribuidos de alerta temprana, aunque también revelan limitaciones en zonas rurales debido a la escasa conectividad a Internet.

**Motivación y justificación**: Inspirados por estos avances y atendiendo a las necesidades específicas de la región de Sabana Centro, el presente trabajo propone el desarrollo de un prototipo académico de SAT para deslizamientos. La solución combina sensores de bajo costo y fácil disponibilidad: un sensor de lluvia (MH-RD), un giroscopio/acelerómetro MPU6500 para inclinación y vibración, y un sensor resistivo HW-080 para humedad de suelo, todos gestionados por un microcontrolador **ESP32**. La detección de condiciones críticas activa un buzzer acústico y un LED de alerta, notificando localmente a la comunidad. Adicionalmente, se integra un **tablero de control embebido en el servidor web del ESP32**, accesible exclusivamente a dispositivos conectados a la **WLAN de la Alcaldía**, lo que permite a las autoridades visualizar en tiempo real e histórico las variables medidas, recibir notificaciones y gestionar alarmas físicas. Este enfoque cumple con las restricciones del reto —autonomía, bajo costo, notificación in situ y supervisión en red local—, reduciendo falsas alarmas mediante lógica de fusión y garantizando una respuesta rápida y confiable ante emergencias.

**Estructura del documento**: La siguiente sección presenta la Solución Propuesta, detallando requerimientos y restricciones de diseño, así como la arquitectura hardware y software implementada. Posteriormente, se describen la Configuración Experimental, los Resultados y el Análisis, incluyendo la autoevaluación del protocolo de pruebas. Finalmente, se exponen las Conclusiones, retos, propuestas de trabajo futuro y las referencias bibliográficas utilizadas.

---

## **2. Solución Propuesta**

### **2.1. Requerimientos y Restricciones de Diseño**

A partir del enunciado del reto:contentReference[oaicite:1]{index=1}, se definieron los siguientes **requerimientos funcionales** para el sistema IoT de monitoreo de taludes:

1. **Medición en tiempo real** de al menos tres variables ambientales y del terreno: (1) vibración/inclinación del terreno, (2) intensidad y duración de la lluvia y (3) humedad del suelo. Estas mediciones deben ser continuas y fiables, cubriendo tanto condiciones meteorológicas como geotécnicas.

2. **Fusión de señales independientes:** La lógica de decisión no se basa en un único sensor, sino en la combinación ponderada de las tres señales. Se busca reducir falsas alarmas y establecer niveles de alerta diferenciados (normal, preventivo y crítico).

3. **Alerta temprana in situ:** En caso de superar condiciones críticas, el sistema debe emitir una alarma local inmediata. Esta notificación se realiza mediante un buzzer de alta intensidad y un LED rojo intermitente, de modo que la comunidad pueda reaccionar sin necesidad de infraestructura externa.

4. **Plataforma embebida de bajo costo:** El sistema utiliza un microcontrolador **ESP32** como unidad de control. Se descarta explícitamente el uso de computadores de propósito general como Raspberry Pi, cumpliendo con la restricción de bajo consumo y costo. El ESP32 ejecuta tanto la lógica de sensado como el servidor web embebido.

5. **Visualización de variables en tiempo real y registro histórico:**  
   - **Localmente:** mediante una pantalla LCD/OLED conectada vía I²C.  
   - **Remotamente en la red local:** mediante un **tablero de control alojado en el servidor web embebido del ESP32**, accesible exclusivamente a dispositivos conectados a la WLAN de la Alcaldía. El tablero muestra valores actuales, gráficas de histórico reciente, estado del sistema y notificaciones, además de permitir la desactivación de alarmas físicas.

Adicionalmente, se identificaron **restricciones técnicas y de entorno** clave:

- **Energía y autonomía:** El prototipo actual funciona conectado por USB a una fuente de laboratorio, pero se plantea a futuro el uso de baterías recargables con cargador TP4056 y elevador DC-DC MT3608, para operación autónoma en campo.

- **Entorno físico:** Los sensores estarán expuestos a condiciones adversas (lluvia, lodo, golpes por deslizamiento). Se considera el montaje del sensor de lluvia (MH-RD) en la parte superior de la maqueta, el sensor de humedad HW-080 enterrado en la tierra, y el MPU6500 en la parte alta de la pendiente para detectar vibraciones y movimientos.

- **Escalabilidad:** Aunque el prototipo es mononodo, la arquitectura podría escalar a múltiples nodos en un talud real, integrando tecnologías LoRa o ZigBee para comunicación distribuida en futuras versiones. Actualmente, se **restringe el uso de MQTT o Internet público**, en cumplimiento del enunciado.

- **Factores económicos:** Se eligieron componentes de bajo costo ampliamente disponibles:

  - Sensor de lluvia MH-RD: ~3 USD  
  - Sensor de humedad HW-080: ~2 USD  
  - Giroscopio/acelerómetro MPU6500: ~5 USD  
  - ESP32 (devkit): ~7 USD  
  - Buzzer + LED + pantalla LCD: ~6 USD  

  En total, el costo estimado del prototipo no supera los **23 USD (~90.000 COP)**, lo que lo hace económicamente viable para implementaciones en comunidades rurales.

- **Seguridad y salud:** El buzzer se calibró para emitir un sonido perceptible pero seguro para la audición. La instalación eléctrica se aisló adecuadamente, evitando riesgos en ambientes húmedos. El diseño cumple con el objetivo de ser seguro para usuarios y operadores.

En síntesis, el sistema cumple con las restricciones planteadas: bajo costo, robustez técnica, autonomía potencial, notificación inmediata *in situ* y supervisión local en un tablero de control web. La lógica de fusión asegura confiabilidad al evitar falsas alarmas y priorizar alertas oportunas.

---

### **2.2. Arquitectura del Sistema IoT Propuesto**

El sistema sigue una arquitectura IoT de nodo único, con tres subsistemas principales: **percepción, procesamiento y actuación**, complementados por un **módulo de visualización web local**.

#### **Subsistema de Percepción (Sensado):**

- **Sensor de lluvia MH-RD:** Detecta presencia de agua en superficie. Genera una señal digital baja cuando hay lluvia confirmada.  
- **Sensor de humedad HW-080:** Mide la saturación hídrica del suelo a partir de la conductividad eléctrica. Se calibró con un rango de referencia (humMin = 3000 aire seco; humMax = 1200 tierra mojada).  
- **Sensor de vibración/inclinación MPU6500:** IMU de 6 ejes (acelerómetro + giroscopio). Detecta cambios de inclinación de la pendiente y vibraciones en el terreno. Se establecieron umbrales basados en RMS y picos de aceleración.

#### **Subsistema de Procesamiento (Unidad de Control):**

- Plataforma **ESP32** programada en C/C++ (Arduino Framework).  
- **Adquisición de datos:** Lecturas periódicas cada 1 s (vibración/inclinación y lluvia) y 1 min (humedad).  
- **Lógica de fusión y umbrales:**  
  - Humedad: alta ≥0.8, media ≥0.6, baja <0.6.  
  - Lluvia: incipiente (Sr = 0.2), confirmada (Sr = 0.5).  
  - Vibración: fuerte (Sv = 1.0) si pico >0.20 g o RMS > rmsBase+6σ; moderada (Sv = 0.6) si RMS ≥ rmsBase+3σ.  
  - Fórmula de combinación:  

    \[
    Score = 0.45 \cdot Sv + 0.35 \cdot Sh + 0.20 \cdot Sr
    \]  

  - Niveles de alerta: normal (Score < 0.4), preventivo (Score ≥ 0.4), crítico (Score ≥ 0.7 o vibración fuerte + humedad media/alta).  
- **Interfaz local:** Una pantalla LCD/OLED muestra en tiempo real los valores de humedad, lluvia y vibración, junto con el estado del sistema (Normal/Alerta).

#### **Subsistema de Actuación (Alerta y Comunicación):**

- **Buzzer acústico** y **LED rojo intermitente** activados en nivel de alerta preventivo o crítico.  
- **Registro local:** El ESP32 permite visualizar en el monitor serial la evolución de variables y alarmas, facilitando análisis de pruebas.  
- **Tablero de control web embebido:** El ESP32 actúa como servidor HTTP dentro de la WLAN de la Alcaldía. Este tablero permite:  
  - Visualizar variables en tiempo real.  
  - Consultar un histórico reciente de las mediciones.  
  - Recibir notificaciones ante eventos críticos.  
  - Desactivar alarmas físicas desde la interfaz.  
- **Restricciones de conectividad:** El acceso al tablero está restringido a dispositivos conectados a la WLAN local. No se emplea MQTT ni redes externas.

---

## 3. Desarrollo e Implementación del Prototipo

La implementación del prototipo se llevó a cabo sobre una maqueta física construida en una caja plástica tipo RIMAX, con dimensiones aproximadas de 50 cm de largo por 30 cm de ancho, simulando una pendiente de tierra. En esta superficie se dispusieron los sensores de acuerdo con su función:

- El **sensor de lluvia MH-RD** se ubicó en la parte superior de la pendiente con la placa sensora expuesta y el módulo comparador protegido, de manera que pudiera detectar agua de forma directa.  
- El **sensor de humedad HW-080** se enterró a pocos centímetros en la tierra de la maqueta, simulando la saturación hídrica del suelo en caso de lluvia intensa.  
- El **sensor inercial MPU6500** se colocó en la parte alta de la pendiente, sin anclaje rígido, de forma que pudiera desplazarse en caso de que la tierra se deslizara, generando lecturas anómalas de inclinación y vibración.  

El cableado entre sensores y ESP32 se realizó mediante jumpers para mantener la protoboard separada físicamente de la maqueta, reduciendo el riesgo de cortocircuitos por humedad. El sistema fue alimentado exclusivamente mediante conexión USB a un PC (5 V, corriente estimada ~300 mA), sin incluir aún una etapa de batería autónoma.

---

### **3.1. Calibración de sensores**

La calibración de cada sensor se llevó a cabo de manera empírica, ajustando valores de referencia para la lógica de fusión:

- **Humedad HW-080:** Se estableció un rango de operación aproximado, con valores *humMin = 3000* en aire seco y *humMax = 1200* en suelo mojado. Estos valores se normalizaron a un índice de saturación **Sh**, clasificando humedad baja (<0.6), media (≥0.6) y alta (≥0.8).  
- **Lluvia MH-RD:** Se utilizó tanto la salida digital como la analógica. En modo digital, se configuró *RAIN_ACTIVE_LOW = 1* y un retardo de confirmación *RAIN_CONFIRM_MS = 1000 ms* para evitar falsos positivos por gotas aisladas.  
- **Vibración/Inclinación MPU6500:** Se definieron umbrales en base a la literatura de monitoreo de deslizamientos【4】【6】. Los parámetros fueron *rmsBase = 0.02 g*, *rmsSigma = 0.01 g* y *THR_V_PEAK = 0.20 g*. Se consideró vibración fuerte cuando el pico superaba 0.20 g o el RMS excedía *rmsBase + 6σ*, vibración moderada cuando RMS ≥ *rmsBase + 3σ*, y baja en los demás casos.

---

### **3.2. Frecuencias de muestreo y ventanas**

- **IMU y lluvia:** cada 1 segundo.  
- **Humedad:** cada 1 minuto.  
- **Cálculo de RMS (IMU):** ventanas de 1–2 s, lo que permitió detectar tanto vibraciones súbitas como movimientos progresivos.

---

### **3.3. Software y lógica de fusión**

El firmware se desarrolló en **C/C++ bajo el framework Arduino para ESP32**. La arquitectura del código se organizó en módulos:  

- **SensorReader** → lectura y normalización de señales.  
- **FusionLogic** → cálculo de *Score* y niveles de alerta.  
- **AlarmManager** → activación de buzzer y LED.  
- **DisplayManager** → actualización de la pantalla LCD con valores en tiempo real.  
- **WebServerManager** → despliegue de las variables y alarmas en el tablero de control.  

El ciclo principal del programa siguió la secuencia:  
**Inicialización → Lectura de sensores → Normalización → Cálculo de Score → Evaluación de umbrales → Activación/desactivación de alarma → Publicación en pantalla y servidor web → Espera al siguiente ciclo**.

La ecuación de alerta fue:  

\[
Score = 0.45 \cdot Sv + 0.35 \cdot Sh + 0.20 \cdot Sr
\]

con estados definidos como:  
- **Normal:** Score < 0.4.  
- **Preventivo (amarillo):** Score ≥ 0.4.  
- **Crítico (rojo):** Score ≥ 0.7 o combinación de vibración fuerte + humedad media/alta.  

Ejemplo de salida en consola:  

[HUM] adc=4095 H=0.0%
[RAIN] raw=0 conf=0 [H] 0% [VIB] RMS=0.145g Peak=1.23g [Score]=0.45 [Nivel]=1
[HUM] adc=4095 H=0.0%
[RAIN] raw=0 conf=0 [H] 0% [VIB] RMS=0.013g Peak=0.04g [Score]=0.00 [Nivel]=0

---

### **3.4. Tablero de control embebido**

En cumplimiento del **Challenge 2**, se implementó un **servidor web embebido en el ESP32**, que corre sobre la WLAN de la Alcaldía. Este tablero de control incluye:  

- **Visualización en tiempo real** de humedad, lluvia e inclinación/vibración.  
- **Gráficas históricas recientes** (últimos 5–10 minutos de datos).  
- **Indicador de estado del sistema** (Normal, Preventivo, Crítico).  
- **Botón de desactivación remota de alarmas físicas** (buzzer y LED).  
- **Acceso restringido:** solo dispositivos conectados a la red WiFi de la Alcaldía pueden acceder a la interfaz.  
- **Sin MQTT ni Internet externo:** toda la comunicación ocurre de forma local.  

La interfaz fue desarrollada en HTML/CSS con soporte básico de JavaScript, servida directamente desde la memoria flash del ESP32. Para actualizar los datos en tiempo real se implementaron endpoints REST (método GET), consultados por el navegador cada segundo.

---

### **3.5. Restricciones y limitaciones en software**

- No se implementaron rutinas de tolerancia a fallos en la conexión con la IMU.  
- El registro histórico está limitado por la memoria del ESP32 (buffer circular de los últimos 600 s).  
- La interfaz web, aunque funcional, no cuenta aún con autenticación de usuarios.  
- El sistema carece de almacenamiento persistente (no se usa SPIFFS/SD), por lo que el histórico se pierde al reiniciar el dispositivo.
-Durante la integración del servidor web, se descubrió que los pines del ADC2 del ESP32 (ej. GPIO4) entran en conflicto con el módulo WiFi, lo que provocaba que el sensor de humedad registrara siempre 100%. Para solucionarlo, se migró la conexión del sensor a un pin del ADC1 (GPIO32), que es totalmente compatible con WiFi y permitió recuperar lecturas correctas.  

---

### **3.6. Repositorio y anexos**

El código fuente del prototipo se encuentra disponible en el repositorio público de GitHub:  

<https://github.com/santiagoguti17/Challenge2-IoT.git>  

En los anexos se incluirán fotografías del montaje físico y capturas de pantalla del tablero de control web, donde se evidencia la disposición de sensores en la maqueta y el conexionado a la protoboard.  

---

## 4. Configuración Experimental, Resultados y Análisis

### **4.1. Configuración Experimental de Pruebas**

La validación del prototipo se llevó a cabo en condiciones de laboratorio, empleando una maqueta de tierra contenida en una caja plástica tipo RIMAX. Dado que recrear un deslizamiento real en campo era inviable, se optó por simular las condiciones críticas de forma controlada:

1. **Simulación de inclinación y vibración:** La maqueta con tierra se inclinó y se agitó manualmente, de modo que el sensor MPU6500 quedara expuesto a movimientos bruscos y pudiera registrar cambios en aceleración e inclinación, simulando el inicio de un deslizamiento.  

2. **Simulación de lluvia:** Se utilizó una botella plástica con pequeños orificios en su base, permitiendo verter agua de manera controlada sobre el sensor MH-RD. Esta configuración generó un flujo que imitaba diferentes intensidades de lluvia (desde goteo constante hasta chorro más fuerte).  

3. **Simulación de humedad del suelo:** El sensor HW-080 se mantuvo enterrado en la tierra de la maqueta. La simulación de suelo seco consistió en mantener la tierra sin riego previo, y la condición de saturación se logró al humedecer completamente el recipiente, sin necesidad de trasladar el sensor a otra muestra.  

4. **Evaluación de alarmas locales:** El buzzer y el LED se verificaron en los distintos escenarios. Aunque no se realizó una medición instrumental de nivel sonoro ni tiempo de respuesta, se constató subjetivamente que la activación era inmediata (<1 s desde el cambio de condiciones).  

5. **Registro de datos y tablero de control:** El ESP32 envió al monitor serial y al servidor web embebido los valores procesados de humedad, lluvia e inclinación, junto con el estado de alerta calculado. En el tablero de control se visualizaron gráficos históricos recientes (últimos 10 minutos), así como notificaciones en tiempo real. Se probó además la función de **desactivación remota de alarmas físicas** desde la interfaz web.  

El protocolo de pruebas cubrió distintos escenarios:  

- **Escenario Normal:** tierra seca, sin lluvia y maqueta estable. Se esperaba estado "Normal" sin activación de alarmas.  
- **Escenario Umbral Simple:** activar una sola variable (ej. lluvia sin vibración ni humedad, o vibración aislada). Se esperaba que el sistema mantuviera estado "Normal" o "Preventivo" sin entrar en alarma crítica.  
- **Escenario Alerta Múltiple:** simular lluvia fuerte con la botella, humedecer la tierra y agitar la maqueta para inducir vibraciones. Se esperaba que, al combinarse las tres señales críticas, el sistema entrara en nivel "Crítico" y activara las alarmas.  
- **Escenario Post-Alerta:** dejar de aplicar estímulos, observar el retorno del sistema a condiciones normales y verificar que las alarmas físicas se apagaran y que el tablero de control mostrara la recuperación del sistema.  

---

### **4.2. Resultados Obtenidos y Análisis**

Los resultados confirmaron que el prototipo cumple con los requisitos definidos en el enunciado:contentReference[oaicite:0]{index=0}:  

- **Escenario Normal:** El sistema permaneció estable, mostrando valores nominales en la pantalla LCD y en el tablero de control, sin activar buzzer ni LED, lo que evidenció ausencia de falsas alarmas.  

- **Escenario Umbral Simple:** Ante lluvia aislada, humedad elevada o vibración puntual, el sistema no activó la alarma crítica, validando la lógica de fusión que evita disparos por una sola variable. El tablero de control mostró estado "Preventivo" en algunos casos, coincidiendo con la notificación en el LCD.  

- **Escenario Alerta Múltiple:** Cuando coincidieron lluvia intensa, humedad alta y vibración, el prototipo pasó a estado crítico y activó buzzer y LED de forma inmediata. Simultáneamente, el tablero de control reflejó el cambio de estado y permitió probar la **desactivación remota de alarmas físicas**, confirmando la integración exitosa de la interfaz web.  

- **Escenario Post-Alerta:** Al cesar las condiciones adversas, el sistema retornó a estado normal, apagando alarmas y mostrando en el tablero la estabilización de las variables. No se detectaron bloqueos ni necesidad de reinicio manual.  

**Autoevaluación del protocolo de pruebas:**  

- Las pruebas se realizaron únicamente en laboratorio sobre maqueta, lo que limita la validez frente a escenarios reales.  
- La calibración de umbrales fue empírica, sin respaldo en datos históricos locales.  
- No se validaron variaciones graduales de inclinación (*creep*), frecuentes en taludes reales【4】.  
- El sistema no implementa aún rutinas de tolerancia a fallos (ej. pérdida de comunicación con la IMU o reinicios inesperados).  
- El histórico en el tablero está limitado a unos minutos, dado que no se emplea aún almacenamiento persistente en memoria externa (SD/SPIFFS).  
- La autonomía energética no se evaluó, dado que el prototipo dependió exclusivamente de alimentación por USB.  

En conclusión, aunque limitado al entorno de maqueta, el prototipo demostró ser consistente con el diseño planteado. Detectó de manera confiable las condiciones de riesgo cuando múltiples factores coincidieron, redujo falsas alarmas por señales aisladas y generó una respuesta inmediata tanto **in situ (buzzer/LED)** como en el **tablero de control embebido**. Estos resultados, coherentes con lo reportado en otros trabajos de IoT para sistemas de alerta temprana【6】【7】【8】, evidencian la viabilidad técnica de la propuesta y sientan bases para futuras pruebas en campo.

---

## 5. Conclusiones, Retos y Trabajo Futuro

El proyecto permitió diseñar, implementar y validar un prototipo IoT para **alerta temprana de deslizamientos en taludes**, cumpliendo con los requisitos establecidos en el reto:contentReference[oaicite:0]{index=0}. El sistema integra tres variables clave de riesgo —**humedad del suelo, lluvia y vibración/inclinación**— medidas en tiempo real y procesadas mediante una lógica de fusión basada en umbrales. Esta estrategia evitó falsas alarmas por factores aislados y permitió activar notificaciones *in situ* de manera confiable, mediante un buzzer acústico y un LED intermitente.  

Como extensión en el **Challenge 2**, el prototipo incorporó un **tablero de control web embebido en el ESP32**, accesible únicamente a dispositivos conectados a la **WLAN de la Alcaldía**. Este tablero permitió a las autoridades visualizar en tiempo real e histórico las variables críticas, recibir notificaciones oportunas y desactivar remotamente las alarmas físicas. De esta forma, el sistema logró complementar la alerta local inmediata con una herramienta de supervisión centralizada en red local, sin depender de Internet ni de protocolos externos como MQTT.  

Entre los aportes más relevantes se destacan:  

1. La **integración de sensores económicos y de fácil acceso**, que facilita la replicabilidad del prototipo en contextos de bajos recursos.  
2. La **aplicación de conceptos de IoT** al monitoreo de amenazas naturales, mostrando cómo un microcontrolador de bajo costo (ESP32) puede ejecutar tareas de adquisición, procesamiento, visualización y alerta en tiempo real.  
3. La incorporación de un **servidor web embebido** como tablero de control, garantizando accesibilidad restringida y confiable dentro de una WLAN.  
4. Un **diseño modular y escalable**, que, aunque se validó en maqueta, sienta bases para futuras implementaciones en escenarios reales.  

Los resultados obtenidos en laboratorio evidencian que el sistema es viable y que su lógica responde adecuadamente a la coincidencia de múltiples factores de riesgo. Este hallazgo coincide con lo reportado en la literatura reciente, donde soluciones IoT han mostrado ser herramientas prometedoras para la gestión del riesgo de deslizamientos【6】【7】【8】.

---

### **Retos y Trabajo Futuro**

- **Validación en campo real:** Someter el prototipo a pruebas prolongadas en taludes naturales de la región Sabana Centro, para evaluar su comportamiento frente a condiciones ambientales reales (lluvias prolongadas, suelos heterogéneos, variaciones graduales de inclinación).  
- **Calibración y robustez de sensores:** Sustituir los módulos de bajo costo (HW-080, MH-RD) por versiones industriales resistentes a la corrosión y con calibraciones certificadas, garantizando fiabilidad a largo plazo【4】.  
- **Autonomía energética:** Incorporar baterías recargables y paneles solares para asegurar funcionamiento continuo en zonas sin acceso a la red eléctrica.  
- **Comunicación distribuida:** Ampliar la solución hacia una red de nodos IoT con comunicación LoRa o ZigBee, capaz de transmitir datos a un centro de monitoreo municipal, complementando la alerta local.  
- **Algoritmos avanzados:** Implementar técnicas de lógica difusa o aprendizaje automático para refinar la evaluación de riesgo, superando las limitaciones de los umbrales estáticos.  
- **Integración con estándares geotécnicos:** Complementar el monitoreo superficial con instrumentos profesionales (inclinómetros, piezómetros) para comparación y validación【10】.  
- **Enfoque social y comunitario:** Coordinar la adopción del sistema con entidades de gestión del riesgo y comunidades locales, fortaleciendo la apropiación social de la tecnología y su integración en planes de emergencia.  

---

**En conclusión**, el prototipo constituye una primera aproximación académica sólida al problema de la detección temprana de deslizamientos en la región. Aunque limitado a pruebas de laboratorio, demuestra el potencial de las tecnologías IoT para contribuir a la prevención de desastres naturales. La integración del tablero de control embebido amplió la capacidad del sistema, al permitir que autoridades locales supervisen y gestionen alertas en tiempo real dentro de la red municipal. Como siguiente paso, se propone implementar el sistema en un talud real de Sabana Centro, con miras a consolidar su confiabilidad y transformarlo en una herramienta útil para la gestión del riesgo en comunidades vulnerables.  

---

## Agradecimientos

Se agradece la guía del docente durante el desarrollo del reto y las discusiones técnicas con los compañeros de equipo, que fortalecieron distintas áreas del proyecto.

---

## 6. Diagramas UML

### 6.1 Diagrama de Componentes
![Diagrama de Componentes](https://raw.githubusercontent.com/santiagoguti17/Challenge-2-IoT/main/uml/uml_component_diagram.png)


### 6.2 Diagrama de Módulos de Firmware
![Diagrama de Componentes](https://raw.githubusercontent.com/santiagoguti17/Challenge-2-IoT/main/uml/uml_modulos_firmware.png)

---

## Referencias

[1] E. Mayorga Rincón, “Lluvias en Cundinamarca provocan graves deslizamientos en vía Tabio-Cajicá: estas son imágenes de la emergencia,” El Tiempo, 20 mayo 2025. [Online]. Disponible en: https://www.eltiempo.com/bogota/lluvias-en-cundinamarca-provocan-graves-deslizamientos-en-via-tabio-cajica-imagenes-de-la-retratan-la-emergencia-3455430. [Accedido: 04-agosto-2025].

[2] Redacción Bogotá, “Más de 50 familias afectadas por deslizamientos y lluvias torrenciales en Cajicá,” El Espectador, 20 mayo 2025. [Online]. Disponible en: https://www.elespectador.com/bogota/mas-de-50-familias-afectadas-por-deslizamientos-y-lluvias-torrenciales-en-cajica/. [Accedido: 04-agosto-2025].

[3] Gobernación de Cundinamarca, “Cundinamarca declara calamidad pública por intensas lluvias,” Gobernación de Cundinamarca – Noticias, 13 mayo 2025. [Online]. Disponible en: https://www.cundinamarca.gov.co/noticias/cundinamarca-declara-calamidad-publica-por-intensas-lluvias. [Accedido: 04-agosto-2025].

[4] Sisgeo SRL, “Deslizamientos y riesgos naturales,” Sisgeo (Sitio web corporativo), s.f. [Online]. Disponible en: https://sisgeo.com/es/aplicaciones/deslizamientos-y-riesgos-naturales/. [Accedido: 04-agosto-2025].

[5] Vestaliablog, “¿Qué es un talud y para qué sirve?,” Vestalia, 22 agosto 2022. [Online]. Disponible en: https://vestalia.es/actualidad/que-es-un-talud-y-para-que-sirve/. [Accedido: 04-agosto-2025].

[6] T. L. Córdova Miranda, H. J. Rivera Herrera, J. B. Mamani Coaquira, W. E. Salgado Villanueva, y M. A. Maquera Aguilar, “Sistema de alerta temprana de deslizamiento de tierra por lluvias basado en red inalámbrica de sensores en la ciudad de Tacna,” INGENIERÍA INVESTIGA, vol. 5, abr. 2024, pp. 1–16.

[7] N. Thomas, A. Krishnan C., S. R., y A. A. Giji, “Real-Time IoT-Based Landslide Detection and Early Warning System Using Fuzzy Logic and LoRa Communication,” Recent Trends in Cloud Computing and Web Engineering, vol. 7, no. 3, pp. 9–17, 2025.

[8] W. M. Hakim, A. F. Ramli, H. Basarudin, M. A. Abu, and I. Ahmad, “WSN and IoT based landslide monitoring system,” Test Engineering and Management, vol. 83, pp. 10926–10932, 2020.

[9] T. Córdova et al., “Monitoreo y alerta temprana para deslizamientos mediante sensores,” Rev. Ingeniería Investiga, vol. 5, 2023, (suplemento datos, pág. 7–9).

[10] Tecnopenta SRL, “Inclinómetros para monitoreo de deslizamientos,” Tecnopenta Noticias, 04 agosto 2025. [Online]. Disponible en: https://www.tecnopenta.com/es/noticias/inclinometros-para-monitoreo-de-deslizamientos. [Accedido: 21-agosto-2025].

[11] “ESP32 Web Server – Arduino IDE,” Random Nerd Tutorials. [Online]. Disponible en: https://randomnerdtutorials.com/esp32-web-server-arduino-ide/.  

[12] “ESP32: Real-time web dashboard,” TechTutorialsX, 12 octubre 2021. [Online]. Disponible en: https://techtutorialsx.com/2021/10/12/esp32-real-time-web-dashboard/.  

[13] “ESP32 Device Dashboard: A Step-by-Step Guide,” Mongoose (embedded web devices). [Online]. Disponible en: https://mongoose.ws/articles/esp32-device-dashboard/.  

[14] N. Dzupire, P. Macheso, S. Chisale, “Design of Standalone Asynchronous ESP32 Web-Server for Temperature and Humidity Monitoring,” 2021 7th International Conference on Advanced Computing and Communication Systems (ICACCS), 2021.

[15] G. S. (Gopikrishnan S), “Securing Communication between ESP32-based IoT Devices and Remote Servers: An Analysis of SSL Certificate Verification Methods,” IJSDR, vol. 8, no. 5, mayo 2023.



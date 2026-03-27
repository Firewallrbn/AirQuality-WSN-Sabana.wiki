## Design Overview

### 1.1 Descripción general del sistema

Este proyecto presenta una solución de Internet de las Cosas orientada al monitoreo de la calidad del aire. El sistema permite la recolección de datos ambientales mediante sensores conectados a un microcontrolador ESP32, los cuales transmiten la información a través de una red inalámbrica hacia una plataforma en la nube para su procesamiento y visualización.

La solución está compuesta por dispositivos de adquisición de datos, una infraestructura de red basada en conectividad WiFi y una plataforma IoT que gestiona la recepción, procesamiento y visualización de la información generada por los sensores.

---

### 1.2 Arquitectura del sistema

La arquitectura del sistema se organiza en tres capas principales. La primera corresponde a la capa de adquisición, donde los sensores capturan variables ambientales y el ESP32 realiza un preprocesamiento básico de los datos. La segunda es la capa de red, en la cual el ESP32 se conecta a un gateway mediante WiFi para transmitir la información. Finalmente, la capa de plataforma IoT se encarga de recibir, procesar y almacenar los datos, además de presentarlos al usuario final mediante herramientas de visualización.

Dentro de la plataforma IoT, los datos son gestionados por un broker MQTT, procesados mediante :contentReference[oaicite:0]{index=0} y visualizados a través de :contentReference[oaicite:1]{index=1}.

---

### 1.3 Diseño de conectividad

El diseño de conectividad se basa en una red inalámbrica de área local del tipo WLAN, utilizando tecnología WiFi bajo el estándar IEEE 802.11. Los dispositivos ESP32 se conectan de manera inalámbrica a un router que actúa como gateway, proporcionando acceso a la red IP y a Internet.

La topología de red implementada corresponde a un modelo en estrella, en el cual múltiples nodos IoT se conectan a un punto central, permitiendo una gestión simplificada de la comunicación. Se seleccionó la banda de frecuencia de 2.4 GHz debido a su mayor alcance, mejor capacidad de penetración de obstáculos y compatibilidad con el hardware utilizado.

El flujo de conectividad sigue un esquema en el que los dispositivos ESP32 transmiten los datos al gateway, el cual los enruta hacia Internet, permitiendo su entrega a la plataforma IoT en la nube.

---

### 1.4 Protocolos utilizados

El sistema utiliza una pila de protocolos estándar para garantizar una comunicación eficiente y confiable. En la capa de aplicación se emplea MQTT, un protocolo ligero basado en el modelo publish/subscribe que permite una transmisión eficiente de datos en entornos IoT. En la capa de transporte se utiliza TCP, que asegura la entrega confiable de los datos mediante mecanismos de control de errores y retransmisión.

En la capa de red se emplea el protocolo IP, el cual permite el direccionamiento de los dispositivos y la comunicación entre la red local y la nube. Finalmente, en la capa de acceso se utiliza WiFi como tecnología de comunicación inalámbrica.

---

### 1.5 Flujo de datos

El flujo de datos del sistema inicia con la captura de información por parte de los sensores ambientales. Estos datos son procesados por el ESP32, que posteriormente los transmite mediante WiFi utilizando el protocolo MQTT. El broker MQTT recibe los mensajes y los distribuye a los servicios suscritos.

A continuación, :contentReference[oaicite:2]{index=2} procesa los datos aplicando lógica de transformación y enrutamiento, tras lo cual la información es almacenada en una base de datos. Finalmente, los datos son visualizados mediante :contentReference[oaicite:3]{index=3} en forma de dashboards accesibles para el usuario.

---

### 1.6 Decisiones de diseño

El uso de WiFi como tecnología de comunicación se seleccionó debido a su disponibilidad, facilidad de implementación y compatibilidad con el microcontrolador ESP32. Asimismo, se optó por el protocolo MQTT debido a su bajo consumo de recursos y su eficiencia en entornos con ancho de banda limitado.

La elección de la banda de 2.4 GHz responde a la necesidad de maximizar el alcance de la red y garantizar la conectividad en entornos con posibles obstáculos físicos. Además, se decidió no incluir un gateway intermedio basado en SBC con el fin de mantener la arquitectura simple y enfocada en la validación de la conectividad.

---

### 1.7 Limitaciones y mejoras futuras

El diseño presenta algunas limitaciones, principalmente relacionadas con el uso de WiFi en escenarios de gran escala, donde el alcance y el consumo energético pueden representar un problema. Adicionalmente, la herramienta de simulación utilizada, :contentReference[oaicite:4]{index=4}, no permite modelar tecnologías como LoRaWAN, lo que restringe la validación de alternativas de comunicación de largo alcance.

Como mejora futura, se propone la implementación de tecnologías LPWAN como LoRaWAN para ampliar la cobertura del sistema y reducir el consumo energético de los dispositivos. Asimismo, se podría incorporar una SBC como gateway intermedio para habilitar capacidades de procesamiento local, mejorar la tolerancia a fallos y optimizar el envío de datos hacia la nube.
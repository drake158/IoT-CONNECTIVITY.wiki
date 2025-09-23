##### Autores: Santiago Torres  y Juan Diego Rojas

# Introducción

Este proyecto tiene como objetivo el diseño del esquema de red necesario para la implementación de un sistema IoT de detección de deslizamientos. A continuación se documemnta la investigación preliminar de tipos de red y protocolos de red con el fin de determinar que tipo y protocolos son óptimos para la implementación del sistema IoT. Además se comprobará la funcionalidad y efectividad del sistema a través de una simulación de red en Cisco Packet Tracer.

---

# Entendimiento del diseño

La detección temprana de deslizamientos requiere recopilar datos de variables como lluvia, humedad del suelo y desplazamiento del terreno. Estos datos son generados por sensores en campo que, gracias a la conectividad IoT, pueden transmitirse en tiempo real a centros de monitoreo para análisis y alertas. La aplicación de redes IoT permite superar barreras geográficas y garantizar vigilancia continua incluso en áreas de difícil acceso [1].

---

# Investigación preliminar

A continuación se presenta la investigación llevada a cabo previo al diseño de red de este sistema IoT.

## Tipo de red y ecosistema IoT

La selección del tipo de red es fundamental para garantizar la eficiencia del sistema. En este escenario, distintas tecnologías podrían considerarse para conectar los sensores:

### Tipos de red IoT

Existen varios tipos de redes IoT que se utilizan dependiendo del alcance, el consumo energético y las condiciones del entorno:

- LPWAN (Low-Power Wide Area Network):  
  Incluye tecnologías como LoRaWAN y Sigfox. Estas redes ofrecen gran cobertura con bajo consumo energético, lo que las hace ideales para sensores remotos en áreas rurales o montañosas. Sin embargo, presentan limitaciones en el ancho de banda y la frecuencia de transmisión de datos [1], [3].

- Redes celulares para IoT:  
  NB-IoT y LTE-M son estándares 3GPP diseñados específicamente para IoT. Se apoyan en la infraestructura de operadores móviles, ofrecen buena penetración en interiores y herramientas de gestión a escala. Su desventaja son los posibles costos de suscripción y el consumo energético mayor en algunos escenarios [1].

- Redes de corto alcance (PAN/LAN): 
  Tecnologías como Wi-Fi, Bluetooth Low Energy (BLE), Zigbee o NFC. Son útiles en entornos cerrados y despliegues densos, con buen ancho de banda y estabilidad. Su limitación principal es el alcance reducido y, en el caso de Wi-Fi, un consumo energético elevado [2].

- Redes en malla (Mesh):
  Protocolos como Zigbee o Thread permiten que los nodos actúen como repetidores, extendiendo la cobertura y mejorando la redundancia. Son útiles en áreas con obstáculos físicos, aunque aumentan la complejidad de la red y la latencia [1].

- Redes satelitales:  
  Empleadas en lugares sin conectividad terrestre. Brindan cobertura global, pero implican costos más altos, mayor consumo energético y mayor latencia [4].

### Plataformas IoT

Las plataformas IoT son entornos que permiten gestionar dispositivos, recibir datos, analizarlos y generar acciones automáticas. Algunas de las más importantes son:

- AWS IoT Core (Amazon):
  Ofrece ingesta segura de datos vía MQTT y HTTPS, gestión de dispositivos y escalabilidad. Se integra con otros servicios de AWS para análisis en tiempo real y machine learning. Puede implicar costos crecientes a medida que aumenta el número de dispositivos [5].

- Microsoft Azure IoT Hub:
  Permite comunicación segura entre dispositivos y la nube, además de análisis avanzado con la suite de Azure. Soporta IoT Edge para procesamiento local. Su adopción depende de la familiaridad con el ecosistema Azure [5].

- Google Cloud IoT Core:
  Integra dispositivos mediante MQTT/HTTP y conecta los datos con servicios como BigQuery y Dataflow. Sin embargo, Google ha reducido el soporte a este servicio, por lo que requiere verificar su disponibilidad actual [6].

- IBM Watson IoT:  
  Centrado en analítica avanzada e inteligencia artificial. Está orientado a aplicaciones industriales y ofrece herramientas de visualización. Tiene menor adopción que AWS o Azure en algunos sectores [6].

---

## Protocolos de red relevantes
El sistema de monitoreo necesita protocolos que optimicen energía, fiabilidad y escalabilidad:

### Enlace y acceso
- LoRaWAN: Optimiza transmisión en LPWAN, incluye mecanismos de control de acceso y Adaptive Data Rate [7].  
- NB-IoT/LTE-M: Protocolos de acceso celular con soporte estandarizado y seguridad a nivel de red [8].

### Red y transporte
- TCP/IP: Asegura transporte confiable, utilizado en el backhaul celular o satelital [11].
- UDP/DTLS: Alternativa ligera para dispositivos restringidos, usada en protocolos como CoAP [9].

### Aplicación
- MQTT: Protocolo publish/subscribe eficiente para entornos con bajo ancho de banda. Ofrece QoS y soporte nativo en plataformas líderes [10].  
- CoAP: Basado en REST sobre UDP, diseñado para dispositivos con limitaciones energéticas y de memoria. Útil para comunicación sencilla tipo request/response [11].  

---

# Diseño de la red

## Restricciones de diseño
El diseño de red para el sistema planteado debe priorizar confiabilidad en la transmisión de datos, eficiencia energética y alcance en zonas rurales o montañosas. Las decisiones de conectividad se justifican considerando limitaciones de entorno y requisitos de operación continua.

## Tipo de red
Se selecciona el uso de LoRaWAN en la capa de acceso entre sensores y gateways. Esta elección responde a su gran alcance (varios kilómetros en entornos abiertos) y bajo consumo energético, lo cual es indispensable en dispositivos alimentados por baterías o paneles solares [1], [3], [7]. Frente a tecnologías de corto alcance como Wi-Fi o Zigbee, LoRaWAN resulta más adecuado porque no requiere infraestructura de repetidores [2].

Para la transmisión de datos hacia la nube, se opta por NB-IoT o LTE-M. Estas tecnologías utilizan la infraestructura celular existente, lo que reduce costos de despliegue y asegura cobertura en áreas rurales. NB-IoT es ideal en sitios estáticos por su alta penetración en interiores y subsuelo, mientras que LTE-M es útil si se requiere menor latencia y movilidad [1], [4], [8].

---

## Protocolos de red y transporte
La red debe garantizar transmisión confiable en condiciones de conectividad variable. Por ello:

- TCP/IP se adopta como protocolo de transporte, asegurando entrega confiable de los datos hacia la nube. Además es el utilizado por MQTT 

---

## Protocolo de aplicación
El protocolo de aplicación seleccionado es MQTT, por varias razones:

1. Eficiencia en entornos restringidos: Está diseñado para redes con bajo ancho de banda y alta latencia, condiciones típicas en LoRaWAN y NB-IoT [10].  
2. Modelo publish/subscribe: Facilita la transmisión desde múltiples nodos a múltiples clientes sin sobrecargar la red. Esto permite que distintos servicios (alertas, dashboards, almacenamiento) reciban la misma información de forma eficiente.  
3. Calidad de servicio: MQTT permite configurar niveles de QoS. En este caso, se puede usar QoS 0 para telemetría rutinaria y QoS 1 para mensajes críticos de alerta, balanceando confiabilidad y eficiencia. [10]
4. Seguridad integrada: Puede operar sobre TLS y soporta autenticación mediante certificados, lo que asegura protección contra accesos no autorizados [10].  
5. Compatibilidad con plataformas IoT: Servicios como AWS IoT Core y Azure IoT Hub integran MQTT de manera nativa, facilitando la gestión y el escalado [5], [6].

### Flujo de implementación del prótocolo MQTT
1. Sensores:  
   - Recogen variables críticas (humedad, inclinación, lluvia, presión de poros).  
   - Envían los datos al gateway mediante tecnologías de red de bajo consumo y largo alcance.  

2. Gateway:
   - Reúne los datos de múltiples sensores.  
   - Se conecta a Internet mediante redes celulares IoT.  
   - Publica la información en un **broker MQTT** en la nube.  

3. Broker MQTT: 
   - Centraliza los mensajes de todos los sensores.  
   - Usa topics jerárquicos para organizar la información, por ejemplo:  
     - `deslizamientos/punto1/humedad`  
     - `deslizamientos/punto1/inclinacion`  
     - `deslizamientos/punto2/humedad`  
     - `deslizamientos/punto2/inclinacion` 
   - Envía los datos a todos los clientes suscritos a esos topics.  

4. Clientes MQTT:
   - Plataformas IoT, aplicaciones móviles o dashboards locales se suscriben a los topics.  
   - Procesan la información, generan alertas y permiten la visualización en tiempo real.  

El diseño equilibra alcance, bajo consumo energético, confiabilidad y compatibilidad con plataformas comerciales, condiciones claves para la operación de el sistema propuesto.

---

# Validación del Diseño
Por medio de la aplicación Cisco Packet Tracer se verificaó la funcionalidad de los aspectos principales del diseño. A pesar de esto no todo pudo ser verificado por las limitaciones que presenta el mismo CPT, sin embargo, se hizo un máximo esfuerzo en confirmar la mayor parte de las funcionalidades como el uso de redes locales y los protocolos TCP y MQTT.

Mensaje publicado por el publisher MQTT
<img width="948" height="541" alt="image" src="https://github.com/user-attachments/assets/50bb811c-9a47-4162-83b9-669520d9b1b8" />

Mensaje replicado por el broker MQTT
<img width="921" height="571" alt="image" src="https://github.com/user-attachments/assets/cbce8b42-1a43-4f1c-b579-41e4898bf6d7" />

Mensaje recibido por parte del subscriber MQTT
<img width="865" height="911" alt="image" src="https://github.com/user-attachments/assets/314812ca-2cfc-4b06-a9c8-11365c60f063" />

Se demuestra el mensaje recibido solo en el topic "sensor/water", sin embargo, es posible suscribirse a todos los datos de dispositivo IoT.

## Referencias
[1] Euristiq, “4 Types of IoT Networks: Overview & Use Cases,” 2023. [Online]. Available: https://euristiq.com/types-of-iot-networks  

[2] TutorialsPoint, “Types of IoT Networks,” 2024. [Online]. Available: https://www.tutorialspoint.com/internet_of_things/internet_of_things_types_of_iot_networks.htm  

[3] Wikipedia, “Low-power wide-area network (LPWAN),” 2024. [Online]. Available: https://en.wikipedia.org/wiki/Low-power_wide-area_network  

[4] Zipit Wireless, “What Is IoT Connectivity? 12 Types Compared,” 2024. [Online]. Available: https://www.zipitwireless.com/blog/iot-connectivity-what-it-is-and-how-to-choose-the-right-option  

[5] IoT Analytics, “The IoT cloud: Microsoft Azure vs. AWS vs. Google Cloud,” 2023. [Online]. Available: https://iot-analytics.com/iot-cloud  

[6] 31West, “IoT Platforms Comparison: AWS, Azure, Google, IBM, Cisco,” 2023. [Online]. Available: https://www.31west.net/blog/iot-platforms-comparison-aws-azure-google-ibm-cisco  

[7] LoRa Alliance, “LoRaWAN® 1.0.4 Specification,” 2020. [Online]. Available: https://lora-alliance.org  

[8] M. Bosson, “NB-IoT vs LTE-M: A comparison of the two IoT technologies,” onomondo.com, May 10, 2023. https://onomondo.com/blog/nb-iot-vs-lte-m-a-comparison-of-the-two-iot-technology-standards

[9] Mukhadin Beschokov, “¿Qué es el protocolo CoAP? Significado y arquitectura,” Wallarm, Feb. 04, 2025. https://lab.wallarm.com/what/que-es-el-protocolo-coap-significado-y-arquitectura/?lang=es/

[10] “¿Qué es MQTT? Definición y detalles,” www.paessler.com. https://www.paessler.com/es/it-explained/mqtt/

[11] Cloudflare, “What Is TCP/IP? | Cloudflare,” Cloudflare. Available: https://www.cloudflare.com/learning/ddos/glossary/tcp-ip/
‌
‌
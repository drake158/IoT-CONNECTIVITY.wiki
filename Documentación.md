# Índice
> 1. [Introducción](https://github.com/drake158/IoT-CONNECTIVITY/wiki/Documentaci%C3%B3n#introducci%C3%B3n)
> 2. [Entendimiento del Sistema]()
> 2. [Investigación Preliminar](https://github.com/drake158/IoT-CONNECTIVITY/wiki/Documentaci%C3%B3n#investigaci%C3%B3n-preliminar)

---

# Introducción

Este proyecto tiene como objetivo el diseño del esquema de red necesario para la implementación de un sistema IoT de detección de deslizamientos. A continuación se documemnta la investigación preliminar de tipos de red y protocolos de red con el fin de determinar que tipo y protocolos son óptimos para la implementación del sistema IoT. Además se comprobará la funcionalidad y efectividad del sistema a través de una simulación de red en Cisco Packet Tracer.

---

# Entendimiento del Diseño

La detección temprana de deslizamientos requiere recopilar datos de variables como lluvia, humedad del suelo, presión de poros y desplazamiento del terreno. Estos datos son generados por sensores en campo que, gracias a la conectividad IoT, pueden transmitirse en tiempo real a centros de monitoreo para análisis y alertas. La aplicación de redes IoT permite superar barreras geográficas y garantizar vigilancia continua incluso en áreas de difícil acceso [1].

---

# Investigación Preliminar

A continuación se presenta la investigación llevada a cabo previo al diseño de red de este sistema IoT.

## Tipo de red y ecosistema IoT

La selección del tipo de red es fundamental para garantizar la eficiencia del sistema. En este escenario, distintas tecnologías podrían considerarse para conectar los sensores:

# Tipos de red IoT y plataformas IoT

## Tipos de red IoT

Existen varios tipos de redes IoT que se utilizan dependiendo del alcance, el consumo energético y las condiciones del entorno:

- **LPWAN (Low-Power Wide Area Network):**  
  Incluye tecnologías como **LoRaWAN** y **Sigfox**. Estas redes ofrecen gran cobertura con bajo consumo energético, lo que las hace ideales para sensores remotos en áreas rurales o montañosas. Sin embargo, presentan limitaciones en el ancho de banda y la frecuencia de transmisión de datos [1], [3].

- **Redes celulares para IoT:**  
  NB-IoT y LTE-M son estándares 3GPP diseñados específicamente para IoT. Se apoyan en la infraestructura de operadores móviles, ofrecen buena penetración en interiores y herramientas de gestión a escala. Su desventaja son los posibles costos de suscripción y el consumo energético mayor en algunos escenarios [1].

- **Redes de corto alcance (PAN/LAN):**  
  Tecnologías como **Wi-Fi**, **Bluetooth Low Energy (BLE)**, **Zigbee** o **NFC**. Son útiles en entornos cerrados y despliegues densos, con buen ancho de banda y estabilidad. Su limitación principal es el alcance reducido y, en el caso de Wi-Fi, un consumo energético elevado [2].

- **Redes en malla (Mesh):**  
  Protocolos como Zigbee o Thread permiten que los nodos actúen como repetidores, extendiendo la cobertura y mejorando la redundancia. Son útiles en áreas con obstáculos físicos, aunque aumentan la complejidad de la red y la latencia [1].

- **Redes satelitales:**  
  Empleadas en lugares sin conectividad terrestre. Brindan cobertura global, pero implican costos más altos, mayor consumo energético y mayor latencia [4].

---

## Plataformas IoT

Las plataformas IoT son entornos que permiten gestionar dispositivos, recibir datos, analizarlos y generar acciones automáticas. Algunas de las más importantes son:

- **AWS IoT Core (Amazon):**  
  Ofrece ingesta segura de datos vía MQTT y HTTPS, gestión de dispositivos y escalabilidad. Se integra con otros servicios de AWS para análisis en tiempo real y machine learning. Puede implicar costos crecientes a medida que aumenta el número de dispositivos [5].

- **Microsoft Azure IoT Hub:**  
  Permite comunicación segura entre dispositivos y la nube, además de análisis avanzado con la suite de Azure. Soporta IoT Edge para procesamiento local. Su adopción depende de la familiaridad con el ecosistema Azure [5].

- **Google Cloud IoT Core:**  
  Integra dispositivos mediante MQTT/HTTP y conecta los datos con servicios como BigQuery y Dataflow. Sin embargo, Google ha reducido el soporte a este servicio, por lo que requiere verificar su disponibilidad actual [6].

- **IBM Watson IoT:**  
  Centrado en analítica avanzada e inteligencia artificial. Está orientado a aplicaciones industriales y ofrece herramientas de visualización. Tiene menor adopción que AWS o Azure en algunos sectores [6].

- **Plataformas emergentes y open-source:**  
  Ejemplos como **Cloud4IoT** buscan integrar nube y *edge computing*, permitiendo procesamiento distribuido. Son útiles en casos donde la latencia y la resiliencia local son críticas [7].

---

## Protocolos de red relevantes

Los protocolos de comunicación son un elemento esencial en el diseño del sistema. El diseño de red debe integrar protocolos en varias capas:

- **LoRaWAN (enlace):** Controla la comunicación de baja potencia y gran alcance entre nodos y *gateways* [2].  
- **TCP/IP sobre NB-IoT o LTE-M (transporte):** Asegura la entrega confiable de mensajes hacia la nube [3].  
- **MQTT (aplicación):** Protocolo ligero de *publish/subscribe* muy utilizado en IoT por su eficiencia en redes de bajo ancho de banda [5].  
- **CoAP (alternativa):** Puede emplearse en dispositivos con recursos extremadamente limitados, aunque no tiene el mismo nivel de adopción industrial que MQTT [6].

---

# Diseño de Red

El protocolo **MQTT** aparece como una de las opciones más relevantes para este tipo de sistema:

- Diseñado para **redes inestables o de bajo ancho de banda**, lo que lo hace apto en entornos con LoRaWAN [5].  
- Permite diferentes niveles de **calidad de servicio (QoS)**, lo cual facilita elegir entre eficiencia energética y fiabilidad en la entrega de mensajes.  
- Se integra de forma nativa en **plataformas IoT** (AWS, Azure) y en *network servers* de LoRaWAN como ChirpStack, que publican los datos en *topics* MQTT [7].  
- Ofrece **seguridad mediante TLS** y autenticación con certificados, lo que refuerza la protección de la información transmitida [4].

## Posible flujo de datos con MQTT
1. Los sensores transmiten datos vía LoRaWAN al gateway.  
2. El gateway envía la información al *network server* (ej. ChirpStack).  
3. El *network server* publica mensajes en un **broker MQTT**.  
4. La plataforma IoT en la nube procesa los datos, los almacena y genera alertas según las reglas definidas.

---

## Referencias
- [1] Vidushi, “IoT-Based Early Landslide Detection System,” psiborg.in, Feb. 07, 2023. https://psiborg.in/iot-based-early-landslide-detection-and-warning-system/
- [2] The Things Network, “What are LoRa and LoRaWAN?,” The Things Network, 2020. https://www.thethingsnetwork.org/docs/lorawan/what-is-lorawan/
‌- [3] M. Bosson, “NB-IoT vs LTE-M: A comparison of the two IoT technologies,” onomondo.com, May 10, 2023. https://onomondo.com/blog/nb-iot-vs-lte-m-a-comparison-of-the-two-iot-technology-standards/

[1] Euristiq, “4 Types of IoT Networks: Overview & Use Cases,” 2023. [Online]. Available: https://euristiq.com/types-of-iot-networks  
[2] TutorialsPoint, “Types of IoT Networks,” 2024. [Online]. Available: https://www.tutorialspoint.com/internet_of_things/internet_of_things_types_of_iot_networks.htm  
[3] Wikipedia, “Low-power wide-area network (LPWAN),” 2024. [Online]. Available: https://en.wikipedia.org/wiki/Low-power_wide-area_network  
[4] Zipit Wireless, “What Is IoT Connectivity? 12 Types Compared,” 2024. [Online]. Available: https://www.zipitwireless.com/blog/iot-connectivity-what-it-is-and-how-to-choose-the-right-option  
[5] IoT Analytics, “The IoT cloud: Microsoft Azure vs. AWS vs. Google Cloud,” 2023. [Online]. Available: https://iot-analytics.com/iot-cloud  
[6] 31West, “IoT Platforms Comparison: AWS, Azure, Google, IBM, Cisco,” 2023. [Online]. Available: https://www.31west.net/blog/iot-platforms-comparison-aws-azure-google-ibm-cisco  
[7] F. Davoli et al., “Cloud4IoT: a heterogeneous, distributed and autonomic cloud platform for the IoT,” *arXiv preprint arXiv:1810.01839*, 2018. [Online]. Available: https://arxiv.org/abs/1810.01839
‌
‌




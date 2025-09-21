# Índice
> 1. [Introducción](https://github.com/drake158/IoT-CONNECTIVITY/wiki/Documentaci%C3%B3n#introducci%C3%B3n)
> 2. [Entendimiento del Sistema]()
> 2. [Investigación Preliminar](https://github.com/drake158/IoT-CONNECTIVITY/wiki/Documentaci%C3%B3n#investigaci%C3%B3n-preliminar)

# Introducción
Este proyecto tiene como objetivo el diseño del esquema de red necesario para la implementación de un sistema IoT de detección de deslizamientos. A continuación se documemnta la investigación preliminar de tipos de red y protocolos de red con el fin de determinar que tipo y protocolos son óptimos para la implementación del sistema IoT. Además se comprobará la funcionalidad y efectividad del sistema a través de una simulación de red en Cisco Packet Tracer.

# Entendimiento del Sistema

El sistema IoT propuesto está orientado a la detección temprana de deslizamientos de tierra mediante la integración de sensores distribuidos en zonas de riesgo. Estos sensores pueden incluir acelerómetros, inclinómetros y medidores de humedad del suelo, los cuales permiten monitorear en tiempo real las condiciones que anteceden a un movimiento de masa. La conectividad IoT ofrece un beneficio clave: la posibilidad de recolectar, transmitir y analizar datos de manera continua desde ubicaciones remotas, permitiendo generar alertas tempranas que ayuden a mitigar riesgos y salvar vidas (Intrieri et al., 2012).

# Investigación Preliminar

A continuación se presenta la investigación llevada a cabo previo al diseño de red de este sistema IoT.

## Tipo de red y ecosistema IoT

La selección del tipo de red es fundamental para garantizar la eficiencia del sistema. En zonas rurales o montañosas, donde la infraestructura de telecomunicaciones es limitada, tecnologías como LoRaWAN son altamente recomendables, ya que ofrecen bajo consumo energético y gran alcance (LoRa Alliance, 2023). Si en la zona existe cobertura celular, tecnologías como NB-IoT o LTE-M resultan adecuadas debido a su capacidad de transmitir datos de baja velocidad con excelente penetración incluso en condiciones adversas (GSMA, 2020). El uso de Wi-Fi solo sería viable en áreas con infraestructura establecida, lo cual no es común en escenarios de deslizamientos.
\
En cuanto a plataformas IoT, existen alternativas comerciales y de código abierto que permiten administrar la conectividad y el análisis de datos. Entre ellas se destacan AWS IoT Core, que ofrece escalabilidad y servicios integrados de análisis en la nube (Amazon, 2023); Microsoft Azure IoT Hub, orientado a ecosistemas empresariales (Microsoft, 2022); y soluciones open-source como ThingsBoard o el ecosistema Eclipse IoT, que permiten flexibilidad y personalización.
\
## Protocolos de red relevantes
Los protocolos de comunicación son un elemento esencial en el diseño del sistema. Entre los más utilizados en IoT se encuentran:
\
* MQTT (Message Queuing Telemetry Transport): diseñado para aplicaciones de bajo consumo de ancho de banda y entornos con conectividad inestable. Su modelo de publicador/suscriptor facilita que los sensores actúen como publicadores de datos y que los servidores o dashboards se suscriban para recibir la información en tiempo real (OASIS, 2019; HiveMQ, 2022).
\
* CoAP (Constrained Application Protocol): optimizado para dispositivos con recursos limitados, ofrece eficiencia en consumo de energía, aunque menos extendido que MQTT (Shelby et al., 2014).
\
* HTTP/HTTPS: ampliamente utilizado, pero más pesado en comparación con otros protocolos, lo que lo hace menos eficiente en sistemas que requieren transmisión constante de datos con bajo consumo. \
\
Para el caso de la detección de deslizamientos, el protocolo MQTT es la opción más adecuada, ya que combina eficiencia, confiabilidad y tolerancia a redes inestables, lo cual es clave en áreas rurales y montañosas. Su implementación se daría mediante sensores que actúan como clientes MQTT, enviando datos a un broker (ejemplo: Mosquitto o AWS IoT Core), el cual se encarga de distribuir la información hacia las plataformas de análisis y los sistemas de alerta temprana. Esto garantiza que la comunicación sea ligera, robusta y escalable.

# Investigación Preliminar

## 1. Understanding Your Design
La detección temprana de deslizamientos requiere recopilar datos de variables como lluvia, humedad del suelo, presión de poros y desplazamiento del terreno. Estos datos son generados por sensores en campo que, gracias a la conectividad IoT, pueden transmitirse en tiempo real a centros de monitoreo para análisis y alertas [1]. La aplicación de redes IoT permite superar barreras geográficas y garantizar vigilancia continua incluso en áreas de difícil acceso.

---

## 2. Consider the Network Type
En este escenario, distintas tecnologías podrían considerarse para conectar los sensores:

- **LoRaWAN:** Proporciona comunicación de largo alcance y bajo consumo, ideal para áreas rurales o montañosas donde los nodos deben funcionar con energía solar o baterías [2].  
- **NB-IoT y LTE-M:** Tecnologías celulares específicas para IoT que ofrecen cobertura amplia y soporte en redes móviles ya desplegadas. Se adaptan bien como *backhaul* desde los *gateways* hacia la nube [3].  
- **Plataformas IoT en la nube:** Servicios como **AWS IoT Core** o **Azure IoT Hub** reciben datos de campo, los almacenan de forma segura y permiten aplicar reglas automáticas para activar alertas [4].

---

## 3. Network Protocols
El diseño de red debe integrar protocolos en varias capas:

- **LoRaWAN (enlace):** Controla la comunicación de baja potencia y gran alcance entre nodos y *gateways* [2].  
- **TCP/IP sobre NB-IoT o LTE-M (transporte):** Asegura la entrega confiable de mensajes hacia la nube [3].  
- **MQTT (aplicación):** Protocolo ligero de *publish/subscribe* muy utilizado en IoT por su eficiencia en redes de bajo ancho de banda [5].  
- **CoAP (alternativa):** Puede emplearse en dispositivos con recursos extremadamente limitados, aunque no tiene el mismo nivel de adopción industrial que MQTT [6].

---

## 4. Incorporate MQTT
El protocolo **MQTT** aparece como una de las opciones más relevantes para este tipo de sistema:

- Diseñado para **redes inestables o de bajo ancho de banda**, lo que lo hace apto en entornos con LoRaWAN [5].  
- Permite diferentes niveles de **calidad de servicio (QoS)**, lo cual facilita elegir entre eficiencia energética y fiabilidad en la entrega de mensajes.  
- Se integra de forma nativa en **plataformas IoT** (AWS, Azure) y en *network servers* de LoRaWAN como ChirpStack, que publican los datos en *topics* MQTT [7].  
- Ofrece **seguridad mediante TLS** y autenticación con certificados, lo que refuerza la protección de la información transmitida [4].

### Posible flujo de datos con MQTT
1. Los sensores transmiten datos vía LoRaWAN al gateway.  
2. El gateway envía la información al *network server* (ej. ChirpStack).  
3. El *network server* publica mensajes en un **broker MQTT**.  
4. La plataforma IoT en la nube procesa los datos, los almacena y genera alertas según las reglas definidas.

---

## Referencias
[1] U.S. Geological Survey, “Monitoring,” Landslide Hazards Program, 2024. [Online]. Available: https://www.usgs.gov/programs/landslide-hazards/monitoring  
[2] M. Ragnoli *et al.*, “LoRa-Based Wireless Sensors Network for Rockfall and Landslide Monitoring,” *J. Low Power Electron. Appl.*, vol. 12, no. 3, 2022.  
[3] GSMA, “NB-IoT & LTE-M—Summary Report,” Apr. 2024. [Online]. Available: https://www.gsma.com/iot/nbiot-ltem  
[4] AWS, “Device communication protocols—AWS IoT Core,” Docs, 2025. [Online]. Available: https://docs.aws.amazon.com/iot/latest/developerguide/protocols.html  
[5] OASIS, *MQTT Version 3.1.1*, Std., 2014. [Online]. Available: http://docs.oasis-open.org/mqtt/mqtt/v3.1.1  
[6] Z. Shelby *et al*., “The Constrained Application Protocol (CoAP),” RFC 7252, IETF, 2014.  
[7] ChirpStack Docs, “MQTT Integration,” 2025. [Online]. Available: https://www.chirpstack.io



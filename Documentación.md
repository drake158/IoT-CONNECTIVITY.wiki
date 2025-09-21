# Índice
> 1. [Introducción](https://github.com/drake158/IoT-CONNECTIVITY/wiki/Documentaci%C3%B3n#introducci%C3%B3n)
> 2. [Entendimiento del Sistema]()
> 2. [Investigación Preliminar](https://github.com/drake158/IoT-CONNECTIVITY/wiki/Documentaci%C3%B3n#investigaci%C3%B3n-preliminar)
---
# Introducción
Este proyecto tiene como objetivo el diseño del esquema de red necesario para la implementación de un sistema IoT de detección de deslizamientos. A continuación se documemnta la investigación preliminar de tipos de red y protocolos de red con el fin de determinar que tipo y protocolos son óptimos para la implementación del sistema IoT. Además se comprobará la funcionalidad y efectividad del sistema a través de una simulación de red en Cisco Packet Tracer.
---
## Entendimiento del Diseño
La detección temprana de deslizamientos requiere recopilar datos de variables como lluvia, humedad del suelo, presión de poros y desplazamiento del terreno. Estos datos son generados por sensores en campo que, gracias a la conectividad IoT, pueden transmitirse en tiempo real a centros de monitoreo para análisis y alertas. La aplicación de redes IoT permite superar barreras geográficas y garantizar vigilancia continua incluso en áreas de difícil acceso. 
---
# Investigación Preliminar

A continuación se presenta la investigación llevada a cabo previo al diseño de red de este sistema IoT.

## Tipo de red y ecosistema IoT

La selección del tipo de red es fundamental para garantizar la eficiencia del sistema. En este escenario, distintas tecnologías podrían considerarse para conectar los sensores:

- **LoRaWAN:** Proporciona comunicación de largo alcance y bajo consumo, ideal para áreas rurales o montañosas donde los nodos deben funcionar con energía solar o baterías [2].  
- **NB-IoT y LTE-M:** Tecnologías celulares específicas para IoT que ofrecen cobertura amplia y soporte en redes móviles ya desplegadas. Se adaptan bien como *backhaul* desde los *gateways* hacia la nube [3].  
- **Plataformas IoT en la nube:** Servicios como **AWS IoT Core** o **Azure IoT Hub** reciben datos de campo, los almacenan de forma segura y permiten aplicar reglas automáticas para activar alertas [4].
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



# Índice
> 1. [Introducción](https://github.com/drake158/IoT-CONNECTIVITY/wiki/Documentaci%C3%B3n#introducci%C3%B3n)
> 2. [Entendimiento del Sistema]()
> 2. [Investigación Preliminar](https://github.com/drake158/IoT-CONNECTIVITY/wiki/Documentaci%C3%B3n#investigaci%C3%B3n-preliminar)

# Introducción
Este proyecto tiene como objetivo el diseño del esquema de red necesario para la implementación de un sistema IoT de detección de deslizamientos. A continuación se documemnta la investigación preliminar de tipos de red y protocolos de red con el fin de determinar que tipo y protocolos son óptimos para la implementación del sistema IoT. Además se comprobará la funcionalidad y efectividad del sistema a través de una simulación de red en Cisco Packet Tracer.

# Entendimiento del Sistema

El sistema IoT propuesto está orientado a la detección temprana de deslizamientos de tierra mediante la integración de sensores distribuidos en zonas de riesgo. Estos sensores pueden incluir acelerómetros, inclinómetros y medidores de humedad del suelo, los cuales permiten monitorear en tiempo real las condiciones que anteceden a un movimiento de masa. La conectividad IoT ofrece un beneficio clave: la posibilidad de recolectar, transmitir y analizar datos de manera continua desde ubicaciones remotas, permitiendo generar alertas tempranas que ayuden a mitigar riesgos y salvar vidas (Intrieri et al., 2012).

# Investigación Preliminar

## Tipo de red y ecosistema IoT
\
La selección del tipo de red es fundamental para garantizar la eficiencia del sistema. En zonas rurales o montañosas, donde la infraestructura de telecomunicaciones es limitada, tecnologías como LoRaWAN son altamente recomendables, ya que ofrecen bajo consumo energético y gran alcance (LoRa Alliance, 2023). Si en la zona existe cobertura celular, tecnologías como NB-IoT o LTE-M resultan adecuadas debido a su capacidad de transmitir datos de baja velocidad con excelente penetración incluso en condiciones adversas (GSMA, 2020). El uso de Wi-Fi solo sería viable en áreas con infraestructura establecida, lo cual no es común en escenarios de deslizamientos.
\
En cuanto a plataformas IoT, existen alternativas comerciales y de código abierto que permiten administrar la conectividad y el análisis de datos. Entre ellas se destacan AWS IoT Core, que ofrece escalabilidad y servicios integrados de análisis en la nube (Amazon, 2023); Microsoft Azure IoT Hub, orientado a ecosistemas empresariales (Microsoft, 2022); y soluciones open-source como ThingsBoard o el ecosistema Eclipse IoT, que permiten flexibilidad y personalización.
\
## Protocolos de red relevantes
\
Los protocolos de comunicación son un elemento esencial en el diseño del sistema. Entre los más utilizados en IoT se encuentran:
\
MQTT (Message Queuing Telemetry Transport): diseñado para aplicaciones de bajo consumo de ancho de banda y entornos con conectividad inestable. Su modelo de publicador/suscriptor facilita que los sensores actúen como publicadores de datos y que los servidores o dashboards se suscriban para recibir la información en tiempo real (OASIS, 2019; HiveMQ, 2022).
\
CoAP (Constrained Application Protocol): optimizado para dispositivos con recursos limitados, ofrece eficiencia en consumo de energía, aunque menos extendido que MQTT (Shelby et al., 2014).
\
HTTP/HTTPS: ampliamente utilizado, pero más pesado en comparación con otros protocolos, lo que lo hace menos eficiente en sistemas que requieren transmisión constante de datos con bajo consumo (Zanella et al., 2014). \
\
Para el caso de la detección de deslizamientos, el protocolo MQTT es la opción más adecuada, ya que combina eficiencia, confiabilidad y tolerancia a redes inestables, lo cual es clave en áreas rurales y montañosas. Su implementación se daría mediante sensores que actúan como clientes MQTT, enviando datos a un broker (ejemplo: Mosquitto o AWS IoT Core), el cual se encarga de distribuir la información hacia las plataformas de análisis y los sistemas de alerta temprana. Esto garantiza que la comunicación sea ligera, robusta y escalable.


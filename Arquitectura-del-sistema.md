# Arquitectura del sistema

<img width="751" height="442" alt="Arquitectura" src="https://github.com/user-attachments/assets/369c0a30-7ff2-4516-8e95-3abcae29e670" />


El sistema está compuesto por tres módulos principales:

1. **Collar del animal (GPS + LoRa TX)**
2. **Gateway de recepción y procesamiento (SG2002 + LoRa RX)**
3. **Servidor de monitoreo**

Esta arquitectura permite capturar la posición del animal, transmitirla de forma inalámbrica y determinar si un bovino sale del rango permitido.

## 1. Collar del Animal

El collar funciona como **nodo emisor**. Está conformado por:

**Microcontrolador ESP32**  
Es la unidad principal de procesamiento del collar. Lee los datos provenientes del módulo GPS, gestiona el empaquetamiento de la información y controla la transmisión LoRa. Su bajo consumo, conectividad integrada y capacidad de cómputo lo hacen adecuado para prototipos de telemetría rural.

**Sensor GPS NEO-6M**  
Obtiene coordenadas geográficas (latitud/longitud) con la precisión suficiente para zonas rurales. Tiene bajo consumo y tiempos de adquisición adecuados para un prototipo alimentado con batería.

**Módulo LoRa RA-01 (TX)**  
Transmite las coordenadas del GPS mediante la modulación LoRa en **915 MHz**, tecnología indicada para comunicación de largo alcance en áreas rurales y con poca infraestructura de telecomunicaciones.

El collar es un dispositivo autónomo orientado únicamente a la transmisión. La optimización energética no es crítica en esta fase del prototipo.

## 2. Gateway (SG2002 + LoRa RX)

El gateway opera como **unidad receptora y de procesamiento local**. Sus funciones incluyen:

- Recepción de datos LoRa enviados por el collar.
- Procesamiento en el procesador **SG2002**.
- Validación del rango permitido (100 m en el prototipo).
- Envío de información al servidor mediante **Ethernet o WiFi**.

El SG2002 sirve como puente entre la red LoRa y el sistema IP del servidor, permitiendo ejecutar lógica de control en Linux.

## 3. Servidor de Monitoreo (Versiones futuras)

El servidor centraliza la información proveniente del gateway y ofrece:

- **Procesamiento de datos** y almacenamiento.
- **Detección de salida de rango** mediante geocercas simples.
- **Interfaz Web / Dashboard** para visualización en tiempo real o histórica.

Puede ejecutarse en un computador local o en un servicio web.

## Flujo de Información del Sistema

1. El GPS obtiene la posición del bovino.  
2. El collar transmite la posición vía LoRa.  
3. El gateway recibe la trama LoRa y la procesa.  
4. El SG2002 envía los datos al servidor mediante Ethernet/WiFi.  
5. El servidor analiza la información, detecta anomalías y presenta los datos en una interfaz.


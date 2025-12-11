<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Especificaciones técnicas del hardware utilizado</h1>
<h2>GPS — u‑blox NEO‑6M 0‑001</h2>

Parámetro | Características
-- | --
Tipo de módulo | u‑blox NEO‑6M (versión 0‑001)
Voltaje de operación | 2.7–3.6 V DC (según variante)
Interfaz de comunicación | UART
Baud‑rate por defecto | 9600 bps (configurable)
Frecuencia de actualización | Hasta 5 Hz
Sensibilidad | ~ −161 dBm (rastreo)
Precisión | ~ ±2.5 m CEP
Protocolos soportados | NMEA, UBX, RTCM
Tipo de antena | Cerámica integrada o externa (según módulo)
Dimensiones | 16 × 12.2 × 2.4 mm
Temperatura de operación | −40 °C a +85 °C

</body></html><!--EndFragment-->
</body>
</html>


<html>
<body>
<!--StartFragment--><h2 data-pm-slice="1 3 []"><span>Módulos LoRa R2 (TX y RX)</span></h2><blockquote><p><span>Nota: Las especificaciones corresponden a módulos LoRa de arquitectura estándar basados en tecnología Semtech, útiles como referencia.</span></p></blockquote><h3><span>Características generales</span></h3>

Parámetro | Características
-- | --
Frecuencia operativa | 863–870 MHz o 902–928 MHz (según región)
Potencia de transmisión | +20 a +26 dBm
Sensibilidad de recepción | Hasta −139 dBm (SF12, BW 125 kHz)
Modulación | LoRa, FSK/GFSK
Interfaz | UART o SPI (según versión)
Consumo en TX | ~120–150 mA (módulos estándar)
Consumo en RX | ~40 mA
Conector de antena | U.FL u otro según modelo
Temperatura de operación | −40 °C a +85 °C

<!--EndFragment-->
</body>
</html>


<html>
<body>
<!--StartFragment--><h2 data-pm-slice="1 3 []"><span>Gateway de recepción y procesamiento (SG2002 + LoRa R2 RX)</span></h2><h3><span>SG2002 — Procesamiento principal</span></h3>

Parámetro | Características
-- | --
Tipo de dispositivo | Unidad de procesamiento / gateway
Procesador | Arquitectura industrial (según modelo SG2002)
Interfaz principal | UART/SPI/Ethernet (según versión)
Voltaje de operación | 5 V o 12 V dependiendo del modelo
Conectividad | Ethernet / LoRa RX según configuración
Soporte de protocolos | TCP/UDP, paquetes LoRa procesados

<!--EndFragment-->
</body>
</html>


<html>
<body>
<!--StartFragment--><h2 data-pm-slice="1 3 []"><span>ESP32 — Microcontrolador</span></h2>

Parámetro | Características
-- | --
Arquitectura | Tensilica Xtensa LX6 (dual-core)
Frecuencia del CPU | Hasta 240 MHz
Memoria RAM | ~520 KB SRAM interna
Flash | 4 MB (según módulo)
Conectividad | WiFi 802.11 b/g/n, Bluetooth 4.2 BLE
ADC | 12 bits, hasta 18 canales
DAC | 8 bits, 2 canales
UART/SPI/I2C | Múltiples buses disponibles
Voltaje de operación | 3.0–3.6 V
GPIOs | ~34 pines (según board)
Consumo | Bajo consumo, modos deep-sleep

<!--EndFragment-->
</body>
</html>
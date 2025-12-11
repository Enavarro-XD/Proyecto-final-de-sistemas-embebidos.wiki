
# Descripción General del Sistema

Se implementó un sistema de comunicación punto a punto inalámbrica utilizando tecnología LoRa (Long Range) para la transmisión de datos de geolocalización. El sistema consta de dos nodos:

## Nodo 1 (Base):

- **Procesador:** SG2002 (arquitectura RISC-V)

- **Transceptor:** LoRa R2 (SX1278/SX1276)

- **Función:** Receptor de coordenadas GPS y cálculo de distancia

## Nodo 2 (Remoto):

- **Microcontrolador:** ESP32

- **Transceptor:** LoRa R2 (SX1278/SX1276)

- **GPS:** Módulo u-blox NEO-6M

- **Función:** Adquisición de coordenadas GPS y transmisión al nodo base

# Configuración del Subsistema SPI en SG2002
Acceso al sistema SG2002 (LicheeRV Nano) vía terminal serial.

![SPI-2](https://github.com/user-attachments/assets/ab51be0b-d45a-4850-979e-756c7b5c1356)

##  Habilitación del Bus SPI
El procesador SG2002 requiere la configuración manual del multiplexor de pines (pinmux) para habilitar la comunicación SPI:
![SPIDEV HABILITADO](https://github.com/user-attachments/assets/fda51f30-0a07-4a75-b9af-a2e611dd41bb)
```
# Configuración de registros de control de pines
devmem 0x030010D0 b 0x01  # Pin CLK - SPI Clock
devmem 0x030010DC b 0x01  # Pin MOSI - Master Out Slave In
devmem 0x030010E0 b 0x01  # Pin MISO - Master In Slave Out
devmem 0x030010E4 b 0x01  # Pin CS - Chip Select
```

## Selección de Función de Pines
Según la documentación del SG2002, cada pin GPIO puede multiplexarse para diferentes funciones. Para el pin 501_DB:
<html>
<body>
<!--StartFragment-->

**Registro:** 0x8f827064 - Se configuró con valor 0x1 para habilitar función SPI.
![Pines SPI](https://github.com/user-attachments/assets/2fa9d121-0f8f-4b63-a691-9535e83ce91a)

Valor | Función | Descripción
-- | -- | --
0 | PMR_501_DB_VO35 | Función alternativa 0
1 | SP12_501 | SPI - Función principal
2 | IIC1_SDA | I2C Data
3 | PMR_GP10[21] | GPIO
4 | CMV_NCK1 | Clock de video
5 | UART3_RTS | UART Ready To Send
6 | PMR_SPINOKL_NIS0 | Función por defecto
7 | PMR[7] | Función alternativa 7

<!--EndFragment-->
</body>
</html>



## Verificación del Driver SPI



```
# Verificación de dispositivo creado
ls /dev/spi*
# Output esperado: /dev/spidev0.0

# Comprobación en el kernel
dmesg | grep -i spi
# Output: spi-spidev spi0.0: spidev registered as minor 0
```
![SPIDEV HABILITADO](https://github.com/user-attachments/assets/fda51f30-0a07-4a75-b9af-a2e611dd41bb)

![SPI-3](https://github.com/user-attachments/assets/7a7d7863-28f1-4de5-82e3-84e776fe1981)

![SPI-4](https://github.com/user-attachments/assets/68618c33-9e3e-4cb3-95ef-4cf2c03dc03e)


## Configuración Manual de Registros
Comandos ejecutados para configurar los pines SPI.
![Archivo Pines SPI](https://github.com/user-attachments/assets/0b33812d-ee45-45d0-8441-76f4c8b44370)

# Desarrollo del Software SPI
## Compilación
Proceso de compilación para arquitectura

<img width="1600" height="79" alt="Funcionamiento del SPI" src="https://github.com/user-attachments/assets/5303fd07-a8a7-48c7-b70f-3e6d12544b2d" />

## Transferencia al Sistema Embebido
Transferencia del programa vía protocolo Zmodem.
<img width="900" height="842" alt="SPI 4" src="https://github.com/user-attachments/assets/04c30a00-ebce-411a-8f78-4b213e1d9331" />

# Pruebas y Validación
##  Ejecución del Programa de Prueba
<img width="1600" height="185" alt="SPI 3" src="https://github.com/user-attachments/assets/fe4a5a0b-bc48-4117-98a1-88aeefde99a0" />


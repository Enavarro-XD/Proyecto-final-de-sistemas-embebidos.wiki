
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
# Conexión física de pines

<html><head></head><body>

Pin LoRa | Señal | Pin Milk-V Duo 256M | Conexión / Nota (Columna parcial en la imagen)
-- | -- | -- | --
VCC | 3,3 V | 3V3_OUT | Alimentación SX1278/RA-02
GND | GND | GND | Referencia común
SCK | Reloj SPI | SPI0_SCK | Bus SPI
MOSI | Datos M$\rightarrow$E | SPI0_MOSI | Milk-V $\rightarrow$ LoRa
MISO | Datos E$\rightarrow$M | SPI0_MISO | LoRa $\rightarrow$ Milk-V
NSS/CS | Chip Select | SPI0_CS0 | Asociado a /dev/spidev0.0
RST | Reset | 3,3 V (fijo) | Reset hardware siempre activado
DIO0 | IRQ/RxDone (opt) | GPIO libre (opcional) | Reservado para futura implementación

</body></html>

# Configuración del Subsistema SPI en SG2002
En esta etapa inicial, se estableció comunicación serial con la placa SG2002 (LicheeRV Nano) mediante terminal. Se utilizó un adaptador USB-serial configurado a 115200 baudios. El sistema operativo embebido Linux solicitó credenciales, ingresando como usuario root para obtener privilegios administrativos necesarios para la configuración del hardware.

### Acceso al sistema SG2002 (LicheeRV Nano) vía terminal serial.

![SPI-2](https://github.com/user-attachments/assets/ab51be0b-d45a-4850-979e-756c7b5c1356)

##  Habilitación del Bus SPI
Se realizó un inventario de dispositivos disponibles en /dev para verificar el estado del driver SPI. La ausencia de archivos spidev* confirmó que el subsistema SPI no estaba habilitado en el kernel. Se observaron múltiples dispositivos cvl_vc_dec* (relacionados con procesamiento de video), pero ningún dispositivo de comunicación SPI.


El procesador SG2002 requiere la configuración manual del multiplexor de pines (pinmux) para habilitar la comunicación SPI:
![SPIDEV HABILITADO](https://github.com/user-attachments/assets/fda51f30-0a07-4a75-b9af-a2e611dd41bb)

Utilizando el comando devmem, se escribieron valores directamente en los registros de control del SoC. Se configuraron cuatro registros consecutivos (0x030010D0, 0x030010DC, 0x030010E0, 0x030010E4) con el valor 0x01, asignando la función SPI a los pines correspondientes: CLK, MOSI, MISO y CS respectivamente.

```
# Configuración de registros de control de pines
devmem 0x030010D0 b 0x01  # Pin CLK - SPI Clock
devmem 0x030010DC b 0x01  # Pin MOSI - Master Out Slave In
devmem 0x030010E0 b 0x01  # Pin MISO - Master In Slave Out
devmem 0x030010E4 b 0x01  # Pin CS - Chip Select
```

## Selección de Función de Pines
Se consultó la documentación específica del SG2002 para identificar los registros de control de multiplexación de pines (pinmux). El documento muestra que el pin 501_DB puede configurarse para 8 funciones diferentes, incluyendo SPI (opción 1). El registro de control 0x8f827064 determina la función asignada a este pin.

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
### Proceso de compilación para arquitectura
En el sistema de desarrollo (host x86_64), se compiló el código C para SPI utilizando el toolchain RISC-V. El compilador riscv64-unknown-linux-musl-gcc generó código binario compatible con la arquitectura del SG2002. Se aplicaron flags de optimización (-O2) y se deshabilitó información de debug (-g0) para reducir el tamaño del ejecutable.

<img width="1600" height="79" alt="Funcionamiento del SPI" src="https://github.com/user-attachments/assets/5303fd07-a8a7-48c7-b70f-3e6d12544b2d" />

## Transferencia al Sistema Embebido
### Transferencia del programa vía protocolo Zmodem.

El ejecutable compilado (spi o spt) se transfirió desde el sistema de desarrollo al SG2002 utilizando el protocolo Zmodem a través de la conexión serial. El comando rz (receive Zmodem) en el embebido recibió el archivo de 10,256 bytes a una velocidad de 11,050 BPS. La transferencia se completó exitosamente.

<img width="900" height="842" alt="SPI 4" src="https://github.com/user-attachments/assets/04c30a00-ebce-411a-8f78-4b213e1d9331" />

# Deshabilitación del subsistema wifi
## Problema identificado 
El SoC SG2002 comparte recursos hardware entre múltiples periféricos. En este caso, los pines SPI2 estaban siendo utilizados por el subsistema WiFi, creando un conflicto de recursos. Para solucionarlo se implementó el comando:

```
# Comando ejecutado para liberar los recursos SPI:
/etc/init.d/S30wifi stop
```

# Pruebas y Validación
##  Ejecución del Programa de Prueba

Una vez transferido el ejecutable, se ejecutó con ./spt. El programa realizó una prueba básica de comunicación SPI enviando la secuencia {1, 2, 3, 4, 5}. La salida "12345" confirmó que: (1) el programa se ejecutó correctamente, (2) el bus SPI está funcional, y (3) se puede enviar datos a través de la interfaz.
El programa envía la secuencia {1, 2, 3, 4, 5} a través del bus SPI, confirmando comunicación básica.
```
# Comando ejecutado:
./spt

# Salida:
12345
```

<img width="1600" height="185" alt="SPI 3" src="https://github.com/user-attachments/assets/fe4a5a0b-bc48-4117-98a1-88aeefde99a0" />

## Verificación del sistema en funcuinamiento

Se verificó que el sistema operativo continuó funcionando correctamente después de la configuración SPI. Se observaron servicios en ejecución como input-event-daemon, nettest, temptest y udhcpc. El mensaje "HELLO WORLD" indica scripts de inicio personalizados, y la ausencia de errores críticos confirma la estabilidad del sistema.

<img width="900" height="733" alt="Transferencia de Archivos spi" src="https://github.com/user-attachments/assets/def47e87-f8a0-46fb-b4ab-af76b82e45b2" />
<img width="1600" height="185" alt="Transferencia de Archivos spi 2" src="https://github.com/user-attachments/assets/31e9f4ca-3857-4272-9cd6-8a03cacc7060" />

<img width="900" height="733" alt="Transferencia de Archivos spi 3" src="https://github.com/user-attachments/assets/04b996d3-9029-4102-993d-8dd8a097c797" />
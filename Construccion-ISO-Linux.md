# **Paso 1: Clonación del Repositorio licheeervnano**

## **Descripción General**

En este paso inicial se realizó la clonación del repositorio oficial de **licheeervnano**, el cual contiene el SDK completo y las herramientas de desarrollo necesarias para generar imágenes Linux personalizadas para la plataforma **Milk-V Duo** basada en arquitectura **RISC-V**.

## **Objetivo Técnico**

Establecer el entorno de desarrollo completo mediante la obtención del código fuente, scripts de construcción, configuraciones de hardware y toolchain necesarios para el desarrollo de sistemas embebidos en la plataforma CV1812CP.

## **Prerrequisitos del Sistema**

### **Dependencias de Software**
```bash
# Paquetes esenciales para el entorno de desarrollo
sudo apt-get update
sudo apt-get install -y \
    build-essential \
    git \
    wget \
    unzip \
    bc \
    swig \
    libncurses5-dev \
    libncursesw5-dev \
    libssl-dev \
    python3 \
    python3-pip \
    python3-setuptools \
    device-tree-compiler \
    rsync \
    cpio \
    file
```
# Radio Baliza con procesador SG2002

## ¿Como se desarrolló?

Trabajamos con la placa Milk-V Duo 256M, la cual utiliza el procesador SG2002. Usamos el núcleo RISC-V, a través de un SDK del fabricante basado en Buildroot, disponibles en GitHub. Nuestro entorno de compilación es Linux Ubuntu +22.04.

La placa arranca desde una microSD con dos particiones: FAT32 (boot) y EXT4 (rootfs). El firmware, kernel y rootfs se generan usando el SDK y posteriormente el fsbl se empaqueta mediante el fiptool desarrollado por el fabricante, lo que permite cargarlo correctamente en la placa.

Posteriormente se hace uso del repositorio [milkv-zephyros](https://github.com/milkv-zephyros) para instalar Zephyr OS en un núcleo secundario.

***

### 1. Acerca Milk-V Duo 256M

#### Hardware usado
* **Procesador:** SG2002

***

### 3. ¿Cómo se inicia la CPU?

Componentes esenciales para utilizar la CPU:

| Componente | Nombre completo |
| :--- | :--- |
| **DTS** | Device Tree Source operativo. |
| **Kernel** | Núcleo del sistema de procesos. |
| **Bootloader** | Cargador de arranque. |
| **Rootfs** | Root Filesystem - librerías. |
| **U-Boot** | Universal Bootloader para sistemas embebidos. |

Los componentes se ingresan a la **microSD**.
Los archivos que la SD contiene son:
* `fip.bin`
* Kernel (Image)
* Device Tree (DTS)
* RootFS (EXT4)

El proceso se realizó desde un PC con **Ubuntu 22.04+** siguiendo los pasos especificados en el repositorio.
2. Clonación del Repositorio Principal

```
# Clonar el repositorio oficial
git clone https://github.com/milkv-duo/duo-buildroot-sdk.git
cd duo-buildroot-sdk
```

3. Verificación de la Integridad del Repositorio
```
# Verificar la estructura del repositorio clonado
ls -la
```
Estructura esperada:
```
duo-buildroot-sdk/
├── build/                 
├── buildroot-2021.05/    
├── freertos/             
├── fsbl/                 
├── linux_5.10/           
├── opensbi/              
├── u-boot-2021.10/       
├── build.sh              
├── device/               
└── install/              
```

<img width="600" height="600" alt="Paso 1" src="https://github.com/user-attachments/assets/cd96eb28-573c-4839-b309-9e6b8046d358" />

## **Paso 2: Modificación de la imagen Linux**

En esta etapa se llevó a cabo la personalización de la imagen Linux generada por el SDK duo-buildroot, adaptando el sistema operativo embebido a los requerimientos específicos del proyecto. Este proceso es fundamental porque determina las capacidades finales de la Milk-V Duo en ejecución y define qué componentes se integran en el sistema base.
### Componentes técnicos modificados
#### Buildroot Configuration
A través de la herramienta menuconfig de Buildroot se seleccionan paquetes, servicios, librerías y utilidades incluidas dentro del rootfs. Las modificaciones más relevantes comprenden:
- Activación de herramientas de debugging (extensiones de BusyBox, gdbserver, strace).
- Inclusión de utilidades de espacio de usuario para SPI, I2C, UART u otros periféricos.
- Configuración del sistema de inicio (BusyBox init o SysV init).
- Habilitación de herramientas de red como ifconfig, iproute2 y dropbear.
### Kernel Configuration
Mediante linux-menuconfig se ajustaron diversos parámetros del kernel para habilitar o mejorar soporte funcional:

- Activación de controladores (SPI, I2C, PWM, GPIO, CSI/ISP, USB).
- Ajustes de seguridad (LSM, namespaces).
- Parámetros de rendimiento (tickless kernel, ajustes del scheduler).
- Configuración para permitir módulos cargables dinámicamente.

### Root Filesystem (rootfs)
El rootfs fue adaptado para ajustarse a los requisitos del proyecto:

- Incorporación de scripts personalizados dentro de /etc/init.d/.
- Ajuste de permisos y estructura de directorios.
- Inclusión de binarios externos adicionales cuando se requiere.
- Modificación del archivo inittab para definir procesos en el arranque.

### Device Tree (opcional)
Si el hardware requiere soporte adicional, se realizan modificaciones en el árbol de dispositivos:

- Ajuste de nodos DTS para nuevos periféricos o buses.
- Configuración de GPIOs, clocks o regulators.
- Activación de nuevos dispositivos según la arquitectura CV1812.

### Optimización del sistema

Buildroot permite optimizar la imagen final para reducir tamaño y mejorar eficiencia. Se aplicaron:

- Eliminación de paquetes no utilizados.
- Uso de toolchain musl para obtener binarios livianos.
- Habilitación de optimizaciones como LTO (si están soportadas por el toolchain).

## Resultado del Paso 2

Cargar la configuración defconfig del proyecto Milkv Duo 256M
```
cd ~/duo-buildroot-sdk
```
Ejecuta el defconfig correspondiente al modelo
```
make defconfig cv1812cp_milkv_duo256m_sd
```
```
build/boards/cv181x/cv1812cp_milkv_duo256m_sd/cv1812cp_milkv_duo256m_sd_defconfig
```
Se verifica en la salida que se cargaron variables como:
- PROJECT, CHIP_ARCH, SDK VERSION, CROSS_COMPILE_PREFIX,
- rutas de kernel y U-Boot, archivo de particiones, etc.

El proceso concluye con la generación de una imagen Linux personalizada compuesta por:

- Kernel (uImage)
- Device Tree (DTB)
- Root filesystem (rootfs)

Estos componentes quedan listos para integrarse con U-Boot en el siguiente paso del pipeline de construcción del sistema.

<img width="600" height="543" alt="Paso 2" src="https://github.com/user-attachments/assets/2f8adbc8-10b3-4954-835d-3722fc182e31" />

# **Paso 3: Configuración y compilación del bootloader U-Boot**

En este paso se realizó la configuración del bootloader U-Boot 2021.10, encargado de inicializar el sistema y cargar el kernel Linux en la Milk-V Duo. La personalización del arranque es crucial porque define desde qué medio de almacenamiento se cargará el sistema, qué periféricos estarán disponibles durante el boot y qué características internas del SoC quedarán habilitadas.

## Modificaciones técnicas realizadas en U-Boot

A partir de la configuración abierta con:
```
make uboot-menuconfig

```

se accedió al menú Boot options → Boot media, visible en la imagen de referencia. En este menú se habilitaron las fuentes de arranque requeridas por el proyecto.

La configuración final quedó así:

- NAND Flash: deshabilitado
- OneNAND: deshabilitado
- QSPI Flash: deshabilitado
- SATA: deshabilitado
- SD/EMMC: habilitado (selección marcada con [*])
- SPI Flash: deshabilitado

Esto establece que U-Boot prioriza el arranque desde SD/EMMC, lo cual es coherente con el uso de una tarjeta SD como medio primario para cargar el kernel y el root filesystem durante el desarrollo.

## Efecto de la configuración aplicada

Al habilitar únicamente el soporte para SD/EMMC:

- Se reduce el tamaño del binario de U-Boot al eliminar soportes innecesarios.
- Se acelera el proceso de detección de medio de arranque durante boot.
- Se evita potenciales conflictos de drivers y tiempo de inicialización.
- Se optimiza la carga del kernel para entornos de desarrollo que operan exclusivamente desde SD.

Una vez guardada la configuración, se procede a la compilación completa de U-Boot dentro del pipeline de Buildroot con:
```
make -j$(nproc)

```

Este comando integra automáticamente:

- El bootloader U-Boot modificado
- El kernel Linux
- El device tree
- El root filesystem
- Las herramientas del SDK para la arquitectura RISC-V

Al finalizar, Buildroot genera las imágenes finales en:
```
output/images/

```

y quedan listas para el siguiente paso: empaquetado y flasheo de la tarjeta SD.

<img width="800" height="861" alt="Paso 3" src="https://github.com/user-attachments/assets/a4d76365-7ff5-4d75-938b-99f21568d02d" />

# **Paso 4: Configuración del entorno persistente de U-Boot (Environment Storage)**

En esta etapa se definió dónde y cómo se almacenarán de forma persistente las variables de entorno de U-Boot. Estas variables controlan la secuencia de arranque, los comandos automáticos, la ubicación del kernel, las rutas del rootfs, los argumentos del sistema y cualquier modificación dinámica que se cargue durante el boot. Configurar correctamente este entorno es esencial para garantizar que los cambios sobrevivan entre reinicios y se mantenga un flujo de arranque coherente.
## Selección del backend de almacenamiento del environment
```
Environment  ---> 

```
se establecieron las siguientes opciones, visibles en la referencia proporcionada:

- El entorno sí se almacena (no se seleccionó “Environment is not stored”).
- No se usa EEPROM, EXT2, EXT4 ni NAND como destino.
- Environment in an MMC device: habilitado ([*])
- Environment in SPI Flash: deshabilitado.

Con esto, U-Boot guarda sus variables en la tarjeta SD (MMC), lo cual es ideal en sistemas donde la SD es el medio principal para desarrollo, pruebas y actualizaciones.
## Soporte para entorno redundante
Se activó:
```
[*] Enable redundant environment support
```
Este mecanismo crea dos copias del environment (primary y redundant).
Si una se corrompe —por apagado inesperado o error de escritura— U-Boot puede recuperar la otra sin afectar el arranque.
## Parámetros específicos para el almacenamiento en SD/MMC
Tal como queda configurado en la captura:
- Dispositivo (mmc dev): 0 → corresponde normalmente a la tarjeta SD física.
- Partición: 1 (mmc 0:1) → el environment se guarda en la primera partición con formato FAT.
- Archivo de entorno principal: uboot.env
- Archivo redundante: uboot-redund.env
- Always append environment with new data: habilitado
Esto fuerza a U-Boot a sobrescribir la información previa con seguridad, evitando mezclar configuraciones antiguas y nuevas.
El diseño final del environment queda estructurado para integrarse sin problemas con la secuencia de boot definida en pasos anteriores.

<img width="1600" height="861" alt="Paso 4" src="https://github.com/user-attachments/assets/597f2a23-d97b-4610-ae76-6988dc050a17" />
# **Paso 5: Ejecución de U-Boot y validación del cargador de kernel (FIT image)**
Al iniciar la placa con la tarjeta SD ya preparada, U-Boot muestra la secuencia inicial de arranque. Los parámetros del dominio, los HARTs, la configuración PMP y demás detalles del entorno RISC-V se despliegan correctamente, confirmando que el bootloader está funcionando y que se ejecuta en modo S con los privilegios esperados.

U-Boot detecta la memoria DRAM, inicializa el controlador MMC y selecciona automáticamente la tarjeta SD como dispositivo raíz. El ambiente de entorno se carga desde la FAT siguiendo exactamente lo configurado en los pasos previos:
se leen uboot.env y su redundante, lo que confirma que el mecanismo de almacenamiento del environment está operativo.

Cuando el temporizador de autostart llega a cero, U-Boot ejecuta la rutina por defecto de carga del kernel desde la partición 0 del MMC. El FIT image (itb) se localiza correctamente en la dirección configurada, y de hecho llega a cargarse en memoria. La transferencia aparece completa —los 9 MB aproximadamente— lo que indica que ni el lector SD ni el sistema de archivos están fallando.

El problema surge justo después, cuando U-Boot intenta analizar el FIT. 
Muestra:
```
Could not find configuration node
ERROR: can't get kernel image!
```
Este mensaje revela que el FIT image carece de un nodo de configuración válido o que no coincide con el nombre que U-Boot espera. El nodo de configuración es el que le indica qué kernel, qué device-tree (DTB) y qué parámetros se deben activar durante el arranque. Si el FIT no incluye ese nodo o fue generado con un nombre distinto, U-Boot simplemente no puede continuar.

Tras ese error, el bootloader deja al usuario en la línea de comandos interactiva:
```
cv181x_c906#
```
Esto demuestra que U-Boot está funcional y que la comunicación con los dispositivos de arranque es correcta, pero el FIT actual no tiene la estructura necesaria para arrancar un kernel utilizable.

<img width="800" height="861" alt="Paso 5" src="https://github.com/user-attachments/assets/9a20d339-3382-4e5a-8b60-1c4486225f34" />

# **Corrección del error de arranque asociado a las variables de entorno en U-Boot**

Durante el proceso de arranque desde la tarjeta SD en la Milk-V Duo se presentó un fallo recurrente en U-Boot, donde el cargador no lograba localizar el nodo de configuración dentro del FIT Image. El mensaje clave era:
```
ERROR: can't get kernel image!
Could not find configuration node

```
Este síntoma apuntaba inmediatamente a un problema en el pipeline de carga del kernel, más específicamente en la forma en que U-Boot estaba interpretando las variables de entorno vinculadas al arranque. La tarjeta SD contenía los artefactos correctos (Image, boot.sd, rootfs, dtb), pero la secuencia de arranque definida en bootcmd estaba sobrescribiendo parámetros esenciales.

## Diagnóstico del Problema
Al inspeccionar el entorno con:


```
printenv
printenv bootcmd

```
se encontró que bootcmd estaba configurado para ejecutar sdboot, pero la definición de esta misma variable había sido alterada por una línea residual dentro del entorno:
```
cain_boot=setenv bootargs ${reserved_mem} ${root} ${mtdparts} console=$consoledev,$baudrate $othbootargs; mmc dev ${sddev} && fatload mmc ${sddev} ${uImage_addr} Image;
```
Este fragmento no solo redefinía bootargs, sino que también ejecutaba una secuencia distinta a la esperada para sdboot. En consecuencia, U-Boot terminaba cargando la imagen en la dirección correcta pero sin un bootargs coherente, lo que impedía al kernel localizar su configuración.

## Acción Correctiva
Se redefinió explícitamente la variable bootcmd para apuntar al comando deseado (cain_boot), y se persistió esta modificación:
```
setenv bootcmd 'run cain_boot'
saveenv
printenv bootcmd
```
La ejecución de saveenv confirmó que el entorno se almacenó correctamente en la partición FAT, evitando que el cambio se perdiera al reiniciar.
Posteriormente se verificó la integridad del entorno completo ejecutando nuevamente:
```
printenv
```
## Inicialización de variables

<img width="1000" height="234" alt="INICIALIZAR VARIABLES" src="https://github.com/user-attachments/assets/d6d78f56-af0e-48d5-b3d8-11414e45ee0a" />

## Visualización de variables

<img width="816" height="765" alt="Visualización de las variables" src="https://github.com/user-attachments/assets/5626cf96-a31c-4844-a965-a30ffd544824" />
<img width="816" height="765" alt="Visualización de las variables 2" src="https://github.com/user-attachments/assets/3960fe21-76f1-40df-8133-fb24ab2aa4d1" />

## Solución al problema de variables de entorno

<img width="444" height="95" alt="Solucion al problema de variables de entorno" src="https://github.com/user-attachments/assets/564b0675-b906-47f2-9eb1-05e9f359b25e" />

<img width="816" height="765" alt="Verificacion de variables oka" src="https://github.com/user-attachments/assets/4a9c1570-f52c-4486-a913-e03c0052e8fd" />


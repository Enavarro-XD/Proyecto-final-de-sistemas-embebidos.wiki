[data-radix-scroll-area-viewport]{scrollbar-width:none;-ms-overflow-style:none;-webkit-overflow-scrolling:touch;}
[data-radix-scroll-area-viewport]::-webkit-scrollbar{display:none}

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
## Proceso de Clonación
1. Selección del Directorio de Trabajo

```
# Crear directorio de trabajo para el proyecto
mkdir -p ~/embedded-projects/milkv-duo
cd ~/embedded-projects/milkv-duo
```
2. Clonación del Repositorio Principal

```
# Clonar el repositorio oficial de licheeervnano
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

<img width="600" height="861" alt="Paso 3" src="https://github.com/user-attachments/assets/a4d76365-7ff5-4d75-938b-99f21568d02d" />


<img width="1600" height="861" alt="Paso 4" src="https://github.com/user-attachments/assets/597f2a23-d97b-4610-ae76-6988dc050a17" />
<img width="1600" height="861" alt="Paso 5" src="https://github.com/user-attachments/assets/9a20d339-3382-4e5a-8b60-1c4486225f34" />
<img width="1452" height="761" alt="Visualización de las variables" src="https://github.com/user-attachments/assets/5626cf96-a31c-4844-a965-a30ffd544824" />
<img width="1600" height="621" alt="Compiladores" src="https://github.com/user-attachments/assets/459cd410-9d44-48de-8a17-4a7e6b9475b3" />
<img width="1600" height="79" alt="Funcionamiento del SPI" src="https://github.com/user-attachments/assets/7c99e3d6-beea-45a9-a69f-cb22efe24cc1" />
<img width="1600" height="234" alt="INICIALIZAR VARIABLES" src="https://github.com/user-attachments/assets/d6d78f56-af0e-48d5-b3d8-11414e45ee0a" />
<img width="444" height="95" alt="Solucion al problema de variables de entorno" src="https://github.com/user-attachments/assets/564b0675-b906-47f2-9eb1-05e9f359b25e" />
<img width="1600" height="700" alt="Verificacion de variables oka" src="https://github.com/user-attachments/assets/4a9c1570-f52c-4486-a913-e03c0052e8fd" />
<img width="816" height="765" alt="Visualización de las variables 2" src="https://github.com/user-attachments/assets/3960fe21-76f1-40df-8133-fb24ab2aa4d1" />

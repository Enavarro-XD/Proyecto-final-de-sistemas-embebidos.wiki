# Monitoreo Bovino mediante Sistema Embebido con SG2002

## Integrantes 
- Juan Andrés Villanueva
- Jesús Miguel Ocampo
- Edgar Alfonso Navarro Pérez
## Resumen 
Este proyecto presenta el desarrollo de un prototipo para el monitoreo de animales bovinos utilizando un sistema embebido basado en el procesador SG2002. El objetivo es establecer una comunicación entre un módulo GPS y una estación base, empleando tecnología LoRa como enlace de largo alcance.
El prototipo busca demostrar la viabilidad de un sistema de seguimiento básico que permita determinar si un animal se encuentra dentro o fuera de un rango establecido (Por ejemplo 100 metros), abordando problemáticas comunes en zonas rurales de difícil como pérdida, robo y dificultad de supervisión del ganado.
# Introducción

En las zonas rurales del sur del Cesar, el monitoreo del ganado bovino representa un desafío constante para los pequeños productores. La pérdida, el robo o la simple dispersión de los animales genera afectaciones económicas considerables, especialmente para campesinos que dependen directamente de la actividad ganadera. La falta de herramientas tecnológicas accesibles acentúa esta problemática y limita la capacidad de respuesta ante situaciones donde la ubicación del animal es crítica.

Este proyecto propone el desarrollo de un prototipo académico de sistema de monitoreo basado en tecnologías embebidas. El núcleo del sistema es el procesador SG2002, encargado de gestionar la comunicación y el procesamiento de datos provenientes de un dispositivo montado en el animal. Dicho dispositivo incorpora un módulo GPS NEO-6M para obtener la ubicación y un módulo LoRa RA-01 para transmitir la información hacia una estación base.

El objetivo principal es establecer un enlace funcional entre el collar prototipo y el SG2002, permitiendo determinar si el animal se encuentra dentro o fuera de un perímetro definido de 100 metros. Aunque no se busca crear un producto listo para uso comercial, el prototipo demuestra la viabilidad de integrar tecnologías de geolocalización y comunicación de largo alcance en soluciones ganaderas.

Este trabajo documenta el proceso de diseño, interconexión, comunicación y pruebas realizadas, proporcionando una base técnica para futuros desarrollos más robustos o adaptaciones orientadas a entornos reales.





## Contenido del Wiki

- [Descripción del problema](./Descripcion-del-problema)
- [Arquitectura del sistema](./Arquitectura-del-sistema)
- [Hardware utilizado](./Hardware-utilizado)
- [Construcción de la imagen Linux para SG2002](./Construccion-ISO-Linux)
- [Protocolos de comunicación](./Protocolos-de-comunicacion)
- [Interconexión y pruebas](./Interconexion-y-pruebas)
- [Resultados y análisis](./Resultados-y-analisis)
- [Conclusiones](./Conclusiones)

## Descripción del problema

## Introducción

## Propuesta de solución
### Descripción
#### Procesador-SG2002
#### Modulo-LORA RA01
#### Modulo-NEO6M 
### Construcción e Instalación  de imagen ISO Linux
### Protocolos de comunicación
### Interconexión de modulos con procesador SG2002
### Resultados y Analisis
### Conclusiones
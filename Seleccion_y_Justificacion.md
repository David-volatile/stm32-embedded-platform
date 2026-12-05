# Selección y justificación del microcontrolador

**Dispositivo seleccionado:** STM32F411CEU6 — STMicroelectronics

---

## 1. Contexto del proyecto

## 1.1 Objetivo de la plataforma

Esta investigación tiene como objetivo evaluar y justificar la selección del STM32F411CEU6 como unidad de procesamiento para una plataforma de hardware.

El análisis no se limita a las características individuales del microcontrolador. Busca determinar si su arquitectura, capacidad de procesamiento, recursos de memoria, periféricos y características eléctricas son adecuados para los requisitos del sistema.

También se estudiarán sus limitaciones y las posibles soluciones arquitectónicas para ampliar las capacidades de la plataforma, incluyendo la integración de componentes externos y el uso de múltiples microcontroladores cuando resulte técnicamente conveniente.

La selección deberá estar respaldada por documentación del fabricante, análisis de los requisitos y decisiones de diseño justificadas.

## 1.2 Alcance y aplicaciones

La plataforma estará orientada inicialmente al desarrollo de un sistema embebido para la adquisición de datos, el procesamiento de sensores y el control en tiempo real. Su primera aplicación será una computadora de vuelo experimental, en la que se trabajará con sensores inerciales y ambientales.

El desarrollo estará basado en el microcontrolador STM32F411CEU6 e incluirá los circuitos necesarios para su funcionamiento, alimentación, programación, depuración y comunicación con componentes externos.

El alcance inicial comprende:

- Adquisición y procesamiento de datos provenientes de sensores.
- Comunicación mediante interfaces SPI, I2C y UART.
- Gestión de temporización y tareas periódicas.
- Control de periféricos externos.
- Posibilidad de comunicación con otros microcontroladores.
- Exploración de mecanismos de supervisión y detección de errores.

Aunque la plataforma tendrá como aplicación de referencia una computadora de vuelo, su desarrollo será experimental.

En esta etapa, el objetivo es diseñar y validar el hardware en un entorno de laboratorio. El proceso también permitirá profundizar en los fundamentos del diseño electrónico, comprender la integración de los distintos componentes y adquirir criterios de diseño tanto para hardware como para firmware.

## 1.3 Criterios de selección.

La selección del microcontrolador se evaluará teniendo en cuenta distintos aspectos relacionados con los requisitos de la plataforma:

-**1**Capacidad de procesamiento
-**2**Memoria
-**3**Periféricos e interfaces
-**4**Características eléctricas
-**5**Integración física
-**6**Desarrollo y depuración

# Documentación del Proyecto IIoT — Banco de dosificación con brazo robótico y jeringa

Bienvenido a la wiki del proyecto de **Internet Industrial de las Cosas (IIoT) 2026-2** (Universidad de la Sabana). Documenta el gemelo digital de un banco de dosificación: un **brazo robótico de 5 GDL** toma un tubo del estandarte, lo coloca bajo una **jeringa** que acciona con su propio movimiento, espera el goteo y lo devuelve. El banco usa agua y representa, a escala, el proceso de dosificación de yodo-131 estudiado en la entrega anterior (no se manipula material radiactivo).

## Arquitectura en una línea

`CODESYS (PC: lógica + HMI + gemelo)` —**Modbus TCP**→ `ESP32 de proceso (IR 22 + motor 18)` —**MQTT**→ `ESP32 del brazo (servos)`

## Índice

| # | Página | Contenido |
|---|---|---|
| 1 | [Contexto y requisitos](1-Contexto-y-Requisitos) | Problema, objetivo, alcance, requisitos y estándares |
| 2 | [Arquitectura ISO 23247](2-Arquitectura-ISO-23247) | Capas del gemelo digital, diagrama de bloques, hardware |
| 3 | [Comunicaciones: Modbus TCP y MQTT](3-Comunicaciones-Modbus-y-MQTT) | Mapa de registros, tópicos MQTT, handshake de órdenes |
| 4 | [Máquina de estados (IEC 61131-3)](4-Maquina-de-Estados) | Estados, transiciones, enclavamientos, fallos |
| 5 | [Implementación en CODESYS](5-Implementacion-CODESYS) | Estructura del proyecto, POUs, cómo abrirlo y ejecutarlo |
| 6 | [HMI y gemelo digital](6-HMI-y-Gemelo-Digital) | Pantalla, indicadores y herramientas de prueba |
| 7 | [IA: regresión lineal](7-IA-Regresion-Lineal) | Modelo carrera→volumen, calibración, pseudocódigo |
| 8 | [Pruebas y KPIs](8-Pruebas-y-KPIs) | Resultados con el banco real, plan de pruebas y KPIs |
| 9 | [Limitaciones y trabajo futuro](9-Limitaciones-y-Trabajo-Futuro) | Alcance, límites conocidos y mejoras |
| 10 | [Uso de IA en el proyecto](10-Uso-de-IA) | Declaración exigida por el enunciado |
| 11 | [Anexo: código ST](11-Anexo-Codigo-ST) | Código fuente documentado del PLC |
| 12 | [Referencias](12-Referencias) | Estándares y fuentes |
| 13 | [Anexo: montaje y esquemas](13-Anexo-Montaje-y-Esquemas) | Fotos, pines e interconexión |
| 14 | [Firmware del ESP32 de proceso](14-Firmware-ESP32-Proceso) | Módulos, motor de la jeringa, diagnóstico y código |
| 15 | [Firmware del brazo y contrato de integración](15-Firmware-Brazo) | Fases, MQTT, token, rearme local y código |

> **Estado del proyecto:** el banco funciona de extremo a extremo con hardware real. CODESYS (maestro Modbus TCP) se comunica con el ESP32 de proceso; este lee el IR del soporte, acciona el motor de la jeringa y reenvía las órdenes por MQTT al ESP32 del brazo, que mueve los servos. El ciclo completo (fase 1, fase 2, dosificación con el motor, confirmación y fase 3) se ejecutó de principio a fin varias veces con el equipo real; los tiempos medidos están en la página 8. El proyecto CODESYS compila sin errores ni advertencias. La calibración de la dosis con balanza está en curso y el paro físico es trabajo futuro (páginas 8 y 9).

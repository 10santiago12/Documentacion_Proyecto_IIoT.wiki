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
| 6 | [HMI y gemelo digital](6-HMI-y-Gemelo-Digital) | Pantalla, indicadores, modo simulación |
| 7 | [IA: regresión lineal](7-IA-Regresion-Lineal) | Modelo carrera→volumen, calibración, pseudocódigo |
| 8 | [Pruebas y KPIs](8-Pruebas-y-KPIs) | Plan de pruebas, KPIs, estado de validación |
| 9 | [Limitaciones y trabajo futuro](9-Limitaciones-y-Trabajo-Futuro) | Lo que NO está validado |
| 10 | [Uso de IA en el proyecto](10-Uso-de-IA) | Declaración exigida por el enunciado |
| 11 | [Anexo: código ST](11-Anexo-Codigo-ST) | Código fuente documentado del PLC |
| 12 | [Referencias](12-Referencias) | Estándares y fuentes |
| 13 | [Anexo: montaje y esquemas](13-Anexo-Montaje-y-Esquemas) | Fotos, pines e interconexión |
| 14 | [Firmware del ESP32 de proceso](14-Firmware-ESP32-Proceso) | Módulos, motor de la jeringa, diagnóstico y código |
| 15 | [Firmware del brazo y contrato de integración](15-Firmware-Brazo) | Fases, MQTT, token, rearme local y código |

> **Estado honesto del proyecto:** el programa CODESYS compila sin errores ni advertencias y su lógica está lista para simulación; **todavía no se ha probado con el hardware real** (ESP32, sensores IR y brazo). Cada página indica qué está hecho, qué es una suposición y qué falta validar.

# 1. Contexto y requisitos

## 1.1 Problema y proceso

La entrega 2 estudió la dosificación de yodo-131 (Pronuclear): manipulación física del recipiente, medición gravimétrica, enclavamientos, MQTT, gemelo digital, registro e IA. Para el prototipo se representa **una parte del proceso con agua** y un montaje de bajo costo, sin intervenir la empresa y sin material radiactivo.

El banco dispone de un brazo (5 GDL + pinza, 7 servos); **no hay bomba, válvulas ni celda de carga**. El brazo mueve el tubo y un **motor (servo)** comandado por el ESP32 de proceso oprime el émbolo de una jeringa de 10 mL.

## 1.2 Ciclo del proceso

1. Tomar el tubo del **estandarte**.
2. Llevarlo al **soporte de dosificación** bajo la aguja.
3. Dejarlo y retirar la pinza.
4. **Dosificar**: con el tubo detectado por el IR, el PLC espera 3 s y ordena el motor; el motor oprime el émbolo (barrido 180° → 0°, pausa 0,5 s, 0° → 180°).
5. Esperar el goteo y verificar.
6. Recoger el tubo, retirarlo de la aguja y devolverlo al estandarte.
7. Registrar el ciclo (ID, dosis, resultado, fallos).

## 1.3 Objetivo del prototipo

Implementar y validar un gemelo digital funcional (PLC + HMI + comunicaciones + regresión lineal) que ejecute el ciclo completo con enclavamientos y trazabilidad, usando componentes de prototipado rápido.

## 1.4 Requisitos (ISO/IEC/IEEE 29148, resumen)

| Código | Tipo | Requisito | Estado |
|---|---|---|---|
| RF-01 | Funcional | Transportar el recipiente entre estandarte y soporte y devolverlo | Lógica implementada; falta demostración física (el estandarte no tiene sensor: la toma y la devolución se confirman con el aviso de fin del brazo) |
| RF-02 | Funcional | Dosificar según una consigna | El motor entrega un barrido fijo; **dosis estimada por el modelo, no medida** (sin sensor de dosis) |
| RF-03 | Funcional | Enclavamiento: no activar el motor sin tubo en el soporte | Implementado (IR del pin 22 estable 3 s + comunicación + brazo sano; el ESP32 lo vuelve a comprobar antes de mover el motor) |
| RF-04 | Funcional | Comunicación bidireccional (telemetría y actuación) | Contrato Modbus y MQTT definido; firmware del ESP32 de proceso incluido (página 14); el del brazo lo desarrolla otra persona |
| RF-05 | Funcional | Registro de ciclos y eventos | Historial de 20 ciclos y 8 eventos en el PLC |
| RF-06 | Funcional | Función de IA | Regresión lineal por mínimos cuadrados |
| RNF-01 | No funcional | Fallo de comunicación o respuesta inesperada detiene la secuencia | Implementado (latidos, timeouts, IDs) |
| RNF-02 | No funcional | Sin reanudación automática tras fallo | Implementado (REARMAR deliberado) |
| RNF-03 | No funcional | Hardware de prototipado rápido (ESP32, IR FC-51) | Cumple |

## 1.5 Estándares aplicados

IEC 61131-3 (lenguaje ST, POUs), ISO 23247-2 (arquitectura del gemelo), ISO/IEC/IEEE 29148 (requisitos), Modbus Application Protocol, MQTT 3.1.1.

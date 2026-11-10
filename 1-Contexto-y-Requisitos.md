# 1. Contexto y requisitos

## 1.1 Problema y proceso

La entrega 2 estudió la dosificación de yodo-131 (Pronuclear): manipulación física del recipiente, medición gravimétrica, enclavamientos, MQTT, gemelo digital, registro e IA. Para el prototipo se representa **una parte del proceso con agua** y un montaje de bajo costo, sin intervenir la empresa y sin material radiactivo.

El banco dispone de un brazo de 5 GDL con pinza (7 servos) construido y programado por el equipo; **no hay bomba, válvulas ni celda de carga**. El brazo mueve el tubo y un **motor (servo)** comandado por el ESP32 de proceso oprime el émbolo de una jeringa de 10 mL.

## 1.2 Ciclo del proceso

1. **Habilitación local del brazo**: una persona apoya el brazo y ejecuta `ARM WORK` y `AUTO ENABLE` en su consola serie.
2. **Fase 1** (orden 1): el brazo se acerca al tubo y cambia la pinza de 90° a 135° (se pretende tomarlo; el ángulo no confirma agarre).
3. **Fase 2** (orden 2): lo lleva bajo la jeringa y mantiene la pinza; el brazo sostiene el tubo durante la carga.
4. **Dosificar** (orden 5): el IR del pin 22 detecta el tubo, el PLC espera 3 s y ordena el motor local, que oprime el émbolo (barrido 180° → 0°, pausa 0,5 s, 0° → 180°). Esta orden no se envía al brazo.
5. Esperar el goteo y **confirmar al brazo** que terminó la operación externa (orden 4, sin movimiento).
6. **Fase 3** (orden 3): el brazo lleva el tubo al segundo soporte y cambia la pinza a 101°. Si eso libera el tubo debe comprobarse físicamente.
7. Registrar el ciclo (ID, dosis, resultado, fallos). El ciclo termina: el siguiente exige una nueva habilitación local del brazo.

## 1.3 Objetivo del prototipo

Implementar y validar un gemelo digital funcional (PLC + HMI + comunicaciones + regresión lineal) que ejecute el ciclo completo con enclavamientos y trazabilidad, usando componentes de prototipado rápido.

## 1.4 Requisitos (ISO/IEC/IEEE 29148, resumen)

| Código | Tipo | Requisito | Estado |
|---|---|---|---|
| RF-01 | Funcional | Transportar el recipiente a la toma, bajo la jeringa y al segundo soporte | Cumplido y demostrado con el banco real: el ciclo completo (fases 1, 2 y 3 y dosificación) se ejecutó de principio a fin varias veces (solo hay un IR, bajo la jeringa: el resto de fases se confirma con el aviso de fin del brazo) |
| RF-02 | Funcional | Dosificar según una consigna | El motor entrega un barrido fijo y el PLC calcula la dosis con el modelo; la calibración con balanza está en curso (sin sensor de dosis en línea) |
| RF-03 | Funcional | Enclavamiento: no activar el motor sin tubo en el soporte | Implementado y probado: el IR del pin 22 debe ver el tubo, hay una espera previa al motor (`Cfg_T_PreMotor`), comunicación y brazo sanos; el ESP32 lo vuelve a comprobar antes de mover el motor (fallo 20 si no hay tubo) |
| RF-04 | Funcional | Comunicación bidireccional (telemetría y actuación) | Implementado y probado con el banco real: Modbus TCP (PC ↔ ESP32 de proceso) y MQTT (ESP32 de proceso ↔ ESP32 del brazo); firmware de ambos en las páginas 14 y 15 |
| RF-05 | Funcional | Registro de ciclos y eventos | Historial de 20 ciclos y 8 eventos en el PLC |
| RF-06 | Funcional | Función de IA | Regresión lineal por mínimos cuadrados |
| RNF-01 | No funcional | Fallo de comunicación o respuesta inesperada detiene la secuencia | Implementado; el abort por latido congelado del PLC se observó con el banco real |
| RNF-02 | No funcional | Sin reanudación automática tras fallo | Implementado (REARMAR deliberado) |
| RNF-03 | No funcional | Hardware de prototipado rápido (ESP32, IR FC-51) | Cumple |

## 1.5 Estándares aplicados

IEC 61131-3 (lenguaje ST, POUs), ISO 23247-2 (arquitectura del gemelo), ISO/IEC/IEEE 29148 (requisitos), Modbus Application Protocol, MQTT 3.1.1.

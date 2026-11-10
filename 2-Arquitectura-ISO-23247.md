# 2. Arquitectura (ISO 23247-2)

## 2.1 Diagrama de bloques

```mermaid
flowchart LR
  subgraph UE["User Entity"]
    HMI["HMI CODESYS (PC)<br/>operador"]
  end
  subgraph DTE["Digital Twin Entity (CODESYS en PC)"]
    LOG["Lógica IEC 61131-3<br/>máquina de estados"]
    TWIN["Gemelo digital<br/>(variables Twin_*)"]
    IA["Regresión lineal<br/>carrera → volumen"]
    REG["Registro de ciclos y eventos"]
  end
  subgraph DCE["Device Communication Entity"]
    ESPP["ESP32 de proceso<br/>Servidor Modbus TCP<br/>+ cliente MQTT<br/>IR GPIO 22 · motor GPIO 18"]
  end
  subgraph OME["Observable Manufacturing Elements"]
    ESPB["ESP32 del brazo<br/>servos"]
    BR["Brazo 5 GDL + pinza"]
    JER["Jeringa 10 mL + tubo"]
    IR["IR soporte (GPIO 22)"]
    MOT["Motor servo (GPIO 18)"]
  end
  HMI <--> LOG
  LOG <--> TWIN
  LOG <--> IA
  LOG --> REG
  LOG <== "Modbus TCP (CODESYS = maestro)" ==> ESPP
  ESPP <== "MQTT (WiFi, broker)" ==> ESPB
  ESPB --> BR --> JER
  IR --> ESPP
```

## 2.2 Correspondencia con ISO 23247-2

| Entidad ISO 23247 | En este proyecto |
|---|---|
| **OME** (elementos observables) | Brazo robótico, tubo, jeringa con su motor, soporte bajo la jeringa y segundo soporte |
| **Device Communication Entity** — recolección de datos | ESP32 de proceso: lee los IR y expone latidos y estado por Modbus |
| **Device Communication Entity** — control de dispositivos | ESP32 del brazo ejecuta las órdenes; ESP32 de proceso las reenvía por MQTT |
| **Digital Twin Entity** | CODESYS: estado del ciclo, variables `Twin_*`, regresión, registro |
| **User Entity** | HMI de CODESYS (operador) |
| **Cross-System Entity** | Red WiFi (hotspot), broker MQTT |

> Es una **adaptación conceptual** de la norma, no una certificación.

## 2.3 Hardware

| Elemento | Detalle | Estado |
|---|---|---|
| PC con CODESYS 3.5 SP22 P3 | Maestro Modbus TCP, lógica, HMI y broker Mosquitto | En operación |
| ESP32 de proceso | Servidor Modbus TCP, **un IR en el soporte (GPIO 22)** y el **motor de la jeringa (servo, GPIO 18)** | En operación (firmware en la página 14) |
| ESP32 del brazo | Servos (7 señales para 6 consignas), recibe órdenes por MQTT | En operación (firmware en la página 15) |
| Sensores IR | FC-51, activo en LOW; el firmware normaliza la polaridad | Probado con el tubo real; falta caracterizar reflejos y oclusión por el brazo |
| Red | Hotspot del celular (red de 2,4 GHz); PC, ESP32 de proceso y ESP32 del brazo en la misma red | En operación |

> Solo hay un sensor IR (soporte, GPIO 22). Si el módulo es activo en LOW, el firmware lo normaliza (`IR_ACTIVE_LOW`) o se invierte con `Cfg_IR_Sop_Inv`. Un IR en el estandarte es opcional (`Cfg_UsaIREstandarte`).

## 2.4 Reparto de responsabilidades

| Bloque | Responsable de la lógica |
|---|---|
| Secuencia, enclavamientos, fallos, regresión, HMI | **CODESYS** (este repositorio) |
| Servidor Modbus, lectura de IR, motor de la jeringa, puente Modbus↔MQTT | Firmware del ESP32 de proceso (página 14) |
| Control de servos del brazo, cinemática, ejecución de acciones | Firmware del ESP32 del brazo (página 15) |

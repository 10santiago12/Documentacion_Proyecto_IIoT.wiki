# 13. Anexo: montaje, pines e interconexión

## 13.1 Fotografías del banco

| Brazo de 5 GDL con el ESP32 y el cableado de servos | Vista superior |
|---|---|
| ![Brazo](images/bench_side.jpeg) | ![Vista superior](images/bench_top.jpeg) |

| Tubo de ensayo | Jeringa de 10 mL |
|---|---|
| ![Tubo](images/tube.jpeg) | ![Jeringa](images/syringe.jpeg) |

![Montaje con el computador y la fuente](images/setup.jpeg)

## 13.2 Asignación de pines

| Placa | Señal | GPIO | Función |
|---|---|---:|---|
| ESP32 del brazo | Servo 1 | 13 | Base (giro) |
| ESP32 del brazo | Servo 2 (A) | 27 | Hombro (lado del cable) |
| ESP32 del brazo | Servo 2 (B) | 26 | Hombro, segundo servo (consigna `180 − hombro + 2`) |
| ESP32 del brazo | Servo 3 | 25 | Codo |
| ESP32 del brazo | Servo 4 | 33 | Muñeca (inclinación) |
| ESP32 del brazo | Servo 5 | 32 | Muñeca (rotación) |
| ESP32 del brazo | Servo 6 | 4 | Pinza |
| ESP32 de proceso | IR | 22 | Presencia del tubo en el soporte de dosificación |
| ESP32 de proceso | Motor (servo) | 18 | Oprime el émbolo de la jeringa |

Alimentación de los servos: fuente externa regulada de 5,5 V / 5 A con tierra común con el ESP32 del brazo.

## 13.3 Diagrama de interconexión

```mermaid
flowchart LR
  PC["PC<br/>CODESYS Control Win<br/>maestro Modbus TCP"] -- WiFi --> AP["Punto de acceso (hotspot del celular)<br/>+ broker MQTT"]
  AP -- WiFi --> EP["ESP32 de proceso<br/>GPIO22 ← IR soporte<br/>GPIO18 → motor de la jeringa"]
  AP -- WiFi --> EB["ESP32 del brazo<br/>GPIO 13, 27, 25, 33, 32, 4"]
  EB -- "señales PWM" --> SV["6 líneas de señal a los servos"]
  PS["Fuente externa 5,5 V / 5 A<br/>GND común"] -- potencia --> SV
  PS -. "GND" .-> EB
```

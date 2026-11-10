# 9. Limitaciones y trabajo futuro

## Limitaciones (lo que NO está validado)

* **No se ha probado con el hardware real**: ESP32, IR, brazo y comunicaciones.
* **Sin sensor de dosis:** la dosis es una estimación; no se puede afirmar control por masa ni error ≤ 5 %.
* **Sin realimentación de posición ni agarre:** el PLC se apoya en lo que informa el brazo y en los IR. Un IR no confirma agarre ni posición.
* **Paro:** el PARO del HMI es lógico, no es un paro de emergencia. Cortar la potencia puede hacer caer el brazo. El comportamiento físico ante paro no está verificado.
* **Parámetros supuestos:** diámetro interior de la jeringa (12 mm), carrera máxima (45 mm), posiciones de las estaciones, capacidad del tubo.
* **Firmware:** el del ESP32 de proceso está incluido (página 14); el del brazo lo desarrolla otra persona del equipo y debe cumplir el contrato MQTT de la página 3. La integración del maestro Modbus de CODESYS con la placa está en verificación.
* **Brazo:** el firmware del brazo es un prototipo no validado en hardware. `ARM WORK` puede producir un salto inicial (no hay lectura de posición), liberar el PWM puede quitar el par y provocar una caída, y un abort no garantiza frenado ni corta potencia. La interpolación no comprueba choques.
* **Liberación del tubo:** la pinza pasa a 101° en el segundo soporte, pero el sistema no mide si el tubo se soltó; debe comprobarse físicamente. Con el IR único tampoco se confirma el agarre ni la posición del brazo.
* **Caducidad de órdenes:** `valid_ds` no se comprueba contra el tiempo; el token es de secuencia y no autentica.
* **Tiempos de fase:** los calculados para el brazo son unos 12,5 s, 4,3 s y 11,5 s (a 5,3°/s); deben medirse para confirmar los tiempos de espera del PLC.
* **Motor y dosis:** el barrido fijo del motor no está calibrado para una dosis concreta; la relación entre servo, émbolo y volumen debe calibrarse con una balanza externa.
* **Gemelo:** esquema de estados; no hay modelo 3D sincronizado en CODESYS.
* **Sin cifrado ni autenticación** en Modbus TCP ni MQTT: solo red local de prueba.
* **Retención:** las muestras de regresión usan memoria retentiva; no se probó su persistencia.

## Trabajo futuro

1. Probar en el runtime con `Cfg_Sim` y registrar los resultados de P1–P7.
2. Integrar el firmware y ejecutar P8–P10.
3. Añadir un sensor de dosis (por ejemplo, una celda de carga o una balanza en línea) para cerrar el control de dosis.
4. Diseñar y probar un paro físico seguro.
5. Conectar la cinemática (MATLAB/HTML) al gemelo.
6. Publicar telemetría a un dashboard (Node-RED) y exportar el registro a CSV.

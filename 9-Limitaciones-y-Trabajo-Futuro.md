# 9. Limitaciones y trabajo futuro

## Alcance y límites conocidos

* **Estado del banco:** funciona con hardware real (página 8). Quedan por completar el ciclo sin interrupciones hasta COMPLETO, el tiempo de la fase 3 y la calibración de la dosis.
* **Sin sensor de dosis:** la dosis es una estimación del modelo; no se afirma control por masa ni error ≤ 5 % hasta calibrar con una balanza externa.
* **Sin realimentación de posición ni agarre:** el PLC se apoya en lo que informa el brazo y en el IR del soporte. Un IR no confirma agarre ni posición; por eso hay pausas de asentamiento tras cada orden (`Cfg_T_Asent`) y antes del motor (`Cfg_T_PreMotor`).
* **Paro:** el PARO del HMI es lógico (detiene la secuencia y congela las consignas); no corta la potencia. Aún no hay un paro físico de emergencia.
* **Brazo:** `ARM WORK` puede producir un salto inicial (no hay lectura de posición); liberar el PWM puede quitar el par y provocar una caída; un abort no frena ni corta potencia; la interpolación no comprueba choques. Tras cada ciclo el rearme es local.
* **Liberación del tubo:** la pinza pasa a 101° en el segundo soporte, pero el sistema no mide si el tubo se soltó; se comprueba visualmente.
* **Caducidad de órdenes:** `valid_ds` solo se comprueba como positivo; el token es de secuencia y no autentica.
* **Parámetros de diseño por calibrar:** diámetro interior de la jeringa (12 mm), carrera máxima (45 mm) y carrera del barrido del motor; posiciones de las estaciones.
* **Runtime de CODESYS:** sin licencia funciona en modo demo (unas 2 h) y luego se detiene; se reinicia el servicio y se vuelve a hacer *Login* y *Start*.
* **Gemelo:** esquema de estados; no hay modelo 3D sincronizado en CODESYS.
* **Sin cifrado ni autenticación** en Modbus TCP ni MQTT (el broker acepta clientes anónimos): solo red local de prueba.
* **Retención:** las muestras de regresión usan memoria retentiva; su persistencia no se ha probado.

## Trabajo futuro

1. Completar el ciclo supervisado hasta COMPLETO y medir el tiempo de cada fase para ajustar `Cfg_T_Accion`, `Cfg_T_Asent` y `Cfg_T_VerifIR`.
2. Calibrar el motor y la dosis con una balanza y ajustar la regresión.
3. Añadir un sensor de dosis (por ejemplo, una celda de carga o una balanza en línea) para cerrar el control de dosis.
4. Diseñar y probar un paro físico seguro.
5. Caducidad real de órdenes (`valid_ds`) y `eta_ds` calculado.
6. Usuario y contraseña en el broker MQTT y licencia del runtime.
7. Conectar la cinemática (MATLAB/HTML) al gemelo.
8. Publicar telemetría a un dashboard (Node-RED) y exportar el registro a CSV.

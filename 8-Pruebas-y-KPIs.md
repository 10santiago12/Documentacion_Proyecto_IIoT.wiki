# 8. Pruebas y KPIs

## 8.1 Resultados con el banco real

| Verificación | Resultado |
|---|---|
| Compilación del proyecto CODESYS | **Hecho**: 0 errores, 0 advertencias |
| Mapa Modbus (2 canales por bits: lectura de 136 bits y escritura de 200 bits) | **Hecho**: importado, compilado y operando en el runtime real |
| Firmware del ESP32 de proceso y del brazo: compilación y carga en las placas | **Hecho** |
| Maestro Modbus de CODESYS ↔ ESP32 de proceso real | **Hecho**: el PLC pasa a `PLC_Run`, los latidos cambian en ambos sentidos y la sesión del PLC llega al ESP32; la lectura de 136 bits tarda unos 50 ms de media |
| Broker Mosquitto en el PC; ESP32 de proceso y del brazo conectados | **Hecho**: el brazo publica su estado cada 500 ms (347 mensajes seguidos sin un hueco mayor de 1 s) |
| Brazo habilitado en local visible en CODESYS (`ready = 1`, `next_action = 1`) y estado LISTO | **Hecho** |
| Orden 1 (fase 1) enviada por CODESYS y ejecutada por el brazo | **Hecho**: aceptada en menos de 1 s, terminada en unos **16 s** |
| Orden 2 (fase 2) enviada por CODESYS y ejecutada por el brazo | **Hecho**: aceptada en menos de 1 s, terminada en unos **5 s** |
| Orden 5: IR con el tubo y motor de la jeringa por Modbus | **Hecho**: con tubo, el motor hace el barrido; sin tubo, el ESP32 rechaza con fallo 20 |
| Lectura del IR con el tubo real | **Hecho** (cambia al acercar el tubo); falta caracterizar reflejos y oclusión por el brazo |
| Abort por latido del PLC congelado | **Hecho**: al detenerse el runtime a mitad del ciclo, el ESP32 publicó el abort 5 s después y el brazo pasó a fallo sin movimientos descontrolados |
| Rearme después de un fallo (abort/reset y habilitación local del brazo) | **Hecho**: el brazo vuelve a `ready = 1` y el PLC a LISTO |
| Ciclo completo contra un servidor Modbus de prueba (secuencia 1 → 2 → 5 → 4 → 3, estado COMPLETO) | **Hecho** |
| Ciclo completo con el banco real: órdenes 1 → 2 → 5 (motor local) → 4 → 3 hasta el fin del ciclo | **Hecho**: 5 secuencias completas registradas (02:41, 02:45, 02:52, 09:18 y 09:27); al terminar el brazo queda en `ready = 0` y `next_action = 0` |
| Orden 3 (fase 3) enviada por CODESYS y ejecutada por el brazo | **Hecho**: aceptada en menos de 1 s, terminada en unos **14 s** |
| Orden 4 (confirmación de la dosis, sin movimiento) | **Hecho**: aceptada y terminada al instante |
| Exactitud de dosis | **Parcial, en calibración** (barrido del motor y modelo carrera → volumen, con balanza externa) |

### Hallazgos de las pruebas y ajustes realizados

| Hallazgo | Ajuste |
|---|---|
| El brazo aparecía intermitente en CODESYS (*brazo OK / brazo PERDIDA*) y el PLC declaraba fallo de comunicación al iniciar el ciclo. Causa: en el ESP32 de proceso, la edad del último mensaje del brazo se calculaba con enteros sin signo y daba un valor enorme durante una vuelta del bucle cada vez que llegaba un mensaje. | La edad se calcula con signo (`armAgeMs`); `online` y `ready` ya no parpadean (0 cambios en 15 s de observación). |
| El motor de la jeringa bajó mientras el brazo todavía acomodaba el tubo: el brazo da una orden por terminada al acabar de interpolar, no al asentarse. | Pausa de asentamiento `Cfg_T_Asent` (4 s) después de cada orden de movimiento y `Cfg_T_PreMotor` de 3 s a 8 s. |
| El runtime de CODESYS sin licencia funciona en modo demo (unas 2 h) y se detiene. Tras reiniciarlo carga la última aplicación de arranque guardada. | Al descargar el proyecto se marca *crear aplicación de arranque*; para sesiones largas se reinicia el servicio o se instala una licencia. |
| El canal Modbus de registros (FC03) no enviaba peticiones y bloqueaba los canales siguientes. | Mapa solo por bits (FC02 y FC15). |

## 8.2 Plan de pruebas

| ID | Prueba | Resultado esperado |
|---|---|---|
| P1 | Servidor de prueba: ciclo completo con dosis 2,0 mL | Pasa 0→10→20→…→80→100; resultado NO VERIFICADO (**Hecho**) |
| P2 | Sin hardware: INICIAR con el IR del soporte ocupado | Rechazo con mensaje, permanece en LISTO |
| P2b | Real: tubo en el IR del GPIO 22 | Espera `Cfg_T_PreMotor`, el motor hace el barrido y termina; sin tubo, el ESP32 rechaza con fallo 20 (**Hecho**) |
| P3 | Sin hardware: quitar tubo del soporte durante DOSIFICAR | FALLO 8 |
| P4 | Sin hardware: falla del brazo | FALLO 5; abort activo |
| P5 | Sin hardware: pérdida de comunicación en movimiento | FALLO 1/2 |
| P6 | PARO en cualquier estado | Estado 910, abort, sin reanudación |
| P7 | Registrar masa 3 veces | Regresión ajustada (A, B, R²) |
| P8 | Real: latidos Modbus | `Comm_ESP_OK` y `Comm_Brazo_OK` en verde (**Hecho**); fallo al desconectar el ESP32 |
| P9 | Real: IR con tubo presente/ausente/reflejos | Lectura estable y polaridad correcta |
| P10 | Real: ciclo completo supervisado | Transiciones según lo diseñado (**Hecho**, varias veces) |
| P11 | Arranque con el brazo desarmado | `ready = 0`; INICIAR rechazado con el mensaje de brazo no habilitado |
| P12 | Orden fuera de secuencia, ID duplicado, sesión/ciclo o token incorrectos | El ESP32 o el brazo la rechazan; no hay movimiento |
| P13 | Pérdida de broker o latido durante una fase | El brazo falla a los 3 s y no reanuda solo (la caída del PLC con la orden en curso provocó el abort y el fallo del brazo, **hecho**) |
| P14 | Abort durante cada fase y con el brazo detenido | El brazo congela consignas; no se rearma por MQTT |
| P15 | IR ausente o perdido durante la dosificación | Fallo 7 u 8; el motor se detiene |
| P16 | Reinicio y reconexión | Sin movimiento ni rearme automático; el rearme es local |

## 8.3 KPIs

| KPI | Definición | Meta | Medido |
|---|---|---|---|
| Éxito de ciclo | Ciclos completos / iniciados | ≥ 90 % | 5 secuencias completas en 8 inicios registrados; las 3 interrumpidas fueron por desconexión del brazo o pérdida de conexión (el PLC abortó como está diseñado) y las últimas ejecuciones salieron exitosas |
| Error de dosis | \|V_medido − V_consigna\| / V_consigna | ≤ 5 % | en calibración |
| Latencia de orden | Orden → `AcceptedCmd` | < 1 s | **< 1 s** en las órdenes 1 y 2 (resolución del registro: 1 s) |
| Detección de fallos | Fallos inyectados detectados / inyectados | 100 % | verificado con el banco real: pérdida de conexión o desconexión del brazo y latido del PLC detenido provocan abort y fallo, sin movimientos descontrolados, y el rearme local funciona; las demás pruebas de fallo siguen en curso |
| Duración de ciclo | Tiempo de INICIAR a COMPLETO | informativo | fase 1 ≈ 16 s, fase 2 ≈ 5 s, fase 3 ≈ 14 s; entre la fase 2 y la orden 4 (alineación, espera previa, motor y goteo) ≈ 33 s; desde la orden 1 hasta el fin de la fase 3 ≈ 70 s |

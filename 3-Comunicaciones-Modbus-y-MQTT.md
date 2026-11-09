# 3. Comunicaciones

Este es el **contrato** entre el PLC y el firmware. Está generado desde el mismo archivo (`modbus_map.py`) que configura CODESYS, así que no puede desfasarse.

## 3.1 Modbus TCP (CODESYS ↔ ESP32 de proceso)

| Parámetro | Valor |
|---|---|
| Maestro (cliente) | CODESYS en el PC |
| Esclavo (servidor) | ESP32 de proceso |
| Puerto | 502 |
| Unit-ID | 1 |
| IP del esclavo | **por configurar** (valor de ejemplo en el proyecto: `172.20.10.2`; cambiar en el árbol de dispositivos → `Modbus_TCP_Slave`) |
| Ciclo de cada canal | 100 ms |
| Red | Hotspot `Celular` (el PC y el ESP32 deben estar en la misma red) |


### Canal `Sensores_y_Estado` — FC02 Read Discrete Inputs, dirección 0, longitud 8

| Dirección | Variable CODESYS | Descripción |
|---:|---|---|
| 0 | `Mb_Reserva_DI0` | Reservado. |
| 1 | `Mb_IR_Soporte` | IR del soporte de dosificación (GPIO 22). 1 = tubo presente (el ESP32 entrega la lógica ya normalizada). |
| 2 | `Mb_Brazo_Online` | El ESP32 de proceso recibe latidos MQTT del ESP32 del brazo. |
| 3 | `Mb_Brazo_Busy` | El brazo está ejecutando una acción. |
| 4 | `Mb_Brazo_Fault` | El brazo reporta un fallo. |
| 5 | `Mb_Brazo_Done` | Pulso/estado de fin de acción (informativo; el PLC decide con `DoneCmd`). |
| 6 | `Mb_Broker_OK` | El ESP32 de proceso está conectado al broker MQTT. |
| 7 | `Mb_Reserva_DI7` | Reservado. |

### Canal `Estado_Brazo` — FC03 Read Holding Registers, dirección 0, longitud 8

| Dirección | Variable CODESYS | Descripción |
|---:|---|---|
| 0 | `Mb_Brazo_Heartbeat` | Contador de latido del brazo (debe cambiar < 3 s). |
| 1 | `Mb_Brazo_AcceptedCmd` | ID de la última orden aceptada (aceptar ≠ ejecutar). |
| 2 | `Mb_Brazo_FaultCode` | Código de fallo del brazo (0 = sin fallo). |
| 3 | `Mb_Brazo_ETA_ds` | Tiempo estimado restante de la acción, en 0,1 s. |
| 4 | `Mb_Esp_Heartbeat` | Contador de latido del ESP32 de proceso (debe cambiar < 3 s). |
| 5 | `Mb_Esp_RSSI` | RSSI WiFi del ESP32 de proceso (valor absoluto, dBm). |
| 6 | `Mb_Brazo_DoneCmd` | ID de la última orden **terminada** (informado por el brazo). |
| 7 | `Mb_Reserva_HR7` | Reservado. |

### Canal `Comandos_Bits` — FC15 Write Multiple Coils, dirección 0, longitud 8

| Dirección | Variable CODESYS | Descripción |
|---:|---|---|
| 0 | `Mb_Cmd_Nuevo` | Strobe: hay una orden nueva en los registros 100-111. Flanco ascendente = leer. |
| 1 | `Mb_Cmd_Abort` | Nivel: abortar/detener la orden en curso (FALLO o PARO en el PLC). |
| 2 | `Mb_Cmd_Reset` | Pulso de 1 s: reiniciar el fallo del brazo tras REARMAR. |
| 3 | `Mb_PLC_Run` | El PLC está ejecutando. |
| 4 | `Mb_Paro_Activo` | El PLC está en FALLO o PARO. |
| 5 | `Mb_Reserva_C5` | Reservado. |
| 6 | `Mb_Reserva_C6` | Reservado. |
| 7 | `Mb_Reserva_C7` | Reservado. |

### Canal `Comando_Registros` — FC16 Write Multiple Registers, dirección 100, longitud 12

| Dirección | Variable CODESYS | Descripción |
|---:|---|---|
| 100 | `Mb_Cmd_Id` | ID único de la orden (1..65535, nunca 0). |
| 101 | `Mb_Cmd_Accion` | Acción: 1 HOME, 2 TOMAR, 3 LLEVAR, 4 DEJAR, 5 DOSIFICAR, 6 RECOGER, 7 DEVOLVER. |
| 102 | `Mb_Cmd_CicloId` | ID de ciclo (16 bits bajos). |
| 103 | `Mb_Cmd_ValidDs` | Validez de la orden en 0,1 s: el brazo descarta órdenes vencidas. |
| 104 | `Mb_Cmd_Carrera_x10` | Carrera del émbolo en mm × 10 (solo DOSIFICAR; informativa, el motor hace un barrido fijo). |
| 105 | `Mb_Cmd_Dosis_x10` | Dosis consigna en mL × 10 (informativa). |
| 106 | `Mb_PLC_Heartbeat` | Latido del PLC cada 0,5 s (el ESP32 detiene el brazo si se congela). |
| 107 | `Mb_PLC_Estado` | Código de estado (0, 10, 20 … 900, 910). |
| 108 | `Mb_PLC_Alarmas` | Bits: 0 com ESP, 1 com brazo, 2 fallo, 3 paro, 4 dosis no verificada, 5 dos tubos, 6 fallo brazo. |
| 109 | `Mb_PLC_Resultado` | 0 ninguno, 1 aceptado, 2 rechazado, 3 no verificado, 4 abortado. |
| 110 | `Mb_PLC_DosisEst_x10` | Dosis estimada por el modelo, mL × 10. |
| 111 | `Mb_PLC_Sesion` | ID de sesión del PLC (cambia en cada arranque). |


### Notas para el firmware

* Los bits de los canales 1 y 3 van empaquetados: dirección 0 = bit 0 del primer byte, etc.
* La entrada IR (dirección 1) se entrega **ya normalizada** (1 = tubo presente); la dirección 0 queda en 0 (sin sensor en el estandarte). Si el FC-51 es activo en LOW, invertir en el firmware o con `Cfg_IR_Sop_Inv` en CODESYS.
* **La acción 5 (DOSIFICAR) la ejecuta el propio ESP32 de proceso con el motor del GPIO 18**, no se reenvía al brazo: barrido de 180° a 0°, pausa de 500 ms y regreso a 180°, un grado cada 15 ms, sin bloquear Modbus. Solo arranca si el IR del GPIO 22 detecta el tubo; si no, responde fallo 20 (`FaultCode`). `Brazo_Busy` y `DoneCmd` reflejan al motor mientras dura.
* Los **latidos** (`Mb_Esp_Heartbeat`, `Mb_Brazo_Heartbeat`) deben cambiar al menos cada ~1 s. El PLC declara comunicación perdida si no cambian en 3 s (`Cfg_T_Comm`).
* El PLC escribe primero los registros 100-111 y **400 ms después** sube `Mb_Cmd_Nuevo`. El firmware debe actuar en el **flanco ascendente** de `Mb_Cmd_Nuevo` y responder con `Mb_Brazo_AcceptedCmd = Mb_Cmd_Id`.
* Si `Mb_PLC_Heartbeat` se congela o `Mb_Cmd_Abort = 1`, el brazo debe detener el avance de la secuencia. **El paro físico seguro aún no está verificado** (ver página 9).

## 3.2 Handshake de órdenes

```mermaid
sequenceDiagram
  participant PLC as CODESYS (maestro)
  participant EP as ESP32 proceso (Modbus↔MQTT)
  participant EB as ESP32 brazo
  PLC->>EP: FC16: Cmd_Id, Accion, Ciclo, ValidDs, Carrera, Dosis
  Note over PLC: espera 400 ms
  PLC->>EP: FC15: Cmd_Nuevo = 1
  EP->>EB: MQTT brazo/cmd (JSON)
  EB-->>EP: MQTT brazo/estado (accepted_cmd)
  EP-->>PLC: FC03: AcceptedCmd = Cmd_Id
  PLC->>EP: FC15: Cmd_Nuevo = 0
  EB-->>EP: MQTT brazo/estado (busy, eta)
  EB-->>EP: MQTT brazo/estado (done_cmd = Cmd_Id, busy = 0)
  EP-->>PLC: FC03: DoneCmd = Cmd_Id, Busy = 0
  Note over PLC: acción terminada → verificar con IR
```

Temporizaciones: aceptación ≤ 3 s (`Cfg_T_Aceptar`), acción ≤ 60 s (`Cfg_T_Accion`). Si se vencen, o el brazo marca fallo, el PLC pasa a **FALLO** (códigos 3, 4, 5).

> **"Aceptada" no significa "ejecutada"** y **"terminada" es lo que informa el brazo**: no hay sensores de posición ni de agarre. Por eso el PLC además comprueba los IR después de cada acción.

## 3.3 MQTT (ESP32 de proceso ↔ ESP32 del brazo) — propuesta de tópicos

Definición propuesta para el firmware (no implementada por este repositorio):

| Tópico | Sentido | Contenido (JSON) |
|---|---|---|
| `iiot/brazo/cmd` | proceso → brazo | `{"session":n,"cycle":n,"cmd_id":n,"action":n,"stroke_x10":n,"dose_x10":n,"valid_ds":n}` |
| `iiot/brazo/abort` | proceso → brazo | `{"abort":1}` / `{"reset":1}` |
| `iiot/brazo/estado` | brazo → proceso | `{"hb":n,"accepted_cmd":n,"done_cmd":n,"busy":0/1,"fault":0/1,"fault_code":n,"eta_ds":n}` |
| `iiot/proceso/telemetria` | proceso → broker | estado del PLC, ciclo, dosis estimada, alarmas (para dashboards/registro) |

Broker Mosquitto en el portátil; WiFi: hotspot `Celular`. Las credenciales se configuran en el firmware y **no se publican** aquí.

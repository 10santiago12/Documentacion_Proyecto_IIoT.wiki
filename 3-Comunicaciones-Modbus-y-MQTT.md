# 3. Comunicaciones

Este es el **contrato** entre el PLC y los firmware. Está generado desde el mismo archivo (`modbus_map.py`) que configura CODESYS, así que no puede desfasarse. Está en operación con el banco real.

## 3.1 Modbus TCP (CODESYS ↔ ESP32 de proceso)

| Parámetro | Valor |
|---|---|
| Maestro (cliente) | CODESYS en el PC |
| Esclavo (servidor) | ESP32 de proceso |
| Puerto | 502 |
| Unit-ID | 1 |
| IP del esclavo | `172.20.10.2` (la asigna el hotspot; si cambia, se edita en el árbol de dispositivos → `Modbus_TCP_Slave`) |
| Ciclo de cada canal | 100 ms |
| Red | Hotspot de 2,4 GHz (el PC y los dos ESP32 deben estar en la misma red) |


### Canal de lectura `Sensores_y_Estado` — FC02 Read Discrete Inputs, dirección 0, 136 bits (17 bytes)

**Banderas**

| Bit | Variable CODESYS | Descripción |
|---:|---|---|
| 0 | `Mb_Reserva_DI0` | Reservado. |
| 1 | `Mb_IR_Soporte` | IR del soporte de dosificación (GPIO 22). 1 = tubo presente (el ESP32 entrega la lógica ya normalizada). |
| 2 | `Mb_Brazo_Online` | El ESP32 de proceso recibe latidos MQTT del ESP32 del brazo. |
| 3 | `Mb_Brazo_Busy` | El brazo está ejecutando una acción. |
| 4 | `Mb_Brazo_Fault` | El brazo reporta un fallo. |
| 5 | `Mb_Brazo_Done` | Pulso/estado de fin de acción (informativo; el PLC decide con `DoneCmd`). |
| 6 | `Mb_Broker_OK` | El ESP32 de proceso está conectado al broker MQTT. |
| 7 | `Mb_Brazo_Ready` | Brazo habilitado en local (`ready` del firmware del brazo); solo es válido si su estado es reciente. |

**Palabras de 16 bits**

| Palabra | Bits | Variable CODESYS | Descripción |
|---:|---|---|---|
| 0 | 8–23 | `Mb_Brazo_Heartbeat` | Contador de latido del brazo (debe cambiar < 3 s). |
| 1 | 24–39 | `Mb_Brazo_AcceptedCmd` | ID de la última orden aceptada (aceptar ≠ ejecutar). |
| 2 | 40–55 | `Mb_Brazo_FaultCode` | Código de fallo del brazo (0 = sin fallo). |
| 3 | 56–71 | `Mb_Brazo_ETA_ds` | Tiempo estimado restante de la acción, en 0,1 s. |
| 4 | 72–87 | `Mb_Esp_Heartbeat` | Contador de latido del ESP32 de proceso (debe cambiar < 3 s). |
| 5 | 88–103 | `Mb_Esp_RSSI` | RSSI WiFi del ESP32 de proceso (valor absoluto, dBm). |
| 6 | 104–119 | `Mb_Brazo_DoneCmd` | ID de la última orden **terminada** (informado por el brazo). |
| 7 | 120–135 | `Mb_Brazo_NextAction` | Siguiente acción que acepta el brazo (1, 2, 4, 3); 0 = ciclo terminado. |

### Canal de escritura `Comandos` — FC15 Write Multiple Coils, dirección 0, 200 bits (25 bytes)

**Banderas**

| Bit | Variable CODESYS | Descripción |
|---:|---|---|
| 0 | `Mb_Cmd_Nuevo` | Strobe: hay una orden nueva en las palabras 0–5 del canal de escritura. Flanco ascendente = leer. |
| 1 | `Mb_Cmd_Abort` | Nivel: abortar/detener la orden en curso (FALLO o PARO en el PLC). |
| 2 | `Mb_Cmd_Reset` | Pulso de 1 s: reiniciar el fallo del brazo tras REARMAR. |
| 3 | `Mb_PLC_Run` | El PLC está ejecutando. |
| 4 | `Mb_Paro_Activo` | El PLC está en FALLO o PARO. |
| 5 | `Mb_Reserva_C5` | Reservado. |
| 6 | `Mb_Reserva_C6` | Reservado. |
| 7 | `Mb_Reserva_C7` | Reservado. |

**Palabras de 16 bits**

| Palabra | Bits | Variable CODESYS | Descripción |
|---:|---|---|---|
| 0 | 8–23 | `Mb_Cmd_Id` | ID único de la orden (1..65535, nunca 0). |
| 1 | 24–39 | `Mb_Cmd_Accion` | Acción: 1 fase 1 del brazo, 2 fase 2, 3 fase 3, 4 confirmación de dosificación (el brazo no se mueve), 5 dosificación con el motor local. |
| 2 | 40–55 | `Mb_Cmd_CicloId` | ID de ciclo (16 bits bajos). |
| 3 | 56–71 | `Mb_Cmd_ValidDs` | Validez de la orden en 0,1 s: el brazo descarta órdenes vencidas. |
| 4 | 72–87 | `Mb_Cmd_Carrera_x10` | Carrera del émbolo en mm × 10 (solo DOSIFICAR; informativa, el motor hace un barrido fijo). |
| 5 | 88–103 | `Mb_Cmd_Dosis_x10` | Dosis consigna en mL × 10 (informativa). |
| 6 | 104–119 | `Mb_PLC_Heartbeat` | Latido del PLC cada 0,5 s (el ESP32 detiene el brazo si se congela). |
| 7 | 120–135 | `Mb_PLC_Estado` | Código de estado (0, 10, 20 … 900, 910). |
| 8 | 136–151 | `Mb_PLC_Alarmas` | Bits: 0 com ESP, 1 com brazo, 2 fallo, 3 paro, 4 dosis no verificada, 5 dos tubos, 6 fallo brazo. |
| 9 | 152–167 | `Mb_PLC_Resultado` | 0 ninguno, 1 aceptado, 2 rechazado, 3 no verificado, 4 abortado. |
| 10 | 168–183 | `Mb_PLC_DosisEst_x10` | Dosis estimada por el modelo, mL × 10. |
| 11 | 184–199 | `Mb_PLC_Sesion` | ID de sesión del PLC (cambia en cada arranque). |


### Notas para el firmware

* Hay **dos canales**: lectura FC02 de 136 bits y escritura FC15 de 200 bits. Un valor de 16 bits son 16 bits consecutivos, bit menos significativo primero (little-endian); la palabra *k* empieza en el bit 8 + 16·*k*. En CODESYS cada byte del canal se mapea a una variable `BYTE` y los programas `PRG_MbIn` y `PRG_MbOut` (generados) lo convierten a las variables lógicas.
* **Por qué solo bits:** el maestro de CODESYS ejecutó de forma fiable los canales de entradas y de coils (FC02 y FC15), mientras que el canal de lectura de registros (FC03) no llegó a enviar ninguna petición e impidió ejecutar los canales que le seguían. Por eso no se usan registros (FC03/FC16). El mapa por bits se validó primero contra un servidor de prueba y después con la placa real.
* La entrada IR (dirección 1) se entrega **ya normalizada** (1 = tubo presente); la dirección 0 queda en 0 (sin sensor en el estandarte). Si el FC-51 es activo en LOW, invertir en el firmware o con `Cfg_IR_Sop_Inv` en CODESYS.
* **La acción 5 (DOSIFICAR) la ejecuta el propio ESP32 de proceso con el motor del GPIO 18**, no se reenvía al brazo: barrido de 180° a 0°, pausa de 500 ms y regreso a 180°, un grado cada 15 ms, sin bloquear Modbus. Solo arranca si el IR del GPIO 22 detecta el tubo; si no, responde fallo 20 (`FaultCode`). `Brazo_Busy` y `DoneCmd` reflejan al motor mientras dura.
* Los **latidos** (`Mb_Esp_Heartbeat`, `Mb_Brazo_Heartbeat`) cambian cada 0,5 s. El PLC declara comunicación perdida si no cambian en 3 s (`Cfg_T_Comm`). Con el banco real el latido del brazo llegó sin huecos mayores de 1 s durante todo el registro.
* El PLC escribe primero las palabras 0–5 de la orden y **400 ms después** sube `Mb_Cmd_Nuevo`. El firmware debe actuar en el **flanco ascendente** de `Mb_Cmd_Nuevo` y responder con `Mb_Brazo_AcceptedCmd = Mb_Cmd_Id`.
* `Mb_Brazo_Ready` (bit 7 de las banderas de lectura) y `Mb_Brazo_NextAction` (palabra 7) reflejan el estado del brazo. El PLC no inicia un ciclo si el brazo no está habilitado ni en la fase 1.
* Este ESP32 solo reenvía una orden al brazo si su estado es reciente (≤ 2 s), `ready = 1`, `busy = 0`, `fault = 0` y la acción coincide con `next_action`; si no, la rechaza y marca fallo con código 21. No reenvía la orden 5.
* Al empezar un ciclo el PLC reinicia sus IDs de orden en 1; el ESP32 lo detecta por el cambio de `Cmd_CicloId`.
* Si `Mb_PLC_Heartbeat` se congela 5 s con una acción en curso o `Mb_Cmd_Abort = 1`, el ESP32 de proceso publica el abort y el brazo detiene el avance de la secuencia; esto se observó cuando el runtime del PLC se detuvo a mitad de un ciclo. El paro físico seguro (corte de potencia) no está implementado (ver página 9).

## 3.2 Handshake de órdenes

```mermaid
sequenceDiagram
  participant PLC as CODESYS (maestro)
  participant EP as ESP32 proceso (Modbus↔MQTT)
  participant EB as ESP32 brazo
  EB-->>EP: MQTT brazo/estado (ready, next_action, token) cada 500 ms
  EP->>EB: MQTT proceso/heartbeat {token} cada 500 ms
  PLC->>EP: FC15: palabras de la orden (Cmd_Id, Accion, Ciclo, ValidDs, Carrera, Dosis)
  Note over PLC: espera 400 ms
  PLC->>EP: FC15: Cmd_Nuevo = 1
  Note over EP: valida estado reciente, ready, busy, fault y next_action
  EP->>EB: MQTT brazo/cmd (JSON con token vigente)
  EB-->>EP: MQTT brazo/estado (accepted_cmd)
  EP-->>PLC: FC02: AcceptedCmd = Cmd_Id
  PLC->>EP: FC15: Cmd_Nuevo = 0
  EB-->>EP: MQTT brazo/estado (busy, eta)
  EB-->>EP: MQTT brazo/estado (done_cmd = Cmd_Id, busy = 0)
  EP-->>PLC: FC02: DoneCmd = Cmd_Id, Busy = 0
  Note over PLC: acción terminada → verificar con IR
```

Temporizaciones: aceptación ≤ 3 s (`Cfg_T_Aceptar`), acción ≤ 60 s (`Cfg_T_Accion`). Si se vencen, o el brazo marca fallo, el PLC pasa a **FALLO** (códigos 3, 4, 5).

> **"Aceptada" no significa "ejecutada"** y **"terminada" es lo que informa el brazo**: no hay sensores de posición ni de agarre. Por eso el PLC además comprueba los IR después de cada acción.

## 3.3 MQTT (ESP32 de proceso ↔ ESP32 del brazo)

Contrato del firmware del brazo (`esp32_brazo_plc`, página 15), con el broker Mosquitto en el PC. Los mensajes no son retenidos y se publican con QoS 0.

| Tópico | Sentido | Contenido (JSON) |
|---|---|---|
| `iiot/brazo/estado` | brazo → proceso | `{"hb","accepted_cmd","done_cmd","busy","fault","fault_code","eta_ds","ready","next_action","token"}`, cada 500 ms |
| `iiot/proceso/heartbeat` | proceso → brazo | `{"token":N}` cada 500 ms con el **último token** recibido |
| `iiot/brazo/cmd` | proceso → brazo | `{"session","cycle","cmd_id","action","valid_ds","token"}` |
| `iiot/brazo/abort` | proceso → brazo | `{"abort":1}` congela consignas; `{"reset":1}` **no rearma** el brazo |
| `iiot/proceso/telemetria` | proceso → broker | estado del PLC, ciclo, dosis estimada, alarmas (para dashboards/registro) |

Reglas del contrato:

* `session`, `cycle`, `cmd_id` y `valid_ds` son enteros de 1 a 65535; `cmd_id` crece estrictamente dentro del ciclo y `session` y `cycle` se mantienen durante la secuencia.
* El **token** (entero de 32 bits sin signo, puede superar 2 147 483 647) cambia al habilitar el brazo y después de aceptar o terminar cada acción. Es de secuencia: **no autentica** a nadie.
* El brazo falla si pasan 3 s sin un latido con el token vigente y no reanuda solo. El rearme es local (`RELEASE PWM`, apoyar el brazo, `ARM WORK`, `AUTO ENABLE`).
* `done_cmd` significa que el brazo terminó de interpolar sus consignas; **no** confirma llegada, agarre ni liberación. `eta_ds` es siempre 0.
* `valid_ds` solo se comprueba que sea positivo: **no hay caducidad real** de las órdenes.
* Broker Mosquitto en el PC (`firmware/mosquitto_proyecto.conf`: escucha en el puerto 1883 de todas las interfaces y permite clientes anónimos, solo para la red de prueba). MQTT sin TLS: usar usuario y ACL en una red compartida. Las credenciales de WiFi y del broker se configuran en cada firmware y **no se publican** aquí.

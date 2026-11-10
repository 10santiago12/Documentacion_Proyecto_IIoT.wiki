# 4. Máquina de estados (IEC 61131-3, ST)

Implementada en `PRG_Estados`. Los códigos coinciden con `estados_control_plc.md` y se publican por Modbus (`Mb_PLC_Estado`).

```mermaid
stateDiagram-v2
  [*] --> INICIALIZAR
  INICIALIZAR --> LISTO: comunicaciones OK y brazo sano
  LISTO --> TOMAR_TUBO: INICIAR + brazo habilitado
  TOMAR_TUBO --> LLEVAR_A_SOPORTE: fase 1 terminada
  LLEVAR_A_SOPORTE --> ALINEAR_TUBO: fase 2 terminada
  ALINEAR_TUBO --> DOSIFICAR: IR detecta el tubo
  DOSIFICAR --> VERIFICAR: motor terminó
  VERIFICAR --> CONFIRMAR_DOSIS: goteo (y masa si es obligatoria)
  CONFIRMAR_DOSIS --> LLEVAR_A_SALIDA: acción 4 completada
  LLEVAR_A_SALIDA --> COMPLETO: fase 3 terminada e IR libre
  COMPLETO --> LISTO: REARMAR
  TOMAR_TUBO --> FALLO: error
  LLEVAR_A_SOPORTE --> FALLO: error
  ALINEAR_TUBO --> FALLO: error
  DOSIFICAR --> FALLO: error
  CONFIRMAR_DOSIS --> FALLO: error
  LLEVAR_A_SALIDA --> FALLO: error
  FALLO --> INICIALIZAR: REARMAR
  PARO --> INICIALIZAR: REARMAR
  LISTO --> PARO: PARO
  TOMAR_TUBO --> PARO: PARO
  DOSIFICAR --> PARO: PARO
```

| Código | Estado | Acción | Condición de salida |
|---:|---|---|---|
| 0 | INICIALIZAR | Sin comandos; invalida la orden anterior; autochequeo | Comunicación con ESP32 y brazo OK, sin fallo ni ocupado, ≥ 1 s; si no en 8 s → alarma |
| 10 | LISTO | Espera INICIAR | INICIAR válido: comunicación, brazo libre, **brazo habilitado y en la fase 1**, dosis en rango, IR soporte libre |
| 20 | TOMAR_TUBO | Orden 1 (fase 1 del brazo) | El brazo informa fin de acción (o confirmación del operador) |
| 30 | LLEVAR_A_SOPORTE | Orden 2 (fase 2: tubo bajo la jeringa) | El brazo informa fin (y confirmación de alineación si está activada) |
| 40 | ALINEAR_TUBO | Sin orden: el brazo sostiene el tubo | El IR del soporte detecta el tubo estable (≤ 8 s, `Cfg_T_VerifIR`) |
| 50 | DOSIFICAR | Con el tubo detectado **espera 8 s** (`Cfg_T_PreMotor`) y ordena 5 al motor local | Motor terminó el barrido; dosis **estimada** por el modelo |
| 60 | VERIFICAR | Espera de goteo (5 s); masa manual opcional/obligatoria | Goteo cumplido |
| 70 | CONFIRMAR_DOSIS | Orden 4: confirma al brazo que terminó la dosificación (no se mueve) | El brazo acepta y confirma |
| 80 | LLEVAR_A_SALIDA | Orden 3 (fase 3: segundo soporte, pinza a 101°) | El brazo informa fin **y** el IR del soporte queda libre |
| 100 | COMPLETO | Registro del ciclo | REARMAR explícito |
| 900 | FALLO | Bloquea órdenes, envía abort, muestra causa | REARMAR deliberado → INICIALIZAR |
| 910 | PARO | Paro del operador (HMI) | REARMAR deliberado → INICIALIZAR |

## Códigos de fallo

| Código | Causa |
|---:|---|
| 1 / 2 | Comunicación perdida con el ESP32 de proceso / con el brazo |
| 3 | El brazo no aceptó la orden en 3 s |
| 4 | Tiempo agotado esperando fin de acción |
| 5 | El brazo o el ESP32 reportó un fallo (ver código del brazo) |
| 6 | IR estandarte sigue viendo tubo (solo si se instala ese IR) |
| 7 | IR soporte no detecta tubo (no se dosifica) |
| 8 | Tubo perdido del soporte durante la dosificación |
| 9 | IR soporte sigue viendo tubo tras la fase 3 |
| 10 | Sin uso (IR del estandarte opcional) |
| 11 | Dosis o carrera inválida |
| 12 | Sin confirmación del operador a tiempo |
| 13 | Respuesta del brazo inesperada |
| 14 | Paro del operador |
| 20 | (ESP32) orden de motor sin tubo en el IR del GPIO 22 |
| 21 | (ESP32) orden rechazada: brazo no habilitado, fuera de secuencia o sin estado reciente |

## Principios de seguridad lógica

* Una orden por estado, con ID único; la respuesta debe corresponder al ID vigente.
* **Pausa de asentamiento:** el brazo informa el fin de una orden al terminar de interpolar sus consignas, no cuando el movimiento físico se estabiliza. Con el banco real el motor bajó antes de que el brazo terminara de acomodar el tubo, así que el PLC espera `Cfg_T_Asent` (4 s) después de cada orden de movimiento y `Cfg_T_PreMotor` (8 s) antes de ordenar el motor. La orden 4 no mueve el brazo y no lleva pausa.
* Ningún avance automático tras fallo, paro o reinicio del controlador.
* Los IR se filtran 500 ms antes de usarse.
* Secuencia de órdenes **1 → 2 → 5 (motor local) → 4 → 3**; el PLC manda y el brazo solo valida con `next_action`.
* Tras la fase 3 el ciclo termina: el brazo pasa a `COMPLETE` y exige rearme local antes del siguiente ciclo.
* **El PARO del HMI no es un paro de emergencia.** Detiene la secuencia y congela las consignas del brazo; no corta la potencia, que puede hacer caer el brazo. El circuito físico de paro no está implementado.

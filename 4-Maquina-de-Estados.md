# 4. Máquina de estados (IEC 61131-3, ST)

Implementada en `PRG_Estados`. Los códigos coinciden con `estados_control_plc.md` y se publican por Modbus (`Mb_PLC_Estado`).

```mermaid
stateDiagram-v2
  [*] --> INICIALIZAR
  INICIALIZAR --> LISTO: comunicaciones OK y brazo sano
  LISTO --> TOMAR_TUBO: INICIAR + condiciones
  TOMAR_TUBO --> LLEVAR_A_SOPORTE: brazo terminó
  LLEVAR_A_SOPORTE --> DEJAR_TUBO: acción terminada
  DEJAR_TUBO --> DOSIFICAR: IR soporte detecta el tubo
  DOSIFICAR --> VERIFICAR: motor terminó
  VERIFICAR --> RECOGER: goteo (y masa si es obligatoria)
  RECOGER --> DEVOLVER: IR soporte libre
  DEVOLVER --> COMPLETO: brazo terminó
  COMPLETO --> LISTO: REARMAR
  TOMAR_TUBO --> FALLO: error
  LLEVAR_A_SOPORTE --> FALLO: error
  DEJAR_TUBO --> FALLO: error
  DOSIFICAR --> FALLO: error
  RECOGER --> FALLO: error
  DEVOLVER --> FALLO: error
  FALLO --> INICIALIZAR: REARMAR
  PARO --> INICIALIZAR: REARMAR
  LISTO --> PARO: PARO
  TOMAR_TUBO --> PARO: PARO
  DOSIFICAR --> PARO: PARO
```

| Código | Estado | Acción | Condición de salida |
|---:|---|---|---|
| 0 | INICIALIZAR | Sin comandos; invalida la orden anterior; autochequeo | Comunicación con ESP32 y brazo OK, sin fallo ni ocupado, ≥ 1 s; si no en 8 s → alarma |
| 10 | LISTO | Espera INICIAR | INICIAR válido: comunicación, brazo libre, dosis en rango, IR soporte libre (con IR opcional en el estandarte: tubo presente) |
| 20 | TOMAR_TUBO | Orden `TOMAR` | Brazo terminó (o confirmación del operador; con IR opcional en el estandarte: además libre) |
| 30 | LLEVAR_A_SOPORTE | Orden `LLEVAR` | Brazo terminó (y confirmación de alineación si está activada) |
| 40 | DEJAR_TUBO | Orden `DEJAR` | Brazo terminó **y** IR soporte detecta el tubo estable |
| 50 | DOSIFICAR | IR soporte detecta el tubo; **espera 3 s** (`Cfg_T_PreMotor`) y ordena `DOSIFICAR` al motor | Motor terminó el barrido; dosis **estimada** por el modelo |
| 60 | VERIFICAR | Espera de goteo (5 s); masa manual opcional/obligatoria | Goteo cumplido |
| 70 | RECOGER | Orden `RECOGER` | Brazo terminó **y** IR soporte libre |
| 80 | DEVOLVER | Orden `DEVOLVER` | Brazo terminó (con IR opcional en el estandarte: además detecta el tubo) |
| 100 | COMPLETO | Registro del ciclo | REARMAR explícito |
| 900 | FALLO | Bloquea órdenes, envía abort, muestra causa | REARMAR deliberado → INICIALIZAR |
| 910 | PARO | Paro del operador (HMI) | REARMAR deliberado → INICIALIZAR |

## Códigos de fallo

| Código | Causa |
|---:|---|
| 1 / 2 | Comunicación perdida con el ESP32 de proceso / con el brazo |
| 3 | El brazo no aceptó la orden en 3 s |
| 4 | Tiempo agotado esperando fin de acción |
| 5 | El brazo reportó fallo |
| 6 | IR estandarte sigue viendo tubo (solo si se instala ese IR) |
| 7 | IR soporte no detecta tubo (no se dosifica) |
| 8 | Tubo perdido del soporte durante la dosificación |
| 9 / 10 | Retiro del soporte / devolución al estandarte no verificados |
| 11 | Dosis o carrera inválida |
| 20 | (ESP32) orden de motor sin tubo en el IR del GPIO 22 |
| 12 | Sin confirmación del operador a tiempo |
| 13 | Respuesta del brazo inesperada |
| 14 | Paro del operador |

## Principios de seguridad lógica

* Una orden por estado, con ID único; la respuesta debe corresponder al ID vigente.
* Ningún avance automático tras fallo, paro o reinicio del controlador.
* Los IR se filtran 500 ms antes de usarse.
* **El PARO del HMI no es un paro de emergencia.** Cortar la potencia puede hacer caer el brazo; el circuito físico de paro está **pendiente de diseño y prueba**.

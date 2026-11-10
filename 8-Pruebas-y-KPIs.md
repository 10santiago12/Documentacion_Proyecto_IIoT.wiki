# 8. Pruebas y KPIs

## 8.1 Estado de validación

| Verificación | Estado |
|---|---|
| Compilación del proyecto CODESYS | **Hecho**: 0 errores, 0 advertencias |
| Importación del mapa Modbus (2 canales por bits: lectura de 136 bits y escritura de 200 bits) | **Hecho** (se recompila y se reexporta sin errores) |
| Firmware del ESP32 de proceso: compilación y carga | **Hecho** |
| Mapa Modbus y handshake de órdenes con un cliente de prueba desde el PC (`test_modbus.py`) | **Hecho**: órdenes aceptadas y terminadas de forma repetida |
| Acción de motor por Modbus: rechazo sin tubo (fallo 20) | **Hecho** |
| Acción de motor por Modbus con tubo en el IR (barrido y presión de la jeringa) | **Hecho**, observado por el equipo |
| Lectura del IR con el tubo real | **Hecho** (cambia al acercar el tubo); falta caracterizar reflejos y oclusión por el brazo |
| Ciclo completo en el runtime real de CODESYS contra un servidor Modbus de prueba que emula al ESP32 y al brazo (secuencia 1 → 2 → 5 → 4 → 3, estado COMPLETO) | **Hecho** |
| Integración del maestro Modbus de CODESYS con el ESP32 real (mapa por bits) | **Pendiente** |
| Firmware del brazo (`esp32_brazo_plc`): compilación | **Hecho** (con una plantilla vacía de configuración) |
| Enlace MQTT proceso ↔ brazo, token, latido y secuencia 1 → 2 → 5 → 4 → 3 con hardware | **Pendiente** |
| Ciclo completo con el brazo | **Pendiente** |
| Exactitud de dosis | **Pendiente** (requiere calibración con balanza externa) |

## 8.2 Plan de pruebas

| ID | Prueba | Resultado esperado |
|---|---|---|
| P1 | Simulación: ciclo completo con dosis 2,0 mL | Pasa 0→10→20→…→80→100; resultado NO VERIFICADO |
| P2 | Simulación: INICIAR con el IR del soporte ocupado | Rechazo con mensaje, permanece en LISTO |
| P2b | Real: tubo en el IR del GPIO 22 | Espera 3 s, el motor hace el barrido y termina; sin tubo, el ESP32 rechaza con fallo 20 |
| P3 | Simulación: quitar tubo del soporte durante DOSIFICAR | FALLO 8 |
| P4 | Simulación: falla del brazo | FALLO 5; abort activo |
| P5 | Simulación: pérdida de comunicación en movimiento | FALLO 1/2 |
| P6 | PARO en cualquier estado | Estado 910, abort, sin reanudación |
| P7 | Registrar masa 3 veces | Regresión ajustada (A, B, R²) |
| P8 | Real: latidos Modbus | `Comm_ESP_OK` y `Comm_Brazo_OK` en verde; fallo al desconectar el ESP32 |
| P9 | Real: IR con tubo presente/ausente/reflejos | Lectura estable y polaridad correcta |
| P10 | Real: ciclo completo supervisado | Transiciones según lo diseñado |
| P11 | Arranque con el brazo desarmado | `ready = 0`; INICIAR rechazado con el mensaje de brazo no habilitado |
| P12 | Orden fuera de secuencia, ID duplicado, sesión/ciclo o token incorrectos | El ESP32 o el brazo la rechazan; no hay movimiento |
| P13 | Pérdida de broker o latido durante una fase | El brazo falla a los 3 s y no reanuda solo |
| P14 | Abort durante cada fase y con el brazo detenido | El brazo congela consignas; no se rearma por MQTT |
| P15 | IR ausente o perdido durante la dosificación | Fallo 7 u 8; el motor se detiene |
| P16 | Reinicio y reconexión | Sin movimiento ni rearme automático; el rearme es local |

## 8.3 KPIs

| KPI | Definición | Meta | Medido |
|---|---|---|---|
| Éxito de ciclo | Ciclos completos / iniciados | ≥ 90 % | pendiente |
| Error de dosis | \|V_medido − V_consigna\| / V_consigna | ≤ 5 % | pendiente |
| Latencia de orden | Orden → `AcceptedCmd` | < 1 s | pendiente |
| Detección de fallos | Fallos inyectados detectados / inyectados | 100 % | pendiente |
| Duración de ciclo | Tiempo de INICIAR a COMPLETO | informativo | pendiente |

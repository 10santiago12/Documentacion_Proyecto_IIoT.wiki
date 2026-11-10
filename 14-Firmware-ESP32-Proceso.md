# 14. Firmware del ESP32 de proceso

Archivo: `firmware/esp32_proceso/esp32_proceso.ino` (Arduino IDE, placa *ESP32 Dev Module*). Las credenciales de WiFi se escriben en el propio archivo y no se publican.

## 14.1 Librerías

| Librería | Versión usada | Uso |
|---|---|---|
| paquete de placas **esp32** (Espressif) | 3.3.12 | WiFi y el resto del núcleo |
| **modbus-esp8266** (emelianov) | 4.1.0 | Servidor Modbus TCP |
| **PubSubClient** (Nick O'Leary) | 2.8 | Cliente MQTT |
| **ESP32Servo** (K. Harrington, J. K. Bennett) | — | Servo del motor, igual que el sketch original |

## 14.2 Funciones

| Función | Detalle |
|---|---|
| Servidor Modbus TCP | Puerto 502; mapa idéntico al de la página 3 |
| Sensor IR | Un FC-51 en el **GPIO 22** (soporte de dosificación); `IR_ACTIVE_LOW` normaliza la polaridad |
| Motor de la jeringa | Servo en el **GPIO 18**, pulsos de 500 a 2400 µs a 50 Hz |
| Acción 5 (DOSIFICAR) | La ejecuta este ESP32: 180° → 0°, pausa de 500 ms, 0° → 180°, un grado cada 15 ms, sin bloquear Modbus |
| Enclavamiento | El motor solo arranca si el IR detecta el tubo en ese instante; si no, fallo 20 en `FaultCode` |
| Vigilante | Si el latido del PLC se congela 5 s con una acción en curso, aborta; un `Abort` del PLC detiene el motor |
| Brazo | `ARM_EMULATOR 0` (modo de operación real) reenvía las órdenes por MQTT al brazo; con `1` este ESP32 emula al brazo (3 s por acción) para probar sin él |
| Pasarela MQTT | Lee `ready`, `next_action` y `token` del estado del brazo, publica el latido `{"token":N}` cada 500 ms y solo reenvía una orden con estado reciente, `ready = 1`, `busy = 0`, `fault = 0` y `action = next_action`; si no, fallo 21 |
| `online` | Es falso hasta recibir un mensaje real del brazo y vuelve a falso si pasan más de 3 s sin estado; la edad del último mensaje se calcula con signo (`armAgeMs`) porque el mensaje se recibe dentro de la misma vuelta del bucle |
| Reconexión | La reconexión del WiFi la hace la propia placa; el monitor serie muestra `Connected to WiFi!` y la IP |

El movimiento del motor es el del sketch original (`motor.ino`), que se conserva en `firmware/motor_original/`.

## 14.3 Diagnóstico

Cada 3 s el monitor serie (115200) imprime el estado y, para depurar la comunicación con CODESYS: conexiones y desconexiones de clientes Modbus, tramas recibidas, peticiones por función (FC2 y FC15) y la última escritura. En `firmware/` hay utilidades de prueba: `test_modbus.py` (cliente que lee el estado y envía una orden completa, por ejemplo `python test_modbus.py <IP> --orden 5`), `modbus_falso.py` (servidor Modbus que imita al ESP32 y al brazo para probar CODESYS sin placa) y `leer_serial.py`. Para seguir el ciclo completo, `mosquitto_sub -h <IP_PC> -t "iiot/#" -v` muestra las órdenes, el estado del brazo, el latido y los abort con su hora.

## 14.4 Código fuente

```cpp
/*
  ESP32 DE PROCESO - Banco de dosificacion (brazo + jeringa)

  - Servidor Modbus TCP (puerto 502, Unit-ID 1). CODESYS es el maestro.
  - Lee UN sensor IR en el soporte de dosificacion (GPIO 22). No hay sensor en el estandarte.
  - Maneja el MOTOR (servo, GPIO 18) que oprime la jeringa. Su movimiento es el de motor.ino
    (180 -> 0 grados, pausa 500 ms, 0 -> 180, paso de 1 grado cada 15 ms), ejecutado sin bloquear
    el servidor Modbus. Lo dispara la orden de accion 5 (DOSIFICAR) del PLC, que la envia 3 s despues
    de que el IR detecta el tubo. Esta orden NUNCA se reenvia al brazo.
  - Puente Modbus <-> MQTT hacia el ESP32 del brazo.
  - ARM_EMULATOR = 1: este ESP32 emula al brazo (acepta ordenes, queda "ocupado" unos segundos y
    responde "terminado") para probar CODESYS <-> ESP32 sin el brazo. Poner 0 con el brazo real.

  MAPA MODBUS POR BITS (debe coincidir con CODESYS: codesys/_build/modbus_map.py)
  Solo se usan dos canales: lectura FC02 (136 bits) y escritura FC15 (200 bits), direccion 0.
  Un valor de 16 bits = 16 bits consecutivos, bit menos significativo primero (palabra k = bits 8+16k .. 8+16k+15).
  FC02 Discrete Inputs (estado que publica este ESP32)
    banderas, bits 0..7 : 0 reserva, 1 IR_Soporte (GPIO 22), 2 Brazo_Online, 3 Brazo_Busy, 4 Brazo_Fault,
                          5 Brazo_Done, 6 Broker_OK, 7 Brazo_Ready
    palabras 0..7       : 0 Brazo_Heartbeat, 1 AcceptedCmd, 2 FaultCode, 3 ETA_ds, 4 Esp_Heartbeat,
                          5 RSSI, 6 DoneCmd, 7 Brazo_NextAction
  FC15 Coils (ordenes y telemetria del PLC)
    banderas, bits 0..7 : 0 Cmd_Nuevo, 1 Abort, 2 Reset, 3 PLC_Run, 4 Paro_Activo, 5..7 reserva
    palabras 0..11      : 0 Cmd_Id, 1 Accion, 2 CicloId, 3 ValidDs, 4 Carrera_x10, 5 Dosis_x10,
                          6 PLC_Heartbeat, 7 PLC_Estado, 8 Alarmas, 9 Resultado, 10 DosisEst_x10, 11 Sesion

  ACCIONES (Cmd_Accion): 1 = fase 1 del brazo, 2 = fase 2, 3 = fase 3, 4 = confirmacion de que la
  dosificacion termino (el brazo NO se mueve), 5 = dosificacion con el motor local (NO va al brazo).
  Secuencia permitida: 1 -> 2 -> 5 (local) -> 4 -> 3. CODESYS manda la secuencia; el brazo solo la valida.

  MQTT (contrato real del firmware esp32_brazo_plc):
    iiot/brazo/estado       brazo -> proceso  {"hb","accepted_cmd","done_cmd","busy","fault","fault_code",
                                               "eta_ds","ready","next_action","token"}  (cada 500 ms)
    iiot/proceso/heartbeat  proceso -> brazo  {"token":N}  cada 500 ms con el ULTIMO token recibido
    iiot/brazo/cmd          proceso -> brazo  {"session","cycle","cmd_id","action","valid_ds","token"}
    iiot/brazo/abort        proceso -> brazo  {"abort":1}  (congela consignas; no garantiza frenado)
                                              {"reset":1}  (NO rearma el brazo: el rearme es local)
    iiot/proceso/telemetria proceso -> broker (estado del PLC, IR, latidos)
  El token es de secuencia, NO autentica. "done_cmd" = el brazo termino de interpolar consignas,
  no confirma llegada, agarre ni liberacion. Este ESP32 solo reenvia una orden si el estado del brazo
  es reciente, ready=1, busy=0, fault=0 y action == next_action; si no, la rechaza (fallo 21).

  Librerias: modbus-esp8266 (emelianov), PubSubClient.  Placa: ESP32 Dev Module.
*/

#include <Arduino.h>
#include <WiFi.h>
#include <ModbusIP_ESP8266.h>
#include <PubSubClient.h>
#include <ESP32Servo.h>

// ------------------------------------------------------------------ CONFIGURACION
#define WIFI_NAME        "<NOMBRE_DE_LA_RED_2_4GHZ>"
#define WIFI_PASSWORD    "<CLAVE>"

#define MOTOR_ENABLED    1            // 0 = no activar el servo (para aislar problemas de WiFi/alimentacion)
#define ARM_EMULATOR     0           // 1 = emular el brazo aqui; 0 = brazo real por MQTT
#define EMU_ACTION_MS    3000UL       // duracion de cada accion emulada

#define MQTT_HOST        "172.20.10.3"     // IP del broker Mosquitto (el PC). Ajustar a la IP real del broker.
#define MQTT_PORT        1883
#define MQTT_USER        ""                // dejar vacio si el broker no pide usuario
#define MQTT_PASS        ""
#define ARM_STATUS_MAX_AGE_MS 2000UL       // el estado del brazo debe ser tan reciente para enviar ordenes
#define GW_FAULT_REJECT   21               // codigo de fallo: orden rechazada por la pasarela (no habilitado / fuera de secuencia / sin estado)

#define PIN_IR_SOPORTE    22          // unico sensor: tubo alineado bajo la jeringa
#define PIN_MOTOR         18          // servo que oprime la jeringa (motor.ino)
#define MOTOR_MIN_US      500         // pulso para 0 grados
#define MOTOR_MAX_US      2400        // pulso para 180 grados
#define MOTOR_STEP_MS     15          // retardo por grado (igual que motor.ino)
#define MOTOR_PAUSE_MS    500         // pausa en 0 grados (igual que motor.ino)
#define MOTOR_FAULT_NOIR  20          // codigo de fallo: orden de motor sin tubo en el IR
#define IR_ACTIVE_LOW     1           // FC-51: salida en LOW cuando detecta objeto

#define MODBUS_UNIT_NOTE  "Unit-ID 1 (el servidor responde a cualquier Unit-ID)"

// ------------------------------------------------------------------ DIRECCIONES
enum { DI_RES0 = 0, DI_IR_SOP, DI_ONLINE, DI_BUSY, DI_FAULT, DI_DONE, DI_BROKER, DI_READY };
enum { HR_ARM_HB = 0, HR_ACCEPTED, HR_FAULTCODE, HR_ETA, HR_ESP_HB, HR_RSSI, HR_DONECMD, HR_NEXT };
enum { CO_NUEVO = 0, CO_ABORT, CO_RESET, CO_PLC_RUN, CO_PARO };
const uint16_t BITS_RD = 136;     // FC02: 8 banderas + 8 palabras
const uint16_t BITS_WR = 200;     // FC15: 8 banderas + 12 palabras
enum { C_ID = 0, C_ACCION, C_CICLO, C_VALID, C_CARRERA, C_DOSIS, C_PLC_HB, C_PLC_ESTADO,
       C_ALARMAS, C_RESULTADO, C_DOSIS_EST, C_SESION };

const char* T_CMD   = "iiot/brazo/cmd";
const char* T_ABORT = "iiot/brazo/abort";
const char* T_ESTADO = "iiot/brazo/estado";
const char* T_HB     = "iiot/proceso/heartbeat";
const char* T_TELE  = "iiot/proceso/telemetria";

ModbusIP mb;
WiFiClient wifiClient;
PubSubClient mqtt(wifiClient);

// ------------------------------------------------------------------ ESTADO
uint16_t espHb = 0, armHb = 0;
uint16_t lastCmdId = 0;
bool prevNuevo = false, prevAbort = false, prevReset = false;
bool armBusy = false, armFault = false;
uint16_t armFaultCode = 0, armAccepted = 0, armDone = 0, armEta = 0;
unsigned long lastArmMsg = 0;

// ---- estado del brazo recibido por MQTT y rechazos de la pasarela
uint32_t armToken = 0;
bool armReady = false, armStatusSeen = false;
uint16_t armNext = 0;
bool gwFault = false;
uint16_t gwFaultCode = 0;
unsigned long tProcHb = 0;
uint16_t lastCycleSeen = 0;
// ---- emulador del brazo (misma logica de ready / next_action que el firmware real)
bool emuReady = true;
uint16_t emuNext = 1, emuAction = 0;

// ---- motor de la jeringa (maquina de estados no bloqueante; mismo movimiento que motor.ino)
enum MotorSt { M_IDLE, M_DOWN, M_PAUSE, M_UP };
MotorSt motorSt = M_IDLE;
int motorAng = 180;
unsigned long motorT = 0;
uint16_t motorId = 0;
bool motorBusy = false, motorFault = false, motorOrder = false;
uint16_t motorFaultCode = 0, motorDone = 0;
unsigned long tHb = 0, tArmHb = 0, tTele = 0, tLog = 0, tMqtt = 0, tWifi = 0;
unsigned long emuStart = 0;
uint16_t emuId = 0;
uint16_t plcHbPrev = 0;
unsigned long plcHbChanged = 0;
bool abortSentForFreeze = false;
bool wifiWasConnected = false;

// ---- palabras de 16 bits sobre bits Modbus
void setStatusWord(uint8_t k, uint16_t v) {            // estado hacia CODESYS (FC02)
  for (uint8_t i = 0; i < 16; i++) mb.Ists(8 + 16 * k + i, (v >> i) & 1);
}
uint16_t cmdWord(uint8_t k) {                          // ordenes desde CODESYS (FC15)
  uint16_t v = 0;
  for (uint8_t i = 0; i < 16; i++) if (mb.Coil(8 + 16 * k + i)) v |= (uint16_t)1 << i;
  return v;
}

// ---- contadores de peticiones Modbus del maestro (diagnostico)
volatile uint32_t cntRdDI = 0, cntWrCoil = 0;
uint16_t cbRdDI(TRegister* reg, uint16_t val)   { cntRdDI++;   return val; }
uint16_t cbWrCoil(TRegister* reg, uint16_t val) { cntWrCoil++; return val; }

// Tramas Modbus crudas recibidas (antes de procesarlas): unidad, funcion, origen
volatile uint32_t rawCnt = 0, rawLastIp = 0;
volatile uint8_t rawLastFc = 0, rawLastUnit = 0;
volatile uint16_t rawLastTid = 0;
Modbus::ResultCode onMbRaw(uint8_t* data, uint8_t len, void* custom) {
  Modbus::frame_arg_t* a = (Modbus::frame_arg_t*)custom;
  rawCnt++;
  rawLastFc = data[0];
  rawLastUnit = a->unitId;
  rawLastTid = a->transactionId;
  rawLastIp = a->ipaddr;
  return Modbus::EX_PASSTHROUGH;       // continuar con el procesamiento normal
}
volatile uint32_t connCnt = 0, discCnt = 0, lastConnIp = 0, lastDiscIp = 0, lastConnMs = 0, lastDiscMs = 0;
bool onMbConnect(IPAddress ip)    { connCnt++; lastConnIp = (uint32_t)ip; lastConnMs = millis(); Serial.printf("[CONN] cliente conectado: %s\n", ip.toString().c_str()); return true; }
bool onMbDisconnect(IPAddress ip) { discCnt++; lastDiscIp = (uint32_t)ip; lastDiscMs = millis(); Serial.printf("[CONN] cliente desconectado: %s\n", ip.toString().c_str()); return true; }

// Cuenta cada peticion por codigo de funcion y recuerda la ultima escritura (diagnostico)
volatile uint32_t cntFc[32] = {0};
volatile uint16_t lastWrFc = 0, lastWrAddr = 0, lastWrCount = 0;
Modbus::ResultCode onMbRequest(Modbus::FunctionCode fc, const Modbus::RequestData data) {
  if ((uint8_t)fc < 32) cntFc[(uint8_t)fc]++;
  if (fc == Modbus::FC_WRITE_COILS) {
    lastWrFc = (uint8_t)fc;
    lastWrAddr = data.reg.address;
    lastWrCount = data.regCount;
  }
  return Modbus::EX_SUCCESS;
}

// ------------------------------------------------------------------ UTILIDADES
static long jsonInt(const char* js, const char* key, long def) {
  char pat[32];
  snprintf(pat, sizeof(pat), "\"%s\":", key);
  const char* p = strstr(js, pat);
  if (!p) return def;
  return atol(p + strlen(pat));
}

// enteros de 32 bits SIN signo (el token del brazo puede superar 2147483647)
static uint32_t jsonU32(const char* js, const char* key, uint32_t def) {
  char pat[32];
  snprintf(pat, sizeof(pat), "\"%s\":", key);
  const char* p = strstr(js, pat);
  if (!p) return def;
  return (uint32_t)strtoul(p + strlen(pat), nullptr, 10);
}

static bool irRead(int pin) {
  bool lvl = digitalRead(pin);
#if IR_ACTIVE_LOW
  return !lvl;
#else
  return lvl;
#endif
}

// Servo con ESP32Servo, igual que motor.ino
Servo servo;
void motorWrite(int ang) {
  ang = constrain(ang, 0, 180);
  servo.write(ang);
  motorAng = ang;
}

void motorStart(uint16_t id) {
  motorOrder = true;
  motorId = id;
  motorFault = false;
  motorFaultCode = 0;
  // ENCLAVAMIENTO: solo se mueve el motor con el tubo detectado en el IR (pin 22)
  if (!irRead(PIN_IR_SOPORTE) || motorSt != M_IDLE) {
    motorFault = true;
    motorFaultCode = MOTOR_FAULT_NOIR;
    motorBusy = false;
    Serial.println("[MOTOR] orden rechazada: sin tubo en el IR o motor ocupado");
    return;
  }
  Serial.println("[MOTOR] Iniciando...");
  motorBusy = true;
  motorSt = M_DOWN;
  motorAng = 180;
  motorT = millis();
}

void motorStop(const char* why) {
  if (motorSt != M_IDLE) Serial.printf("[MOTOR] detenido (%s) en %d grados\n", why, motorAng);
  motorSt = M_IDLE;
  motorBusy = false;
}

void motorTask() {
  if (motorSt == M_IDLE) return;
  unsigned long now = millis();
  if (motorSt == M_PAUSE) {
    if (now - motorT >= MOTOR_PAUSE_MS) { motorSt = M_UP; motorT = now; }
    return;
  }
  if (now - motorT < MOTOR_STEP_MS) return;
  motorT += MOTOR_STEP_MS;
  if (motorSt == M_DOWN) {
    if (motorAng > 0) motorWrite(motorAng - 1);
    if (motorAng <= 0) { Serial.println("[MOTOR] 0"); motorSt = M_PAUSE; motorT = now; }
  } else {  // M_UP
    if (motorAng < 180) motorWrite(motorAng + 1);
    if (motorAng >= 180) {
      Serial.println("[MOTOR] 180 - Terminado");
      motorSt = M_IDLE;
      motorBusy = false;
      motorDone = motorId;
    }
  }
}

// edad del ultimo mensaje del brazo; con signo porque lastArmMsg puede ser unos ms posterior a "now"
// (se actualiza dentro de mqtt.loop(), despues de tomar now al inicio de la vuelta)
long armAgeMs(unsigned long now) { return (long)(now - lastArmMsg); }

void publishAbort(bool reset) {
  if (!mqtt.connected()) return;
  mqtt.publish(T_ABORT, reset ? "{\"reset\":1}" : "{\"abort\":1}");
}

// ------------------------------------------------------------------ MQTT
void onMqtt(char* topic, byte* payload, unsigned int len) {
  if (strcmp(topic, T_ESTADO) != 0) return;
  char buf[320];
  unsigned int n = len < sizeof(buf) - 1 ? len : sizeof(buf) - 1;
  memcpy(buf, payload, n);
  buf[n] = 0;
  armHb        = (uint16_t)jsonInt(buf, "hb", armHb);
  armAccepted  = (uint16_t)jsonInt(buf, "accepted_cmd", armAccepted);
  armDone      = (uint16_t)jsonInt(buf, "done_cmd", armDone);
  armBusy      = jsonInt(buf, "busy", armBusy) != 0;
  armFault     = jsonInt(buf, "fault", armFault) != 0;
  armFaultCode = (uint16_t)jsonInt(buf, "fault_code", armFaultCode);
  armEta       = (uint16_t)jsonInt(buf, "eta_ds", armEta);
  armReady     = jsonInt(buf, "ready", 0) != 0;
  armNext      = (uint16_t)jsonInt(buf, "next_action", 0);
  armToken     = jsonU32(buf, "token", armToken);
  armStatusSeen = true;
  lastArmMsg = millis();
}

void connectMqtt() {
  String id = String("esp32-proceso-") + String((uint32_t)ESP.getEfuseMac(), HEX);
  bool ok = strlen(MQTT_USER) ? mqtt.connect(id.c_str(), MQTT_USER, MQTT_PASS) : mqtt.connect(id.c_str());
  if (ok) {
    mqtt.subscribe(T_ESTADO);
    Serial.println("[MQTT] conectado al broker");
  } else {
    Serial.printf("[MQTT] fallo rc=%d\n", mqtt.state());
  }
}

// ------------------------------------------------------------------ ORDENES
void rejectOrder(uint16_t id, const char* why) {
  gwFault = true;
  gwFaultCode = GW_FAULT_REJECT;
  Serial.printf("[ORDEN] id=%u RECHAZADA: %s\n", id, why);
}

void handleNewOrder() {
  uint16_t id     = cmdWord(C_ID);
  uint16_t accion = cmdWord(C_ACCION);
  uint16_t cycle  = cmdWord(C_CICLO);
  if (cycle != lastCycleSeen) {                // ciclo nuevo: el PLC reinicia sus IDs
    lastCycleSeen = cycle;
    lastCmdId = 0;
  }
  if (id == 0 || id == lastCmdId) {            // 0 invalido; repetida: no reiniciar movimiento
    Serial.printf("[ORDEN] ignorada id=%u (cero o repetida)\n", id);
    return;
  }
  lastCmdId = id;
  if (accion == 5) {                 // DOSIFICAR = motor local (no va al brazo)
    Serial.printf("[ORDEN] id=%u DOSIFICAR (motor local)\n", id);
    motorStart(id);
    return;
  }
  motorOrder = false;
  gwFault = false;
  gwFaultCode = 0;
  unsigned long now = millis();
  uint16_t session = cmdWord(C_SESION);
  uint16_t valid   = cmdWord(C_VALID);
  if (!session) session = 1;
  if (!cycle) cycle = 1;
  if (!valid) valid = 150;
  Serial.printf("[ORDEN] id=%u accion=%u ciclo=%u\n", id, accion, cycle);
#if ARM_EMULATOR
  if (!emuReady) { rejectOrder(id, "brazo emulado no habilitado"); return; }
  if (armBusy) { rejectOrder(id, "brazo emulado ocupado"); return; }
  if (accion != emuNext) { rejectOrder(id, "fuera de secuencia"); return; }
  emuId = id;
  emuAction = accion;
  armAccepted = id;
  if (accion == 4) {                           // confirmacion: no mueve el brazo
    armDone = id;
    armBusy = false;
    emuNext = 3;
    Serial.println("[EMU] confirmacion de dosificacion aceptada (sin movimiento)");
  } else {
    armBusy = true;
    armEta = EMU_ACTION_MS / 100;
    emuStart = now;
  }
#else
  bool fresh = armStatusSeen && armAgeMs(now) < (long)ARM_STATUS_MAX_AGE_MS;
  if (!mqtt.connected())     { rejectOrder(id, "sin broker MQTT"); return; }
  if (!fresh)                { rejectOrder(id, "estado del brazo ausente u obsoleto"); return; }
  if (!armReady)             { rejectOrder(id, "brazo no habilitado (ARM WORK + AUTO ENABLE)"); return; }
  if (armBusy || armFault)   { rejectOrder(id, "brazo ocupado o con fallo"); return; }
  if (accion != armNext)     { rejectOrder(id, "fuera de secuencia (next_action distinto)"); return; }
  char js[200];
  snprintf(js, sizeof(js),
           "{\"session\":%u,\"cycle\":%u,\"cmd_id\":%u,\"action\":%u,\"valid_ds\":%u,\"token\":%lu}",
           session, cycle, id, accion, valid, (unsigned long)armToken);
  mqtt.publish(T_CMD, js, false);
#endif
}

void armEmulatorTask() {
#if ARM_EMULATOR
  unsigned long now = millis();
  if (now - tArmHb >= 500) { tArmHb = now; armHb++; }
  lastArmMsg = now;                       // siempre "en linea"
  if (armBusy) {
    unsigned long el = now - emuStart;
    armEta = el >= EMU_ACTION_MS ? 0 : (EMU_ACTION_MS - el) / 100;
    if (el >= EMU_ACTION_MS) {
      armBusy = false;
      armDone = emuId;
      Serial.printf("[EMU] accion %u terminada id=%u\n", emuAction, emuId);
      if (emuAction == 1) emuNext = 2;
      else if (emuAction == 2) emuNext = 4;
      else if (emuAction == 3) { emuNext = 0; emuReady = false; Serial.println("[EMU] ciclo terminado: rearme local necesario"); }
    }
  }
#endif
}

// ------------------------------------------------------------------ SETUP / LOOP
void setup() {
  Serial.begin(115200);
  delay(200);
  Serial.println("\n=== ESP32 de proceso (Modbus TCP) ===");

  pinMode(PIN_IR_SOPORTE, INPUT_PULLUP);
#if MOTOR_ENABLED
  servo.setPeriodHertz(50);
  servo.attach(PIN_MOTOR, MOTOR_MIN_US, MOTOR_MAX_US);
#endif
  motorWrite(180);                     // empieza en 180 grados (como motor.ino)
  delay(1000);

  mb.addIsts(0, false, BITS_RD);
  mb.addCoil(0, false, BITS_WR);
  mb.onGetIsts(0, cbRdDI, BITS_RD);
  mb.onSetCoil(0, cbWrCoil, BITS_WR);
  mb.onRequest(onMbRequest);
  mb.onRaw(onMbRaw);
  mb.onConnect(onMbConnect);
  mb.onDisconnect(onMbDisconnect);

  // Diagnostico: imprime el motivo de cada desconexion del WiFi
  WiFi.onEvent([](arduino_event_id_t ev, arduino_event_info_t info) {
    if (ev == ARDUINO_EVENT_WIFI_STA_DISCONNECTED)
      Serial.printf("[WIFI] desconectado, motivo=%d\n", info.wifi_sta_disconnected.reason);
  });
  WiFi.mode(WIFI_STA);
  WiFi.setSleep(false);
  WiFi.setAutoReconnect(true);
  WiFi.begin(WIFI_NAME, WIFI_PASSWORD);
  Serial.printf("Conectando a la red \"%s\"", WIFI_NAME);
  for (int i = 0; i < 40 && WiFi.status() != WL_CONNECTED; i++) { delay(500); Serial.print("."); }
  Serial.println();
  if (WiFi.status() == WL_CONNECTED) {
    Serial.println("Connected to WiFi!");
    Serial.print("IP address: ");
    Serial.println(WiFi.localIP());          // esta IP va en Modbus_TCP_Slave de CODESYS
    wifiWasConnected = true;
  } else {
    Serial.println("Failed to connect to WiFi");
    Serial.printf("  Red buscada: \"%s\" | estado WiFi: %d\n", WIFI_NAME, WiFi.status());
    Serial.println("  Redes de 2,4 GHz que ve la placa:");
    int n = WiFi.scanNetworks();
    for (int i = 0; i < n; i++) Serial.printf("    %s (%d dBm)\n", WiFi.SSID(i).c_str(), WiFi.RSSI(i));
    if (n <= 0) Serial.println("    (ninguna)");
    Serial.println("  Se sigue reintentando en segundo plano.");
  }

  mb.server();
  Serial.println("Servidor Modbus TCP iniciado (puerto 502). " MODBUS_UNIT_NOTE);

  plcHbChanged = millis();   // el vigilante del latido del PLC cuenta desde el arranque
  mqtt.setServer(MQTT_HOST, MQTT_PORT);
  mqtt.setBufferSize(512);
  mqtt.setCallback(onMqtt);
  mqtt.setSocketTimeout(2);
#if ARM_EMULATOR
  Serial.println("MODO: brazo EMULADO en este ESP32");
#else
  Serial.println("MODO: brazo REAL por MQTT");
#endif
}

void loop() {
  mb.task();
  unsigned long now = millis();

  // ---- WiFi (no bloqueante)
  if (WiFi.status() != WL_CONNECTED) {
    if (wifiWasConnected) { wifiWasConnected = false; Serial.println("WiFi desconectado"); }
    // el reintento lo hace solo WiFi.setAutoReconnect(true); no se llama a reconnect()/begin()
    // porque desconectan primero y cortan intentos de conexion en curso.
  } else if (!wifiWasConnected) {
    wifiWasConnected = true;
    Serial.println("Connected to WiFi!");
    Serial.print("IP address: ");
    Serial.println(WiFi.localIP());
  }

  // ---- MQTT (no bloqueante)
  // En modo emulador no se usa MQTT: evita intentos de conexion que bloquean el bucle.
  if (!ARM_EMULATOR && WiFi.status() == WL_CONNECTED) {
    if (!mqtt.connected()) {
      if (now - tMqtt >= 5000) { tMqtt = now; connectMqtt(); }
    } else {
      mqtt.loop();
    }
  }

  // ---- latido propio
  if (now - tHb >= 500) { tHb = now; espHb++; }

  // ---- brazo emulado (si aplica)
  armEmulatorTask();
  motorTask();

  // heartbeat hacia el brazo (token vigente); el brazo falla si pasan 3 s sin uno coincidente
#if !ARM_EMULATOR
  if (mqtt.connected() && armStatusSeen && now - tProcHb >= 500) {
    tProcHb = now;
    char hbjs[48];
    snprintf(hbjs, sizeof(hbjs), "{\"token\":%lu}", (unsigned long)armToken);
    mqtt.publish(T_HB, hbjs, false);
  }
#endif

  // online es falso hasta recibir un mensaje real del brazo
  bool online = (ARM_EMULATOR || armStatusSeen) && armAgeMs(now) < 3000;
  bool freshArm = armStatusSeen && armAgeMs(now) < (long)ARM_STATUS_MAX_AGE_MS;
  bool readyOut = ARM_EMULATOR ? emuReady : (freshArm && armReady);
  uint16_t nextOut = ARM_EMULATOR ? emuNext : (freshArm ? armNext : 0);
  bool broker =
#if ARM_EMULATOR
      true;
#else
      mqtt.connected();
#endif

  // ---- sensores IR (1 = tubo presente)
  mb.Ists(DI_RES0, false);                 // sin sensor en el estandarte
  mb.Ists(DI_IR_SOP, irRead(PIN_IR_SOPORTE));
  mb.Ists(DI_ONLINE, online);
  bool busy = armBusy || motorBusy;
  bool fault = armFault || motorFault || gwFault;
  uint16_t accepted = motorOrder ? motorId : armAccepted;
  uint16_t doneId = motorOrder ? motorDone : armDone;
  mb.Ists(DI_BUSY, busy);
  mb.Ists(DI_FAULT, fault);
  mb.Ists(DI_DONE, !busy && doneId != 0 && doneId == accepted);
  mb.Ists(DI_BROKER, broker);
  mb.Ists(DI_READY, readyOut);

  // ---- registros de estado hacia CODESYS
  setStatusWord(HR_ARM_HB, armHb);
  setStatusWord(HR_ACCEPTED, accepted);
  setStatusWord(HR_FAULTCODE, motorFault ? motorFaultCode : (gwFault ? gwFaultCode : armFaultCode));
  setStatusWord(HR_ETA, armEta);
  setStatusWord(HR_ESP_HB, espHb);
  setStatusWord(HR_RSSI, WiFi.status() == WL_CONNECTED ? (uint16_t)abs(WiFi.RSSI()) : 0);
  setStatusWord(HR_DONECMD, doneId);
  setStatusWord(HR_NEXT, nextOut);

  // ---- ordenes del PLC
  bool nuevo = mb.Coil(CO_NUEVO);
  bool abortC = mb.Coil(CO_ABORT);
  bool resetC = mb.Coil(CO_RESET);
  if (nuevo && !prevNuevo) handleNewOrder();
  if (abortC && !prevAbort) {
    Serial.println("[ABORT] solicitado por el PLC");
    publishAbort(false);
    motorStop("abort");
#if ARM_EMULATOR
    armBusy = false;
    emuReady = false;          // como el brazo real, tras un abort hay que rearmar en local
#endif
  }
  if (resetC && !prevReset) {
    Serial.println("[RESET] solicitado por el PLC");
    publishAbort(true);
    armFault = false;
    armFaultCode = 0;
    motorFault = false;
    motorFaultCode = 0;
    gwFault = false;
    gwFaultCode = 0;
#if ARM_EMULATOR
    emuReady = true;           // solo emulador: simula el rearme local (ARM WORK + AUTO ENABLE)
    emuNext = 1;
#endif
  }
  prevNuevo = nuevo; prevAbort = abortC; prevReset = resetC;

  // ---- vigilancia del latido del PLC: si se congela con el brazo ocupado, abortar
  uint16_t plcHb = cmdWord(C_PLC_HB);
  if (plcHb != plcHbPrev) { plcHbPrev = plcHb; plcHbChanged = now; abortSentForFreeze = false; }
  if ((armBusy || motorBusy) && (now - plcHbChanged) > 5000 && !abortSentForFreeze) {
    abortSentForFreeze = true;
    Serial.println("[WATCHDOG] latido del PLC congelado: abortando");
    publishAbort(false);
    motorStop("watchdog");
#if ARM_EMULATOR
    armBusy = false;
    emuReady = false;
#endif
  }

  // ---- telemetria MQTT
  if (mqtt.connected() && now - tTele >= 2000) {
    tTele = now;
    char js[220];
    snprintf(js, sizeof(js),
             "{\"estado\":%u,\"ciclo\":%u,\"sesion\":%u,\"alarmas\":%u,\"resultado\":%u,\"dosis_est_x10\":%u,\"ir_est\":%d,\"ir_sop\":%d,\"rssi\":%d}",
             cmdWord(C_PLC_ESTADO), cmdWord(C_CICLO), cmdWord(C_SESION),
             cmdWord(C_ALARMAS), cmdWord(C_RESULTADO), cmdWord(C_DOSIS_EST),
             0, irRead(PIN_IR_SOPORTE), WiFi.RSSI());
    mqtt.publish(T_TELE, js);
  }

  // ---- registro por serie
  if (now - tLog >= 3000) {
    tLog = now;
    Serial.printf("[MB] bits leidos (callbacks) DI=%lu | bits escritos coil=%lu\n",
                  (unsigned long)cntRdDI, (unsigned long)cntWrCoil);
    Serial.printf("[CONN] conexiones=%lu (ultima %s hace %lus) | desconexiones=%lu (ultima %s hace %lus)\n",
                  (unsigned long)connCnt, IPAddress(lastConnIp).toString().c_str(), (unsigned long)((millis() - lastConnMs) / 1000),
                  (unsigned long)discCnt, IPAddress(lastDiscIp).toString().c_str(), (unsigned long)((millis() - lastDiscMs) / 1000));
    Serial.printf("[RAW] tramas=%lu | ultima: unit=%u fc=%u tid=%u desde %s\n", (unsigned long)rawCnt,
                  rawLastUnit, rawLastFc, rawLastTid, IPAddress(rawLastIp).toString().c_str());
    Serial.printf("[FC] FC2=%lu FC15=%lu | ultima escritura: FC%u dir=%u cant=%u\n",
                  (unsigned long)cntFc[2], (unsigned long)cntFc[15],
                  lastWrFc, lastWrAddr, lastWrCount);
    Serial.printf("[ARM] online=%d ready=%d next=%u token=%lu\n", online, readyOut, nextOut, (unsigned long)armToken);
    Serial.printf("[%lus] IR sop=%d | online=%d busy=%d | PLC estado=%u hb=%u | ESP hb=%u | WiFi=%s\n",
                  now / 1000, irRead(PIN_IR_SOPORTE), online, busy,
                  cmdWord(C_PLC_ESTADO), plcHb, espHb,
                  WiFi.status() == WL_CONNECTED ? WiFi.localIP().toString().c_str() : "sin conexion");
  }
  delay(5);
}
```

### Sketch original del motor (referencia)

```cpp
#include <ESP32Servo.h>

Servo servo;
const int SERVO_PIN = 18;

const int MIN_US = 500;    // pulso para 0°
const int MAX_US = 2400;   // pulso para 180°

void setup() {
  Serial.begin(115200);
  servo.setPeriodHertz(50);
  servo.attach(SERVO_PIN, MIN_US, MAX_US);

  servo.write(180);        // empieza en 180°
  delay(1000);
  Serial.println("Listo. Escribe 'g' y Enter para iniciar la vuelta.");
}

void loop() {
  if (!Serial.available()) return;

  char comando = tolower(Serial.read());
  if (comando != 'g') return;

  Serial.println("Iniciando...");

  // Primero: 180° -> 0°
  for (int ang = 180; ang >= 0; ang--) {
    servo.write(ang);
    delay(15);
  }
  Serial.println("0");
  delay(500);

  // Después: 0° -> 180°
  for (int ang = 0; ang <= 180; ang++) {
    servo.write(ang);
    delay(15);
  }
  Serial.println("180 - Terminado. Escribe 'g' para repetir.");

  // Descarta teclas que se hayan enviado durante el movimiento
  while (Serial.available()) Serial.read();
}
```

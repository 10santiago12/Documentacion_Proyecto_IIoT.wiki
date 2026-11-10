# 15. Firmware del brazo y contrato de integración

Archivo: `firmware/esp32_brazo_plc/esp32_brazo_plc.ino`, desarrollado por el equipo; **en operación con el banco real** (órdenes 1 y 2 ejecutadas desde CODESYS, página 8). La red y el broker se configuran en un `red_config.h` local que contiene credenciales y no se publica; la plantilla vacía está al final.

## 15.1 Quién manda la secuencia

CODESYS decide cuándo ordenar cada paso y supervisa IR, tiempos y fallos. El ESP32 de proceso es la pasarela Modbus/MQTT y mueve el servo de la jeringa. El brazo solo ejecuta la orden y usa `next_action` como enclavamiento: rechaza órdenes fuera del orden permitido y no inicia movimientos por su cuenta.

## 15.2 Fases enseñadas

Vectores en el orden base, hombro, codo, muñeca (inclinación), muñeca (rotación), pinza; son grados de consigna, no mediciones. El brazo interpola las cinco primeras articulaciones y solo después cambia la pinza.

| Etapa | Consignas | Función |
|---|---|---|
| Inicialización local | `[90, 72, 86, 126, 90, 90]` | Una persona apoya el brazo y ejecuta `ARM WORK` y `AUTO ENABLE`; la primera orden puede causar un salto |
| Orden 1 | → `[85, 93, 93, 126, 90, 135]` | Acercarse al tubo y cambiar la pinza de 90° a 135° |
| Orden 2 | → `[108, 102, 77, 120, 90, 135]` | Llevar el tubo bajo la jeringa; la pinza se mantiene |
| Orden 5 (motor local) | el brazo mantiene la consigna | La ejecuta el ESP32 de proceso; no se envía al brazo |
| Orden 4 | sin movimiento | Confirmación de CODESYS de que terminó la operación externa; habilita la fase siguiente |
| Orden 3 | → `[125, 81, 104, 120, 90, 101]` | Llevar el tubo al segundo soporte y cambiar la pinza de 135° a 101° |

Secuencia: **1 → 2 → 5 (motor local) → 4 → 3**. Termina en el segundo soporte; no hay regreso automático.

## 15.3 Pines y segundo servo del hombro

Base 13, hombro 27, codo 25, muñeca (inclinación) 33, muñeca (rotación) 32 y pinza 4. El segundo servo físico del hombro usa el **GPIO 26** con la consigna `180 − hombro + 2` limitada a 0–180. Son siete señales para seis consignas, no siete articulaciones independientes.

## 15.4 Operación local y rearme

* Al arrancar no hay PWM. Hay que apoyar el brazo y ejecutar por la consola serie `ARM WORK` y luego `AUTO ENABLE`; hasta entonces `ready = 0`.
* Tras la fase 3 el brazo pasa a `COMPLETE` y `ready = 0`. Para otro ciclo hay que apoyarlo, usar `RELEASE PWM`, acomodarlo cerca de la posición de trabajo y repetir `ARM WORK` y `AUTO ENABLE`.
* Liberar el PWM puede quitar el par y provocar una caída; no corta potencia ni garantiza par cero.
* Un `abort` por MQTT congela las consignas; no frena ni corta potencia. `reset` por MQTT no rearma.

## 15.5 Tiempos medidos y calculados

Con incrementos ideales de 1° a 5,3°/s las fases durarían unos 12,5 s, 4,3 s y 11,5 s. Medidos con el banco real, desde que CODESYS envía la orden hasta el `done_cmd` del brazo: **fase 1 ≈ 16 s** y **fase 2 ≈ 5 s**; la fase 3 queda por medir. El PLC espera hasta 60 s por orden (`Cfg_T_Accion`) y añade una pausa de asentamiento de 4 s después de cada una.

## 15.6 Pruebas

**Hechas con el banco real:** arranque desarmado (`ready = 0`), habilitación local (`ARM WORK` y `AUTO ENABLE`), órdenes 1 y 2 desde CODESYS con aceptación en menos de 1 s, actualización del token después de cada orden con el latido del proceso siguiéndolo, abort por latido del PLC congelado (el brazo pasa a fallo) y rearme local posterior. **Por completar:** secuencia completa 1/2/5/4/3 sin interrupciones, orden fuera de secuencia, ID duplicado, sesión o ciclo incorrectos, pérdida del broker durante una fase y validación física del agarre y la liberación. La interpolación no comprueba todos los choques.

## 15.7 Código fuente (sin credenciales)

```cpp
/* MQTT requiere un broker confiable en red controlada.
 * No PWM en arranque. ARM WORK puede causar salto: no hay medicion de posicion.
 * DONE indica consigna calculada, no llegada, agarre, dosis ni liberacion fisica.
 */
#include <Arduino.h>
#include <WiFi.h>
#include <PubSubClient.h>
#include <ArduinoJson.h>
#include <ESP32Servo.h>
#include "red_config.h"

static const int pins[6]={13,27,25,33,32,4}, lo[6]={0,20,0,0,0,15}, hi[6]={180,160,158,180,180,135};
static const int poses[4][6]={{90,72,86,126,90,90},{85,93,93,126,90,135},{108,102,77,120,90,135},{125,81,104,120,90,101}};
static const char *T_CMD="iiot/brazo/cmd",*T_ABORT="iiot/brazo/abort",*T_STATUS="iiot/brazo/estado",*T_HB="iiot/proceso/heartbeat";
static const unsigned long HB_TIMEOUT=3000;
static const float SPEED=5.3f;
Servo sv[6],shoulderB;
WiFiClient net; PubSubClient mqtt(net);
enum State { DISARMED, WORK, AUTO_1, AUTO_2, WAIT_FILL, AUTO_3, COMPLETE, FAULT };
State state=DISARMED; bool armed=false,autoEnabled=false,moving=false;
float q[6],beginQ[6],target[6],progress=0,duration=0;
int nextAction=1, movePhase=0, stage=0, stepNo=0, stepCount=0;
uint16_t hb=0,accepted=0,doneId=0,lastId=0,sessionId=0,cycleId=0,activeId=0;
uint32_t token=0; unsigned long lastTick=0,lastProc=0,lastStatus=0,lastConnect=0; bool procSeen=false;
char serialLine[100];size_t serialUsed=0;bool serialOverflow=false;
const char* name(){switch(state){case DISARMED:return "DISARMED";case WORK:return "WORK";case AUTO_1:return "PHASE1";case AUTO_2:return "PHASE2";case WAIT_FILL:return "WAIT_FILL";case AUTO_3:return "PHASE3";case COMPLETE:return "COMPLETE";default:return "FAULT";}}
void writeQ(){for(int i=0;i<6;i++)sv[i].write((int)(q[i]+.5f));shoulderB.write(constrain(180-(int)(q[1]+.5f)+2,0,180));}
void invalidateToken(){token=esp_random();if(!token)token=1;procSeen=false;lastProc=millis();}
void stopMotion(const char* why){
 moving=false;autoEnabled=false;state=FAULT;invalidateToken();
 Serial.print("FAULT ");Serial.println(why);
}
void releaseAll(){
 moving=false;autoEnabled=false;
 for(int i=0;i<6;i++)if(sv[i].attached())sv[i].detach();if(shoulderB.attached())shoulderB.detach();
 armed=false;state=DISARMED;nextAction=1;accepted=doneId=lastId=sessionId=cycleId=activeId=0;invalidateToken();
 Serial.println("PWM_OFF DISARMED");
}
void status(){
 Serial.printf("STATUS %s ARMED %d AUTO %d NEXT %d HB %d\n",name(),armed,autoEnabled,nextAction,procSeen&&(millis()-lastProc<=HB_TIMEOUT));
}
void publishStatus(){
 if(!mqtt.connected())return;
 char b[300];snprintf(b,sizeof(b),"{\"hb\":%u,\"accepted_cmd\":%u,\"done_cmd\":%u,\"busy\":%d,\"fault\":%d,\"fault_code\":%d,\"eta_ds\":0,\"ready\":%d,\"next_action\":%d,\"token\":%lu}",hb,accepted,doneId,moving?1:0,state==FAULT?1:0,state==FAULT?1:0,autoEnabled?1:0,nextAction,(unsigned long)token);
 mqtt.publish(T_STATUS,b,false);
}
void beginStep(const int values[6]){
 float maxDiff=0;for(int i=0;i<6;i++){beginQ[i]=q[i];target[i]=values[i];float d=fabsf(target[i]-q[i]);if(d>maxDiff)maxDiff=d;}
 progress=0;duration=maxDiff/SPEED;lastTick=millis();moving=maxDiff>.001f;
}
void schedulePhase(){
 const int* src=poses[movePhase-1];const int* dst=poses[movePhase];int v[6];
 if(stage==0){
  stepNo++; for(int i=0;i<5;i++)v[i]=lroundf(src[i]+(dst[i]-src[i])*(float)stepNo/stepCount);v[5]=src[5];
  if(stepNo>=stepCount)stage=1;
 }else{for(int i=0;i<5;i++)v[i]=dst[i];v[5]=(int)lroundf(q[5])+((dst[5]>q[5])?1:-1);}
 beginStep(v);
}
void finishPhase(){
 moving=false;doneId=activeId;
 if(movePhase==1){state=AUTO_1;nextAction=2;}else if(movePhase==2){state=WAIT_FILL;nextAction=4;}else{state=COMPLETE;nextAction=0;autoEnabled=false;}
 invalidateToken();Serial.printf("DONE_ESTIMATED %u ACTION %d\n",activeId,movePhase);publishStatus();
}
void onMqtt(char* topic,byte* payload,unsigned int len){
 if(len>384)return;
 JsonDocument doc;DeserializationError err=deserializeJson(doc,payload,len);if(err)return;
 if(!strcmp(topic,T_HB)){
  if(doc["token"].is<uint32_t>()&&doc["token"].as<uint32_t>()==token){lastProc=millis();procSeen=true;}return;
 }
 if(!strcmp(topic,T_ABORT)){
  // Reset remoto nunca rearma ni activa PWM.
  if(doc["abort"]==1 && armed)stopMotion("PLC_ABORT");return;
 }
 if(strcmp(topic,T_CMD))return;
 if(!autoEnabled||!armed||state==FAULT||moving||!procSeen||millis()-lastProc>HB_TIMEOUT)return;
 if(!doc["token"].is<uint32_t>()||doc["token"].as<uint32_t>()!=token)return;
 if(!doc["cmd_id"].is<uint16_t>()||!doc["session"].is<uint16_t>()||!doc["cycle"].is<uint16_t>()||!doc["action"].is<int>()||!doc["valid_ds"].is<uint16_t>())return;
 uint16_t id=doc["cmd_id"],sid=doc["session"],cycle=doc["cycle"],valid=doc["valid_ds"];int action=doc["action"];
 if(!id||!sid||!cycle||!valid||id<=lastId||action!=nextAction)return;
 if(nextAction==1){sessionId=sid;cycleId=cycle;}else if(sid!=sessionId||cycle!=cycleId)return;
 lastId=accepted=activeId=id;doneId=0;
 if(action==4){state=AUTO_2;nextAction=3;doneId=id;invalidateToken();Serial.println("DOSIS_CONFIRMADA_POR_PLC NO_MEDIDA");publishStatus();return;}
 movePhase=action;stage=0;stepNo=0;stepCount=0;for(int i=0;i<5;i++)stepCount=max(stepCount,abs(poses[action][i]-poses[action-1][i]));
 if(!stepCount)stage=1;state=action==1?AUTO_1:(action==2?AUTO_2:AUTO_3);invalidateToken();
 schedulePhase();publishStatus();
}
void command(char* cmd){
 if(!strcmp(cmd,"HELLO")){Serial.print("BRAZO_PLC_1 ");Serial.println(name());return;}
 if(!strcmp(cmd,"STATUS")){status();return;}
 if(!strcmp(cmd,"STOP")){if(armed)stopMotion("LOCAL_STOP");else Serial.println("DISARMED");return;}
 if(!strcmp(cmd,"RELEASE PWM")){releaseAll();return;}
 if(!strcmp(cmd,"ARM WORK")){
  if(armed||state!=DISARMED){Serial.println("ERR RELEASE_REQUIRED");return;}
  for(int i=0;i<6;i++){q[i]=poses[0][i];sv[i].setPeriodHertz(50);sv[i].attach(pins[i],500,2400);sv[i].write(poses[0][i]);}
  shoulderB.setPeriodHertz(50);shoulderB.attach(26,500,2400);shoulderB.write(constrain(180-poses[0][1]+2,0,180));
  armed=true;state=WORK;nextAction=1;invalidateToken();Serial.println("ARMED WORK FIRST_COMMAND_MAY_JUMP");return;
 }
 if(!strcmp(cmd,"AUTO ENABLE")){
  if(!armed||state!=WORK||moving||!mqtt.connected()){Serial.println("ERR NEED_WORK_AND_MQTT");return;}
  autoEnabled=true;lastId=accepted=doneId=0;sessionId=cycleId=0;nextAction=1;invalidateToken();Serial.println("AUTO ENABLED WAIT_HEARTBEAT");publishStatus();return;
 }
 Serial.println("ERR COMMAND");
}
void setup(){Serial.begin(115200);mqtt.setServer(ARM_MQTT_HOST,ARM_MQTT_PORT);mqtt.setCallback(onMqtt);mqtt.setBufferSize(512);mqtt.setSocketTimeout(1);invalidateToken();
 if(strlen(ARM_WIFI_SSID)&&strlen(ARM_MQTT_HOST)){WiFi.mode(WIFI_STA);WiFi.begin(ARM_WIFI_SSID,ARM_WIFI_PASSWORD);}Serial.println("BRAZO_PLC_1 DISARMED NO_PWM");}
void loop(){
 while(Serial.available()){char c=(char)Serial.read();if(c=='\n'){if(!serialOverflow){serialLine[serialUsed]=0;command(serialLine);}else Serial.println("ERR LINE");serialUsed=0;serialOverflow=false;}else if(c!='\r'){if(serialUsed<sizeof(serialLine)-1&&!serialOverflow)serialLine[serialUsed++]=c;else serialOverflow=true;}}
 unsigned long now=millis();
 if(autoEnabled&&(!mqtt.connected()||WiFi.status()!=WL_CONNECTED)){stopMotion("NETWORK_LOST");}
 if(autoEnabled&&now-lastProc>HB_TIMEOUT){stopMotion("PROCESS_HEARTBEAT_LOST");}
 if(WiFi.status()==WL_CONNECTED&&!mqtt.connected()&&!autoEnabled&&!moving&&strlen(ARM_MQTT_HOST)&&now-lastConnect>5000){
  lastConnect=now;String client=String("brazo-")+String((uint32_t)ESP.getEfuseMac(),HEX);
  bool ok=strlen(ARM_MQTT_USER)?mqtt.connect(client.c_str(),ARM_MQTT_USER,ARM_MQTT_PASSWORD):mqtt.connect(client.c_str());
  if(ok){mqtt.subscribe(T_CMD);mqtt.subscribe(T_ABORT);mqtt.subscribe(T_HB);invalidateToken();Serial.println("MQTT CONNECTED");} }
 if(mqtt.connected())mqtt.loop();
 if(moving&&state!=FAULT){
  unsigned long dtms=now-lastTick;if(dtms>=20){lastTick=now;progress=min(1.0f,progress+min(dtms,50UL)/1000.0f/duration);for(int i=0;i<6;i++)q[i]=beginQ[i]+progress*(target[i]-beginQ[i]);writeQ();
   if(progress>=1.0f){moving=false;const int* dst=poses[movePhase];if(stage==0||((int)lroundf(q[5])!=dst[5]))schedulePhase();else finishPhase();}}
 }
 if(mqtt.connected()&&now-lastStatus>=500){lastStatus=now;hb++;publishStatus();}delay(1);
}
```

### Plantilla de configuración (`red_config.h`, completar localmente)

```cpp
#pragma once
#define ARM_WIFI_SSID ""
#define ARM_WIFI_PASSWORD ""
#define ARM_MQTT_HOST ""
#define ARM_MQTT_PORT 1883
#define ARM_MQTT_USER ""
#define ARM_MQTT_PASSWORD ""

```

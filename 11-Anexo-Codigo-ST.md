# 11. Anexo: código fuente ST

Código fuente del PLC (IEC 61131-3, Texto Estructurado), tal como se importa en CODESYS. `GVL_Modbus` se genera desde el mapa de la página 3.

## E_Estado

```iecst
TYPE E_Estado :
(
    ST_INICIALIZAR      := 0,
    ST_LISTO            := 10,
    ST_TOMAR_TUBO       := 20,
    ST_LLEVAR_A_SOPORTE := 30,
    ST_ALINEAR_TUBO       := 40,
    ST_DOSIFICAR        := 50,
    ST_VERIFICAR        := 60,
    ST_CONFIRMAR_DOSIS          := 70,
    ST_LLEVAR_A_SALIDA         := 80,
    ST_COMPLETO         := 100,
    ST_FALLO            := 900,
    ST_PARO             := 910
) INT;
END_TYPE
```

## E_Accion

```iecst
// Codigo de accion que CODESYS escribe en Mb_Cmd_Accion. Secuencia: 1 -> 2 -> 5 (motor local) -> 4 -> 3
TYPE E_Accion :
(
    ACC_NINGUNA   := 0,
    ACC_FASE1     := 1,  // brazo: acercarse al tubo y cerrar la pinza
    ACC_FASE2     := 2,  // brazo: llevar el tubo bajo la jeringa (pinza igual)
    ACC_FASE3     := 3,  // brazo: llevar el tubo al segundo soporte y cambiar la pinza
    ACC_CONFIRMA  := 4,  // confirmacion de que termino la dosificacion; el brazo NO se mueve
    ACC_DOSIFICAR := 5   // motor de la jeringa: la ejecuta el ESP32 de proceso, no se envia al brazo
) UINT;
END_TYPE
```

## E_Resultado

```iecst
TYPE E_Resultado :
(
    RES_NINGUNO       := 0,
    RES_ACEPTADO      := 1,  // masa medida por el operador dentro de tolerancia
    RES_RECHAZADO     := 2,  // masa medida fuera de tolerancia
    RES_NO_VERIFICADO := 3,  // ciclo completo, dosis solo estimada (sin sensor de dosis)
    RES_ABORTADO      := 4   // ciclo interrumpido por fallo o paro
) INT;
END_TYPE
```

## ST_Registro

```iecst
TYPE ST_Registro :
STRUCT
    Ciclo         : UDINT;
    DosisSet_ml   : REAL;
    Carrera_mm    : REAL;
    DosisEst_ml   : REAL;
    MasaMed_g     : REAL;
    ErrorPct      : REAL;
    Resultado     : INT;
    Fallo         : INT;
    Duracion_s    : REAL;
    TFin_s        : REAL;
END_STRUCT
END_TYPE
```

## ST_Entradas

```iecst
// Vista unica de lo que "llega" del ESP32 de proceso (real via Modbus o simulado)
TYPE ST_Entradas :
STRUCT
    IR_Est      : BOOL;   // IR estandarte (1 = hay tubo)
    IR_Sop      : BOOL;   // IR soporte    (1 = hay tubo)
    Online      : BOOL;   // el ESP32 de proceso ve al brazo por MQTT
    Busy        : BOOL;
    Fault       : BOOL;
    Done        : BOOL;
    Broker      : BOOL;   // conexion al broker MQTT
    Hb_Brazo    : WORD;   // latido del brazo
    AcceptedCmd : WORD;
    FaultCode   : WORD;
    ETA_ds      : WORD;   // tiempo estimado restante [0.1 s]
    Hb_Esp      : WORD;   // latido del ESP32 de proceso
    RSSI        : WORD;
    DoneCmd     : WORD;
    Ready       : BOOL;   // brazo habilitado en local (ready del firmware del brazo)
    NextAction  : WORD;   // siguiente accion permitida por el brazo (1, 2, 4, 3 o 0)
END_STRUCT
END_TYPE
```

## GVL_Config

```iecst
// ============================================================
// PARAMETROS DE CONFIGURACION (editar aqui o desde la pestana Configuracion del HMI)
// ============================================================
VAR_GLOBAL
    // --- Modo ---
    Cfg_Sim                 : BOOL := FALSE;   // TRUE = ESP32 y brazo SIMULADOS dentro del PLC (sin hardware)
    Cfg_SimAutoIR           : BOOL := TRUE;    // en simulacion: el tubo "se mueve" solo segun las acciones
    // --- Sensores IR (el ESP32 ya entrega 1 = hay tubo; invertir aqui si hiciera falta) ---
    Cfg_UsaIREstandarte     : BOOL := FALSE;   // TRUE solo si se instala un IR en el estandarte
    Cfg_IR_Est_Inv          : BOOL := FALSE;
    Cfg_IR_Sop_Inv          : BOOL := FALSE;
    // --- Politicas ---
    Cfg_ConfirmaOperador    : BOOL := FALSE;   // exigir confirmacion manual de agarre/posicion
    Cfg_MasaManualObligatoria : BOOL := FALSE; // VERIFICAR espera a que el operador registre la masa
    Cfg_VigilarIRDosis      : BOOL := TRUE;    // fallo si el IR del soporte pierde el tubo durante la dosis
    // --- Tiempos ---
    Cfg_T_Comm              : TIME := T#3S;    // sin latido remoto durante este tiempo = comunicacion perdida
    Cfg_T_IR                : TIME := T#500MS; // estabilidad exigida a los IR
    Cfg_T_Init              : TIME := T#8S;    // limite de autochequeo antes de alarma
    Cfg_T_Aceptar           : TIME := T#3S;    // el brazo debe aceptar la orden en este tiempo
    Cfg_T_Accion            : TIME := T#60S;   // tiempo maximo de una accion del brazo
    Cfg_T_VerifIR           : TIME := T#8S;    // tiempo para ver el cambio esperado en un IR
    Cfg_T_PreMotor          : TIME := T#8S;    // espera con el tubo detectado antes de activar el motor
    Cfg_T_Asent             : TIME := T#4S;    // pausa tras cada orden de movimiento del brazo (el brazo da "hecho" al terminar de interpolar, no al asentarse)
    Cfg_T_Goteo             : TIME := T#5S;    // espera de goteo antes de verificar
    Cfg_T_Confirma          : TIME := T#60S;   // tiempo maximo para confirmacion del operador
    Cfg_ValidDs             : UINT := 150;     // validez de una orden en decimas de segundo (15 s)
    // --- Dosis ---
    Cfg_Dmin_ml             : REAL := 0.5;
    Cfg_Dmax_ml             : REAL := 5.0;
    Cfg_DInt_mm             : REAL := 12.0;    // diametro interior jeringa (valor de diseno, medir)
    Cfg_CarreraMax_mm       : REAL := 45.0;    // tope de carrera del embolo
    Cfg_CarreraMotor_mm     : REAL := 45.0;    // carrera del embolo en el barrido fijo del motor (valor de diseno, medir)
    Cfg_Densidad_gml        : REAL := 0.998;   // agua ~20 C
    Cfg_Tol_pct             : REAL := 5.0;     // tolerancia de dosis
    // --- Simulacion ---
    Cfg_SimT_Accion         : TIME := T#3S;    // duracion de cada accion simulada
END_VAR
```

## GVL_Persist

```iecst
// Datos que sobreviven a reinicios del runtime (calibracion de la regresion y contadores)
VAR_GLOBAL RETAIN
    Ciclo_Id        : UDINT := 0;
    Sesion_Cnt      : UINT  := 0;
    Cal_N           : INT   := 0;
    Cal_X           : ARRAY[1..30] OF REAL;   // carrera [mm]
    Cal_Y           : ARRAY[1..30] OF REAL;   // volumen entregado [mL]
END_VAR
```

## GVL_HMI

```iecst
// Variables que el operador escribe desde el HMI
VAR_GLOBAL
    Hmi_Inicio          : BOOL;           // pulsador INICIAR CICLO
    Hmi_Paro            : BOOL;           // PARO por operador (software, NO es paro de emergencia)
    Hmi_Reset           : BOOL;           // REARMAR / REINICIAR
    Hmi_ConfirmaAgarre  : BOOL;
    Hmi_ConfirmaPos     : BOOL;
    Hmi_RegistrarMasa   : BOOL;           // registrar masa medida con balanza externa
    Hmi_Dosis_ml        : REAL := 2.0;    // consigna de dosis
    Hmi_Masa_g          : REAL := 0.0;    // masa medida (balanza externa)
    Hmi_RegLimpiar      : BOOL;           // borrar muestras de calibracion
    // Botones de ajuste de los valores numericos (el HMI no usa teclado numerico)
    Hmi_DosisMas        : BOOL;
    Hmi_DosisMenos      : BOOL;
    Hmi_MasaMas1        : BOOL;
    Hmi_MasaMenos1      : BOOL;
    Hmi_MasaMas01       : BOOL;
    Hmi_MasaMenos01     : BOOL;
    // Simulacion (solo con Cfg_Sim = TRUE)
    Hmi_SimIR_Est       : BOOL := TRUE;   // tubo presente en estandarte
    Hmi_SimIR_Sop       : BOOL := FALSE;  // tubo presente en soporte
    Hmi_SimFalla        : BOOL;           // inyectar falla en el brazo simulado
    Hmi_SimComLoss      : BOOL;           // simular perdida de comunicacion
    Hmi_SimHabilitar    : BOOL;           // simular el rearme local del brazo (ARM WORK + AUTO ENABLE)
END_VAR
```

## GVL_Proceso

```iecst
// Estado interno del proceso (lo lee el HMI / gemelo digital)
VAR_GLOBAL
    eEstado         : E_Estado := ST_INICIALIZAR;
    sEstadoTxt      : STRING(30);
    eResultado      : E_Resultado := RES_NINGUNO;
    sResultadoTxt   : STRING(30);
    Sesion_Id       : WORD;
    Fallo_Cod       : INT;
    sFalloTxt       : STRING(80);
    sMsg            : STRING(90);
    Alarm_Word      : WORD;
    Uptime_s        : REAL;
    // --- ciclo en curso ---
    Dosis_Set_ml    : REAL;
    Carrera_mm      : REAL;
    DosisEst_ml     : REAL;
    MasaMed_g       : REAL;
    ErrorPct        : REAL;
    TCiclo_s        : REAL;
    Progreso_pct    : REAL;
    // --- comunicaciones y sensores ---
    Comm_ESP_OK     : BOOL;
    Comm_Brazo_OK   : BOOL;
    Comm_OK         : BOOL;
    IR_Est_Pres     : BOOL;   // tubo detectado de forma estable en estandarte
    IR_Est_Aus      : BOOL;
    IR_Sop_Pres     : BOOL;
    IR_Sop_Aus      : BOOL;
    Ent             : ST_Entradas;   // entradas reales (Modbus) o simuladas
    SimEnt          : ST_Entradas;   // salida del simulador interno
    // --- interfaz estados <-> comando ---
    Proc_Abortar    : BOOL;
    Proc_ResetPulso : BOOL;
    Proc_NuevoCiclo : BOOL;   // pulso: reinicia los IDs de orden al empezar un ciclo
    Cmd_Request     : BOOL;
    Cmd_Accion      : E_Accion;
    Cmd_Carrera_mm  : REAL;
    Cmd_Dosis_ml    : REAL;
    Cmd_Busy        : BOOL;
    Cmd_Done        : BOOL;
    Cmd_Error       : INT;
    // --- regresion lineal (IA): volumen[mL] = A * carrera[mm] + B ---
    Reg_A           : REAL;
    Reg_B           : REAL;
    Reg_R2          : REAL;
    Reg_RMSE        : REAL;
    Reg_N           : INT;
    Reg_Ajustado    : BOOL;
    // --- gemelo digital (animacion HMI) ---
    Twin_Pos        : INT;     // 0 home, 1 estandarte, 2 soporte
    Twin_PinzaAbierta : BOOL;
    Twin_TuboEnPinza  : BOOL;
    Twin_Embolo_pct   : REAL;
    Twin_PosHome      : BOOL;
    Twin_PosEst       : BOOL;
    Twin_PosSop       : BOOL;
    Twin_PosSal       : BOOL;   // brazo en el segundo soporte
    // --- lamparas del HMI ---
    Lamp_Habilitado   : BOOL;   // brazo habilitado en local
    Lamp_Motor        : BOOL;   // motor de la jeringa activo
    Lamp_Run          : BOOL;   // ciclo en movimiento
    Lamp_Listo        : BOOL;
    Lamp_Fallo        : BOOL;
    Lamp_Paro         : BOOL;
    // --- registro de eventos ---
    Evt             : ARRAY[0..7] OF STRING(90);
    Reg_Hist        : ARRAY[1..20] OF ST_Registro;
    Reg_HistIdx     : INT;
END_VAR
```

## FB_IRFilter

```iecst
// Filtro de estabilidad para un sensor IR: presente/ausente solo si la lectura se mantiene
FUNCTION_BLOCK FB_IRFilter
VAR_INPUT
    bRaw      : BOOL;
    bInvert   : BOOL;
    tEstable  : TIME := T#500MS;
END_VAR
VAR_OUTPUT
    bPresente : BOOL;   // TRUE estable
    bAusente  : BOOL;   // FALSE estable
END_VAR
VAR
    tonP : TON;
    tonA : TON;
    bEff : BOOL;
END_VAR
// ----- implementación -----
bEff := bRaw XOR bInvert;
tonP(IN := bEff,     PT := tEstable);
tonA(IN := NOT bEff, PT := tEstable);
bPresente := tonP.Q;
bAusente  := tonA.Q;
```

## FB_Vigilante

```iecst
// Vigilante de latido: bOK = el contador remoto cambio dentro de tTimeout
FUNCTION_BLOCK FB_Vigilante
VAR_INPUT
    wValor   : WORD;
    tTimeout : TIME := T#3S;
END_VAR
VAR_OUTPUT
    bOK      : BOOL;
END_VAR
VAR
    wPrev    : WORD;
    bInit    : BOOL;
    bSeen    : BOOL;
    bCambio  : BOOL;
    tonW     : TON;
END_VAR
// ----- implementación -----
IF NOT bInit THEN
    wPrev := wValor;
    bInit := TRUE;
END_IF
bCambio := (wValor <> wPrev);
IF bCambio THEN
    bSeen := TRUE;
END_IF
wPrev := wValor;
tonW(IN := NOT bCambio, PT := tTimeout);
bOK := bSeen AND NOT tonW.Q;
```

## FB_Regresion

```iecst
// REGRESION LINEAL por minimos cuadrados (funcion de IA/ML del proyecto)
//   volumen_entregado[mL] = A * carrera_embolo[mm] + B
// Con menos de 3 muestras se usa el modelo geometrico ideal: A = pi*d^2/4/1000, B = 0.
FUNCTION_BLOCK FB_Regresion
VAR_INPUT
    bAdd    : BOOL;     // flanco: agrega la muestra (rX, rY)
    bClear  : BOOL;     // flanco: borra todas las muestras
    rX      : REAL;     // carrera [mm]
    rY      : REAL;     // volumen medido [mL]
    rDInt   : REAL;     // diametro interior [mm] para el modelo ideal
END_VAR
VAR_OUTPUT
    rA        : REAL;
    rB        : REAL;
    rR2       : REAL;
    rRMSE     : REAL;
    nN        : INT;
    bAjustado : BOOL;   // TRUE = modelo ajustado con datos reales
END_VAR
VAR
    rtAdd : R_TRIG;
    rtClr : R_TRIG;
    i     : INT;
    n     : REAL;
    sx    : REAL;
    sy    : REAL;
    sxx   : REAL;
    sxy   : REAL;
    syy   : REAL;
    den   : REAL;
    ssTot : REAL;
    ssRes : REAL;
    e     : REAL;
END_VAR
// ----- implementación -----
rtClr(CLK := bClear);
rtAdd(CLK := bAdd);

IF rtClr.Q THEN
    Cal_N := 0;
END_IF

IF rtAdd.Q AND (rX > 0.0) AND (rY > 0.0) THEN
    IF Cal_N >= 30 THEN
        FOR i := 1 TO 29 DO
            Cal_X[i] := Cal_X[i + 1];
            Cal_Y[i] := Cal_Y[i + 1];
        END_FOR
        Cal_N := 29;
    END_IF
    Cal_N := Cal_N + 1;
    Cal_X[Cal_N] := rX;
    Cal_Y[Cal_N] := rY;
END_IF

nN := Cal_N;
// modelo ideal por defecto
rA := 3.14159265 * rDInt * rDInt / 4.0 / 1000.0;
rB := 0.0;
rR2 := 0.0;
rRMSE := 0.0;
bAjustado := FALSE;

IF Cal_N >= 3 THEN
    n := INT_TO_REAL(Cal_N);
    sx := 0.0; sy := 0.0; sxx := 0.0; sxy := 0.0; syy := 0.0;
    FOR i := 1 TO Cal_N DO
        sx  := sx  + Cal_X[i];
        sy  := sy  + Cal_Y[i];
        sxx := sxx + Cal_X[i] * Cal_X[i];
        sxy := sxy + Cal_X[i] * Cal_Y[i];
        syy := syy + Cal_Y[i] * Cal_Y[i];
    END_FOR
    den := n * sxx - sx * sx;
    IF ABS(den) > 0.000001 THEN
        rA := (n * sxy - sx * sy) / den;
        rB := (sy - rA * sx) / n;
        // calidad del ajuste
        ssTot := syy - sy * sy / n;
        ssRes := 0.0;
        FOR i := 1 TO Cal_N DO
            e := Cal_Y[i] - (rA * Cal_X[i] + rB);
            ssRes := ssRes + e * e;
        END_FOR
        IF ssTot > 0.000001 THEN
            rR2 := 1.0 - ssRes / ssTot;
        END_IF
        rRMSE := SQRT(ssRes / n);
        IF rA > 0.001 THEN
            bAjustado := TRUE;
        ELSE
            // pendiente absurda: descartar y volver al modelo ideal
            rA := 3.14159265 * rDInt * rDInt / 4.0 / 1000.0;
            rB := 0.0;
        END_IF
    END_IF
END_IF
```

## FUN_TxtFallo

```iecst
FUNCTION FUN_TxtFallo : STRING(80)
VAR_INPUT
    nCod : INT;
END_VAR
// ----- implementación -----
CASE nCod OF
    0:  FUN_TxtFallo := 'Sin fallo';
    1:  FUN_TxtFallo := 'Comunicacion perdida con ESP32 de proceso';
    2:  FUN_TxtFallo := 'Comunicacion perdida con el brazo';
    3:  FUN_TxtFallo := 'El brazo no acepto la orden a tiempo';
    4:  FUN_TxtFallo := 'Tiempo agotado esperando fin de accion del brazo';
    5:  FUN_TxtFallo := 'El brazo o el ESP32 reporto un fallo (ver codigo del brazo)';
    6:  FUN_TxtFallo := 'IR estandarte sigue viendo tubo (solo si se instala ese IR)';
    7:  FUN_TxtFallo := 'IR soporte no detecta el tubo: no se dosifica';
    8:  FUN_TxtFallo := 'Tubo perdido del soporte durante la dosificacion';
    9:  FUN_TxtFallo := 'IR soporte sigue viendo tubo: el tubo no salio de la jeringa';
    10: FUN_TxtFallo := 'IR estandarte no detecta el tubo devuelto';
    11: FUN_TxtFallo := 'Dosis o carrera invalida';
    12: FUN_TxtFallo := 'Sin confirmacion del operador a tiempo';
    13: FUN_TxtFallo := 'Respuesta del brazo inesperada (ID de orden distinto)';
    14: FUN_TxtFallo := 'Paro solicitado por el operador';
    20: FUN_TxtFallo := 'ESP32: orden de motor sin tubo en el IR';
    21: FUN_TxtFallo := 'ESP32: orden rechazada (brazo no habilitado, fuera de secuencia o sin estado)';
ELSE
    FUN_TxtFallo := 'Fallo desconocido';
END_CASE
```

## FUN_PushEvt

```iecst
// Inserta una linea al inicio del registro de eventos (anillo de 8)
FUNCTION FUN_PushEvt : BOOL
VAR_INPUT
    sTxt : STRING(90);
END_VAR
VAR
    i : INT;
END_VAR
// ----- implementación -----
FOR i := 7 TO 1 BY -1 DO
    Evt[i] := Evt[i - 1];
END_FOR
Evt[0] := sTxt;
FUN_PushEvt := TRUE;
```

## PLC_PRG

```iecst
// PROGRAMA PRINCIPAL - Control del banco de dosificacion (brazo + jeringa)
// Orden: desempaquetar Modbus -> ajustes HMI -> simulador -> entradas -> estados -> comando -> salidas -> gemelo -> registro -> empaquetar Modbus
PROGRAM PLC_PRG
VAR
END_VAR
// ----- implementación -----
PRG_MbIn();
PRG_HmiAjustes();
PRG_Sim();
PRG_ComIn();
PRG_Estados();
PRG_Comando();
PRG_ComOut();
PRG_Gemelo();
PRG_Registro();
PRG_MbOut();
```

## PRG_MbIn

```iecst
// GENERADO desde _build/modbus_map.py. Desempaqueta los bytes leidos por Modbus (FC02) en variables logicas.
// Banderas = bits del byte 0; cada palabra = 2 bytes consecutivos en little-endian.
PROGRAM PRG_MbIn
VAR
END_VAR
// ----- implementación -----
Mb_Reserva_DI0 := Mb_RdB0.0;
Mb_IR_Soporte := Mb_RdB0.1;
Mb_Brazo_Online := Mb_RdB0.2;
Mb_Brazo_Busy := Mb_RdB0.3;
Mb_Brazo_Fault := Mb_RdB0.4;
Mb_Brazo_Done := Mb_RdB0.5;
Mb_Broker_OK := Mb_RdB0.6;
Mb_Brazo_Ready := Mb_RdB0.7;
Mb_Brazo_Heartbeat := SHL(BYTE_TO_WORD(Mb_RdB2), 8) OR BYTE_TO_WORD(Mb_RdB1);
Mb_Brazo_AcceptedCmd := SHL(BYTE_TO_WORD(Mb_RdB4), 8) OR BYTE_TO_WORD(Mb_RdB3);
Mb_Brazo_FaultCode := SHL(BYTE_TO_WORD(Mb_RdB6), 8) OR BYTE_TO_WORD(Mb_RdB5);
Mb_Brazo_ETA_ds := SHL(BYTE_TO_WORD(Mb_RdB8), 8) OR BYTE_TO_WORD(Mb_RdB7);
Mb_Esp_Heartbeat := SHL(BYTE_TO_WORD(Mb_RdB10), 8) OR BYTE_TO_WORD(Mb_RdB9);
Mb_Esp_RSSI := SHL(BYTE_TO_WORD(Mb_RdB12), 8) OR BYTE_TO_WORD(Mb_RdB11);
Mb_Brazo_DoneCmd := SHL(BYTE_TO_WORD(Mb_RdB14), 8) OR BYTE_TO_WORD(Mb_RdB13);
Mb_Brazo_NextAction := SHL(BYTE_TO_WORD(Mb_RdB16), 8) OR BYTE_TO_WORD(Mb_RdB15);
```

## PRG_MbOut

```iecst
// GENERADO desde _build/modbus_map.py. Empaqueta las variables logicas en los bytes que se escriben por Modbus (FC15).
PROGRAM PRG_MbOut
VAR
END_VAR
// ----- implementación -----
Mb_WrB0.0 := Mb_Cmd_Nuevo;
Mb_WrB0.1 := Mb_Cmd_Abort;
Mb_WrB0.2 := Mb_Cmd_Reset;
Mb_WrB0.3 := Mb_PLC_Run;
Mb_WrB0.4 := Mb_Paro_Activo;
Mb_WrB0.5 := Mb_Reserva_C5;
Mb_WrB0.6 := Mb_Reserva_C6;
Mb_WrB0.7 := Mb_Reserva_C7;
Mb_WrB1 := WORD_TO_BYTE(Mb_Cmd_Id AND 16#00FF);
Mb_WrB2 := WORD_TO_BYTE(SHR(Mb_Cmd_Id, 8));
Mb_WrB3 := WORD_TO_BYTE(Mb_Cmd_Accion AND 16#00FF);
Mb_WrB4 := WORD_TO_BYTE(SHR(Mb_Cmd_Accion, 8));
Mb_WrB5 := WORD_TO_BYTE(Mb_Cmd_CicloId AND 16#00FF);
Mb_WrB6 := WORD_TO_BYTE(SHR(Mb_Cmd_CicloId, 8));
Mb_WrB7 := WORD_TO_BYTE(Mb_Cmd_ValidDs AND 16#00FF);
Mb_WrB8 := WORD_TO_BYTE(SHR(Mb_Cmd_ValidDs, 8));
Mb_WrB9 := WORD_TO_BYTE(Mb_Cmd_Carrera_x10 AND 16#00FF);
Mb_WrB10 := WORD_TO_BYTE(SHR(Mb_Cmd_Carrera_x10, 8));
Mb_WrB11 := WORD_TO_BYTE(Mb_Cmd_Dosis_x10 AND 16#00FF);
Mb_WrB12 := WORD_TO_BYTE(SHR(Mb_Cmd_Dosis_x10, 8));
Mb_WrB13 := WORD_TO_BYTE(Mb_PLC_Heartbeat AND 16#00FF);
Mb_WrB14 := WORD_TO_BYTE(SHR(Mb_PLC_Heartbeat, 8));
Mb_WrB15 := WORD_TO_BYTE(Mb_PLC_Estado AND 16#00FF);
Mb_WrB16 := WORD_TO_BYTE(SHR(Mb_PLC_Estado, 8));
Mb_WrB17 := WORD_TO_BYTE(Mb_PLC_Alarmas AND 16#00FF);
Mb_WrB18 := WORD_TO_BYTE(SHR(Mb_PLC_Alarmas, 8));
Mb_WrB19 := WORD_TO_BYTE(Mb_PLC_Resultado AND 16#00FF);
Mb_WrB20 := WORD_TO_BYTE(SHR(Mb_PLC_Resultado, 8));
Mb_WrB21 := WORD_TO_BYTE(Mb_PLC_DosisEst_x10 AND 16#00FF);
Mb_WrB22 := WORD_TO_BYTE(SHR(Mb_PLC_DosisEst_x10, 8));
Mb_WrB23 := WORD_TO_BYTE(Mb_PLC_Sesion AND 16#00FF);
Mb_WrB24 := WORD_TO_BYTE(SHR(Mb_PLC_Sesion, 8));
```

## PRG_HmiAjustes

```iecst
// Ajuste de consigna de dosis y masa medida con botones del HMI (+/-)
PROGRAM PRG_HmiAjustes
VAR
    rtDMas   : R_TRIG;
    rtDMenos : R_TRIG;
    rtM1Mas  : R_TRIG;
    rtM1Menos: R_TRIG;
    rtM01Mas : R_TRIG;
    rtM01Menos : R_TRIG;
END_VAR
// ----- implementación -----
rtDMas(CLK := Hmi_DosisMas);
rtDMenos(CLK := Hmi_DosisMenos);
rtM1Mas(CLK := Hmi_MasaMas1);
rtM1Menos(CLK := Hmi_MasaMenos1);
rtM01Mas(CLK := Hmi_MasaMas01);
rtM01Menos(CLK := Hmi_MasaMenos01);

IF rtDMas.Q THEN
    Hmi_Dosis_ml := Hmi_Dosis_ml + 0.5;
END_IF
IF rtDMenos.Q THEN
    Hmi_Dosis_ml := Hmi_Dosis_ml - 0.5;
END_IF
Hmi_Dosis_ml := LIMIT(Cfg_Dmin_ml, Hmi_Dosis_ml, Cfg_Dmax_ml);

IF rtM1Mas.Q THEN
    Hmi_Masa_g := Hmi_Masa_g + 1.0;
END_IF
IF rtM1Menos.Q THEN
    Hmi_Masa_g := Hmi_Masa_g - 1.0;
END_IF
IF rtM01Mas.Q THEN
    Hmi_Masa_g := Hmi_Masa_g + 0.1;
END_IF
IF rtM01Menos.Q THEN
    Hmi_Masa_g := Hmi_Masa_g - 0.1;
END_IF
Hmi_Masa_g := LIMIT(0.0, Hmi_Masa_g, 50.0);
```

## PRG_Sim

```iecst
// SIMULADOR del ESP32 de proceso + brazo (solo si Cfg_Sim = TRUE).
// Genera las mismas senales que llegarian por Modbus, incluida la logica ready / next_action del brazo
// (secuencia 1 -> 2 -> 4 -> 3; la accion 5 es el motor local), para probar sin hardware.
PROGRAM PRG_Sim
VAR
    tHb     : TON;
    tAct    : TON;
    rtNuevo : R_TRIG;
    rtAbort : R_TRIG;
    rtHab   : R_TRIG;
    rtRst   : R_TRIG;
    bRun    : BOOL;
    bReady  : BOOL := TRUE;
    bRej    : BOOL;
    nNext   : WORD := 1;
    nId     : WORD;
    nAcc    : WORD;
    udRest  : UDINT;
END_VAR
// ----- implementación -----
IF NOT Cfg_Sim THEN
    tAct(IN := FALSE);
    bRun := FALSE;
    RETURN;
END_IF

// latidos y enlaces
IF NOT Hmi_SimComLoss THEN
    tHb(IN := TRUE, PT := T#500MS);
    IF tHb.Q THEN
        tHb(IN := FALSE);
        SimEnt.Hb_Esp := SimEnt.Hb_Esp + 1;
        SimEnt.Hb_Brazo := SimEnt.Hb_Brazo + 1;
    END_IF
END_IF
SimEnt.Online := NOT Hmi_SimComLoss;
SimEnt.Broker := NOT Hmi_SimComLoss;
SimEnt.RSSI := 60;

// rearme local simulado del brazo (ARM WORK + AUTO ENABLE)
rtHab(CLK := Hmi_SimHabilitar);
rtRst(CLK := Mb_Cmd_Reset);
IF rtHab.Q THEN
    bReady := TRUE;
    nNext := 1;
    bRej := FALSE;
END_IF
IF rtRst.Q THEN
    bRej := FALSE;
END_IF
SimEnt.Ready := bReady;
SimEnt.NextAction := nNext;

// sensores y fallas (solo hay IR en el soporte)
SimEnt.IR_Est := FALSE;
SimEnt.IR_Sop := Hmi_SimIR_Sop;
SimEnt.Fault := Hmi_SimFalla OR bRej;
IF Hmi_SimFalla THEN
    SimEnt.FaultCode := 77;
ELSIF bRej THEN
    SimEnt.FaultCode := 21;
ELSE
    SimEnt.FaultCode := 0;
END_IF

// parada: como el brazo real, tras un abort hay que rearmar en local
rtAbort(CLK := Mb_Cmd_Abort);
IF rtAbort.Q THEN
    bRun := FALSE;
    tAct(IN := FALSE);
    SimEnt.Busy := FALSE;
    bReady := FALSE;
END_IF

// aceptacion de ordenes (flanco del strobe): el brazo solo acepta la accion esperada
rtNuevo(CLK := Mb_Cmd_Nuevo);
IF rtNuevo.Q AND NOT bRun AND NOT Mb_Cmd_Abort AND NOT Hmi_SimComLoss AND NOT Hmi_SimFalla THEN
    nId := Mb_Cmd_Id;
    nAcc := Mb_Cmd_Accion;
    IF (nAcc = 5) OR (bReady AND (nAcc = nNext)) THEN
        bRej := FALSE;
        SimEnt.AcceptedCmd := nId;
        IF nAcc = 4 THEN
            SimEnt.DoneCmd := nId;      // confirmacion: no mueve el brazo
            nNext := 3;
        ELSE
            SimEnt.Busy := TRUE;
            bRun := TRUE;
        END_IF
    ELSE
        bRej := TRUE;                   // fuera de secuencia o brazo no habilitado
    END_IF
END_IF

// ejecucion simulada
IF bRun THEN
    tAct(IN := TRUE, PT := Cfg_SimT_Accion);
    udRest := TIME_TO_UDINT(Cfg_SimT_Accion) - TIME_TO_UDINT(tAct.ET);
    SimEnt.ETA_ds := UDINT_TO_WORD(udRest / 100);
    IF tAct.Q THEN
        tAct(IN := FALSE);
        bRun := FALSE;
        SimEnt.Busy := FALSE;
        SimEnt.DoneCmd := nId;
        SimEnt.ETA_ds := 0;
        CASE nAcc OF
            1: nNext := 2;
            2: nNext := 4;
               IF Cfg_SimAutoIR THEN
                   Hmi_SimIR_Sop := TRUE;    // el brazo deja el tubo bajo la jeringa
               END_IF
            3: nNext := 0;
               bReady := FALSE;              // fin del ciclo: rearme local necesario
               IF Cfg_SimAutoIR THEN
                   Hmi_SimIR_Sop := FALSE;   // el tubo sale hacia el segundo soporte
               END_IF
        END_CASE
    END_IF
END_IF
```

## PRG_ComIn

```iecst
// Entrada de comunicaciones: toma los datos del ESP32 (Modbus) o del simulador y vigila los latidos
PROGRAM PRG_ComIn
VAR
    fVigEsp   : FB_Vigilante;
    fVigBrazo : FB_Vigilante;
END_VAR
// ----- implementación -----
IF Cfg_Sim THEN
    Ent := SimEnt;
ELSE
    Ent.IR_Est      := FALSE;   // no hay sensor en el estandarte
    Ent.IR_Sop      := Mb_IR_Soporte;
    Ent.Online      := Mb_Brazo_Online;
    Ent.Busy        := Mb_Brazo_Busy;
    Ent.Fault       := Mb_Brazo_Fault;
    Ent.Done        := Mb_Brazo_Done;
    Ent.Broker      := Mb_Broker_OK;
    Ent.Hb_Brazo    := Mb_Brazo_Heartbeat;
    Ent.AcceptedCmd := Mb_Brazo_AcceptedCmd;
    Ent.FaultCode   := Mb_Brazo_FaultCode;
    Ent.ETA_ds      := Mb_Brazo_ETA_ds;
    Ent.Hb_Esp      := Mb_Esp_Heartbeat;
    Ent.RSSI        := Mb_Esp_RSSI;
    Ent.DoneCmd     := Mb_Brazo_DoneCmd;
    Ent.Ready       := Mb_Brazo_Ready;
    Ent.NextAction  := Mb_Brazo_NextAction;
END_IF

fVigEsp(wValor := Ent.Hb_Esp, tTimeout := Cfg_T_Comm);
fVigBrazo(wValor := Ent.Hb_Brazo, tTimeout := Cfg_T_Comm);

Comm_ESP_OK   := fVigEsp.bOK;
Comm_Brazo_OK := fVigBrazo.bOK AND Ent.Online AND Ent.Broker;
Comm_OK       := Comm_ESP_OK AND Comm_Brazo_OK;

Uptime_s := UDINT_TO_REAL(TIME_TO_UDINT(TIME())) / 1000.0;
```

## PRG_Estados

```iecst
// MAQUINA DE ESTADOS DEL CICLO (IEC 61131-3, ST) - ver estados_control_plc.md
//  0 INICIALIZAR   10 LISTO            20 TOMAR_TUBO (brazo fase 1)   30 LLEVAR_A_SOPORTE (brazo fase 2)
// 40 ALINEAR_TUBO  50 DOSIFICAR (motor)  60 VERIFICAR (goteo)           70 CONFIRMAR_DOSIS (accion 4, sin movimiento)
// 80 LLEVAR_A_SALIDA (brazo fase 3)  100 COMPLETO  900 FALLO  910 PARO
// Secuencia de ordenes: 1 -> 2 -> 5 (motor local) -> 4 -> 3. El PLC manda; el brazo solo valida con next_action.
// Reglas: una orden por estado, confirmacion por IR/orden del brazo, sin avance automatico tras un fallo.
PROGRAM PRG_Estados
VAR
    ePrev     : E_Estado := ST_INICIALIZAR;
    bEntrada  : BOOL;
    bIssued   : BOOL;
    bConfOK   : BOOL;
    bMasaOK   : BOOL;
    bAddPulse : BOOL;
    bMov      : BOOL;
    rVolMed   : REAL;
    rCarrera  : REAL;
    tIniCiclo : REAL;
    sMotivo   : STRING(80);
    tInit     : TON;
    tVerif    : TON;
    tPreMotor : TON;
    bRdyPrev  : BOOL;
    tGoteo    : TON;
    rtInicio  : R_TRIG;
    rtParo    : R_TRIG;
    rtReset   : R_TRIG;
    rtConfAg  : R_TRIG;
    rtConfPos : R_TRIG;
    rtMasa    : R_TRIG;
    fIRe      : FB_IRFilter;
    fIRs      : FB_IRFilter;
    fReg      : FB_Regresion;
END_VAR
// ----- implementación -----
// ---------------- 1) Entradas filtradas ----------------
fIRe(bRaw := Ent.IR_Est, bInvert := Cfg_IR_Est_Inv, tEstable := Cfg_T_IR);
fIRs(bRaw := Ent.IR_Sop, bInvert := Cfg_IR_Sop_Inv, tEstable := Cfg_T_IR);
IR_Est_Pres := fIRe.bPresente;
IR_Est_Aus  := fIRe.bAusente;
IR_Sop_Pres := fIRs.bPresente;
IR_Sop_Aus  := fIRs.bAusente;

rtInicio(CLK := Hmi_Inicio);
rtParo(CLK := Hmi_Paro);
rtReset(CLK := Hmi_Reset);
rtConfAg(CLK := Hmi_ConfirmaAgarre);
rtConfPos(CLK := Hmi_ConfirmaPos);
rtMasa(CLK := Hmi_RegistrarMasa);

Cmd_Request := FALSE;
Proc_ResetPulso := FALSE;

// ---------------- 2) Masa medida por el operador (balanza externa) -> verificacion + regresion ----------------
IF rtMasa.Q THEN
    IF ((eEstado = ST_VERIFICAR) OR (eEstado = ST_CONFIRMAR_DOSIS) OR (eEstado = ST_LLEVAR_A_SALIDA) OR (eEstado = ST_COMPLETO))
       AND (Hmi_Masa_g > 0.0) AND (Dosis_Set_ml > 0.0) THEN
        MasaMed_g := Hmi_Masa_g;
        rVolMed   := MasaMed_g / Cfg_Densidad_gml;
        ErrorPct  := (rVolMed - Dosis_Set_ml) / Dosis_Set_ml * 100.0;
        IF ABS(ErrorPct) <= Cfg_Tol_pct THEN
            eResultado := RES_ACEPTADO;
        ELSE
            eResultado := RES_RECHAZADO;
        END_IF
        bMasaOK := TRUE;
        bAddPulse := TRUE;     // la muestra (carrera, volumen) alimenta la regresion
    END_IF
END_IF
fReg(bAdd := bAddPulse, bClear := Hmi_RegLimpiar, rX := Carrera_mm, rY := rVolMed, rDInt := Cfg_DInt_mm);
bAddPulse := FALSE;
Reg_A := fReg.rA;
Reg_B := fReg.rB;
Reg_R2 := fReg.rR2;
Reg_RMSE := fReg.rRMSE;
Reg_N := fReg.nN;
Reg_Ajustado := fReg.bAjustado;

// ---------------- 3) Paro del operador (HMI). NO sustituye un paro de emergencia fisico ----------------
IF rtParo.Q AND (eEstado <> ST_PARO) THEN
    Fallo_Cod := 14;
    eEstado := ST_PARO;
END_IF

// ---------------- 4) Supervision durante movimiento ----------------
bMov := (eEstado = ST_TOMAR_TUBO) OR (eEstado = ST_LLEVAR_A_SOPORTE) OR (eEstado = ST_ALINEAR_TUBO)
     OR (eEstado = ST_DOSIFICAR) OR (eEstado = ST_CONFIRMAR_DOSIS) OR (eEstado = ST_LLEVAR_A_SALIDA);
IF bMov THEN
    IF NOT Comm_ESP_OK THEN
        Fallo_Cod := 1;
        eEstado := ST_FALLO;
    ELSIF NOT Comm_Brazo_OK THEN
        Fallo_Cod := 2;
        eEstado := ST_FALLO;
    ELSIF Cmd_Error <> 0 THEN
        Fallo_Cod := Cmd_Error;
        eEstado := ST_FALLO;
    ELSIF Ent.Fault THEN
        Fallo_Cod := 5;
        eEstado := ST_FALLO;
    END_IF
END_IF

bEntrada := (eEstado <> ePrev);
ePrev := eEstado;

// ---------------- 5) Estados ----------------
CASE eEstado OF

ST_INICIALIZAR:
    IF bEntrada THEN
        tInit(IN := FALSE);
        bIssued := FALSE;
        Cmd_Request := FALSE;
        Cmd_Error := 0;
        Cmd_Done := FALSE;
        Fallo_Cod := 0;
        sFalloTxt := '';
        Progreso_pct := 0.0;
        sMsg := 'Autochequeo: verificando comunicaciones y diagnostico';
    END_IF
    tInit(IN := TRUE, PT := Cfg_T_Init);
    IF Comm_OK AND NOT Ent.Fault AND NOT Ent.Busy AND (tInit.ET >= T#1S) THEN
        tInit(IN := FALSE);
        eEstado := ST_LISTO;
    ELSIF tInit.Q THEN
        sMsg := 'ALARMA: autochequeo sin exito (comunicaciones o diagnostico del brazo)';
    END_IF

ST_LISTO:
    IF bEntrada THEN
        Progreso_pct := 0.0;
        bRdyPrev := NOT (Ent.Ready AND (Ent.NextAction = 1));   // fuerza el mensaje inicial
    END_IF
    IF (Ent.Ready AND (Ent.NextAction = 1)) <> bRdyPrev THEN
        bRdyPrev := Ent.Ready AND (Ent.NextAction = 1);
        IF bRdyPrev THEN
            sMsg := 'LISTO: ajuste la dosis y pulse INICIAR CICLO';
        ELSE
            sMsg := 'Brazo NO habilitado: ARM WORK + AUTO ENABLE en su consola';
        END_IF
    END_IF
    IF rtInicio.Q THEN
        sMotivo := '';
        rCarrera := Cfg_CarreraMotor_mm;   // el motor hace un barrido fijo (180 a 0 grados y regreso)
        IF NOT Comm_OK THEN
            sMotivo := 'sin comunicacion';
        ELSIF Ent.Fault OR Ent.Busy THEN
            sMotivo := 'brazo ocupado o con fallo';
        ELSIF NOT Ent.Ready THEN
            sMotivo := 'brazo no habilitado (ARM WORK + AUTO ENABLE)';
        ELSIF Ent.NextAction <> 1 THEN
            sMotivo := 'el brazo no esta en la fase 1';
        ELSIF (Hmi_Dosis_ml < Cfg_Dmin_ml) OR (Hmi_Dosis_ml > Cfg_Dmax_ml) THEN
            sMotivo := 'dosis fuera de rango';
        ELSIF (rCarrera <= 0.0) OR (rCarrera > Cfg_CarreraMax_mm) THEN
            sMotivo := 'carrera calculada fuera de limites';
        ELSIF Cfg_UsaIREstandarte AND NOT IR_Est_Pres THEN
            sMotivo := 'IR estandarte no detecta tubo';
        ELSIF NOT IR_Sop_Aus THEN
            sMotivo := 'IR soporte ocupado';
        END_IF
        IF sMotivo = '' THEN
            Ciclo_Id := Ciclo_Id + 1;
            Proc_NuevoCiclo := TRUE;
            Dosis_Set_ml := Hmi_Dosis_ml;
            Carrera_mm := rCarrera;
            Cmd_Carrera_mm := rCarrera;
            Cmd_Dosis_ml := Hmi_Dosis_ml;
            DosisEst_ml := 0.0;
            MasaMed_g := 0.0;
            ErrorPct := 0.0;
            eResultado := RES_NINGUNO;
            bMasaOK := FALSE;
            tIniCiclo := Uptime_s;
            TCiclo_s := 0.0;
            eEstado := ST_TOMAR_TUBO;
        ELSE
            sMsg := CONCAT('Inicio rechazado: ', sMotivo);
        END_IF
    END_IF

ST_TOMAR_TUBO:
    IF bEntrada THEN
        bIssued := FALSE;
        bConfOK := NOT Cfg_ConfirmaOperador;
        tVerif(IN := FALSE);
        sMsg := 'Fase 1: acercando el brazo al tubo y cerrando la pinza';
        Progreso_pct := 12.0;
    END_IF
    IF rtConfAg.Q THEN
        bConfOK := TRUE;
    END_IF
    IF NOT bIssued THEN
        Cmd_Accion := ACC_FASE1;
        Cmd_Done := FALSE;
        Cmd_Request := TRUE;
        bIssued := TRUE;
    ELSIF Cmd_Done THEN
        sMsg := 'Fase 1 terminada: el agarre no se mide (confirme visualmente)';
        tVerif(IN := TRUE, PT := SEL(Cfg_ConfirmaOperador, Cfg_T_VerifIR, Cfg_T_Confirma));
        IF (IR_Est_Aus OR NOT Cfg_UsaIREstandarte) AND bConfOK THEN
            tVerif(IN := FALSE);
            eEstado := ST_LLEVAR_A_SOPORTE;
        ELSIF tVerif.Q THEN
            tVerif(IN := FALSE);
            IF bConfOK THEN
                Fallo_Cod := 6;
            ELSE
                Fallo_Cod := 12;
            END_IF
            eEstado := ST_FALLO;
        END_IF
    END_IF

ST_LLEVAR_A_SOPORTE:
    IF bEntrada THEN
        bIssued := FALSE;
        bConfOK := NOT Cfg_ConfirmaOperador;
        tVerif(IN := FALSE);
        sMsg := 'Fase 2: llevando el tubo bajo la jeringa';
        Progreso_pct := 25.0;
    END_IF
    IF rtConfPos.Q THEN
        bConfOK := TRUE;
    END_IF
    IF NOT bIssued THEN
        Cmd_Accion := ACC_FASE2;
        Cmd_Done := FALSE;
        Cmd_Request := TRUE;
        bIssued := TRUE;
    ELSIF Cmd_Done THEN
        sMsg := 'Fase 2 terminada: confirme la alineacion bajo la aguja';
        tVerif(IN := Cfg_ConfirmaOperador, PT := Cfg_T_Confirma);
        IF bConfOK THEN
            tVerif(IN := FALSE);
            eEstado := ST_ALINEAR_TUBO;
        ELSIF tVerif.Q THEN
            tVerif(IN := FALSE);
            Fallo_Cod := 12;
            eEstado := ST_FALLO;
        END_IF
    END_IF

ST_ALINEAR_TUBO:
    // No se envia ninguna orden: el brazo sostiene el tubo; el IR (pin 22) debe verlo bajo la jeringa
    IF bEntrada THEN
        tVerif(IN := FALSE);
        sMsg := 'Verificando: el IR del soporte debe detectar el tubo bajo la jeringa';
        Progreso_pct := 38.0;
    END_IF
    tVerif(IN := TRUE, PT := Cfg_T_VerifIR);
    IF IR_Sop_Pres THEN
        tVerif(IN := FALSE);
        eEstado := ST_DOSIFICAR;
    ELSIF tVerif.Q THEN
        tVerif(IN := FALSE);
        Fallo_Cod := 7;
        eEstado := ST_FALLO;
    END_IF

ST_DOSIFICAR:
    IF bEntrada THEN
        bIssued := FALSE;
        tPreMotor(IN := FALSE);
        sMsg := 'Tubo alineado: esperando antes de activar el motor';
        Progreso_pct := 55.0;
    END_IF
    IF NOT bIssued THEN
        // ENCLAVAMIENTO (RF-03): solo se empuja el embolo con tubo en el soporte, comunicacion y brazo sanos
        IF NOT IR_Sop_Pres THEN
            Fallo_Cod := 7;
            eEstado := ST_FALLO;
        ELSIF (Carrera_mm <= 0.0) OR (Carrera_mm > Cfg_CarreraMax_mm) THEN
            Fallo_Cod := 11;
            eEstado := ST_FALLO;
        ELSIF NOT Comm_OK OR Ent.Fault THEN
            Fallo_Cod := 2;
            eEstado := ST_FALLO;
        ELSE
            // el IR (pin 22) detecta el tubo: se espera Cfg_T_PreMotor (3 s) y se activa el motor
            tPreMotor(IN := TRUE, PT := Cfg_T_PreMotor);
            IF tPreMotor.Q THEN
                tPreMotor(IN := FALSE);
                Cmd_Accion := ACC_DOSIFICAR;
                Cmd_Carrera_mm := Carrera_mm;
                Cmd_Dosis_ml := Dosis_Set_ml;
                Cmd_Done := FALSE;
                Cmd_Request := TRUE;
                bIssued := TRUE;
                sMsg := 'Dosificando: el motor oprime la jeringa';
            END_IF
        END_IF
    ELSIF Cmd_Done THEN
        DosisEst_ml := Reg_A * Carrera_mm + Reg_B;
        IF DosisEst_ml < 0.0 THEN
            DosisEst_ml := 0.0;
        END_IF
        eResultado := RES_NO_VERIFICADO;      // dosis ESTIMADA por el modelo, no medida
        eEstado := ST_VERIFICAR;
    ELSE
        IF Cfg_VigilarIRDosis AND IR_Sop_Aus THEN
            Fallo_Cod := 8;
            eEstado := ST_FALLO;
        END_IF
    END_IF

ST_VERIFICAR:
    IF bEntrada THEN
        tGoteo(IN := FALSE);
        sMsg := 'Esperando goteo y estabilidad';
        Progreso_pct := 70.0;
    END_IF
    tGoteo(IN := TRUE, PT := Cfg_T_Goteo);
    IF tGoteo.Q THEN
        IF Cfg_MasaManualObligatoria AND NOT bMasaOK THEN
            sMsg := 'Registre la masa medida (balanza) y pulse REGISTRAR MASA';
        ELSE
            tGoteo(IN := FALSE);
            eEstado := ST_CONFIRMAR_DOSIS;
        END_IF
    END_IF

ST_CONFIRMAR_DOSIS:
    // Accion 4: confirmacion de proceso al brazo (no mueve el brazo ni mide volumen); habilita su fase 3
    IF bEntrada THEN
        bIssued := FALSE;
        sMsg := 'Confirmando al brazo que termino la dosificacion (sin movimiento)';
        Progreso_pct := 82.0;
    END_IF
    IF NOT bIssued THEN
        Cmd_Accion := ACC_CONFIRMA;
        Cmd_Done := FALSE;
        Cmd_Request := TRUE;
        bIssued := TRUE;
    ELSIF Cmd_Done THEN
        eEstado := ST_LLEVAR_A_SALIDA;
    END_IF

ST_LLEVAR_A_SALIDA:
    IF bEntrada THEN
        bIssued := FALSE;
        tVerif(IN := FALSE);
        sMsg := 'Fase 3: llevando el tubo al segundo soporte y cambiando la pinza';
        Progreso_pct := 92.0;
    END_IF
    IF NOT bIssued THEN
        Cmd_Accion := ACC_FASE3;
        Cmd_Done := FALSE;
        Cmd_Request := TRUE;
        bIssued := TRUE;
    ELSIF Cmd_Done THEN
        sMsg := 'Verificando: el IR del soporte debe quedar libre (el tubo salio de la jeringa)';
        tVerif(IN := TRUE, PT := Cfg_T_VerifIR);
        IF IR_Sop_Aus THEN
            tVerif(IN := FALSE);
            eEstado := ST_COMPLETO;
        ELSIF tVerif.Q THEN
            tVerif(IN := FALSE);
            Fallo_Cod := 9;
            eEstado := ST_FALLO;
        END_IF
    END_IF

ST_COMPLETO:
    IF bEntrada THEN
        Progreso_pct := 100.0;
        sMsg := 'CICLO COMPLETO. Compruebe fisicamente la liberacion y rehabilite el brazo';
    END_IF
    IF rtReset.Q THEN
        eEstado := ST_LISTO;
    END_IF

ST_FALLO:
    IF bEntrada THEN
        sFalloTxt := FUN_TxtFallo(Fallo_Cod);
        sMsg := CONCAT('FALLO: ', sFalloTxt);
        eResultado := RES_ABORTADO;
    END_IF
    IF rtReset.Q THEN
        Proc_ResetPulso := TRUE;
        eEstado := ST_INICIALIZAR;
    END_IF

ST_PARO:
    IF bEntrada THEN
        sFalloTxt := FUN_TxtFallo(14);
        sMsg := 'PARO: ciclo detenido. Revise y pulse REARMAR';
        IF (eResultado = RES_NINGUNO) OR (eResultado = RES_NO_VERIFICADO) THEN
            eResultado := RES_ABORTADO;
        END_IF
    END_IF
    IF rtReset.Q THEN
        Proc_ResetPulso := TRUE;
        eEstado := ST_INICIALIZAR;
    END_IF

END_CASE

// ---------------- 6) Salidas derivadas ----------------
Proc_Abortar := (eEstado = ST_FALLO) OR (eEstado = ST_PARO);
IF bMov THEN
    TCiclo_s := Uptime_s - tIniCiclo;
END_IF

CASE eEstado OF
    ST_INICIALIZAR:      sEstadoTxt := 'INICIALIZAR';
    ST_LISTO:            sEstadoTxt := 'LISTO';
    ST_TOMAR_TUBO:       sEstadoTxt := 'TOMAR TUBO';
    ST_LLEVAR_A_SOPORTE: sEstadoTxt := 'LLEVAR A SOPORTE';
    ST_ALINEAR_TUBO:       sEstadoTxt := 'ALINEAR TUBO';
    ST_DOSIFICAR:        sEstadoTxt := 'DOSIFICAR';
    ST_VERIFICAR:        sEstadoTxt := 'VERIFICAR';
    ST_CONFIRMAR_DOSIS:    sEstadoTxt := 'CONFIRMAR DOSIS';
    ST_LLEVAR_A_SALIDA:    sEstadoTxt := 'LLEVAR A SALIDA';
    ST_COMPLETO:         sEstadoTxt := 'COMPLETO';
    ST_FALLO:            sEstadoTxt := 'FALLO';
    ST_PARO:             sEstadoTxt := 'PARO';
END_CASE

CASE eResultado OF
    RES_NINGUNO:        sResultadoTxt := '-';
    RES_ACEPTADO:       sResultadoTxt := 'ACEPTADO (medido)';
    RES_RECHAZADO:      sResultadoTxt := 'RECHAZADO (medido)';
    RES_NO_VERIFICADO:  sResultadoTxt := 'NO VERIFICADO (estimado)';
    RES_ABORTADO:       sResultadoTxt := 'ABORTADO';
END_CASE
```

## PRG_Comando

```iecst
// Handshake de ordenes hacia el brazo (via ESP32 de proceso: Modbus -> MQTT)
//   1) escribe los registros de la orden (ID unico, accion, ciclo, validez, carrera, dosis)
//   2) espera 400 ms para que lleguen antes que el strobe
//   3) sube Mb_Cmd_Nuevo y espera que el brazo devuelva AcceptedCmd = ID   ("aceptada" NO es "ejecutada")
//   4) baja el strobe y espera DoneCmd = ID con Busy = 0 (fin de accion informado por el brazo)
//   5) tiempos de espera vencidos o fallo del brazo -> Cmd_Error (el PLC pasa a FALLO)
PROGRAM PRG_Comando
VAR
    nEst   : INT := 0;       // 0 libre, 10 preparando, 20 espera aceptacion, 30 espera fin
    nCmdId : WORD := 0;
    tPrep  : TON;
    tAcc   : TON;
    tAct   : TON;
    tAsent : TON;
END_VAR
// ----- implementación -----
// nuevo ciclo: los IDs vuelven a empezar (el brazo reinicia su ultimo ID al habilitarse en local)
IF Proc_NuevoCiclo THEN
    nCmdId := 0;
    Proc_NuevoCiclo := FALSE;
END_IF

// Parada: cancela cualquier orden en curso y avisa al brazo
IF Proc_Abortar THEN
    nEst := 0;
    tPrep(IN := FALSE);
    tAcc(IN := FALSE);
    tAct(IN := FALSE);
    tAsent(IN := FALSE);
    Mb_Cmd_Nuevo := FALSE;
    Mb_Cmd_Abort := TRUE;
    Cmd_Busy := FALSE;
    RETURN;
END_IF
Mb_Cmd_Abort := FALSE;

CASE nEst OF
    0:  // libre
        Mb_Cmd_Nuevo := FALSE;
        Cmd_Busy := FALSE;
        IF Cmd_Request THEN
            Cmd_Done := FALSE;
            Cmd_Error := 0;
            nCmdId := nCmdId + 1;
            IF nCmdId = 0 THEN
                nCmdId := 1;
            END_IF
            Mb_Cmd_Id          := nCmdId;
            Mb_Cmd_Accion      := UINT_TO_WORD(TO_UINT(Cmd_Accion));
            Mb_Cmd_CicloId     := UDINT_TO_WORD(Ciclo_Id AND 16#FFFF);
            Mb_Cmd_ValidDs     := UINT_TO_WORD(Cfg_ValidDs);
            Mb_Cmd_Carrera_x10 := REAL_TO_WORD(LIMIT(0.0, Cmd_Carrera_mm * 10.0, 65535.0));
            Mb_Cmd_Dosis_x10   := REAL_TO_WORD(LIMIT(0.0, Cmd_Dosis_ml * 10.0, 65535.0));
            Cmd_Busy := TRUE;
            nEst := 10;
        END_IF

    10: // registros primero, strobe despues
        tPrep(IN := TRUE, PT := T#400MS);
        IF tPrep.Q THEN
            tPrep(IN := FALSE);
            Mb_Cmd_Nuevo := TRUE;
            nEst := 20;
        END_IF

    20: // espera aceptacion
        tAcc(IN := TRUE, PT := Cfg_T_Aceptar);
        IF Ent.AcceptedCmd = Mb_Cmd_Id THEN
            tAcc(IN := FALSE);
            Mb_Cmd_Nuevo := FALSE;
            nEst := 30;
        ELSIF tAcc.Q THEN
            tAcc(IN := FALSE);
            Mb_Cmd_Nuevo := FALSE;
            Cmd_Error := 3;
            Cmd_Busy := FALSE;
            nEst := 0;
        END_IF

    30: // espera fin de accion
        tAct(IN := TRUE, PT := Cfg_T_Accion);
        IF Ent.Fault THEN
            tAct(IN := FALSE);
            Cmd_Error := 5;
            Cmd_Busy := FALSE;
            nEst := 0;
        ELSIF (Ent.DoneCmd = Mb_Cmd_Id) AND NOT Ent.Busy THEN
            tAct(IN := FALSE);
            nEst := 40;
        ELSIF tAct.Q THEN
            tAct(IN := FALSE);
            Cmd_Error := 4;
            Cmd_Busy := FALSE;
            nEst := 0;
        END_IF

    40: // pausa de asentamiento tras el movimiento (la orden de confirmacion no mueve el brazo)
        tAsent(IN := TRUE, PT := SEL(Cmd_Accion = ACC_CONFIRMA, Cfg_T_Asent, T#0S));
        IF Ent.Fault THEN
            tAsent(IN := FALSE);
            Cmd_Error := 5;
            Cmd_Busy := FALSE;
            nEst := 0;
        ELSIF tAsent.Q THEN
            tAsent(IN := FALSE);
            Cmd_Done := TRUE;
            Cmd_Busy := FALSE;
            nEst := 0;
        END_IF
END_CASE
```

## PRG_ComOut

```iecst
// Salida de comunicaciones: latido del PLC, telemetria y estado hacia el ESP32 de proceso (que lo publica por MQTT)
PROGRAM PRG_ComOut
VAR
    tHb     : TON;
    tpReset : TP;
END_VAR
// ----- implementación -----
// latido del PLC cada 500 ms (el ESP32 lo vigila para detener el brazo si el PLC se cae)
tHb(IN := TRUE, PT := T#500MS);
IF tHb.Q THEN
    tHb(IN := FALSE);
    Mb_PLC_Heartbeat := Mb_PLC_Heartbeat + 1;
END_IF

// palabra de alarmas
Alarm_Word := 0;
IF NOT Comm_ESP_OK THEN Alarm_Word := Alarm_Word OR 16#0001; END_IF
IF NOT Comm_Brazo_OK THEN Alarm_Word := Alarm_Word OR 16#0002; END_IF
IF eEstado = ST_FALLO THEN Alarm_Word := Alarm_Word OR 16#0004; END_IF
IF eEstado = ST_PARO THEN Alarm_Word := Alarm_Word OR 16#0008; END_IF
IF eResultado = RES_NO_VERIFICADO THEN Alarm_Word := Alarm_Word OR 16#0010; END_IF
IF Cfg_UsaIREstandarte AND Ent.IR_Est AND Ent.IR_Sop THEN Alarm_Word := Alarm_Word OR 16#0020; END_IF   // dos tubos detectados a la vez
IF Ent.Fault THEN Alarm_Word := Alarm_Word OR 16#0040; END_IF

// telemetria para MQTT
Mb_PLC_Run           := TRUE;
Mb_Paro_Activo       := (eEstado = ST_PARO) OR (eEstado = ST_FALLO);
Mb_PLC_Estado        := INT_TO_WORD(TO_INT(eEstado));
Mb_PLC_Alarmas       := Alarm_Word;
Mb_PLC_Resultado     := INT_TO_WORD(TO_INT(eResultado));
Mb_PLC_DosisEst_x10  := REAL_TO_WORD(LIMIT(0.0, DosisEst_ml * 10.0, 65535.0));
Mb_PLC_Sesion        := Sesion_Id;

// pulso de reinicio al brazo
tpReset(IN := Proc_ResetPulso, PT := T#1S);
Mb_Cmd_Reset := tpReset.Q;
```

## PRG_Gemelo

```iecst
// Gemelo digital: reduce el estado del proceso a variables simples para animar el HMI
PROGRAM PRG_Gemelo
VAR
END_VAR
// ----- implementación -----
CASE eEstado OF
    ST_TOMAR_TUBO:
        Twin_Pos := 1;
        Twin_PinzaAbierta := NOT Cmd_Done;
        Twin_TuboEnPinza := Cmd_Done;
    ST_LLEVAR_A_SOPORTE, ST_ALINEAR_TUBO, ST_DOSIFICAR, ST_VERIFICAR, ST_CONFIRMAR_DOSIS:
        // el brazo sostiene el tubo bajo la jeringa durante la carga (pinza sin cambio)
        Twin_Pos := 2;
        Twin_PinzaAbierta := FALSE;
        Twin_TuboEnPinza := TRUE;
    ST_LLEVAR_A_SALIDA:
        Twin_Pos := 3;
        Twin_PinzaAbierta := Cmd_Done;
        Twin_TuboEnPinza := NOT Cmd_Done;
    ST_COMPLETO:
        Twin_Pos := 3;
        Twin_PinzaAbierta := TRUE;
        Twin_TuboEnPinza := FALSE;
ELSE
    Twin_Pos := 0;
    Twin_PinzaAbierta := FALSE;
    Twin_TuboEnPinza := FALSE;
END_CASE

Twin_PosHome := (Twin_Pos = 0);
Twin_PosEst  := (Twin_Pos = 1);
Twin_PosSop  := (Twin_Pos = 2);
Twin_PosSal  := (Twin_Pos = 3);
Lamp_Habilitado := Ent.Ready;

Lamp_Run    := (eEstado = ST_TOMAR_TUBO) OR (eEstado = ST_LLEVAR_A_SOPORTE) OR (eEstado = ST_ALINEAR_TUBO)
            OR (eEstado = ST_DOSIFICAR) OR (eEstado = ST_VERIFICAR) OR (eEstado = ST_CONFIRMAR_DOSIS) OR (eEstado = ST_LLEVAR_A_SALIDA);
Lamp_Motor  := (eEstado = ST_DOSIFICAR) AND Cmd_Busy;
Lamp_Listo  := (eEstado = ST_LISTO);
Lamp_Fallo  := (eEstado = ST_FALLO);
Lamp_Paro   := (eEstado = ST_PARO);

// embolo (solo durante la dosificacion): avance estimado por el tiempo restante informado por el brazo
IF eEstado = ST_DOSIFICAR THEN
    IF Cmd_Done THEN
        Twin_Embolo_pct := 100.0;
    ELSIF Cmd_Busy THEN
        Twin_Embolo_pct := 50.0;      // en curso (sin realimentacion de posicion real)
    END_IF
ELSIF (eEstado = ST_VERIFICAR) OR (eEstado = ST_CONFIRMAR_DOSIS) THEN
    Twin_Embolo_pct := 100.0;
ELSE
    Twin_Embolo_pct := 0.0;
END_IF
```

## PRG_Registro

```iecst
// Registro de eventos (anillo de 8) e historial de ciclos (20).
// Trazabilidad: ID de ciclo, dosis, carrera, resultado, fallos, duracion.
PROGRAM PRG_Registro
VAR
    ePrevLog   : E_Estado := ST_INICIALIZAR;
    sPrevTxt   : STRING(30) := 'INICIALIZAR';
    bCommPrev  : BOOL;
    bDonePrev  : BOOL;
    bDummy     : BOOL;
    bInit      : BOOL;
    bCicloPrev : BOOL;
    sTiempo         : STRING(24);
END_VAR
// ----- implementación -----
sTiempo := CONCAT('t=', UDINT_TO_STRING(REAL_TO_UDINT(Uptime_s)));
sTiempo := CONCAT(sTiempo, 's ');

IF NOT bInit THEN
    bInit := TRUE;
    Sesion_Cnt := Sesion_Cnt + 1;
    Sesion_Id := UINT_TO_WORD(Sesion_Cnt);
    bDummy := FUN_PushEvt(CONCAT(sTiempo, CONCAT('Sesion iniciada #', UINT_TO_STRING(Sesion_Cnt))));
END_IF

// cambios de estado
IF eEstado <> ePrevLog THEN
    bDummy := FUN_PushEvt(CONCAT(sTiempo, CONCAT(CONCAT(CONCAT('Ciclo ', UDINT_TO_STRING(Ciclo_Id)), ': '),
                          CONCAT(CONCAT(sPrevTxt, ' > '), sEstadoTxt))));
    // al cerrar un ciclo (completo, fallo o paro) se guarda el registro
    bCicloPrev := (ePrevLog = ST_TOMAR_TUBO) OR (ePrevLog = ST_LLEVAR_A_SOPORTE) OR (ePrevLog = ST_ALINEAR_TUBO)
               OR (ePrevLog = ST_DOSIFICAR) OR (ePrevLog = ST_VERIFICAR) OR (ePrevLog = ST_CONFIRMAR_DOSIS)
               OR (ePrevLog = ST_LLEVAR_A_SALIDA);
    IF ((eEstado = ST_COMPLETO) OR (eEstado = ST_FALLO) OR (eEstado = ST_PARO)) AND bCicloPrev THEN
        Reg_HistIdx := Reg_HistIdx + 1;
        IF Reg_HistIdx > 20 THEN
            Reg_HistIdx := 1;
        END_IF
        Reg_Hist[Reg_HistIdx].Ciclo       := Ciclo_Id;
        Reg_Hist[Reg_HistIdx].DosisSet_ml := Dosis_Set_ml;
        Reg_Hist[Reg_HistIdx].Carrera_mm  := Carrera_mm;
        Reg_Hist[Reg_HistIdx].DosisEst_ml := DosisEst_ml;
        Reg_Hist[Reg_HistIdx].MasaMed_g   := MasaMed_g;
        Reg_Hist[Reg_HistIdx].ErrorPct    := ErrorPct;
        Reg_Hist[Reg_HistIdx].Resultado   := TO_INT(eResultado);
        Reg_Hist[Reg_HistIdx].Fallo       := Fallo_Cod;
        Reg_Hist[Reg_HistIdx].Duracion_s  := TCiclo_s;
        Reg_Hist[Reg_HistIdx].TFin_s      := Uptime_s;
    END_IF
    IF (eEstado = ST_FALLO) OR (eEstado = ST_PARO) THEN
        bDummy := FUN_PushEvt(CONCAT(sTiempo, CONCAT('! ', sFalloTxt)));
    END_IF
    ePrevLog := eEstado;
    sPrevTxt := sEstadoTxt;
END_IF

// la masa registrada despues del ciclo actualiza el historial
IF (eEstado = ST_COMPLETO) AND (Reg_HistIdx >= 1) THEN
    Reg_Hist[Reg_HistIdx].MasaMed_g := MasaMed_g;
    Reg_Hist[Reg_HistIdx].ErrorPct  := ErrorPct;
    Reg_Hist[Reg_HistIdx].Resultado := TO_INT(eResultado);
END_IF

// comunicaciones
IF Comm_OK <> bCommPrev THEN
    bCommPrev := Comm_OK;
    IF Comm_OK THEN
        bDummy := FUN_PushEvt(CONCAT(sTiempo, 'Comunicacion ESP32/brazo OK'));
    ELSE
        bDummy := FUN_PushEvt(CONCAT(sTiempo, 'Comunicacion ESP32/brazo PERDIDA'));
    END_IF
END_IF

// ordenes al brazo
IF Cmd_Done AND NOT bDonePrev THEN
    bDummy := FUN_PushEvt(CONCAT(sTiempo, CONCAT('Brazo informa accion terminada (orden #', CONCAT(WORD_TO_STRING(Mb_Cmd_Id), ')'))));
END_IF
bDonePrev := Cmd_Done;
```

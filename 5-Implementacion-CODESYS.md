# 5. Implementación en CODESYS

Proyecto: `codesys/Brazo_Dosificacion.project` (CODESYS V3.5 SP22 Patch 3, runtime CODESYS Control Win V3 x64). Resultado de compilación: **0 errores, 0 advertencias**.

## 5.1 Estructura

| Carpeta | Objeto | Función |
|---|---|---|
| Tipos | `E_Estado`, `E_Accion`, `E_Resultado`, `ST_Registro`, `ST_Entradas` | Enumeraciones y estructuras |
| Globales | `GVL_Modbus` | Variables mapeadas a los canales Modbus (generada del mapa) |
| Globales | `GVL_Config` | Parámetros: tiempos, rangos, modo simulación, inversión de IR |
| Globales | `GVL_HMI` | Entradas del operador |
| Globales | `GVL_Proceso` | Estado interno para HMI y gemelo |
| Globales | `GVL_Persist` | Contadores y muestras de calibración (retentivas) |
| Funciones | `FB_IRFilter`, `FB_Vigilante`, `FB_Regresion`, `FUN_TxtFallo`, `FUN_PushEvt` | Filtro IR, vigilante de latido, IA, textos, registro |
| Programas | `PRG_MbIn`, `PRG_HmiAjustes`, `PRG_Sim`, `PRG_ComIn`, `PRG_Estados`, `PRG_Comando`, `PRG_ComOut`, `PRG_Gemelo`, `PRG_Registro`, `PRG_MbOut` | Lógica (`PRG_MbIn` y `PRG_MbOut` desempaquetan y empaquetan los bytes Modbus) |
| — | `PLC_PRG` | Llama a los programas en orden |
| — | `Visualization` | HMI y gemelo |
| Device | `Ethernet` → `Modbus_TCP_Master` → `Modbus_TCP_Slave` | Configuración Modbus (2 canales: FC02 y FC15) |

Orden de ejecución por ciclo: `MbIn → HmiAjustes → Sim → ComIn → Estados → Comando → ComOut → Gemelo → Registro → MbOut`.

## 5.2 Cómo abrirlo y ejecutarlo

1. Abrir `Brazo_Dosificacion.project` con CODESYS 3.5 SP22.
2. Árbol de dispositivos → `Modbus_TCP_Slave` → **IPAddress**: poner la IP del ESP32 de proceso (la que imprime en el monitor serie; el PC debe estar en la misma red).
3. Iniciar el runtime *CODESYS Control Win V3 x64* (servicio de Windows, `net start "CODESYS Control Win V3 - x64"` como administrador) y hacer *Login* y *Start*. La primera vez, el runtime pide crear un usuario del dispositivo. Al descargar, marcar **crear aplicación de arranque**: si el runtime se reinicia, vuelve a cargar la última aplicación de arranque guardada.
   > El runtime sin licencia funciona en **modo demo (unas 2 horas)** y luego se detiene; para sesiones largas hay que reiniciar el servicio y volver a hacer *Login* y *Start*, o instalar una licencia.
4. **Con el banco:** `Cfg_Sim = FALSE`. Antes de iniciar, comprobar que `Comm_ESP_OK` y `Comm_Brazo_OK` estén en verde, que el broker esté activo, y habilitar el brazo en su consola local (`ARM WORK` y `AUTO ENABLE`); entonces el PLC pasa a LISTO y se pulsa INICIAR CICLO.
5. **Pruebas sin el banco:** con `Cfg_Sim = TRUE` (botón *MODO SIMULACIÓN* del HMI) el PLC emula el ESP32 y el brazo, útil para probar la lógica y los fallos sin hardware.

## 5.3 Parámetros a ajustar (`GVL_Config`)

| Parámetro | Valor por defecto | Nota |
|---|---|---|
| `Cfg_DInt_mm` | 12,0 | Diámetro interior de la jeringa (valor de diseño; medir con calibre) |
| `Cfg_CarreraMax_mm` | 45,0 | Tope de carrera del émbolo (valor de diseño) |
| `Cfg_CarreraMotor_mm` | 45,0 | Carrera del émbolo en el barrido fijo del motor (a calibrar con balanza) |
| `Cfg_T_PreMotor` | 8 s | Espera con el tubo detectado antes de activar el motor |
| `Cfg_T_Asent` | 4 s | Pausa tras cada orden de movimiento del brazo (el brazo informa el fin al terminar de interpolar) |
| `Cfg_T_Accion` | 60 s | Tiempo máximo de una orden |
| `Cfg_T_VerifIR` | 8 s | Tiempo para ver el cambio esperado del IR tras una acción |
| `Cfg_UsaIREstandarte` | FALSE | TRUE solo si se instala un IR en el estandarte |
| `Cfg_Dmin_ml` / `Cfg_Dmax_ml` | 0,5 / 5,0 | Rango de dosis |
| `Cfg_Tol_pct` | 5,0 | Tolerancia de dosis |
| `Cfg_T_Comm` | 3 s | Timeout de latidos |
| `Cfg_T_Goteo` | 5 s | Espera de goteo |
| `Cfg_IR_Sop_Inv` | FALSE | Invertir si el IR es activo en LOW y el firmware no lo normaliza |
| `Cfg_ConfirmaOperador` | FALSE | Exigir confirmación manual de agarre y posición |
| `Cfg_MasaManualObligatoria` | FALSE | VERIFICAR espera la masa de la balanza |
| `Cfg_VigilarIRDosis` | TRUE | Fallo si el IR del soporte pierde el tubo durante la dosis (puede dar falsos fallos si el brazo tapa el sensor) |

## 5.4 Cómo se generó el proyecto

El proyecto se construye de forma reproducible con scripts (`codesys/_build`): `modbus_map.py` (mapa Modbus único), `gen_slave_xml.py` (configuración de red PLCopen XML), `gen_visu.py` (HMI) y `build_project.py` (se ejecuta con el motor de scripting de CODESYS e importa fuentes ST, red y visualización).

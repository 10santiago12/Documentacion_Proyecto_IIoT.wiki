# 6. HMI y gemelo digital

Pantalla única `Visualization` (1000 × 700) con:

| Zona | Contenido |
|---|---|
| Barra superior | Título y mensaje de estado (`sMsg`) |
| Ciclo en curso | Estado, ID de ciclo, dosis consigna, carrera, dosis estimada, masa medida, error, resultado, duración, progreso |
| Gemelo digital | Soporte (verde si el IR detecta tubo), posición ordenada del brazo (toma / bajo la jeringa / segundo soporte), tubo en pinza, pinza abierta, avance del émbolo y lámpara de brazo habilitado |
| Regresión (IA) | A, B, R², número de muestras, indicador de modelo ajustado |
| Comunicaciones y alarmas | ESP32 (Modbus), brazo (MQTT), IR, brazo habilitado, LISTO, FALLO, PARO, causa del fallo |
| Operación | INICIAR CICLO, PARO, REARMAR, CONFIRMAR AGARRE/POSICIÓN, REGISTRAR MASA, ajuste de dosis y masa (+/−) |
| Herramientas de prueba | Modo simulación sin hardware: tubo en el soporte, habilitar el brazo, falla del brazo, pérdida de comunicación |
| Eventos | Últimos 4 eventos (el PLC guarda 8) |

Los valores numéricos se ajustan con botones (+/−) porque la pantalla no usa teclado numérico.

El gemelo refleja el estado real del banco: el IR del soporte, el estado y el avance del ciclo, las comunicaciones y la posición **ordenada** del brazo. Es un esquema de estados, no un modelo 3D; el modelo cinemático y la animación 3D (MATLAB y consola HTML del brazo) no están conectados a CODESYS. Las posiciones son las ordenadas, no medidas (los servos no tienen realimentación).

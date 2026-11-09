# 6. HMI y gemelo digital

Pantalla única `Visualization` (1000 × 700) con:

| Zona | Contenido |
|---|---|
| Barra superior | Título y mensaje de estado (`sMsg`) |
| Ciclo en curso | Estado, ID de ciclo, dosis consigna, carrera, dosis estimada, masa medida, error, resultado, duración, progreso |
| Gemelo digital | Soporte (verde si el IR detecta tubo) y estandarte (sin sensor), posición del brazo (estandarte / home / soporte), tubo en pinza, pinza abierta, avance del émbolo |
| Regresión (IA) | A, B, R², número de muestras, indicador de modelo ajustado |
| Comunicaciones y alarmas | ESP32 (Modbus), brazo (MQTT), IR, LISTO, FALLO, PARO, modo simulación, causa del fallo |
| Operación | INICIAR CICLO, PARO, REARMAR, CONFIRMAR AGARRE/POSICIÓN, REGISTRAR MASA, ajuste de dosis y masa (+/−) |
| Simulación | Tubo en estandarte/soporte, falla del brazo, pérdida de comunicación, activar/desactivar simulación |
| Eventos | Últimos 4 eventos (el PLC guarda 8) |

Los valores numéricos se ajustan con botones (+/−) porque la pantalla no usa teclado numérico.

**Limitación:** el gemelo es un esquema de estados, no un modelo 3D sincronizado con el brazo. El modelo cinemático y la animación 3D existen en MATLAB y en la consola HTML del brazo, pero **no están conectados** a CODESYS. Las posiciones mostradas son las **ordenadas**, no medidas (los servos no tienen realimentación).

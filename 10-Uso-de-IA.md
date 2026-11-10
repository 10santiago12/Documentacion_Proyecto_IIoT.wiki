# 10. Uso de IA en el proyecto

Sección exigida por la Nota-2 del enunciado.

## 10.1 Qué IA se consultó

**Claude** (Anthropic), mediante la herramienta de línea de comandos Claude Code, como apoyo para generar borradores del programa CODESYS (ST), la configuración Modbus, la visualización, los scripts de construcción del proyecto, esta wiki y el artículo.

## 10.2 Cómo guió el equipo el trabajo

El equipo definió el alcance y las decisiones de diseño; la IA produjo borradores a partir de esas instrucciones, y el equipo los revisó y pidió ajustes.

| Decisión o insumo del equipo | Detalle |
|---|---|
| Documentos de partida | Enunciado del proyecto, rúbrica de la entrega final, propuesta simplificada brazo + jeringa, documento de estados de control y primer documento del equipo (empresa y proceso) |
| Plataforma | Toda la lógica, el HMI y el gemelo en **CODESYS** |
| Comunicaciones | **Modbus TCP** entre CODESYS y el ESP32 de proceso; **MQTT** entre los dos ESP32 |
| Sensores y pines | Un IR en el pin 22 (soporte); motor de la jeringa en el pin 18; servos del brazo en los pines 13, 27, 25, 33, 32 y 4 |
| Red | Hotspot del celular (red de 2,4 GHz) |
| Integración con el brazo | CODESYS manda la secuencia 1 → 2 → 5 (motor local) → 4 → 3; el contrato MQTT con token y latido lo define el firmware del brazo del equipo |
| Alcance | PLC, firmware del ESP32 de proceso y del brazo, y la integración de los tres, probados con el banco real |
| Documentación | Wiki de GitHub (no dentro de los archivos del repositorio) y artículo IEEE en inglés con las fotos del montaje |

Instrucciones principales, transcritas de la sesión de trabajo:

1. *"basado en los documentos y los archivos quiero que hagas la implementación en codesys […] para la conexión de codesys a la esp quiero que uses modbus, y que la conexión entre las dos esps sea por mqtt. […] quiero que vayas desarrollando la wiki en github […] en el apartado de wiki, no dentro de los archivos ni nada."*
2. *"todo en el codesys. […] pin 22 y 23 […] hotspot […] deja todo listo y hecho para que si algo conectemos y tu o nosotros configuremos lo que queda."*
3. *"13 //1. base (giro), 27 // 2. hombro <<A>> (el del cable), 25 //3. codo, 33 // 4. muñeca (inclinación), 32 //5. muñeca (rotación), 4 // 6. pinza."*
4. *"en inglés […] en el archivo hay una nueva carpeta de fotos para que las uses en el documento."*
5. *"el motor lo que hace es oprimir la jeringa […] habrá un sensor […] en el pin 22 que lo detectará y esperará aproximadamente 3 segundos para que se active el motor que está en el pin 18 […] el comportamiento de ese código no debe cambiar, solo debe implementarse a lo otro de modbus que ya tenemos."*
6. *"adapta el .ino conexion_modbus a este proyecto […] conectar codesys con la esp mediante modbus."*

> Si el equipo mantuvo otras conversaciones con herramientas de IA para este proyecto, agregar aquí el enlace o la transcripción de las preguntas.

## 10.3 Cómo se validó la respuesta

| Resultado de la IA | Validación realizada |
|---|---|
| Código ST del PLC | Compilado en CODESYS V3.5 SP22 P3 (0 errores, 0 advertencias) |
| Configuración Modbus | Importada y reexportada por CODESYS sin errores; probada en el runtime con un servidor Modbus de prueba y después con el ESP32 real (dos canales por bits) |
| HMI | Importada y compilada; usada por el equipo con el runtime y el banco real |
| Referencias bibliográficas | Datos (autores, revista, año, volumen) contrastados con los registros de Crossref de cada DOI |
| Datos de la empresa y del proceso | Tomados del primer documento del equipo |
| Firmware de los ESP32 y secuencia con el brazo | Compilados, cargados y probados con el banco real (página 8); los registros de MQTT y los tiempos medidos salen de ese ensayo |

## 10.4 Qué revisa el equipo

Los valores de diseño por calibrar (diámetro de jeringa, carrera máxima, carrera del motor), la IP del ESP32 de proceso y todas las pruebas físicas, que realiza el equipo con el banco; la IA no manipula el hardware.

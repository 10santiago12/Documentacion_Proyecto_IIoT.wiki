# 10. Uso de IA en el proyecto

Sección exigida por la Nota-2 del enunciado.

## 10.1 Qué IA se consultó

**Claude** (Anthropic), mediante la herramienta Claude Code, para: diseñar y generar el programa CODESYS (ST), la configuración Modbus, la visualización, los scripts de construcción y la redacción de esta wiki.

## 10.2 Instrucciones enviadas

Transcripción de las instrucciones principales del equipo:

1. *"basado en los documentos y los archivos quiero que hagas la implementación en codesys […] para la conexión de codesys a la esp quiero que uses modbus, y que la conexión entre las dos esps sea por mqtt. […] quiero que vayas desarrollando la wiki en github […] en el apartado de wiki, no dentro de los archivos ni nada."*
2. *"no vamos a usar el sensor hx711. descartemos el openplc, todo en el codesys. […] no hagas lo del firmware, eso lo hace otra persona. […] pin 22 y 23 […] hotspot Celular […] deja todo listo y hecho para que si algo conectemos y tu o nosotros configuremos lo que queda."*

> El equipo debe completar este apartado con el enlace de la conversación o las preguntas adicionales que envíe.

## 10.3 Cómo se validó la respuesta

| Resultado de la IA | Validación realizada |
|---|---|
| Código ST del PLC | Compilado en CODESYS V3.5 SP22 P3 (0 errores, 0 advertencias) |
| Configuración Modbus | Importada y reexportada por CODESYS sin errores; los canales y 36 variables quedan mapeados |
| HMI | Importada y compilada; **la revisión visual y el uso con el runtime los debe hacer el equipo** |
| Afirmaciones de hardware (IR, brazo) | **No validadas**: se marcaron como supuestos |

## 10.4 Qué debe revisar el equipo

Valores supuestos (diámetro de jeringa, carrera máxima, polaridad de IR, asignación de pines 22/23), la IP del ESP32 y todas las pruebas con hardware. La IA no ejecutó pruebas físicas.

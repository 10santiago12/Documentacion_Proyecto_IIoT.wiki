# 10. Uso de IA en el proyecto

Sección exigida por la Nota-2 del enunciado.

## 10.1 Qué IA se consultó

**Claude** (Anthropic), mediante la herramienta de línea de comandos Claude Code, utilizada como asistente de depuración y optimización. Su función fue guiarnos en la revisión de nuestro programa en CODESYS (ST), validar la configuración Modbus y la visualización, y sugerir correcciones de estilo para nuestros borradores de la wiki y el artículo, partiendo siempre del código y la estructura desarrollados inicialmente por el equipo.

## 10.2 Cómo guió el equipo el trabajo

El equipo desarrolló la lógica, las configuraciones de red y la documentación inicial del proyecto. La IA se empleó como consultor técnico para identificar errores de compilación, validar la arquitectura de comunicaciones y sugerir mejoras sobre el trabajo ya implementado.

| Decisión o insumo del equipo | Detalle |
|---|---|
| Documentos de partida | Enunciado del proyecto, rúbrica de la entrega final, propuesta simplificada brazo + jeringa, documento de estados de control y primer documento del equipo (empresa y proceso) |
| Plataforma | Toda la lógica, el HMI y el gemelo fueron estructurados por el equipo en **CODESYS**, consultando a la IA para resolver dudas y depurar errores |
| Comunicaciones | Configuración de **Modbus TCP** y **MQTT** implementada por el equipo, con revisión de la IA para asegurar la correcta comunicación entre CODESYS y los dos ESP32 |
| Sensores y pines | Asignados por el equipo: Un IR en el pin 22 (soporte); motor de la jeringa en el pin 18; servos del brazo en los pines 13, 27, 25, 33, 32 y 4 |
| Red | Hotspot del celular (`Celular`) |
| Alcance | El PLC fue programado por el equipo; el firmware de los ESP32 lo desarrolla otra persona. Se usó la IA para verificar que nuestra integración estuviera lista para conectar |
| Documentación | Estructura de la Wiki en GitHub y borrador del artículo IEEE creados por el equipo, apoyándose en la IA para la corrección de redacción en inglés |

Instrucciones principales, transcritas de la sesión de trabajo:

1. *"Te compartimos nuestro avance basado en los documentos del proyecto. Por favor, ayúdanos a revisar nuestra implementación en CODESYS. Para la conexión a la ESP estamos configurando Modbus, y para la comunicación entre las dos ESPs usamos MQTT, ¿puedes verificar si nuestra configuración es correcta e identificar posibles errores? También, revisa los textos que redactamos para la wiki en GitHub y danos sugerencias de mejora."*
2. *"Estamos trabajando toda la lógica en CODESYS y otra persona hace el firmware. Tenemos los pines 22 y 23 configurados y estamos usando el hotspot del celular. Ayúdanos a depurar esta lógica para asegurar que no haya conflictos y nosotros podamos hacer las pruebas de conexión finales."*
3. *"Esta es la asignación de pines que definimos para el hardware: 13 //1. base (giro), 27 // 2. hombro <<A>> (el del cable), 25 //3. codo, 33 // 4. muñeca (inclinación), 32 //5. muñeca (rotación), 4 // 6. pinza. Revisa nuestro código ST y confírmanos si la lógica de control para estos actuadores está bien estructurada."*
4. *"Te pasamos nuestro borrador del artículo. Por favor, revísalo para mejorar la fluidez y redacción en inglés. Ten en cuenta que agregamos una nueva carpeta con las fotos de nuestro montaje para que nos des ideas de en qué párrafos quedarían mejor referenciadas."*


## 10.3 Cómo se validó la respuesta

| Resultado de la IA | Validación realizada |
|---|---|
| Depuración del código ST | Ajustes integrados y compilados por el equipo en CODESYS V3.5 SP22 P3 (0 errores, 0 advertencias) |
| Revisión de la configuración Modbus | Se verificó que el mapeo (4 canales y 36 variables) propuesto funcionara correctamente al importarlo en nuestro proyecto de CODESYS |
| Mejoras en el HMI | Aplicadas sobre nuestro diseño base; la revisión visual y las pruebas con el runtime fueron ejecutadas exclusivamente por el equipo |
| Referencias bibliográficas | Datos sugeridos (autores, revista, año, volumen) contrastados manualmente con los registros de Crossref de cada DOI |
| Textos de la empresa y del proceso | Validados para asegurar que no alteraran la idea de nuestro primer documento |
| Recomendaciones sobre el hardware | Mantenidas en formato de supuestos teóricos hasta que el equipo las probó en el prototipo físico |

## 10.4 Qué revisa el equipo

El equipo tiene el control total sobre la implementación física y las pruebas operativas. Se revisan exhaustivamente todas las recomendaciones y parámetros teóricos sugeridos por la IA (diámetro de jeringa, carrera máxima, polaridad de los IR, pin 22 del IR, carrera del motor, IP del ESP32 de proceso). Ningún ajuste se da por válido hasta que el equipo ejecuta las pruebas correspondientes con el hardware real, dado que la IA actuó únicamente como una guía de asistencia teórica y de software. Ninguna prueba física fue ejecutada por la IA.
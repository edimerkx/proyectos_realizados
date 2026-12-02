# Sensor de presión y temperatura con servidor web

Sistema de instrumentación con ESP8266 que adquiere presión y temperatura, envía lecturas por Wi-Fi y permite consultarlas desde un navegador.

**Edimerk Adrian Torres** · [LinkedIn](https://www.linkedin.com/in/edimerktorres/)

## Cómo funciona, explicado sencillo

El sensor mide lo que está pasando en el equipo. Una placa electrónica toma esas señales y las envía por Wi-Fi a un servidor. El servidor guarda las mediciones y muestra un panel que se puede consultar desde una computadora o un celular.

Sensores → ESP8266 → Wi-Fi → servidor PHP → panel web y archivos CSV.

## Partes del desarrollo

- Electrónica de adquisición con ESP8266, ADS1115, PT100/MAX31865 y sensor de temperatura DS18B20.
- Firmware para leer señales, filtrarlas, ajustar el cero de presión y gestionar el envío de datos.
- Servidor PHP con panel de consulta, registro de mediciones y descarga de archivos CSV.
- Montaje de la electrónica y conexiones de los sensores, documentados en fotografías.

## Material publicado y versiones

Se incluyen fotos del equipo y del montaje, una vista 3D de la PCB y un archivo ZIP con el servidor version7.1 y el firmware sketch del sensor, como referencias del desarrollo. Se retiraron claves, direcciones internas, registros de medición y copias antiguas.

El firmware sketch del sensor es una revisión de envío con presión configurada a 10 muestras por segundo, cola RAM y confirmación de lotes. Su documentación de origen indica que requiere prueba en la placa. El receptor pressure_sync.php que necesita no está en la carpeta suministrada: este firmware y el servidor version7.1 no forman un paquete listo para ejecutar juntos. La versión7.1 conserva el receptor CSV anterior save_data.php.

Las fotos documentan el montaje existente. La captura del panel más reciente corresponde a una evolución del sistema y no se incluye como demostración ejecutable. No se verificó el hardware ni se compiló el firmware en esta publicación.

## Esquemático

[Ver o descargar el esquemático electrónico](https://edimerk-torres-portafolio.russetchaff8.chatgpt.site/sensor-servidor-iot/esquematico.pdf).

## Código de referencia

[Leer el código en GitHub](CODIGO_REFERENCIA.md) · [Ver el proyecto en el portafolio](https://edimerk-torres-portafolio.russetchaff8.chatgpt.site/sensor-servidor-iot)

[Descargar servidor y firmware sin credenciales](https://edimerk-torres-portafolio.russetchaff8.chatgpt.site/sensor-servidor-iot/codigo-referencia.zip).

### Equipo con los sensores y sus conexiones

![Equipo con los sensores y sus conexiones](https://edimerk-torres-portafolio.russetchaff8.chatgpt.site/sensor-servidor-iot/equipo-sensores.jpeg)

### Interior del equipo de adquisición

![Interior del equipo de adquisición](https://edimerk-torres-portafolio.russetchaff8.chatgpt.site/sensor-servidor-iot/electronica.jpeg)

### Montaje y conexiones en el equipo de ensayo

![Montaje y conexiones en el equipo de ensayo](https://edimerk-torres-portafolio.russetchaff8.chatgpt.site/sensor-servidor-iot/montaje-campo-1.jpeg)

### Detalle del trabajo de montaje

![Detalle del trabajo de montaje](https://edimerk-torres-portafolio.russetchaff8.chatgpt.site/sensor-servidor-iot/montaje-campo-2.jpeg)

### Instrumentación instalada

![Instrumentación instalada](https://edimerk-torres-portafolio.russetchaff8.chatgpt.site/sensor-servidor-iot/montaje-campo-3.jpeg)

### Vista 3D de la placa electrónica

![Vista 3D de la placa electrónica](https://edimerk-torres-portafolio.russetchaff8.chatgpt.site/sensor-servidor-iot/pcb-3d.png)

## Para revisar el código

El servidor requiere PHP y permisos de escritura en su carpeta data. Las credenciales de acceso se configuran con las variables de entorno IOT_USER e IOT_PASSWORD; no se distribuyen claves válidas. En el firmware se deben configurar servidor y token. Las librerías están declaradas en los include del sketch. Revisar el receptor faltante, pines, calibración y control del relé antes de reutilizarlo. El código del servidor es una referencia de laboratorio: no se ha auditado para exponerlo a Internet.

# Proyecto Lectura Medidor de agua con aguja SmartWater
## 💧 Autor: Leonardo Antonio Ponce Toledo 💧
### Proyecto multidisciplinario de ingeniería enfocado en el desarrollo de un producto mínimo viable (MVP) para la lectura automatizada de medidores mediante técnicas de visión por computadora y procesamiento de imágenes. El código es necesario obtenerlo del autor.
**Computer Vision · Python · Raspberry Pi · ESP32-CAM · AWS IoT Core · MQTT · HTTPS**

**Proyecto de Memoria de Ingeniería Civil Telemática**

**Universidad Técnica Federico Santa María | 2026**
**<br>
### ¿Cómo modernizar un medidor de agua analógico sin reemplazarlo ni intervenir la infraestructura hidráulica existente?
<br>
🚀 Mi trabajo se centró en el diseño, implementación e integración de un sistema de censado no obstructivo, capaz de capturar imágenes de un medidor de agua domiciliario, procesarlas mediante visión por computadora y transformar su información visual en lecturas digitales. La solución combina hardware, procesamiento de imágenes, sistemas embebidos y servicios cloud para habilitar un monitoreo del consumo con mayor frecuencia que la lectura mensual tradicional
<br>
<p align="center">
  <img src="Imagenes y videos/DiagramaSensor.png" width="600" alt="Arquitectura casa">
</p>

### Objetivos
**1. 📷 Captura de información**
**2. 🧠 Procesamiento e interpretación**
**3. ☁️ Comunicación e integración**

## ✅ MVP FÍSICO
**ESP32-CAM:** adquisición de imágenes y envío a Raspberry pi.
**Raspberry Pi:** procesamiento y comunicación hacia AWS.
**Lente de aumento 5×:** mejora del detalle visual.
**Estructura de PVC de 90 mm:** montaje sobre el medidor.
**Altura de 12 cm:** configuración física del módulo.
**Iluminación integrada:** control de las condiciones de captura.
[**Video de envío de imágenes a AWS** ](https://www.youtube.com/watch?v=5pOGKuQ3ijE)
  
<table>
  <tr>
    <td align="center">
      <img src="Imagenes y videos/Implementacion_2.jpg" width="250"><br>
      <b>Lente</b>
    </td>
    <td align="center">
      <img src="Imagenes y videos/Implementacion_5.jpg" width="250"><br>
      <b>Configuración</b>
    </td>
    <td align="center">
      <img src="Imagenes y videos/Implementacion_3.jpg" width="300"><br>
      <b>MVP fisíco</b>
    </td>
    <td align="center">
      <img src="Imagenes y videos/mvp.jpg" width="250"><br>
      <b>MVP fisíco</b>
    </td>
  </tr>
</table>


La ESP32-CAM fue programada mediante Arduino para funcionar como un servidor de captura. Ante una solicitud HTTP desde la Raspberry Pi, el dispositivo obtiene y entrega una imagen actual del medidor. Esta implementación permitió separar las funciones de captura y procesamiento, facilitando la evolución independiente de ambos componentes.

## 🎥 Lectura ([▶️ Ver lectura](https://youtu.be/ACpSuKiP210))

Esta demostración presenta el funcionamiento del sistema de censado durante un evento real de consumo de agua, integrando visión por computadora, procesamiento local y comunicación IoT.

El proceso comienza cuando la Raspberry Pi solicita una imagen del medidor a la ESP32-CAM mediante la red Wi-Fi local.

La imagen es procesada mediante un flujo de visión por computadora desarrollado en Python, que permite interpretar dos componentes del medidor analógico:

- 🔢 **Contador numérico:** se identifica una región de interés (ROI)
  correspondiente al último dígito del contador. La imagen se normaliza
  y se procesa mediante un modelo TensorFlow Lite para estimar el
  valor numérico.

- 🎯 **Aguja del medidor:** se utiliza segmentación de color HSV,
  operaciones morfológicas y análisis geométrico para identificar
  la posición de la aguja e interpretar su valor.

<table>
  <tr>
    <td align="center">
      <img src="Imagenes y videos/d8_color.jpg" width="250"><br>
      <b>Captura último digito</b>
    </td>
    <td align="center">
      <img src="Imagenes y videos/d8_prep.jpg" width="150"><br>
      <b>Entrada a modelo de numeros</b>
    </td>
    <td align="center">
      <img src="Imagenes y videos/d8_fullboxed.jpg" width="300"><br>
      <b>ROI</b>
    </td>
    <td align="center">
      <img src="Imagenes y videos/debug_mask.png" width="250"><br>
      <b>Máscara de aguja</b>
    </td>
  </tr>
</table>
  

### 🔄 Interpretación y validación de lecturas

Los resultados del contador numérico y de la aguja se integran
mediante un mecanismo de seguimiento de estado e histéresis.

Este procesamiento considera las lecturas anteriores y valida
las transiciones del contador para evitar cambios físicamente
incoherentes provocados por errores de reconocimiento visual.

De esta manera, el sistema transforma las imágenes capturadas
en una lectura digital acumulada y consistente con el
comportamiento del medidor físico.

### ☁️ Transmisión hacia AWS IoT Core

Una vez obtenida la lectura digital, la Raspberry Pi actúa
como gateway y transmite la información hacia AWS IoT Core
mediante el protocolo MQTT.

Las lecturas se publican periódicamente en lotes, permitiendo
disponibilizar la información para su almacenamiento y
posterior análisis.

# 🧪 Validación experimental | Desempeño del sistema IoT

Para validar el funcionamiento del prototipo, utilicé un sensor de flujo **YF-S201**, conectado a una placa **ESP8266**.

A diferencia del sistema desarrollado mediante visión por computadora, este sensor requiere instalarse directamente en la tubería, permitiendo medir el volumen de agua que circula a través de él. Su función fue proporcionar una medición de referencia independiente del procesamiento visual del medidor.

<table>
  <tr>
    <td align="center">
      <img src="Imagenes y videos/Sensor_Componente.jpg" width="250"><br>
      <b>Componentes del sensor de flujo</b>
    </td>
    <td align="center">
      <img src="Imagenes y videos/Sensor_Instalado.jpg"" width="250"><br>
      <b>Sensor de referencia instalado</b>
    </td>
  </tr>
</table>

## ⚙️ Calibración del sensor físico

Antes de realizar las pruebas, fue necesario calibrar el sensor YF-S201.

▶️ [Ver calibración física](https://github.com/LeoPonce2001/PMM13_MVP_LecturaMedidor/blob/ae6f0626766339bd4c1f47689cfb8e4466c512d6/Censado/Video_SensorFlow_Fisico.mp4)

Para ello, utilicé un recipiente con un volumen conocido de **2 litros**.

Demostración de las mediciones obtenidas por el sensor
de flujo y su visualización en ThingSpeak. 

▶️ [Ver consola y ThingSpeak](https://github.com/LeoPonce2001/PMM13_MVP_LecturaMedidor/blob/ae6f0626766339bd4c1f47689cfb8e4466c512d6/Censado/Video_SensorFlow_Consola.mp4)


Este procedimiento permitió utilizar el YF-S201 como referencia experimental para evaluar el desempeño del sistema de censado IoT.

## 📊 Evaluación del consumo de agua

Una vez calibrado el sensor, realicé **20 eventos de consumo durante un período de 24 horas**.

Cada evento consistió en utilizar el lavamanos con un volumen aproximado de entre 3 y 4 litros.

Durante las pruebas se mantuvieron sin uso los demás puntos de consumo del domicilio, permitiendo relacionar las variaciones del medidor principal con el consumo generado en el lavamanos.

Para cada evento se registraron:

- 💧 Volumen estimado por el sistema IoT mediante visión por computadora.
- 🔬 Volumen registrado por el sensor físico YF-S201.
- ⏱️ Instantes de inicio y término del evento.
- 📊 Diferencias entre ambas mediciones.

El volumen del sistema IoT se calculó mediante la diferencia entre las lecturas acumuladas inicial y final del medidor.

▶️ [Ver medición experimental](https://youtu.be/rni4OqyQadg)

Los resultados permitieron evaluar cuantitativamente el comportamiento de la solución.

### 📈 Resultados experimentales

La evaluación permitió comprobar que el sistema de visión por computadora era capaz de seguir las variaciones del consumo de agua registradas durante los eventos experimentales.

<p align="center">
  <img src="Imagenes y videos/Litros_consumidos_IoT_vs_YF-S201.png" width="600" alt="mvp">
</p>

### ✅ Indicadores de desempeño

| Indicador | Resultado |
|---|---|
| Eventos evaluados | **20** |
| Precisión promedio de estimación | **87,78 %** |
| Error absoluto medio (MAE) | **0,42 L** |
| Raíz del error cuadrático medio (RMSE) | **0,49 L** |
| Sesgo medio | **-0,41 L** |
| Rango de precisión individual | **73 % a 99 %** |

### 🔍 5. Interpretación de resultados

Los resultados demostraron que el sistema IoT logró reproducir la tendencia general del consumo registrado mediante el sensor de referencia.

La precisión promedio alcanzada fue del **87,78 %**, considerando el error relativo de estimación de volumen durante los 20 eventos.

El error absoluto medio fue de **0,42 litros por evento**, mientras que el sesgo medio de **-0,41 litros** evidenció una tendencia a subestimar el consumo.

Esta diferencia se relaciona principalmente con:

- El procesamiento de imágenes mediante capturas discretas.

A pesar de estas limitaciones, el sistema logró mantener una relación coherente con las variaciones reales del consumo durante las pruebas. Los resultados respaldan el uso del sistema como una alternativa tecnológica para el seguimiento del consumo de agua.

**El principal aporte de esta solución consiste en demostrar que es posible modernizar infraestructura analógica existente mediante la integración de sistemas embebidos, visión por computadora y servicios IoT, sin intervenir la instalación hidráulica del medidor.**

La solución constituye un prototipo funcional validado experimentalmente en un medidor.









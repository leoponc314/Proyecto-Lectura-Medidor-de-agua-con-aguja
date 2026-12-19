# Proyecto Lectura Medidor de agua con aguja
## 💧 Leonardo Antonio Ponce Toledo SmartWater 💧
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
**ESP32-CAM:** adquisición de imágenes.
**Raspberry Pi:** procesamiento y comunicación.
**Lente de aumento 5×:** mejora del detalle visual.
**Estructura de PVC de 90 mm:** montaje sobre el medidor.
**Altura de 12 cm:** configuración física del módulo.
**Iluminación integrada:** control de las condiciones de captura.

<p align="center">
  <img src="Imagenes y videos/Implementacion1.png" width="600" alt="Arquitectura casa">
</p>
<p align="center">
  <img src="Imagenes y videos/DiagramaSensor.png" width="600" alt="Arquitectura casa">
</p>
<p align="center">
  <img src="Imagenes y videos/DiagramaSensor.png" width="600" alt="Arquitectura casa">
</p>
La ESP32-CAM fue programada mediante Arduino para funcionar como un servidor de captura. Ante una solicitud HTTP desde la Raspberry Pi, el dispositivo obtiene y entrega una imagen actual del medidor. Esta implementación permitió separar las funciones de captura y procesamiento, facilitando la evolución independiente de ambos componentes.










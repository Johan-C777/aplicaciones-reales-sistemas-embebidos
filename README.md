# Aplicaciones Reales - Sistemas Embebidos

Repositorio correspondiente al ejercicio desarrollado en clase sobre aplicaciones reales de sistemas embebidos.

## Contenido

### Punto 1 - MicroPython en Wokwi

Desarrollo y simulación de un sistema basado en ESP32 utilizando MicroPython.  
El montaje utiliza dos pulsadores y dos LEDs y permite trabajar con eventos, tareas y comunicación entre procesos.

### Punto 2 - Introducción a YOLO

Revisión del funcionamiento de la arquitectura YOLO y desarrollo de una prueba utilizando Python, Ultralytics y OpenCV para realizar detección de objetos mediante una cámara.

### Punto 3 - Integración YOLO + ESP32

Integración de detección de objetos con el sistema embebido.

El sistema deberá:

- Detectar un carro de juguete y encender el LED rojo.
- Detectar una moto de juguete y encender el LED verde.

## Cómo ejecutarlo

- **Punto 1:** abre `Punto_1_Wokwi_MicroPython/diagram.json` y `main.py` en Wokwi y corre la simulación.
- **Puntos 2 y 3 (computador):**
  ```bash
  pip install -r requirements.txt
  python Punto_2_YOLO/yolo_test.py
  python Punto_3_YOLO_ESP32/yolo_mqtt.py
  ```
- **Punto 3 (ESP32):** carga `Punto_3_YOLO_ESP32/main.py` en el ESP32 con MicroPython (Thonny o Wokwi).

Cada carpeta tiene su propio `Readme.md` con el detalle y las evidencias.

## Herramientas utilizadas

- ESP32
- MicroPython
- Wokwi
- Python
- OpenCV
- Ultralytics YOLO
- Visual Studio Code

## Autor

- Johan Andrés Canchala

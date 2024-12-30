# Diseño General

## 1. Estructura Física
- Un depósito principal almacena las pipas y utiliza vibración controlada para moverlas hacia una bandeja compuerta.
- La bandeja evalúa la cantidad de pipas mediante detección de imagen, decidiendo si hay exceso o falta de semillas.
- Un ascensor con tres niveles gestiona la entrega precisa al usuario final.

## 2. Detección y Procesamiento
- Se utiliza una cámara OV7670 para capturar imágenes y un filtro de mediana para procesarlas.
- Algoritmos como el etiquetado de componentes conectados y cálculo de simetría validan las pipas detectadas.

## 3. Control y Comunicación
- El sistema está basado en la placa **RP2040-Zero**, que maneja los motores, la cámara y la comunicación serial para depuración.
- Utiliza UART para monitorear el sistema y depurar datos en tiempo real.

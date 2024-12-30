# PipaPico Wiki

Este documento único integra toda la información de diseño, código y estado del proyecto **PipaPico**.
Utiliza la placa **RP2040-Zero** junto a la cámara **OV7670** para detectar pipas de forma unitaria y dispensarlas con precisión.

## 1. Introducción

PipaPico forma parte de un **sistema dispensador de pipas**, donde la detección visual determina si la bandeja contiene:

* **0 pipas** → se activa la vibración para que caigan más
* **1 pipa** → se entrega la pipa mediante servo
* **>1 pipas** → se abre trampilla para devolver el excedente al depósito

El enfoque combina una **estructura mecánica sencilla** (bandeja compuerta, ascensor) con un **procesamiento digital** que hace flood fill y conteo de regiones blancas (pipas detectadas).

## 2. Diseño General

### 2.1 Estructura Física

1. **Depósito Principal**
    * Contiene grandes cantidades de pipas
    * Salida reducida para controlar cuántas caen a la bandeja
    * Motor de vibración para empujar las pipas cuando sea necesario

2. **Bandeja Compuerta**
    * Cámara OV7670 apuntando al área de la pipa
    * Trampilla (servo) para devolver pipas sobrantes al depósito

3. **Ascensor / Mecanismo de Entrega**
    * Motor paso a paso (28BYJ-48 + ULN2003) que mueve la bandeja entre niveles:
        * Nivel Depósito → recibe pipas
        * Nivel Compuerta → detección y corrección de exceso
        * Nivel Superior → entrega final de la pipa

### 2.2 Detección y Procesamiento

1. **Captura de Imagen**
    * Se genera un XCLK (PWM ~12 MHz)
    * Se configuran pines VSYNC, HSYNC, PCLK, D0..D7 para leer bytes

2. **Filtrado (Opcional)**
    * Filtro de mediana (3×3) para reducir ruido
    * Implementado en `median_filter.c`

3. **Umbralizado**
    * Convierte la imagen a binario (>128 → 255)
    * Así se simplifica la detección posterior

4. **Flood Fill / Conteo**
    * Se recorre la imagen binaria, etiquetando píxeles en blanco
    * Cuenta cuántas "pipas" hay (0, 1 o varias)

### 2.3 Control y Comunicación

* **Servo principal** (dispensador)
* **Motor de vibración** (para que caigan pipas)
* **Servo trampilla** (devuelve exceso)
* **UART** para depuración (con `debug_comm.c`)

## 3. Código y Desarrollo

### 3.1 Estructura de Archivos

* **`main.c`**: Flujo principal: inicializa la cámara, captura y procesa la imagen, activa actuadores

* **`median_filter.c`** (opcional): Implementa un **filtro de mediana 3×3** con histograma deslizante

* **`detection.c`**: Funciones de **flood fill** y conteo de pipas

* **`symmetry.c`** (opcional): Calcula puntuaciones de simetría para refinar la validez de las pipas

* **`debug_comm.c`** (opcional): Envío de frames o datos de depuración por UART

*(Los headers `.h` solo declaran prototipos y estructuras de cada módulo.)*

### 3.2 Flujo Principal (main.c)

```c
int main() {
    stdio_init_all();   // Inicializa UART, etc.
    initCamera();       // Configura OV7670 (pines, i2c, registros)

    while (true) {
        captureImage();         // Lee los píxeles en frameBuffer
        
        optimizedMedianFilter(); // (Opcional) filtra ruido
        processPipasImage();    // Umbraliza >128 => 255
        
        int numPipas = 0;
        detectPipas(&numPipas); // Flood fill
        
        if (numPipas == 1) {
            // Activar servo (dispensar pipa)
        } else if (numPipas == 0) {
            // Activar vibración (traer más pipas)
        } else {
            // Abrir trampilla (exceso)
        }
        sleep_ms(100);
    }
    return 0;
}
```

### 3.3 Compilación y Ejecución

```bash
mkdir build
cd build
cmake ..
make
# Luego, copiar el .uf2 resultante a la RP2040-Zero
```

Asegúrate de tener el [Pico SDK](https://github.com/raspberrypi/pico-sdk) configurado.

## 4. Estado Actual y Futuro

### 4.1 Estado Actual

* [x] Lectura de cámara con XCLK estable (~12 MHz)
* [x] Filtro de mediana implementado (opcional)
* [x] Umbral (>128 => 255)
* [x] Detección de pipas con flood fill
* [x] Activación de servo/vibración/trampilla según conteo

### 4.2 Futuras Mejoras

1. **RGB565 / 2 bytes/píxel**
    * Soportar color real para otras detecciones

2. **Umbral Dinámico**
    * Adaptar el umbral a la luz ambiental

3. **Interfaz Visual**
    * Enviar imagen a PC y mostrarla en tiempo real

4. **Optimización DMA/PIO**
    * Para capturar y procesar en paralelo sin bloquear la CPU

## 5. Objetivos y Razones detrás del Enfoque

* **Entrega Unitaria**: Evitar sobreentrega de pipas
* **Mecánica Sencilla**: Vibra + trampilla para manejar exceso/falta
* **Recirculación**: Devolver pipas sobrantes al depósito
* **Escalabilidad**: Ajustable a distintos tipos de semillas u objetos

El proyecto busca un **equilibrio** entre hardware minimalista y un software robusto capaz de procesar la imagen en la RP2040-Zero.

## 6. Colaboradores

* [@antoniobuen0](https://github.com/antoniobuen0)
* ChatGPT
* Claude AI

## 7. Licencia

Proyecto licenciado bajo **GPL-3.0**. Revisa el archivo [`LICENSE`](https://github.com/antoniobuen0/PipaPico/blob/main/LICENSE) para más detalles.

---

**¡Gracias por visitar la Wiki de PipaPico!**

Si deseas contribuir o proponer cambios, abre un [Issue](https://github.com/antoniobuen0/PipaPico/issues) o Pull Request.
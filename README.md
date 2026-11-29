<div align="center">

# QUICK HACK | DONGLE ESP32-C3

**Una plataforma de desarrollo USB compacta para IoT, electrónica y sistemas embebidos.**

![ESP32-C3](https://img.shields.io/badge/ESP32--C3-E7352C?style=for-the-badge&logo=espressif&logoColor=white)
![KiCad](https://img.shields.io/badge/KiCad-8-314CB0?style=for-the-badge&logo=kicad&logoColor=white)
![MicroPython](https://img.shields.io/badge/MicroPython-2B2728?style=for-the-badge&logo=micropython&logoColor=white)
![USB](https://img.shields.io/badge/USB-Type--A-0078D4?style=for-the-badge)

<img src="./QH.png" alt="Diseño del dongle Quick Hack ESP32-C3" width="820">

[Características](#características-técnicas) · [Hardware](#hardware-y-diseño-pcb) · [Firmware](#firmware-y-primeros-pasos) · [Fabricación](#archivos-de-fabricación)

**Diseñado por [El Inge Tayu](https://github.com/ctayupanta) | Ecuador 🇪🇨**

</div>

---

## Acerca del proyecto

**Quick Hack** es un dongle basado en el módulo **ESP32-C3-WROOM-02**, diseñado en KiCad para experimentar con conectividad inalámbrica, programación de microcontroladores y desarrollo de aplicaciones IoT desde un dispositivo con conexión USB directa.

El proyecto reúne el diseño electrónico, el modelo 3D, los archivos de fabricación y un ejemplo en MicroPython para controlar el LED RGB integrado. Su formato compacto lo hace interesante para prototipos, proyectos educativos y herramientas USB personalizadas.

## Características técnicas

| Característica | Descripción |
| :--- | :--- |
| Módulo | ESP32-C3-WROOM-02 |
| Procesador | RISC-V de 32 bits, hasta 160 MHz |
| Conectividad | Wi-Fi de 2.4 GHz y Bluetooth Low Energy (BLE) |
| Interfaz | USB tipo A integrado en el PCB, con USB Serial/JTAG del ESP32-C3 |
| Alimentación | 5 V desde USB; regulación interna a 3.3 V mediante AZ1117-3.3 |
| LED RGB | WS2812B-2020, controlado desde GPIO8 |
| Indicador adicional | LED rojo SMD |
| Botones | BOOT y RESET |
| Expansión | Dos conectores de 4 pines; consultar el esquemático antes de conectar periféricos |
| Protección | Componente D3V3XA4B10LP para protección ESD |
| Diseño electrónico | KiCad 8 |
| Programación | Ejemplo en MicroPython; el ESP32-C3 también admite Arduino y ESP-IDF |

> Las características de conectividad y del procesador corresponden al ESP32-C3. El repositorio incluye un ejemplo RGB, no firmware de Wi-Fi o BLE ni resultados de validación del hardware.

## Hardware y diseño PCB

Los archivos de diseño están disponibles en el repositorio para su consulta en KiCad.

| Recurso | Archivo |
| :--- | :--- |
| Proyecto KiCad | [Quick Hack.kicad_pro](./Quick%20Hack.kicad_pro) |
| Esquemático electrónico | [Quick Hack.kicad_sch](./Quick%20Hack.kicad_sch) |
| Diseño PCB | [Quick Hack.kicad_pcb](./Quick%20Hack.kicad_pcb) |
| Modelo mecánico 3D | [Dongle-ESP.step](./Dongle-ESP.step) |
| BOM interactivo | [bom/ibom.html](./bom/ibom.html) |
| Imagen del proyecto | [QH.png](./QH.png) |

### Abrir el diseño

1. Descarga el repositorio o clónalo con Git:

   ```bash
   git clone https://github.com/ctayupanta/DONGLE-ESP32-C3.git
   ```

2. Abre `Quick Hack.kicad_pro` con KiCad 8 o una versión compatible.
3. Explora el esquemático, el editor PCB y el visor 3D.
4. Para consultar el BOM interactivo, descarga `bom/ibom.html` y ábrelo en tu navegador.

> **Nota de KiCad:** `sym-lib-table` contiene referencias a librerías locales del entorno original. Si KiCad muestra avisos de librerías faltantes, revisa su configuración y actualiza las rutas antes de editar o regenerar los archivos de fabricación.

## Firmware y primeros pasos

El repositorio incluye un ejemplo de MicroPython que utiliza el LED RGB WS2812B conectado al **GPIO8**.

📂 **Código disponible:** [exampke-leg-rgb.py](./CODE/exampke-leg-rgb.py)

### Requisitos

- Dongle Quick Hack ESP32-C3 ensamblado y verificado.
- Firmware de [MicroPython para ESP32-C3](https://micropython.org/download/ESP32_GENERIC_C3/).
- [Thonny IDE](https://thonny.org/) o una herramienta compatible con MicroPython.
- Puerto USB disponible en la computadora.

### Ejecutar el ejemplo

1. Instala MicroPython para ESP32-C3 siguiendo las instrucciones de la imagen de firmware elegida.
2. Si necesitas entrar al modo de descarga, mantén presionado BOOT, pulsa y suelta RESET y luego suelta BOOT.
3. Conecta el dongle a la computadora y selecciona el puerto correspondiente en Thonny.
4. Abre `CODE/exampke-leg-rgb.py` y ejecútalo.
5. Si deseas que arranque automáticamente, guárdalo en el dispositivo como `main.py`.

### Prueba rápida del LED RGB

```python
from machine import Pin
import neopixel
import time

led = neopixel.NeoPixel(Pin(8), 1)

while True:
    for color in [(40, 0, 0), (0, 40, 0), (0, 0, 40)]:
        led[0] = color
        led.write()
        time.sleep_ms(500)
```

Este ejemplo alterna entre rojo, verde y azul con brillo reducido. El archivo original del repositorio contiene transiciones graduales de color.

## Archivos de fabricación

| Archivo / carpeta | Contenido |
| :--- | :--- |
| [GERBER FILES](./GERBER%20FILES/) | Capas de cobre, máscara, serigrafía, contorno y archivos de perforación |
| [XY FILES](./XY%20FILES/) | Coordenadas y rotaciones de componentes para ensamblaje SMT |
| [Top position](./XY%20FILES/Quick%20Hack-top-pos.csv) | Posiciones de componentes superiores |
| [Bottom position](./XY%20FILES/Quick%20Hack-bottom-pos.csv) | Posiciones de componentes inferiores |
| [BOM interactivo](./bom/ibom.html) | Lista de materiales y ubicación de componentes |
| [Modelo STEP](./Dongle-ESP.step) | Integración mecánica y diseño de carcasas |

Antes de fabricar, revisa los Gerber y archivos de perforación en un visor, valida la lista de materiales y las huellas, comprueba la geometría del conector USB y ejecuta las verificaciones ERC/DRC. Para ensamblaje SMT, confirma con el fabricante el formato de BOM y las coordenadas XY.

## Aplicaciones potenciales

- Prototipos IoT mediante Wi-Fi y BLE.
- Desarrollo de herramientas USB con el ESP32-C3.
- Indicadores luminosos y notificaciones RGB.
- Experimentación con MicroPython, Arduino y ESP-IDF.
- Proyectos educativos de electrónica y diseño PCB.
- Conexión de sensores y periféricos compatibles con lógica de 3.3 V.

## Estructura del repositorio

```text
DONGLE-ESP32-C3/
├── CODE/
│   └── exampke-leg-rgb.py
├── GERBER FILES/
├── XY FILES/
├── bom/
│   └── ibom.html
├── Dongle-ESP.step
├── QH.png
├── Quick Hack.kicad_pcb
├── Quick Hack.kicad_pro
├── Quick Hack.kicad_sch
├── sym-lib-table
└── README.md
```

## Licencia y contribuciones

Actualmente no se incluye un archivo `LICENSE` en el repositorio. Consulta al autor las condiciones de reutilización y distribución del diseño y del código.

¿Tienes sugerencias o encontraste un problema? Puedes abrir un [Issue](https://github.com/ctayupanta/DONGLE-ESP32-C3/issues).

---

<div align="center">

**EL INGE TAYU**

Electrónica · Diseño PCB · IoT · Sistemas embebidos

[Perfil de GitHub](https://github.com/ctayupanta)

⭐ Si te interesa este proyecto, apóyalo con una estrella en GitHub.

</div>

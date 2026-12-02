# Carenuity SGP30 Piggyback Adapter

<p>
  <img src="./GY-SGP30%20Adapter%20top%20view.png" alt="GY-SGP30 Adapter top view" width="48%" />
  <img src="./GY-SGP30%20Adapter%20bottom%20view.png" alt="GY-SGP30 Adapter bottom view" width="48%" />
</p>


Carenuity ecosystem plug-and-play adapter for the SGP30 Air Quality Sensor module.

This PCB allows easy integration of the SGP30 VOC + eCO2 sensor into development platforms such as ESP8266 (D1 Mini), C3 Mini, and similar 3.3V microcontroller systems.


##  Overview

The SGP30 is a digital gas sensor designed for:

- Total Volatile Organic Compounds (TVOC)
- Equivalent CO₂ (eCO2)

This adapter provides:

- Clean I2C breakout
- 3.3V operation
- Dual 8-pin side headers (D1 Mini compatible layout)
- Dedicated 4-pin SGP30 module header
- Carenuity branded ecosystem module


## Specifications

| Parameter | Value |
|------------|--------|
| Sensor | Sensirion SGP30 (GY-SGP30 module) |
| Output | VOC index & eCO2 |
| Interface | I²C, fixed address `0x58`  |
| Supply and logic level | 3.3V |
| Compatible boards | ESP8266 (D1 Mini), ESP32-C3 Mini, other 3.3V boards |
| PCB Version | V1.2 |

### SGP30 Sensor Module Pins

| Pin | Function |
|------|----------|
| VIN  | 3.3V |
| GND  | Ground |
| SCL  | I²C data Clock |
| SDA  | I²C dataData |

##  Typical Wiring (ESP8266 C3 Mini)

| SGP30 | D1 Mini | C3- Mini |
|--------|---------|---------|
| VIN | 3V3 | 3V3 |
| GND | GND | GND |
| SCL | D1 | GPIO10 |
| SDA | D2 | GPIO8 |

## File Schematics
[GY-SGP30 Adapter Schematic](./GY-SGP30%20Adapter.pdf)

## Example Usage
SGP30 adapter with a C3 Mini and a 0.96" OLED showing a live VOC Index & eCO2 reading.

![SGP30 adapter with a C3 Mini and a 0.96" OLED showing a live VOC Index & eCO2 reading.](./SGP30%20C3%20Mini%20OLED%20Display%20Example.jpeg)

[Get SGP30, C3-Mini & OLED Display Example Code here](https://github.com/Chumba4209/SGP30_/blob/main/src/main.cpp)

# Applications 
- Indoor air quality (IAQ) monitoring
- Smart home applications
- HVAC automation
- IoT and electronics prototyping

# Sensirion support files
[Sensirion SGP30 Datasheet](https://sensirion.com/media/documents/984E0DD5/61644B8B/Sensirion_Gas_Sensors_Datasheet_SGP30.pdf)

## License
[MIT License](./LICENSE)

##  Arduino Example Code

```cpp
#include <Wire.h>
#include "Adafruit_SGP30.h"

Adafruit_SGP30 sgp;

void setup() {
  Serial.begin(115200);
  Wire.begin(D2, D1); // SDA, SCL

  if (!sgp.begin()) {
    Serial.println("Sensor not found");
    while (1);
  }
}

void loop() {
  if (!sgp.IAQmeasure()) {
    Serial.println("Measurement failed");
    return;
  }

  Serial.print("TVOC: ");
  Serial.print(sgp.TVOC);
  Serial.print(" ppb\t");

  Serial.print("eCO2: ");
  Serial.print(sgp.eCO2);
  Serial.println(" ppm");

  delay(1000);
}

# FreeRTOS-Based Smart Home Automation Simulator

## Toolchain
- VS Code
- PlatformIO IDE extension
- Wokwi for VS Code extension
- ESP32 DevKit V1 target
- Arduino framework (FreeRTOS is provided by the ESP32 Arduino core)

## Files
- `platformio.ini`: PlatformIO environment and libraries
- `src/main.cpp`: four FreeRTOS tasks
- `diagram.json`: Wokwi circuit
- `wokwi.toml`: Wokwi firmware paths

## Pin map
| Function | ESP32 GPIO |
|---|---:|
| PIR OUT | 27 |
| DHT22 DATA | 4 |
| OLED SDA | 21 |
| OLED SCL | 22 |
| Room light LED | 18 |
| Fan indicator LED | 23 |
| Auxiliary indicator LED | 5 |
| Buzzer | 19 |
| Fan relay IN | 25 |
| Auxiliary relay IN | 26 |

Power the DHT22 and OLED from 3V3 and connect their grounds to ESP32 GND.
The relay modules in this educational simulation are control indicators only.
Do not connect real mains-voltage loads.

## Build and run in VS Code
1. Install VS Code.
2. In Extensions, install **PlatformIO IDE** and **Wokwi Simulator**.
3. Open this extracted folder in VS Code (`File > Open Folder`).
4. Wait for PlatformIO to initialize and download the ESP32 platform and libraries.
5. Open `src/main.cpp` and review the pin map.
6. Build using the PlatformIO checkmark icon or run `pio run` in the PlatformIO terminal.
7. After a successful build, press `Ctrl+Shift+P`.
8. Run **Wokwi: Start Simulator**.
9. If prompted, request/activate a Wokwi license in the browser.
10. Click the PIR sensor in the simulation to change its motion state. Change the DHT22 temperature/humidity controls to test the temperature task.
11. Open the Serial Monitor at 115200 baud to observe task status messages.

## Expected behavior
- PIR motion: room light LED ON and security buzzer ON.
- Temperature >= 30 C: fan relay input ON.
- Temperature <= 28 C: fan relay input OFF (hysteresis).
- Humidity >= 70%: auxiliary relay input ON.
- OLED refreshes approximately once per second.

## Notes
- Wokwi does not compile the firmware. PlatformIO must build it first.
- The OLED uses I2C address 0x3C.
- If the diagram reports an unknown part or pin, create a fresh ESP32 project in Wokwi, add the component from the parts panel, and compare its generated part type/pin names with `diagram.json`.
- FreeRTOS task stack sizes are specified in bytes by the ESP32 Arduino FreeRTOS port.

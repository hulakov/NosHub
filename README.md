<p align="center">
  <img src="docs/logo.svg" alt="NosHub Logo" width="120">
</p>

# NosHub

Universal wall/desk smart-home control and UPS monitoring panel built around **`ESP32-S3-WROOM-1U-N16R8`** and a 4-inch **`480×480` IPS capacitive touch display (`ER-TFT040-3`)**.

Designed as a compact 2-layer carrier PCB (`74.5 × 76.5 mm`) with onboard power conversion, ambient light & PCB temperature sensing, dual external I²C expansion ports (`I2C_EXT`), a `5 V` `UART` header (`HLK-LD2410B` mmWave radar), and dual `I2S` PicoBlade headers (`I2S1_3V3` / `I2S2_5V`) for full-duplex audio (`INMP441` + `MAX98357A`) or PWM fan/peripheral control.

<p align="center">
  <img src="docs/pcb_top.png" alt="NosHub PCB Top View" width="560">
</p>

---

## Key Features

- **MCU:** `ESP32-S3-WROOM-1U-N16R8` (16 MB Flash, 8 MB Octal PSRAM, Wi-Fi/BLE, external `U.FL` antenna, native USB Serial/JTAG over USB-C)
- **Display & Touch:** 4" `ER-TFT040-3` (`ST7701S` RGB + `GT911` capacitive touch) over `40-pin 0.5 mm` FPC with I²C GPIO expander for panel init/reset
- **Power Stage:** Dual `5 V` input (`JST 1.25 mm (PicoBlade)` via low-loss P-MOSFET switchover or `USB-C` via Schottky diode), `3.3 V / 2 A` synchronous buck converter (`TLV62569DBVR`), and constant-current WLED backlight boost driver (`MT9284-28J`) with PWM dimming
- **UPS Integration:** works as the controller and display for [`NosVolt`](https://github.com/hulakov/NosVolt), a separate I²C-controlled UPS board that also powers NosHub ([wiring and I²C addresses](docs/HARDWARE.md#4-nosvolt-ups-board))
- **Onboard Sensors:** `VEML7700-TR` side-view ambient light sensor and `LM75A` PCB temperature sensor
- **Expansion (`JST PicoBlade 1.25 mm`):** Dual external `I2C_EXT` ports, `5 V` `UART` header (mmWave radar / Modbus), `I2S1_3V3` (I²S MEMS microphone / encoder), `I2S2_5V` (shared-clock `I2S` speaker amp `MAX98357A` / hardware PWM fan), and external `BTN_BOOT` button

---

## Documentation & Repository Structure

- [`hardware/`](hardware/) — KiCad 10 project, hierarchical schematics, and 2-layer PCB layout
- [`docs/`](docs/) — hardware reference ([pinout & firmware mapping](docs/HARDWARE.md#3-firmware-pinout-reference), BOM, connectors, jumpers, test pads, and [`NosVolt` UPS connection](docs/HARDWARE.md#4-nosvolt-ups-board)), PCB renders, and logo assets
  - [`docs/ER-TFT040/`](docs/ER-TFT040/) — display datasheets (`ER-TFT040-3`, `ST7701`, `GT911`), 3D STEP model, and ESP32 reference tutorial

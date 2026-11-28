# NosHub

Universal wall/desk smart-home control and UPS monitoring panel built around **`ESP32-S3-WROOM-1`**, a 4-inch IPS touch display **`ER-TFT040-3`** (`480×480` RGB565 + `GT911` capacitive touch), and an **`AW9523BTQR`** I²C GPIO/LED expander.

KiCad 10 Schematic: [`hardware/NosHub.kicad_sch`](hardware/NosHub.kicad_sch)

---

## 1. Bill of Materials (BOM)

### Integrated Circuits & Semiconductors

| Ref | Part / Value | Package / Footprint | Description |
| :--- | :--- | :--- | :--- |
| `U1` | `ESP32-S3-WROOM-1` *(`N16R8` rec.)* | `PCM_Espressif:ESP32-S3-WROOM-1` | Main MCU (16 MB Flash, 8 MB Octal PSRAM, Wi-Fi/BLE, RGB LCD DMA, USB, I²S) |
| `U3` | `AW9523BTQR` | `QFN-24-1EP_4x4mm_P0.5mm_EP2.7x2.7mm` | 16-channel I²C GPIO expander & 256-step constant-current LED driver (`0x58`) |
| `U8` | `VEML7700` | `VEML7700:VEML7700-TOP` | Digital ambient light sensor (`0x10`), mounted lens-up |
| `U2` | `BL_DRIVER` *(TBD)* | *TBD* | Display backlight boost LED driver (`30 mA` CC, `~15–16.8 V`, `BL_PWM` dimming) |
| *TBD* | `MP2315GJ` *(placeholder in `POWER`)* | `TSOT-23-8` *(TBD)* | Synchronous step-down DC-DC converter (`+5V → +3V3`) |
| `D1`, `D2` | `SS14` | `D_SOD-123` | `+5V` power OR-ing Schottky diodes (reverse-current isolation between `USB-C` and `PH2.0`) |

### Resistors

| Ref | Value | Package | Description |
| :--- | :---: | :---: | :--- |
| `R1` | `22 Ω` | `0402` | Series damping resistor on `LCD_PCLK` (`IO42`, place close to `U1`) |
| `R2`, `R3` | `2.2 kΩ` | `0402` | `I2C_SDA` and `I2C_SCL` pull-up resistors to `+3V3` |
| `R4` | `10 kΩ` | `0402` | `ESP_EN` reset pull-up resistor to `+3V3` |
| `R5` | `10 kΩ` | `0402` | `BL_PWM` (`IO45`) pull-down to `GND` (keeps backlight off at boot & sets strapping `VDD_SPI = 3.3V`) |
| `R6` | `10 kΩ` | `0402` | `DATA5` (`IO46`) pull-down to `GND` (sets strapping `IO46 = 0` for reliable USB Download Boot) |
| `R7` | `10 kΩ` | `0402` | External button `BTN_EXT` (`AW9523B P0_0`) pull-up to `+3V3` |
| `R8` | `220 Ω` | `0402` | Series ESD / damping resistor for external button input `J3` |
| `R104`, `R105` | `5.1 kΩ` | `0603` | `USB-C` `CC1` and `CC2` pull-down resistors to `GND` (`5V` UFP sink configuration) |

### Capacitors

| Ref | Value | Package | Description |
| :--- | :---: | :---: | :--- |
| `C1`, `C2` | `10 µF` (`0805`), `100 nF` (`0402`) | `0805` + `0402` | Display logic supply `VDD` decoupling (`J1` pin 5, `+3V3`) |
| `C3`, `C4` | `4.7 µF` (`0603`), `100 nF` (`0402`) | `0603` + `0402` | Touch controller supply `TP-VCL` decoupling (`J1` pin 39, `+3V3`) |
| `C5`, `C6` | `22 µF` (`0805`), `100 nF` (`0402`) | `0805` + `0402` | `U1` (`ESP32-S3`) `+3V3` decoupling (`C6` placed right next to pin 2) |
| `C7` | `1 µF` | `0402` | `ESP_EN` power-on reset RC delay capacitor |
| `C8` | `100 nF` | `0402` | `U3` (`AW9523BTQR` `VCC`) `+3V3` decoupling |
| `C9`, `C10` | `10 µF` (`0805`), `100 nF` (`0402`) | `0805` + `0402` | `J2` (`HLK-LD2410B` radar) `+5V` bulk & HF decoupling |
| `C11` | `100 nF` | `0402` | Hardware debounce & RF filter for external button `J3` |
| `C12` | `100 nF` | `0402` | `+3V3` HF decoupling on external I²C connector `J4` (`I2C_EXT`) |
| `C13` | `100 nF` | `0402` | `+3V3` HF decoupling on microphone header `J5` (`I2S_MIC`) |
| `C14` | `22 µF` | `0805` | Main `+5V` input bulk capacitor (after `D2`) |
| `C27` | `100 nF` | `0603` | `U8` (`VEML7700`) `+3V3` supply decoupling |

---

## 2. Connectors & Service Jumpers

| Ref | Schematic Label | Connector Type / Footprint | Pinout | Purpose |
| :--- | :--- | :--- | :--- | :--- |
| **`J1`** | `ER-TFT040-3` | `FPC-40 0.5mm Horizontal` (`Hirose_FH12-40S-0.5SH_1x40-1MP`) | Standard ER-TFT040-3 40-pin FPC | Display panel (`ST7701S` RGB565 + `GT911` touch + backlight) |
| **`J101`** | `USB-C` | `USB_C_Receptacle_HRO_TYPE-C-31-M-12` | USB 2.0 Type-C (`VBUS → D1 → +5V`, `D-`, `D+`, `CC1/CC2`) | Firmware flashing & debugging via native USB-JTAG/CDC + dev power |
| **`J6`** | `PWR_5V (PH2.0)` | **JST PH 2.0mm 2-pin SMD Horizontal** (`S2B-PH-SM4-TB`) | `1: +5V_EXT` *(via `D2`)*<br>`2: GND` | Primary `5 V` DC power input (from PSU or external UPS board) |
| **`J4`** | `I2C_EXT (SH1.0)` | **JST SH 1.0mm 4-pin SMD Horizontal** (`SM04B-SRSS-TB`) | `1: GND`<br>`2: +3V3`<br>`3: I2C_SDA` (`IO16`)<br>`4: I2C_SCL` (`IO15`) | External I²C bus *(Qwiic / STEMMA QT pin-compatible)*: sensors (`SHT31`, etc.) & external UPS board (`BQ76952`, `SC8886`, `SC8815`) |
| **`J7`** | `DATA_1_2 (SH1.0)` | **JST SH 1.0mm 4-pin SMD Horizontal** (`SM04B-SRSS-TB`) | `1: GND`<br>`2: +3V3`<br>`3: DATA1` (`AW9523B P1_5`)<br>`4: DATA2` (`AW9523B P1_6`) | General-purpose discrete I/O (push-pull, boots `LOW` — e.g., UPS `PSTOP`/`SHUT` control or relays) |
| **`J8`** | `DATA_3_4 (SH1.0)` | **JST SH 1.0mm 4-pin SMD Horizontal** (`SM04B-SRSS-TB`) | `1: GND`<br>`2: +3V3`<br>`3: DATA3` (`AW9523B P0_1`)<br>`4: DATA4` (`AW9523B P0_2`) | General-purpose I/O or 256-step constant-current LED/optocoupler outputs (e.g., `UPS_ALERT`, `ACOK` inputs) |
| **`J9`** | `DATA_5 (SH1.0)` | **JST SH 1.0mm 3-pin SMD Horizontal** (`SM03B-SRSS-TB`) | `1: GND`<br>`2: +3V3`<br>`3: DATA5` (`ESP32 IO46`) | Fast direct ESP32 GPIO: `1-Wire` (`DS18B20`), hardware PWM fan control, `WS2812` LEDs, `UART`, or `I2S_DOUT` |
| **`J5`** | `I2S_MIC` | 6-pin header *(footprint TBD)* | `1: +3V3`<br>`2: GND`<br>`3: I2S_DIN` (`IO3`)<br>`4: I2S_WS` (`IO2`)<br>`5: I2S_BCLK` (`IO1`)<br>`6: GND` (`L/R = Left`) | Digital `I2S` MEMS microphone (`INMP441` / `ICS-43434`) |
| **`J2`** | `HLK-LD2410B` | 5-pin `1.27mm` / `2.54mm` header *(footprint TBD)* | `1: OUT` *(NC)*<br>`2: Radar TX → LD_RX` (`IO44`)<br>`3: Radar RX ← LD_TX` (`IO43`)<br>`4: GND`<br>`5: +5V` | 24 GHz mmWave human presence radar `HLK-LD2410B` (full UART distance & configuration protocol) |
| **`J3`** | `BTN_EXT` | 2-pin header *(footprint TBD)* | `1: BTN` *(via `R8 220Ω` to `AW9523B P0_0`)*<br>`2: GND` | External enclosure user button (active `LOW`) |
| **`JP1`** | `BOOT` | `SolderJumper-2` service pads | `1: BOOT_IO0` (`IO0`), `2: GND` | Tweezer service pads — forces `USB Download Boot` mode at power-up |
| **`JP2`** | `RST` | `SolderJumper-2` service pads | `1: ESP_EN`, `2: GND` | Tweezer service pads — hardware reset for `ESP32-S3` + `AW9523B` |

---

## 3. Firmware Pinout Reference

### 3.1. `ESP32-S3-WROOM-1` (`U1`) Pin Allocation

> **Important notes for ESP-IDF / Arduino configuration:**
> - **`GPIO35`, `GPIO36`, `GPIO37`** are used internally by the **8 MB Octal PSRAM** inside `ESP32-S3-WROOM-1-N16R8` — **never initialize or toggle them in firmware!**
> - Native USB uses **`GPIO19` (`D-`)** and **`GPIO20` (`D+`)**. Enable `USB CDC On Boot` for serial logging over USB, since `U0TXD`/`U0RXD` (`IO43`/`IO44`) are dedicated to the `HLK-LD2410B` radar UART.

| GPIO | Net Name | Connection / Firmware Role | Notes |
| :---: | :--- | :--- | :--- |
| `IO0` | `BOOT_IO0` | `JP1 (BOOT)` service pads | Strapping pin (dedicated to boot pads) |
| `IO1` | `I2S_BCLK` | Microphone `J5` pin 5 (`SCK` / `BCLK`) | `I2S` bit clock output |
| `IO2` | `I2S_WS` | Microphone `J5` pin 4 (`WS` / `LRCLK`) | `I2S` word select output |
| `IO3` | `I2S_DIN` | Microphone `J5` pin 3 (`SD` / `DOUT`) | `I2S` data input (Left channel, `L/R = GND`) |
| `IO4` | `TP_INT` | `GT911` touch (`J1` pin 35) | Touch interrupt input (also sampled by `GT911` during `TP_RST` release to select I²C address) |
| `IO5` | `DB17` | RGB565 **`R4`** (Red MSB, `J1` pin 33) | `data_gpio_nums[15]` |
| `IO6` | `DB16` | RGB565 **`R3`** (`J1` pin 32) | `data_gpio_nums[14]` |
| `IO7` | `DB15` | RGB565 **`R2`** (`J1` pin 31) | `data_gpio_nums[13]` |
| `IO8` | `DB11` | RGB565 **`G5`** (Green MSB, `J1` pin 27) | `data_gpio_nums[10]` |
| `IO9` | `DB10` | RGB565 **`G4`** (`J1` pin 26) | `data_gpio_nums[9]` |
| `IO10` | `DB9` | RGB565 **`G3`** (`J1` pin 25) | `data_gpio_nums[8]` |
| `IO11` | `DB8` | RGB565 **`G2`** (`J1` pin 24) | `data_gpio_nums[7]` |
| `IO12` | `DB7` | RGB565 **`G1`** (`J1` pin 23) | `data_gpio_nums[6]` |
| `IO13` | `DB6` | RGB565 **`G0`** (Green LSB, `J1` pin 22) | `data_gpio_nums[5]` |
| `IO14` | `DB5` | RGB565 **`B4`** (Blue MSB, `J1` pin 21) | `data_gpio_nums[4]` |
| `IO15` | `I2C_SCL` | System `I2C` SCL (`2.2k` pull-up `R3`) | `AW9523B`, `GT911`, `VEML7700`, `J4` |
| `IO16` | `I2C_SDA` | System `I2C` SDA (`2.2k` pull-up `R2`) | `AW9523B`, `GT911`, `VEML7700`, `J4` |
| `IO17` | `DB14` | RGB565 **`R1`** (`J1` pin 30) | `data_gpio_nums[12]` |
| `IO18` | `DB13` | RGB565 **`R0`** (Red LSB, `J1` pin 29) | `data_gpio_nums[11]` |
| `IO19` | `USB_D-` | `J101` USB-C `D-` | Native USB Serial/JTAG |
| `IO20` | `USB_D+` | `J101` USB-C `D+` | Native USB Serial/JTAG |
| `IO21` | `DB4` | RGB565 **`B3`** (`J1` pin 20) | `data_gpio_nums[3]` |
| `IO35..37` | *NC* | *Internal Octal PSRAM bus* | **Do not use!** |
| `IO38` | `DB1` | RGB565 **`B0`** (Blue LSB, `J1` pin 17) | `data_gpio_nums[0]` |
| `IO39` | `LCD_HS` | RGB `HSYNC` (`J1` pin 15) | Horizontal sync |
| `IO40` | `LCD_VS` | RGB `VSYNC` (`J1` pin 14) | Vertical sync |
| `IO41` | `LCD_DE` | RGB `DE` (`J1` pin 13) | Data Enable |
| `IO42` | `LCD_PCLK` | RGB `PCLK` via `R1 (22 Ω)` (`J1` pin 12) | Pixel clock |
| `IO43` | `LD_TX` | `J2` pin 3 (`HLK-LD2410B RX`) | Radar UART TX (`256000 baud` default) |
| `IO44` | `LD_RX` | `J2` pin 2 (`HLK-LD2410B TX`) | Radar UART RX (`256000 baud` default) |
| `IO45` | `BL_PWM` | `U2` backlight driver PWM/EN input | Hardware LEDC PWM; `10k` pull-down `R5` to `GND` |
| `IO46` | `DATA5` | `J9 (DATA_5)` pin 3 | Fast direct GPIO; `10k` pull-down `R6` to `GND` |
| `IO47` | `DB3` | RGB565 **`B2`** (`J1` pin 19) | `data_gpio_nums[2]` |
| `IO48` | `DB2` | RGB565 **`B1`** (`J1` pin 18) | `data_gpio_nums[1]` |

*(Display 18-bit LSB lines `DB0` (`J1` pin 16) and `DB12` (`J1` pin 28) are tied directly to `GND` on the PCB for clean 16-bit RGB565 operation).*

---

### 3.2. I²C Bus Devices (`SDA = IO16`, `SCL = IO15`, `400 kHz`)

| 7-bit Address | Device | Function |
| :---: | :--- | :--- |
| **`0x58`** | `AW9523BTQR` (`U3`) | GPIO & LED expander (`AD0 = GND`, `AD1 = GND`, `~RSTN` tied to `ESP_EN`) |
| **`0x5D`** *(or `0x14`)* | `GT911` (`J1`) | Capacitive touch controller on `ER-TFT040-3` (`INT = IO4`, `RST = AW9523B P1_4`) |
| **`0x10`** | `VEML7700` (`U8`) | Ambient light sensor for automatic backlight dimming |
| *External* | `J4 (I2C_EXT)` | External sensors (`SHT31 = 0x44`) & future UPS board (`BQ76952 = 0x08`, `SC8886 = 0x6B`, `SC8815 = 0x74`) |

---

### 3.3. `AW9523BTQR` (`U3`, Address `0x58`) Channel Allocation

> **Initialization note:** With `AD0=0, AD1=0`, all ports power up in a safe non-high state, and Port `P0` defaults to **Open-Drain** mode. To drive `P0_1..P0_7` as `3.3 V` Push-Pull outputs, set bit 4 (`GPOMD = 1`) in register `GCR` (`0x11`, e.g., write `0x10`).

| `AW9523B` Port | QFN-24 Pin | Net Name | Firmware Direction | Function |
| :---: | :---: | :--- | :---: | :--- |
| **`P1_0`** | `1` | `LCD_SPI_CS` | Output | `ST7701S` init Chip Select (3-wire 9-bit SPI bit-bang at startup) |
| **`P1_1`** | `2` | `LCD_SPI_SCK` | Output | `ST7701S` init Serial Clock |
| **`P1_2`** | `3` | `LCD_SPI_SDA` | Output | `ST7701S` init Serial Data (MOSI) |
| **`P1_3`** | `4` | `LCD_RST` | Output | `ST7701S` hardware reset (active `LOW`) |
| **`P1_4`** | `14` | `TP_RST` | Output | `GT911` touch hardware reset (active `LOW`) |
| **`P1_5`** | `15` | `DATA1` | I/O | Expansion header `J7` pin 3 (Push-Pull, boots `LOW`) |
| **`P1_6`** | `16` | `DATA2` | I/O | Expansion header `J7` pin 4 (Push-Pull, boots `LOW`) |
| `P1_7` | `17` | *NC* | — | Spare |
| **`P0_0`** | `5` | `BTN_EXT` | **Input** | External button `J3` (`10k` pull-up `R7` to `+3V3`; pressed = `0`) |
| **`P0_1`** | `6` | `DATA3` | I/O or LED CC | Expansion header `J8` pin 3 |
| **`P0_2`** | `7` | `DATA4` | I/O or LED CC | Expansion header `J8` pin 4 |
| `P0_3..P0_7` | `8, 10..13` | *NC* | — | 5 spare channels |

---

### 3.4. Ready-to-Use Firmware Header (`board_pins.h`)

```cpp
#pragma once

// --- I2C Bus ---
#define PIN_I2C_SCL         15
#define PIN_I2C_SDA         16

#define I2C_ADDR_AW9523     0x58
#define I2C_ADDR_GT911      0x5D   // or 0x14 depending on PIN_TP_INT state during TP_RST release
#define I2C_ADDR_VEML7700   0x10

// --- Touch Interrupt & Backlight ---
#define PIN_TP_INT          4
#define PIN_BL_PWM          45

// --- Fast Direct Expansion (J9) ---
#define PIN_DATA5           46

// --- I2S MEMS Microphone (J5) ---
#define PIN_I2S_BCLK        1
#define PIN_I2S_WS          2
#define PIN_I2S_DIN         3

// --- HLK-LD2410B Radar UART (J2) ---
#define PIN_LD2410_TX       43     // ESP32 TX -> Radar RX (pin 3)
#define PIN_LD2410_RX       44     // ESP32 RX <- Radar TX (pin 2)

// --- ER-TFT040-3 16-bit RGB565 Interface (J1) ---
#define PIN_LCD_PCLK        42
#define PIN_LCD_DE          41
#define PIN_LCD_VSYNC       40
#define PIN_LCD_HSYNC       39

// Bit order for esp_lcd_rgb_panel_config_t::data_gpio_nums:
// B0..B4 (DB1..DB5), G0..G5 (DB6..DB11), R0..R4 (DB13..DB17)
#define PIN_LCD_B0          38
#define PIN_LCD_B1          48
#define PIN_LCD_B2          47
#define PIN_LCD_B3          21
#define PIN_LCD_B4          14

#define PIN_LCD_G0          13
#define PIN_LCD_G1          12
#define PIN_LCD_G2          11
#define PIN_LCD_G3          10
#define PIN_LCD_G4          9
#define PIN_LCD_G5          8

#define PIN_LCD_R0          18
#define PIN_LCD_R1          17
#define PIN_LCD_R2          7
#define PIN_LCD_R3          6
#define PIN_LCD_R4          5

// --- AW9523B Port Pins (0..7 = P0_0..P0_7, 8..15 = P1_0..P1_7) ---
#define AW_PIN_BTN_EXT      0      // P0_0 (J3, active LOW)
#define AW_PIN_DATA3        1      // P0_1 (J8 pin 3)
#define AW_PIN_DATA4        2      // P0_2 (J8 pin 4)

#define AW_PIN_LCD_CS       8      // P1_0
#define AW_PIN_LCD_SCK      9      // P1_1
#define AW_PIN_LCD_SDA      10     // P1_2
#define AW_PIN_LCD_RST      11     // P1_3
#define AW_PIN_TP_RST       12     // P1_4
#define AW_PIN_DATA1        13     // P1_5 (J7 pin 3)
#define AW_PIN_DATA2        14     // P1_6 (J7 pin 4)
```

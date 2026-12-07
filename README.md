# NosHub

Universal wall/desk smart-home control and UPS monitoring panel built around **`ESP32-S3-WROOM-1U-N16R8`** (external U.FL antenna), a 4-inch IPS touch display **`ER-TFT040-3`** (`480×480` RGB565 + `GT911` capacitive touch), and a **`PCF8574T`** 8-bit I²C GPIO expander.

KiCad 10 Hierarchical Schematics:
- **Root sheet:** [`hardware/NosHub.kicad_sch`](hardware/NosHub.kicad_sch)
- **3.3V Synchronous Buck Regulator:** [`hardware/TLV62569.kicad_sch`](hardware/TLV62569.kicad_sch) (`TLV62569DBVR`, `+5V → +3V3`, `2 A`)
- **Constant-Current Boost Driver:** [`hardware/MT9284.kicad_sch`](hardware/MT9284.kicad_sch) (`MT9284-28J`, `CC_OUT+` / `CC_OUT-`)

---

## 1. Bill of Materials (BOM)

### Integrated Circuits & Semiconductors

| Ref | Sheet | Part / Value | Package / Footprint | Description |
| :--- | :---: | :--- | :--- | :--- |
| `U1` | Root | `ESP32-S3-WROOM-1U-N16R8` | `RF_Module:ESP32-S3-WROOM-1U` | Main MCU (16 MB Flash, 8 MB Octal PSRAM, external U.FL antenna, Wi-Fi/BLE, RGB LCD DMA, USB, I²S) |
| `U2` | Root | `VEML7700-TR` | `NosSense:VEML7700` | Digital ambient light sensor (`0x10`), side-view (mounted at top PCB edge) |
| `U3` | Root | `LM75A` | `SOIC-8_3.9x4.9mm_P1.27mm` | Onboard I²C digital temperature sensor (`0x48`, `A0=A1=A2=GND`) |
| `U4` | Root | `PCF8574T` | `SOIC-16W_7.5x10.3mm_P1.27mm` | 8-bit I²C GPIO expander (`0x20`, `A0=A1=A2=GND`) |
| `U5` | `MT9284` | `MT9284-28J` | `SOT-23-6` | 1.2 MHz constant-current boost WLED driver (`31.5 mA` @ `~15 V`, built-in `28 V` OVP, `104 mV` FB, direct PWM) |
| `U6` | `TLV62569` | `TLV62569DBVR` | `SOT-23-5` | `3.32 V`, `2 A`, `1.5 MHz` synchronous buck converter (`+5V → +3V3`, pin-compatible w/ `SY8088` / `MT3410L`) |
| `Q1` | Root | `IRLML6401` | `SOT-23` | Low-loss P-MOSFET power switchover for `PWR_5V` (~23 mV drop @ 0.5 A, blocks back-feed when `USB_VBUS` is present) |
| `D1` | Root | `SS24` | `D_SMA` | `USB-C` `VBUS` isolation Schottky diode (prevents `+5V` back-feed into PC USB port) |
| `D2` | `MT9284` | `SS14` | `D_SMA` | Boost rectifier Schottky diode (`40 V` `1 A`, safe margin above `28 V` OVP) |

### Inductors

| Ref | Sheet | Value / Part | Package / Footprint | Description |
| :--- | :---: | :--- | :--- | :--- |
| `L1` | `MT9284` | `10 µH` (`HPS0630-100MT`) | `L_6.3x6.3_H3` (`6.6×6.4×3.0 mm`) | Molded boost inductor (`5.5 A`) for display LED backlight |
| `L2` | `TLV62569` | `2.2 µH` (`0630 2R2`) | `L_6.3x6.3_H3` (`6.6×6.4×3.0 mm`) | Molded power inductor for `3.3 V` synchronous buck (`TLV62569`) |

### Resistors

| Ref | Sheet | Value | Package | Description |
| :--- | :---: | :---: | :---: | :--- |
| `R1` | Root | `10 kΩ` | `0603` | `ESP_EN` reset pull-up resistor to `+3V3` |
| `R2`, `R3` | Root | `5.1 kΩ` | `0603` | `USB-C` `CC1` and `CC2` pull-down resistors to `GND` (`5V` UFP sink) |
| `R4`, `R5` | Root | `2.2 kΩ` | `0603` | `I2C_SDA` (`R4`) and `I2C_SCL` (`R5`) pull-up resistors to `+3V3` |
| `R6` | Root | `10 kΩ` | `0603` | `Q1` (`IRLML6401`) gate pull-down to `GND` (enables `PWR_5V` when `USB_VBUS` is absent) |
| `R7` | Root | `10 kΩ` | `0603` | External button / `BOOT_IO0` (`ESP32 IO0`) pull-up to `+3V3` |
| `R8` | Root | `10 kΩ` *(DNP)* | `0603` | Optional pull-down to `GND` on `J8` (`GPIO38` / `DATA3`), leave unpopulated by default |
| `R9` | Root | `220 Ω` | `0603` | Series ESD / damping resistor for external button input (`J7`) |
| `R10` | Root | `22 Ω` | `0603` | Series damping resistor on `LCD_PCLK` (`IO42`, place close to `U1`) |
| `R11` | `MT9284` | `10 kΩ` | `0603` | `BL_PWM` (`IO45`) / `MT9284 EN` pull-down to `GND` (keeps backlight OFF at boot & `VDD_SPI = 3.3V`) |
| `R12` | `MT9284` | `3.3 Ω` *(or `3.6 Ω`)* | `0603` | LED current shunt (`104 mV / 3.3 Ω = 31.5 mA`; `3.6 Ω = 28.9 mA`) |
| `R13` | `TLV62569` | `68 kΩ` | `0603` | `TLV62569` feedback top resistor (`Vout = 0.6 × (1 + 68k/15k) = 3.32 V`) |
| `R14` | `TLV62569` | `15 kΩ` | `0603` | `TLV62569` feedback bottom resistor to `GND` |

### Capacitors

| Ref | Sheet | Value | Package | Description |
| :--- | :---: | :---: | :---: | :--- |
| `C1` | Root | `1 µF` | `0603` | `ESP_EN` power-on reset RC delay capacitor |
| `C2`, `C3` | Root | `100 nF` (`0603`), `22 µF` (`0805`) | `0603` + `0805` | `U1` (`ESP32-S3`) `+3V3` decoupling (`C2` placed right next to pin 2) |
| `C4` | Root | `22 µF` | `0805` | Main `+5V` input bulk capacitor (after `D1`/`Q1`) |
| `C5` | Root | `100 nF` | `0603` | `U2` (`VEML7700`) `+3V3` supply decoupling |
| `C6` | Root | `100 nF` | `0603` | `U3` (`LM75A`) `+3V3` supply decoupling |
| `C7`, `C8` | Root | `100 nF` (×2) | `0603` | `+3V3` HF decoupling on external I²C connectors `J3`, `J4` (`I2C_EXT`) |
| `C9` | Root | `100 nF` | `0603` | `U4` (`PCF8574T` `VDD`) `+3V3` decoupling |
| `C10`, `C11` | Root | `10 µF` (`0805`), `100 nF` (`0603`) | `0805` + `0603` | `J6` (`DATA2` / `HLK-LD2410B` radar) `+5V` bulk & HF decoupling |
| `C12` | Root | `100 nF` | `0603` | `+3V3` HF decoupling on `J5` (`DATA1` / `I2S_MIC`) |
| `C13` | Root | `10 nF` | `0603` | Hardware debounce & RF filter for external button `J7` (`BTN_BOOT`) |
| `C14`, `C16` | Root | `10 µF` (`0805`), `100 nF` (`0603`) | `0805` + `0603` | Display logic supply `VDD` decoupling (`J9` pin 36, `+3V3`) |
| `C15`, `C17` | Root | `4.7 µF` (`0603`), `100 nF` (`0603`) | `0603` + `0603` | Touch controller supply `TP-VCL` decoupling (`J9` pin 2, `+3V3`) |
| `C18`, `C19` | `MT9284` | `10 µF` (`0805`), `100 nF` (`0603`) | `0805` + `0603` | `MT9284` (`U5`) `+5V` input filter |
| `C20`, `C21` | `MT9284` | `10 µF` (`50V 1206`), `100 nF` (`50V 0603`) | `1206` + `0603` | `MT9284` (`U5`) `CC_OUT+` boost output filter |
| `C22`, `C23` | `TLV62569` | `10 µF` (`0805`), `100 nF` (`0603`) | `0805` + `0603` | `TLV62569` (`U6`) `+5V` input bulk & HF bypass capacitors |
| `C24` | `TLV62569` | `10 pF` (`50V`) | `0603` | `TLV62569` (`U6`) feedforward capacitor (`Cff`) across `R13` for fast Wi-Fi transient response |
| `C25`, `C26` | `TLV62569` | `22 µF` (`0805`), `100 nF` (`0603`) | `0805` + `0603` | `TLV62569` (`U6`) `+3V3` output bulk & HF bypass capacitors |

---

## 2. Connectors & Service Jumpers

| Ref | Schematic Label | Connector Type / Footprint | Pinout | Purpose |
| :--- | :--- | :--- | :--- | :--- |
| **`J1`** | `USB-C` | `USB_C_Receptacle_HRO_TYPE-C-31-M-12` | USB 2.0 Type-C (`VBUS → D1 → +5V`, `D-`, `D+`, `CC1/CC2`) | Firmware flashing & debugging via native USB-JTAG/CDC + dev power |
| **`J2`** | `PWR_5V` | **JST PH 2.0mm 2-pin SMD Horizontal** (`S2B-PH-SM4-TB`) | `1: +5V_EXT` *(via `Q1 IRLML6401`)*<br>`2: GND` | Primary `5 V` DC power input (from PSU or external UPS board, low-loss ~23 mV drop) |
| **`J3`, `J4`** | `I2C_EXT` | **JST 1.25mm (PicoBlade) 4-pin SMD Horizontal** (`53261-0471`) ×2 | `1: GND`<br>`2: +3V3`<br>`3: I2C_SDA` (`IO16`)<br>`4: I2C_SCL` (`IO15`) | Dual external I²C ports: sensors (`SHT31`, etc.) & external UPS board (`BQ76952`, `SC8886`, `SC8815`) |
| **`J5`** | `DATA1` *(I2S_MIC)* | **JST 1.25mm (PicoBlade) 5-pin SMD Horizontal** (`53261-0571`) | `1: +3V3`<br>`2: GND`<br>`3: GPIO3` *(I2S_DIN)*<br>`4: GPIO2` *(I2S_WS)*<br>`5: GPIO1` *(I2S_BCLK)* | General-purpose 3× ESP32 GPIO (e.g., digital `I2S` MEMS microphone `INMP441` / `ICS-43434`) |
| **`J6`** | `DATA2` *(HLK-LD2410B)* | **JST 1.25mm (PicoBlade) 5-pin SMD Horizontal** (`53261-0571`) | `1: EXP_P5` (`PCF8574T P5`)<br>`2: RX` (`IO44` ← Radar TX)<br>`3: TX` (`IO43` → Radar RX)<br>`4: GND`<br>`5: +5V` | General-purpose 2× ESP32 UART/GPIO + 1× `PCF8574T` I/O + `+5V` (e.g., `HLK-LD2410B` mmWave radar) |
| **`J7`** | `BTN_BOOT` | **JST 1.25mm (PicoBlade) 2-pin SMD Horizontal** (`53261-0271`) | `1: BOOT_IO0` *(via `R9 220Ω` to `ESP32 IO0`)*<br>`2: GND` | External enclosure user button (active `LOW`; hold at power-up/reset for `USB Download Boot`) |
| **`J8`** | `DATA3` | **JST 1.25mm (PicoBlade) 3-pin SMD Horizontal** (`53261-0371`) | `1: GND`<br>`2: +3V3`<br>`3: GPIO38` | Fast direct ESP32 GPIO: `1-Wire` (`DS18B20`), hardware PWM fan control, `WS2812` LEDs, `UART`, or `I2S_DOUT` |
| **`J9`** | `ER-TFT040-3` | `FPC-40 0.5mm Horizontal` (`Hirose_FH12-40S-0.5SH_1x40-1MP`) | Reversed ER-TFT040-3 40-pin FPC (`40..1` for bottom-contact cable folded to PCB back: `J9` pin 40 = Display pin 1, `J9` pin 1 = Display pin 40) | Display panel (`ST7701S` RGB565 + `GT911` touch + backlight) |
| **`JP1`** | `RST` | `SolderJumper-2` (`Open`) | `1: GND`, `2: ESP_EN` | Tweezer service pads — hardware reset for `ESP32-S3` |
| **`JP2`** | `BOOT` | `SolderJumper-2` (`Open`) | `1: GND`, `2: BOOT_IO0` (`IO0`) | Tweezer service pads — forces `USB Download Boot` mode at power-up |
| **`JP3`** | `5V_CC_ISO` (`MT9284`) | `SolderJumper-2` (`Open`) | `1: +5V`, `2: CC_VIN_5V` | Isolates `MT9284` boost input from `+5V` bus for standalone bring-up |
| **`JP4`** | `CC_OUT+_ISO` (`MT9284`) | `SolderJumper-2` (`Open`) | `1: CC_OUT+` (driver), `2: CC_OUT+` (load) | Isolates `MT9284` positive output from load (`J9`) |
| **`JP5`** | `CC_OUT-_ISO` (`MT9284`) | `SolderJumper-2` (`Open`) | `1: CC_OUT-` (shunt), `2: CC_OUT-` (load) | Isolates `MT9284` current-sense return from load (`J9`) |
| **`JP6`** | `5V_3V3_ISO` (`TLV62569`) | `SolderJumper-2` (`Open`) | `1: +5V`, `2: U6 VIN` | Isolates `TLV62569` buck input from `+5V` bus for standalone bring-up |
| **`JP7`** | `3V3_ISO` (`TLV62569`) | `SolderJumper-2` (`Open`) | `1: U6 VOUT`, `2: +3V3` | Isolates `TLV62569` `+3V3` output from main board until verified |
| **`NT1`** | `NetTie_2` | `NetTie-2_SMD_Pad0.5mm` | `PWR_USB_VBUS ↔ USB_VBUS_SENSE` | Single-point netclass tie (`Power` → `Q1` gate sense) |

### Debug & Bring-Up Test Pads (`NosInputOutput:TestPoint_Pad_1.0x1.0mm`)

- **Root sheet (`TP1`–`TP10`):**
  - I²C (`R4`/`R5`): `TP1` (`I2C_SCL`), `TP2` (`I2C_SDA`)
  - Power: `TP3` (`GND`), `TP4` (`+5V`)
  - `DATA1` (`J5`): `TP5` (`GPIO3`), `TP6` (`GPIO2`), `TP7` (`GPIO1`)
  - `DATA2` (`J6`): `TP8` (`RX`), `TP9` (`TX`)
  - `DATA3` (`J8`): `TP10` (`GPIO38`)
- **`MT9284` (CC Boost, `TP11`–`TP13`):** `TP11` (`CC_VIN_5V`), `TP12` (`CC_OUT+`), `TP13` (`CC_OUT-`) — converter side of `JP3`/`JP4`/`JP5`.
- **`TLV62569` (3.3V Buck, `TP14`):** `TP14` (`+3V3`) — converter side of `JP7`.

### Power Converter Design Notes

- **`TLV62569DBVR` (`U6`, `+5V → +3V3` 2 A 1.5 MHz Synchronous Buck):**
  - Feedback reference: `V_FB = 0.6 V` (±1.5% typ)
  - Output voltage divider: `V_OUT = V_FB × (1 + R13 / R14) = 0.6 × (1 + 68 kΩ / 15 kΩ) = 3.320 V` (+0.6%)
  - `R14 = 15 kΩ ≤ 200 kΩ` (TI recommendation; divider current `3.32 V / 83 kΩ = 40 µA`)
  - `C24` (`10 pF` across `R13`): feedforward (`Cff`) for fast Wi-Fi load transients
  - `L2 = 2.2 µH` (`0630` molded), `Cin = C22 10 µF + C23 100 nF`, `Cout = C25 22 µF + C26 100 nF`
  - Pin-to-pin compatible `SOT-23-5` alternatives: `MT3410L`, `SY8088`
- **`MT9284-28J` (`U5`, 1.2 MHz Constant-Current Boost WLED Driver):**
  - Feedback reference: `V_FB = 104 mV` (`0.104 V` typ)
  - LED current shunt: `I_LED = V_FB / R12 = 0.104 V / 3.3 Ω = 31.5 mA` (alt: `3.6 Ω` → `28.9 mA`), `P_R12 = I_LED² × R12 = 3.3 mW`
  - Target load (`ER-TFT040-3`): 5S2P WLEDs, `Vf = 15 V` typ (`16 V` max), `If = 30–40 mA`
  - Built-in `28 V` OVP on Pin 5 (`OV`) → `D2` (`SS14`, `40 V`) has >12 V margin
  - Direct PWM dimming on Pin 4 (`EN` / `BL_PWM`): `20 kHz – 1 MHz`, with `R11` (`10 kΩ`) pull-down to `GND`

---

## 3. Firmware Pinout Reference

### 3.1. `ESP32-S3-WROOM-1U-N16R8` (`U1`) Pin Allocation

> **Important notes for ESP-IDF / Arduino configuration:**
> - **`GPIO35`, `GPIO36`, `GPIO37`** are used internally by the **8 MB Octal PSRAM** inside `ESP32-S3-WROOM-1U-N16R8` — **never initialize or toggle them in firmware!**
> - Native USB uses **`GPIO19` (`D-`)** and **`GPIO20` (`D+`)**. Enable `USB CDC On Boot` for serial logging over USB, since `U0TXD`/`U0RXD` (`IO43`/`IO44`) are dedicated to the `HLK-LD2410B` radar UART.

| GPIO | Net Name | Connection / Firmware Role | Notes |
| :---: | :--- | :--- | :--- |
| `IO0` | `BOOT_IO0` | `J7 (BTN_BOOT)` + `JP2 (BOOT)` service pads | User button (active `LOW`, `R7 10k` pull-up + `C13 10n`) & Download Boot strapping pin |
| `IO1` | `GPIO1` | `J5 (DATA1)` pin 5 *(e.g. I2S `BCLK`)* | Direct ESP32 GPIO |
| `IO2` | `GPIO2` | `J5 (DATA1)` pin 4 *(e.g. I2S `WS`)* | Direct ESP32 GPIO |
| `IO3` | `GPIO3` | `J5 (DATA1)` pin 3 *(e.g. I2S `DIN`)* | Direct ESP32 GPIO |
| `IO4` | `TP_INT` | `GT911` touch (`J9` pin 6) | Touch interrupt input (also sampled by `GT911` during `TP_RST` release to select I²C address) |
| `IO5` | `DB17` | RGB565 **`R4`** (Red MSB, `J9` pin 8) | `data_gpio_nums[15]` |
| `IO6` | `DB16` | RGB565 **`R3`** (`J9` pin 9) | `data_gpio_nums[14]` |
| `IO7` | `DB15` | RGB565 **`R2`** (`J9` pin 10) | `data_gpio_nums[13]` |
| `IO8` | `DB11` | RGB565 **`G5`** (Green MSB, `J9` pin 14) | `data_gpio_nums[10]` |
| `IO9` | `DB9` | RGB565 **`G3`** (`J9` pin 16) | `data_gpio_nums[8]` |
| `IO10` | `DB8` | RGB565 **`G2`** (`J9` pin 17) | `data_gpio_nums[7]` |
| `IO11` | `DB7` | RGB565 **`G1`** (`J9` pin 18) | `data_gpio_nums[6]` |
| `IO12` | `DB6` | RGB565 **`G0`** (Green LSB, `J9` pin 19) | `data_gpio_nums[5]` |
| `IO13` | `DB5` | RGB565 **`B4`** (Blue MSB, `J9` pin 20) | `data_gpio_nums[4]` |
| `IO14` | `DB4` | RGB565 **`B3`** (`J9` pin 21) | `data_gpio_nums[3]` |
| `IO15` | `I2C_SCL` | System `I2C` SCL (`2.2k` pull-up `R5`) | `VEML7700`, `LM75A`, `PCF8574T`, `GT911`, `J3`, `J4` |
| `IO16` | `I2C_SDA` | System `I2C` SDA (`2.2k` pull-up `R4`) | `VEML7700`, `LM75A`, `PCF8574T`, `GT911`, `J3`, `J4` |
| `IO17` | `DB14` | RGB565 **`R1`** (`J9` pin 11) | `data_gpio_nums[12]` |
| `IO18` | `DB13` | RGB565 **`R0`** (Red LSB, `J9` pin 12) | `data_gpio_nums[11]` |
| `IO19` | `USB_D-` | `J1` USB-C `D-` | Native USB Serial/JTAG |
| `IO20` | `USB_D+` | `J1` USB-C `D+` | Native USB Serial/JTAG |
| `IO21` | `DB3` | RGB565 **`B2`** (`J9` pin 22) | `data_gpio_nums[2]` |
| `IO35..37` | *NC* | *Internal Octal PSRAM bus* | **Do not use!** |
| `IO38` | `GPIO38` | `J8 (DATA3)` pin 3 | Fast direct GPIO (non-strapping; optional `R8` DNP pad) |
| `IO39` | `LCD_HS` | RGB `HSYNC` (`J9` pin 26) | Horizontal sync |
| `IO40` | `LCD_VS` | RGB `VSYNC` (`J9` pin 27) | Vertical sync |
| `IO41` | `LCD_DE` | RGB `DE` (`J9` pin 28) | Data Enable |
| `IO42` | `LCD_PCLK` | RGB `PCLK` via `R10 (22 Ω)` (`J9` pin 29) | Pixel clock |
| `IO43` | `TX` | `J6 (DATA2)` pin 3 *(e.g. Radar UART `RX`)* | Direct ESP32 GPIO / `U0TXD` |
| `IO44` | `RX` | `J6 (DATA2)` pin 2 *(e.g. Radar UART `TX`)* | Direct ESP32 GPIO / `U0RXD` |
| `IO45` | `BL_PWM` | `MT9284` sheet `BL_PWM` (`EN` pin) | Active `HIGH` / PWM `20 kHz – 1 MHz` (`LOW` = OFF at boot via `10k` `R11`) |
| `IO46` | `DB10` | RGB565 **`G4`** (`J9` pin 15) | `data_gpio_nums[9]` *(strapping input, internal WPD; safe on High-Z ST7701S input)* |
| `IO47` | `DB2` | RGB565 **`B1`** (`J9` pin 23) | `data_gpio_nums[1]` |
| `IO48` | `DB1` | RGB565 **`B0`** (Blue LSB, `J9` pin 24) | `data_gpio_nums[0]` |

*(Display 18-bit LSB lines `DB0` (`J9` pin 25) and `DB12` (`J9` pin 13) are tied directly to `GND` on the PCB for clean 16-bit RGB565 operation).*

---

### 3.2. I²C Bus Devices (`SDA = IO16`, `SCL = IO15`, `100 kHz`)

| 7-bit Address | Device | Function |
| :---: | :--- | :--- |
| **`0x10`** | `VEML7700` (`U2`) | Ambient light sensor for automatic backlight control |
| **`0x20`** | `PCF8574T` (`U4`) | 8-bit I²C GPIO expander (`A0 = A1 = A2 = GND`, `~INT` NC) |
| **`0x48`** | `LM75A` (`U3`) | Onboard PCB temperature sensor (`A0 = A1 = A2 = GND`, `O.S.` NC) |
| **`0x5D`** *(or `0x14`)* | `GT911` (`J9`) | Capacitive touch controller on `ER-TFT040-3` (`INT = IO4`, `RST = PCF8574T P4`) |
| *External* | `J3`, `J4` (`I2C_EXT`) | External sensors (`SHT31 = 0x44`) & future UPS board (`BQ76952 = 0x08`, `SC8886 = 0x6B`, `SC8815 = 0x74`) |

---

### 3.3. `PCF8574T` (`U4`, Address `0x20`) Channel Allocation

> **Initialization note:** `PCF8574T` has quasi-bidirectional I/O pins (all default `HIGH` at power-up). Write `1` to a bit to use it as an input (e.g., reading `EXP_P5` / `LD2410B OUT`), or `0`/`1` to drive outputs.

| `PCF8574T` Port | SOIC-16W Pin | Net Name | Firmware Direction | Function |
| :---: | :---: | :--- | :---: | :--- |
| **`P0`** | `4` | `LCD_SPI_CS` | Output | `ST7701S` init Chip Select (3-wire 9-bit SPI bit-bang at startup) |
| **`P1`** | `5` | `LCD_SPI_SCK` | Output | `ST7701S` init Serial Clock |
| **`P2`** | `6` | `LCD_SPI_SDA` | Output | `ST7701S` init Serial Data (MOSI) |
| **`P3`** | `7` | `LCD_RST` | Output | `ST7701S` hardware reset (active `LOW`) |
| **`P4`** | `9` | `TP_RST` | Output | `GT911` touch hardware reset (active `LOW`) |
| **`P5`** | `10` | `EXP_P5` | Input / Output | `J6 (DATA2)` pin 1 (e.g., `HLK-LD2410B` `OUT` or general-purpose I/O) |
| `P6..P7` | `11..12` | *NC* | — | 2 spare channels |

---

### 3.4. Ready-to-Use Firmware Header (`board_pins.h`)

```cpp
#pragma once

// --- I2C Bus ---
#define PIN_I2C_SCL         15
#define PIN_I2C_SDA         16

#define I2C_ADDR_VEML7700   0x10
#define I2C_ADDR_PCF8574    0x20   // A0 = A1 = A2 = GND
#define I2C_ADDR_LM75A      0x48   // A0 = A1 = A2 = GND
#define I2C_ADDR_GT911      0x5D   // or 0x14 depending on PIN_TP_INT state during TP_RST release

// --- Touch Interrupt & Backlight Enable ---
#define PIN_TP_INT          4
#define PIN_BL_PWM          45     // HIGH / PWM (20 kHz - 1 MHz) = Backlight ON, LOW = OFF (MT9284 EN)

// --- User Button / Boot Pin (J7: BTN_BOOT, active LOW) ---
#define PIN_BTN_USER        0      // GPIO0 (BOOT_IO0)

// --- Fast Direct Expansion (J8: DATA3) ---
#define PIN_DATA3           38

// --- I2S MEMS Microphone (J5: DATA1) ---
#define PIN_I2S_BCLK        1
#define PIN_I2S_WS          2
#define PIN_I2S_DIN         3

// --- HLK-LD2410B Radar UART (J6: DATA2) ---
#define PIN_LD2410_TX       43     // ESP32 TX -> Radar RX (pin 3)
#define PIN_LD2410_RX       44     // ESP32 RX <- Radar TX (pin 2)

// --- ER-TFT040-3 16-bit RGB565 Interface (J9) ---
#define PIN_LCD_PCLK        42
#define PIN_LCD_DE          41
#define PIN_LCD_VSYNC       40
#define PIN_LCD_HSYNC       39

// Bit order for esp_lcd_rgb_panel_config_t::data_gpio_nums:
// B0..B4 (DB1..DB5), G0..G5 (DB6..DB11), R0..R4 (DB13..DB17)
#define PIN_LCD_B0          48
#define PIN_LCD_B1          47
#define PIN_LCD_B2          21
#define PIN_LCD_B3          14
#define PIN_LCD_B4          13

#define PIN_LCD_G0          12
#define PIN_LCD_G1          11
#define PIN_LCD_G2          10
#define PIN_LCD_G3          9
#define PIN_LCD_G4          46
#define PIN_LCD_G5          8

#define PIN_LCD_R0          18
#define PIN_LCD_R1          17
#define PIN_LCD_R2          7
#define PIN_LCD_R3          6
#define PIN_LCD_R4          5

// --- PCF8574T Port Pins (0..7 = P0..P7) ---
#define PCF_PIN_LCD_CS      0      // P0
#define PCF_PIN_LCD_SCK     1      // P1
#define PCF_PIN_LCD_SDA     2      // P2
#define PCF_PIN_LCD_RST     3      // P3
#define PCF_PIN_TP_RST      4      // P4
#define PCF_PIN_DATA2_IO    5      // P5 (J6 DATA2 pin 1, e.g. HLK-LD2410B OUT)
```

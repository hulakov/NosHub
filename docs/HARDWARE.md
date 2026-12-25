# NosHub — Hardware Reference & Pinout

Complete hardware documentation (BOM, connectors, jumpers, test pads, power design notes, I²C addresses, and firmware pin definitions) for **NosHub**.  
Back to project overview: [`README.md`](../README.md)

KiCad 10 Hierarchical Schematics:
- **Root sheet:** [`hardware/NosHub.kicad_sch`](../hardware/NosHub.kicad_sch)
- **3.3V Synchronous Buck Regulator:** [`hardware/TLV62569.kicad_sch`](../hardware/TLV62569.kicad_sch) (`TLV62569DBVR`, `+5V → +3V3`, `2 A`)
- **Constant-Current Boost Driver:** [`hardware/MT9284.kicad_sch`](../hardware/MT9284.kicad_sch) (`MT9284-28J`, `CC_OUT+` / `CC_OUT-`)

Display Documentation & Assets (`ER-TFT040-3`):
- **4.0" 480×480 IPS TFT Module (`ER-TFT040-3`):** [`docs/ER-TFT040/ER-TFT040-3_Datasheet.pdf`](ER-TFT040/ER-TFT040-3_Datasheet.pdf)
- **LCD Driver (`ST7701` / `ST7701S`):** [`docs/ER-TFT040/ST7701.pdf`](ER-TFT040/ST7701.pdf)
- **Capacitive Touch Controller (`GT911`):** [`docs/ER-TFT040/GT911.pdf`](ER-TFT040/GT911.pdf)
- **3D Mechanical CAD Model:** [`docs/ER-TFT040/ER-TFT040-3-6011.STEP`](ER-TFT040/ER-TFT040-3-6011.STEP)
- **ESP32 Reference Init & Demo Code:** [`docs/ER-TFT040/ER-TFT040-3_ESP32_Tutorial/`](ER-TFT040/ER-TFT040-3_ESP32_Tutorial/)

---

## 1. Bill of Materials (BOM)

### Integrated Circuits & Semiconductors

| Ref | Sheet | Part / Value | Package / Footprint | Description |
| :--- | :---: | :--- | :--- | :--- |
| `U1` | Root | `ESP32-S3-WROOM-1U-N16R8` | `PCM_Espressif:ESP32-S3-WROOM-1U` | Main MCU (16 MB Flash, 8 MB Octal PSRAM, external U.FL antenna, Wi-Fi/BLE, RGB LCD DMA, USB, I²S) |
| `U2` | Root | `PCF8574T` | `SOIC-16W_7.5x10.3mm_P1.27mm` | 8-bit I²C GPIO expander (`0x20`, `A0=A1=A2=GND`) |
| `U3` | Root | `VEML7700-TR` | `NosSense:VEML7700` | Digital ambient light sensor (`0x10`), side-view (mounted at top PCB edge) |
| `U4` | Root | `LM75A` | `SOIC-8_3.9x4.9mm_P1.27mm` | Onboard I²C digital temperature sensor (`0x48`, `A0=A1=A2=GND`) |
| `U5` | `MT9284` | `MT9284-28J` | `SOT-23-6` | 1.2 MHz constant-current boost WLED driver (`31.5 mA` @ `~15 V`, built-in `28 V` OVP, `104 mV` FB, direct PWM) |
| `U6` | `TLV62569` | `TLV62569DBVR` | `SOT-23-5` | `3.32 V`, `2 A`, `1.5 MHz` synchronous buck converter (`+5V → +3V3`, pin-compatible w/ `SY8088` / `MT3410L`) |
| `U7` | Root | `DRV2605LDGS` | `TSSOP-10_3x3mm_P0.5mm` | I²C haptic driver for LRA/ERM motors (`0x5A`, `EN` tied to `+3V3`, `IN/TRIG` tied to `GND`) |
| `Q1` | Root | `IRLML6401` | `SOT-23` | Low-loss P-MOSFET power switchover for `PWR_5V` (~23 mV drop @ 0.5 A, blocks back-feed when `USB_VBUS` is present) |
| `D1` | Root | `SS24` | `D_SMA` | `USB-C` `VBUS` isolation Schottky diode (prevents `+5V` back-feed into PC USB port) |
| `D2` | `MT9284` | `SS14` | `D_SMA` | Boost rectifier Schottky diode (`40 V` `1 A`, safe margin above `28 V` OVP) |
| `D3` | Root | `LED_5V` | `LED_0805_2012Metric` | Power `+5V` debug LED (Red/Blue, `~1.3 mA` via `R14`) |
| `D4` | `TLV62569` | `LED_3V3` | `LED_0805_2012Metric` | Power `+3V3` buck output debug LED (Green, `~1.2 mA` via `R15`, before `JP7`) |
| `D5` | Root | `LED_STAT` | `LED_0805_2012Metric` | Status debug LED on `PCF8574T P6` (Yellow/White, active `LOW`, `~1.2 mA` via `R16`) |
| `D6` | Root | `LED_ERR` | `LED_0805_2012Metric` | Error/Aux debug LED on `PCF8574T P7` (Red/Orange, active `LOW`, `~1.2 mA` via `R17`) |

### Inductors

| Ref | Sheet | Value / Part | Package / Footprint | Description |
| :--- | :---: | :--- | :--- | :--- |
| `L1` | `MT9284` | `10 µH` (`HPS0630-100MT`) | `L_6.3x6.3_H3` (`6.6×6.4×3.0 mm`) | Molded boost inductor (`5.5 A`) for display LED backlight |
| `L2` | `TLV62569` | `2.2 µH` (`0630 2R2`) | `L_6.3x6.3_H3` (`6.6×6.4×3.0 mm`) | Molded power inductor for `3.3 V` synchronous buck (`TLV62569`) |

### Resistors

| Ref | Sheet | Value | Package | Description |
| :--- | :---: | :---: | :---: | :--- |
| `R1` | Root | `22 Ω` | `0603` | Series damping resistor on `LCD_PCLK` (`IO42`, placed close to `U1`) |
| `R2` | Root | `10 kΩ` | `0603` | External button / `BOOT_IO0` (`ESP32 IO0`) pull-up to `+3V3` |
| `R3` | Root | `220 Ω` | `0603` | Series ESD / damping resistor for external button input (`J3`) |
| `R4`, `R6` | Root | `2.2 kΩ` | `0603` | `I2C_SDA` (`R4`) and `I2C_SCL` (`R6`) pull-up resistors to `+3V3` |
| `R5` | Root | `10 kΩ` | `0603` | `ESP_EN` reset pull-up resistor to `+3V3` |
| `R7` | Root | `10 kΩ` | `0603` | `Q1` (`IRLML6401`) gate pull-down to `GND` (enables `PWR_5V` when `USB_VBUS` is absent) |
| `R8`, `R9` | Root | `5.1 kΩ` | `0603` | `USB-C` (`J8`) `CC1` (`R8`) and `CC2` (`R9`) pull-down resistors to `GND` (`5V` UFP sink) |
| `R10` | `MT9284` | `10 kΩ` | `0603` | `BL_PWM` (`IO45`) / `MT9284 EN` pull-down to `GND` (keeps backlight OFF at boot & `VDD_SPI = 3.3V`) |
| `R11` | `MT9284` | `3.3 Ω` *(or `3.6 Ω`)* | `0603` | LED current shunt (`104 mV / 3.3 Ω = 31.5 mA`; `3.6 Ω = 28.9 mA`) |
| `R12` | `TLV62569` | `68 kΩ` | `0603` | `TLV62569` feedback top resistor (`Vout = 0.6 × (1 + 68k/15k) = 3.32 V`) |
| `R13` | `TLV62569` | `15 kΩ` | `0603` | `TLV62569` feedback bottom resistor to `GND` |
| `R14` | Root | `2.2 kΩ` | `0603` | Current-limiting resistor for `+5V` debug LED (`D3`, `~1.3 mA`) |
| `R15` | `TLV62569` | `1 kΩ` | `0603` | Current-limiting resistor for `+3V3` debug LED (`D4`, `~1.2 mA`) |
| `R16` | Root | `1 kΩ` | `0603` | Current-limiting resistor for `LED_STAT` (`D5` to `+3V3`, `~1.2 mA`) |
| `R17` | Root | `1 kΩ` | `0603` | Current-limiting resistor for `LED_ERR` (`D6` to `+3V3`, `~1.2 mA`) |

### Capacitors

| Ref | Sheet | Value | Package | Description |
| :--- | :---: | :---: | :---: | :--- |
| `C1`, `C2` | Root | `100 nF` (`0603`), `22 µF` (`0805`) | `0603` + `0805` | `U1` (`ESP32-S3`) `+3V3` decoupling (`C1` placed right next to pin 2) |
| `C3`, `C4` | Root | `10 µF` (`0805`), `100 nF` (`0603`) | `0805` + `0603` | Display logic supply `VDD` decoupling (`J1` pin 36, `+3V3`) |
| `C5` | Root | `100 nF` | `0603` | `U2` (`PCF8574T` `VDD`) `+3V3` supply decoupling |
| `C6`, `C7` | Root | `4.7 µF` (`0603`), `100 nF` (`0603`) | `0603` + `0603` | Touch controller supply `TP-VCL` decoupling (`J1` pin 2, `+3V3`) |
| `C8` | Root | `100 nF` | `0603` | `+3V3` HF decoupling on `J4` (`DATA1` / `I2S_MIC`) |
| `C9` | Root | `22 µF` | `0805` | Main `+5V` input bulk capacitor (after `D1`/`Q1`) |
| `C10` | Root | `10 nF` | `0603` | Hardware debounce & RF filter for external button `J3` (`BTN_BOOT`) |
| `C11` | Root | `100 nF` | `0603` | `U3` (`VEML7700`) `+3V3` supply decoupling |
| `C12` | Root | `1 µF` | `0603` | `ESP_EN` power-on reset RC delay capacitor |
| `C13`, `C14` | Root | `10 µF` (`0805`), `100 nF` (`0603`) | `0805` + `0603` | `J5` (`DATA2` / `HLK-LD2410B` radar) `+5V` bulk & HF decoupling |
| `C15` | Root | `100 nF` | `0603` | `U4` (`LM75A`) `+3V3` supply decoupling |
| `C16`, `C17` | Root | `100 nF` (×2) | `0603` | `+3V3` HF decoupling on external I²C connectors `J7`, `J9` (`I2C_EXT`) |
| `C18`, `C19` | `MT9284` | `10 µF` (`50V 1206`), `100 nF` (`50V 0603`) | `1206` + `0603` | `MT9284` (`U5`) `CC_OUT+` boost output filter |
| `C20`, `C21` | `MT9284` | `10 µF` (`0805`), `100 nF` (`0603`) | `0805` + `0603` | `MT9284` (`U5`) `+5V` input filter |
| `C22` | `TLV62569` | `10 pF` (`50V`) | `0603` | `TLV62569` (`U6`) feedforward capacitor (`Cff`) across `R12` for fast Wi-Fi transient response |
| `C23`, `C24` | `TLV62569` | `22 µF` (`0805`), `100 nF` (`0603`) | `0805` + `0603` | `TLV62569` (`U6`) `+3V3` output bulk & HF bypass capacitors |
| `C25`, `C26` | `TLV62569` | `10 µF` (`0805`), `100 nF` (`0603`) | `0805` + `0603` | `TLV62569` (`U6`) `+5V` input bulk & HF bypass capacitors |
| `C27` | Root | `100 nF` | `0603` | `+5V` HF decoupling on `J6` (`I2S2_5V`) |
| `C28`, `C29` | Root | `1 µF`, `100 nF` | `0603` + `0603` | `U7` (`DRV2605L`) `+3V3` supply decoupling (`C29` placed close to `VDD`) |
| `C30` | Root | `1 µF` | `0603` | `U7` (`DRV2605L`) `REG` internal regulator output capacitor (placed close to pin 1) |

---

## 2. Connectors & Service Jumpers

| Ref | Schematic Label | Connector Type / Footprint | Pinout | Purpose |
| :--- | :--- | :--- | :--- | :--- |
| **`J1`** | `ER-TFT040-3` | `FPC-40 0.5mm Horizontal` (`Hirose_FH12-40S-0.5SH_1x40-1MP`) | Reversed ER-TFT040-3 40-pin FPC (`40..1` for bottom-contact cable folded to PCB back: `J1` pin 40 = Display pin 1, `J1` pin 1 = Display pin 40) | Display panel (`ST7701S` RGB565 + `GT911` touch + backlight) |
| **`J2`** | `PWR_5V` | **JST 1.25mm (PicoBlade) 2-pin SMD Horizontal** (`53261-0271`) | `1: +5V_EXT` *(via `Q1 IRLML6401`)*<br>`2: GND` | Primary `5 V` DC power input (from PSU or [`NosVolt`](#4-nosvolt-ups-board) UPS board, low-loss ~23 mV drop) |
| **`J3`** | `BTN_BOOT` | **JST 1.25mm (PicoBlade) 2-pin SMD Horizontal** (`53261-0271`) | `1: BOOT_IO0` *(via `R3 220Ω` to `ESP32 IO0`)*<br>`2: GND` | External enclosure user button (active `LOW`; hold at power-up/reset for `USB Download Boot`) |
| **`J4`** | `I2S1_3V3` *(INMP441)* | **JST 1.25mm (PicoBlade) 5-pin SMD Horizontal** (`53261-0571`) | `1: +3V3`<br>`2: GND`<br>`3: GPIO3` *(I2S_DIN)*<br>`4: GPIO2` *(I2S_WS)*<br>`5: GPIO1` *(I2S_BCLK)* | `3.3 V` I²S input / 3× ESP32 GPIO (e.g., `INMP441` / `ICS-43434` MEMS microphone, or rotary encoder) |
| **`J5`** | `UART` *(HLK-LD2410B)* | **JST 1.25mm (PicoBlade) 5-pin SMD Horizontal** (`53261-0571`) | `1: EXP_P5` (`PCF8574T P5`)<br>`2: RX` (`IO44` ← Radar TX)<br>`3: TX` (`IO43` → Radar RX)<br>`4: GND`<br>`5: +5V` | `5 V` UART + `PCF8574T` I/O (e.g., `HLK-LD2410B` mmWave radar, RS485/Modbus, or UART sensors) |
| **`J6`** | `I2S2_5V` *(MAX98357A / PWM)* | **JST 1.25mm (PicoBlade) 5-pin SMD Horizontal** (`53261-0571`) | `1: +5V`<br>`2: GND`<br>`3: GPIO38` *(I2S_DOUT / PWM)*<br>`4: GPIO2` *(I2S_WS, shared w/ `J4`)*<br>`5: GPIO1` *(I2S_BCLK, shared w/ `J4`)* | `5 V` I²S output (`MAX98357A` speaker amp, full-duplex `I2S0` w/ `J4`), hardware PWM fan (+ optional `TACH`), `WS2812`, or `1-Wire` |
| **`J7`, `J9`** | `I2C_EXT` | **JST 1.25mm (PicoBlade) 4-pin SMD Horizontal** (`53261-0471`) ×2 | `1: GND`<br>`2: +3V3`<br>`3: I2C_SDA` (`IO16`)<br>`4: I2C_SCL` (`IO15`) | Dual external I²C ports: sensors (`SHT31`, etc.) & [`NosVolt`](#4-nosvolt-ups-board) UPS board |
| **`J8`** | `USB-C` | `USB_C_Receptacle_HRO_TYPE-C-31-M-12` | USB 2.0 Type-C (`VBUS → D1 → +5V`, `D-`, `D+`, `CC1/CC2`) | Firmware flashing & debugging via native USB-JTAG/CDC + dev power |
| **`J10`** | `HAPTIC` | **JST 1.25mm (PicoBlade) 2-pin SMD Horizontal** (`53261-0271`) | `1: HAPT+` (`U7 OUT+`)<br>`2: HAPT-` (`U7 OUT-`) | External haptic motor (LRA or ERM), driven by `DRV2605L`; do not connect either pin to `GND` |
| **`JP1`** | `RST` | `SolderJumper-2` (`Open`) | `1: GND`, `2: ESP_EN` | Tweezer service pads — hardware reset for `ESP32-S3` |
| **`JP2`** | `BOOT` | `SolderJumper-2` (`Open`) | `1: GND`, `2: BOOT_IO0` (`IO0`) | Tweezer service pads — forces `USB Download Boot` mode at power-up |
| **`JP3`** | `CC_OUT+` (`MT9284`) | `SolderJumper-2` (`Open`) | `1: CC_OUT+` (driver), `2: CC_OUT+` (load) | Isolates `MT9284` positive output from load (`J1`) |
| **`JP4`** | `5V_CC` (`MT9284`) | `SolderJumper-2` (`Open`) | `1: +5V`, `2: CC_VIN_5V` | Isolates `MT9284` boost input from `+5V` bus for standalone bring-up |
| **`JP5`** | `CC_OUT-` (`MT9284`) | `SolderJumper-2` (`Open`) | `1: CC_OUT-` (shunt), `2: CC_OUT-` (load) | Isolates `MT9284` current-sense return from load (`J1`) |
| **`JP6`** | `5V_3V3` (`TLV62569`) | `SolderJumper-2` (`Open`) | `1: +5V`, `2: U6 VIN` | Isolates `TLV62569` buck input from `+5V` bus for standalone bring-up |
| **`JP7`** | `3V3` (`TLV62569`) | `SolderJumper-2` (`Open`) | `1: U6 VOUT`, `2: +3V3` | Isolates `TLV62569` `+3V3` output from main board until verified |

### Debug & Bring-Up Test Pads (`NosInputOutput:TestPoint_Pad_1.0x1.0mm`)

- **Root sheet (`TP1`–`TP6`):**
  - I²C: `TP2` (`I2C_SDA`), `TP5` (`I2C_SCL`)
  - Power: `TP1` (`+5V`), `TP4` (`GND`), `TP6` (`+3V3`)
  - Touch: `TP3` (`TP_INT`)
- **`MT9284` (CC Boost, `TP7`–`TP11`):** `TP7` (`CC+`), `TP8` (`CC_5V`), `TP9` (`CC_GND` local `GND`), `TP10` (`BL_PWM` `EN`/PWM input), `TP11` (`CC-`)
- **`TLV62569` (3.3V Buck, `TP12`–`TP14`):** `TP12` (`TLV_5V`), `TP13` (`TLV_3V`), `TP14` (`TLV_GND` local `GND`)

### Power Converter Design Notes

- **`TLV62569DBVR` (`U6`, `+5V → +3V3` 2 A 1.5 MHz Synchronous Buck):**
  - Feedback reference: `V_FB = 0.6 V` (±1.5% typ)
  - Output voltage divider: `V_OUT = V_FB × (1 + R12 / R13) = 0.6 × (1 + 68 kΩ / 15 kΩ) = 3.320 V` (+0.6%)
  - `R13 = 15 kΩ ≤ 200 kΩ` (TI recommendation; divider current `3.32 V / 83 kΩ = 40 µA`)
  - `C22` (`10 pF` across `R12`): feedforward (`Cff`) for fast Wi-Fi load transients
  - `L2 = 2.2 µH` (`0630` molded), `Cin = C25 10 µF + C26 100 nF`, `Cout = C23 22 µF + C24 100 nF`
  - Pin-to-pin compatible `SOT-23-5` alternatives: `MT3410L`, `SY8088`
- **`MT9284-28J` (`U5`, 1.2 MHz Constant-Current Boost WLED Driver):**
  - Feedback reference: `V_FB = 104 mV` (`0.104 V` typ)
  - LED current shunt: `I_LED = V_FB / R11 = 0.104 V / 3.3 Ω = 31.5 mA` (alt: `3.6 Ω` → `28.9 mA`), `P_R11 = I_LED² × R11 = 3.3 mW`
  - Target load (`ER-TFT040-3`): 5S2P WLEDs, `Vf = 15 V` typ (`16 V` max), `If = 30–40 mA`
  - Built-in `28 V` OVP on Pin 5 (`OV`) → `D2` (`SS14`, `40 V`) has >12 V margin
  - Direct PWM dimming on Pin 4 (`EN` / `BL_PWM`): `20 kHz – 1 MHz`, with `R10` (`10 kΩ`) pull-down to `GND`

---

## 3. Firmware Pinout Reference

### 3.1. `ESP32-S3-WROOM-1U-N16R8` (`U1`) Pin Allocation

> **Important notes for ESP-IDF / Arduino configuration:**
> - **`GPIO35`, `GPIO36`, `GPIO37`** are used internally by the **8 MB Octal PSRAM** inside `ESP32-S3-WROOM-1U-N16R8` — **never initialize or toggle them in firmware!**
> - Native USB uses **`GPIO19` (`D-`)** and **`GPIO20` (`D+`)**. Enable `USB CDC On Boot` for serial logging over USB, since `U0TXD`/`U0RXD` (`IO43`/`IO44`) are dedicated to the `HLK-LD2410B` radar UART.

| GPIO | Net Name | Connection / Firmware Role | Notes |
| :---: | :--- | :--- | :--- |
| `IO0` | `BOOT_IO0` | `J3 (BTN_BOOT)` + `JP2 (BOOT)` service pads | User button (active `LOW`, `R2 10k` pull-up + `C10 10n`) & Download Boot strapping pin |
| `IO1` | `GPIO1` | `J4 (I2S1_3V3)` & `J6 (I2S2_5V)` pin 5 *(shared I²S `BCLK`)* | Direct ESP32 GPIO |
| `IO2` | `GPIO2` | `J4 (I2S1_3V3)` & `J6 (I2S2_5V)` pin 4 *(shared I²S `WS`)* | Direct ESP32 GPIO |
| `IO3` | `GPIO3` | `J4 (I2S1_3V3)` pin 3 *(e.g. I²S `DIN`)* | Direct ESP32 GPIO |
| `IO4` | `TP_INT` | `GT911` touch (`J1` pin 6) | Touch interrupt input (also sampled by `GT911` during `TP_RST` release to select I²C address) |
| `IO5` | `DB17` | RGB565 **`R4`** (Red MSB, `J1` pin 8) | `data_gpio_nums[15]` |
| `IO6` | `DB16` | RGB565 **`R3`** (`J1` pin 9) | `data_gpio_nums[14]` |
| `IO7` | `DB15` | RGB565 **`R2`** (`J1` pin 10) | `data_gpio_nums[13]` |
| `IO8` | `DB11` | RGB565 **`G5`** (Green MSB, `J1` pin 14) | `data_gpio_nums[10]` |
| `IO9` | `DB9` | RGB565 **`G3`** (`J1` pin 16) | `data_gpio_nums[8]` |
| `IO10` | `DB8` | RGB565 **`G2`** (`J1` pin 17) | `data_gpio_nums[7]` |
| `IO11` | `DB7` | RGB565 **`G1`** (`J1` pin 18) | `data_gpio_nums[6]` |
| `IO12` | `DB6` | RGB565 **`G0`** (Green LSB, `J1` pin 19) | `data_gpio_nums[5]` |
| `IO13` | `DB5` | RGB565 **`B4`** (Blue MSB, `J1` pin 20) | `data_gpio_nums[4]` |
| `IO14` | `DB4` | RGB565 **`B3`** (`J1` pin 21) | `data_gpio_nums[3]` |
| `IO15` | `I2C_SCL` | System `I2C` SCL (`2.2k` pull-up `R6`) | `VEML7700`, `LM75A`, `PCF8574T`, `GT911`, `DRV2605L`, `J7`, `J9` |
| `IO16` | `I2C_SDA` | System `I2C` SDA (`2.2k` pull-up `R4`) | `VEML7700`, `LM75A`, `PCF8574T`, `GT911`, `DRV2605L`, `J7`, `J9` |
| `IO17` | `DB14` | RGB565 **`R1`** (`J1` pin 11) | `data_gpio_nums[12]` |
| `IO18` | `DB13` | RGB565 **`R0`** (Red LSB, `J1` pin 12) | `data_gpio_nums[11]` |
| `IO19` | `USB_D-` | `J8` USB-C `D-` | Native USB Serial/JTAG |
| `IO20` | `USB_D+` | `J8` USB-C `D+` | Native USB Serial/JTAG |
| `IO21` | `DB3` | RGB565 **`B2`** (`J1` pin 22) | `data_gpio_nums[2]` |
| `IO35..37` | *NC* | *Internal Octal PSRAM bus* | **Do not use!** |
| `IO38` | `GPIO38` | `J6 (I2S2_5V)` pin 3 *(I²S `DOUT` / Fan `PWM`)* | Fast direct GPIO (non-strapping) |
| `IO39` | `LCD_HS` | RGB `HSYNC` (`J1` pin 26) | Horizontal sync |
| `IO40` | `LCD_VS` | RGB `VSYNC` (`J1` pin 27) | Vertical sync |
| `IO41` | `LCD_DE` | RGB `DE` (`J1` pin 28) | Data Enable |
| `IO42` | `LCD_PCLK` | RGB `PCLK` via `R1 (22 Ω)` (`J1` pin 29) | Pixel clock |
| `IO43` | `TX` | `J5 (UART)` pin 3 *(e.g. Radar UART `RX`)* | Direct ESP32 GPIO / `U0TXD` |
| `IO44` | `RX` | `J5 (UART)` pin 2 *(e.g. Radar UART `TX`)* | Direct ESP32 GPIO / `U0RXD` |
| `IO45` | `BL_PWM` | `MT9284` sheet `BL_PWM` (`EN` pin) | Active `HIGH` / PWM `20 kHz – 1 MHz` (`LOW` = OFF at boot via `10k` `R10`) |
| `IO46` | `DB10` | RGB565 **`G4`** (`J1` pin 15) | `data_gpio_nums[9]` *(strapping input, internal WPD; safe on High-Z ST7701S input)* |
| `IO47` | `DB2` | RGB565 **`B1`** (`J1` pin 23) | `data_gpio_nums[1]` |
| `IO48` | `DB1` | RGB565 **`B0`** (Blue LSB, `J1` pin 24) | `data_gpio_nums[0]` |

*(Display 18-bit LSB lines `DB0` (`J1` pin 25) and `DB12` (`J1` pin 13) are tied directly to `GND` on the PCB for clean 16-bit RGB565 operation).*

---

### 3.2. I²C Bus Devices (`SDA = IO16`, `SCL = IO15`, `100 kHz`)

| 7-bit Address | Device | Function |
| :---: | :--- | :--- |
| **`0x10`** | `VEML7700` (`U3`) | Ambient light sensor for automatic backlight control |
| **`0x20`** | `PCF8574T` (`U2`) | 8-bit I²C GPIO expander (`A0 = A1 = A2 = GND`, `~INT` NC) |
| **`0x48`** | `LM75A` (`U4`) | Onboard PCB temperature sensor (`A0 = A1 = A2 = GND`, `O.S.` NC) |
| **`0x5A`** | `DRV2605L` (`U7`) | Haptic motor driver (`J10`); fixed address, so do not attach another `DRV2605L` to `J7`/`J9` |
| **`0x5D`** *(or `0x14`)* | `GT911` (`J1`) | Capacitive touch controller on `ER-TFT040-3` (`INT = IO4`, `RST = PCF8574T P4`) |
| *External* | `J7`, `J9` (`I2C_EXT`) | External sensors (`SHT31 = 0x44`) & `NosVolt` UPS board ([addresses](#42-nosvolt-ic-devices)) |

---

### 3.3. `PCF8574T` (`U2`, Address `0x20`) Channel Allocation

> **Initialization note:** `PCF8574T` has quasi-bidirectional I/O pins (all default `HIGH` at power-up). Write `1` to a bit to use it as an input (e.g., reading `EXP_P5` / `LD2410B OUT`), or `0`/`1` to drive outputs.

| `PCF8574T` Port | SOIC-16W Pin | Net Name | Firmware Direction | Function |
| :---: | :---: | :--- | :---: | :--- |
| **`P0`** | `4` | `LCD_SPI_CS` | Output | `ST7701S` init Chip Select (3-wire 9-bit SPI bit-bang at startup) |
| **`P1`** | `5` | `LCD_SPI_SCK` | Output | `ST7701S` init Serial Clock |
| **`P2`** | `6` | `LCD_SPI_SDA` | Output | `ST7701S` init Serial Data (MOSI) |
| **`P3`** | `7` | `LCD_RST` | Output | `ST7701S` hardware reset (active `LOW`) |
| **`P4`** | `9` | `TP_RST` | Output | `GT911` touch hardware reset (active `LOW`) |
| **`P5`** | `10` | `EXP_P5` | Input / Output | `J5 (UART)` pin 1 (e.g., `HLK-LD2410B` `OUT` or general-purpose I/O) |
| **`P6`** | `11` | `LED_STAT` | Output (Active `LOW`) | Debug status LED (`D5` + `R16 1k` to `+3V3`; `0` = ON, `1` = OFF at boot) |
| **`P7`** | `12` | `LED_ERR` | Output (Active `LOW`) | Debug error/aux LED (`D6` + `R17 1k` to `+3V3`; `0` = ON, `1` = OFF at boot) |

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
#define I2C_ADDR_DRV2605L   0x5A   // Haptic motor driver (fixed address)
#define I2C_ADDR_GT911      0x5D   // or 0x14 depending on PIN_TP_INT state during TP_RST release

// --- Touch Interrupt & Backlight Enable ---
#define PIN_TP_INT          4
#define PIN_BL_PWM          45     // HIGH / PWM (20 kHz - 1 MHz) = Backlight ON, LOW = OFF (MT9284 EN)

// --- User Button / Boot Pin (J3: BTN_BOOT, active LOW) ---
#define PIN_BTN_USER        0      // GPIO0 (BOOT_IO0)

// --- Fast Direct Expansion / I2S Output / Fan PWM (J6: I2S2_5V pin 3) ---
#define PIN_I2S_DOUT        38     // Shared pin 3 on J6 (also FAN_PWM / 1-Wire / WS2812)
#define PIN_FAN_PWM         38

// --- I2S MEMS Microphone & Shared I2S Clocks (J4: I2S1_3V3 & J6: I2S2_5V) ---
#define PIN_I2S_BCLK        1      // Shared pin 5 on J4 and J6
#define PIN_I2S_WS          2      // Shared pin 4 on J4 and J6
#define PIN_I2S_DIN         3      // J4 pin 3

// --- HLK-LD2410B Radar UART (J5: UART) ---
#define PIN_LD2410_TX       43     // ESP32 TX -> Radar RX (pin 3)
#define PIN_LD2410_RX       44     // ESP32 RX <- Radar TX (pin 2)

// --- ER-TFT040-3 16-bit RGB565 Interface (J1) ---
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
#define PCF_PIN_UART_IO     5      // P5 (J5 UART pin 1, e.g. HLK-LD2410B OUT)
#define PCF_PIN_LED_STAT    6      // P6 (Status debug LED D5, active LOW: 0 = ON, 1 = OFF)
#define PCF_PIN_LED_ERR     7      // P7 (Error/Aux debug LED D6, active LOW: 0 = ON, 1 = OFF)
```

---

## 4. NosVolt UPS Board

[`NosVolt`](https://github.com/hulakov/NosVolt) is a separate UPS and power board with no microcontroller of its own. NosHub powers from it and acts as its I²C controller: it shows the UPS state and sets charging, outputs and limits.

> **Status:** NosVolt 2.x is at the design stage. The hardware has not been built or tested, so check the NosVolt documentation before wiring.

| Parameter | Planned value |
| :--- | :--- |
| **Inputs** | `USB-C` PD (up to `20 V`, `100 W`) and DC (up to `20 V`, **not** `24 V`) |
| **Battery** | 2S–4S Li-ion or LiFePO4, with an external BMS |
| **Outputs** | 2 × `12 V` (`4 A` total), `USB-C` `45 W` (PD 3.0 / PPS, QC) |
| **Controller supply** | `5 V`, `1 A`, always on; this is what powers NosHub |

### 4.1. Wiring

| Cable | NosVolt | NosHub | Wires |
| :--- | :--- | :--- | :--- |
| Power | Controller supply, 2-pin | `J2` (`PWR_5V`) | `+5V`, `GND` |
| Data | I²C, 4-pin | `J7` or `J9` (`I2C_EXT`) | `GND`, `SDA` (`IO16`), `SCL` (`IO15`); NosVolt does not use `3V3` |
| Interrupt *(optional)* | Interrupt, 2-pin | `J4` (`I2S1_3V3`) | `INT` → pin 3 (`GPIO3`), `GND` → pin 2; leave pins 1, 4 and 5 unconnected |

- `GPIO3` can wake the `ESP32-S3` from deep sleep. While it is used for `INT`, `J4` cannot be used for a microphone. Without the interrupt cable, poll NosVolt over I²C.
- NosHub already has `2.2 kΩ` pull-ups (`R4`, `R6`), so leave the optional pull-ups on NosVolt unpopulated.
- Keep the bus at `100 kHz`, the limit of `PCF8574T`.

### 4.2. NosVolt I²C Devices

None of these addresses conflict with the NosHub devices in [section 3.2](#32-ic-bus-devices-sda--io16-scl--io15-100-khz). Do not use them for other sensors on `J7`/`J9`.

| 7-bit Address | Device | Function |
| :---: | :--- | :--- |
| **`0x21`** | `PCF8574T` | `12 V` channel switches, sleep mode, interrupt sources |
| **`0x22`** / **`0x23`** | `CH224A` | USB-C input: PD protocol, adapter limits, requested voltage |
| **`0x3C`** | `SW2303` | USB-C output: protocol, requested voltage, power limit |
| **`0x40`** | `INA3221` | Voltage and current of both `12 V` channels and the controller supply |
| **`0x49`**, **`0x4A`** | `LM75A` ×2 | Temperature near the charger and near the converters |
| **`0x6B`** | `SC8886` | Battery charger and power path: input, battery and `VSYS` readings, charge settings |
| **`0x74`** | `TPS55288` | USB-C output converter |
| **`0x75`** | `TPS55288` | `12 V` output converter |

### 4.3. Firmware Responsibilities

- **Battery switchover** and the `5 V` controller supply work without firmware. Charging and overheat shutdown do not.
- **Charging** starts only after the firmware sets the charge current. The charger's `175 s` watchdog stops charging if the firmware stops responding.
- **LiFePO4:** set the lower charge voltage *before* enabling charging (2S `7.3 V`, 3S `10.95 V`, 4S `14.6 V`). The charger defaults to Li-ion voltages.
- **Outputs** stay off after a complete power loss until the firmware sets up both `TPS55288` converters. They keep running through a NosHub restart.
- **USB-C output:** read the requested voltage from `SW2303` and set it on the `TPS55288` at `0x74`. `SW2303` does not raise an interrupt for a new request, so poll it.
- **Sleep mode** (`PCF8574T` `P4` high) takes both `TPS55288` off the bus and resets them. Configure them again after waking.

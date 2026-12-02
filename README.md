# NosHub

Universal wall/desk smart-home control and UPS monitoring panel built around **`ESP32-S3-WROOM-1`**, a 4-inch IPS touch display **`ER-TFT040-3`** (`480×480` RGB565 + `GT911` capacitive touch), and an **`AW9523BTQR`** I²C GPIO/LED expander.

KiCad 10 Hierarchical Schematics:
- **Root sheet:** [`hardware/NosHub.kicad_sch`](hardware/NosHub.kicad_sch)
- **`+5V → +3V3` Buck Converter:** [`hardware/MP2315.kicad_sch`](hardware/MP2315.kicad_sch) (`MP2315GJ`)
- **Constant-Current Boost Driver:** [`hardware/MC34063.kicad_sch`](hardware/MC34063.kicad_sch) (`MC34063AD`, `CC_OUT+` / `CC_OUT-`)

---

## 1. Bill of Materials (BOM)

### Integrated Circuits & Semiconductors

| Ref | Sheet | Part / Value | Package / Footprint | Description |
| :--- | :---: | :--- | :--- | :--- |
| `U1` | Root | `ESP32-S3-WROOM-1` *(`N16R8` rec.)* | `PCM_Espressif:ESP32-S3-WROOM-1` | Main MCU (16 MB Flash, 8 MB Octal PSRAM, Wi-Fi/BLE, RGB LCD DMA, USB, I²S) |
| `U2` | Root | `VEML7700` | `VEML7700:VEML7700-TOP` | Digital ambient light sensor (`0x10`), mounted lens-up |
| `U3` | Root | `LM75A` | `SOIC-8_3.9x4.9mm_P1.27mm` | Onboard I²C digital temperature sensor (`0x48`, `A0=A1=A2=GND`) |
| `U4` | Root | `AW9523BTQR` | `QFN-24-1EP_4x4mm_P0.5mm_EP2.7x2.7mm` | 16-channel I²C GPIO expander & 256-step constant-current LED driver (`0x58`) |
| `U5` | `MP2315` | `MP2315GJ` | `TSOT-23-8` | Synchronous step-down DC-DC converter (`+5V → +3V3`, 500 kHz, up to 3 A) |
| `U6` | `MC34063` | `MC34063AD` | `SOIC-8_3.9x4.9mm_P1.27mm` | Constant-current boost driver (`~32 mA` @ `~16 V`, `CC_OUT+` / `CC_OUT-`) |
| `Q1` | `MC34063` | `BSS138` | `SOT-23` | N-MOSFET enable/shutdown switch controlled by `BL_PWM` |
| `Q2` | Root | `IRLML6401` | `SOT-23` | Low-loss P-MOSFET power switchover for `PWR_5V` (~23 mV drop @ 0.5 A, blocks back-feed when `USB_VBUS` is present) |
| `D1` | Root | `SS24` | `D_SMA` | `USB-C` `VBUS` isolation Schottky diode (prevents `+5V` back-feed into PC USB port) |
| `D3` | `MC34063` | `US1M` | `D_SOD-123` | Low-leakage silicon ultrafast shutdown isolation diode (`Vfb` inhibit) |
| `D4` | `MC34063` | `SS14` | `D_SOD-123` | Boost rectifier Schottky diode |
| `D5` | `MC34063` | `20V Zener` *(`BZT52C20`)* | `D_SOD-123` | Open-load OVP clamp (`Vz + 1.25V ≈ 21.25 V` max on `CC_OUT+`) |

### Inductors

| Ref | Sheet | Value / Part | Package / Footprint | Description |
| :--- | :---: | :--- | :--- | :--- |
| `L1` | `MP2315` | `10 µH` (`HPS0630-100MT`) | `L_Changjiang_FXL0630` (`6.6×6.4×3.0 mm`) | Molded power inductor (`10 µH`, `5.5 A`) for `+3V3` buck stage |
| `L2` | `MC34063` | `47 µH` (`CD54-470`) | `L_Bourns_SDR0604` (`5.8×5.2×4.5 mm`) | Boost inductor (`0.72 A`) for display LED backlight |

### Resistors

| Ref | Sheet | Value | Package | Description |
| :--- | :---: | :---: | :---: | :--- |
| `R1` | Root | `10 kΩ` | `0603` | `ESP_EN` reset pull-up resistor to `+3V3` |
| `R2`, `R3` | Root | `5.1 kΩ` | `0603` | `USB-C` `CC1` and `CC2` pull-down resistors to `GND` (`5V` UFP sink) |
| `R4`, `R5` | Root | `2.2 kΩ` | `0603` | `I2C_SDA` (`R4`) and `I2C_SCL` (`R5`) pull-up resistors to `+3V3` |
| `R6` | Root | `10 kΩ` | `0603` | External button / `BOOT_IO0` (`ESP32 IO0`) pull-up to `+3V3` |
| `R7` | Root | `10 kΩ` | `0603` | `GPIO46` (`DATA3` / `J8`) pull-down to `GND` (strapping `IO46 = 0` for USB Download Boot) |
| `R8` | Root | `220 Ω` | `0603` | Series ESD / damping resistor for external button input (`J7`) |
| `R9` | Root | `22 Ω` | `0603` | Series damping resistor on `LCD_PCLK` (`IO42`, place close to `U1`) |
| `R10`, `R11` | `MP2315` | `100 kΩ`, `33 kΩ` | `0603` | `MP2315` `AAM` light-load threshold divider from `VCC` *(leave `R11` DNP to force fixed CCM)* |
| `R12` | `MP2315` | `100 kΩ` | `0603` | `MP2315` auto-enable pull-up from `EN/SYNC` to `VIN` |
| `R13` | `MP2315` | `10 Ω` *(or `0 Ω`)* | `0603` | Bootstrap series damping resistor (`SW` to `BST`) |
| `R14` | `MP2315` | `33 kΩ` | `0603` | Series COT feedback stability resistor into `FB` pin |
| `R15`, `R16` | `MP2315` | `100 kΩ` (1%) + `3.3 kΩ` | `0603` | Upper FB divider (`103.3 kΩ` total → `3.304 V`) |
| `R17` | `MP2315` | `33 kΩ` (1%) | `0603` | Lower FB divider to `GND` |
| `R18` | `MC34063` | `10 kΩ` | `0603` | `BL_PWM` (`IO45`) gate pull-down to `GND` (keeps backlight OFF at boot & `VDD_SPI = 3.3V`) |
| `R19` | `MC34063` | `10 kΩ` | `0603` | Pulls `Vfb > 1.25 V` via `D3` when `Q1` is OFF to inhibit `MC34063` |
| `R20` | `MC34063` | `0.47 Ω` (`1%` shunt) | `2512` | Peak switch current limit (`0.3 V / 0.47 Ω ≈ 0.64 A`) |
| `R21` | `MC34063` | `180 Ω` | `0603` | `MC34063` Darlington driver collector resistor (`DC` to `Ipk`) |
| `R22` | `MC34063` | `22 kΩ` | `0603` | Isolates `Vfb` (Pin 5) from `R23` so OVP Zener & shutdown pull-up act cleanly |
| `R23` | `MC34063` | `39 Ω` *(or `47 Ω`)* | `0603` | LED current shunt (`1.25 V / 39 Ω = 32.0 mA`; `47 Ω = 26.6 mA`) |
| `R24` | Root | `100 kΩ` | `0603` | `Q2` (`IRLML6401`) gate pull-down to `GND` (enables `PWR_5V` when `USB_VBUS` is absent) |

### Capacitors

| Ref | Sheet | Value | Package | Description |
| :--- | :---: | :---: | :---: | :--- |
| `C1` | Root | `1 µF` | `0603` | `ESP_EN` power-on reset RC delay capacitor |
| `C2`, `C3` | Root | `100 nF` (`0603`), `22 µF` (`0805`) | `0603` + `0805` | `U1` (`ESP32-S3`) `+3V3` decoupling (`C2` placed right next to pin 2) |
| `C4` | Root | `22 µF` | `0805` | Main `+5V` input bulk capacitor (after `D1`/`Q2`) |
| `C5` | Root | `100 nF` | `0603` | `U2` (`VEML7700`) `+3V3` supply decoupling |
| `C6` | Root | `100 nF` | `0603` | `U3` (`LM75A`) `+3V3` supply decoupling |
| `C7`, `C8` | Root | `100 nF` (×2) | `0603` | `+3V3` HF decoupling on external I²C connectors `J3`, `J4` (`I2C_EXT`) |
| `C9` | Root | `100 nF` | `0603` | `U4` (`AW9523BTQR` `VCC`) `+3V3` decoupling |
| `C10`, `C11` | Root | `10 µF` (`0805`), `100 nF` (`0603`) | `0805` + `0603` | `J6` (`DATA2` / `HLK-LD2410B` radar) `+5V` bulk & HF decoupling |
| `C12` | Root | `100 nF` | `0603` | `+3V3` HF decoupling on `J5` (`DATA1` / `I2S_MIC`) |
| `C13` | Root | `100 nF` | `0603` | Hardware debounce & RF filter for external button `J7` (`BTN_BOOT`) |
| `C14`, `C16` | Root | `10 µF` (`0805`), `100 nF` (`0603`) | `0805` + `0603` | Display logic supply `VDD` decoupling (`J9` pin 5, `+3V3`) |
| `C15`, `C17` | Root | `4.7 µF` (`0603`), `100 nF` (`0603`) | `0603` + `0603` | Touch controller supply `TP-VCL` decoupling (`J9` pin 39, `+3V3`) |
| `C18`, `C20` | `MP2315` | `22 µF` (`0805`), `100 nF` (`0603`) | `0805` + `0603` | `MP2315` `+5V` input filter (place tight to `IN` & `GND`) |
| `C19` | `MP2315` | `100 nF` *(0.1–1 µF)* | `0603` | `MP2315` internal `VCC` LDO bypass capacitor |
| `C21` | `MP2315` | `100 nF` (`50V`) | `0603` | `MP2315` bootstrap capacitor (`BST` to `SW`) |
| `C22`, `C23`, `C24` | `MP2315` | `2× 22 µF` (`0805`) + `100 nF` (`0603`) | `0805` + `0603` | `+3V3` output filter (`44 µF` bulk + HF decoupling) |
| `C25`, `C26` | `MC34063` | `10 µF` (`0805`), `100 nF` (`0603`) | `0805` + `0603` | `MC34063` `+5V` input filter |
| `C27` | `MC34063` | `470 pF` (`50V C0G`) | `0603` | `MC34063` timing capacitor on `TC` (Pin 3) |
| `C28`, `C29` | `MC34063` | `10 µF` (`50V 1206`), `100 nF` (`50V 0603`) | `1206` + `0603` | `CC_OUT+` boost output filter |

---

## 2. Connectors & Service Jumpers

| Ref | Schematic Label | Connector Type / Footprint | Pinout | Purpose |
| :--- | :--- | :--- | :--- | :--- |
| **`J1`** | `USB-C` | `USB_C_Receptacle_HRO_TYPE-C-31-M-12` | USB 2.0 Type-C (`VBUS → D1 → +5V`, `D-`, `D+`, `CC1/CC2`) | Firmware flashing & debugging via native USB-JTAG/CDC + dev power |
| **`J2`** | `PWR_5V (PH2.0)` | **JST PH 2.0mm 2-pin SMD Horizontal** (`S2B-PH-SM4-TB`) | `1: +5V_EXT` *(via `Q2 IRLML6401`)*<br>`2: GND` | Primary `5 V` DC power input (from PSU or external UPS board, low-loss ~23 mV drop) |
| **`J3`, `J4`** | `I2C_EXT (SH1.0)` | **JST SH 1.0mm 4-pin SMD Horizontal** (`SM04B-SRSS-TB`) ×2 | `1: GND`<br>`2: +3V3`<br>`3: I2C_SDA` (`IO16`)<br>`4: I2C_SCL` (`IO15`) | Dual external I²C ports *(Qwiic / STEMMA QT pin-compatible)*: sensors (`SHT31`, etc.) & external UPS board (`BQ76952`, `SC8886`, `SC8815`) |
| **`J5`** | `DATA1` *(I2S_MIC)* | 5-pin header *(footprint TBD)* | `1: +3V3`<br>`2: GND`<br>`3: GPIO3` *(I2S_DIN)*<br>`4: GPIO2` *(I2S_WS)*<br>`5: GPIO1` *(I2S_BCLK)* | General-purpose 3× ESP32 GPIO (e.g., digital `I2S` MEMS microphone `INMP441` / `ICS-43434`) |
| **`J6`** | `DATA2` *(HLK-LD2410B)* | 5-pin header *(footprint TBD)* | `1: AW_P1_5` (`AW9523B P1_5`)<br>`2: RX` (`IO44` ← Radar TX)<br>`3: TX` (`IO43` → Radar RX)<br>`4: GND`<br>`5: +5V` | General-purpose 2× ESP32 UART/GPIO + 1× `AW9523B` I/O + `+5V` (e.g., `HLK-LD2410B` mmWave radar) |
| **`J7`** | `BTN_BOOT` | 2-pin header *(footprint TBD)* | `1: BOOT_IO0` *(via `R8 220Ω` to `ESP32 IO0`)*<br>`2: GND` | External enclosure user button (active `LOW`; hold at power-up/reset for `USB Download Boot`) |
| **`J8`** | `DATA3` *(SH1.0)* | **JST SH 1.0mm 3-pin SMD Horizontal** (`SM03B-SRSS-TB`) | `1: GND`<br>`2: +3V3`<br>`3: GPIO46` | Fast direct ESP32 GPIO: `1-Wire` (`DS18B20`), hardware PWM fan control, `WS2812` LEDs, `UART`, or `I2S_DOUT` |
| **`J9`** | `ER-TFT040-3` | `FPC-40 0.5mm Horizontal` (`Hirose_FH12-40S-0.5SH_1x40-1MP`) | Standard ER-TFT040-3 40-pin FPC | Display panel (`ST7701S` RGB565 + `GT911` touch + backlight) |
| **`JP1`** | `RST` | `SolderJumper-2` (`Open`) | `1: GND`, `2: ESP_EN` | Tweezer service pads — hardware reset for `ESP32-S3` + `AW9523B` |
| **`JP2`** | `BOOT` | `SolderJumper-2` (`Open`) | `1: GND`, `2: BOOT_IO0` (`IO0`) | Tweezer service pads — forces `USB Download Boot` mode at power-up |
| **`JP3`** | `5V_IN_ISO` (`MP2315`) | `SolderJumper-2` (`Open`) | `1: +5V`, `2: MP2315_VIN` | Isolates `MP2315` buck input from `+5V` bus for standalone bring-up |
| **`JP4`** | `3V3_OUT_ISO` (`MP2315`) | `SolderJumper-2` (`Open`) | `1: MP2315_VOUT`, `2: +3V3` | Isolates `MP2315` `+3V3` output from main board until verified |
| **`JP5`** | `5V_CC_ISO` (`MC34063`) | `SolderJumper-2` (`Open`) | `1: +5V`, `2: CC_VIN_5V` | Isolates `MC34063` boost input from `+5V` bus for standalone bring-up |
| **`JP6`** | `CC_OUT+_ISO` (`MC34063`) | `SolderJumper-2` (`Open`) | `1: CC_OUT+` (driver), `2: CC_OUT+` (load) | Isolates `MC34063` positive output from load (`J9`) |
| **`JP7`** | `CC_OUT-_ISO` (`MC34063`) | `SolderJumper-2` (`Open`) | `1: CC_OUT-` (shunt), `2: CC_OUT-` (load) | Isolates `MC34063` current-sense return from load (`J9`) |

### Debug & Bring-Up Test Pads (`NosInputOutput:TestPoint_Pad_1.0x1.0mm`)

- **Root sheet (`TP1`–`TP11`):**
  - I²C (`R4`/`R5`): `TP1` (`I2C_SDA`), `TP2` (`I2C_SCL`)
  - Power: `TP3` (`GND`), `TP4` (`+5V`), `TP5` (`+3V3`)
  - `DATA1` (`J5`): `TP6` (`GPIO3`), `TP7` (`GPIO2`), `TP8` (`GPIO1`)
  - `DATA2` (`J6`): `TP9` (`RX`), `TP10` (`TX`)
  - `DATA3` (`J8`): `TP11` (`GPIO46`)
- **`MP2315` (`3.3V` Buck, `TP12`–`TP14`):** `TP12` (`MP2315_VIN`), `TP13` (`MP2315_VOUT`), `TP14` (`MP2315_GND`) — converter side of `JP3`/`JP4`.
- **`MC34063` (CC Boost, `TP15`–`TP19`):** `TP15` (`BL_PWM`), `TP16` (`CC_VIN_5V`), `TP17` (`CC_GND`), `TP18` (`CC_OUT+`), `TP19` (`CC_OUT-`) — converter side of `JP5`/`JP6`/`JP7`.

---

## 3. Firmware Pinout Reference

### 3.1. `ESP32-S3-WROOM-1` (`U1`) Pin Allocation

> **Important notes for ESP-IDF / Arduino configuration:**
> - **`GPIO35`, `GPIO36`, `GPIO37`** are used internally by the **8 MB Octal PSRAM** inside `ESP32-S3-WROOM-1-N16R8` — **never initialize or toggle them in firmware!**
> - Native USB uses **`GPIO19` (`D-`)** and **`GPIO20` (`D+`)**. Enable `USB CDC On Boot` for serial logging over USB, since `U0TXD`/`U0RXD` (`IO43`/`IO44`) are dedicated to the `HLK-LD2410B` radar UART.

| GPIO | Net Name | Connection / Firmware Role | Notes |
| :---: | :--- | :--- | :--- |
| `IO0` | `BOOT_IO0` | `J7 (BTN_BOOT)` + `JP2 (BOOT)` service pads | User button (active `LOW`, `R6 10k` pull-up + `C13 100n`) & Download Boot strapping pin |
| `IO1` | `GPIO1` | `J5 (DATA1)` pin 5 *(e.g. I2S `BCLK`)* | Direct ESP32 GPIO |
| `IO2` | `GPIO2` | `J5 (DATA1)` pin 4 *(e.g. I2S `WS`)* | Direct ESP32 GPIO |
| `IO3` | `GPIO3` | `J5 (DATA1)` pin 3 *(e.g. I2S `DIN`)* | Direct ESP32 GPIO |
| `IO4` | `TP_INT` | `GT911` touch (`J9` pin 35) | Touch interrupt input (also sampled by `GT911` during `TP_RST` release to select I²C address) |
| `IO5` | `DB17` | RGB565 **`R4`** (Red MSB, `J9` pin 33) | `data_gpio_nums[15]` |
| `IO6` | `DB16` | RGB565 **`R3`** (`J9` pin 32) | `data_gpio_nums[14]` |
| `IO7` | `DB15` | RGB565 **`R2`** (`J9` pin 31) | `data_gpio_nums[13]` |
| `IO8` | `DB11` | RGB565 **`G5`** (Green MSB, `J9` pin 27) | `data_gpio_nums[10]` |
| `IO9` | `DB10` | RGB565 **`G4`** (`J9` pin 26) | `data_gpio_nums[9]` |
| `IO10` | `DB9` | RGB565 **`G3`** (`J9` pin 25) | `data_gpio_nums[8]` |
| `IO11` | `DB8` | RGB565 **`G2`** (`J9` pin 24) | `data_gpio_nums[7]` |
| `IO12` | `DB7` | RGB565 **`G1`** (`J9` pin 23) | `data_gpio_nums[6]` |
| `IO13` | `DB6` | RGB565 **`G0`** (Green LSB, `J9` pin 22) | `data_gpio_nums[5]` |
| `IO14` | `DB5` | RGB565 **`B4`** (Blue MSB, `J9` pin 21) | `data_gpio_nums[4]` |
| `IO15` | `I2C_SCL` | System `I2C` SCL (`2.2k` pull-up `R5`) | `VEML7700`, `LM75A`, `AW9523B`, `GT911`, `J3`, `J4` |
| `IO16` | `I2C_SDA` | System `I2C` SDA (`2.2k` pull-up `R4`) | `VEML7700`, `LM75A`, `AW9523B`, `GT911`, `J3`, `J4` |
| `IO17` | `DB14` | RGB565 **`R1`** (`J9` pin 30) | `data_gpio_nums[12]` |
| `IO18` | `DB13` | RGB565 **`R0`** (Red LSB, `J9` pin 29) | `data_gpio_nums[11]` |
| `IO19` | `USB_D-` | `J1` USB-C `D-` | Native USB Serial/JTAG |
| `IO20` | `USB_D+` | `J1` USB-C `D+` | Native USB Serial/JTAG |
| `IO21` | `DB4` | RGB565 **`B3`** (`J9` pin 20) | `data_gpio_nums[3]` |
| `IO35..37` | *NC* | *Internal Octal PSRAM bus* | **Do not use!** |
| `IO38` | `DB1` | RGB565 **`B0`** (Blue LSB, `J9` pin 17) | `data_gpio_nums[0]` |
| `IO39` | `LCD_HS` | RGB `HSYNC` (`J9` pin 15) | Horizontal sync |
| `IO40` | `LCD_VS` | RGB `VSYNC` (`J9` pin 14) | Vertical sync |
| `IO41` | `LCD_DE` | RGB `DE` (`J9` pin 13) | Data Enable |
| `IO42` | `LCD_PCLK` | RGB `PCLK` via `R9 (22 Ω)` (`J9` pin 12) | Pixel clock |
| `IO43` | `TX` | `J6 (DATA2)` pin 3 *(e.g. Radar UART `RX`)* | Direct ESP32 GPIO / `U0TXD` |
| `IO44` | `RX` | `J6 (DATA2)` pin 2 *(e.g. Radar UART `TX`)* | Direct ESP32 GPIO / `U0RXD` |
| `IO45` | `BL_PWM` | `MC34063` sheet `BL_PWM` enable (`Q1` gate) | Active `HIGH` (`LOW` = OFF at boot via `10k` `R18`) |
| `IO46` | `GPIO46` | `J8 (DATA3)` pin 3 | Fast direct GPIO; `10k` pull-down `R7` to `GND` |
| `IO47` | `DB3` | RGB565 **`B2`** (`J9` pin 19) | `data_gpio_nums[2]` |
| `IO48` | `DB2` | RGB565 **`B1`** (`J9` pin 18) | `data_gpio_nums[1]` |

*(Display 18-bit LSB lines `DB0` (`J9` pin 16) and `DB12` (`J9` pin 28) are tied directly to `GND` on the PCB for clean 16-bit RGB565 operation).*

---

### 3.2. I²C Bus Devices (`SDA = IO16`, `SCL = IO15`, `400 kHz`)

| 7-bit Address | Device | Function |
| :---: | :--- | :--- |
| **`0x10`** | `VEML7700` (`U2`) | Ambient light sensor for automatic backlight control |
| **`0x48`** | `LM75A` (`U3`) | Onboard PCB temperature sensor (`A0 = A1 = A2 = GND`, `O.S.` NC) |
| **`0x58`** | `AW9523BTQR` (`U4`) | GPIO & LED expander (`AD0 = GND`, `AD1 = GND`, `~RSTN` tied to `ESP_EN`) |
| **`0x5D`** *(or `0x14`)* | `GT911` (`J9`) | Capacitive touch controller on `ER-TFT040-3` (`INT = IO4`, `RST = AW9523B P1_4`) |
| *External* | `J3`, `J4` (`I2C_EXT`) | External sensors (`SHT31 = 0x44`) & future UPS board (`BQ76952 = 0x08`, `SC8886 = 0x6B`, `SC8815 = 0x74`) |

---

### 3.3. `AW9523BTQR` (`U4`, Address `0x58`) Channel Allocation

> **Initialization note:** With `AD0=0, AD1=0`, all ports power up in a safe non-high state, and Port `P0` defaults to **Open-Drain** mode. To drive `P0_0..P0_7` as `3.3 V` Push-Pull outputs, set bit 4 (`GPOMD = 1`) in register `GCR` (`0x11`, e.g., write `0x10`). Port `P1` is always Push-Pull in output mode.

| `AW9523B` Port | QFN-24 Pin | Net Name | Firmware Direction | Function |
| :---: | :---: | :--- | :---: | :--- |
| **`P1_0`** | `1` | `LCD_SPI_CS` | Output | `ST7701S` init Chip Select (3-wire 9-bit SPI bit-bang at startup) |
| **`P1_1`** | `2` | `LCD_SPI_SCK` | Output | `ST7701S` init Serial Clock |
| **`P1_2`** | `3` | `LCD_SPI_SDA` | Output | `ST7701S` init Serial Data (MOSI) |
| **`P1_3`** | `4` | `LCD_RST` | Output | `ST7701S` hardware reset (active `LOW`) |
| **`P1_4`** | `14` | `TP_RST` | Output | `GT911` touch hardware reset (active `LOW`) |
| **`P1_5`** | `15` | `AW_P1_5` | Input / Output | `J6 (DATA2)` pin 1 (e.g., `HLK-LD2410B` `OUT` or general-purpose I/O) |
| `P1_6..P1_7` | `16..17` | *NC* | — | 2 spare channels |
| `P0_0..P0_7` | `5..8, 10..13` | *NC* | — | 8 spare channels |

---

### 3.4. Ready-to-Use Firmware Header (`board_pins.h`)

```cpp
#pragma once

// --- I2C Bus ---
#define PIN_I2C_SCL         15
#define PIN_I2C_SDA         16

#define I2C_ADDR_VEML7700   0x10
#define I2C_ADDR_LM75A      0x48   // A0 = A1 = A2 = GND
#define I2C_ADDR_AW9523     0x58
#define I2C_ADDR_GT911      0x5D   // or 0x14 depending on PIN_TP_INT state during TP_RST release

// --- Touch Interrupt & Backlight Enable ---
#define PIN_TP_INT          4
#define PIN_BL_PWM          45     // HIGH = Backlight ON, LOW = Backlight OFF (MC34063 inhibited)

// --- User Button / Boot Pin (J7: BTN_BOOT, active LOW) ---
#define PIN_BTN_USER        0      // GPIO0 (BOOT_IO0)

// --- Fast Direct Expansion (J8: DATA3) ---
#define PIN_DATA3           46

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
#define AW_PIN_LCD_CS       8      // P1_0
#define AW_PIN_LCD_SCK      9      // P1_1
#define AW_PIN_LCD_SDA      10     // P1_2
#define AW_PIN_LCD_RST      11     // P1_3
#define AW_PIN_TP_RST       12     // P1_4
#define AW_PIN_DATA2_IO     13     // P1_5 (J6 DATA2 pin 1, e.g. HLK-LD2410B OUT)
```

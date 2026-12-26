<!--
SPDX-FileCopyrightText: 2026 José M. Requena Plens
SPDX-License-Identifier: MIT
-->

<img src="icon.svg" width="96" height="96" alt="Cardputer v1.1 icon"> <a href="svg/front.svg"><img src="svg/front.svg" width="467" height="320" alt="Cardputer v1.1 front drawing, true to scale: the case, the screen, the controls and the printed legends"></a>

# Cardputer v1.1

M5Stack · SKU **K132-V11** · also sold as Cardputer V1.1, M5Stack Cardputer with M5StampS3 v1.1 [1] [2] [15]

Every value below comes from [`board.json`](board.json), where each one carries the id of its source; the numbers in brackets point to the sources listed at the end of this page. This page is written from that file by [`_shared/emit_board_readme.py`](../_shared/emit_board_readme.py): change the file, then run the script.

Vendor links: [docs](https://docs.m5stack.com/en/core/Cardputer_v1.1) · [shop](https://shop.m5stack.com/products/m5stack-cardputer-with-m5stamps3-v1-1) · [repository](https://github.com/m5stack/M5Cardputer-UserDemo)

## Dimensions

| Width | Height | Depth | Weight |
| --- | --- | --- | --- |
| 84.0 mm | 54.0 mm | 19.7 mm | 90.0 g |

Product size and product weight as the vendor's specification table states them; the model-size drawing gives 84 x 54 x 19.7 mm, R3 corners and two M2 screws on the front. Package: 145.7 x 95.0 x 20.7 mm, 106.8 g gross. The v1.1 page states no operating temperature (the original Cardputer's: 0 to 40 degC). Includes a 1.5 mm L-shaped hex key for the M2 screws. [1] [2] [14]

## Components

36 entries (108 parts counting quantities).

### Processing and memory

| Part | Role | Ref. | Qty | Key facts | Src |
| --- | --- | --- | --- | --- | --- |
| ESP32-S3FN8 (Espressif Systems) | soc | U1 (on the Stamp-S3A) | 1 | cpu: Xtensa 32-bit LX7 dual-core, up to 240 MHz; in package flash: 8 MB, Quad SPI; in package psram: none; rom kb: 384; sram kb: 512; wifi: 2.4 GHz; bluetooth: Bluetooth LE (Bluetooth 5, Bluetooth Mesh); ambient temperature c: -40 / 85; vdd spi v: 3.3; chip revisions listed: v0.1 / v0.2; native usb: USB_D-: GPIO19 (pin 25); USB_D+: GPIO20 (pin 26); strapping note: Strapping pins (datasheet Table 3-1): GPIO0 weak pull-up, GPIO3 floating, GPIO45 and GPIO46 weak pull-downs. GPIO0 and GPIO46 pick the boot mode (GPIO0 low and GPIO46 low: download boot), GPIO45 the VDD_SPI voltage (low: 3.3 V, unless an eFuse forces it; Table 3-4), which on the bench unit an eFuse does. On the v1.1 carrier G3 is a key line of the keyboard matrix and G46 the microphone's data output (through R16 33 ohm); what the ROM latches with them attached is not measured yet.; bench unit identity: ESP32-S3 (QFN56) revision v0.2: PKG_VERSION 0, WAFER_VERSION_MAJOR 0, WAFER_VERSION_MINOR 2; feature line 'Wi-Fi, BT 5 (LE), Dual Core + LP Core, 240MHz, Embedded Flash 8MB (GD)'; USB mode USB-Serial/JTAG; vdd spi source bench unit: eFuse: VDD_SPI_FORCE and VDD_SPI_TIEH burned (VDD_SPI on VDD3P3_RTC_IO, 3.3 V), so the GPIO45 strap does not set the flash supply on the bench unit — Power pins on the module sheet: VDD3P3 (pins 2, 3) through L2 2 nH from VDD_3V3 with C5 10 uF, C6 1 uF, C7 100 nF, C8 3 pF; VDD3P3_RTC (pin 20) and VDD3P3_CPU (pin 46) on VDD_3V3; VDDA1/VDDA2 (pins 55, 56) on VDD_3V3 with C12 1 uF and C13 1 nF; VDD_SPI (pin 29) is FLASH_VCC with C26 100 nF and C4 1 uF. SPIHD..SPID (pins 30-35), SPICS1 (28), SPICLK_N/P (36, 37) and GPIO45 (51) carry no net. XTAL_32K_P/N carry the GPIO15/GPIO16 nets, not a 32 kHz crystal. On the bench unit (2026-12-24, read only): revision v0.2, no security, JTAG, USB or download-mode eFuse burned and every key block empty, so the chip is fully open (schematic/bench/2026-12-24-esptool-chip-flash-efuse.md). | [8] [1] [6] [2] [5] [18] |
| — (GigaDevice) | flash | — | 1 | capacity mb: 8; interface: Quad SPI; location: inside the ESP32-S3FN8 package; jedec id: 0xC8 0x40 0x17 (manufacturer 0xC8, memory type 0x40, density 0x17 = 64 Mbit); supply v: 3.3; efuse record: FLASH_CAP 8M, FLASH_VENDOR GD, FLASH_TEMP 85C, FLASH_TYPE 4 data lines; stock image: M5Stack's factory image as found on the bench unit: header DIO, 80 MHz, 8 MB; partitions nvs 0x9000 (20 KB), phy_init 0xf000 (4 KB), factory app 0x10000 (4 MB), storage 0x410000 (1 MB, FAT), no OTA slot; app 'cardputer' built with ESP-IDF v4.4.6 — In-package flash of the ESP32-S3FN8 (the F N8 in the part number); no separate flash chip is drawn on either sheet. The maker is the bench unit's: its JEDEC ID and eFuses name GigaDevice, which no vendor page or sheet does; the flash supply is 3.3 V, fixed by eFuse on that unit. The stock image's layout was read from a backup of the whole flash taken the same day, not from the running board. | [8] [1] [18] |
| — | crystal | X1 (on the Stamp-S3A) | 1 | frequency mhz: 40; load capacitors: C9 12 pF (XTAL_P side), C14 12 pF (XTAL_N side) | [2] [5] |

### Power

| Part | Role | Ref. | Qty | Key facts | Src |
| --- | --- | --- | --- | --- | --- |
| JW5712 | regulator | U4 (on the Stamp-S3A) | 1 | topology: buck (DC-DC); input: VIN_5V; output rail: VDD_3V3; output current a: 0 to 0.6 (as printed on the sheet: IOUT 0~0.6A); inductor: L4 MWTC201608S2R2 — The Stamp-S3A page listed the module's DC-DC as MUN3CAD01-SC (the Internet Archive's capture of 2026-08-16); the page as read on 2026-12-10 names no DC-DC part. The Stamp sheet the Cardputer v1.1 page links draws JW5712. The part on a given unit is not confirmed here. On battery, with no USB, VIN_5V carries no supply and the module's VDD_3V3 comes from the carrier's SY8089 through M1 pin 28 (both sheets). | [2] [7] [5] |
| TP4057 | charger | U1 | 1 | function: battery charger; input: +5VIN through R1 0.8 ohm; prog resistor ohms: 3300; output net: VBAT_IN; charge current a: about 0.30 (RPROG = 1000 / IBAT with R5 3.3 kohm); float voltage v: 4.2 — Charge current and float voltage from the TP4057 datasheet (p. 7 and the electrical table), worked with the schematic's R5; computed, not measured. Kleidos schematic addition K5. The pads JP1 (VBAT_IN) and JP2 (GND) sit beside it. No charge-status line reaches the ESP32-S3. | [2] [3] [11] |
| SY7088 | regulator | U2 | 1 | topology: boost (DC-DC); input: VBAT_OUT through R2 0 ohm and L1 3015 1.5 uH; output rail: +5VOUT (through D2 SS34); feedback resistors: upper_ohms: 150000; upper: R4; lower_ohms: 47000; lower: R6; formula as printed: Vout=1.2V*(R1/R2+1); vout by printed formula v: 5.03 — The 5.03 V is the printed formula worked with R4 150 kohm and R6 47 kohm, before D2's drop; it is arithmetic on sourced values, not a measurement (the Cardputer-Adv's 75 kohm / 22 kohm give 5.29 V, cardputer/board.json). +5VOUT feeds only the Grove port, through SW2. | [2] [3] |
| SY8089 | regulator | U4 | 1 | topology: buck (DC-DC); input: VBAT_OUT; output rail: +3.3V; inductor: L2 3015 4.7 uH; feedback resistors: upper_ohms: 68000; upper: R11; lower_ohms: 15000; lower: R13; vref v: 0.6; vout v: 3.32 — 0.6 V x (1 + 68K / 15K) = 3.32 V, from the SY8089 application note's formula (pin table, p. 2) and VREF (p. 4) with R11 and R13; computed, not measured. EN tied to IN turns it on whenever VBAT_OUT is up. Kleidos schematic addition K6. | [2] [3] [12] |
| — | battery | J1 (Header 2) | 1 | capacity mah: 120; cell label: 401525 @120mAh *INSIDE (back label); location: inside the case, on a two-pin connector; connector: J1 Header 2: pin 2 BAT+ (net BAT), pin 1 BAT- (GND); pads JP3 (BAT) and JP4 (GND) — The vendor's specification table: 120 mAh built in plus 1400 mAh in the base. The internal cell's 401525 code is the back label's. Vendor currents, all at DC 4.2 V, conditions unstated: sleep 0.15 uA, IR transmission mode 148.07 mA, key mode 138.93 mA (the original Cardputer's page: 0.26 uA, 255.6 mA, 165.7 mA). | [1] [2] [3] |
| — | battery | P1 (on the base's own sheet) | 1 | capacity mah: 1400; cell label: BACKPACK 602870 @1400mAh (back label); connector: P1 2P@1.25: pin 1 through F1 (fuse 0805 6V 2A) to VBAT, pin 2 GND; pads: JP1 and JP3 on VBAT, JP2 and JP4 on GND; other: two magnets and LEGO-compatible holes (vendor page) — A separate board in the base, with a sheet of its own (M5Cardputer_Base.pdf). The cell the product photo shows in the base is printed RS 602866 1400mAh 3.7V 5.18Wh, against the label's 602870. Which carrier pads the base's two pogo pins reach (J1's JP3/JP4 behind the power switch, or JP1/JP2 on VBAT_IN) no document states: open until the unit is on the bench. | [1] [2] [4] |

### Display and touch

| Part | Role | Ref. | Qty | Key facts | Src |
| --- | --- | --- | --- | --- | --- |
| — | display panel | — | 1 | technology: LCD (IPS, as the product's labels say); diagonal in: 1.14; resolution px: 240 / 135; backlight supply: BL_3V3, switched by GPIO38 (DISP_BL) through the AW35122FDR | [1] [2] [5] [3] |
| ST7789V2 | display controller | — | 1 | resolution px: 240 / 135 — The vendor's specification table: Display ST7789V2@1.14 Inch, 240 x 135px. | [1] |

### Audio

| Part | Role | Ref. | Qty | Key facts | Src |
| --- | --- | --- | --- | --- | --- |
| SPM1423HM4H-B | microphone | U5 | 1 | type: PDM MEMS microphone; supply: +3.3V, C13 100nF/25V; select: SELECT (pin 2) on GND — The case prints Mic and DataG46 ClkG43 on the panel left of the screen. | [1] [2] [3] |
| NS4168 | audio amp | U6 | 1 | type: I2S class-D amplifier; supply: AMP_VDD: +3.3V through FB1 120 ohm, C15 100 uF, C16 100 nF, C17 10 uF to DGND; ctrl: CTRL (pin 1) on its own VDD: no GPIO enables or shuts it down — Its ground DGND joins GND at one point through R26 0 ohm. The vendor's driver library drives it on I2S port 1 with BCK G41, WS G43, DOUT G42. | [1] [2] [3] [16] |
| — | speaker | J4 (Header 2) | 1 | impedance ohm: 8; power w: 1; type: cavity speaker | [1] [2] [3] |

### Input and indicators

| Part | Role | Ref. | Qty | Key facts | Src |
| --- | --- | --- | --- | --- | --- |
| WS2812B-2020 | led | U3 (on the Stamp-S3A) | 1 | type: programmable RGB LED; supply: BL_3V3 (switched by GPIO38) — The Stamp-S3A documentation names the part WS2812B-2020; the module sheet's symbol reads WS2812. | [6] [2] [1] [5] |
| SMT_SW_1TS026A | button | S1 (on the Stamp-S3A) | 1 | function: user / boot button on the module — The v1.1 page's comparison table: the module's boot key is 4.0 x 3.0 x 2.0 mm on the v1.1, against 2.6 x 1.6 x 0.55 mm on the original Cardputer's StampS3. | [2] [6] [5] |
| — | button | BTN1 | 1 | function: reset (pulls EN low) — Printed BtnRst on the case's top edge. | [2] [3] |
| — | button | BTN2 | 1 | function: G0 / boot button on the case side | [2] [1] [5] [3] |
| — | button | S1-S56 (carrier page 2) | 56 | layout: 4 rows x 14 keys; electrical matrix: 8 decoder lines (Y0-Y7) x 7 GPIO key lines (G13, G15, G3, G4, G5, G6, G7); diodes: none; actuation force gf: before 2025-08-02: 260; from 2025-08-02: 160; type: SW-PB push buttons — The version-change table: on 2025-08-02 the key operating force changed from 260 gf to 160 gf, so a unit's force depends on when it was built. The same 56 switches and R27-R34 sit in the Cardputer-Adv, scanned there by a TCA8418. Read by a standalone key probe on the bench unit (2026-12-25): each key on the cell the sheet draws; with no diodes, W, E and R held together also read T, with G3, where only R was held, at 777 mV; two keys held on one key line read as both, the line at 786 to 799 mV against 5 mV for one key (the ESP32-S3's ADC, not a meter) (schematic/bench/2026-12-25-74hc138-key-matrix.md). | [1] [2] [3] [19] |
| — | ir led | IR1 | 1 | function: infrared emitter (transmit only); drive: direct from the GPIO, active high; series resistor ohms: 22; range cm: 0 deg: 410; 45 deg: 170; 90 deg: 66 — G44 is also the module's U0RXD (RX) pin. The vendor's transmission distances: 410 cm straight on, 170 cm at 45 degrees, 66 cm at 90 degrees. | [1] [2] [3] |

### Radio and positioning

| Part | Role | Ref. | Qty | Key facts | Src |
| --- | --- | --- | --- | --- | --- |
| — | antenna | ANT1 (on the Stamp-S3A) | 1 | type: 2.4 GHz 3D antenna; band: 2.4 GHz — The Cardputer v1.1 page's comparison table: an optimized antenna design with better reception on the v1.1, against the standard antenna of the original Cardputer. | [6] [1] [2] [5] |

### Connectors, storage and USB

| Part | Role | Ref. | Qty | Key facts | Src |
| --- | --- | --- | --- | --- | --- |
| — | connector | J2 (on the Stamp-S3A) | 1 | type: USB Type-C receptacle; data: USB 2.0 D+/D- to the ESP32-S3 native USB; cc termination: 5.1 kohm 1 % to GND on CC1 (R1) and CC2 (R2); fuse: F1 6V/1A PPTC between VBUS and VIN_5V — The vendor: to enter download mode, set the power switch to OFF, hold G0 while connecting USB-C, then release. The product's back label prints USB D-:G19 D+:G20 OTG/SERIAL. On the bench unit it enumerates as Espressif's USB-Serial/JTAG (vendor 0x303A, 'USB JTAG/serial debug unit'). | [2] [1] [5] [18] |
| HDGC/0.5K-HX-8PWB/NC and HDGC/0.5K-HX-12PWB/NC | connector | J3 (8 P), J1 (12 P) (on the Stamp-S3A) | 2 | pitch mm: 0.5; positions: 8 / 12 | [2] [6] [5] |
| TF-015 | sd slot | J3 (carrier) | 1 | card: microSD; interface: SPI; series resistors: R19-R22, 33 ohm; decoupling: C18 100 nF 0402 10 % 16 V | [1] [2] [3] |
| HY2.0-4P | connector | J2 (carrier, HY-2.0_IIC) | 1 | type: Grove HY2.0-4P; vendor name: PORT.A (printed on the case); vcc source: +5VGrove, selected by SW2 between +5VOUT (boost) and +5VIN (USB) | [1] [2] [16] [3] |

### Protection

| Part | Role | Ref. | Qty | Key facts | Src |
| --- | --- | --- | --- | --- | --- |
| PESDNC2FD3V3B | esd | carrier D4-D7, D9-D12; module D1-D4 | 12 | function: bidirectional ESD protection on signal lines — Carrier: D4 (EN), D5 (G0), D6, D7 (Grove signals), D9-D12 (microSD signals). Module: D1 (GPIO0), D2 (VDD_3V3), D3, D4 (USB data). | [2] [5] [3] |
| PESDNC2FD5VB | esd | carrier D8, D13; module D14 | 3 | function: ESD protection on supply lines — Carrier: D8 (Grove VCC), D13 (+3.3V at the microSD). Module: D14 (VIN_5V). | [2] [5] [3] |

### Other parts

| Part | Role | Ref. | Qty | Key facts | Src |
| --- | --- | --- | --- | --- | --- |
| Stamp-S3A (M5Stack) | other | M1 | 1 | kind: core module (minimum-system board around the ESP32-S3FN8); footprint on carrier: STAMP-S3-DIP-1.27; io pitch mm: 1.27 / 2.54; gpio broken out: G0 / G1 / G2 / G3 / G4 / G5 / G6 / G7 / G8 / G9 / G10 / G11 / G12 / G13 / G14 / G15 / G39 / G40 / G41 / G42 / G43 / G44 / G46; input voltage: DC 5 V; lcd fpc: 0.5 mm pitch, 12 P or 8 P, on the back of the module; size mm: 26 / 18 / 4.7; weight g: 2.9 — The Cardputer v1.1 documentation names its core module Stamp-S3A, against the StampS3 of the original Cardputer (the page's comparison table); the same module is the Cardputer-Adv's. The carrier sheet draws it as M1, footprint STAMP-S3-DIP-1.27, with Header 17 (P1) and Header 11 (P2) beside it. The module's sheet titles its pin block STAMP-S3M. The module's own documentation page (Stamp-S3A, SKU S007-V033) is the source of the module-level specs; which SKU variant is fitted inside a Cardputer v1.1 is not stated. The product photo's module sticker reads STAMPS3A ESP32 S3FN8 3D-ANT, Model Name M5Cardputer. | [1] [2] [6] [5] [3] |
| AW35122FDR | other | U2 (on the Stamp-S3A) | 1 | function: load switch for the LCD backlight and RGB LED supply; input: VDD_3V3; output rail: BL_3V3 — The vendor: since the RGB LED and the LCD backlight share this supply, the RGB LED is not powered properly while the backlight is below 100 %; set GPIO38 high before driving the RGB LED. The v1.1 page's comparison table: the RGB LED shares power with the screen backlight on the v1.1, against powered at power-on on the original Cardputer. | [1] [2] [5] |
| CN809J | other | U3 | 1 | function: supervisor on +5VIN whose RESET output drives the gate of Q1; threshold v: 4.00 (3.89 to 4.11); output: active-low, push-pull (CMOS); reset timeout ms: 140 minimum, 240 typical, 400 maximum — Q1 sits between VBAT_IN and VBAT_OUT; D1 (SS34) feeds VBAT_OUT from +5VIN. RESET stays low while +5VIN is below 4.00 V, so Q1 joins the cell to VBAT_OUT only without USB; with USB present RESET goes high, Q1 turns off and VBAT_OUT comes through D1. Threshold, output type and timeout from the CN803/809/810 datasheet (pp. 2, 4); Kleidos schematic addition K4. | [2] [3] [10] |
| LP3218DT1G | other | Q1, Q2, Q3 | 3 | type: 12 V P-channel MOSFET; package: DFN2020-6S: 1, 2, 5, 6 drain, 3 gate, 4 source; the vendor's 8-pin symbol adds 8 (drain pad) and 7 (source pad) — Pin roles from the LP3218DT1G datasheet (p. 1, pin configuration); pins 8 and 7 are taken as the drain and source pads because the schematic joins 8 to 1, 2, 5, 6 and 7 to 4 on all three parts. Kleidos schematic additions K1-K3. | [2] [3] [9] |
| SS34 | other | D1, D2 | 2 | D1 from +5VIN to VBAT_OUT; D2 from the SY7088 boost output to +5VOUT. A greyed LED (D3) with R3 1 kohm on VBAT_OUT is drawn as not fitted and is not in the sheet's netlist. | [2] [3] |
| — | other | R8, R12, C10 | 1 | function: battery voltage divider for the ADC; ratio: 1/2 (100 kohm over 100 kohm); filter capacitor: C10 100 nF — Divider from VBAT_IN (R8 100 kohm) to GND (R12 100 kohm), midpoint on G10 with C10 100 nF; the vendor pin map lists G10 as Battery ADC. | [1] [2] [3] |
| — | other | SW1 | 1 | type: SPDT slide switch (SW-SPDT); function: side power switch (independent power switch) — Printed OFF/ON on the case's top edge. The vendor: switch it on while charging; set it to OFF, hold G0 and plug USB-C to enter download mode. | [1] [2] [3] |
| 74HC138 | other | U7 | 1 | function: 3-to-8 line decoder that drives the keyboard matrix's eight lines; supply: +3.3V, C21 100 nF; enables: ~E1 and ~E2 on GND, E3 on +3.3V (always enabled) — No key controller and no I2C on this keyboard: the ESP32-S3 sets the decoder's address and reads seven GPIO key lines. The vendor's driver (M5Cardputer, IOMatrix) sets G8, G9, G11 as outputs and reads G13, G15, G3, G4, G5, G6, G7 with internal pull-ups, a key reading low when pressed. On the bench unit (2026-12-25) a standalone key probe that drove G8, G9 and G11 as A0, A1 and A2 read all 56 keys on the cells the sheet draws, and a Kleidos debug image read the three pads low against their internal pull-downs, so no pull-up of an I2C bus's usual value sits on them; no address scan was run (schematic/bench/2026-12-25-74hc138-key-matrix.md). | [1] [2] [3] [17] [19] |
| — | other | SW2 | 1 | type: SPDT switch (SW-SPDT); positions: pin 1: +5VOUT; pin 3: +5VIN; common: +5VGrove (pin 2) — The case prints 5VIN and 5VOUT beside it. | [2] [3] |

## Connections

Each row is one fact of wiring, read from the component in the first column; a row without sources of its own takes its component's.

| From | To | Bus | Address | Pins | Pulls | Notes | Src |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Stamp-S3A | ESP32-S3FN8 |  |  |  |  | The module carries the SoC, its crystal, antenna, 3.3 V regulator, the RGB LED and its supply switch, a G0 button, the USB-C connector and the LCD FPC connectors; the Cardputer v1.1 carrier reaches it only through M1's 28 pins. | [1] [2] [6] [5] [3] |
| ESP32-S3FN8 | connector J2 (on the Stamp-S3A) | USB (native USB Serial/JTAG and OTG pins) |  | GPIO19 (pin 25) → USB_DU_N<br>GPIO20 (pin 26) → USB_DU_P |  | Through the common-mode choke L5 to USB_D_N / USB_D_P, each with a PESDNC2FD3V3B to GND, then to the USB-C connector J2 (A6/B6 D+, A7/B7 D-). | [2] [5] |
| ESP32-S3FN8 | external | UART0 |  | U0TXD (pin 49) → TX net through R5 510 ohm 1 % = G43/Tx on the module pin 26<br>U0RXD (pin 50) → RX net = G44/Rx on the module pin 24 |  | G44 also drives the IR emitter on the carrier, and G43 also clocks the microphone and the amplifier's LRCLK. | [2] [5] |
| ESP32-S3FN8 | external | GPIO |  | CHIP_PU (pin 4) → ESP_EN = EN, through L7 0 ohm, C24 3 pF to GND<br>ESP_EN → R7 10 kohm 1 % to VDD_3V3 and C23 1 uF/10 V to GND (module); BTN1 to GND on the carrier | ESP_EN / EN: up 10k to VDD_3V3 (R7 (module))<br>EN: up 10k to +3.3V (R15 (carrier)) |  | [2] [5] |
| crystal X1 (on the Stamp-S3A) | ESP32-S3FN8 |  |  | pin 1 → XTAL_40M_P = XTAL_P (pin 54), through L3 10 nH<br>pin 3 → XTAL_40M_N = XTAL_N (pin 53)<br>pins 2, 4 → GND |  |  | [2] [5] |
| antenna ANT1 (on the Stamp-S3A) | ESP32-S3FN8 |  |  | ANT1 → LNA_IN (pin 1) through the matching network |  | From the antenna: shunt C19 (printed 4.3nH) to GND, series L6 0 ohm, shunt C20 (NC), shunt C2 2.2 pF, series L1 2.7 nH, shunt C1 1.8 pF, then ESP_LNA to LNA_IN. | [6] [1] [2] [5] |
| JW5712 | connector J2 (on the Stamp-S3A) |  |  | VIN (A2) → VIN_5V<br>EN (B1) → VIN_5V through R16 100 kohm 1 %<br>VSEL1, VSEL2, VSEL3 (C1, D1, D2) → VIN_5V<br>VOS (C2) → VDD_3V3<br>SW (A1) → L4 to VDD_3V3 |  | Input capacitors C16 10 uF/10 V and C18 100 nF/25 V; output C15 1 nF/25 V at SW, C21, C22, C25 10 uF/10 V on VDD_3V3. | [2] [7] [5] |
| AW35122FDR | ESP32-S3FN8 |  |  | EN (B2) → DISP_BL = GPIO38 (pin 43)<br>VIN (A2) → VDD_3V3 with C3 100 nF/25 V<br>VOUT (A1) → BL_3V3<br>GND (B1) → GND |  |  | [1] [2] [5] |
| AW35122FDR | display panel |  |  | VOUT (A1) → BL_3V3 = LCD connector J3 pin 8 |  |  | [1] [2] [5] |
| AW35122FDR | WS2812B-2020 |  |  | VOUT (A1) → BL_3V3 = WS2812 VDD (pin 4), C17 10 uF/10 V |  |  | [1] [2] [5] |
| WS2812B-2020 | ESP32-S3FN8 | single-wire LED data |  | DI (pin 3) → SK_DIN = GPIO21 (pin 27)<br>DO (pin 1) → SK_DOUT (no other connection drawn)<br>VDD (pin 4) → BL_3V3<br>GND (pin 2) → GND |  |  | [2] [16] [5] |
| SMT_SW_1TS026A | ESP32-S3FN8 |  |  | S1 → GPIO0 to GND when pressed | GPIO0: up 10k to VDD_3V3 (R4 (10K/1%)) | ESD diode D1 PESDNC2FD3V3B on GPIO0. | [2] [6] [5] |
| connector J2 (on the Stamp-S3A) | ESP32-S3FN8 | USB |  | A6, B6 (DP1, DP2) → USB_D_P -> L5 -> USB_DU_P = GPIO20<br>A7, B7 (DN1, DN2) → USB_D_N -> L5 -> USB_DU_N = GPIO19<br>VCC → F1 -> VIN_5V<br>A5 CC1 → R1 5.1 kohm to GND<br>B5 CC2 → R2 5.1 kohm to GND<br>GND, SHELL → GND | CC1: down 5.1k (R1)<br>CC2: down 5.1k (R2) | ESD: D3, D4 PESDNC2FD3V3B on the data lines, D14 PESDNC2FD5VB on VIN_5V. The module sheet labels this block Type-A USB while the part is USB-TYPEC. | [2] [1] [5] [18] |
| connector J2 (on the Stamp-S3A) | TP4057 |  |  | VCC → VIN_5V = module pin 13 (5V) = carrier net +5VIN |  | The carrier takes +5VIN from M1 pin 13; it feeds the charger (through R1), the CN809J, D1 to VBAT_OUT and SW2 for the Grove port. | [2] [1] [5] [18] |
| HDGC/0.5K-HX-8PWB/NC and HDGC/0.5K-HX-12PWB/NC | display panel |  |  | J3 pin 1 → DISP_CS (GPIO37)<br>J3 pin 2 → VDD_3V3<br>J3 pin 3 → DISP_SCK (GPIO36)<br>J3 pin 4 → DISP_MOSI (GPIO35)<br>J3 pin 5 → DISP_RS (GPIO34)<br>J3 pin 6 → DISP_RST (GPIO33)<br>J3 pin 7 → GND<br>J3 pin 8 → BL_3V3 |  | J1 repeats pins 1-8 and adds pin 9 GPIO16, 10 GPIO17, 11 GPIO18, 12 VIN_5V. Both part names end in /NC as printed; which connector a Cardputer v1.1 uses for its panel is not stated (the product photo labels the module StampS3A FPC8). | [2] [6] [5] |
| display panel | ESP32-S3FN8 | SPI (write-only, with D/C line) |  | DISP_BL → G38<br>RST → G33<br>RS (D/C) → G34<br>DAT (MOSI) → G35<br>SCK → G36<br>CS → G37 |  |  | [1] [2] [5] [3] |
| TP4057 | connector J2 (on the Stamp-S3A) |  |  | VCC (pin 4) → +5VIN through R1 0.8 ohm, C1 10 uF to GND<br>BAT (pin 3) → VBAT_IN, C6 10 uF to GND<br>PROG (pin 6) → R5 3.3 kohm to GND<br>GND (pin 2) → GND |  | CHRG (pin 1) and STDBY (pin 5) carry no net on the sheet. | [2] [3] [11] |
| TP4057 | battery J1 (Header 2) |  |  | BAT (pin 3) → VBAT_IN, which reaches the cell through Q3 and Q2 (power switch path) |  |  | [2] [3] [11] |
| CN809J | LP3218DT1G |  |  | VCC (pin 3) → +5VIN<br>RESET (pin 2) → gate of Q1, R7 100 kohm to GND<br>GND (pin 1) → GND |  |  | [2] [3] [10] |
| LP3218DT1G | battery J1 (Header 2) |  |  |  |  | Q2 (drain on BAT, gate on GND) and Q3 (drain on VBAT_IN) meet source to source on BAT_SW, back to back, between BAT and VBAT_IN; the power switch SW1 sets only Q3's gate, through R9 100 kohm, shorting it to its source to turn it off. With Q3 off, the charger's path to the cell crosses Q3's body diode (drain to source), a diode drop below the TP4057's regulated output; the vendor asks for the switch on while charging. Q1 sits between VBAT_IN (drain) and VBAT_OUT (source) with its gate on the CN809J's RESET output. | [2] [3] [9] |
| SY7088 | battery J1 (Header 2) |  |  | IN (pin 6), EN (pin 3) → VBAT_OUT (through R2 0 ohm), C4 22 uF and C5 1 uF<br>LX (pins 1, 2) → L1 1.5 uH<br>OUT (pins 7, 8) → C3 22 uF, D2 to +5VOUT<br>FB (pin 5) → R4 150 kohm / R6 47 kohm<br>GND, PGND (pins 4, 9) → GND |  |  | [2] [3] |
| SY8089 | Stamp-S3A |  |  | IN (pin 4), EN (pin 1) → VBAT_OUT, C11 100 nF and C12 22 uF<br>LX (pin 3) → L2 4.7 uH to +3.3V<br>FB (pin 5) → R11 68 kohm / R13 15 kohm<br>GND (pin 2) → GND<br>+3.3V → M1 pin 28 (3V3), C8 22 uF and C9 100 nF |  | The carrier's +3.3V is the module's VDD_3V3 net (M1 pin 28), which the module's JW5712 also drives from VIN_5V. | [2] [3] [12] |
| battery J1 (Header 2) | LP3218DT1G |  |  | J1 pin 2 → BAT, to Q2's drain |  | C7 100 nF across the cell. | [1] [2] [3] |
| battery J1 (Header 2) | other R8, R12, C10 |  |  | VBAT_IN → R8 100 kohm / R12 100 kohm divider to G10 (after SW1's MOSFETs) |  |  | [1] [2] [3] |
| other R8, R12, C10 | ESP32-S3FN8 | ADC |  | divider midpoint → G10 |  |  | [1] [2] [3] |
| other SW1 | LP3218DT1G |  |  |  |  | Common (pin 2) through R9 100 kohm to the gate of Q3; pin 1 on the Q2/Q3 source node; pin 3 on BAT-/GND. | [1] [2] [3] |
| button BTN1 | ESP32-S3FN8 |  |  | BTN1 → EN (M1 pin 22) to GND when pressed | EN: up 10k to +3.3V (R15) | ESD diode D4 PESDNC2FD3V3B on EN. | [2] [3] |
| button BTN2 | ESP32-S3FN8 |  |  | BTN2 → G0 (M1 pin 20) to GND when pressed | G0: up 10k to +3.3V (R18) | ESD diode D5 PESDNC2FD3V3B on G0. In parallel with the module's own G0 button S1 and its R4 10 kohm pull-up. Printed BtnG0 on the case's top edge. | [2] [1] [5] [3] |
| 74HC138 | ESP32-S3FN8 | GPIO (3-bit address) |  | A0 (pin 1) → G8<br>A1 (pin 2) → G9<br>A2 (pin 3) → G11 |  |  | [1] [2] [3] [17] [19] |
| 74HC138 | button S1-S56 (carrier page 2) | key matrix |  | ~Y0-~Y7 (pins 15-9, 7) → R34-R27 22 ohm 1 % to the key lines Y0-Y7 |  |  | [1] [2] [3] [17] [19] |
| button S1-S56 (carrier page 2) | 74HC138 | key matrix |  |  |  |  | [1] [2] [3] [19] |
| button S1-S56 (carrier page 2) | ESP32-S3FN8 | GPIO key lines |  | S1/S2, S15/S16, S29/S30, S43/S44 → G13<br>S3/S4 ... → G15<br>S5/S6 ... → G3<br>S7/S8 ... → G4<br>S9/S10 ... → G5<br>S11/S12 ... → G6<br>S13/S14, S27/S28, S41/S42, S55/S56 → G7 |  | Top row: the odd key of each pair on Y7, the even on Y3; second row Y6 / Y2; third row Y5 / Y1; bottom row Y4 / Y0. No pull-up is drawn on the key lines. | [1] [2] [3] [19] |
| SPM1423HM4H-B | ESP32-S3FN8 | PDM |  | CLK (pin 4) → G43 through R17 33 ohm<br>DAT (pin 5) → G46 through R16 33 ohm |  | G43 also drives the amplifier's LRCLK (through R23): one clock line for both, so the microphone and the speaker cannot run at once with these pins as wired. | [1] [2] [3] |
| NS4168 | ESP32-S3FN8 | I2S |  | LRCLK (pin 2) → G43 through R23 33 ohm<br>BCLK (pin 3) → G41 through R24 33 ohm<br>SDATA (pin 4) → G42 through R25 33 ohm |  |  | [1] [2] [3] [16] |
| NS4168 | speaker J4 (Header 2) |  |  | VOP (pin 8) → FB3 1000 ohm to J4 pin 1<br>VON (pin 5) → FB2 1000 ohm to J4 pin 2 |  | C19, C20 1 nF from each speaker line to DGND. | [1] [2] [3] [16] |
| speaker J4 (Header 2) | NS4168 |  |  | J4 pin 1 → VOP via FB3<br>J4 pin 2 → VON via FB2 |  |  | [1] [2] [3] |
| ir led IR1 | ESP32-S3FN8 |  |  | anode → G44<br>cathode → R14 22 ohm 1 % to GND |  |  | [1] [2] [3] |
| TF-015 | ESP32-S3FN8 | SPI |  | CS (pin 2) → G12 via R19<br>MOSI (pin 3) → G14 via R20<br>CLK (pin 5) → G40 via R21<br>MISO (pin 7) → G39 via R22<br>VCC (pin 4) → +3.3V<br>GND (pin 6), GPAD (pin 0) → GND |  | No pull-up is drawn on any card line. ESD: D9-D12 PESDNC2FD3V3B on the four signals, D13 PESDNC2FD5VB on +3.3V. | [1] [2] [3] |
| HY2.0-4P | ESP32-S3FN8 | I2C (as the sheet names the pins) or GPIO |  | pin 1 IIC_SCL → G1<br>pin 2 IIC_SDA → G2<br>pin 3 VCC → +5VGrove<br>pin 4 GND → GND | G1 (SCL): up 10k to +3.3V (R10)<br>G2 (SDA): up 10k to +3.3V (R3) | ESD D6, D7 PESDNC2FD3V3B on the signals, D8 PESDNC2FD5VB on VCC, C14 100 nF. The vendor's driver library uses G1 as the external SCL and G2 as SDA. The sheet's net names are GI and GO. The vendor's pin map gives the wire colors: black GND, red 5V, yellow G2, white G1; the case prints G 5V G2 G1 PORT.A. | [1] [2] [16] [3] |
| HY2.0-4P | other SW2 |  |  | pin 3 VCC → +5VGrove = SW2 common |  |  | [1] [2] [16] [3] |
| other SW2 | SY7088 |  |  | pin 1 → +5VOUT |  |  | [2] [3] |
| other SW2 | connector J2 (on the Stamp-S3A) |  |  | pin 3 → +5VIN |  |  | [2] [3] |

## Not on this board

| Role | Notes | Src |
| --- | --- | --- |
| psram | The ESP32-S3FN8 has no in-package PSRAM, and no PSRAM part is drawn on either sheet; the vendor's specification table lists flash only. On the bench unit the PSRAM eFuses are blank (PSRAM_CAP None, PSRAM_VENDOR None) and the chip's feature line lists none. | [8] [1] [2] [3] [5] [18] |
| imu | No motion sensor is drawn or listed (the Cardputer-Adv adds a BMI270). | [1] [2] [3] [5] |
| audio codec | The ESP32-S3's I2S drives the NS4168 amplifier directly and the microphone is a PDM part; no codec is drawn. | [1] [2] [3] [5] |
| rtc | No RTC part on any of the three sheets; the ESP32-S3's 32 kHz crystal pins carry the GPIO15/GPIO16 nets. | [1] [2] [3] [5] |
| pmic | Power is a TP4057 charger, discrete MOSFET switching and three separate DC-DC converters; no PMIC is drawn. | [1] [2] [3] [5] |
| fuel gauge | The battery is read only through the G10 divider. | [1] [2] [3] [5] |
| touch controller | No touch part is drawn or listed. | [1] [2] [3] [5] |
| usb uart bridge | The USB-C connector goes straight to the ESP32-S3's native USB pins (GPIO19, GPIO20). | [1] [2] [3] [5] |
| buzzer | Sound is the NS4168 and its 8 ohm speaker; no buzzer is drawn or listed. | [1] [2] [3] [5] |
| gps | No GNSS part is drawn or listed. | [1] [2] [3] [5] |
| lora | No radio besides the ESP32-S3's is drawn or listed. | [1] [2] [3] [5] |
| magnetometer | No magnetometer is drawn or listed. | [1] [2] [3] [5] |

## Notes

Two boards make the product, and a third sits in its base: the Stamp-S3A core module (SoC, crystal, antenna, 3.3 V buck, LCD and RGB LED supply switch, USB-C), the original Cardputer's carrier (charger, power path, boost and buck converters, the 74HC138 keyboard matrix, PDM microphone, I2S amplifier, IR, microSD, Grove), and the battery base (a 1400 mAh cell on a fuse, pogo pins, magnets, LEGO-compatible holes). Designators repeat between the module and the carrier (U1-U4, D1-D4, J1-J3, R1-R7, C1-C25...), so each module-side designator here carries '(on the Stamp-S3A)'. Rails: +5VIN (USB 5 V via the module's fuse), BAT (the internal cell), VBAT_IN (charger output and switched cell), VBAT_OUT (after Q1, or +5VIN through D1), +5VOUT (SY7088 boost, for the Grove port), +3.3V / VDD_3V3 (SY8089 on the carrier and JW5712 on the module, one net), BL_3V3 (switched by GPIO38), AMP_VDD (the amplifier's, through FB1) and DGND (the amplifier's ground). Against the Cardputer-Adv, which shares the module and the case: a GPIO key matrix instead of the TCA8418, an NS4168 amplifier and an SPM1423 microphone instead of the ES8311 codec, NS4150B and analog microphone, no IMU, no headphone jack, no EXT header, and 120 mAh inside plus 1400 mAh in the base. The board reached the bench on 2026-12-24: its records (schematic/bench/) hold read-only reads of the chip, its flash and its eFuses, and the wiring of the keyboard matrix (2026-12-25), and nothing else here is measured. Open until it is, and so left out: which carrier pads the base's pogo pins reach and whether the base cell joins the internal one behind the power switch; the CN809J threshold the unit carries (4.00 V by the datasheet, not printed); the key operating force of this unit (260 or 160 gf, by build date); the straps the ROM latches with the microphone on G46 and a key line on G3; whether a key can wake the chip from deep sleep; the backlight level below which the RGB LED loses its supply; the display panel's offsets and color order as the firmware will drive it; the places on a unit of the top edge's buttons, switch and IR LED, which measurements.json places first on a vendor photo of the edge; the case material (schematic/README.md and sources.md list the rest). The back label is not drawn yet, though M5Stack's v1.1 print holds a straight-on photo of it whose texts are read here (sources.md).

## Sources

1. [Cardputer v1.1 (K132-V11), M5Stack documentation](https://docs.m5stack.com/en/core/Cardputer_v1.1) — vendor docs, checked 2026-12-10 (`v11-docs`). The vendor's host timed out from the machine that wrote this file on 2026-12-10; its text was read through a search service's extract of this address and agrees with v11-docs-print. The page carries the description, the specification table, the pin map, the comparison with the original Cardputer, the version-change table (2025-08-02: key operating force 260 gf to 160 gf) and the links to the schematics, the 3D model and the datasheets.
2. [Cardputer v1.1 documentation page printed to PDF by the vendor (update time 2026-12-04)](https://web.archive.org/web/20261207172717id_/https://m5stack.oss-cn-shenzhen.aliyuncs.com/resource/docs/static/pdf/static/en/core/Cardputer_v1.1.pdf) — vendor docs, checked 2026-12-10 (`v11-docs-print`); read at a mirror of <https://m5stack.oss-cn-shenzhen.aliyuncs.com/resource/docs/static/pdf/static/en/core/Cardputer_v1.1.pdf>. 12 pages, SHA-256 5462d97b047b5b6397241f2c7ba4ebf479e3a53d901c5ebf7a70edd08232e3c9, read at the Internet Archive's capture of 2026-12-07. Pages 1-2 embed the product photos the front and labels were read on (sources.md), page 10 the model-size drawing, page 11 the comparison table, page 12 the version changes.
3. [Cardputer carrier schematic, Sch_M5Cardputer.pdf (Altium output created 2023-09-18), as the Cardputer v1.1 page links it](https://web.archive.org/web/20260609082600id_/https://m5stack-doc.oss-cn-shenzhen.aliyuncs.com/1127/Sch_M5Cardputer.pdf) — schematic, checked 2026-12-10 (`v11-schematic`); read at a mirror of <https://m5stack-doc.oss-cn-shenzhen.aliyuncs.com/1127/Sch_M5Cardputer.pdf>; found through [1]. Two sheets: 1 power, the module's sockets, buttons, microSD, Grove, IR, microphone and amplifier; 2 the 74HC138 and the 56 keys. SHA-256 6016c1fe6099b9e3f0d0c88f07a3fba1aa44a3da8a7a91dd7040ad0fffa2041e, 717,743 bytes: byte for byte the file the original Cardputer's page links (https://m5stack-doc.oss-cn-shenzhen.aliyuncs.com/481/Sch_M5Cardputer.pdf). Read at the Internet Archive's capture of 2026-06-09, with the netlist Altium wrote into its bookmarks.
4. [Cardputer battery base schematic, M5Cardputer_Base.pdf (Altium output created 2023-09-18)](https://web.archive.org/web/20260609082601id_/https://m5stack-doc.oss-cn-shenzhen.aliyuncs.com/1127/M5Cardputer_Base.pdf) — schematic, checked 2026-12-10 (`base-schematic`); read at a mirror of <https://m5stack-doc.oss-cn-shenzhen.aliyuncs.com/1127/M5Cardputer_Base.pdf>; found through [1]. One sheet: P1 2P@1.25, F1 fuse 0805 6V 2A, pads JP1-JP4 on VBAT and GND. SHA-256 29542fe18b8687e4bd5fe7c533decd6a21e434cac8ac4b3f4cb1a6dd407be2cc, read at the Internet Archive's capture of 2026-06-09.
5. [Stamp-S3 / Stamp-S3A schematic, v0.3.3 (the module inside the Cardputer v1.1 and the Cardputer-Adv)](https://web.archive.org/web/20261030120518id_/https://m5stack-doc.oss-cn-shenzhen.aliyuncs.com/1150/Sch_StampS3_v0.3.3.pdf) — schematic, checked 2026-12-10 (`stamp-schematic`); read at a mirror of <https://m5stack-doc.oss-cn-shenzhen.aliyuncs.com/1150/Sch_StampS3_v0.3.3.pdf>; found through [1]. One sheet, Altium output created 2024-09-11: ESP32, DCDC, LCD, RGB LED, BTN-USER, Type-A USB blocks. SHA-256 2f9610aecc5a5d2ee51b33c75df31cf90c7639d2997e7a2bb147ba8d46b46966. Read at the Internet Archive's capture of 2026-10-30 because the vendor's host timed out from this machine; the Cardputer v1.1 and Cardputer-Adv pages both link this address.
6. [Stamp-S3A (S007-V033), M5Stack documentation](https://docs.m5stack.switch-science.com/en/core/Stamp-S3A) — vendor docs, checked 2026-12-10 (`stamp-s3a-docs`); read at a mirror of <https://docs.m5stack.com/en/core/Stamp-S3A>. Read at Switch Science's mirror, again on 2026-12-10. The module page lists the WS2812B-2020 RGB LED, the 2.4 GHz 3D antenna, 2.54 mm and 1.27 mm IO pitch, a 0.5 mm 12 P or 8 P LCD FPC, 26.0 x 18.0 x 4.7 mm and 2.9 g, under SKU S007-V033. Its specification table no longer has a DC-DC row and the page names no MUN3CAD01-SC; the part it listed is cited to the capture of 2026-08-16 (stamp-s3a-docs-2026-08). The page links the same Sch_StampS3_v0.3.3.pdf as the Cardputer-Adv page.
7. [Stamp-S3A (S007-V033), M5Stack documentation, as the Internet Archive captured it on 2026-08-16](https://web.archive.org/web/20260816134307id_/https://docs.m5stack.switch-science.com/en/core/Stamp-S3A) — vendor docs, checked 2026-12-10 (`stamp-s3a-docs-2026-08`); read at a mirror of <https://docs.m5stack.com/en/core/Stamp-S3A>; found through [6]. The capture of Switch Science's mirror of 2026-08-16. Its specification table has a DC-DC row, MUN3CAD01-SC; the live page, read on 2026-12-10, has neither (stamp-s3a-docs).
8. [ESP32-S3 Series Datasheet v2.2 (Espressif Systems)](https://www.espressif.com/sites/default/files/documentation/esp32-s3_datasheet_en.pdf) — datasheet, checked 2026-11-17 (`esp32-s3-datasheet`). Table 1-1 (series comparison): ESP32-S3FN8 = 8 MB Quad SPI in-package flash, no in-package PSRAM, -40 to 85 degC, VDD_SPI 3.3 V, chip revision v0.1/v0.2. Features: Bluetooth 5, Bluetooth Mesh; 384 KB ROM, 512 KB SRAM. Read again on 2026-11-17: Table 3-1 (strapping pins, p. 32), Table 3-3 (boot modes, p. 33), Table 3-4 (VDD_SPI, p. 34).
9. [LP3218DT1G datasheet, Rev.B, May 2017 (Leshan Radio), a distributor's copy](https://static.chipdip.ru/lib/495/DOC013495055.pdf) — datasheet, checked 2026-11-17 (`lp3218-datasheet`). p. 1: 12 V P-channel MOSFET, DFN2020-6S, pins 1, 2, 5, 6 drain, 3 gate, 4 source.
10. [CN803/809/810 datasheet, Rev 0 (Consonance), a distributor's copy](https://static.chipdip.ru/lib/180/DOC014180357.pdf) — datasheet, checked 2026-11-17 (`cn809-datasheet`). p. 1 pinout (1 GND, 2 RESET, 3 VCC); p. 2 device table (CN809J: 4.00 V, active low, CMOS output); p. 4 thresholds and reset timeout (140/240/400 ms).
11. [TP4057 datasheet (NanJing Top Power), a distributor's copy](https://atta.szlcsc.com/upload/public/pdf/source/20140228/1457706997013.pdf) — datasheet, checked 2026-11-17 (`tp4057-datasheet`). p. 7: RPROG = 1000 / IBAT up to 0.3 A (3 kohm for 300 mA); electrical table: VFLOAT 4.2 V.
12. [AN_SY8089/SY8089A, Rev 0.9A (Silergy), a distributor's copy](https://static.chipdip.ru/lib/930/DOC012930027.pdf) — datasheet, checked 2026-11-17 (`sy8089-datasheet`). p. 4: VREF 0.588/0.6/0.612 V; pin table (p. 2): EN pull high to turn on, do not float; Vout = 0.6 x (1 + R1/R2).
13. [Cardputer (K132, the original), M5Stack documentation](https://docs.m5stack.com/en/core/Cardputer) — vendor docs, checked 2026-12-10 (`v10-docs`). Read through a search service's extract on 2026-12-10, for what changed between the original and the v1.1: weight 92.3 g, sleep 0.26 uA, IR mode 255.6 mA, key mode 165.7 mA, a 2.0 mm hex key, operating temperature 0 to 40 degC; it links the same carrier schematic file.
14. [Cardputer model size (dimension drawing), as the original Cardputer's page serves it](https://static-cdn.m5stack.com/resource/docs/products/core/Cardputer/img-401ac270-d997-4164-ae79-d28be7a3dfaf.png) — vendor docs, checked 2026-12-10 (`model-size`); found through [13]. SHA-256 b73ebd73579db9322954609ec6b9db64dc2f8430a5ee6c8583a2c7c6e4894622. The v1.1 print's page 10 shows the same drawing: 84 x 54, depth 19.7, R3 corners, two M2 screws on the front.
15. [[EOL] M5Stack Cardputer with M5StampS3 v1.1, M5Stack store](https://shop.m5stack.com/products/m5stack-cardputer-with-m5stamps3-v1-1) — product page, checked 2026-12-10 (`shop`). Read through a search service on 2026-12-10. Marked end of life, pointing buyers to the Cardputer-Adv; the title still says M5StampS3, the description the Stamp-S3A.
16. [M5Unified (M5Stack's driver library), src/M5Unified.inl at commit fb20bf9](https://github.com/m5stack/M5Unified/blob/fb20bf98cf73416bf15e004cd4b2237972900f7d/src/M5Unified.inl) — vendor docs, checked 2026-12-10 (`m5unified`). The vendor's board-support code for board_M5Cardputer: speaker on BCK G41, WS G43, DOUT G42 (I2S port 1), microphone on DIN G46 with WS G43, the RGB LED on GPIO21, Port A SCL G1 / SDA G2, no internal I2C pins.
17. [M5Cardputer library, the IOMatrix keyboard reader at commit bf64d31](https://github.com/m5stack/M5Cardputer/blob/bf64d3178ab43928fa02365fbe3937cec99716ad/src/utility/Keyboard/KeyboardReader/IOMatrix.cpp) — vendor docs, checked 2026-12-10 (`m5cardputer-lib`). The vendor's keyboard reader for the original Cardputer and the v1.1: outputs G8, G9, G11, inputs G13, G15, G3, G4, G5, G6, G7 with INPUT_PULLUP, eight address steps a scan, a key reading low when pressed.
18. Chip, flash ID and eFuses of the owner's Cardputer v1.1 (Kleidos boards bench record cardputer-v11/schematic/bench/2026-12-24-esptool-chip-flash-efuse.md) — measured, checked 2026-12-24 (`bench-identity`). Read only, over the module's USB-C (USB-Serial/JTAG) in ROM download mode, case closed: esptool v5.7.0 chip-id and flash-id, espefuse v5.7.0 summary; nothing written to flash or eFuse. The stock image's layout from a read-flash backup of the whole flash the same day.
19. The 74HC138's address lines and the 56 keys of the owner's Cardputer v1.1 (Kleidos boards bench record cardputer-v11/schematic/bench/2026-12-25-74hc138-key-matrix.md) — measured, checked 2026-12-25 (`bench-keys`). Two images over the module's USB-C: a Kleidos cardputer_v11_debug build for the pads against their pull-downs, and a standalone ESP-IDF key probe for the 56 keys pressed by hand, six combinations and the key lines' voltages on the ESP32-S3's own ADC. No meter and no I2C address scan.

## In this folder

- [`board.json`](board.json): every part on the board, each value with its source ([`_shared/board.schema.json`](../_shared/board.schema.json)); this page is written from it.
- [`measurements.json`](measurements.json): the case, display, button and keyboard geometry the front is drawn against ([`_shared/schema.md`](../_shared/schema.md)).
- [`sources.md`](sources.md): the vendor drawings, photos and CAD files the measurements were taken on.
- [`icon.svg`](icon.svg): a 64 px pictogram of the board.
- [`svg/front.svg`](svg/front.svg): the front at 1 unit = 1 mm: the screen's active area, a press target for every control and each printed legend as a group of its own.
- [`svg/back.svg`](svg/back.svg): the back, seen from behind, with what it prints.
- [`svg/top.svg`](svg/top.svg): the top face and what it prints.
- [`svg/left.svg`](svg/left.svg): the left face and what it prints.
- [`model/cardputer-v11.glb`](model/cardputer-v11.glb): the 3D model, glTF 2.0 binary in meters (glTF's unit), every print kept: the format for the web and most viewers.
- [`model/cardputer-v11-web.glb`](model/cardputer-v11-web.glb): its web level of detail.
- [`model/cardputer-v11.obj`](model/cardputer-v11.obj): the same model as Wavefront OBJ, in millimeters, Y up, one object per part: the format for most other 3D tools (Blender, FreeCAD, Fusion, MeshLab, slicers); written from the master by [`_shared/export_obj.py`](../_shared/export_obj.py).
- [`model/cardputer-v11.mtl`](model/cardputer-v11.mtl): the OBJ's materials: each part's color, transparency, roughness and metalness.
- [`model/spec.json`](model/spec.json): the recipe the master and its web level are built from.
- [`model/source.json`](model/source.json): the master's provenance.
- [`model/web.json`](model/web.json): the web level's record.
- [`schematic/cardputer-v11.pdf`](schematic/cardputer-v11.pdf): the connectivity schematic, made to be followed by clicking.
- [`schematic/README.md`](schematic/README.md): the schematic's sources, its Kleidos additions and corrections, and its open questions.
- [`schematic/netlist.yaml`](schematic/netlist.yaml): every part, pin and net of the schematic with its source.
- [`schematic/improvements.md`](schematic/improvements.md): the triage behind the additions and corrections.
- [`schematic/bench/`](schematic/bench/): the bench probe records.

How the drawings, models and schematics are made, and which script writes each file: [`docs/models-and-drawings.md`](../docs/models-and-drawings.md).

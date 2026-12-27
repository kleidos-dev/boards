<!--
SPDX-FileCopyrightText: 2026 José M. Requena Plens
SPDX-License-Identifier: MIT
-->

# The panel's controller, the battery divider, the audio lines and the microSD slot (2026-12-25 to 2026-12-27)

What four parts of the board answer over the pins the vendor's sheets give them. The bench unit is the Cardputer v1.1 of the Kleidos bench, the one of the records before this one, on USB from the bench hub, with nobody at the board; private identifiers are left out of this record. No meter was used, and nobody looked at the screen or listened to the speaker for it.

Three `cardputer_v11_debug` builds of the Kleidos firmware on ESP-IDF 6.1.1 took the readings, over their debug console:

| Readings | Date | ELF digest |
| --- | --- | --- |
| The panel controller's registers | 2026-12-25 | `b6f3acc391327bc3` |
| The microSD slot | 2026-12-25 | `39f72c03b9b35b28` |
| The panel controller's memory, the battery, the speaker's stream and the microphone | 2026-12-27 | `97d576737f5d49f2` |

## Results

### The panel (SCK G36, SDA G35, CS G37, D/C G34, RST G33)

The firmware drives the panel's bus with no read line of its own: a command goes out on G35 and the answer comes back on G35, at 6.15 MHz.

| Command | Read |
| --- | --- |
| `PANEL?`, RDDID | `0x81 0x81 0xB3` |
| `PANEL?`, RDDPM | `0x9C`: out of sleep, normal mode, display on |
| `PANEL?`, RDDMADCTL | `0x68`: MX and MV set, BGR |
| `PANEL?`, RDDCOLMOD | `0x05`: 16 bits a pixel |
| `PANEL?`, RDDIM | `0x20`: inversion on |
| `PANELMEM?` | memory 240 x 320; the firmware's window is 135 x 240 from column 52, row 40 |
| `PANELMEM ROW` 0, 67 and 134, `PANELMEM COL` 0, 120 and 239 | every cell equal to the frame the ESP32-S3 holds |
| `PANELMEM EDGES` | columns 52 and 186 and rows 40 and 279 equal to that frame; columns 51 and 187 and rows 39 and 280 black |

MADCTL, the pixel format, the inversion and the window are what the firmware sets, read back.

### The battery divider (G10)

| Reading | Value |
| --- | --- |
| G10, `ADC? 10 64`, the ESP32-S3's calibrated ADC | 2085 to 2086 mV, three times in 27 minutes |
| The battery as the firmware reports it, that voltage doubled | 4168 to 4190 mV over 60 reads |

### The speaker's stream (G41, G42, G43)

`AUDIO?` after two sounds: both played whole on the I2S port that G41, G42 and G43 carry, into both slots, with no underrun and none lost. The NS4168 has no line back to the ESP32-S3, so this is the ESP32-S3's side alone.

### The microphone (clock G43, data G46)

`MICLEVEL 1000 1000` clocks G43 at 2.048 MHz and reads G46, in 50 windows of 20 ms, with the room quiet:

| Reading | Value |
| --- | --- |
| RMS of each window | 7 to 9 counts |
| Mean of the windows | from -1530 in the first to -1675 in the last |

With the clock stopped, G46 reads low on the ESP32-S3's internal pull-down, 20 reads of 20.

### The microSD slot (CS G12, MOSI G14, CLK G40, MISO G39)

One microSDHC card of 16 GB, formatted FAT32.

| Read | Value |
| --- | --- |
| Mount | SDHC, 15,931,539,456 bytes, at 20 MHz |
| `SDBENCH`, 256 KB to 4 MB written and read back at 20 MHz, seven runs | whole every time: 225 to 375 kB/s written, 509 to 511 kB/s read |
| `SDBENCH` of 1 MB at 4 and at 10 MHz | whole |

The firmware turns on the ESP32-S3's internal pull-up on MISO (`src/platform/storage/sd_fs.cpp`).

## What it proves

- The panel's five lines reach a controller that answers, and G35 is bidirectional: the answers come back on it. The sheet of the module draws no read line, and `board.json` called the bus write-only.
- The controller answers as an ST7789, with the ID bytes the Cardputer-Adv's panel gives (Kleidos firmware, `docs/hardware/introspection/panel-memory.md`). The reads cannot tell an ST7789V2 from another ST7789.
- The firmware's window is where it means it to be in the controller's memory: the three rows and three columns read inside it hold the frame, and so do its first and last columns and rows, while the column or row just outside each edge is black. The rest of the memory was not read.
- G10 carries a steady 2.09 V. Doubled, as the sheet's 100 kΩ over 100 kΩ asks, it is 4.17 V on VBAT_IN, the net of the cell and of the charger, whose limit is 4.2 V: the two agree.
- G43 clocks the microphone and G46 carries its data: a converter answers the clock with noise around an offset that settles, where a line held at one level would show no noise.
- The microSD slot's four lines are where the sheet draws them, and the slot works with no pull-up drawn on any card line, with the chip's own on MISO.

## What it does not settle

- **Whether the glass shows that window**: the reads compare the controller's memory with the firmware's frame and both use the same window. That the glass shows columns 52 to 186 and rows 40 to 279, that the colors are right and which way the picture faces take a person looking at it.
- **The divider's ratio.** The cell was not metered, so half is the sheet's figure and not a measurement. The charging slope was not seen either: the cell was already full.
- That the speaker sounds, and which slot the NS4168 plays with CTRL on its supply (T03).
- That the microphone hears: a sound played by two other boards beside it did not rise over its noise.
- The backlight and the RGB LED: G38 carries the dimming signal and G21 rests low, but nobody looked at either light.
- Any current, any rail (P03) and which carrier pads the base's pins touch (P04).

<!--
SPDX-FileCopyrightText: 2026 José M. Requena Plens
SPDX-License-Identifier: MIT
-->

# M5Stack Cardputer v1.1 (K132-V11): schematic

Kleidos boards: the Cardputer v1.1's connectivity in KiCad, documented from the vendor's public documentation, with Kleidos additions and corrections listed on page 1 (sources below and in `netlist.yaml`): every part, pin and net of the carrier board and of the Stamp-S3A core module that sits on it, with the values the vendor documents, laid out with this project's own layout and symbols. It tells what connects where and how: pull-ups and pull-downs with their values, series parts, the filter and protection parts on each interface, every rail and what feeds it, and the ESP32-S3 GPIO of every signal.

It was drawn on 2026-12-10, before the board reached the bench. The first bench record, of 2026-12-24, holds read-only reads of the chip, its flash and its eFuses ([`bench/`](bench/)); K12 and K14 cite it. The second, of 2026-12-25, reads the 74HC138 on G8, G9 and G11 and the 56 keys on the cells the print draws; it confirms the print and adds no entry. The third, of 2026-12-26, reads the key lines against the chip's internal pulls: G3 has a pull-up the print does not draw, whose place and value are not known, so it adds no entry either. Two more hold the straps the ROM latched (2026-12-25) and what the panel's controller, the battery divider, the audio lines and the microSD slot answer (2026-12-25 to 2026-12-27); both agree with the print and add no entry. What the other probes would settle is under "Open questions".

[`cardputer-v11.pdf`](cardputer-v11.pdf) has the seven pages, made to be read on a screen and followed by clicking; the export also writes one SVG per page into `svg/`, which git does not keep. Both are drawn with the Kleidos KiCad kit ([`_shared/kicad/`](../../_shared/kicad/), copied from the brand repository). The pages are A2, as the Cardputer-Adv's.

| Page | Sheet | What is on it |
| --- | --- | --- |
| 1 | Contents | One box per page with what is on it and its main parts, how to read the drawing, the notes (values, DNP, numbering, zones), the Kleidos additions and corrections with their sources, and the revision history |
| 2 | Power, ports and audio | Carrier sheet 1: the TP4057 charger, the internal cell's connector and its pads, the power switch and the MOSFET power path with its CN809J supervisor, the SY7088 5 V boost, the SY8089 3.3 V buck, the sockets the module plugs into, the reset and G0 buttons, the microSD socket, the Grove port and its supply switch, the IR emitter, the SPM1423 PDM microphone and the NS4168 I2S amplifier with its speaker connector |
| 3 | Keyboard | Carrier sheet 2: the 74HC138 decoder on G8, G9 and G11, its eight 22 Ω output resistors and the 56 keys in the vendor's four rows of 14, each between a decoder line Y0-Y7 and a GPIO key line (G13, G15, G3-G7), with no diodes |
| 4 | Stamp-S3A module | The module's sheet: the ESP32-S3FN8 with its RF path, crystal and decoupling, the JW5712 3.3 V buck, the LCD FPC connectors and the backlight load switch, the RGB LED, the module's G0 button, the USB-C with its fuse and ESD parts, and the module's pins |
| 5 | Power tree and rails | How power flows from the USB-C and the battery to every rail, with each part's enable; then every rail's nominal voltage, source, enable and where it is drawn |
| 6 | Nets and signals | Every rail and every net drawn on more than one page with the page/zone of its labels; the ESP32-S3 GPIO map, the pads (J5, J6, JP1-JP4, JP102, JP103) and the plated hole PHD101, every pull-up and pull-down |
| 7 | Parts | Every part: its value as printed, what it is, its nets (two-pin parts), whether it is fitted, and where it is drawn |

Pages 5 to 7 are written by the generator from `netlist.yaml`, not drawn by hand. There is no I2C table: no device on the board sits on an I2C bus (the Grove pair GI/GO is the only one, with its pull-ups, on the pulls table).

## What it is not

- Not the vendor's design files. The layout, the blocks and every symbol are this project's: the integrated circuits' and connectors' are the board's own (`cardputer-v11.kicad_sym`, the shared parts drawn as in the Cardputer-Adv's folder), and the passive parts, diodes, transistors, switches, plain connectors, pads and grounds are this project's generic ones (`kleidos.kicad_sym`). No symbol of KiCad's libraries is in these files. No vendor document is in this repository; the sources are cited below.
- Not a PCB design: no footprints, no part numbers beyond the ones the vendor prints, nothing about placement or routing.
- Not the battery base: the base is a third board with a sheet of its own (below), and what it connects to on the carrier is not documented.

## How to read it

As the Cardputer-Adv's schematic ([`../../cardputer/schematic/README.md`](../../cardputer/schematic/README.md), "How to read it"): pins connect by net labels; `[3/B2]` after a label names another page that carries the net and the zone of its label there, and is a link to it; a cross on a pin end means the pin is unconnected; a part's reference leads to its row in the parts list and back; named destinations (`cardputer-v11.pdf#nameddest=part-U7`) open the PDF at a part or a label. The PDF holds no script.

### Two boards, one numbering

- Both schematics number their parts from 1, so the module's parts are +100 here: its U1 (the ESP32-S3FN8) is U101, its M1 (the module's pins, STAMP-S3M) is M101, and so on. The carrier's designators are the vendor's.
- The module's pins land on the carrier's sockets P1 (Header 17) and P2 (Header 11). The carrier sheet draws both wired pin for pin to the module's footprint M1 (STAMP-S3-DIP-1.27): P1 pin n is module pin n (1-17) and P2 pin n is module pin 29 - n. The carrier's bookmark netlist gives M1's pins the nets of the P1 and P2 pins beside them; M1 is the module itself, so it is drawn once, as M101.
- A net the module and the carrier share takes the carrier's name: the module's `GPIO8` is `G8`, its `VDD_3V3` is `+3.3V`, its `VIN_5V` is `+5VIN`, its `TX` and `RX` are `G43` and `G44` (`aliases` in `netlist.yaml`).
- `GI` and `GO` are the vendor's names for the Grove pair (GPIO1 and GPIO2), kept as printed. `DGND` is the vendor's name for the amplifier's ground, joined to `GND` through R26 0Ω; it is drawn with its own ground symbol.
- Nets the vendor left unnamed have names of ours (`U2_FB`, `SD_CS`, `MIC_CLK`, `U7_Y7`...); `netlist.yaml` lists each with the name Altium generated for it. `BAT` is the net the print writes `BAT+` beside, and `+5VGrove` the name the Cardputer-Adv's sheet gives the same net.

## Sources

| Document | Version | Address | Read at | SHA-256 |
| --- | --- | --- | --- | --- |
| Cardputer schematic (the carrier) | Altium output 2023-09-18, 2 sheets; the same file the original Cardputer's page links (`.../481/Sch_M5Cardputer.pdf`) | <https://m5stack-doc.oss-cn-shenzhen.aliyuncs.com/1127/Sch_M5Cardputer.pdf>, listed on <https://docs.m5stack.com/en/core/Cardputer_v1.1> | the Internet Archive's copy of 2026-06-09 | `6016c1fe6099b9e3f0d0c88f07a3fba1aa44a3da8a7a91dd7040ad0fffa2041e` |
| Stamp-S3 schematic (the Stamp-S3A module) | v0.3.3 (Altium output 2024-09-11), 1 sheet | <https://m5stack-doc.oss-cn-shenzhen.aliyuncs.com/1150/Sch_StampS3_v0.3.3.pdf>, listed on the Cardputer v1.1, Cardputer-Adv and Stamp-S3A pages | the Internet Archive's copy of 2026-10-30 | `2f9610aecc5a5d2ee51b33c75df31cf90c7639d2997e7a2bb147ba8d46b46966` |
| Cardputer base schematic (not drawn) | Altium output 2023-09-18, 1 sheet | <https://m5stack-doc.oss-cn-shenzhen.aliyuncs.com/1127/M5Cardputer_Base.pdf>, listed on the v1.1 page | the Internet Archive's copy of 2026-06-09 | `29542fe18b8687e4bd5fe7c533decd6a21e434cac8ac4b3f4cb1a6dd407be2cc` |

The vendor's host did not answer from the machine that drew this on 2026-12-10, so the Internet Archive's copies were read.

| Vendor sheet | What is on it | Its facts are on |
| --- | --- | --- |
| Cardputer 1 (M5Cardputer) | Power, the module's sockets, buttons, microSD, Grove, IR, microphone, amplifier | page 2 |
| Cardputer 2 (KeyScan) | Key decoder and keys | page 3 |
| Stamp-S3 1 (StampS3_v0.3.3) | ESP32, DCDC, LCD, RGB LED, BTN-USER, USB, module pins | page 4 |

The connections were taken, pin by pin, from the netlist Altium wrote into each PDF's bookmarks (Nets → Pins, per sheet), and read against the printed pages; the values come from the printed pages. The module's parts and nets are the Cardputer-Adv folder's transcription of the same module file, checked again here against that file's bookmark netlist: every pin on the same net, and the twelve one-pin nets the vendor lists (unconnected ESP32 flash pins, GPIO45, S1 pin 3, the WS2812's DO) drawn unconnected.

The base sheet holds P1 (2P@1.25, the cell), F1 (fuse 0805 6V 2A) and the pads JP1-JP4: P1 pin 1 through F1 to VBAT, which reaches JP1 and JP3; P1 pin 2 on GND with JP2 and JP4. The base's pogo pins and which carrier pads they touch are on no sheet, so it is not drawn: drawing its VBAT and GND would join nets the print does not join.

The bench records in [`bench/`](bench/), all taken on the bench unit over its USB-C: on 2026-12-24, with its case closed, the chip's identity, the flash's JEDEC ID and the eFuses, read only ([`2026-12-24-esptool-chip-flash-efuse.md`](bench/2026-12-24-esptool-chip-flash-efuse.md)); on 2026-12-25, the decoder's address lines and the 56 keys, read by a Kleidos debug image and by a standalone key probe ([`2026-12-25-74hc138-key-matrix.md`](bench/2026-12-25-74hc138-key-matrix.md)); on 2026-12-26, the key lines' pulls and rise times, read by two Kleidos debug images ([`2026-12-26-key-line-pulls.md`](bench/2026-12-26-key-line-pulls.md)); the ROM's boot line with the latched straps, captured on 2026-12-25 ([`2026-12-25-boot-strap.md`](bench/2026-12-25-boot-strap.md)); and, from 2026-12-25 to 2026-12-27, the panel's controller, the battery divider, the audio lines and the microSD slot, read by three Kleidos debug images ([`2026-12-27-panel-battery-audio-microsd.md`](bench/2026-12-27-panel-battery-audio-microsd.md)).

## Kleidos additions and corrections

There are 15: 13 additions and 2 corrections, each in `kleidos` in `netlist.yaml`, marked on the drawing in amber and listed with its source on page 1; the triage is [`improvements.md`](improvements.md). K1-K6 are the Cardputer-Adv's K1-K6 on the same circuit (the v1.1 carrier's power path has the Adv's designators and values, but R4 and R6); K7-K15 are the Adv's module entries, on the same module file, with the Adv's bench citations left out because they are of another carrier; K12 and K14 cite the v1.1's own record instead.

| Ids | What | Source |
| --- | --- | --- |
| K1-K3 | Q1-Q3 are 12 V P-channel MOSFETs (1, 2, 5, 6, 8 drain; 3 gate; 4, 7 source): Q1 joins VBAT_IN to VBAT_OUT; Q2 (gate on GND) and Q3 meet source to source on BAT_SW. Marked on Q1_GATE, BAT_SW and Q3_GATE | LP3218DT1G datasheet Rev.B, p. 1 |
| K4 | VBAT_OUT takes the cell through Q1 only while +5VIN is under 4.00 V (U3 CN809J, push-pull, 140 ms minimum) | CN803/809/810 datasheet Rev 0, pp. 1, 2, 4 |
| K5 | R5 3.3KΩ sets the TP4057's charge current, about 0.30 A, to 4.2 V | TP4057 datasheet, p. 7 and its electrical table |
| K6 | +3.3V from U4 SY8089 is 0.6 V × (1 + 68K / 15K) = 3.32 V | AN_SY8089/SY8089A Rev 0.9A, pp. 2, 4 |
| K7, K8 | ANT101 is a 2.4 GHz 3D antenna; U103 a WS2812B-2020. Marked on ANT_FEED and GPIO21 | the Stamp-S3A documentation page, specifications |
| K9 | Correction: J102's block, titled "Type-A USB", is a USB-C port (`USB-TYPEC`, CC pull-downs R101, R102) | the Cardputer v1.1 and Stamp-S3A pages |
| K10-K13 | The straps: GPIO0 weak pull-up, GPIO3 floating, GPIO45 and GPIO46 weak pull-downs; GPIO0 and GPIO46 pick the boot mode, GPIO45 the VDD_SPI voltage unless an eFuse forces it, as the bench unit's does. On this board G3 is a key line and G46 the microphone's DAT | ESP32-S3 datasheet v2.2, Tables 3-1, 3-3, 3-4; for K12, [`bench/2026-12-24-esptool-chip-flash-efuse.md`](bench/2026-12-24-esptool-chip-flash-efuse.md) |
| K14 | FLASH_VCC is 3.3 V, the FN8's VDD_SPI voltage; on the bench unit the eFuses force it (`VDD_SPI_FORCE`, `VDD_SPI_TIEH` set) | ESP32-S3 datasheet v2.2, Tables 1-1, 3-4; [`bench/2026-12-24-esptool-chip-flash-efuse.md`](bench/2026-12-24-esptool-chip-flash-efuse.md) |
| K15 | Correction: C114 is 12pF; the print writes `12pF 12pF` | the Stamp-S3 schematic v0.3.3 itself (C109 on the crystal's other pin) |

## Files

| File | What it is | Edited by |
| --- | --- | --- |
| `netlist.yaml` | The facts: every component, its value, the vendor's sheet, each pin and its net; aliases, rails, ESP32 GPIO map, every pull-up and pull-down; the Kleidos additions and corrections | hand |
| `improvements.md` | The triage of every candidate addition or correction, with its evidence and status, and the bench probes that would settle what is open | hand |
| `bench/` | The bench records, one per probe: the board's state, the commands, the results and what they prove | hand |
| `layout.yaml` | How it is drawn: our symbols, which symbol each part takes, the sheets, blocks and rows, the power tree, the revision history | hand |
| `cardputer-v11.kicad_sch` + six child `.kicad_sch`, `cardputer-v11.kicad_sym`, `kleidos.kicad_sym`, `cardputer-v11.kicad_pro`, `sym-lib-table` | The KiCad project | generated |
| `links.json` | Where each link of the PDF lands, the named destinations and the bookmarks | generated |
| `cardputer-v11.pdf` | The pages | generated |

## Regenerate and check

```bash
.venv/bin/python _shared/kicad_schematic.py cardputer-v11   # KiCad files from netlist.yaml + layout.yaml
.venv/bin/python _shared/export_schematic.py cardputer-v11  # ERC, netlist check, PDF (+ links), SVGs, link check
.venv/bin/python _shared/check_schematic_links.py cardputer-v11 --list
```

The committed PDF is a fresh export in KiCad 10.0.9's container, as CI's schematic job makes it.

## What the schematic does not say

- Part numbers the print leaves out: the pads J5, J6, JP1-JP4, the keys S1-S56 and the buttons BTN1 and BTN2 (`SW-PB`), the slide switches SW1 and SW2 (`SW-SPDT`), the cell and speaker connectors (`Header 2`), the ferrite beads FB1-FB3 and the IR emitter (`IR`); on the module, as on the Cardputer-Adv's, ANT101 and L105.
- Carrier sheet 1 also holds a greyed-out R3 (1KΩ) and D3 (an LED) on VBAT_OUT. Altium's netlist leaves them out (R3 is also the Grove pull-up's designator), so they are not drawn.
- The pins the vendor connects to nothing are drawn unconnected: the TP4057's ~CHRG and ~STDBY (no charge-status signal reaches the ESP32), the WS2812's DO and the module button's pin 3.
- The NS4168's CTRL (pin 1) is on its own supply, AMP_VDD: drawn as wired. What that level selects (the channel, and that the amplifier cannot be shut down from a GPIO) is the NS4168 datasheet's, not read for this drawing (Open questions).
- G43 clocks both the microphone (U5 CLK, through R17) and the amplifier's LRCLK (U6, through R23): one net, as printed.
- The LCD panel, its controller and the key caps are not on the schematic: the panel reaches the module through J101 / J103.
- The cells' capacities: the connectors carry no value (`board.json` has the vendor's 120 mAh and 1400 mAh).

## Open questions

Each names what would settle it; the ids are those of [`improvements.md`](improvements.md).

- **Where the base lands (T10, P04).** The base's sheet puts its cell on two pads per pole, and no document says which carrier pads its pogo pins touch: JP3/JP4, on the internal cell behind the power switch, or JP1/JP2, on VBAT_IN. A continuity meter between the base's pins and the carrier's pads, base fitted, settles it.
- **GPIO3's strap with no key held (T05, P02).** The ROM's boot line on the unit, `boot:0x2b`, gives GPIO0 high, GPIO46 low with the microphone's DAT on it, GPIO45 low and GPIO3 high ([`bench/2026-12-25-boot-strap.md`](bench/2026-12-25-boot-strap.md)). The first three are settled. G3 is a key line, and whether a key was held at the reset that latched it is not known: the boot line after a power-up with nothing pressed settles it.
- **The rails and the charge current on the bench (T06, P03).** K6 (3.32 V), BOOST_OUT's 5.03 V by the printed formula and K5's 0.30 A are computed, not measured.
- **The NS4168's CTRL level (T03).** The datasheet the vendor links is in Chinese and was not read; until it is, nothing is added about what CTRL on VDD selects.
- **The SPM1423's SELECT on GND (T04).** Which clock edge the data comes on with SELECT low is the microphone datasheet's, not read for this drawing. The microphone does answer on G43 and G46 on the unit ([`bench/2026-12-27-panel-battery-audio-microsd.md`](bench/2026-12-27-panel-battery-audio-microsd.md)).
- **The 74HC138's outputs (T02).** That ~Y0-~Y7 are push-pull, one low at a time while ~E1, ~E2 low and E3 high enable it, is any 74HC138 datasheet's; no maker's datasheet was read for the cite, so no entry is added.
- **Keys and ghosting (T09).** With no diodes and push-pull decoder outputs, two keys pressed on one key line under different decoder lines join a low output to a high one through 44 Ω, and three keys forming a rectangle can show a fourth. A standalone key probe read both on the unit on 2026-12-25 ([`bench/2026-12-25-74hc138-key-matrix.md`](bench/2026-12-25-74hc138-key-matrix.md)): the two keys as both pressed, their line at 786 to 799 mV, and the fourth key, a T nobody pressed, on G3 with only R held on it, at 777 mV. How the Kleidos driver answers them is still to be read on the unit; neither is a fact for the drawing.
- **A pull-up on G3 (T14).** The unit's G3 rests high against the chip's pull-down where the other six key lines fall to 0 V ([`bench/2026-12-26-key-line-pulls.md`](bench/2026-12-26-key-line-pulls.md)); neither sheet draws what holds it. Where it sits, its value and its rail need the case opened.
- **The module's DC-DC U104 and the LCD connectors J101 / J103.** As on the Cardputer-Adv: the sheet draws a JW5712, where the Stamp-S3A page listed a MUN3CAD01-SC (the Internet Archive's capture of 2026-08-16, <https://web.archive.org/web/20260816134307id_/https://docs.m5stack.switch-science.com/en/core/Stamp-S3A>; the page as read on 2026-12-10 names no DC-DC part); both connectors carry a `/NC` suffix. Reading them needs the module out of the case.
- **C119.** A capacitor symbol valued `4.3nH`, as on the Cardputer-Adv's module sheet: kept as printed.

<!--
SPDX-FileCopyrightText: 2026 José M. Requena Plens
SPDX-License-Identifier: MIT
-->

# Cardputer v1.1 schematic: triage of candidate improvements

Working triage under the owner's rule of 2026-11-17 (AGENTS.md, "Schematics"): a detail the vendor's print does not show goes in when a primary source makes it certain, a drawing error of the print is corrected when the evidence settles it, and each is a `kleidos` entry in `netlist.yaml`, marked on the drawing and listed on page 1. Written on 2026-12-10, before the board reached the bench. The settled items are entries K1-K15 (T01 as K1-K6, T07 as K7-K15). What is still open is listed in README.md, "Open questions". The datasheets cited are the ones the Cardputer-Adv's entries were read on (its `improvements.md`, 2026-11-17): the same parts on the same circuit.

Status words: **settled** (a primary source makes it certain now; the element it takes is given), **needs bench** (a probe on the unit, listed at the end, settles it), **needs datasheet** (one document to read; not read in this pass), **open** (cannot be settled without opening the board; stays out), **no entry** (the print is right, or the fact is not for the drawing).

| Id | Claim | Evidence | Status |
| --- | --- | --- | --- |
| T01 | The power path: Q1-Q3 pins, the CN809J's threshold, the TP4057's charge current, the SY8089's output | The v1.1 carrier's page 1 has the Cardputer-Adv's power path part for part (U1 TP4057 with R5 3.3KΩ, U3 CN809J, Q1-Q3 LP3218DT1G, U4 SY8089 with R11 68KΩ / R13 15KΩ), net for net in the bookmarks; the Adv's K1-K6 rest on the datasheets of those parts | settled: K1-K6, as on the Adv |
| T02 | The 74HC138's outputs are push-pull and active low, one at a time, enabled by ~E1 and ~E2 low and E3 high | Common to every 74HC138; no maker's datasheet read for the cite in this pass | needs datasheet; the symbol names the pins as printed (with the bars) and adds nothing |
| T03 | The NS4168's CTRL on VDD selects a channel and leaves the amplifier on | The vendor links the NS4168 datasheet in Chinese (<https://m5stack.oss-cn-shenzhen.aliyuncs.com/resource/docs/datasheet/core/NS4168_CN_datasheet.pdf>); not read | needs datasheet; `board.json` says only what the sheet shows (no GPIO reaches CTRL) |
| T04 | The SPM1423's SELECT on GND fixes the clock edge its data comes on | The vendor links the SPM1423HM4H-B datasheet (<https://m5stack.oss-cn-shenzhen.aliyuncs.com/resource/docs/datasheet/core/SPM1423HM4H-B_datasheet_en.pdf>); not read | needs datasheet |
| T05 | What the ROM latches on GPIO46 with the microphone's DAT on it, and on GPIO3 with the keyboard on it | The datasheet gives the weak pulls (K12, K13); a PDM microphone without a clock normally leaves its output undriven, which is an expectation, not a source | needs bench (P02) |
| T06 | The rails' values and the charge current | K5, K6 and BOOST_OUT's 5.03 V (1.2 × (150K / 47K + 1), the printed formula) are computed | needs bench (P03) |
| T07 | The module's entries: antenna, LED, USB-C, straps, VDD_SPI, C114 | The same Stamp-S3 v0.3.3 file the Cardputer-Adv's K10-K19 rest on; the Adv's bench citations (its ROM line, its I2C scan) are of another carrier and are left out | settled: K7-K15 |
| T08 | G43 drives both the microphone's CLK and the amplifier's LRCLK | The bookmarks: G43 on R17 and R23 (and the module's TX through R105); the vendor's pin map lists G43 for both | no entry (the print shows it); README says it |
| T09 | Ghost keys: no diodes in the matrix | The bookmarks: each switch between a Y line and a key line, no diode on page 2 | no entry (an inference about behavior, for the firmware to test) |
| T10 | Where the base's pogo pins land on the carrier | The base sheet puts VBAT on JP1 and JP3, GND on JP2 and JP4; the carrier has JP1 on VBAT_IN, JP2 on GND, JP3 on BAT, JP4 on GND; no document says which pair the pins touch | needs bench (P04); the base stays off the drawing |
| T11 | Part numbers the print leaves out (pads, keys, buttons, switches, connectors, ferrites, IR1) | No vendor document gives them | open |
| T12 | The module's U104 (JW5712 on the sheet, MUN3CAD01-SC on the Stamp-S3A page as captured on 2026-08-16, no DC-DC part on it as read on 2026-12-10), J101 / J103's `/NC`, C119's `4.3nH` | As on the Cardputer-Adv (its T03, T05, T06) | open; drawn as printed |

## Bench probes (when the unit arrives; none needs the case opened but P04)

| Id | Settles | What to do |
| --- | --- | --- |
| P01 | that G8, G9, G11 drive the decoder and no I2C device answers there | The debug console's GPIO reads with the decoder addressed in turn; an I2C scan on G8/G9 should find nothing |
| P02 | T05 | Read the ROM's boot line (`boot:0x..`) at a power-up with nothing pressed, and decode it with the ESP32-S3 TRM's GPIO_STRAP_REG bits |
| P03 | T06 | A multimeter on a microSD breakout's VDD (+3.3V) and on the Grove port's VCC with SW2 on 5VOUT, on battery and on USB; an inline USB-C meter at two charge states |
| P04 | T10 | With the base off, continuity from each base pogo pin to its P1 pin; with the carrier's pads in sight, which pads the pins rest on |

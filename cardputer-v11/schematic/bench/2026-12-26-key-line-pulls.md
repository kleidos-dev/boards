<!--
SPDX-FileCopyrightText: 2026 José M. Requena Plens
SPDX-License-Identifier: MIT
-->

# The key lines' pulls and rise times, and the base's cell (2026-12-26)

What each of the seven key lines does with no key down, against the ESP32-S3's internal pulls, and how fast it rises on them; and which battery base the unit wears. The bench unit is the Cardputer v1.1 of the Kleidos bench, the one of the 2026-12-24 and 2026-12-25 records, on USB from the bench hub, with nobody at the keyboard; private identifiers are left out of this record. No meter was used: every voltage is the ESP32-S3's own ADC.

Two `cardputer_v11_debug` builds of the Kleidos firmware on ESP-IDF 6.1.1 took the readings over their debug console: the levels and voltages with ELF digest `1d6a10c17ad428f0`, the rise times with `6e4ce88f0c26c795`. The command is `KBDSENSE? <line> <pull>`, from the console's `src/debug/debug_key_matrix.cpp`: it selects Y0 to Y7 in turn, waits 500 µs on each and reads the key line's level and its voltage, 8 conversions averaged at the ADC's widest range, with the pull asked for.

## Results

### Levels with no key down

The lowest and highest of the eight addresses. `KBDRW` read 56 of 56 keys open before.

| Key line | Pull-down alone | Pull-up and pull-down | No pull |
| --- | --- | --- | --- |
| G13 | 4 to 6 mV, low | 1444 to 1461 mV, low | drifts, 330 to 2369 mV |
| G15 | 3 to 7 mV, low | 1441 to 1454 mV, low | drifts, 261 to 2447 mV |
| G3 | **2501 to 2510 mV, high** | **2754 to 2766 mV, high** | **3162 mV (the converter's top), high** |
| G4 | 0 mV, low | 1454 to 1463 mV, low | drifts, 1031 to 3015 mV |
| G5 | 0 mV, low | 1455 to 1467 mV, low | drifts, 923 to 2912 mV |
| G6 | 0 mV, low | 1440 to 1450 mV, low | drifts, 907 to 2982 mV |
| G7 | 0 mV, low | 1446 to 1460 mV, low | drifts, 1043 to 2964 mV |

### Rise on the internal pull-up

The pad holds its line at 0 V for 5 µs as an open-drain output, lets go, and the program counts until the line reads high, 30 times on each line. The microseconds the reading itself takes are in the figure.

| Key lines | Read high after |
| --- | --- |
| G13, G15 | 9 to 10 µs |
| G3, G4, G5, G6, G7 | 4 to 5 µs |

### The base

The owner, with the unit in hand on 2026-12-25: the battery base is fitted, and it is marked 1400 mAh. No discharge has measured either cell.

## What it proves

- G3 has a pull-up to a high rail that neither sheet draws: the other six key lines fall to 0 V under the internal pull-down and float with no pull, and G3 does neither. On the ESP32-S3's nominal 45 kΩ for the internal pull and 3.3 V, the two readings with a pull-down put it at 10 to 14 kΩ, computed; the internal pulls are not trimmed and the ADC is least exact near its top.
- The other six key lines have no pull of a usual value of their own, as the print draws them.

## What it does not settle

- Where that pull-up sits, on the module or on the carrier, what it is for, and its value: the case was not opened and no resistance was measured. It may bear on what the ROM latches on G3 at a power-up (T05, P02), which is still not read.
- Why G13 and G15 rise more slowly than the other five.
- Which carrier pads the base's pogo pins touch (P04), and either cell's real capacity.

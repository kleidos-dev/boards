<!--
SPDX-FileCopyrightText: 2026 José M. Requena Plens
SPDX-License-Identifier: MIT
-->

# P02: the ROM's boot line and the latched straps (2026-12-25)

Probe P02 of `../improvements.md` (T05), all but one half of it: what the ESP32-S3 latched on its strapping pins with the microphone's DAT on G46 and a key line on G3. It settles GPIO0, GPIO45 and GPIO46; GPIO3 with no key held stays open. The bench unit is the Cardputer v1.1 of the Kleidos bench, the one of the 2026-12-24 record, on USB from the bench hub with nobody at the board; private identifiers are left out of this record.

The line is the ROM's own, printed before any firmware runs. It came over the module's USB-C (the ESP32-S3's USB-Serial/JTAG) when the port was opened with a reset, twice on that day, more than ten hours apart. The image on the board, a Kleidos `cardputer_v11_debug` build, does not matter to it.

## What came back

The same both times:

```text
ESP-ROM:esp32s3-20210327
Build:Mar 27 2021
rst:0x15 (USB_UART_CHIP_RESET),boot:0x2b (SPI_FAST_FLASH_BOOT)
```

## How the value reads

`boot:` prints the GPIO strapping register (`GPIO_STRAP_REG`). The *ESP32-S3 Technical Reference Manual* v1.8, Register 6.15 (p. 506), gives its bits: bit 2 GPIO46, bit 3 GPIO0, bit 4 GPIO45, bit 5 GPIO3. The Cardputer-Adv's record reads the same value the same way ([`../../../cardputer/schematic/bench/2026-11-17-boot-strap.md`](../../../cardputer/schematic/bench/2026-11-17-boot-strap.md)).

| Pin | Bit | Latched | On this board |
| --- | --- | --- | --- |
| GPIO0 | 3 | 1 | the side key, released, and its pull-ups R18 and R104 |
| GPIO46 | 2 | 0 | the microphone's DAT, through R16 |
| GPIO45 | 4 | 0 | nothing |
| GPIO3 | 5 | 1 | a key line |

Reset 0x15 is a core reset (TRM Table 7.1-1, p. 528), and the straps are sampled only at a chip reset (TRM Section 8.1, p. 534). So the value is what the pins latched at the board's last chip reset (a power-up, or a press of the reset key), not at these two resets. The logs do not say when that was, nor whether a key was held then. The latched GPIO0 says the side key was not; GPIO45 and GPIO46 are on no key; GPIO3 is on a key line, so its value alone could be a key's.

## What it proves

- GPIO46 latched low with the microphone's DAT attached: the microphone did not hold the strap high, and with GPIO46 low it is GPIO0 that picks the boot mode, as the vendor's procedure for download mode (G0 held while USB-C is plugged in) needs.
- GPIO0 latched high and the chip booted from flash.
- GPIO45 latched low, as its weak pull-down gives. It does not set the flash supply on this unit, whose eFuses do (the 2026-12-24 record).
- GPIO3 latched high at that reset. The chip gives it no pull of its own, and the 2026-12-26 record finds a pull-up on this unit's G3 that no sheet draws; the two agree.

## What it does not settle

- What GPIO3 latches with no key held, the half of P02 that stays open: a key held on G3's line at the reset that took the sample would have tied the pin to a decoder output, which can be high. A power-up with nothing pressed, and this line read after it, settles it.
- A power-up with G0 held, which should select download boot: it needs a person at the key.
- A power-up with a key held. GPIO3 has no part in the boot mode; it picks the JTAG source, and only once an eFuse this unit has not burned says so.

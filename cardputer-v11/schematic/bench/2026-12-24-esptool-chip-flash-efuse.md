<!--
SPDX-FileCopyrightText: 2026 José M. Requena Plens
SPDX-License-Identifier: MIT
-->

# P05: ESP32-S3, flash ID, PSRAM and eFuses (2026-12-24)

Probe P05 of `../improvements.md` (T13): what the chip on the module says about itself. Read only, over the module's own USB-C (the ESP32-S3's USB-Serial/JTAG), through the ROM download mode that esptool enters over that port; nothing was written to flash or eFuse, no eFuse was burned, and the case was not opened. The bench unit is the Cardputer v1.1 of the Kleidos bench, powered from the bench hub's USB port; private identifiers (its MAC, which is also its USB serial number, the chip's optional unique ID and the port) are left out of this record.

Tools: esptool v5.7.0 and espefuse v5.7.0. Commands, each with `--chip esp32s3 -p <port>`: `esptool chip-id`, `esptool flash-id`, `espefuse summary`. The ROM answers these reads, so the running firmware does not matter to them; the image found on the board, and left on it, is M5Stack's stock one (below). Its partition table and image headers were read from a backup of the whole flash taken the same day, not from the running board:

1. `esptool -p <port> -b 921600 read-flash 0 ALL stock.bin`, run twice; both 8,388,608-byte reads had the same SHA-256.
2. The partition table (0x8000, 0xc00 bytes), the bootloader (0x0) and the factory app (0x10000, 0x400000 bytes) cut out of `stock.bin` with `dd` into `pt.bin`, `boot.bin` and `app.bin`.
3. ESP-IDF 6.0.3's `components/partition_table/gen_esp32part.py pt.bin`, which prints the table as CSV.
4. `esptool --chip esp32s3 image-info boot.bin` and `esptool --chip esp32s3 image-info app.bin`: the image headers and the app description.

## Results

| Read | Output (identifiers removed) |
| --- | --- |
| Chip | ESP32-S3 (QFN56), revision v0.2 |
| Features | `Wi-Fi, BT 5 (LE), Dual Core + LP Core, 240MHz, Embedded Flash 8MB (GD)` |
| Crystal | 40 MHz, esptool's fixed value for the ESP32-S3 (its `get_crystal_freq()` returns 40 for this chip; nothing is measured) |
| USB mode | USB-Serial/JTAG |
| Flash JEDEC ID | manufacturer `0xc8`, device `0x4017` (memory type `0x40`, density `0x17` = 64 Mbit); detected size 8 MB |
| eFuse `PKG_VERSION`, `WAFER_VERSION_MAJOR`, `WAFER_VERSION_MINOR` | `0`, `0`, `2` (revision v0.2) |
| eFuse `BLK_VERSION_MAJOR`, `BLK_VERSION_MINOR` | `ADC calib V1` (1), `3` |
| eFuse `FLASH_CAP`, `FLASH_VENDOR`, `FLASH_TEMP`, `FLASH_TYPE` | `8M`, `GD`, `85C`, `4 data lines` |
| eFuse `PSRAM_CAP`, `PSRAM_CAP_3`, `PSRAM_VENDOR`, `PSRAM_TEMP` | `None`, `False`, `None`, `None` (`PSRAM_CAPACITY` 0) |
| eFuse `VDD_SPI_FORCE`, `VDD_SPI_TIEH`, `VDD_SPI_XPD` | `True`, `VDD_SPI connects to VDD3P3_RTC_IO`, `True` (each `0b1`) |
| espefuse's verdict | `Flash voltage (VDD_SPI) set to 3.3V by efuse.` |
| eFuse `SECURE_BOOT_EN`, `SPI_BOOT_CRYPT_CNT`, `DIS_DOWNLOAD_MODE` | `False`, `Disable`, `False` |
| eFuse `DIS_USB_JTAG`, `DIS_PAD_JTAG`, `SOFT_DIS_JTAG`, `DIS_USB_SERIAL_JTAG` | `False`, `False`, `0`, `False` |
| eFuse `KEY_PURPOSE_0` to `KEY_PURPOSE_5`, `BLOCK_KEY0` to `BLOCK_KEY5`, `WR_DIS`, `RD_DIS` | all `USER`, all zero, `0`, `0` |

The stock image, from the flash backup:

| Field | Value |
| --- | --- |
| Image header at 0x0 and 0x10000 | DIO, 80 MHz, 8 MB |
| Partition table at 0x8000 | `nvs` 0x9000 (0x5000), `phy_init` 0xf000 (0x1000), `factory` 0x10000 (0x400000, 4 MB), `storage` 0x410000 (0x100000, 1 MB, data subtype 0x81, FAT); no OTA slot |
| App description | project `cardputer`, built 2025-04-18 with ESP-IDF v4.4.6, chip revisions v0.0 to v0.99, secure version 0 |

## What it proves

- U101 is an ESP32-S3FN8, read from the chip itself: package 0 (QFN56) with 8 MB of GigaDevice flash in the package, revision v0.2, one of the two revisions the datasheet's Table 1-1 lists for the FN8.
- The flash in the package answers JEDEC ID `0xc8 0x40 0x17`: GigaDevice's manufacturer byte, 64 Mbit (8 MB), quad (`FLASH_TYPE` 4 data lines), and the eFuses record the same vendor and capacity. The FN8's flash vendor is a new fact; the vendor's pages and the module's sheet name none.
- No PSRAM: the PSRAM eFuses are blank and the feature line lists none, which agrees with `board.json`'s `absent` entry.
- FLASH_VCC is 3.3 V, and on this unit an eFuse sets it: `VDD_SPI_FORCE` is burned with `VDD_SPI_TIEH` on VDD3P3_RTC_IO, so the GPIO45 strap does not decide the flash supply (K12, K14). Whether every Stamp-S3A leaves the factory so fused is not settled by one unit.
- Side observation, used by the Kleidos firmware's port and by no claim of the drawing: no security, JTAG, USB or download-mode eFuse is burned and every key block is empty, so the chip is fully open; the stock image keeps one 4 MB factory app and a 1 MB FAT partition, and has no OTA slot.
- It does not settle what the ROM latches on GPIO3 and GPIO46 (T05, P02): the ROM's boot line was not read.
- It does not measure the crystal: esptool prints 40 MHz for every ESP32-S3, so X101's 40 MHz rests on the module's sheet alone.

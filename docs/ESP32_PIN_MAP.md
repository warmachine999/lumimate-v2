# LumiMate V2 — ESP32-S3-WROOM-1-N16R8 Pin Map

**Status:** Candidate pin assignment for schematic planning. Not yet released for PCB routing.

## 1. Module constraints checked

For the ESP32-S3-WROOM-1-N16R8:
- GPIO35, GPIO36, and GPIO37 are occupied by the module's octal PSRAM and must not be used.
- GPIO19 and GPIO20 are the native USB D− / D+ pins.
- GPIO0, GPIO3, GPIO45, and GPIO46 are strapping pins; keep external circuits from forcing incorrect levels during reset.
- GPIO26–GPIO34 are not used in this candidate map.
- GPIO43/GPIO44 remain available for UART0 programming and Serial Monitor.
- Keep the module's 2.4 GHz antenna area clear and place it at a board edge.

## 2. Proposed GPIO allocation

| Function | ESP32 GPIO | Notes |
|---|---:|---|
| NFC antenna address A0 | GPIO4 | AAHCT decoder address input |
| NFC antenna address A1 | GPIO5 | AAHCT decoder address input |
| NFC antenna address A2 | GPIO6 | AAHCT decoder address input |
| NFC antenna address A3 | GPIO7 | AAHCT decoder address input |
| NFC antenna address A4 | GPIO8 | AAHCT decoder address input |
| NFC antenna address A5 | GPIO9 | AAHCT decoder address input |
| WS2812B LED data | GPIO10 | One serial chain, 5 V AHCT125 buffer |
| Shared SPI MOSI | GPIO11 | ST25R3916B + MicroSD |
| Shared SPI SCK | GPIO12 | ST25R3916B + MicroSD |
| Shared SPI MISO | GPIO13 | ST25R3916B + MicroSD |
| NFC reader chip select | GPIO14 | Active low |
| MicroSD chip select | GPIO15 | Active low |
| NFC reader IRQ | GPIO16 | Interrupt input |
| NFC reader reset | GPIO17 | Reset output |
| Root decoder global enable | GPIO18 | Active high; external pull-down keeps all branches disabled at reset |
| USB D− | GPIO19 | Native USB |
| USB D+ | GPIO20 | Native USB |
| Optional I²C SDA | GPIO1 | For STUSB4500 configuration/monitoring and future power monitor |
| Optional I²C SCL | GPIO2 | For STUSB4500 configuration/monitoring and future power monitor |
| MicroSD card detect | GPIO21 | Optional; use socket switch with defined pull-up |

## 3. Bus plan

- Use one SPI host for ST25R3916B and MicroSD with separate chip-select signals.
- Start with a conservative shared SPI clock no higher than 10 MHz because the ST25R3916B SPI interface is specified up to 10 Mbit/s. The SD card can be run at the same clock until a separate bus is justified.
- Keep each chip-select inactive while the other device is selected.
- Implement the ST25R3916B errata workaround for interrupt-status register reads: after sending the interrupt-status register address bits, keep MOSI low for the required read sequence.
- Use the I²C pins only if the PD controller needs runtime configuration or status. The STUSB4500 can run autonomously from its programmed NVM profile; retain pads or a programming header for configuration.

## 4. Reset and boot safety

- GPIO18 root decoder enable is active high. Add an external pull-down so the decoder tree is disabled before firmware configures GPIOs.
- Keep GPIO0, GPIO3, GPIO45, and GPIO46 free of circuits that could disturb strapping levels.
- Do not use GPIO35–GPIO37 on the N16R8 module.
- USB D+/D− remain dedicated to native USB programming/debug.
- Define LED data low during reset using a buffer-enable or suitable pull-down strategy so LEDs do not flash unpredictably.
- Define NFC chip select and SD chip select high with external pull-ups.
- Add reset/boot buttons and the Espressif-recommended EN timing/decoupling circuit.

## 5. Pin-map release checks

Before schematic freeze:
1. Verify every selected GPIO against the exact KiCad symbol and module datasheet revision.
2. Check boot strap levels with every connected peripheral powered and unpowered.
3. Confirm the 5 V AAHCT138 input VIH is met by 3.3 V ESP32 outputs.
4. Confirm GPIO18's reset pull-down holds the HCT tree disabled.
5. Confirm SPI sharing and ST25R3916B errata workaround in firmware.
6. Confirm the LED data buffer is high impedance or low during reset.
7. Confirm the ESP32 module antenna keepout and USB routing.

No pin is considered final until this table is reflected in the KiCad schematic and reviewed against the module datasheet.

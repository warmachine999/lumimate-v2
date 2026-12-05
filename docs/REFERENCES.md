# LumiMate V2 — External References and Image Credits

The repository README embeds external images solely as technical references. They are not images of the LumiMate V2 PCB or proof that a particular module or NFC layout has been selected for final production.

## ESP32-S3 development board reference

- Image: https://shopapi.schukat.com/medias/2400Wx2400H-Default-WorkingFormat-Espressif-ESP32-S3-DevKitC-1.png
- Product page: https://shop.schukat.com/de/de/EUR/Espressif-Systems/ESP32-S3-DEVKITC-1-N8R8/p/81097
- Platform reference: https://www.espressif.com/en/products/devkits/esp32-devkitc/overview
- Use in README: representative ESP32-S3 development-board photo only. The final LumiMate main PCB is not this DevKit.

## NFC antenna PCB prototype reference

- Image: https://image.3001.net/images/20251013/1760365270_68ed0ad6a7aaa5e233bd2.jpg
- Article/source: https://www.anquanke.com/post/id/312592
- Article credits the prototype to hediandian and describes it as an early NFC-A / ESP32-S3 hardware project.
- Use in README: general visual reference for an NFC PCB with a planar loop antenna. It is not LumiMate's reader choice, antenna geometry, or PCB design.

Consult each source's reuse terms before rehosting or redistributing the original image files. LumiMate V2 does not claim ownership of the referenced images.


## Primary engineering references

- Espressif, [ESP32-S3 Hardware Design Guidelines — Schematic Checklist](https://docs.espressif.com/projects/esp-hardware-design-guidelines/en/latest/esp32s3/schematic-checklist.html). Use for the module/chip support circuit, power, reset, flash/PSRAM, USB, and GPIO review. Espressif recommends a 3.3 V supply capable of at least 500 mA for the ESP32-S3 and describes local decoupling and input protection.
- STMicroelectronics, [AN6121 Rev. 2 — NFC coil multiplexer for multi-antenna switching](https://www.st.com/resource/en/application_note/an6121-how-to-implement-an-nfc-coil-multiplexer-for-multiantenna-switching-stmicroelectronics.pdf). Reference for multi-antenna switching and unselected-coil suppression.
- STMicroelectronics, [AN5276 Rev. 6 — Antenna design for ST25R3916/16B and related devices](https://www.st.com/resource/en/application_note/dm00591454-antenna-design-for-st25r3916-stmicroelectronics.pdf). Use for antenna electrical parameters, Q factor, matching network and receive-path limits.
- STMicroelectronics, [AN5240 Rev. 5 — Layout recommendations for ST25R3916/16B and related devices](https://www.st.com/resource/en/application_note/an5240-layout-recommendations-for-the-design-of-boards-with-the-st25r391616b-1717b-18-and-2020b-devices-stmicroelectronics.pdf). Use for RF layout, differential RFO/RFI routing, matching-network placement, and ground-return continuity.
- STMicroelectronics, [ST25R3916B product and documentation page](https://www.st.com/en/nfc/st25r3916b.html). Source for the latest datasheet, errata, layout notes, and firmware documentation.
- Texas Instruments, [SN74AHCT138 product page and datasheet](https://www.ti.com/product/SN74AHCT138). Source for TTL-compatible 3.3 V inputs at 5 V supply, active-low outputs, enable behavior, and package options.
- Worldsemi, [WS2812 family](https://www.world-semi.com/web/index.php?classid=302&lanstr=en&topclassid=16). Select the exact LED suffix and use its own datasheet for current, timing, footprint, and thermal limits.


## Additional pre-fabrication calculation references

- STMicroelectronics, [AN2972 Rev. 10 — How to design an antenna for dynamic NFC tags](https://www.st.com/resource/en/application_note/an2972-how-to-design-an-antenna-for-dynamic-nfc-tags-stmicroelectronics.pdf). Its square-loop inductance equation and PCB antenna keepout/layout guidance are used as a first-pass geometry reference; the reader antenna still requires ST25R-specific matching.
- STMicroelectronics, [AN6134 Rev. 1 — Guidelines for crystal oscillator design on ST25 NFC readers](https://www.st.com/resource/en/application_note/an6134-guidelines-for-crystal-oscillator-design-on-st25-nfc-readers-stmicroelectronics.pdf). Use for load capacitance, ESR, drive level, negative-resistance margin, frequency tolerance, and crystal placement.
- Abracon, [ABM10W crystal series datasheet](https://abracon.com/datasheets/ABM10W.pdf). Leading 27.12 MHz candidate: ABM10W-27.1200MHZ-8-D1X-T3; confirm exact ordering code and current availability before BOM release.
- STMicroelectronics, [ES0649 Rev. 1 — ST25R3916B device limitations](https://www.st.com/resource/en/errata_sheet/es0649-st25r3916b-st25r3917b-st25r3919b-and-st25r3920b-device-limitations-stmicroelectronics.pdf). Firmware must implement the documented SPI interrupt-status read workaround: drive MOSI low after the interrupt-status register address bits.

- Texas Instruments, [TUSB320LAI Type-C CC controller](https://www.ti.com/product/TUSB320LAI) — use in sink mode to detect default / 1.5 A / 3 A source-current advertisement; no PD voltage negotiation.
- Texas Instruments, [BQ25792 buck-boost battery charger](https://www.ti.com/product/BQ25792) — 5 V input-compatible, 1–4 cell charger with NVDC power path and battery supplement.
- STMicroelectronics, [ST8R00 boost converter](https://www.st.com/en/power-management/st8r00.html) — dedicated 4–6 V input, 6–12 V output switch-gate supply; not the main power rail.
- Texas Instruments, [TPS543620 4–18 V input, 6 A synchronous buck converter](https://www.ti.com/product/TPS543620).
- Texas Instruments, [TPS62162 3–17 V input, 1 A step-down converter](https://www.ti.com/product/TPS62162).
- Coilcraft, [XEL5050-222MEC 2.2 µH power inductor](https://www.coilcraft.com/en-us/products/power/high-voltage-inductors/xel/xel5050/xel5050-222/).
- Texas Instruments, [SN74AHCT138PWR 5 V TTL-input decoder](https://www.ti.com/product/SN74AHCT138/part-details/SN74AHCT138PWR).

- GCT, [USB4105 USB Type-C receptacle](https://gct.co/connector/usb4105).
- Molex, [104031-0811 microSD push-pull socket specification](https://www.molex.com/content/dam/molex/molex-dot-com/products/automated/en-us/productspecificationpdf/104/104031/PS-104031-001-001.pdf).
- Texas Instruments, [TPD2EUSB30 USB data-line ESD protection](https://www.ti.com/product/TPD2EUSB30).
- Texas Instruments, [TPD4E05U06 four-channel ESD protection](https://www.ti.com/product/TPD4E05U06).

- STMicroelectronics, [AN6121 Rev. 2 — NFC coil multiplexer for multi-antenna switching](https://www.st.com/resource/en/application_note/an6121-how-to-implement-an-nfc-coil-multiplexer-for-multiantenna-switching-stmicroelectronics.pdf) — six-antenna proof-of-concept; conclusion states up to 84 antennas depending on dimensions.
- Texas Instruments, [BQ25792 product and datasheet](https://www.ti.com/product/BQ25792) — 1–4 cell buck-boost charger, 5 V input support, NVDC power path and battery supplement mode.
- Texas Instruments, [TUSB320LAI Type-C current detection](https://www.ti.com/product/TUSB320LAI) — detects default, 1.5 A and 3 A Type-C current advertisement.
- Texas Instruments, [TPS543620 6 A synchronous buck](https://www.ti.com/product/TPS543620) — 4–18 V input, 6 A class output regulator candidate for the 5 V rail from a 2S SYS voltage.
- Texas Instruments, [SN74AHCT138PWR 3-to-8 decoder](https://www.ti.com/product/SN74AHCT138/part-details/SN74AHCT138PWR) — 5 V AHCT logic with TTL-compatible inputs for ESP32-S3 3.3 V address signals.

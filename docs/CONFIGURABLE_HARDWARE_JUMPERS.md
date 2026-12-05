# LumiMate V2 — Configurable Hardware and Solder-Jumper Strategy

**Status:** Adopted as a PCB design rule for the single V2 board. Jumper positions are design provisions, not permission to connect electrically incompatible circuits.

## Purpose

V2 is the only planned PCB fabrication. Where a component value, antenna-matching approach, power option, or signal route remains uncertain, the PCB should provide a controlled way to select between alternatives without requiring another PCB revision.

## Approved selection methods

1. **Three-pad solder jumper (A–COM–B):** COM is connected to A or B, but never both. Use this for mutually exclusive routes.
2. **0-ohm resistor option:** Place separate 0-ohm resistor footprints for alternate routes. Populate only the selected route; mark the other as DNP.
3. **Optional component footprints:** Add unpopulated capacitor/resistor positions where later tuning may require them. Label every DNP position.
4. **Test points:** Provide accessible pads for supply rails, enable signals, decoder outputs, RF control signals where safe, and ground.
5. **Configurable antenna matching:** Where calculations show a legitimate tuning range, provide documented alternative component footprints or a tuning network. Do not put arbitrary jumpers directly in the 13.56 MHz RF path unless the RF model includes their parasitics.

## Rules for every selectable circuit

- Give each option a reference designator and a clear silkscreen label, such as SJ_NFC_MATCH_A / SJ_NFC_MATCH_B.
- Include a schematic note and BOM assembly instruction stating which option is populated by default.
- Make mutually exclusive options physically obvious. Add a warning if closing both could short supplies, connect two outputs, or detune the RF network.
- Define safe startup behavior when no option is populated.
- Check the open-jumper capacitance, closed-jumper resistance, pad geometry, solder-mask opening, and nearby copper.
- For RF options, include pad and jumper parasitics in the 13.56 MHz matching and coupling model.
- Do not use a jumper to select between two live power sources unless reverse-current blocking and source priority are explicitly designed.
- Do not use a jumper as a substitute for a required protection component, current limit, or safety interlock.
- Add a configuration table to the fabrication/assembly notes so PCBWay assembly and later hand modification are unambiguous.

## LumiMate V2 places where options may be useful

| Circuit area | Possible selectable provision | Must verify |
|---|---|---|
| NFC antenna matching | Alternate C0G capacitor/resistor footprints or a documented matching branch | Coil L/R/Q, parasitic capacitance, resonance, bandwidth, field strength |
| NFC selector control | Optional logic pull-up/down or enable routing footprints | Reset-safe state, decoder polarity, gate voltage, break-before-make |
| NFC reader support | Optional damping/filter positions only where ST reference design permits | Reader stability, RF waveform, losses, EMC |
| USB-C input | Optional current-limit/configuration resistor footprints | Type-C source advertisement, charger input limits, connector rating |
| 5 V power rail | Alternate inductor/capacitor footprints only if the regulator layout supports them | Stability, ripple, saturation, RMS current, thermal rise |
| Battery path | A clearly labelled battery disconnect/provision if required by the chosen charger topology | Reverse current, inrush, battery protection, safe isolation |
| LED power | Optional current/brightness measurement shunt footprint | Voltage drop, dissipation, sensing accuracy |

## NFC-specific caution

Antenna selection and antenna tuning are RF-critical. The 64 antenna branches must follow the selected ST AN6121 topology. A solder jumper may be used to select a documented engineering alternative, but it must not bypass the branch isolation network or connect two antenna coils together. Never populate both alternatives unless the schematic explicitly shows that both are intended to be active.

For the 64-coil array, keep the default design as one selected antenna at a time. The global disable state must remain safe during boot, reset, and address changes. The decoder must not momentarily select two antennas during switching.

## Power-specific caution

The board's USB-C input remains 5 V only. Any alternative power-path footprint must preserve the selected charger/controller's required topology. Do not add a simple solder bridge that directly joins USB VBUS to the battery or joins two regulator outputs.

## Required design deliverables

Before schematic freeze:
- A jumper/option table listing designator, function, default population, alternate population, and risk if both are populated.
- A KiCad schematic annotation for each option.
- BOM notes using DNP/0-ohm population states.
- Verification of the default electrical state with every optional part unpopulated.
- RF re-calculation for any option that changes the antenna or matching network.

**Design principle:** Add flexibility where it reduces the risk of the one V2 fabrication, but keep the default circuit complete, deterministic, and buildable.
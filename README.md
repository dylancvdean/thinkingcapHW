# ThinkingCap hardware — revision in progress

The KiCad source is a draft, not a fabrication release or a validated EEG device.
The existing Gerber ZIP, drill files, placement files, STEP model, and XLSX BOM
describe the original revision and must not be used to manufacture the revised
source. They have not been regenerated.

## Corrections made to the original board

- USB-C CC1 and CC2 now have independent 5.1 kΩ pull-downs (R2 and new R6).
- USB connector shield lands connect to ground. Netless copper artwork in the
  imported connector footprint was removed.
- U4's exposed pad (pin 9) is present in the symbol and connected to ground on
  the PCB, with a through via and a connection to VSS.
- U1 specifies INA333AIDRGR, matching the existing 3 × 3 mm WSON footprint.
- SW2 uses an Omron B3U-3000P momentary switch and connects to PB2, matching the
  firmware's calibration input. Its smaller footprint removes the original
  locating-hole clearance conflicts. The ISP MISO connection remains on PB1.
- The unused PB4 input is explicitly marked unused in the schematic.
- Symbols and footprints are included in project-local ThinkingCap libraries.

These edits require a new PCB. They are not instructions for modifying an
assembled board.

## Outstanding design work

- Q2's original N-channel high-side arrangement is still present and requires
  replacement. SW1's original B3U-3000P is momentary, not a maintained power
  switch. The complete power architecture needs to change together.
- R3 still sets approximately 500 mA charging. Battery capacity, protection,
  and permitted charge current have not been provided. Motor voltage and stall
  current also remain unspecified. The original XLSX BOM is inconsistent with
  the circuit, including its diode assignments; it is not an assembly BOM.
- The INA333 input circuit retains the original gain, grounded REF pin, and
  direct electrode inputs. Bias return, electrode protection, filtering,
  headroom, noise, and the body reference arrangement have not been redesigned.
- The ATtiny13A's 64-byte SRAM and the current 10-bit acquisition path are not
  suitable for the requested practical EEG FFT implementation. The candidate
  replacement architecture is a dedicated EEG acquisition front end (for
  example ADS1299) feeding an ESP32 over SPI. The ESP32 can perform the FFT;
  its internal ADC is not the proposed EEG converter.
- Electrode operation must be battery-only without a conductive USB/programmer
  connection to mains-powered equipment. This draft has no patient isolation
  or validated electrode current-limiting design. Do not connect it to a person.

Before completing a replacement EEG board, settle the number of electrodes
(including bias/reference), whether the FFT runs locally or externally, battery
specification, motor specification, and mechanical constraints.

## Verification

Checked with KiCad CLI 10.0.8: schematic ERC reports zero errors or warnings;
PCB DRC after zone refill reports zero errors and zero unconnected items.
Schematic parity has no net-conflict findings. Silkscreen and dangling-via
warnings remain. This is file-level verification only: no prototype, analog
noise, charging, motor-load, or electrode-safety testing has been performed.

KiCad 10 saved the PCB in its current format; use KiCad 10 or newer to open it.

Sources: [INA333](https://www.ti.com/lit/ds/symlink/ina333.pdf),
[MCP73831](https://www.microchip.com/content/dam/mchp/documents/APID/ProductDocuments/DataSheets/MCP73831-Family-Data-Sheet-DS20001984H.pdf),
[ATtiny13A](https://www.microchip.com/en-us/product/attiny13a),
[ESP32 ADC calibration](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-reference/peripherals/adc_calibration.html),
[ADS1299](https://www.ti.com/product/ADS1299).

# Mixed-Signal Data Acquisition and Signal-Generation Board

A mixed-signal PCB designed in **Altium Designer**. The board brings together a microcontroller, an analog input front end, precision data conversion, DAC-based analog output, USB connectivity, and separate analog and digital power-supply sections.

The design documentation identifies four main schematic sheets: `Power_Supply.SchDoc`, `USB_Controller.SchDoc`, `ADC_FE.SchDoc`, and `DAC.SchDoc`. The accompanying PCB documentation includes board-layout views, a layer-stack report, a bill of materials (BOM), and design-rule check reports.

## Main components

| Function | Part | Role in the design |
|---|---|---|
| Microcontroller | STM32F103CBT6 | Main controller and serial-interface master |
| ADC | ADC141S626CIMM/NOPB | 14-bit differential-input ADC |
| DAC | DAC7563SDGSR | Dual-channel 12-bit voltage-output DAC |
| Voltage reference | REF3033AIDBZR | Precision reference for the ADC section |
| Analog amplifiers | MCP6001T-E/OT | Input/output buffering and analog conditioning |
| Analog regulator | AMS1117-3.3 | 3.3 V analog supply |
| Digital regulator | TLV62569DBVR | Buck-regulated digital supply |
| USB protection | USBLC6-2SC6 | USB ESD protection |
| USB common-mode filter | KCZ1210AH900HRTD25 | Common-mode filtering on USB data lines |

## Schematic sheets

| Sheet | Description |
|---|---|
| `Power_Supply.SchDoc` | +5 V input filtering, analog and digital 3.3 V rails, and common-mode voltage generation |
| `USB_Controller.SchDoc` | STM32 controller, USB Type-C interface, USB protection/filtering, RGB LED, and debug header |
| `ADC_FE.SchDoc` | Analog input conditioning, buffering/filtering, voltage reference, and ADC interface |
| `DAC.SchDoc` | Dual-channel DAC and analog output-conditioning circuitry |

## PCB stack-up

The Altium stack report shows a **four-copper-layer** board:

1. Top layer
2. Inner layer 2
3. Inner layer 3
4. Bottom layer

The reported overall stack height is **62.611 mil** (approximately **1.59 mm**). Refer to the Altium stack-up definition and fabrication outputs for the detailed dielectric and copper specifications.

## Design checks

The supplied design-rule verification report for `PCB_2.PcbDoc` (20 July 2026) reports:

- **0 PCB design-rule warnings**
- **0 PCB rule violations**

The supplied electrical-rules-check report lists four warnings for nets with no driving source:

- `ADC_IN+`
- `ADC_IN-`
- `DAC_SCLK`
- `IN_AA_BUFF_IN`

These warnings should be reviewed in the native Altium project. Confirm whether each net is intentionally driven externally or through another project connection, and resolve any unintended open or missing connections before fabrication or system integration. A clean PCB DRC report does not, by itself, establish that the circuit has been functionally validated.

## Working with the project

1. Clone or download this repository.
2. Open the Altium project file (`.PrjPcb`) in Altium Designer, if included in the repository.
3. Review the schematic sheets and confirm the component libraries and footprints resolve correctly.
4. Compile the project and review the Electrical Rules Check warnings.
5. Update the PCB from the schematics, then run the PCB Design Rule Check.
6. Before manufacturing, verify connector pinouts, power-rail requirements, component availability, fabrication stack-up, and all manufacturing outputs.

## Scope and documentation notes

The supplied design report documents the schematics, PCB layout, stack-up, BOM, and rule-check results. It does **not** provide firmware, host-side software, measured performance, calibration procedures, or specified analog input/output ranges. Add those details to this README as they become available; do not infer operating limits from the component part numbers alone.

# EEE 313 · Electronic Circuit Design

**Şevval Erbay · Bilkent University · Fall 2024**

I built a thermocouple-controlled heater on a custom PCB and tested four analog circuits on the bench. The files below pair each design brief with the circuit, simulation and measured results.

## Final project · Thermocouple-controlled heater

[Video demonstration](https://youtu.be/2HUR3jjdA1w) · [Final report](Project/ERBAY%20%C5%9EEVVAL%20PROJECT.pdf) · [Design brief](Project/project.pdf) · [Circuit diagram](Project/ERBAY.pdf)

The heater’s setpoint is **48 °C above room temperature**. At 39.2 µV/°C, the type-K thermocouple produces just **1.8816 mV** at the setpoint. Because the op-amp’s input offset can be comparable to the sensor signal, I measured the offset voltage and bias currents and included them in the LTspice model.

Three sections of an LM324 form the instrumentation amplifier. The fourth acts as a comparator with hysteresis and drives a BC238 transistor that switches the heater. An LED indicates when the heater is on.

### Simulation and PCB measurements

| Operating point | Required output | LTspice | Assembled PCB |
| --- | ---: | ---: | ---: |
| Room temperature | 1.5–2.5 V | 1.994 V | 2.408 V |
| 48 °C above room temperature | 8–10 V | 9.247 V | 9.99 V |

Both measured outputs fell within the specified ranges. The board drew **64 mA while heating** and **5 mA while cooling**. The [final report](Project/ERBAY%20%C5%9EEVVAL%20PROJECT.pdf) shows the PCB layout on pages 6–8 and the assembled board, measurements and switching waveforms on pages 9–14.

### Design files

| Tool | Files |
| --- | --- |
| LTspice | [Heater controller](Project/Erbay_%C5%9Eevval_Project.asc) · [Op-amp offset model](Project/opamp2Offset.asc) · [Custom symbol](Project/opamp2Offset.asy) |
| Calibration | [Op-amp nonidealities](Project/instrumentationAmplifier.pdf) · [Input offset calculator](Project/InputOffsetCalculator.xlsx) |
| DipTrace | [Schematic](Project/ERBAY.dch) · [PCB layout](Project/ERBAY.dip) · [Gerber and drill files](Project/ERBAY.zip) |

### Working with the PCB files

The [schematic guide](Project/DipTrace_Schematic_Instructions.pdf) shows how to add the [BilkentEE component library](Project/BilkentEE.eli) to DipTrace. The [footprint library](Project/BilkentEE.lib) provides the corresponding PCB patterns. The [layout guide](Project/DipTrace_PCB_Layout_Instructions.pdf) covers placement, routing and fabrication export.

The fabrication archive contains three Gerber files for the board outline, bottom copper and top silkscreen, plus an NC drill file. During assembly, I replaced potentiometer R8 with two 10 kΩ resistors. The [project report](Project/ERBAY%20%C5%9EEVVAL%20PROJECT.pdf) documents that change and the jumper repairs on page 9.

## Laboratory work

| Lab and assignment | Bench results | Reports and circuits |
| --- | --- | --- |
| [1 · Differential temperature sensor](Lab%201/EEE%20313%20-%20Lab%201%20Assignment.pdf) | The output was 2.761 V at 23 °C. The LED switched on at 8.09 V and off at 7.84 V, giving 0.25 V of hysteresis against a 0.10 V target. | [Report](Lab%201/LAB%201.pdf) · [Diode characterization](Lab%201/part%20a.asc) · [Sensor](Lab%201/part%20b.asc) · [Schematic](Lab%201/dip.pdf) |
| [2 · Low-dropout regulator](Lab%202/EEE%20313%20-%20Lab%202%20Assignment.pdf) | The regulator supplied 7.52 V against a 7.5 V target. At a 9.5 V input, removing the 270 Ω test load changed the output by 20 mV. | [Report](Lab%202/ERBAY%20%C5%9EEVVAL%20LAB%202.pdf) · [Regulator](Lab%202/ldo.asc) · [Transistor gain](Lab%202/betafinder.asc) · [Schematic](Lab%202/dip.pdf) |
| [3 · Class B push-pull amplifier](Lab%203/EEE%20313%20-%20Lab%203%20Assignment.pdf) | The amplifier delivered 0.994 W into 33 Ω at 1 kHz with 22.05 dB gain. Efficiency reached 48.16% at maximum output, above the 40% target. | [Report](Lab%203/ERBAY%20%C5%9EEVVAL%20LAB%203.pdf) · [LTspice](Lab%203/LAB%203.asc) · [DipTrace](Lab%203/dip.dch) |
| [4 · Wideband feedback amplifier](Lab%204/EEE%20313%20-%20Lab%204%20Assignment.pdf) | At 200 kHz, I measured 19.74 dB of gain against a target of 20 ± 0.5 dB. The simulation predicted 19.57 dB. | [Simulation report](Lab%204/ERBAY%20%C5%9EEVVAL%20LAB%204.pdf) · [Bench tests](Lab%204/ERBAY%20%C5%9EEVVAL%20LAB%204%20experimental.pdf) · [Amplifier](Lab%204/lab4.asc) · [Phase analysis](Lab%204/lab4%20phase.asc) |

## Running the LTspice simulations

Keep each `.asc` schematic in its original folder with the supporting models. Check the following settings before running a simulation.

- **Heater controller** — The saved thermocouple source `V1` is set to `2665.6u`. To check the two operating points in the report, run once with `V1 = 0` and again with `V1 = 1881.6u`. Plot `V(vout)` and compare it with the table above.
- **Lab 3** — The amplifier references `LM358.txt`, which is absent from the Lab 3 folder. Copy [the Lab 2 model](Lab%202/lm358.txt) into Lab 3 as `LM358.txt` before running the circuit.
- **Case-sensitive systems** — In `Project/opamp2Offset.asc`, change the include directive to `.include lm324.txt` to match the [model filename](Project/lm324.txt).

## License

[CC0 1.0 Universal](LICENSE)

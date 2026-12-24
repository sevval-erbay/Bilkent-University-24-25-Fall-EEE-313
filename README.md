# EEE 313 · Electronic Circuit Design

**Şevval Erbay · Bilkent University · Fall 2024**

I designed and tested analog circuits for temperature sensing, voltage regulation and amplification. For the final project, I built a thermocouple-controlled heater, from LTspice simulation and breadboard testing to PCB layout in DipTrace and assembly of the board.

## Final project · Thermocouple-controlled heater

[Video demonstration](https://youtu.be/2HUR3jjdA1w) · [Final report](Project/ERBAY%20%C5%9EEVVAL%20PROJECT.pdf) · [Design brief](Project/project.pdf) · [Circuit diagram](Project/ERBAY.pdf)

The controller switches a resistive heater on and off to maintain a temperature **48 °C above room temperature**. A type-K thermocouple produces just **1.8816 mV** at that temperature difference. To account for op-amp errors at this signal level, I measured the input offset voltage and bias currents and incorporated them into the LTspice model.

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
| Excel | [Input offset calculator](Project/InputOffsetCalculator.xlsx) |
| DipTrace | [Schematic](Project/ERBAY.dch) · [PCB layout](Project/ERBAY.dip) · [Gerber and drill files](Project/ERBAY.zip) |

## Laboratory work

| Lab | What I measured | Files |
| --- | --- | --- |
| 1 · Diode characterization and differential temperature sensing | The sensor output was 2.761 V at 23 °C. The LED switched on at 8.09 V and off at 7.84 V, giving 0.25 V of hysteresis. | [Report](Lab%201/LAB%201.pdf) · [Diode](Lab%201/part%20a.asc) · [Sensor](Lab%201/part%20b.asc) |
| 2 · Low-dropout regulator | The regulator supplied 7.52 V against a 7.5 V target. Removing the load at a 9.5 V input changed the output by 20 mV. | [Report](Lab%202/ERBAY%20%C5%9EEVVAL%20LAB%202.pdf) · [Regulator](Lab%202/ldo.asc) · [Transistor gain](Lab%202/betafinder.asc) |
| 3 · Single-supply Class B push-pull amplifier | The amplifier delivered 0.994 W into 33 Ω at 1 kHz with 22.05 dB gain. Efficiency reached 48.16% at maximum output power. | [Report](Lab%203/ERBAY%20%C5%9EEVVAL%20LAB%203.pdf) · [Amplifier](Lab%203/LAB%203.asc) |
| 4 · Wideband feedback amplifier | At 200 kHz, the two-stage amplifier produced 19.74 dB of gain, compared with 19.57 dB in simulation. I also measured input and output impedance and checked the harmonic spectrum. | [Simulation](Lab%204/ERBAY%20%C5%9EEVVAL%20LAB%204.pdf) · [Bench tests](Lab%204/ERBAY%20%C5%9EEVVAL%20LAB%204%20experimental.pdf) · [Amplifier](Lab%204/lab4.asc) |

## Running the LTspice simulations

Download the repository and keep the folders intact so LTspice can find the local models. Open the relevant `.asc` file and run the simulation.

- **Heater controller.** The saved thermocouple source `V1` is set to `2665.6u`. To check the two operating points in the report, run once with `V1 = 0` and again with `V1 = 1881.6u`. Plot `V(vout)` and compare it with the table above.
- **Lab 3.** The amplifier references `LM358.txt`, which is absent from the Lab 3 folder. Copy [the Lab 2 model](Lab%202/lm358.txt) into Lab 3 as `LM358.txt` before running the circuit.
- **Case-sensitive systems.** In `Project/opamp2Offset.asc`, change the include directive to `.include lm324.txt` to match the [model filename](Project/lm324.txt).

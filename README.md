# EEE 102 · Introduction to Digital Circuit Design

**Şevval Erbay · Bilkent University · Fall 2023**

I built and tested digital circuits on the Basys 3 FPGA and on a breadboard. The seven labs cover combinational logic, arithmetic, display multiplexing and finite state machines. For the final project, I used VHDL to control a three-lane, touchless vending machine.

## Final project · Touchless vending machine

[Video presentation](https://youtu.be/CFh6LGy2-8E) · [Final report](Project/project%20final.pdf) · [Project proposal](Project/proposal.pdf)

Each ramp has its own HC-SR04 ultrasonic sensor and SG90 servo. When a hand approaches an enabled lane, the FPGA uses the sensor’s echo duration to detect proximity and sends a pulse-width modulation (PWM) signal to the servo. The servo rotates 90° to release an item.

Three switches control lane availability. The seven-segment display shows how many lanes are in service, and an LED lights up while its lane dispenses. In the final test, disabling lane 1 changed the display from **3** to **2** and prevented that lane from dispensing.

The [final report](Project/project%20final.pdf) includes wiring diagrams on page 5, RTL schematics on pages 6–9 and photos of the hardware tests on pages 10–12.

## Laboratory work

| Lab | What I built or measured | Handout | Report |
| --- | --- | --- | --- |
| 1 · Oscilloscope measurements | Measured the phase difference between input and output waveforms in a 1 kΩ, 1 µF RC circuit. | [Lab 1](Lab%201/lab1.pdf) | [Results](Lab%201/eee102%20lab1.pdf) |
| 2 · Combinational logic in VHDL | Designed a circuit to check whether a cat had received both daily meals and simulated all 16 input combinations. | [Lab 2](Lab%202/lab2.pdf) | [Results](Lab%202/eee102%20lab2.pdf) |
| 3 · Discrete logic | Rebuilt the Lab 2 circuit with AND and OR gates. A 4-bit counter stepped through the truth table on the breadboard. | [Lab 3](Lab%203/lab3.pdf) | [Results](Lab%203/eee102%20lab3.pdf) |
| 4 · Arithmetic logic unit | Built a modular 4-bit ALU with eight operations and compared two testbench simulations with the FPGA outputs. | [Lab 4](Lab%204/lab4.pdf) | [Results](Lab%204/eee102%20lab4.pdf) |
| 5 · Seven-segment display | Used clock division and digit multiplexing to display elapsed seconds in hexadecimal. At 97 seconds the display read `61`. | [Lab 5](Lab%205/lab5.pdf) | [Results](Lab%205/eee102%20lab5.pdf) |
| 6 · Greatest common divisor | Implemented Euclid’s algorithm by repeated subtraction in a three-state Moore machine. The simulation computed `GCD(140, 12) = 4` in 32 clock cycles. | [Lab 6](Lab%206/lab6.pdf) | [Results](Lab%206/eee102%20lab6.pdf) |
| 7 · Finite state machine | Modelled an automatic sliding door with two push buttons, an OR gate and a D flip-flop that stored the open or closed state. | [Lab 7](Lab%207/lab7.pdf) | [Results](Lab%207/eee102%20lab7.pdf) |

## Rebuilding the vending machine in Vivado

This repository contains PDFs. The VHDL and pin constraints are printed in the [final report appendix](Project/project%20final.pdf), pages 15–26. To recreate the project from those listings, use the printed page numbers below.

1. Create a Vivado RTL project for the Basys 3. Copy the six VHDL listings into separate design files and set `design` as the top-level entity.
2. Add `constraints.xdc` from pages 15–16 as a constraints file. Check for line breaks and page numbers introduced when copying from the PDF.
3. Simulate the lane controls before generating a bitstream. In the printed code, `design.vhd` enables a lane when its switch bit is `0`, while `ssd.vhd` counts bits set to `1`. Use the same enable condition in both modules so the display matches the active lanes.

| VHDL file | Function | Pages |
| --- | --- | --- |
| `design.vhd` | Connects the three lanes, gates dispensing and drives the LEDs | 17–20 |
| `distance.vhd` | Triggers the ultrasonic sensor and classifies echo duration | 21–22 |
| `ssd.vhd` | Converts switch settings into a seven-segment pattern | 23 |
| `servo.vhd` | Connects the clock divider to the PWM generator | 24 |
| `clkdiv.vhd` | Divides the 100 MHz board clock for servo timing | 25 |
| `pwm.vhd` | Sets the pulse width for the requested servo position | 26 |

## License

[CC0 1.0 Universal](LICENSE)

# Class-AB Amplifier

This project documents the design and analysis of a microphone amplifier with a Class-AB output stage. The repository includes the project report, schematic image, comparison notes, and plots for waveform, gain response, and crossover distortion.

## Overview

The engineering goal was to amplify a low-level microphone signal and drive a 16 ohm speaker load with reasonable gain, bandwidth, and distortion. The design uses a common-emitter pre-amplifier followed by a diode-biased complementary push-pull Class-AB output stage.

## Implementation / Design

The circuit shown in `docs/schematic.png` contains three main blocks:

- a BJT common-emitter pre-amplifier for voltage gain
- two series diodes that bias the output stage near Class-AB operation
- complementary NPN/PNP emitter followers for load current drive

The report identifies a 12 V DC supply, a 16 ohm speaker load, and diode biasing of about 1.2 V across the output pair. The Class-AB bias reduces the dead zone around the zero crossing compared with an unbiased Class-B output stage.

Circuit schematic:

![Class-AB amplifier schematic](docs/schematic.png)

## Tools and Technologies

- BJT amplifier design and small-signal analysis
- Laboratory measurement setup documented in the report
- Python-generated result plots included in `results/`
- PDF report documentation

## Results / Verification

The report records experimental measurements for gain, bandwidth, quiescent current, output power, THD, noise, and PSRR. The main reported values are:

- voltage gain: 40, or 32 dB
- bandwidth: 30 Hz to 25 kHz
- quiescent current: 30 mA
- output power: 100 mW into 16 ohm
- THD at 1 kHz: 1.1 percent
- SNR: 72 dB
- PSRR: 34 dB

Output waveform:

![Output waveform](results/plot_output_waveform.png)

Gain/frequency response:

![Gain frequency response](results/plot_gain_frequency_response.png)

Crossover distortion comparison:

![Crossover distortion plot](results/plot_crossover_distortion.png)

The notes in `docs/comparison.md` compare the measured values from the report against the design targets and discuss the role of the Class-AB bias network.

## Repository Structure

```text
.
|-- docs/
|   |-- comparison.md   Theoretical and measured result comparison
|   `-- schematic.png   Circuit schematic extracted from the report
|-- results/            Waveform, gain response, and crossover distortion plots
`-- report_class-ab.pdf
```

## Author

Eshan Sharma  
B.Tech Electrical Engineering  
Indian Institute of Technology Hyderabad

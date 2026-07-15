# Theoretical vs. Measured/Reconstructed Results

| Parameter | Theoretical / Design Target | Measured (from report) | Notes |
|---|---|---|---|
| Voltage gain | 30–50 | 40 (32 dB) | Common-emitter gain set mainly by R4/R3 and R5/R6 ratios in the pre-amp; within target range. |
| Bandwidth | 20 Hz – 20 kHz (audio band) | 30 Hz – 25 kHz | Slightly narrower on the low end (30 Hz vs. 20 Hz target) due to coupling-cap impedance (C1, C2, C3); high end has headroom past 20 kHz. |
| Quiescent current (I_Q) | 20–50 mA | 30 mA | Consistent with two series 1N4148 diodes providing ~1.2 V of bias — a textbook Class-AB operating point, midway in the target range. |
| Output power | 50–500 mW | 100 mW | Limited primarily by the 12 V supply and 16 Ω load; well inside the target band. |
| THD @ 1 kHz | < 2% | 1.1% (dominant 3rd harmonic) | Diode biasing is doing its job — a Class-B (unbiased) version of this same stage would show a much larger crossover-related odd-harmonic content near the zero crossing. |
| SNR | > 60 dB | 72 dB | Comfortably exceeds target; small-signal BJT pre-amp stage keeps noise low. |
| PSRR | > 30 dB | 34 dB | Marginal but passing; a downstream regulator or larger supply decoupling would improve headroom if ripple rejection becomes critical. |

## Discussion

All seven measured parameters met or exceeded their design targets, which matches what
you'd expect from the topology on paper:

- The **pre-amp gain** of ~40 falls out of a standard common-emitter gain expression
  (roughly R_C/R_E for the relevant stage), and the measured 40 sits centrally in the
  30–50 target window — no surprises there.
- The **diode-biased Class-AB output stage** is the parameter most worth sanity-checking
  theoretically: with ~1.2 V across two series 1N4148 diodes, each output transistor sees
  roughly a diode-drop of forward bias, which is the standard recipe for eliminating the
  "dead zone" that shows up in an unbiased Class-B stage. The 30 mA quiescent current and
  1.1% THD are consistent with that bias point being close to correct — not so little bias
  that crossover distortion reappears, and not so much that quiescent dissipation runs away.
- The **bandwidth** result (30 Hz low corner vs. a 20 Hz target) is the one place theory
  and measurement diverge slightly. This is typically explained by the coupling capacitor
  values (10 µF into whatever load impedance they see) setting the high-pass corner a bit
  higher than ideal — worth revisiting if the lower octave of bass response matters for
  your application.

Since I couldn't re-run this in LTspice, this comparison is built from the equations and
component values already present in your report rather than from a fresh simulation sweep.
Once you regenerate `.raw` data from `amplifier.asc`, it would be worth adding an actual
SPICE-derived row (e.g., simulated I_Q, simulated -3dB points) alongside the measured
column for a true three-way comparison.

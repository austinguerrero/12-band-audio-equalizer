# 12-Band Audio Equalizer
**ECE 20007 final project · Purdue University · December 2025**

An analog audio equalizer that splits a signal into twelve frequency bands, each shaped by its own op-amp band-pass filter. I designed the filter stages, simulated the full response in LTspice, tuned each band's gain in simulation, and then built and tested the circuit on the bench.

## What I did

- Designed an active band-pass filter stage for each of the 12 frequency bands.
- Simulated the complete frequency response in LTspice and tuned each band's gain before building anything.
- Built the physical circuit and tested it with a function generator and an oscilloscope.

## How a band-pass equalizer works

An equalizer lets you raise or lower one slice of the audio spectrum without touching the rest; that is the whole trick. Each band is a band-pass filter: it passes signals near its center frequency and rolls off everything above and below. A second-order band-pass stage has the standard transfer function

```
H(s) = K (ω0/Q) s / (s² + (ω0/Q) s + ω0²)
```

where ω0 = 2πf0 sets the center frequency, K is the gain at the center, and Q sets how narrow the band is (bandwidth = f0 / Q). Spreading twelve of these stages across the audible range and adjusting each one's gain is what lets the circuit reshape the overall response.

Building the filters around op-amps, rather than from passive parts alone, has three practical advantages:

- **No inductors.** Resistors and capacitors set the center frequency and Q, so low-frequency bands don't need large, lossy coils.
- **Gain.** Each stage can boost its band, not only attenuate it.
- **Isolation.** The op-amp output is a low-impedance source, so one stage does not load the next and the bands can be tuned independently.

## Design workflow

1. **Design:** choose the component values for each band-pass stage.
2. **Simulate:** run an AC sweep in LTspice, read the magnitude response of every band, and adjust gains until the combined response behaves as intended.
3. **Build and test:** assemble the circuit, drive it with a function generator, and check the output on an oscilloscope.

## Tools
LTspice, op-amps, active analog filters, function generator, oscilloscope

---

**Austin Guerrero** · Electrical Engineering, Valparaiso University (Christ Honors College)  
Portfolio: [austinguerrero.dev](https://austinguerrero.dev) · LinkedIn: [in/guerrero-austin](https://www.linkedin.com/in/guerrero-austin)

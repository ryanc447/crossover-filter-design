# Three-Way Passive Crossover Filter Design and Simulation

Design and simulation of a three-way passive audio crossover network that splits a full-range audio signal into low, mid, and high frequency bands for a woofer, midrange, and tweeter.

![Combined crossover response](images/ltspice_combined_db.png)

## Overview

A single speaker can't reproduce the full 20 Hz – 20 kHz audio range well, so multi-speaker systems use a crossover network to send each speaker only the frequencies it's built for. This project designs that network from scratch:

| Speaker | Filter | Crossover |
|---|---|---|
| Woofer | Low-pass | 400 Hz |
| Midrange | Band-pass | 400 Hz – 2500 Hz |
| Tweeter | High-pass | 2500 Hz |

Design goals: 8 Ω speaker loads, 1 V<sub>RMS</sub> input, and adjacent bands crossing at about −6 dB (½ V<sub>RMS</sub>) so the combined output stays as flat as possible.

## Design Process

1. **Circuit analysis:** derived the transfer function H(s) of each filter using nodal analysis and voltage dividers.
2. **Component sizing:** calculated L and C values for second-order filters from the crossover frequencies, then adjusted the cutoff frequencies so neighboring bands cross at −6 dB.
3. **MATLAB verification:** built each transfer function in MATLAB and checked its behavior with Bode plots.
4. **SPICE simulation:** simulated each filter and the full three-way network in LTspice with an AC sweep from 10 Hz to 100 kHz.

## Final Component Values

| Filter | Inductors | Capacitors |
|---|---|---|
| Low-pass (woofer) | L1 = 1.45 mH | C1 = 22.7 µF |
| Band-pass (midrange) | L2 = 0.232 mH, L3 = 1.45 mH | C2 = 22.7 µF, C3 = 3.64 µF |
| High-pass (tweeter) | L4 = 0.558 mH | C4 = 8.73 µF |

## Results

### MATLAB Bode Plots

| Low-pass (woofer) | Band-pass (midrange) | High-pass (tweeter) |
|---|---|---|
| ![](images/matlab_lowpass_woofer.png) | ![](images/matlab_bandpass_midrange.png) | ![](images/matlab_highpass_tweeter.png) |

### LTspice Simulations

| Woofer | Midrange | Tweeter |
|---|---|---|
| ![](images/ltspice_woofer.png) | ![](images/ltspice_midrange.png) | ![](images/ltspice_tweeter.png) |

**Combined output (linear voltage):**

![Linear voltage response](images/ltspice_combined_linear.png)

### Hand Calculations

| Transfer functions | Component values |
|---|---|
| ![](images/hand_calcs_1.jpg) | ![](images/hand_calcs_2.jpg) |

## Tools

- **MATLAB:** transfer functions and Bode plots
- **LTspice:** circuit simulation (AC analysis)
- **Circuit analysis:** nodal analysis, voltage dividers, Laplace-domain transfer functions

## Context

Course project for 14:332:222 Principles of Electrical Engineering II at Rutgers University (Spring 2024).

**Author:** Ryan Chung

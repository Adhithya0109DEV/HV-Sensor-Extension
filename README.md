# HV Capacitive Moisture Sensor — Signal Conditioning

Designing a high-voltage capacitive sensor for estimating dissolved moisture concentration in transformer oil.

Summer internship project, Department of Electrical Engineering, National Institute of Technology Calicut.

## Overview

The original sensor (NIT Calicut) measures moisture in transformer oil via femtofarad-level
capacitance changes in a parallel-plate oil cell, read out through a 555-timer-based low-voltage
circuit. This project redesigns the signal-conditioning chain around **High Voltage AC (HVAC)
excitation** (~500 V peak, 50 Hz) to:

- exploit **Dielectrophoresis (DEP)** — the electric field actively draws moisture into the sensing gap, amplifying the signal before any electronics
- eliminate stray/cable capacitance error using a **Transimpedance Amplifier (TIA)** virtual-ground front-end
- extract the moisture signal from high-voltage noise using **Phase-Sensitive Detection (PSD)** — a dual-channel lock-in amplifier (AD633)

The full chain — oscillator → push-pull buffer → step-up transformer → TIA → PSD — was designed and
verified in LTspice prior to hardware fabrication.

## Circuit Architecture

**HV generator:** Wien Bridge oscillator (Zener-diode AGC, ADTL082) → Class-AB push-pull buffer
(BD139/BD140) → 1:50 ferrite step-up transformer.

<img src="report/wien_bridge_schematic.png" width="500"/>

**Sensing front-end:** Transimpedance Amplifier (virtual ground) + dual-channel Phase-Sensitive
Detector (AD633 multipliers, 0°/90° references, low-pass filters).

<img src="report/tia_psd_schematic.png" width="500"/>

## Key Result

The lock-in magnitude output settles to a distinct, linear DC level per picofarad of sensing
capacitance — noise- and phase-rotation-immune, achieving ~0.8 mV/pF sensitivity:

<img src="report/psd_staircase_waveform.png" width="500"/>

HV generation confirmed clean and undistorted end-to-end: ~9.8 V peak oscillator output stepped up
to ~450 V peak at the transformer secondary, with no core saturation.

<img src="report/hv_stepup_waveform.png" width="500"/>

## Repository Structure

```
report/       Final report (LaTeX source + figures)
ltspice/      LTspice source files for the three verified circuit stages
literature/   Reference papers and prior work (not exhaustive, background only)
```

### `ltspice/`

- `HV_PushPull_Transformer.asc` — HV generator: Wien Bridge oscillator + push-pull buffer + ferrite step-up transformer
- `HV_Full_Chain.asc` — HV generator + TIA front-end + PSD reference generation
- `PSD_only.cir` — standalone Phase-Sensitive Detector verification (driven by an equivalent ideal source, isolating the AD633 lock-in stage from the numerically stiff transformer model)
- `ad633.sub` — AD633 analog multiplier SPICE macromodel (dependency for the above)

### `report/`

- `report.tex` — final internship report source
- Schematic and waveform figures referenced by the report

## Sensitivity Summary

| Stage | Result |
|---|---|
| HV generation | ~450 Vpk at transformer secondary, 50 Hz, no distortion |
| TIA front-end | ~0.21 mV/fF |
| PSD lock-in output | ~0.78 mV/pF, linear, phase-rotation-immune |

## Scope

This report covers signal-conditioning circuit design only (HV supply, TIA, PSD). Physical hardware
fabrication and experimental oil/moisture measurement are outside this report's scope.

# Three-Phase Grid-Tied PV Inverter with LCL Filter

Design, modelling, and PLECS simulation of a 10 kW three-phase grid-tied PV
inverter with an LCL output filter. Completed as a graduate project for
ECSE 4080 (Semiconductor Power Electronics) at Rensselaer Polytechnic
Institute.

## Overview

The inverter delivers 10 kW into a 230 V (phase RMS), 60 Hz grid from a
750 V DC bus, with an LCL filter on the output to meet harmonic limits. The
work spans the full design and analysis cycle:

- **Passive design** — the LCL components (L1, C, L2) are sized from ripple
  and harmonic-attenuation requirements: inverter-side inductor L1 from a 30%
  peak-to-peak current-ripple limit, filter capacitor C from a 5%
  reactive-power ratio, and grid-side inductor L2 from the harmonic
  restriction at the switching-frequency sideband.
- **Switching and average modelling** — the switching model is derived in
  line-to-line variables (states: L1 current, capacitor voltage, L2 current),
  then averaged to give the average-model equivalent circuits.
- **Modulation** — the minimum DC-bus voltage to avoid overmodulation is
  found for sinusoidal PWM and for SPWM with third-harmonic injection.
- **Duty-cycle calculation** — phase and line-to-line duty cycles are
  computed (phasor / MATLAB approach) for three operating conditions: unity
  power factor, 0.8 leading, and 0.8 lagging.
- **Simulation and validation** — both the switching inverter and the
  average-model equivalent circuit are built in PLECS and compared for L1
  current, capacitor voltage, and L2 current across the three operating
  conditions.

The full study is carried out at two switching frequencies, 10 kHz and
40 kHz.

## Key results

**LCL filter design**

| Frequency | L1      | C      | L2      |
| --------- | ------- | ------ | ------- |
| 10 kHz    | 2.87 mH | 8.3 uF | 1.9 mH  |
| 40 kHz    | 0.8 mH  | 8.3 uF | 120 uH  |

The rated grid-side current is about 14.49 A per phase at unity power factor.

**Minimum DC-bus voltage** to avoid overmodulation: about 650.5 V for
sinusoidal PWM, and about 563.4 V with third-harmonic injection — both below
the 750 V bus, so the design has modulation margin in all cases.

**Modulation depth** (10 kHz, unity power factor): phase duty cycle magnitude
of about 0.87 and line-to-line duty cycle of about 0.75; the leading and
lagging power-factor cases shift these as expected.

In simulation, the switching model and the average model agree closely on
the fundamental components of L1 current, capacitor voltage, and L2 current;
the switching model additionally shows the high-frequency ripple that the
average model omits. Peak phase voltage and current land near the expected
~325 V and ~20 A.

## Files

```
grid-tied-pv-inverter-lcl/
├── README.md
├── .gitignore
├── pv_inverter_lcl_report.pdf            # full project report
├── grid_tied_pv_inverter_lcl.plecs       # PLECS simulation model
└── L2_calculations.xlsx                  # grid-side inductor (L2) design
```

## Running the model

Open `grid_tied_pv_inverter_lcl.plecs` in PLECS. The switching frequency and
operating-condition parameters are set in the model; the LCL values follow
the design in the report for the chosen frequency. `L2_calculations.xlsx`
contains the supporting calculation for the grid-side inductor.

## Tools

- PLECS for switched-circuit and average-model simulation.
- MATLAB was used for the phasor-based duty-cycle calculation; that script is
  reproduced in the report.

## Team

This was a group project (Team 15) for ECSE 4080 at Rensselaer Polytechnic
Institute, with two members: Israel Robert Zikpi (project lead) and Jason
Zhai. Israel led the LCL filter design, modelling, and PLECS simulation.

## Note

The report PDF included here is the final version. Full derivations, figures,
and the duty-cycle calculation script are in that report.

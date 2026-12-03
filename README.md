# Experiment 1: Verification of Kirchhoff’s Laws

## Aim

Verify Kirchhoff’s Voltage Law (KVL) in a series circuit and Kirchhoff’s Current Law (KCL) at a parallel junction.

> **Worked example:** The values below are calculated from the stated component values. They are not laboratory measurements. Replace them with your own meter readings after performing the experiment.

## Apparatus

| Component | Example value / range | Quantity |
|---|---:|---:|
| Resistors | 1 kΩ, 2.2 kΩ, 3.3 kΩ | 3 |
| DC voltmeter | 0–30 V | 1 |
| DC ammeter | 0–200 mA | 1 |
| Regulated DC supply | 0–30 V | 1 |
| Breadboard and leads | — | As required |

## Theory

**KVL:** The algebraic sum of voltage rises and drops around a closed loop is zero.

**KCL:** The total current entering a junction equals the total current leaving it.

## Procedure

1. With the supply switched off and set to zero, build the circuit for the law being checked.
2. Check resistor values and meter connections. Place an ammeter in series and a voltmeter in parallel with the component being measured.
3. Set the supply to the specified voltage, then switch it on.
4. Record the voltage or current readings. Repeat at other safe supply settings if required by your instructor.
5. Switch off the supply before changing any connections.

## A. KVL worked example

Use a 12 V supply and three series resistors: R₁ = 1 kΩ, R₂ = 2.2 kΩ, and R₃ = 3.3 kΩ.

```text
Rtotal = 1.0 kΩ + 2.2 kΩ + 3.3 kΩ = 6.5 kΩ
I      = Vsupply / Rtotal = 12 V / 6.5 kΩ = 1.846 mA
```

| Quantity | Calculated value |
|---|---:|
| V₁ = I × R₁ | 1.846 V |
| V₂ = I × R₂ | 4.062 V |
| V₃ = I × R₃ | 6.092 V |
| Sum of drops | 12.000 V |
| Supply voltage | 12.000 V |
| KVL check: Vsupply − (V₁ + V₂ + V₃) | 0.000 V (rounding) |

## B. KCL worked example

Use a 6 V supply across three parallel branches: R₁ = 1 kΩ, R₂ = 2 kΩ, and R₃ = 3 kΩ.

| Branch | Voltage | Resistance | Calculated current |
|---|---:|---:|---:|
| 1 | 6 V | 1 kΩ | 6 mA |
| 2 | 6 V | 2 kΩ | 3 mA |
| 3 | 6 V | 3 kΩ | 2 mA |
| Total | — | — | 11 mA |

At the junction, Iₛupply = I₁ + I₂ + I₃ = 6 mA + 3 mA + 2 mA = 11 mA. The equivalent resistance is 6 V / 11 mA ≈ 545.45 Ω.

## Observation tables for your measurements

### KVL

| Supply (V) | V₁ (V) | V₂ (V) | V₃ (V) | Sum of drops (V) | Difference (V) |
|---:|---:|---:|---:|---:|---:|
|  |  |  |  |  |  |
|  |  |  |  |  |  |
|  |  |  |  |  |  |

### KCL

| Supply (V) | I₁ (mA) | I₂ (mA) | I₃ (mA) | Sum of branch currents (mA) | Source current (mA) |
|---:|---:|---:|---:|---:|---:|
|  |  |  |  |  |  |
|  |  |  |  |  |  |
|  |  |  |  |  |  |

## Result

In the worked examples, the voltage drops add to the supply voltage and the branch currents add to the source current. This demonstrates KVL and KCL for the stated ideal circuit values. In an actual experiment, small differences can arise from resistor tolerances, meter accuracy, and wiring.


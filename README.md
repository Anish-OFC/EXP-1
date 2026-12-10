# Experiment 1: Verification of Kirchhoff's Laws

## Aim

1. Verify Kirchhoff's Voltage Law (KVL) in a series circuit.
2. Verify Kirchhoff's Current Law (KCL) at a node in a parallel circuit.

## Apparatus Required

| No. | Component | Range or value | Quantity |
| --- | --- | --- | ---: |
| 1 | Resistors | 120 ohm, 180 ohm, 270 ohm | 6 |
| 2 | DC voltmeter | 0-30 V | 3 |
| 3 | DC ammeter | 0-200 mA | 3 |
| 4 | Breadboard | - | 1 |
| 5 | Regulated DC supply | 0-30 V | 1 |
| 6 | Connecting wires | - | As required |

## Theory

### Kirchhoff's Voltage Law

For any closed loop, the signed sum of voltage rises and drops is zero:

**sum of voltage rises = sum of voltage drops**

For three series resistors supplied by 12 V:

**Vs = V1 + V2 + V3**

### Kirchhoff's Current Law

At a circuit node, the total current entering equals the total current leaving:

**Is = I2 + I3**

An ammeter is connected in series with the current being measured. A voltmeter is connected in parallel with the component.

## Circuit Diagrams

The circuit screenshots below are from the [provided EXP-1 example repository](https://github.com/aathish-16/EXP-1). That example uses different resistor values, so these images are references and do not represent the readings calculated in this report.

### KVL: Series circuit

![KVL series circuit from the example](https://github.com/user-attachments/assets/bca4bc57-3a13-472c-a2c1-e29a193cb042)

Supply: 12 V. Series resistors: R1 = 120 ohm, R2 = 180 ohm, R3 = 270 ohm. Measure each resistor voltage in parallel.

### KCL: Parallel branches

![KCL parallel circuit from the example](https://github.com/user-attachments/assets/675327fe-4887-4d4a-ba05-34115d49674c)

Supply: 12 V. R1 = 120 ohm is in series with a parallel pair R2 = 270 ohm and R3 = 180 ohm. Measure source current and both branch currents.

## Procedure

### KVL

1. With the supply switched off, connect R1, R2 and R3 in series.
2. Set the supply to 0 V and check the meter zero positions.
3. Connect the ammeter in series and place a voltmeter across each resistor.
4. Switch on the supply and set it to 12 V.
5. Record V1, V2 and V3. Repeat at other approved supply values if required.
6. Calculate V1 + V2 + V3 and compare it with the supply voltage.

### KCL

1. With the supply switched off, connect R1 in series with the parallel R2 and R3 branches.
2. Set the supply to 0 V and check the meter zero positions.
3. Connect one ammeter to measure source current and one in each parallel branch.
4. Switch on the supply and set it to 12 V.
5. Record Is, I2 and I3. Repeat at other approved supply values if required.
6. Calculate I2 + I3 and compare it with Is.

## Simulation Using Proteus

These example simulation screenshots are embedded from the linked repository; they are not Proteus results for the resistor values used in this report.

### KVL simulation

![KVL Proteus simulation from the example](https://github.com/user-attachments/assets/9c6cb9ad-02ac-4f84-8418-57549cdae48b)

### KCL simulation

![KCL Proteus simulation from the example](https://github.com/user-attachments/assets/78a55267-ce68-412e-9edb-ad28a328e710)

## Calculations

The values below are theoretical references for an ideal 12 V supply. Actual readings depend on resistor tolerance, meter accuracy and wiring.

### KVL

Total resistance:

**RT = 120 + 180 + 270 = 570 ohm**

Series current:

**I = Vs / RT = 12 / 570 = 0.02105 A = 21.05 mA**

| Quantity | Calculation | Theoretical value |
| --- | --- | ---: |
| V1 | I x 120 ohm | 2.53 V |
| V2 | I x 180 ohm | 3.79 V |
| V3 | I x 270 ohm | 5.68 V |
| Sum | V1 + V2 + V3 | 12.00 V |

The calculated voltage drops add to the 12 V supply, satisfying KVL.

![KVL calculation example from the linked repository](https://github.com/user-attachments/assets/c258a5ed-b5c5-4b04-b243-6ed330443282)

### KCL

Equivalent parallel resistance:

**RP = (270 x 180) / (270 + 180) = 108 ohm**

Total resistance and source current:

**RT = 120 + 108 = 228 ohm**

**Is = Vs / RT = 12 / 228 = 0.05263 A = 52.63 mA**

| Quantity | Calculation | Theoretical value |
| --- | --- | ---: |
| Voltage across R1 | Is x 120 ohm | 6.32 V |
| Parallel voltage | 12 - 6.32 V | 5.68 V |
| I2 through 270 ohm | 5.68 / 270 ohm | 21.05 mA |
| I3 through 180 ohm | 5.68 / 180 ohm | 31.58 mA |
| Branch-current sum | I2 + I3 | 52.63 mA |

The calculated branch currents add to the source current, satisfying KCL.

![KCL calculation example from the linked repository](https://github.com/user-attachments/assets/dcf865a5-005b-4b1e-90bc-001f8a12b4f9)

## Observation Tables

These are theoretical reference readings calculated from the nominal resistor values and ideal supply voltages. They are not instrument measurements; actual readings may differ slightly.

### KVL reference readings

| Supply (V) | V1 expected (V) | V2 expected (V) | V3 expected (V) | Sum of drops (V) |
| ---: | ---: | ---: | ---: | ---: |
| 4 | 0.8421 | 1.2632 | 1.8947 | 4.0000 |
| 8 | 1.6842 | 2.5263 | 3.7895 | 8.0000 |
| 12 | 2.5263 | 3.7895 | 5.6842 | 12.0000 |

The next screenshot shows readings from the linked example repository, not measurements for the resistor values above.

![KVL observation readings from the example](https://github.com/user-attachments/assets/36bc0e99-6b8c-4306-814e-174eff596f1e)

### KCL reference readings

| Supply (V) | Is expected (mA) | I2 expected (mA) | I3 expected (mA) | Sum of branch currents (mA) |
| ---: | ---: | ---: | ---: | ---: |
| 4 | 17.544 | 7.018 | 10.526 | 17.544 |
| 8 | 35.088 | 14.035 | 21.053 | 35.088 |
| 12 | 52.632 | 21.053 | 31.579 | 52.632 |

![KCL observation readings from the example](https://github.com/user-attachments/assets/a418f41a-c792-423e-adaf-c85556929732)

## Result

The theoretical calculations satisfy KVL and KCL for the stated circuit values. Compare the measured readings with the relationships above before recording the experimental conclusion.

## EXPERIMENT NO. 1 – VERIFICATION OF KIRCHHOFF'S LAWS

| **Name:** |M.Hema | **Reg. No.:** |26018380 |
|---|---|---|---|
| **Date:** |25/11/2026 | **Batch / Section:** | 26ODJ121 |

---

## AIM

a. To verify Kirchhoff's Voltage Law (KVL) for the given circuit.

b. To verify Kirchhoff's Current Law (KCL) for the given circuit.

## APPARATUS REQUIRED

| S. No. | Component | Range / Rating | Quantity |
|:---:|:---:|:---:|:---:|
| 1 | Resistor | 1 kΩ | 3 |
| 2 | DC Voltmeter | 0–30 V | 3 |
| 3 | DC Ammeter | 0–0.2 A | 3 |
| 4 | Breadboard | — | 1 |
| 5 | Regulated Power Supply (RPS) | 0–30 V | 1 |
| 6 | Connecting wires | As required | As required |
| 7 | Simulation software | Proteus Design Suite | 1 |

## THEORY

**Kirchhoff's Voltage Law (KVL):** The algebraic sum of all voltage rises and voltage drops around any closed loop in an electrical circuit is zero.

**Kirchhoff's Current Law (KCL):** The algebraic sum of currents at any node is zero. In other words, the total current entering a node is equal to the total current leaving the node.

## PROCEDURE

### A. Verification of KVL

1. Connect the circuit as shown in the KVL circuit diagram.
2. Ensure that the RPS output is set to zero volts before switching it on.
3. Check that all meters are correctly connected and set to their zero positions.
4. Switch on the RPS and gradually set the required input voltage within the specified range.
5. Measure and record the voltage across each resistor using the voltmeters.
6. Repeat the measurements for different input-voltage values and tabulate the readings.

### B. Verification of KCL

7. Connect the circuit as shown in the KCL circuit diagram.
8. Ensure that the RPS output is set to zero volts before switching it on.
9. Check that all meters are correctly connected and set to their zero positions.
10. Switch on the RPS and gradually set the required input voltage within the specified range.
11. Measure and record the current in each branch using the ammeters.
12. Repeat the measurements for different input-voltage values and tabulate the readings.

## CIRCUIT DIAGRAMS

### A. KVL circuit diagram

<img width="1600" height="1385" alt="image" src="https://github.com/user-attachments/assets/a80644c0-7007-480a-88be-7aba321bb3fa" />


**Figure 1:** KVL verification circuit

### B. KCL circuit diagram

<img width="1600" height="1466" alt="image" src="https://github.com/user-attachments/assets/85cb6ef2-a913-4d9b-b4b0-5548838b2925" />


**Figure 2:** KCL verification circuit

## SIMULATION USING PROTEUS

Build the KVL and KCL circuits in Proteus using the same resistor values and supply voltage as the hardware circuit. Place DC voltmeters and DC ammeters from the Virtual Instruments mode, run the simulation, and paste a screenshot showing the meter readings for each circuit.

### A. KVL simulation

<img width="648" height="400" alt="image" src="https://github.com/user-attachments/assets/543b05e9-ab12-4a5e-b345-b6e204c1055b" />


**Figure 3:** Proteus simulation of KVL circuit

### B. KCL simulation

<img width="986" height="377" alt="image" src="https://github.com/user-attachments/assets/fedaa875-ab47-4ada-bd08-652859e3c88a" />


**Figure 4:** Proteus simulation of KCL circuit

## OBSERVATION AND TABULATION

### A. KVL – Voltage measurements
<img width="1513" height="750" alt="image" src="https://github.com/user-attachments/assets/cf7ad593-91ac-480e-9f78-a6ce1e0ee907" />

### B. KCL – Current measurements

<img width="1347" height="649" alt="image" src="https://github.com/user-attachments/assets/c34a60eb-617a-4d01-9c7c-8a479139b7aa" />



## CALCULATIONS

### A. KVL

According to KVL, **Vs = VR1 + VR2 + VR3**.

Substitute the observed values and verify that the algebraic sum of the voltage drops is approximately equal to the supply voltage.

<img width="1600" height="884" alt="image" src="https://github.com/user-attachments/assets/fbccc982-8b75-4717-86d4-feb0b27ea7ac" />
<img width="1536" height="682" alt="image" src="https://github.com/user-attachments/assets/764a66e0-f594-4976-9f74-fa22e6ecc52b" />


**Figure 5:** KVL calculation

### B. KCL

According to KCL, **It = I1 + I2 + I3**.

Substitute the observed values and verify that the total current entering the node is approximately equal to the sum of the branch currents.
<img width="1600" height="1184" alt="image" src="https://github.com/user-attachments/assets/17102f6a-bca0-49ea-9019-4875409cc163" />
<img width="1297" height="1031" alt="image" src="https://github.com/user-attachments/assets/1a73820e-cf59-4f61-820c-014015197b2d" />

**Figure 6:** KCL calculation

## RESULT

Thus, Kirchhoff's Voltage Law (KVL) and Kirchhoff's Current Law (KCL) were verified experimentally and through Proteus simulation for the given circuits.

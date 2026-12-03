## EXPERIMENT NO. 1 – VERIFICATION OF KIRCHHOFF'S LAWS

| **Name:** | JEEVAN SRI V | **Reg. No.:** | 26015236 |
|---|---|---|---|
| **Date:** | 19-09-2026| **Batch / Section:** | 2026-2030|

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

<img width="3060" height="2849" alt="image" src="https://github.com/user-attachments/assets/039703db-18bf-417f-9732-5d97a1cc6dcd" />


**Figure 1:** KVL verification circuit

### B. KCL circuit diagram

<img width="3060" height="2753" alt="image" src="https://github.com/user-attachments/assets/d7dafec4-23b1-470a-8d0e-b81fd26c2ffc" />


**Figure 2:** KCL verification circuit

## SIMULATION USING PROTEUS

Build the KVL and KCL circuits in Proteus using the same resistor values and supply voltage as the hardware circuit. Place DC voltmeters and DC ammeters from the Virtual Instruments mode, run the simulation, and paste a screenshot showing the meter readings for each circuit.

### A. KVL simulation

<img width="1041" height="473" alt="image" src="https://github.com/user-attachments/assets/23e9c3be-f60a-4cd2-a48a-68c3234f0eb5" />


**Figure 3:** Proteus simulation of KVL circuit

### B. KCL simulation

<img width="1047" height="516" alt="image" src="https://github.com/user-attachments/assets/db6fd6c2-ca82-4810-961b-ae1b4e4e7149" />


**Figure 4:** Proteus simulation of KCL circuit

## OBSERVATION AND TABULATION

### A. KVL – Voltage measurements

<img width="2822" height="845" alt="image" src="https://github.com/user-attachments/assets/8dd6c903-7fee-46c6-ad39-035003d7dc41" />


### B. KCL – Current measurements

<img width="1600" height="550" alt="image" src="https://github.com/user-attachments/assets/133c6bf3-39f4-4eef-8d16-2d26c300677a" />


## CALCULATIONS

### A. KVL

According to KVL, **Vs = VR1 + VR2 + VR3**.

Substitute the observed values and verify that the algebraic sum of the voltage drops is approximately equal to the supply voltage.

<img width="1600" height="1299" alt="image" src="https://github.com/user-attachments/assets/ae094130-d7e4-4216-97a2-1485b44a7581" />


**Figure 5:** KVL calculation

### B. KCL

According to KCL, **It = I1 + I2 + I3**.

Substitute the observed values and verify that the total current entering the node is approximately equal to the sum of the branch currents.

<img width="1600" height="1168" alt="WhatsApp Image 2026-12-03 at 6 14 51 PM" src="https://github.com/user-attachments/assets/bd47bed3-592f-4357-a468-9b6898ee9938" />


**Figure 6:** KCL calculation

## RESULT

Thus, Kirchhoff's Voltage Law (KVL) and Kirchhoff's Current Law (KCL) were verified experimentally and through Proteus simulation for the given circuits.

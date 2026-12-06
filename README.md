## EXPERIMENT NO. 1 – VERIFICATION OF KIRCHHOFF'S LAWS

| **Name:Bhuvanesh Kumar J** |  | **Reg. No.:26003271** |  |
|---|---|---|---|
| **Date:06/12/2026** | | **Batch / Section:26ODJ153** | |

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

<img width="1414" height="586" alt="WhatsApp Image 2026-12-06 at 9 54 07 AM" src="https://github.com/user-attachments/assets/7a681fd7-e076-45e5-a2c1-b8297e905416" />


**Figure 1:** KVL verification circuit

### B. KCL circuit diagram

<img width="1334" height="812" alt="WhatsApp Image 2026-12-06 at 9 57 32 AM" src="https://github.com/user-attachments/assets/7ba0c5a3-f719-4627-808e-156200ba91cb" />


**Figure 2:** KCL verification circuit

## SIMULATION USING PROTEUS

Build the KVL and KCL circuits in Proteus using the same resistor values and supply voltage as the hardware circuit. Place DC voltmeters and DC ammeters from the Virtual Instruments mode, run the simulation, and paste a screenshot showing the meter readings for each circuit.

### A. KVL simulation

<img width="1425" height="746" alt="WhatsApp Image 2026-12-06 at 10 00 36 AM" src="https://github.com/user-attachments/assets/727ae2c5-8c8b-40dd-80b5-5519b2e6d890" />


**Figure 3:** Proteus simulation of KVL circuit

### B. KCL simulation

<img width="1561" height="861" alt="WhatsApp Image 2026-12-06 at 10 00 45 AM" src="https://github.com/user-attachments/assets/17c2bc24-e623-4463-b1aa-619764a56285" />


**Figure 4:** Proteus simulation of KCL circuit

## OBSERVATION AND TABULATION

### A. KVL – Voltage measurements

<img width="1458" height="596" alt="image" src="https://github.com/user-attachments/assets/bf92f915-057a-4ee4-9f7c-c1f4bd35730b" />


### B. KCL – Current measurements

<img width="1304" height="600" alt="image" src="https://github.com/user-attachments/assets/215b14f2-ffed-473e-8444-d7e7fd5591a1" />


## CALCULATIONS

### A. KVL

According to KVL, **Vs = VR1 + VR2 + VR3**.

Substitute the observed values and verify that the algebraic sum of the voltage drops is approximately equal to the supply voltage.


<img width="1510" height="1016" alt="image" src="https://github.com/user-attachments/assets/26bf1f31-8987-47a8-b21a-f1611dfaf344" />

<img width="1318" height="534" alt="image" src="https://github.com/user-attachments/assets/07a872d4-329b-4d98-b391-7c51e91994cd" />


**Figure 5:** KVL calculation

### B. KCL

According to KCL, **It = I1 + I2 + I3**.

Substitute the observed values and verify that the total current entering the node is approximately equal to the sum of the branch currents.


<img width="1341" height="1600" alt="image" src="https://github.com/user-attachments/assets/394ba84f-956f-4141-8f07-c015c8e9da49" />
<img width="1200" height="1282" alt="image" src="https://github.com/user-attachments/assets/a90645fd-c34e-40a3-9243-77a7df9d60b1" />


**Figure 6:** KCL calculation

## RESULT

Thus, Kirchhoff's Voltage Law (KVL) and Kirchhoff's Current Law (KCL) were verified experimentally and through Proteus simulation for the given circuits.

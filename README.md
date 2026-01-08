# Password Security System using Multisim

## Overview
This project implements a **basic digital password security system** using **logic gates** in NI Multisim.  
The circuit verifies a predefined binary password and activates an output indicator when the correct password is entered.

This project demonstrates the practical use of **XOR, NOT, and AND gates** for comparison and validation logic.

---

## Circuit Description
- User inputs are provided through **logic switches (Key = Space)**.
- Each input bit is compared with the stored password bit using **XOR gates (74LS86)**.
- The XOR outputs are inverted using **NOT gates (74LS04)** so that:
  - Matching bits produce logic HIGH
  - Mismatched bits produce logic LOW
- All matched bits are combined using **AND gates (74LS08)**.
- If **all bits match**, the final AND gate activates the **correct password indicator (LED X1)**.
- An additional output (X2) indicates an **incorrect password condition**.

---

## Components Used
- 74LS86 (XOR Gates)
- 74LS04 (NOT Gates)
- 74LS08 (AND Gates)
- Logic Switches (Input Keys)
- LEDs / Probes (Output Indicators)
- Power Supply (TTL Logic)

---

## Working Principle
1. Enter the password using the input keys.
2. Each input is compared bit-by-bit with the stored password.
3. If all inputs are correct:
   - **Green LED (X1)** turns ON
4. If any input is incorrect:
   - Output remains OFF or an incorrect indicator is triggered.

---

## Simulation Tool
- **NI Multisim**

---

## How to Run
1. Open the project file in NI Multisim.
2. Start the simulation.
3. Toggle input keys using the **Space bar**.
4. Observe output LEDs for correct or incorrect password detection.

---

## Project Type
- Digital Logic Design
- Educational / Academic Project

---

## Author
**Eesha Kumari**  
Computer Science Student  

---

## License
This project is created for learning and academic purposes.

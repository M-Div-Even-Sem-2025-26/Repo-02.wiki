## 4.1 Establishing Functions

| Team | Functions from User Perspective | Functions from Designer Perspective |
|--------|--------------------------------|-----------------------------------|
| Team 2 | Transfering the box from one location to another | Placement of box on transporting link |
| | | Detection of box using IR sensor |
| | | Generation of rotary motion using motor |
| | | Conversion of rotary motion into oscillatory motion |
| | | Transfer of motion through linkages |
| | | Transportation of box |
| | | Stopping the system after fixed duration |

---

## 4.2 Function Tree

<img width="956" height="505" alt="Screenshot 2026-06-10 140052" src="https://github.com/user-attachments/assets/0e009e5b-9ebf-4deb-981a-bf3b1e70d4aa" />

---

## 4.3 Morphological Chart

| Serial No | Subfunctions | Means 1 | Means 2 | Means 3 | Means 4 |
|------------|-------------|---------|---------|---------|---------|
| 1 | Detect box presence | Limit Switch | IR Sensor | Ultrasonic Sensor | Photoelectric Sensor |
| 2 | Store / Stack Boxes | Manual Stacking | Gravity Stacking (Drop & Align) | Pusher Mechanism (Servo/Actuator) | Robotic Arm Stacking |
| 3 | Move Boxes Along Transfer Path | Four-Bar Linkage Pusher | Roller Conveyor | Sliding Platform | Belt Conveyor |
| 4 | Guide Box Movement | Side Guide Rails | Roller Guides | Channel Track | Adjustable Guide Plates |
| 5 | Handle Box At Output | Gravity Chute (Slide Down) | Conveyor Continuation | Robotic Arm Pickup | Manual / Forklift Pickup |

---

## 4.4 Generated Concepts

<img width="880" height="320" alt="WhatsApp Image 2026-04-08 at 9 01 23 PM" src="https://github.com/user-attachments/assets/2012ef9a-d32c-4904-bf6a-ac5a80280b6b" />

<br>

<img width="892" height="500" alt="WhatsApp Image 2026-04-08 at 9 51 54 PM" src="https://github.com/user-attachments/assets/891d42c1-922d-4c07-8af8-88965399d6cd" />

<br>

<img width="800" height="400" alt="WhatsApp Image 2026-04-08 at 9 52 57 PM" src="https://github.com/user-attachments/assets/7ace7d55-0131-4020-a079-9665acb54a71" />

---

### Selected Concept

<img width="880" height="560" alt="WhatsApp Image 2026-05-30 at 12 10 55 PM" src="https://github.com/user-attachments/assets/4ec173fa-e627-440c-a1b2-aa9d401bae02" />

### Selected Means from Morphological Chart

| Subfunction | Selected Means |
|------------|---------------|
| Detect box presence | IR Sensor |
| Store / Stack Boxes | Manual Stacking |
| Move Boxes Along Transfer Path | Four-Bar Linkage Pusher |
| Guide Box Movement | Side Guide Rails |
| Handle Box At Output | Gravity Chute (Slide Down) |

### Concept Description

The selected concept uses:

- IR Sensor for box detection.
- DC Geared Motor for actuation.
- Four-Bar Crank-Rocker Linkage for box transfer.
- Acrylic linkage components manufactured using laser cutting.
- Recycled foam-sheet frame for lightweight construction.
- M3 nuts, bolts and spacers for assembly.
- Transporting link to support and move the box.

This concept was selected because it is lightweight, economical, portable, easy to fabricate, uses standard components, and effectively demonstrates automated box transfer using linkage mechanisms.
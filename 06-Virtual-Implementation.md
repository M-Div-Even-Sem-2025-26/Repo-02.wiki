## 6.1 2D Sketches of All Parts

### 6.1.1 Coupler Type 1

<img width="1280" height="576" alt="WhatsApp Image 2026-06-10 at 12 45 27 PM" src="https://github.com/user-attachments/assets/0d57b544-ccda-49b9-96b1-ea62e36e13ba" />

---

### 6.1.2 Coupler Type 2

<img width="1280" height="576" alt="WhatsApp Image 2026-06-10 at 12 45 26 PM" src="https://github.com/user-attachments/assets/1e5f7a5d-cff5-4486-aae1-7f11dd35cae5" />

---

### 6.1.3 Transporting Link

<img width="720" height="1280" alt="WhatsApp Image 2026-06-10 at 12 44 58 PM" src="https://github.com/user-attachments/assets/a1d01a68-e1cf-4a43-bdff-a66960b15ccb" />

---

### 6.1.4 Final 2D Assembly Sketch

<img width="1280" height="960" alt="WhatsApp Image 2026-05-30 at 12 10 55 PM (1)" src="https://github.com/user-attachments/assets/0cce11f2-69b0-4d80-bb25-ae4952d0339d" />

---

## 6.2 3D Modelling of Components

The individual components were modelled using Onshape CAD software based on the finalized dimensions obtained during the design stage.

---

### 6.2.1 Coupler Type 2

<img width="1009" height="690" alt="Screenshot 2026-06-10 124221" src="https://github.com/user-attachments/assets/899d86ba-ae78-4c67-bc71-992cbde48ca6" />

---

### 6.2.2 Coupler Type 1

<img width="738" height="713" alt="Screenshot 2026-06-10 124323" src="https://github.com/user-attachments/assets/6eb7b69f-a395-4832-8797-2b8bf1d132c9" />

---

### 6.2.3 Transporting Link

<img width="1199" height="720" alt="Screenshot 2026-06-10 124237" src="https://github.com/user-attachments/assets/b5288e8a-3b78-4a4b-ac21-f136a182b4d1" />

---

### 6.2.4 Supporting Rod

<img width="1166" height="649" alt="Screenshot 2026-06-10 124247" src="https://github.com/user-attachments/assets/12e0810e-7476-4a88-b65a-97405e231959" />

---

### 6.2.5 Crank

<img width="918" height="541" alt="Screenshot 2026-06-10 124259" src="https://github.com/user-attachments/assets/97df1456-c85b-4d00-bd80-411faf0d50b6" />

---

### 6.2.6 Connecting Rod

<img width="1065" height="666" alt="Screenshot 2026-06-10 124315" src="https://github.com/user-attachments/assets/a69e62de-76b3-48c9-928e-dc436902c8c9" />

---

## 6.3 Electrical Circuit Design

The electrical control system was developed using an ESP32 microcontroller, an IR sensor, a 2-channel relay module, a 10 RPM DC geared motor and an external power supply.

The IR sensor continuously monitors the start position. When a box is detected, the ESP32 activates the relay module, which powers the DC geared motor. The motor operates for a predefined duration of 30 seconds and then automatically stops, completing one transfer cycle.

### 6.3.1 Circuit Diagram

<img width="3000" height="2047" alt="circuit_image (2)" src="https://github.com/user-attachments/assets/4d733282-31ee-42cd-8007-8305588de751" />

---

## 6.4 Control Logic Flowchart

The control logic of the Box Transfer Mechanism is based on object detection using an IR sensor.

The system continuously checks for the presence of a box at the starting point. Once a box is detected, the motor starts and drives the linkage mechanism. The motor continues running for 30 seconds, allowing the box to be transported to the destination. After the time interval is completed, the motor stops and the system resets itself, ready for the next transfer cycle.

### 6.4.1 Flowchart

<img width="419" height="1270" alt="Untitled Diagram drawio" src="https://github.com/user-attachments/assets/8b05f7ae-3ff8-4da1-8c1b-dabe976f9715" />

---

## 6.5 Summary

The complete virtual model of the Box Transfer Mechanism was developed using Onshape CAD software. Individual linkage components were designed using scaled dimensions derived from the original mechanism and fabricated using laser-cut acrylic sheets.

The supporting frame was fabricated using recycled foam sheets to reduce material consumption and improve sustainability.

The electrical control system was implemented using an ESP32 microcontroller, IR sensor, relay module and 10 RPM DC geared motor. The developed control logic enables automatic operation of the mechanism based on object detection.

Upon detecting a box at the starting position, the IR sensor sends a signal to the ESP32 controller. The controller activates the relay module, powering the DC geared motor for 30 seconds. After the transfer operation is completed, the motor automatically stops and the system resets itself for the next cycle.

The integration of mechanical design, CAD modelling, electrical control and automation successfully demonstrates the application of engineering design principles in developing an efficient, economical and sustainable box transfer mechanism suitable for educational and industrial material handling demonstrations.
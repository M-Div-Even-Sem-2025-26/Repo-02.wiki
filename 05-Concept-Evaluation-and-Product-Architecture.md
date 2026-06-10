# PUGH CHART

| Design Objectives | Weights | Crank-Rocker Mechanism | Conveyor Belt System (Datum) | Slider-Crank Mechanism | Robotic Pick & Place |
|------------------|----------|------------------------|------------------------------|------------------------|---------------------|
| Safety | 8 | ++ | Datum | + | + |
| Ease of Use | 9 | + | Datum | + | - |
| Portability | 5 | ++ | Datum | + | - |
| Use of Standard Parts | 5 | ++ | Datum | + | - |
| Cost | 9 | ++ | Datum | + | -- |
| Score (+) | | 36 | 0 | 31 | 8 |
| Score (-) | | 0 | 0 | 0 | -23 |
| Total | | 36 | 0 | 31 | -15 |

---

## 5.1 JUSTIFICATIONS FOR SCORE GIVEN

### Design 1 – Crank-Rocker Box Transfer Mechanism

| Objective | Score Allocated | Justification |
|------------|----------------|---------------|
| Safety | 16 | Operates at low speed using enclosed linkage joints with no sharp moving tools. |
| Ease of Use | 9 | Requires only motor activation for operation. |
| Portability | 10 | Lightweight and compact construction. |
| Use of Standard Parts | 10 | Uses standard nuts, bolts, motor and linkage components. |
| Cost | 18 | Very economical compared to conveyor and robotic systems. |

### Design 2 – Conveyor Belt System (Datum)

| Objective | Score Allocated | Justification |
|------------|----------------|---------------|
| Safety | 0 | Datum |
| Ease of Use | 0 | Datum |
| Portability | 0 | Datum |
| Use of Standard Parts | 0 | Datum |
| Cost | 0 | Datum |

### Design 3 – Slider-Crank Mechanism

| Objective | Score Allocated | Justification |
|------------|----------------|---------------|
| Safety | 8 | Safe operation with reciprocating motion. |
| Ease of Use | 9 | Easy operation similar to selected concept. |
| Portability | 5 | Compact but slightly larger footprint. |
| Use of Standard Parts | 5 | Uses common mechanical components. |
| Cost | 9 | Low cost but more fabrication required. |

### Design 4 – Robotic Pick and Place System

| Objective | Score Allocated | Justification |
|------------|----------------|---------------|
| Safety | 8 | Safe if programmed correctly. |
| Ease of Use | -9 | Requires programming and calibration. |
| Portability | -5 | Large number of components increases weight. |
| Use of Standard Parts | -5 | Requires specialized electronics and actuators. |
| Cost | -18 | Very expensive compared to other alternatives. |

---

## 5.2 SELECTED DESIGN

### Selected Concept
The Crank-Rocker Linkage Based Box Transfer Mechanism was selected because:

- Simple construction
- Low manufacturing cost
- Lightweight structure
- Uses standard components
- Easy fabrication using laser-cut parts
- Reliable motion transfer
- Suitable for educational and industrial demonstration purposes

### Selected Design

<img width="880" height="560" alt="WhatsApp Image 2026-05-30 at 12 10 55 PM" src="https://github.com/user-attachments/assets/2ab0532b-9864-432b-ba2b-6fccdd1218ac" />
---

## 5.3 PRODUCT ARCHITECTURE

The system consists of the following major subsystems:

1. Power Input System
2. Motion Generation System
3. Motion Transmission System
4. Box Transfer System

The DC geared motor provides rotational motion to the crank. The crank drives the coupler mechanism, which transmits motion through the connecting rod and rocker links. The transporting link carries the box from one location to another.

---

## 5.4 FUNCTION CLUSTERING

### Function Clustering Diagram
<img width="1133" height="463" alt="ChatGPT Image Jun 10, 2026, 12_36_06 PM" src="https://github.com/user-attachments/assets/b3e92f0e-7541-4e46-9a8b-6a36b234a57b" />


---

## 5.5 SUBSYSTEM LIST

| Sl. No. | Subsystem |
|----------|-----------|
| 1 | Power Input System |
| 2 | Motion Generation System |
| 3 | Motion Transmission System |
| 4 | Box Transfer System |

---

## 5.6 INTERACTION BETWEEN SUBSYSTEMS

### 5.6.1 Power Input System

| Power Input System | Motion Generation System | Motion Transmission System | Box Transfer System |
|-------------------|--------------------------|---------------------------|--------------------|
| Spatial | ✅ | | |
| Data | | | |
| Material | | | |

---

### 5.6.2 Motion Generation System

| Motion Generation System | Power Input System | Motion Transmission System |
|--------------------------|-------------------|----------------------------|
| Spatial | ✅ | ✅ |
| Data | | |
| Material | | |

---

### 5.6.3 Motion Transmission System

| Motion Transmission System | Motion Generation System | Box Transfer System |
|---------------------------|-------------------------|--------------------|
| Spatial | ✅ | ✅ |
| Data | | |
| Material | | ✅ |

---

### 5.6.4 Box Transfer System

| Box Transfer System | Motion Transmission System |
|--------------------|---------------------------|
| Spatial | ✅ |
| Data | |
| Material | ✅ |

---

## Conclusion

The selected crank-rocker linkage mechanism satisfies the requirements of portability, low cost, ease of fabrication, safety and efficient box transportation while maintaining simplicity of design.
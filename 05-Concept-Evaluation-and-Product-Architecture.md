# 5. Concept Evaluation and Product Architecture

## PUGH CHART

| Design Objectives | Weights | Design 1 | Design 2 | Design 3 | Design 4 |
|-------------------|---------|----------|----------|----------|----------|
| Safety | 9 | + | Datum | ++ | ++ |
| Ease of Use | 7 | - | Datum | ++ | + |
| Portability | 5 | 0 | Datum | 0 | -- |
| Use of Standard Parts | 6 | ++ | Datum | + | - |
| Cost | 6 | - | Datum | - | ++ |
| Score (+) |  | 21 | 0 | 38 | 37 |
| Score (-) |  | 13 | 0 | 6 | 16 |
| Total |  | 8 | 0 | 32 | 21 |

---

## 5.1 JUSTIFICATIONS FOR SCORE GIVEN

### Design 1

| Objective | Score Allocated | Justification |
|------------|----------------|--------------|
| Safety | 9 | Operates at low speed with minimal risk. |
| Ease of Use | -7 | Requires linkage assembly and alignment. |
| Portability | 0 | Similar portability as the datum design. |
| Use of Standard Parts | 12 | Uses common nuts, bolts and motor components. |
| Cost | -6 | Fabrication cost is slightly higher than datum. |

### Design 2

| Objective | Score Allocated | Justification |
|------------|----------------|--------------|
| Safety | 0 | Datum reference. |
| Ease of Use | 0 | Datum reference. |
| Portability | 0 | Datum reference. |
| Use of Standard Parts | 0 | Datum reference. |
| Cost | 0 | Datum reference. |

### Design 3

| Objective | Score Allocated | Justification |
|------------|----------------|--------------|
| Safety | 18 | Enclosed motion improves operator safety. |
| Ease of Use | 14 | Simple mechanism with easy operation. |
| Portability | 0 | Similar portability as the datum design. |
| Use of Standard Parts | 6 | Uses readily available components. |
| Cost | -6 | Requires additional machining operations. |

### Design 4

| Objective | Score Allocated | Justification |
|------------|----------------|--------------|
| Safety | 18 | Programmable operation reduces human intervention. |
| Ease of Use | 7 | Easy to operate after programming. |
| Portability | -10 | Heavy due to multiple components. |
| Use of Standard Parts | -6 | Requires specialized electronics and actuators. |
| Cost | 12 | High functionality justifies the investment. |

---

## 5.2 SELECTED DESIGN

### Selected Design

<img width="880" height="560" alt="WhatsApp Image 2026-05-30 at 12 10 55 PM" src="https://github.com/user-attachments/assets/2ab0532b-9864-432b-ba2b-6fccdd1218ac" />

### Reasons for Selection

- Highest overall score in concept evaluation.
- Better safety compared to other alternatives.
- Easy operation and maintenance.
- Uses standard engineering components.
- Reliable motion transmission.
- Suitable for automated material transfer.

---

## 5.3 PRODUCT ARCHITECTURE

The system consists of the following major subsystems:

1. Power and Control System
2. Actuation System
3. Box Handling and Transfer System

The motor provides rotational motion to the crank mechanism. The motion is transmitted through the linkage system, which drives the transporting link to move the box from one location to another.

---

## 5.4 FUNCTION CLUSTERING

### Function Clustering Diagram

<img width="956" height="505" alt="Screenshot 2026-06-10 140052" src="https://github.com/user-attachments/assets/0e009e5b-9ebf-4deb-981a-bf3b1e70d4aa" />

---

## 5.5 SUBSYSTEM LIST

| SL. No. | Subsystem |
|----------|-----------|
| 1 | Power and Control System |
| 2 | Actuation System |
| 3 | Box Handling and Transfer System |

---

## 5.6 INTERACTION BETWEEN SUBSYSTEMS

### Subsystem 1 – Power and Control System

|  | Subsystem 2 | Subsystem 3 |
|---|---|---|
| Spatial | ✅ | ✅ |
| Data | ✅ | ✅ |
| Material | ⬜ | ⬜ |

---

### Subsystem 2 – Actuation System

|  | Subsystem 1 | Subsystem 3 |
|---|---|---|
| Spatial | ✅ | ⬜ |
| Data | ✅ | ✅ |
| Material | ⬜ | ✅ |

---

### Subsystem 3 – Box Handling and Transfer System

|  | Subsystem 1 | Subsystem 2 |
|---|---|---|
| Spatial | ✅ | ⬜ |
| Data | ✅ | ✅ |
| Material | ⬜ | ✅ |

---

## Conclusion

The selected design achieved the highest score during concept evaluation and satisfies the requirements of safety, ease of use, reliability, low cost, and efficient box transfer while maintaining a compact and practical design.
## Motor Sizing Calculations

### Assumptions

| Parameter | Value |
|------------|---------|
| Material of Links | Acrylic Sheet |
| Density of Acrylic | 1.19 g/cm³ |
| Weight of Box | 50 g |
| Coefficient of Friction (Wood on Wood) | 0.30 |
| Acceleration due to Gravity | 9.81 m/s² |
| Factor of Safety | 1.5 |

---

### Mass of Moving Components

| Component | Mass (g) |
|------------|----------|
| Transporting Link | 160 |
| Coupler Type 1 | 45 |
| Coupler Type 2 | 45 |
| Connecting Rod | 25 |
| Crank | 10 |
| Rocker | 15 |
| Box to be Transported | 50 |
| **Total Mass** | **350 g** |

Total Mass,

M = 350 g

M = 0.35 kg

---

### Mechanism Parameter

The crank length is obtained from the finalized CAD model.

Crank Length = 55 mm

r = 0.055 m

---

### Force Required

Since the box slides on wooden guide rails,

F = μmg

Where,

μ = 0.30

m = 0.35 kg

g = 9.81 m/s²

Therefore,

F = 0.30 × 0.35 × 9.81

F = 1.03 N

---

### Torque Required

T = F × r

T = 1.03 × 0.055

T = 0.0566 N-m

---

### Torque Including Factor of Safety

Tdesign = T × FOS

Tdesign = 0.0566 × 1.5

Tdesign = 0.0849 N-m

---

### Conversion to kg-cm

1 kg-cm = 0.0981 N-m

Required Torque

= 0.0849 / 0.0981

= 0.866 kg-cm

---

### Motor Selection

Required Torque = 0.866 kg-cm

Selected Motor:

**12V DC Geared Motor**

Speed = 10 RPM

Rated Torque = 2 kg-cm

Power Rating = 3–5 W

#### Justification for Selection

- Available torque is greater than required torque.
- Provides smooth operation at low speed.
- Suitable for continuous box transfer motion.
- Economical and readily available.
- Easy to interface with power supply systems.

---

## Adapter Calculations

### Current Requirement

Motor Voltage = 12 V

Motor Current = 0.5 A

Applying Factor of Safety:

Required Current

= 0.5 × 1.5

= 0.75 A

---

### Adapter Selection

Selected Adapter:

**12V DC Adapter**

Output Current = 1 A

Power Rating:

P = V × I

P = 12 × 1

P = 12 W

---

## Final Selection

| Component | Selected Specification |
|------------|-----------------------|
| Motor | 12V DC Geared Motor |
| Speed | 10 RPM |
| Rated Torque | 2 kg-cm |
| Adapter | 12V DC, 1A |
| Output Power | 12W |

---

## Conclusion

The total moving mass of the mechanism, including the transported box, is approximately 0.35 kg. Considering the frictional force between the wooden guide rails and the box, the required driving torque is calculated to be 0.866 kg-cm after applying a factor of safety of 1.5.

A 12V DC geared motor capable of delivering 2 kg-cm torque at 10 RPM is therefore selected for the Box Transfer Mechanism. A 12V, 1A DC adapter is sufficient to power the motor safely and reliably during operation.
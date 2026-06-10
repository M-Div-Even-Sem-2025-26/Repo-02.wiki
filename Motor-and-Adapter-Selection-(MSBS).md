## Motor Sizing Calculations

### Assumptions

| Parameter | Value |
|------------|---------|
| Material of Moving Links | Acrylic Sheet |
| Density of Acrylic | 1.19 g/cm³ |
| Material of Box | Foam Sheet |
| Density of Foam Sheet | 1.00 g/cm³ |
| Coefficient of Friction (Foam Sheet on Foam Sheet) | 0.30 |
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
| Foam Sheet Box | 20 |
| **Total Mass** | **320 g** |

Total Mass,

M = 320 g

M = 0.32 kg

---

### Mechanism Parameter

Crank Length = 55 mm

r = 0.055 m

---

### Force Required

The box moves on a foam sheet support structure.

Using the governing equation for horizontal motion:

F = μmg

Where,

μ = 0.30

m = 0.32 kg

g = 9.81 m/s²

Therefore,

F = 0.30 × 0.32 × 9.81

F = 0.94 N

---

### Torque Required

T = F × r

T = 0.94 × 0.055

T = 0.0517 N-m

---

### Torque Including Factor of Safety

Tdesign = T × FOS

Tdesign = 0.0517 × 1.5

Tdesign = 0.0775 N-m

---

### Conversion to kg-cm

1 kg-cm = 0.0981 N-m

Required Torque

= 0.0775 / 0.0981

= 0.79 kg-cm

---

### Motor Selection

Required Torque = 0.79 kg-cm

Selected Motor:

**12V DC Geared Motor**

Speed = 10 RPM

Rated Torque = 7 kg-cm

(According to the MSBS Motor Specification Table)

---

### Justification for Selection

- Required torque is only 0.79 kg-cm.
- Selected motor provides 7 kg-cm torque.
- Large safety margin ensures reliable operation.
- Low speed provides smooth box transfer.
- Suitable for continuous operation.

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

Power Rating

P = V × I

P = 12 × 1

P = 12 W

---

## Final Selection

| Component | Selected Specification |
|------------|-----------------------|
| Motor | 12V DC Geared Motor |
| Speed | 10 RPM |
| Rated Torque | 7 kg-cm |
| Adapter | 12V DC, 1A |
| Output Power | 12W |

---

## Conclusion

Only the moving components of the mechanism were considered for motor sizing calculations. The stationary recycled foam sheet frame was excluded from the calculations. The total moving mass including the foam sheet box was calculated as 0.32 kg.

The required torque after applying a factor of safety of 1.5 was found to be approximately 0.79 kg-cm. According to the MSBS motor specification table, a 10 RPM DC geared motor provides 7 kg-cm torque, which is significantly greater than the required torque.

Therefore, a 12V DC geared motor operating at 10 RPM along with a 12V, 1A DC adapter was selected for the Box Transfer Mechanism.
# Motor Sizing and Battery Sizing Calculation

---

## 1. Data

### Chassis

- Length = 265.711 mm = **26.57 cm**
- Width = 150 mm = **15 cm**
- Height = **6.5 cm**
- Material Density (Acrylic) = **1.19 g/cm³**

### Motors

- Number of BO Motors = **5**
- Mass per Motor = **35 g**
- Total Motor Mass = **175 g**

### Battery

- Number of Batteries = **3**
- Mass per Battery = **40 g**
- Total Battery Mass = **120 g**

### ESP32

- Mass = **10 g**

### Wheels

- Diameter = **6 cm**
- Radius = **3 cm = 0.03 m**

---

## 2. Chassis Mass Calculation

### Volume of Chassis

V = L × B × H

V = 26.57 × 15 × 6.5

V = 2590.5 cm³

### Mass of Chassis

m = ρ × V

m = 1.19 × 2590.5

m = 3082.7 g

m(chassis) = 3.083 kg

---

## 3. Total Robot Mass

m(total) = m(chassis) + m(motors) + m(battery) + m(ESP32)

= 3082.7 + 175 + 120 + 10

= 3387.7 g

m(total) = 3.39 kg

---

## 4. Tractive Force Required

Assuming coefficient of friction:

μ = 0.6

Force required:

F = μ × m × g

F = 0.6 × 3.39 × 9.81

F = 19.95 N

F ≈ 20 N

---

## 5. Wheel Torque Requirement

Wheel radius:

r = 3 cm = 0.03 m

Torque:

τ = F × r

τ = 20 × 0.03

τ = 0.60 N·m

---

## 6. Convert Torque to kg-cm

1 N·m = 10.197 kg·cm

τ = 0.60 × 10.197

τ = 6.12 kg·cm

Total wheel torque required:

τ(total) = 6.12 kg·cm

---

## 7. Torque Per Motor

For 5 drive motors:

τ(motor) = 6.12 ÷ 5

τ(motor) = 1.22 kg·cm

---

## 8. Applying Safety Factor

Safety Factor:

SF = 1.5

Required torque per motor:

τ(required) = 1.22 × 1.5

τ(required) = 1.83 kg·cm

### Required Torque Per Motor

**1.8 to 2.0 kg·cm**

---

## 9. Motor Selection

A BO geared motor rated around:

**2 kg·cm or higher**

is sufficient.

### Recommended Specifications

- Torque: **3–5 kg·cm**
- Speed: **100–150 RPM**

### Selected Motor

**150 RPM BO Motor**

This provides adequate torque margin and suitable operating speed.

---

## 10. Battery Sizing

### Motor Current Requirement

Current per motor:

360 mA

For 5 motors:

5 × 360 = 1800 mA

= 1.8 A

### ESP32 Current

0.2 A

### Total Current

I(total) = 1.8 + 0.2

I(total) = 2 A

### Design Current with Safety Factor

I(design) = 2 × 1.5

I(design) = 3 A

### Battery Capacity for 2 Hours

Capacity = Current × Time

Capacity = 3 × 2

Capacity = 6 Ah

Battery Capacity ≈ **6000 mAh**

---

## Final Results

| Parameter | Value |
|------------|--------|
| Chassis Mass | 3.083 kg |
| Total Robot Mass | 3.39 kg |
| Required Tractive Force | 20 N |
| Total Wheel Torque | 6.12 kg·cm |
| Torque Per Motor (5 Motors) | 1.22 kg·cm |
| Torque Per Motor with Safety Factor | **1.83 kg·cm** |
| Recommended Motor | **BO Motor, 100–150 RPM, ≥ 2 kg·cm Torque** |
| Total Current | 2 A |
| Design Current | 3 A |
| Battery Capacity for 2 Hours | **6000 mAh (6 Ah)** |

---


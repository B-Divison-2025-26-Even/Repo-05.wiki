# Motor Sizing and Battery Sizing Calculation

---

## 1. Data

### Chassis

- Length = 265.711 mm = **26.57 cm**
- Width = 150 mm = **15 cm**
- Height = **6 mm**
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

V = 26.57 × 15 × 0.6

V = 239.13 cm³

### Mass of Chassis

m = ρ × V

m = 1.19 × 239.13

m = 284.5647 g

m(chassis) = 569.1294g /0.5691kg

---

## 3. Total Robot Mass

m(total) = m(chassis) + m(motors) + m(battery) + m(ESP32)

= 569.1294 + 175 + 120 + 10

= 874.1294 g

m(total) = 0.874 kg

---

## 4. Tractive Force Required

Assuming coefficient of friction:

μ = 0.6

Force required:

F = μ × m × g

F = 0.6 × 0.874 × 9.81

F = 5.144 N


---

## 5. Wheel Torque Requirement

Wheel radius:

r = 3 cm = 0.03 m

Torque:

τ = F × r

τ = 5.144 × 0.03

τ = 0.15432 N·m

---

## 6. Convert Torque to kg-cm

1 N·m = 10.197 kg·cm

τ = 0.15432 × 10.197

τ = 1.5736 kg·cm

---

## 8. Applying Safety Factor

Safety Factor:

SF = 1.5

Required torque per motor:

τ(required) = 1.5736 × 1.5

τ(required) = 2.3604 kg·cm

### Required Torque Per Motor

**2 to 2.9 kg·cm**

---

## 9. Motor Selection

A BO geared motor rated around:

**2 kg·cm or higher**

is sufficient.

### Recommended Specifications

- Torque: **2-3 kg·cm**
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



---

## Final Results

| Parameter | Value |
|------------|--------|
| Chassis Mass | 0.5676 kg |
| Total Robot Mass | 0.8514 kg |
| Required Tractive Force | 20 N |
| Torque Per Motor | 1.5736 kg·cm |
| Torque Per Motor with Safety Factor | **2.3604 kg·cm** |
| Recommended Motor | **BO Motor, 100–150 RPM, ≥ 2 kg·cm Torque** |
| Total Current | 2 A |
| Design Current | 3 A |

---


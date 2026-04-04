# Terzaghi Bearing Capacity

## Theory

Terzaghi (1943) general bearing capacity equation for shallow foundations assuming general shear failure in homogeneous isotropic soil.

### Equation

qu = c * Nc * Sc + q * Nq + 0.5 * gamma * B * Ngamma * Sgamma

Where:
- qu = ultimate bearing capacity (kPa)
- c = cohesion of soil (kPa)
- q = effective overburden pressure at foundation depth = gamma * Df (kPa)
- gamma = unit weight of soil (kN/m3)
- B = width of footing (m)
- Df = depth of footing (m)
- Nc, Nq, Ngamma = bearing capacity factors (function of phi)
- Sc, Sgamma = shape factors

### Shape Factors

| Footing Type | Sc | Sgamma |
|---|---|---|
| Strip | 1.0 | 1.0 |
| Square | 1.3 | 0.8 |
| Circular | 1.3 | 0.6 |

### Bearing Capacity Factors

Interpolated from Terzaghi's original tables for phi = 0 to 50 degrees:

| phi | Nc | Nq | Ngamma |
|---|---|---|---|
| 0 | 5.70 | 1.00 | 0.00 |
| 5 | 7.34 | 1.64 | 0.50 |
| 10 | 9.61 | 2.69 | 1.22 |
| 15 | 12.86 | 4.45 | 2.65 |
| 20 | 17.69 | 7.44 | 5.00 |
| 25 | 25.13 | 12.72 | 9.70 |
| 28 | 31.61 | 17.81 | 14.72 |
| 30 | 37.16 | 22.46 | 19.73 |
| 32 | 44.04 | 28.52 | 27.49 |
| 34 | 52.64 | 36.50 | 36.96 |
| 36 | 63.53 | 47.16 | 51.70 |
| 38 | 77.50 | 61.55 | 73.47 |
| 40 | 95.67 | 81.27 | 100.39 |
| 45 | 172.28 | 173.28 | 297.50 |
| 50 | 347.50 | 415.14 | 1072.80 |

### Allowable Bearing Capacity

qall = qu / FS

Where FS = factor of safety (typically 2.5 to 3.0)

### Assumptions
- General shear failure mechanism
- Horizontal ground surface
- Homogeneous isotropic soil
- Foundation base is rough
- No water table correction

## How to Use

### Step 1: Enter Soil Properties
- **Cohesion (c)**: Enter undrained shear strength for clay or effective cohesion. Use 0 for clean sands.
- **Unit Weight (gamma)**: Typically 16-20 kN/m3 for most soils.
- **Friction Angle (phi)**: 0 degrees for undrained clay (phi=0 analysis), 28-36 degrees for sands.

### Step 2: Select Footing Type
Choose between **Strip** (continuous wall footing), **Square**, or **Circular** footing. This determines the shape factors applied.

### Step 3: Enter Footing Dimensions
- **Width (B)**: Footing width in meters (or diameter for circular).
- **Depth (Df)**: Depth from ground surface to base of footing.
- **Factor of Safety**: Typically 2.5 for normal loading, 3.0 for critical structures.

### Step 4: Review Results
The output shows:
- Bearing capacity factors (Nc, Nq, Ngamma) interpolated for your phi value
- Shape factors applied
- Step-by-step equation with all terms
- Ultimate bearing capacity (qu) in kPa
- Allowable bearing capacity (qall) in kPa

### Example
**Given:** Square footing, c = 10 kPa, gamma = 18 kN/m3, phi = 30 deg, B = 2.0 m, Df = 1.5 m, FS = 3.0

**Calculation:**
- q = 18 * 1.5 = 27 kPa
- From table: Nc = 37.16, Nq = 22.46, Ngamma = 19.73
- qu = 10 * 37.16 * 1.3 + 27 * 22.46 + 0.5 * 18 * 2.0 * 19.73 * 0.8
- qu = 483.1 + 606.4 + 284.1 = 1373.6 kPa
- qall = 1373.6 / 3.0 = 457.9 kPa

## References
- Terzaghi, K. (1943). *Theoretical Soil Mechanics*. Wiley.
- Das, B., Sivakugan, N. (2017). *Principles of Foundation Engineering* (9th ed.). Cengage.

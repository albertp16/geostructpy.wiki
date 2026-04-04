# Micropile Design

## Theory

Full micropile structural and geotechnical design per NSCP 2015, AISC 14th Edition, and ACI 318-14/19. The module performs 6 independent checks.

### Check 1: Slenderness (AISC 14th Ed. E2/D1)
- KL/r < 200
- K = 1.0 (pinned-pinned) or as specified
- r = D/4 (radius of gyration for circular section)

### Check 2: Soil Compression Capacity
- Skin friction: Qs = pi * D * d * Fa (kN)
- End bearing: Qb = Qa * Ap where Ap = pi * D^2 / 4
- Pile weight: Wp = 24 * Ap * (H + d) (kN, assuming 24 kN/m3)
- Demand: Pu + Wp <= Qs + Qb

### Check 3: Soil Tension Capacity
- Demand: T = max(0, -Pu)
- Capacity: T_cap = pi * D * d * Fa (skin friction only, no end bearing)

### Check 4: Lateral Capacity (NSCP 2015)
Computes required embedment depth for lateral loads:
- Restrained (fixed head): d_req = sqrt(4.25 * Vu * H / (D * S3))
- Unrestrained (free head): iterative with A_nc = 2.34 * Vu / (D * S1)

Where:
- S3 = 2 * Pp * min(d, 3.66) (full lateral modulus)
- S1 = 2 * Pp * min(d/3, 3.66) (one-third depth modulus)

### Check 5: Flexural & Axial Interaction (ACI 318-14 Sec. 21.2)
- Strain compatibility analysis for circular cross-section
- Concrete stress block with beta_1 factor:
  - beta_1 = 0.85 for fc <= 28 MPa
  - beta_1 decreases linearly to 0.65 for fc >= 63 MPa
- Steel modulus Es = 200,000 MPa
- Ultimate concrete strain ecu = 0.003
- Phi factors: 0.65 (compression controlled) to 0.90 (tension controlled)
- Generates full P-M interaction diagram
- Check: phi*Mn at Pu >= Mu for each load combination

### Check 6: Shear Capacity (ACI 318-14/19 Sec. 22.5)
- Vc = (1/6) * sqrt(fc) * Ag (kN)
- Phi = 0.75
- Check: phi * Vc >= Vu

### LRFD Load Combinations
Default combinations:
1. 1.2D + 1.6L
2. 1.2D + 1.0L + 1.0E
3. 0.9D + 1.0E
4. 1.2D + 1.6L + 0.5S

## How to Use

### Step 1: Enter Pile Geometry
- **Diameter (D)**: Pile section diameter in mm (typically 200-400 mm)
- **Height above grade (H)**: Unsupported length above ground (m)
- **Embedment depth (d)**: Total depth below ground (m)
- **Restrained**: Whether the pile head is laterally restrained (fixed)

### Step 2: Enter Material Properties
- **Rebar**: Select bar size (10-40 mm), number of bars, yield strength Fy (typically 415 MPa)
- **Concrete**: Compressive strength fc (typically 21-35 MPa), cover (mm)

### Step 3: Enter Soil Properties
- **Allowable bearing (Qa)**: End bearing capacity at pile tip (kPa)
- **Skin friction (Fa)**: Average skin friction along pile shaft (kPa)
- **Lateral modulus (Pp)**: Passive pressure modulus for lateral check (kPa)

### Step 4: Enter Load Combinations
Add LRFD load combinations with factored axial (Pu), shear (Vu), and moment (Mu).

### Step 5: Review Results
- Summary table with pile properties
- 6 individual checks with PASS/FAIL status
- P-M interaction diagram with load points plotted
- Cross-section diagram showing rebar layout

# Slope Stability Parameters

## Theory

Derives Midas GTS NX material parameters from borehole SPT data using Polish Code (PN-59/B-03020) correlation tables by Wilun & Starzewski. Parameters are formatted for the Mohr-Coulomb constitutive model.

### SPT-to-Strength Correlations (Polish Code)

**Unit Weight (Table 5):**

| SPT N-value | Unit Weight (kN/m3) |
|---|---|
| 2-4 | 14 |
| 5-10 | 16 |
| 11-20 | 17 |
| 21-30 | 18 |
| 31-40 | 19 |
| 41-50 | 20 |
| > 50 | 21 |

**Sandy Clay / Silty Clay (CL, CH with sand) -- Table 1:**
Provides (c, phi) pairs indexed by N-value.

**Clayey Sand / Silty Clays (SC, GC) -- Table 2:**
Provides (c, phi) pairs indexed by N-value.

**Cohesionless Sands (SM, SW, SP, GM, GW, GP) -- Table 3:**
Provides (c=0, phi) pairs indexed by N-value.

**Sandy Silts (ML, MH) -- Table 4:**
Provides (c, phi) pairs indexed by N-value.

### Derived Parameters

| Parameter | Formula | Unit |
|---|---|---|
| Void ratio (e0) | Gs * w | - |
| Dry unit weight (gamma_d) | gamma / (1 + w) | kN/m3 |
| Saturated unit weight (gamma_sat) | (Gs + e0) / (1 + e0) * gamma_w | kN/m3 |
| Effective unit weight (gamma') | gamma_sat - gamma_w | kN/m3 |
| At-rest coefficient (K0) | 1 - sin(phi) | - |
| Dilatancy angle (psi) | max(0, phi - 30) | degrees |
| Young's modulus (E) | 500 * (N + 15) | kPa |
| Specific storativity (Ss) | gamma_w / E | 1/m |

### Midas GTS NX Input Tabs

**General Tab (Mohr-Coulomb):** E, nu, gamma, K0, c, phi, damping ratio

**Porous Tab:** gamma_sat, e0, permeability (kx, ky, kz), Ss

**Non-Linear Tab:** c, phi, psi, tensile strength

## How to Use

### Step 1: Define Soil Layers
Enter each layer with:
- Layer name and thickness (m)
- Description and USCS classification
- Average SPT N-value for the layer
- Optional: friction angle (phi), cohesion (c), Young's modulus (E), Poisson's ratio (nu), unit weight (gamma)

If phi, c, or E are left blank, they are automatically derived from SPT N using the Polish Code tables.

### Step 2: Optional - Import from Borehole Log
Click "Import from Borehole JSON" to load a saved borehole log file. The module automatically groups samples by classification and derives layer parameters.

### Step 3: Generate Results
Click **Calculate** to generate:
- **Software Parameters Table**: All Midas GTS NX input values organized by General/Porous/Non-Linear tabs
- **Soil Profile Chart**: Color-coded depth profile
- **Depth Charts**: SPT N, RQD, Water Content, and Plasticity Index vs. depth

### Step 4: Export Data
- **Copy for Excel**: Tab-separated values for spreadsheet import
- **Copy for LaTeX**: Formatted LaTeX table code
- **Print Report**: Browser print with print-friendly CSS

### Workflow with Borehole Log
1. Digitize borehole log in the **Borehole Log** module
2. Save as JSON
3. In Slope Stability, click "Import from Borehole JSON"
4. Layers are auto-grouped by USCS classification
5. Review and adjust parameters as needed

## References
- Wilun, Z. & Starzewski, K. -- Polish Code PN-59/B-03020 correlation tables
- Midas GTS NX User Manual -- Mohr-Coulomb material model input

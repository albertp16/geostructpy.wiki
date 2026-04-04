# Wall Stability Analysis

## Theory

Cantilever retaining wall stability analysis using Rankine active earth pressure theory and direct equilibrium methods.

### Rankine Active Earth Pressure Coefficient
Ka = (1 - sin(phi)) / (1 + sin(phi))

### Lateral Pressures
- Maximum lateral pressure: sigma_a = Ka * gamma_s * H
- Soil pressure force: Pa_soil = 0.5 * Ka * gamma_s * H^2 (acts at H/3 from base)
- Surcharge pressure: Pa_surcharge = q * Ka * H (acts at H/2 from base)
- Total lateral force: Pa_total = Pa_soil + Pa_surcharge

### Overturning Analysis
- Overturning moment: Mo = Pa_soil * (H/3) + Pa_surcharge * (H/2)
- Restoring moment: Mr = sum(Wi * xi) from wall self-weight and soil above heel
- FS_overturning = Mr / Mo (required >= 2.0)

### Sliding Analysis
- Resisting force: Fr = mu * W (friction coefficient times total vertical load)
- FS_sliding = Fr / Pa_total (required >= 1.5)

### Eccentricity Check
- Resultant location: x_bar = (Mr - Mo) / W
- Eccentricity: e = B/2 - x_bar
- If e <= B/6: full base contact
  - qmax = q_avg * (1 + 6*e/B)
  - qmin = q_avg * (1 - 6*e/B)
- If e > B/6: partial contact (undesirable)
  - qmax = 2*W / (3 * x_bar)
  - qmin = 0

### Wall Components
- P1: Stem weight = gamma_c * t_stem * h1
- P2: Base slab weight = gamma_c * b_base * t_base
- P3: Backfill weight = gamma_s * b_heel * (h1 - t_base)
- P_surcharge: Surcharge on heel = q * b_heel

## How to Use

### Step 1: Enter Wall Geometry
- **h1**: Wall height above ground (m)
- **h2**: Depth below ground (m)
- **Stem thickness**: Width of the vertical wall element (m)
- **Base thickness**: Height of the base slab (m)
- **Base width**: Total width of base slab (m)
- **Heel width**: Distance from back of stem to end of base (m)

### Step 2: Enter Soil Properties
- **Gamma_s**: Soil unit weight (kN/m3)
- **Phi**: Soil friction angle (degrees)
- **Mu**: Friction coefficient between base and soil (typically tan(2/3 * phi))
- **Surcharge (q)**: Any uniform load on the backfill (kPa)

### Step 3: Enter Concrete and Bearing Properties
- **Gamma_c**: Concrete unit weight (typically 24 kN/m3)
- **Allowable bearing pressure**: From bearing capacity analysis (kPa)

### Step 4: Review Results
The output includes:
- Force breakdown (P1, P2, P3, Pa_soil, Pa_surcharge)
- Moment table (restoring and overturning)
- **FS Sliding**: Must be >= 1.5 (shown pass/fail)
- **FS Overturning**: Must be >= 2.0 (shown pass/fail)
- **Eccentricity**: e value and B/6 comparison
- **Base pressures**: qmax and qmin (kPa), checked against bearing capacity
- Wall cross-section diagram

### Design Tips
- If FS_sliding fails: increase base width, add a shear key, or increase heel length
- If FS_overturning fails: increase heel length to add more restoring moment
- Keep eccentricity within middle third (e <= B/6) for full base contact
- qmax must not exceed the allowable bearing pressure

## References
- Rankine, W.J.M. (1857). On the stability of loose earth. *Philosophical Transactions of the Royal Society*.
- Das, B.M. (2017). *Principles of Foundation Engineering*. Cengage.

# Mononobe-Okabe Seismic Earth Pressure

## Theory

The Mononobe-Okabe (1929) method extends Coulomb's earth pressure theory for seismic conditions using pseudo-static horizontal (kh) and vertical (kv) seismic coefficients.

### Seismic Coefficients
- kh = kh_factor * PGA (horizontal)
- kv = kv_factor * PGA (vertical)
- Seismic inclination angle: theta = arctan(kh / (1 - kv))

### At-Rest Earth Pressure Coefficient
Ko = 1 - sin(phi)

### Static Active Earth Pressure (Coulomb)
Ka = sin^2(beta + phi) / [sin^2(beta) * sin(beta - delta) * (1 + sqrt(sin(phi + delta) * sin(phi - alpha) / (sin(beta - delta) * sin(beta + alpha))))^2]

### Static Passive Earth Pressure (Coulomb)
Kp = sin^2(beta - phi) / [sin^2(beta) * sin(beta + delta) * (1 - sqrt(sin(phi + delta) * sin(phi + alpha) / (sin(beta + delta) * sin(beta - alpha))))^2]

### Seismic Active Earth Pressure (Mononobe-Okabe)
Kae = sin^2(beta + phi - theta) / [cos(theta) * sin^2(beta) * sin(beta - delta - theta) * (1 + sqrt(sin(phi + delta) * sin(phi - alpha - theta) / (sin(beta - delta - theta) * sin(beta + alpha))))^2]

### Dynamic Increment
Delta_Ka = Kae * (1 - kv) - Ka

### Earth Pressure Forces
- Pa_static = 0.5 * gamma * H^2 * Ka (kN/m)
- Pa_seismic = 0.5 * gamma * H^2 * Kae (kN/m)

### Parameters
- gamma: soil unit weight (kN/m3)
- H: wall height (m)
- alpha: backfill slope angle (degrees)
- phi: soil friction angle (degrees)
- beta: wall face inclination from horizontal (degrees, typically 90)
- delta: wall-soil friction angle (degrees)
- PGA: peak ground acceleration (g)

## How to Use

### Step 1: Enter Soil Properties
- **Unit Weight**: Typically 16-20 kN/m3
- **Friction Angle (phi)**: Internal friction angle of backfill soil

### Step 2: Enter Wall Geometry
- **Wall Height (H)**: Total height of retaining wall
- **Alpha**: Angle of backfill slope behind wall (0 for level backfill)
- **Beta**: Wall face angle from horizontal (90 for vertical wall)
- **Delta**: Wall-soil friction angle (typically 0.5*phi to 0.67*phi)

### Step 3: Enter Seismic Parameters
- **PGA**: Peak ground acceleration from seismic hazard map (fraction of g)
- **kh factor**: Horizontal seismic coefficient multiplier (typically 0.5 for yielding walls)
- **kv factor**: Vertical seismic coefficient multiplier (typically 0.5*kh to 0.67*kh)

### Step 4: Review Results
Output includes:
- Ko, Ka (static), Kp (static), Kae (seismic)
- Dynamic increment (Delta Ka)
- Static and seismic lateral forces (kN/m)
- Earth pressure distribution diagram vs. depth

### Design Tips
- For **yielding walls** (gravity, cantilever): use kh = 0.5 * PGA
- For **non-yielding walls** (basement, bridge abutment): use kh = PGA
- The dynamic increment acts at approximately 0.6H from the base
- Check that phi - alpha - theta > 0, otherwise the method is not applicable

## References
- Mononobe, N. (1929). Earthquake-proof construction of masonry dams. *Proceedings, World Engineering Conference*, Vol. 9.
- Okabe, S. (1926). General theory of earth pressure. *Journal of the Japanese Society of Civil Engineers*, 12(1).

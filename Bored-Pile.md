# Bored Pile Design

## Theory

Static capacity analysis for bored (drilled shaft) piles using beta method for granular soils, alpha method for cohesive soils, and direct rock bearing.

### SPT Correlations

**Friction angle (Peck, Hanson & Thornburn, 1974):**
- phi = 27.1 + 0.3*N - 0.00054*N^2
- Range: 26 to 45 degrees

**Undrained shear strength (Stroud, 1974):**
- Cu = 6.25 * N (kPa)

**Unit weight:**
- Granular: gamma = min(14 + 0.15*N, 22) kN/m3
- Cohesive: gamma = min(15 + 0.1*N, 21) kN/m3

### Skin Friction

**Granular soils (Beta method, Burland 1973):**
- K0 = 1 - sin(phi)
- delta = 0.75 * phi (wall friction)
- beta = K0 * tan(delta)
- fs = beta * q0 (kPa), where q0 = effective vertical stress at mid-layer
- Qs = fs * As (As = perimeter * thickness)

**Cohesive soils (Alpha method, Tomlinson 1971):**
- alpha = 1.0 for Cu <= 25 kPa
- alpha = 1.0 - 0.5*(Cu - 25)/75 for 25 < Cu < 100 kPa
- alpha = 0.5 for Cu >= 100 kPa
- fs = alpha * Cu (kPa)
- Qs = fs * As

**Rock layers:**
- fs = 0 (skin friction typically ignored for bored piles in rock)

### Base Resistance

**Rock bearing:**
- qb = Nms * Co (kPa)
- Qb = qb * Ap
- Where Nms = bearing factor (input), Co = rock UCS (kPa)

**Granular soils:**
- Nq from Meyerhof (1976) table, interpolated for phi
- qb = Nq * q0_tip (kPa)
- Limit: qb <= 50 * Nq (bored pile reduction)
- Qb = qb * Ap

**Cohesive soils:**
- Nc = 9.0 (fixed)
- qb = Nc * Cu_tip (kPa)
- Qb = qb * Ap

### Total Capacity
- Qu = Qs_total + Qb (ultimate, kN)
- Wp = Yc * Ap * Lp (pile self-weight, kN)
- Qu_net = Qu - Wp
- Qa = Qu / FS (allowable)

## How to Use

### Step 1: Enter Borehole Data
Input your borehole samples: depth, SPT N-value, USCS classification, description. The module automatically derives phi, Cu, and gamma from SPT correlations.

### Step 2: Enter Pile Properties
- **Diameter (D)**: Pile diameter in mm
- **Pile length (Lp)**: Total pile length (m)
- **Water table depth (Wt)**: For effective stress calculation (m)
- **Factor of Safety**: Typically 2.5-3.0

### Step 3: Enter Rock Properties (if applicable)
- **Rock type**: For classification
- **UCS (Co)**: Unconfined compressive strength of rock (kPa)
- **Nms**: Bearing capacity factor for rock
- **RQD**: Rock quality designation (%)

### Step 4: Enter Concrete and Rebar
- **fc**: Concrete strength (MPa)
- **Yc**: Concrete unit weight (kN/m3, typically 24)
- **Fy, db, nbar**: Rebar specification

### Step 5: Review Results
- Layer-by-layer analysis table (gamma, phi, Cu, K0, delta, beta, alpha, q0, fs, As, Qs)
- Base resistance calculation
- Capacity summary: Qs_total, Qb, Qu, Wp, Qa
- Cumulative capacity chart vs. depth

## References
- Burland, J.B. (1973). Shaft friction of piles in clay. *Ground Engineering*, 6(3).
- Tomlinson, M.J. (1971). Some effects of pile driving on skin friction. *ICE Conference on Behavior of Piles*.
- Meyerhof, G.G. (1976). Bearing capacity and settlement of pile foundations. *ASCE JGED*, 102(3).
- Peck, R.B., Hanson, W.E., Thornburn, T.H. (1974). *Foundation Engineering*. Wiley.
- Stroud, M.A. (1974). SPT in insensitive clays. *Proceedings of European Symposium on Penetration Testing*.

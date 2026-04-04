# Meyerhof Bearing Capacity

## Theory

Meyerhof (1963) extended Terzaghi's equation to include shape, depth, and load inclination correction factors for more accurate bearing capacity estimation.

### Equation

qu = c * Nc * Fcs * Fcd * Fci + q * Nq * Fqs * Fqd * Fqi + 0.5 * gamma * B * Ngamma * Fgammas * Fgammad * Fgammai

Where:
- Fcs, Fqs, Fgammas = shape factors
- Fcd, Fqd, Fgammad = depth factors
- Fci, Fqi, Fgammai = inclination factors

### Shape Factors (De Beer, 1970)

- Fcs = 1 + (B/L) * (Nq/Nc)
- Fqs = 1 + (B/L) * tan(phi)
- Fgammas = 1 - 0.4 * (B/L)

For strip footings (L -> infinity): all shape factors = 1.0.

### Depth Factors (Hansen, 1970)

When Df/B <= 1:
- Fqd = 1 + 2 * tan(phi) * (1 - sin(phi))^2 * (Df/B)
- Fcd = Fqd - (1 - Fqd) / (Nq * tan(phi))
- Fgammad = 1.0

When Df/B > 1:
- Fqd = 1 + 2 * tan(phi) * (1 - sin(phi))^2 * arctan(Df/B)
- Fcd = Fqd - (1 - Fqd) / (Nq * tan(phi))
- Fgammad = 1.0

### Inclination Factors (Meyerhof, 1963)

- Fci = (1 - theta/90)^2
- Fqi = Fci
- Fgammai = (1 - theta/phi)^2 (when theta > 0 and phi > 0)

Where theta = load inclination angle from vertical (degrees).

### Bearing Capacity Factors

| phi | Nc | Nq | Ngamma |
|---|---|---|---|
| 0 | 5.14 | 1.00 | 0.00 |
| 5 | 6.49 | 1.57 | 0.45 |
| 10 | 8.34 | 2.47 | 1.22 |
| 15 | 10.97 | 3.94 | 2.65 |
| 20 | 14.83 | 6.40 | 5.39 |
| 25 | 20.71 | 10.66 | 10.88 |
| 28 | 25.80 | 14.72 | 16.72 |
| 30 | 30.14 | 18.40 | 22.40 |
| 32 | 35.49 | 23.18 | 30.22 |
| 34 | 42.16 | 29.44 | 41.06 |
| 36 | 50.59 | 37.75 | 56.31 |
| 38 | 61.35 | 48.93 | 78.03 |
| 40 | 75.31 | 64.20 | 109.41 |
| 45 | 133.88 | 134.88 | 271.76 |
| 50 | 266.89 | 319.07 | 762.89 |

## How to Use

### Step 1: Enter Soil Properties
Same as Terzaghi: cohesion (c), unit weight (gamma), friction angle (phi).

### Step 2: Enter Footing Geometry
- **Width (B)** and **Length (L)**: Both dimensions needed for shape factor calculation.
- **Depth (Df)**: Foundation depth below ground surface.
- **Shape**: Strip, square, or circular (for square/circular, B = L).

### Step 3: Enter Load Inclination
- **Theta**: Angle of applied load from vertical (degrees). Use 0 for vertical loads.

### Step 4: Review Results
Output includes all 9 correction factors (3 shape + 3 depth + 3 inclination), each term of the equation, and final qu and qall values.

### When to Use Meyerhof vs. Terzaghi
- Use **Terzaghi** for quick preliminary estimates with simple geometry.
- Use **Meyerhof** when you have rectangular footings (B != L), deep footings (large Df/B), or inclined loads.

## References
- Meyerhof, G.G. (1963). Some recent research on the bearing capacity of foundations. *Canadian Geotechnical Journal*, 1(1), 16-26.
- De Beer, E.E. (1970). Experimental determination of shape factors and bearing capacity factors of sand. *Geotechnique*, 20(4), 387-411.
- Hansen, J.B. (1970). A revised and extended formula for bearing capacity. *Danish Geotechnical Institute Bulletin*, No. 28.

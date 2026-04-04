# GeoStructPy Wiki

Comprehensive documentation for GeoStructPy -- geotechnical engineering toolkit by APEC Consultancy.

## Modules

### Foundation Design
- [[Terzaghi Bearing Capacity|Terzaghi]] -- Ultimate bearing capacity for strip, square, and circular footings
- [[Meyerhof Bearing Capacity|Meyerhof]] -- Bearing capacity with shape, depth, and inclination factors

### Earth Pressure & Retaining Walls
- [[Mononobe-Okabe Seismic Earth Pressure|Mononobe-Okabe]] -- Seismic active/passive earth pressure coefficients
- [[Wall Stability Analysis|Wall-Stability]] -- Retaining wall sliding, overturning, and eccentricity checks

### Deep Foundations
- [[Micropile Design|Micropile]] -- Micropile design per NSCP 2015, AISC 14th Ed., ACI 318-14/19
- [[Bored Pile Design|Bored-Pile]] -- Bored pile capacity from rock UCS, RQD, and SPT correlations

### Slope & Borehole Analysis
- [[Slope Stability Parameters|Slope-Stability]] -- Midas GTS NX material parameters from borehole data
- [[SPT and UCS Charts|SPT-UCS]] -- SPT N-value, N60, and UCS vs. Depth graph maker
- [[Borehole Log Digitizer|Borehole-Log]] -- AI-powered borehole log digitizer with soil profiles

### Reference
- [[Theory and Notes|Theory]] -- Technical background and equations
- [[Changelog]] -- Version history

---

## Quick Start

1. Open the app at your deployed URL or run locally (`cd webapp && python app.py`)
2. Select a module from the dashboard
3. Enter your input parameters
4. Click **Calculate** or **Generate Charts**
5. Review results, print reports, or copy data to Excel/LaTeX

## JSON Workflow

Borehole data can flow between modules using JSON files:

```
Borehole Log --> Save JSON --> Load into SPT/UCS Charts
                           --> Load into Slope Stability
```

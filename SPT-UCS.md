# SPT and UCS Charts

## Theory

Generates professional depth-based charts for geotechnical reports from raw SPT N-values. All three charts are derived from the same input data.

### Correlations

**N60 Correction (Energy Ratio):**
- N60 = N * (Er / 60)
- Er = 72% (standard safety hammer)
- N60 = N * 1.2

**UCS Estimation (Empirical):**
- UCS = 12.5 * N60 (kPa)
- This is an empirical correlation for cohesive soils

### Charts Generated

1. **SPT N vs. Depth** -- Raw measured blow counts
2. **N60 vs. Depth** -- Energy-corrected SPT values
3. **UCS vs. Depth** -- Estimated unconfined compressive strength with median line

### Chart Features
- X-axis at top (geological convention)
- Y-axis inverted (depth increases downward)
- Multiple boreholes overlaid with distinct colors and symbols
- UCS chart includes a green median line for quick reference
- Interactive (Plotly): hover for values, zoom, pan

## How to Use

### Step 1: Enter Borehole Data
Each borehole has a name and a table with two columns:
- **Depth (m)**: Sample depth below ground surface
- **SPT N-value**: Measured blow count (blows/30cm)

Click **+ Add Borehole** to add additional boreholes for overlay comparison.

### Step 2: Upload JSON Files (Optional)
Instead of manual entry, upload one or more borehole log JSON files:
1. Click **Choose Files** in the upload section
2. Select one or multiple `.json` files (same format as Borehole Log exports)
3. Click **Load JSON**

The module extracts borehole_id as the name and all samples with non-null spt_n values. CORE samples (null SPT) are automatically filtered out.

### Step 3: Generate Charts
Click **Generate Charts** to create all three depth-based charts side by side.

### Step 4: Review Results
- **Charts**: Three panels showing SPT N, N60, and UCS vs. depth
- **Summary Statistics**: Table with count, max depth, min/max/avg N-value per borehole
- **Print Report**: Click to generate a print-friendly version

### JSON File Format
The upload accepts the standard borehole log JSON format:
```json
{
  "borehole_id": "BH-01",
  "samples": [
    {"depth": 1.5, "spt_n": 38, "sample_type": "SPT"},
    {"depth": 3.0, "spt_n": 13, "sample_type": "SPT"},
    {"depth": 4.5, "spt_n": null, "sample_type": "CORE"}
  ]
}
```
Only samples with non-null `spt_n` are plotted.

## References
- Skempton, A.W. (1986). Standard penetration test procedures and the effects in sands of overburden pressure, relative density, particle size, ageing, and overconsolidation. *Geotechnique*, 36(3), 425-447.

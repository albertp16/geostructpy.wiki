# Borehole Log Digitizer

## Overview

AI-powered borehole log digitizer that extracts geotechnical data from scanned images. Converts paper borehole logs into structured digital data with soil profiles, depth charts, and exportable tables.

## Workflow

The module follows a 4-step pipeline:

### Step 1: Upload
Upload a borehole log image (PNG, JPG, WEBP). The image should show a standard borehole log with sample data, SPT values, soil descriptions, and classifications.

### Step 2: Extract
Three extraction methods available:

**Option A -- AI Extraction (requires API key):**
Click "Extract with AI" to send the image to Claude Vision for automatic data extraction. Takes 15-30 seconds.

**Option B -- Free AI Extraction (no API key needed):**
1. Copy the provided prompt
2. Open ChatGPT, Claude, or any AI chat
3. Upload your borehole log image and paste the prompt
4. Copy the JSON response
5. Paste into the text area and click "Load JSON"

**Option C -- Manual Entry:**
Click "Enter Without Image" to manually type all data.

### Step 3: Review & Edit
A spreadsheet-style editor (Handsontable) with 14 columns:

| Column | Description | Unit |
|---|---|---|
| Sample ID | Sample identifier (SS-1, CS-1, etc.) | - |
| Depth | Sample depth below ground | m |
| Type | SPT or CORE | - |
| SPT N | Standard penetration blow count | blows/30cm |
| Recovery % | Core recovery percentage | % |
| RQD % | Rock quality designation (core only) | % |
| Description | Soil/rock description | - |
| Classification | USCS classification (CL, SM, etc.) | - |
| w (%) | Water content | % |
| wL | Liquid limit | % |
| wP | Plastic limit | % |
| PI | Plasticity index | % |
| UCS | Unconfined compressive strength | kg/cm2 |
| SpGr | Specific gravity | - |

**Features:**
- Reference image displayed side by side (click to zoom)
- Right-click to add/remove rows
- Edit any cell directly

### Step 4: Results
Click "Generate Charts" to produce:

**Tables:**
- **Layer Summary**: Auto-grouped by USCS classification with thickness, depth range, average SPT N, and sample count
- **Sample Data Table**: All samples with calculated N60 and UCS (kPa)
- **Summary Statistics**: Count, min, max, average for key parameters

**Charts (generated based on available data):**
- SPT N-value vs. Depth
- N60 (corrected) vs. Depth
- UCS vs. Depth (with median line)
- Water Content vs. Depth (w, wL, wP overlay)
- RQD vs. Depth (core samples only)
- Recovery vs. Depth (core samples only)
- Soil Profile (color-coded vertical column)

**Navigation:**
A sticky sidebar provides quick links to jump between sections.

## Correlations Used

| Parameter | Formula | Reference |
|---|---|---|
| N60 | N * 72/60 | Safety hammer, Er = 72% |
| UCS (kPa) | N60 * 12.5 | Empirical for cohesive soils |

## Save & Load Projects

- **Save**: Downloads a JSON file with all borehole data
- **Load**: Upload a previously saved JSON to continue editing

The saved JSON format is compatible with:
- **SPT & UCS Charts**: Upload to generate overlay plots
- **Slope Stability**: Import to derive material parameters

## USCS Soil Classification Colors

| Code | Soil Type | Color |
|---|---|---|
| GM, GW, GP, GC | Gravels | Brown tones |
| SM, SW, SP, SC | Sands | Tan/beige tones |
| CL, CH | Clays | Green tones |
| ML, MH | Silts | Light green tones |
| OL, OH | Organic | Dark olive |
| PT | Peat | Dark brown |
| RK, ROCK | Rock | Gray |

## Tips
- For best AI extraction results, use clear, high-contrast scanned images
- Resize large images (>2000px wide) before upload for faster processing
- Always review and verify AI-extracted data before generating charts
- Use the "Copy for Excel" and "Copy for LaTeX" buttons for report integration

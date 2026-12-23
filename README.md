# Hunza River Flow: Snowmelt, Glacier Melt, and Timing

**Question:** How much of Hunza's summer river flow comes from snowmelt versus glacier ice melt, and when does each peak?

## Why this matters

Hunza's rivers feed irrigation and hydropower, but their flow depends on when snow and ice melt. Snowmelt peaks earlier; glacier melt sustains late-summer flow. This project separates the two with a simple degree-day model.

## Method

A degree-day melt model splits monthly flow into snow, ice, and baseflow components using temperature above a melt threshold, then finds each component's peak month.

## Data

`data/sample_data.csv` contains 36 months of **illustrative sample data**,
generated to demonstrate the method with realistic seasonal patterns. It is
not measured data and must not be quoted as a real finding.

To make this a real study, replace the sample with: WAPDA river-flow gauges, MODIS snow-cover products, and PMD station temperatures.

## Run it

```bash
python3 src/analysis.py
python3 -m pytest tests/ -q   # optional, if pytest is installed
```

Outputs are written to `results/summary.md` and `results/chart.svg`.
No third-party packages are required; the analysis uses only the Python
standard library.

## Limitations

Illustrative data only. Real separation needs isotope sampling or a calibrated hydrological model with glacier area and snow-cover data.

## Author

Ali Muhammad, BSc Computer Science student at SZABIST University, Islamabad.
Part of a series of small real-world data projects about Pakistan.

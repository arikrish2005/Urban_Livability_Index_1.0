# Indicator Freeze Log

This file records when each indicator is finalized ("frozen") 
to ensure reproducibility and prevent accidental reprocessing.

---

## Land Surface Temperature (LST)
- Source: Landsat 8 & 9 Collection 2 Level‑2 (Surface Temperature)
- Period: April–May (2018–2023)
- Processing:
  - ST_B10 band extracted
  - Scale factor applied (0.00341802 × DN + 149.0)
  - Converted from Kelvin to Celsius
  - Year-wise summer mean calculated
  - 5-year mean composite generated
- Extraction unit: 250 m × 250 m grid
- Output column: LST_mean
- Spatial resolution: 30 m
- Status: LOCKED
- Date locked: 18 Jan 2026
- Notes:
  - Values fall within expected urban summer range (~30–45 °C)
  - Spatial pattern verified (higher LST in dense built-up areas)

## NDVI
- Source: Landsat 8 & 9 Collection 2 Level‑2
- Period: April–May (2018–2023)
- Processing:
  - Reflectance scaling applied
  - Year-wise summer mean calculated
  - 5-year mean composite generated
- Extraction unit: 250 m × 250 m grid
- Output column: NDVI_mean
- Status: LOCKED
- Date locked: 18 Jan 2026
- Notes:
  - NDVI values are non-negative as expected for urban grids
  - Spatial pattern verified against known green areas

  ## Built-up Density
- Source: Global Human Settlement Layer (GHSL)
- Dataset: GHS Built-up Surface Grid (P2023A)
- Reference year: 2020
- Rationale:
  - Built-up structure is a slow-changing urban characteristic
  - GHSL 2020 is the most recent globally validated built-up dataset
  - Post-2020 urban impacts are captured indirectly through dynamic indicators (LST, NDVI, PM₂.₅)
- Processing:
  - Built-up surface fraction (`built_surface`) used directly
  - Values range from 0 (non-built) to 1 (fully built)
  - No temporal averaging applied
- Extraction unit: 250 m × 250 m grid
- Output column: BUILTUP_mean
- Spatial resolution: 30 m
- Status: LOCKED
- Date locked: 18 Jan 2026
- Notes:
  - High values correspond to dense urban cores
  - Lower values correspond to wetlands, river edges, parks, and open areas

  ## Air Quality (NO2)
- Source: Sentinel‑5P (TROPOMI)
- Dataset: OFFL L3 NO2
- Indicator: Tropospheric NO2 column density
- Period: 2018–2023 (multi‑year mean)
- Units: mol/m²
- Extraction unit: 250 m × 250 m grid
- Output column: NO2_mean
- Spatial resolution: ~7 km
- Status: LOCKED
- Notes:
  - Represents traffic and combustion‑related pollution
  - Used as air‑quality proxy due to PM2.5 dataset instability in GEE

## Composite Livability Index
- Index name: Environmental Livability Index
- Indicators used:
  - Land Surface Temperature (LST)
  - NDVI
  - Built-up Density
  - NO₂ (Sentinel-5P)
- Normalization method: Min–max normalization
- Indicator direction:
  - LST: Negative
  - Built-up: Negative
  - NO₂: Negative
  - NDVI: Positive
- Weighting scheme: Equal weights (0.25 each)
- Index calculation:
  - Arithmetic mean of normalized indicators
- Spatial unit: 250 m × 250 m grid
- Output field: LIVABILITY_INDEX
- Output file: KMC_Grid_250m_LIVABILITY_INDEX_v1.gpkg
- Status: LOCKED
- Date locked: 19 Jan 2026
- Notes:
  - Index represents environmental dimensions of urban livability
  - Intended for grid- and ward-level spatial analysis




# Attribution of the 2003 European Heatwave
**Probabilistic extreme event attribution using ERA5 reanalysis and Generalized Extreme Value (GEV) statistics**

---

## Overview

The summer of 2003 was the deadliest climatic extreme in European recorded history, responsible for an estimated 70,000 excess deaths and over €13 billion in agricultural losses. This project implements a rigorous probabilistic attribution analysis to quantify the extent to which anthropogenic climate change altered the likelihood of the event.

The analysis uses ERA5 reanalysis data (1950–2023) and three complementary statistical methods to estimate the **Probability Ratio (PR)**, the factor by which human-induced warming changed the likelihood of the observed event:

$$PR = \frac{P(\text{event} \mid \text{factual world})}{P(\text{event} \mid \text{counterfactual world})}$$

---

## Methods

### Event Definition
The target event is the JJA (June–July–August) seasonal mean 2m temperature averaged over Western Europe (35–55°N, 10°W–30°E), cosine-latitude weighted. The 2003 value reached **21.89°C**, an anomaly of **+2.50°C** relative to the 1951–1980 climatological mean.

### Three Attribution Approaches

| Method | Description |
|--------|-------------|
| **Period-based GEV** | Separate stationary GEV fits to counterfactual (1950–1999) and factual (1980–2023) periods |
| **Detrending method** | Linear trend removed from full record; stationary GEV fitted to residuals, re-centered at 1950 and 2003 trend levels |
| **Non-stationary GEV** | Location parameter modelled as a linear function of a GMST proxy: μ(t) = μ₀ + μ₁ × GMST(t) |

Uncertainty is quantified via **bootstrap resampling (n = 1000)**, with 90% confidence intervals. The detrending bootstrap resamples detrended residuals only (preserving the fixed anthropogenic trend), while the period-based bootstrap resamples each sub-period independently.

---

## Key Results

| Method | Factual Return Period | Counterfactual Return Period | Probability Ratio |
|--------|-----------------------|------------------------------|-------------------|
| Period-based GEV | 54 years | ∞ | ∞ **(≥ 19×)** |
| Detrending | 74 years | ∞ | ∞ **(≥ 49×)** |
| Non-stationary GEV | 4 years* | 11 years* | **2.57×** |

\* Absolute return periods from the NS-GEV are unreliable due to shape parameter instability (ξ = +0.542); the PR is more robust.

**All three methods agree:** anthropogenic climate change substantially increased the probability of the 2003 heatwave. The non-stationary GEV independently reproduces the Stott et al. (2004) lower bound of PR ≥ 2. Both stationary methods place the event outside the physical range of the counterfactual climate — under the majority of bootstrap-plausible GEV fits, the 2003 event is physically impossible without anthropogenic forcing.

---

## Project Structure

```
.
├── Attribution_2003_Heatwave_final.ipynb   # Main analysis notebook
├── era5_JJA_temp_europe_1950_2023.nc       # ERA5 input data (not tracked)
├── figures/
│   ├── Figure 1 - JJA 2003 Temperature Anomaly Map.png
│   ├── Figure 2 - JJA Regional Temperature Time Series (1950–2023).png
│   ├── Figure 3 - GEV Distributions and Return Level Curves.png
│   └── Figure 4 - Comprehensive Attribution Analysis.png
└── README.md
```

---

## Requirements

```
numpy
pandas
xarray
scipy
matplotlib
cartopy
```

Install with:
```bash
pip install numpy pandas xarray scipy matplotlib cartopy
```

> **Note:** `cartopy` may require system-level dependencies (`libgeos`, `libproj`). On conda environments, `conda install -c conda-forge cartopy` is recommended.

---

## Data

The analysis uses **ERA5 reanalysis** monthly 2m temperature data at a standard horizontal resolution, downloaded from the [Copernicus Climate Data Store (CDS)](https://cds.climate.copernicus.eu/).

The expected input file is:
```
era5_JJA_temp_europe_1950_2023.nc
```

Variables used: `t2m` (2m temperature, K → converted to °C), `valid_time`, `latitude`, `longitude`.

The data file is not included in this repository due to size. Download instructions:
1. Register at [https://cds.climate.copernicus.eu](https://cds.climate.copernicus.eu)
2. Use the CDS API or the web interface to download ERA5 monthly averaged data on single levels, variable `2m_temperature`, domain `[-25, 72, 45, 30]`, period `1950–2023`, months `June–August`

---

## Methodology Notes

- The **detrending method** uses the full 74-year record to estimate GEV shape and scale, making it more parameter-stable than the period-based approach.
- **Infinite PRs** from stationary methods are scientifically meaningful: the 2003 temperature (21.89°C) exceeds the finite upper endpoint of the counterfactual Weibull-tailed GEV (~20.81°C for the detrending method), implying the event was physically impossible in the pre-industrial climate under this model.
- The **NS-GEV shape instability** (sign flip from ξ ≈ −0.24 to ξ = +0.54) is a known artefact of fitting non-stationary models to short records, so the PR is more robust than the absolute return periods.
- The warming signal estimated by linear detrending is **+1.375°C** (1950→2003), decomposed into: +1.375°C anthropogenic forcing + +1.471°C atmospheric circulation anomaly = +2.85°C total anomaly above the 1950 baseline.

---

## References

- Stott, P. A., et al. (2004). Human contribution to the European heatwave of 2003. *Nature*, 432, 610–614.
- Philip, S., et al. (2020). A protocol for probabilistic extreme event attribution analyses. *Advances in Statistical Climatology, Meteorology and Oceanography*, 6, 177–203.
- Hersbach, H., et al. (2020). The ERA5 global reanalysis. *Quarterly Journal of the Royal Meteorological Society*, 146, 1999–2049.

---

## Author

Yassine Moudene-Statistical Climatology | Extreme Value Modeling | Climate Event Attribution

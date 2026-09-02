# Iran Labor Market Analysis (1384–1402 / 2005–2023)

![Made with R](https://img.shields.io/badge/Made%20with-R-198CE7?logo=r&logoColor=white)
![Analysis](https://img.shields.io/badge/Type-Reproducible%20research-success)
![Data](https://img.shields.io/badge/Data-SCI%20Labour%20Force%20Survey-orange)
![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)

Reproducible analysis of the **Iranian labor market** built from the raw micro-data
of the **Labour Force Survey (LFS)** of the **Statistical Center of Iran (SCI)**,
covering the Solar-Hijri years **1384–1402 (≈ 2005–2024)**.

The project reads the annual LFS micro-data files, harmonizes variable names and
education codes across survey vintages, applies the official survey weights, and
produces a consistent set of national, gender-disaggregated, and
education-disaggregated labor-market indicators.

> Produced as part of research-assistant work in labor / macroeconomics.

---

## Headline results

### National labor-market rates
Participation rate, employment rate, and unemployment rate for the population aged 15+.

![National rates](figures/IranLaborMarketRates.png)

### National headcounts
Working-age population, active labor force, employed, and unemployed.

![National headcounts](figures/IranLaborMarket.png)

### By gender
![Rates by gender](figures/workingAgeGenderPercent.png)

### By educational attainment (Master/PhD vs. rest)
![By education](figures/by_Master_PhD_percent.png)

Additional breakdowns — bachelor, diploma & associate, and below-diploma groups,
each in both **headcount** and **percentage** form — are available in
[`figures/`](figures/).

---

## Data

| | |
|---|---|
| **Source** | Statistical Center of Iran (SCI) — Labour Force Survey (LFS) annual micro-data |
| **Unit of observation** | Individual respondent |
| **Coverage** | Solar-Hijri 1384–1402 (≈ Gregorian 2005–2024) |
| **Geography** | National (a province identifier is derived from the household key for optional sub-national work) |
| **Weighting** | Annual individual weight (`IW_Yearly`) |

> **Note on raw data.** The raw LFS micro-data (Microsoft Access `.mdb` files) are
> **not redistributed** in this repository. They must be obtained directly from the
> Statistical Center of Iran. The analysis code expects the `.mdb` files at the
> paths configured at the top of the `.Rmd`.

> **Year 1393** is intentionally excluded from the time series; the line charts
> therefore connect 1392 directly to 1394.

---

## Methodology

### Population and labor-force aggregates
All indicators are restricted to the **working-age population (age ≥ 15)** and are
computed as weighted sums using `IW_Yearly`. They are built from the survey's
**activity-status** variable:

| Activity status | Meaning |
|:---:|---|
| `1` | Employed |
| `2` | Unemployed |
| `3` | Economically inactive |

From these, four weighted headcounts are produced for every cut of the data:

- **Working-age population** — status ∈ {1, 2, 3}
- **Active / labor force** — status ∈ {1, 2}
- **Employed** — status = 1
- **Unemployed** — status = 2

The percentage panels report the corresponding **participation rate**,
**employment rate**, and **unemployment rate**.

### Educational attainment
The education variable (`F2_D17`) uses different code books across survey vintages
(single-digit legacy codes and two-digit modern codes). Both schemes are mapped to
four mutually exclusive groups:

| Group | Education codes |
|---|---|
| Below diploma | 1, 2, 3, 11, 21, 31 |
| Diploma & associate | 4, 41, 5, 51 |
| Bachelor | 6, 52 |
| Master & PhD | 7, 8, 53, 61 |

### Pipeline
1. Connect to each annual `.mdb` file via ODBC and load the `LFS_RawData` table.
2. Standardize the household/person key (`pkey`) and derive `state_id`.
3. Harmonize variable names (`age`, `gender`, `Education`, `IW_Yearly`) across years.
4. Compute weighted aggregates and rates — overall, by gender, and by education.
5. Reshape to long format and plot each indicator with `ggplot2`; export to `figures/`.

---

## Repository structure

```
.
├── iran_labor_market_analysis.Rmd   # End-to-end analysis (data load → figures)
├── styles.css                       # Styling for the rendered HTML report
├── figures/                         # All exported charts (PNG, 300 dpi)
├── README.md
├── LICENSE
└── .gitignore
```

---

## Reproducing the analysis

**Requirements**

- R (≥ 4.0) and the following packages:
  `RODBC`, `dplyr`, `tidyr`, `ggplot2`, `stringr`, `gridExtra`, `scales`
- The **Microsoft Access Database Engine** ODBC driver
  (architecture — 32/64-bit — must match your R installation).
- The SCI LFS `.mdb` files, with paths set at the top of the `.Rmd`.

**Run**

```r
# from the project root
install.packages(c("RODBC", "dplyr", "tidyr", "ggplot2", "stringr", "gridExtra", "scales"))
rmarkdown::render("iran_labor_market_analysis.Rmd")
```

Knitting regenerates every figure in `figures/` and produces an HTML report with a
floating table of contents and folded code.

---

## Author

**Mohsen Khalili Dermani**

## License

Released under the [MIT License](LICENSE). The license covers the analysis code and
figures in this repository, **not** the underlying SCI micro-data.

<p align="center"><img src="assets/banner-en.svg" alt="SynthData — Sales &amp; Marketing Intelligence" width="100%" /></p>
<p align="center"><a href="README.md">Español</a> · <a href="README.en.md">English</a></p>
<p align="center"><img src="assets/python.svg" alt="Python" height="28" /> <img src="assets/pandas.svg" alt="Pandas" height="28" /> <img src="assets/numpy.svg" alt="NumPy" height="28" /> <img src="assets/matplotlib.svg" alt="Matplotlib" height="28" /> <img src="assets/seaborn.svg" alt="Seaborn" height="28" /> <img src="assets/plotly.svg" alt="Plotly" height="28" /> <img src="assets/jupyter.svg" alt="Jupyter" height="28" /></p>

# SynthData | Sales & Marketing Intelligence

**Python Data Analytics** capstone project · Talento Tech · Cohort 26216 · December 2026.

An end-to-end commercial analytics project, from data auditing and cleaning to statistical interpretation and interactive visualization. It identifies high-performing products and periods, explores the association between marketing and sales, and evaluates data quality.

**[Analysis notebook](proyecto_final_synthdata.ipynb) · [HTML dashboard](outputs/dashboard.html) · [Executive presentation](docs/presentacion_final.pdf) · [Executive report](docs/informe_ejecutivo.md)**

## Key results

| Metric | Result |
|---|---:|
| 2024 revenue (monetary units) | **1,467,093.52** |
| Valid transactions | **2,998** |
| Units sold | **19,495** |
| Average revenue per transaction | 489.36 |
| High-performing products (P75) | 8 of 30 |
| Recorded campaigns | 90 |
| Customer records | 567 |
| Sales records retained | 98.78% |

### Business findings

- **Home appliances** leads category revenue: 505,299.63 monetary units (34.44% of total).
- **Table lamp** is the top product: 82,276.38 monetary units.
- **May** has the highest monthly revenue (143,727.25), and **June** the lowest (108,480.17). Revenue decreased by 24.52% between these months; a single year cannot establish recurring seasonality.
- The Pearson correlation between advertising cost and annual product revenue is **0.242**: a weak positive association, not evidence of causation.

## Interactive dashboard

<p align="center"><img src="outputs/dashboard_preview.png" alt="SynthData dashboard preview" width="100%" /></p>

The Plotly dashboard combines monthly revenue, product rankings, advertising cost by channel, and a price-versus-quantity scatter plot. It offers 20 category and period combinations (full year and quarters).

Download [dashboard.html](outputs/dashboard.html) and open it in a browser. GitHub's file viewer does not run interactive HTML. A public demo has not yet been deployed.

## Methodology

| Stage | Activities |
|---|---|
| 1. Preparation | Data loading, Python structures, initial exploration and audit. |
| 2. Cleaning and integration | Format normalization, deduplication, exceptions, revenue calculation, aggregation and joins. |
| 3. Analysis | Descriptive statistics, EDA, correlations and consolidation. |
| 4. Visualization | Matplotlib, Seaborn, Plotly and reporting. |

### Data quality and validation

The original three CSV files were preserved and their MD5 checksums checked. Of the 3,035 initial sales rows, 35 exact duplicates and two incomplete transactions were excluded without imputing prices or quantities. The remaining 2,998 valid transactions were used to calculate revenue.

Data is aggregated by product and, where appropriate, by month before joining. Join cardinality and preservation of totals are checked. Monthly campaign cost is grouped by campaign start date, not actual expenditure. Execution was validated locally and in Google Colab.

[Quality audit](outputs/auditoria_calidad.csv) · [Descriptive statistics](outputs/estadisticas.csv) · [Product summary](outputs/consolidado_producto.csv) · [Monthly summary](outputs/consolidado_mensual.csv)

## Visualizations

| Exploratory analysis | Correlations |
|---|---|
| ![EDA](outputs/eda.png) | ![Correlations](outputs/correlaciones.png) |
| **Matplotlib sales charts** | **Seaborn sales charts** |
| ![Matplotlib](outputs/matplotlib_ventas.png) | ![Seaborn](outputs/seaborn_ventas.png) |

## Reproducibility

The notebook retains code, aggregate results and charts. Running it from scratch requires the three original course CSV files, obtained through authorized access; **they are not distributed in this repository**.

In Git Bash (Windows):

```bash
git clone https://github.com/Nat-magui/synthdata-sales-marketing-analytics.git
cd synthdata-sales-marketing-analytics
python -m venv .venv
source .venv/Scripts/activate
python -m pip install -r requirements.txt
mkdir -p data/raw
```

Place `ventas.csv`, `marketing.csv` and `clientes.csv` in `data/raw/`, then run:

```bash
jupyter notebook proyecto_final_synthdata.ipynb
```

In Google Colab, upload the notebook and three CSV files to the runtime, or mount Drive and set `BASE`. Run all cells in order. Results are exported to `outputs/`.

## Repository structure

```text
.
├── assets/                         # Local banners and badges
├── docs/
│   ├── informe_ejecutivo.md
│   └── presentacion_final.pdf
├── outputs/                        # Selected charts and results
│   ├── dashboard.html
│   ├── dashboard_preview.png
│   └── ...
├── proyecto_final_synthdata.ipynb
├── requirements.txt
├── .gitignore
├── README.md
└── README.en.md
```

## Limitations and next steps

- The CSV files are educational practice datasets. Currency and advertising cost scale are undocumented; actual ROI and ROAS are not calculated.
- Sales have no customer key, so customer demographics are analyzed separately. Sales are not attributed to specific campaigns.
- Eight campaigns end in 2025, outside the 2024 sales coverage.
- Record currency, operating costs and customer/campaign identifiers; extend the analysis period and enforce data quality checks at ingestion.

**Privacy:** original CSV files and individual-record exports are excluded from Git. The dashboard embeds transaction-level price and quantity pairs; derived visualizations and aggregate data also require permission review before public release. The full academic version is kept separately.

## Author

**Magalí Aldana Suárez** · [GitHub @Nat-magui](https://github.com/Nat-magui)

Talento Tech capstone project focused on data analytics, information quality and business communication. Notebook, report and presentation are written in Spanish.

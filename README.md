# Adaptive Neuro-Fuzzy Ranking Under Temporal Drift

Code, data, and result files for the article **"Adaptive Neuro-Fuzzy Ranking Under Temporal Drift: A Controlled Comparison of Model Updating and Genetic Optimization with Cross-Country Evidence"**.

The study asks a narrow question: once an adaptive neuro-fuzzy inference system (ANFIS) is refit at every period, when is genetic algorithm (GA) optimization of its membership functions worth the extra cost, and when is it not? It does not claim that the GA is better in general.

## What is compared

Seven models are evaluated under the same rolling-origin protocol (warm-up of 3 periods, training window of 5 periods, one-step-ahead test):

| Model | Update rule |
|---|---|
| SAW | fixed weights, no learning |
| WP (weighted product) | fixed weights, no learning |
| Ridge-Linear | refit every period |
| ANFIS-standard | trained once on the warm-up |
| Adaptive ANFIS | refit every period, no GA |
| GA-ANFIS-static | GA once on the warm-up, then frozen |
| Adaptive GA-ANFIS | ridge refit every period, GA re-run when a Page-Hinkley detector alarms |

A naive Persistence baseline is added for the real-data study.

Evidence comes from (1) a synthetic benchmark with four scenarios (stationary, gradual drift, sudden shift, nonlinear), 10 replicates each, and (2) a panel of 140 countries, 2000 to 2022, built from World Bank World Development Indicators (WDI). The WDI and ablation studies are exploratory.

## Repository layout

| Path | Content |
|---|---|
| `src/` | model, GA, drift detector, engine, metrics, statistics, table builders, WDI fetcher |
| `data/` | `wdi_panel.csv`, `wdi_panel_datacard.json`, `TEMPLATE_data_nyata.csv` (input template) |
| `results/` | raw outputs of the runs reported in the article |
| `article_tables/` | tables built from `results/` only |
| `scripts/` | figure scripts |
| `tests/` | automated tests (no future leakage, determinism, statistics, WDI panel) |
| `*.bat` | Windows shortcuts |

## Requirements

Python 3.10 or newer. The reported runs used Python 3.11.9, NumPy 2.4.6, pandas 3.1.2, and SciPy 1.17.1 on Windows 10.

```
python -m venv .venv
.venv\Scripts\activate          # Linux/macOS: source .venv/bin/activate
pip install -r requirements.txt
python -m unittest tests.test_core
```

## Reproducing the article

Synthetic study (preset `research`: 300 alternatives, 20 periods, 10 replicates, population 30, 40 generations, policy `detector`, fitness `manuscript`):

```
python -m src.cli --preset research --out results/research_run
python -m src.tables --results results/research_run --out article_tables/research_run
```

Ablation of update policy and fitness variant:

```
python -m src.ablation --out results/ablation --reps 10 --entities 200 --periods 12
```

WDI study (retrieved from the World Bank API v2; the file in `data/` is the exact panel used in the article):

```
python -m src.wdi_fetch --start 2000 --end 2022 --out data/wdi_panel.csv
python -m src.real_cli --csv data/wdi_panel.csv --out results/real_wdi --cost-cols c3 --shift-time 2019
```

WDI design: entities are countries (aggregates removed); criteria are log GDP per capita PPP, life expectancy, unemployment (cost criterion), trade as percent of GDP, and internet users; the target is the next-year GDP per capita growth, converted to a within-year percentile rank.

Seeds are fixed (`20260919 + 1000 * scenario + replicate`). Timing columns depend on the machine; other values should match up to numerical-library differences in the last digits.

## Your own data

Use the layout in `data/TEMPLATE_data_nyata.csv`: `entity_id,time,c1,c2,c3,c4,c5,target_score`, exactly five criteria. The target must not be computed from the five criteria, and the target of period t may only become known after period t.

## Citation

Please cite the article and this repository. Machine-readable metadata is in `CITATION.cff`. The article reference will be added when it is published.

## License

[ISI: pilih lisensi, misalnya MIT untuk kode dan CC BY 4.0 untuk data dan hasil]

## Contact

Riadi Marta Dinata, Department of Informatics Engineering, Institut Sains dan Teknologi Nasional (ISTN), Jakarta, Indonesia.

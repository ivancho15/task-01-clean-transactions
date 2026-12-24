# Task 01: Clean Transaction Records

Data cleaning and validation workflow for the simulated retail profitability internship project (**Swynex Technologies — Data Analyst Internship, Curriculum V2 / Task 01**). The pipeline processes `retail-sales-raw.csv` (525 records, 8 fields) without modifying the raw input, reconciles every row, isolates anomalies into a quality log, and verifies behavior across three validation scenarios.

## Repository Structure

```text
task-01-clean-transactions/
├── data/
│   ├── raw/
│   │   ├── retail-sales-raw.csv
│   │   ├── data-dictionary.csv
│   │   └── validation-template.csv
│   └── processed/
│       ├── retail-sales-clean.csv
│       └── quality-log.csv
├── notebooks/
│   └── 01_clean_transactions.ipynb
└── README.md
````
## Tools Used

  * **Google Colab:** Primary environment used to author, execute, and document the notebook (01_clean_transactions.ipynb), including optional ipywidgets / google.colab.files download helpers on export.

  * **Python 3:** Core scripting language for deterministic cleaning, assertions, and reconciliation.

  * **pandas & NumPy:** Tabular loading, exact duplicate detection, string trimming, strict %Y-%m-%d date parsing, quarantine masking, and vectorized revenue calculation.

  * **Google Drive & Git/GitHub:* Project storage during Colab execution and version-controlled distribution for local reproduction.

## Cleaning Rules & Reconciliation

In the latest notebook run on ```retail-sales-raw.csv```, all 525 input rows reconcile without loss:   
Aquí tienes la tabla en formato Markdown lista para pegar:

| Metric | Count / Rule | Notes |
| --- | --- | --- |
| Input rows | 525 | Read-only source (`retail-sales-raw.csv`) |
| Exact duplicates removed | 25 | First occurrence retained; tagged `exact_duplicate` |
| Quarantined rows | 17 | Invalid dates (`%Y-%m-%d`) and/or missing `unit_price` |
| Accepted clean rows | 483 | `line_total = quantity * unit_price` when `returned == 0`; `0.0` when `returned == 1`

|

## Assumptions & Limitations

* **Schema & returns encoding:** Expected columns are `order_id`, `date`, `region`, `category`, `quantity`, `unit_price`, `unit_cost`, and `returned`, with `returned == 1` treated as a return (`line_total = 0.0`) and `0` as non-returned
* **Date format:** Dates are parsed strictly with `format="%Y-%m-%d"` and `errors="coerce"`; non-matching or impossible calendar dates (e.g., `2026-02-30`) are quarantined
* **Quarantine scope:** Rows with invalid dates or missing `unit_price` are routed to quarantine rather than imputed or dropped silently
* **Synthetic data only:** Inputs are fictional practice files; no credentials, PII, or production systems are used



## Execution Steps

1. **Clone or open the workspace**
* Clone the repository and place `retail-sales-raw.csv`, `data-dictionary.csv`, and `validation-template.csv` under `data/raw/` (if not already present)


2. **Select the environment setup cell (Step 1)**
* **Google Colab:** Run the Drive mount cell pointing to `task-01-clean-transactions` and set `os.chdir(PROJECT_DIR)`
* **Local machine:** Skip Drive mounting and run the local workspace cell so `Path.cwd()` resolves to the repository root (`data/raw/` present)


3. **Run Steps 2–6 (Inspect, deduplicate, clean, quarantine, reconcile)**
* Execute the cells to inspect nulls and `order_id` repeats, drop exact duplicates (keeping the first copy), trim `order_id`/`region`/`category`, parse dates strictly, quarantine invalid dates or missing `unit_price`, compute `line_total`, and assert full reconciliation


4. **Run Step 7 (Export deliverables)**
* Generates `data/processed/retail-sales-clean.csv` and `data/processed/quality-log.csv`; if running inside Colab, you can comment out the lines indicated for direct download.


5. **Run Step 8 (Validations)**
* Executes **TC-01** (normal 525-row reconciliation and return rule), **TC-02** (empty DataFrame and missing `unit_price` `ValueError`), and **TC-03** (synthetic invalid date, missing price, exact duplicate, and returned row). Record the observed results directly in `validation-template.csv`





```

```

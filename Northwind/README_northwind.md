# 🗃️ northwind-data-analysis

🇮🇹 [Italiano](#italiano) | 🇬🇧 [English](#english)

---

<a name="italiano"></a>
## 🇮🇹 Italiano

Progetto di studio realizzato per consolidare competenze in SQL, Python e Machine Learning — parte di un percorso di formazione come Data Analyst.

Analisi end-to-end sul dataset **Northwind** (database classico di un'azienda di distribuzione alimentare), con pipeline completa che parte dall'interrogazione SQL del database fino alla modellazione predittiva in Python e alla replica visuale in Dataiku DSS.

---

### 📁 Struttura del progetto

```
northwind-data-analysis/
│
├── raw_dataset/                    # Dataset originale Northwind (PostgreSQL dump)
│
├── cleaned_dataset/
│   └── northwind_clean.csv         # Dataset pulito, output della fase di cleaning
│
├── cleaning_dataset/
│   └── cleaning_northwind.ipynb    # Notebook di pulizia dati
│
├── eda_regressione/
│   └── eda_regressione_northwind.ipynb   # EDA + Regressione Lineare
│
├── dataiku_flow/
│   ├── northwind_dataiku.zip       # Export del progetto Dataiku DSS
│   └── README.md                   # Questo file
│
└── README.md
```

---

### 🔧 Stack tecnologico

| Strumento | Utilizzo |
|---|---|
| **PostgreSQL** (Docker) | Query SQL e interrogazione del database |
| **Python 3** | Pulizia dati, EDA, modellazione |
| **pandas** | Manipolazione e trasformazione dati |
| **matplotlib / seaborn** | Visualizzazioni statistiche |
| **scikit-learn** | Regressione lineare, split, metriche |
| **Dataiku DSS** | Replica visuale del flow di modellazione |
| **Jupyter Notebook** | Ambiente di sviluppo principale |

---

### 🗄️ Modulo 1 — SQL + Data Cleaning

**Obiettivo:** interrogare il database Northwind in PostgreSQL, estrarre i dati e produrre un dataset pulito e pronto per l'analisi.

#### SQL (PostgreSQL)

Query scritte su PostgreSQL a difficoltà crescente:
- Aggregazioni per categoria, prodotto e cliente
- JOIN multi-tabella tra ordini, prodotti, clienti e dipendenti
- Analisi temporale delle vendite e calcolo di metriche di business
- Subquery e window functions

#### Data Cleaning (Python / pandas)

Il notebook `cleaning_northwind.ipynb` copre:
- Merge di più tabelle del database Northwind in un unico dataset analitico (2155 righe × 29 colonne)
- Gestione valori mancanti sulle colonne `shipped_date` e `giorni_spedizione`
- Creazione di feature derivate:
  - `fatturato = unit_price_venduto × quantity × (1 - discount)`
  - `giorni_spedizione = shipped_date - order_date`
  - `in_ritardo = giorni_spedizione > required_date - order_date`
- Estrazione di variabili temporali: `anno`, `mese`, `trimestre`, `giorno_settimana`
- Esportazione del dataset pulito come `northwind_clean.csv`

**Nota metodologica:** il codice distingue esplicitamente tra operazioni *diagnostiche* (identificazione anomalie) e *correttive* (modifica del DataFrame).

---

### 📊 Modulo 2 — EDA + Regressione Lineare

**Obiettivo:** esplorare il dataset pulito in modo sistematico e costruire un modello predittivo per il fatturato.

#### Analisi Esplorativa (EDA)

Il notebook `eda_regressione_northwind.ipynb` include:

- Statistiche descrittive per variabili numeriche e categoriche
- Distribuzione del fatturato — skewness ~7, kurtosis elevata → motivazione per la trasformazione logaritmica
- Analisi temporale: fatturato mensile, trimestrale e per giorno della settimana
- Top 15 prodotti e fatturato per categoria
- Analisi dei ritardi di spedizione per categoria
- Matrice di correlazione tra variabili numeriche
- Analisi geografica: fatturato per paese e città, fatturato medio per ordine per paese
- Analisi per cliente: fatturato totale, numero ordini, sconto medio, identificazione outlier con metodo IQR

#### Regressione Lineare (sklearn)

- **Target:** `log1p(fatturato)` — trasformazione motivata da skewness ~7
- **Feature:** `unit_price_venduto`, `quantity`, `discount`, `freight`, `units_in_stock`, `giorni_spedizione`, `in_ritardo`, `category_name` (one-hot encoded, `drop_first=True`), `anno`, `trimestre`
- **Split:** 80/20, `random_state=42`
- **Risultati:** R² train = 0.714 — R² test = 0.727
- **Grafici diagnostici:** Predicted vs Actual, Residui vs Predetti, distribuzione residui, coefficienti del modello
- **Limite documentato:** eteroschedasticità residua — il modello lineare non cattura la non-linearità delle relazioni tra le feature di contesto e il fatturato

---

### 🔵 Modulo 2 (Parte 3) — Replica in Dataiku DSS

**Obiettivo:** replicare la pipeline Python in Dataiku DSS per confrontare il controllo programmatico offerto da sklearn con la velocità e la visualizzazione di uno strumento enterprise.

#### Flow costruito

```
northwind_clean (upload)
       │
       ▼
   [Prepare recipe — feature engineering]
northwind_clean_prepared
       │
       ▼
   [AutoML Lab — Predict log_fatturato]
       │
       ▼
northwind_clean_prepared_scored
       │
       ▼
   [Prepare recipe — ritrasformazione in €]
northwind_clean_prepared_scored_prepared
```

#### Prepare Recipe

- Eliminazione colonne non utili al modello
- One-hot encoding di `category_name` e `ship_country`
- Creazione colonna `fatturato_log` con `log(1 + fatturato)`
- Rimozione righe con NaN su `giorni_spedizione`

#### AutoML Lab — confronto modelli

| Modello | R² | Note |
|---|---|---|
| Ridge (L2) | 0.724 | Coerente con Python ✅ |
| Random Forest | 0.987 | Leakage indiretto ⚠️ |
| Gradient Boosted Trees | 0.997 | Leakage indiretto ⚠️ |

**Osservazione critica documentata:** GBT e Random Forest raggiungono R² ≈ 0.99 perché il target `fatturato` è una funzione matematica quasi-diretta di `unit_price_venduto × quantity × (1 - discount)`, feature presenti nel dataset. Questo costituisce un caso di leakage indiretto, riconosciuto e documentato. Per verificare la capacità predittiva reale del modello, è stato condotto un secondo esperimento rimuovendo `unit_price_venduto` e `quantity`, ottenendo R² = 0.437 con GBT — risultato più realistico data la difficoltà del problema.

#### Output finale

Le predizioni del modello sono state ritrasformate dalla scala logaritmica in € tramite `exp(prediction) - 1`, producendo le colonne `fatturato_reale` e `fatturato_predetto` direttamente confrontabili.

---

### ▶️ Come riprodurre il progetto

#### Prerequisiti

- Docker installato e in esecuzione
- Python 3.9+ con le librerie: `pandas`, `numpy`, `matplotlib`, `seaborn`, `scikit-learn`, `sqlalchemy`, `psycopg2`
- Jupyter Notebook
- Dataiku DSS (opzionale, per la Parte 3)

#### Setup PostgreSQL

```bash
docker run --name its_postgresql -e POSTGRES_PASSWORD=postgres -p 5432:5432 -d postgres
```

#### Esecuzione

1. Clona la repository
2. Esegui prima il notebook `cleaning_dataset/cleaning_northwind.ipynb`
3. Il file `northwind_clean.csv` viene salvato in `cleaned_dataset/`
4. Esegui poi `eda_regressione/eda_regressione_northwind.ipynb`
5. (Opzionale) Importa `dataiku_flow/northwind_dataiku.zip` in Dataiku DSS per esplorare il flow visuale

---

### 📝 Note metodologiche

- La distinzione tra **codice diagnostico** e **codice correttivo** è mantenuta esplicita in tutti i notebook
- Le convenzioni di output in Jupyter: `display()` per DataFrame, `print()` per scalari, `.info()` chiamato direttamente
- La trasformazione `log1p(fatturato)` è motivata da skewness ~7 misurata nell'EDA — non applicata meccanicamente
- Il leakage indiretto nei modelli ad albero è stato identificato, documentato e verificato sperimentalmente con un secondo addestramento

---

### 👤 Autore

Lisa Bandinelli, in formazione come Data Analyst — percorso di studio su SQL, Python, Machine Learning e strumenti enterprise come Dataiku e n8n.

---
---

<a name="english"></a>
## 🇬🇧 English

A study project built to consolidate skills in SQL, Python, and Machine Learning — part of an ongoing training path as a Data Analyst.

End-to-end analysis on the **Northwind** dataset (a classic database representing a food distribution company), covering a full pipeline from SQL database querying to predictive modelling in Python and visual replication in Dataiku DSS.

---

### 📁 Project Structure

```
northwind-data-analysis/
│
├── raw_dataset/                    # Original Northwind dataset (PostgreSQL dump)
│
├── cleaned_dataset/
│   └── northwind_clean.csv         # Cleaned dataset, output of the cleaning phase
│
├── cleaning_dataset/
│   └── cleaning_northwind.ipynb    # Data cleaning notebook
│
├── eda_regressione/
│   └── eda_regressione_northwind.ipynb   # EDA + Linear Regression
│
├── dataiku_flow/
│   ├── northwind_dataiku.zip       # Dataiku DSS project export
│   └── README.md                   # This file
│
└── README.md
```

---

### 🔧 Tech Stack

| Tool | Usage |
|---|---|
| **PostgreSQL** (Docker) | SQL queries and database exploration |
| **Python 3** | Data cleaning, EDA, modelling |
| **pandas** | Data manipulation and transformation |
| **matplotlib / seaborn** | Statistical visualisations |
| **scikit-learn** | Linear regression, train/test split, metrics |
| **Dataiku DSS** | Visual replication of the modelling pipeline |
| **Jupyter Notebook** | Primary development environment |

---

### 🗄️ Module 1 — SQL + Data Cleaning

**Goal:** query the Northwind database in PostgreSQL, extract the data, and produce a clean, analysis-ready dataset.

#### SQL (PostgreSQL)

Queries written on PostgreSQL with increasing complexity:
- Aggregations by category, product, and customer
- Multi-table JOINs across orders, products, customers, and employees
- Time-series sales analysis and business metric calculations
- Subqueries and window functions

#### Data Cleaning (Python / pandas)

The `cleaning_northwind.ipynb` notebook covers:
- Merging multiple Northwind tables into a single analytical dataset (2155 rows × 29 columns)
- Handling missing values in `shipped_date` and `giorni_spedizione`
- Creating derived features:
  - `fatturato = unit_price_venduto × quantity × (1 - discount)`
  - `giorni_spedizione = shipped_date - order_date`
  - `in_ritardo = giorni_spedizione > required_date - order_date`
- Extracting time variables: `anno`, `mese`, `trimestre`, `giorno_settimana`
- Exporting the cleaned dataset as `northwind_clean.csv`

**Methodological note:** the code explicitly distinguishes between *diagnostic* operations (anomaly detection) and *corrective* operations (DataFrame modifications).

---

### 📊 Module 2 — EDA + Linear Regression

**Goal:** systematically explore the cleaned dataset and build a predictive model for revenue.

#### Exploratory Data Analysis (EDA)

The `eda_regressione_northwind.ipynb` notebook includes:

- Descriptive statistics for numerical and categorical variables
- Revenue distribution analysis — skewness ~7, high kurtosis → motivation for log transformation
- Time-series analysis: monthly, quarterly, and day-of-week revenue
- Top 15 products and revenue by category
- Shipping delay analysis by category
- Correlation matrix across numerical variables
- Geographic analysis: revenue by country and city, average revenue per order by country
- Customer analysis: total revenue, order count, average discount, outlier detection via IQR

#### Linear Regression (sklearn)

- **Target:** `log1p(fatturato)` — transformation motivated by skewness ~7
- **Features:** `unit_price_venduto`, `quantity`, `discount`, `freight`, `units_in_stock`, `giorni_spedizione`, `in_ritardo`, `category_name` (one-hot encoded, `drop_first=True`), `anno`, `trimestre`
- **Split:** 80/20, `random_state=42`
- **Results:** R² train = 0.714 — R² test = 0.727
- **Diagnostic plots:** Predicted vs Actual, Residuals vs Predicted, residual distribution, model coefficients
- **Documented limitation:** residual heteroscedasticity — the linear model does not capture the non-linearity between context features and revenue

---

### 🔵 Module 2 (Part 3) — Replication in Dataiku DSS

**Goal:** replicate the Python pipeline in Dataiku DSS to compare the programmatic control of sklearn with the speed and visualisation of an enterprise tool.

#### Built Flow

```
northwind_clean (upload)
       │
       ▼
   [Prepare recipe — feature engineering]
northwind_clean_prepared
       │
       ▼
   [AutoML Lab — Predict log_fatturato]
       │
       ▼
northwind_clean_prepared_scored
       │
       ▼
   [Prepare recipe — back-transformation to €]
northwind_clean_prepared_scored_prepared
```

#### AutoML Lab — Model Comparison

| Model | R² | Notes |
|---|---|---|
| Ridge (L2) | 0.724 | Consistent with Python ✅ |
| Random Forest | 0.987 | Indirect leakage ⚠️ |
| Gradient Boosted Trees | 0.997 | Indirect leakage ⚠️ |

**Documented critical observation:** GBT and Random Forest achieve R² ≈ 0.99 because the target `fatturato` is an almost direct mathematical function of `unit_price_venduto × quantity × (1 - discount)`, features already present in the dataset. This constitutes indirect data leakage, identified and documented. A second experiment removing `unit_price_venduto` and `quantity` yielded R² = 0.437 with GBT — a more realistic result given the difficulty of the problem.

#### Final Output

Model predictions were back-transformed from log scale to € using `exp(prediction) - 1`, producing the columns `fatturato_reale` and `fatturato_predetto` for direct comparison.

---

### ▶️ How to Reproduce

#### Prerequisites

- Docker installed and running
- Python 3.9+ with: `pandas`, `numpy`, `matplotlib`, `seaborn`, `scikit-learn`, `sqlalchemy`, `psycopg2`
- Jupyter Notebook
- Dataiku DSS (optional, for Part 3)

#### PostgreSQL Setup

```bash
docker run --name its_postgresql -e POSTGRES_PASSWORD=postgres -p 5432:5432 -d postgres
```

#### Steps

1. Clone the repository
2. Run `cleaning_dataset/cleaning_northwind.ipynb` first
3. `northwind_clean.csv` will be saved in `cleaned_dataset/`
4. Then run `eda_regressione/eda_regressione_northwind.ipynb`
5. (Optional) Import `dataiku_flow/northwind_dataiku.zip` into Dataiku DSS to explore the visual flow

---

### 📝 Methodological Notes

- The distinction between **diagnostic** and **corrective** code is kept explicit throughout all notebooks
- Jupyter output conventions: `display()` for DataFrames, `print()` for scalar values, `.info()` called directly
- The `log1p(fatturato)` transformation is motivated by skewness ~7 measured in the EDA — not applied mechanically
- Indirect leakage in tree-based models was identified, documented, and experimentally verified with a second training run

---

### 👤 Author

Lisa Bandinelli, aspiring Data Analyst — training path covering SQL, Python, Machine Learning, and enterprise tools such as Dataiku and n8n.
EOF

# Developer Skills & Jobs Market — Data Analytics Capstone

An end-to-end data analytics project analysing the **Stack Overflow Developer Survey** (11,500+ respondents across 135 countries) and real-world job postings data. Covers the full analytics pipeline from data collection through to visualisation and insight generation.

---

## Project Overview

This project answers a key question: **What skills, tools, and technologies are most in-demand for developers in today's job market?**

Data was collected from multiple sources — APIs, web scraping, survey datasets, and databases — then cleaned, analysed, and visualised to surface actionable insights about developer compensation, job satisfaction, technology trends, and career aspirations.

---

## Pipeline Overview

```
Data Collection  →  Data Wrangling  →  EDA  →  Visualisation  →  Insights
     M1/API             M2              M3           M4
```

---

## Modules

### Module 1 — Dataset Exploration
**File:** `M1ExploreDataSet-lab.ipynb`

- Loaded the Stack Overflow Developer Survey dataset (11,552 rows × 85 columns)
- Explored data types, structure, and distributions
- Key findings: mean developer age of 30.8 years, respondents from 135 countries

---

### Module 2 — Data Wrangling
**File:** `M2DataWrangling-lab.ipynb`

- Identified and removed **154 duplicate rows**
- Detected and imputed missing values across 85 columns
- Applied mode imputation for categorical fields (e.g. `WorkLoc`)
- Normalised compensation data — created `NormalizedAnnualCompensation` column to enable salary comparison across weekly, monthly, and yearly pay frequencies

---

### Module 3 — Exploratory Data Analysis
**File:** `M3ExploratoryDataAnalysis-lab.ipynb`

- Analysed distributions of key variables: age, salary, experience, education
- Investigated correlations between compensation, job satisfaction, and career satisfaction
- Identified top programming languages, databases, and frameworks by usage and desired learning

---

### Module 4 — Data Visualisation & Pivot Charts
**Files:** `M4DataVisualization-lab.ipynb`, `pivot-charts-v1.ipynb`

- Connected to a **SQLite database** (`m4_survey_data.sqlite`) for querying
- Built pivot tables and charts to explore:
  - Career Satisfaction vs Job Satisfaction (heatmap)
  - Open Source adoption across operating systems (grouped bar)
  - Career aspirations by employment status (stacked bar)
- Used `Matplotlib`, `Seaborn`, and `Pandas` for all visualisations

---

### Data Collection — Web Scraping
**File:** `Web-Scraping-Lab.ipynb`

- Scraped real-world technology job postings from the web using `BeautifulSoup`
- Extracted job titles, required skills, and location data
- Stored results for downstream analysis

---

### Data Collection — API
**File:** `Collecting_Jobs_data_Using_API-Questions.ipynb`

- Retrieved live job postings data via REST API calls
- Parsed JSON responses and loaded into a structured DataFrame
- Exported results to Excel (`job_postings.xlsx`) for analysis

---

### Popular Languages Analysis
**File:** `popular-languages.csv`

- Analysed the most popular and most desired programming languages from survey data
- Key finding: Python, JavaScript, and SQL dominate both current usage and desired learning

---

## Key Insights

| Finding | Detail |
|---|---|
| Top language (current use) | JavaScript |
| Top language (desired) | Python |
| Most common work location | Office (60%) |
| Average developer age | 30.8 years |
| Respondent countries | 135 |
| Survey size (after cleaning) | 11,398 rows |
| Strong correlation found | Job satisfaction ↔ Career satisfaction |

---

## Tech Stack

| Tool | Usage |
|---|---|
| Python | Core analysis language |
| Pandas | Data loading, wrangling, pivoting |
| NumPy | Numerical computations |
| Matplotlib & Seaborn | Visualisations and charts |
| SQLite3 | Database querying |
| BeautifulSoup | Web scraping |
| Requests | REST API data collection |
| Jupyter Notebook | Interactive development |
| Excel / CSV | Data storage and export |

---

## Project Structure

```
├── M1ExploreDataSet-lab.ipynb           # Dataset exploration
├── M2DataWrangling-lab.ipynb            # Cleaning & normalisation
├── M3ExploratoryDataAnalysis-lab.ipynb  # EDA & statistical analysis
├── M4DataVisualization-lab.ipynb        # Charts & visualisations
├── pivot-charts-v1.ipynb                # Pivot chart analysis
├── Web-Scraping-Lab.ipynb               # Job data via web scraping
├── Collecting_Jobs_data_Using_API.ipynb # Job data via API
├── popular-languages.csv                # Language popularity data
├── job_postings.xlsx                    # Collected job postings
└── m4_survey_data.sqlite                # SQLite survey database
```

---

## How to Run

```bash
# Install dependencies
pip install pandas numpy matplotlib seaborn requests beautifulsoup4 openpyxl

# Launch Jupyter
jupyter notebook

# Run notebooks in order:
# M1 → M2 → M3 → M4 → pivot-charts
```

---

## Academic Context

Completed as part of the **IBM Data Analyst Professional Certificate** (Coursera / IBM SkillsNetwork).  
Undertaken alongside a **Master of Artificial Intelligence** at RMIT University, 2025.

---

## Skills Demonstrated

`Data Wrangling` · `EDA` · `Data Visualisation` · `SQL` · `Web Scraping` · `REST APIs` · `Statistical Analysis` · `Python` · `Pandas` · `Seaborn` · `SQLite`

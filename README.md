# 🐼 Mastering Pandas: Zero to Hero & Real-World EDA Projects

<div align="center">

[![Python](https://img.shields.io/badge/Python-3.8%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Pandas](https://img.shields.io/badge/Pandas-2.0%2B-150458?style=for-the-badge&logo=pandas&logoColor=white)](https://pandas.pydata.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=for-the-badge&logo=jupyter&logoColor=white)](https://jupyter.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](https://opensource.org/licenses/MIT)

**A hands-on, comprehensive repository covering Python Pandas from foundational concepts to end-to-end Exploratory Data Analysis (EDA) on real-world datasets and interview preparation.**

[Features](#-key-features) • [Repository Structure](#-repository-structure) • [Curriculum](#-curriculum--notebooks) • [Datasets](#-datasets) • [Getting Started](#-getting-started) • [Contributing](#-contributing)

---

</div>

## 📌 Overview

Whether you are starting out in Data Science or preparing for Technical Interviews, this repository provides structured, well-commented Jupyter notebooks and real-world datasets designed to build practical data analysis, data wrangling, and visualization skills.

---

## ✨ Key Features

- 🧩 **Step-by-Step Learning Path**: Progressive tutorials from core basics to advanced multi-table transformations.
- 📊 **Real-World Case Studies**: Full EDA pipelines on E-Commerce (Blinkit), Healthcare (Hypertension), and Urban Mobility (NYC Taxi).
- 🧹 **Data Cleaning & Wrangling Mastery**: Practical handling of missing data, duplicates, datetimes, and complex string manipulations.
- ⚡ **Optimized Performance**: Vectorized operations, efficient filtering, grouping, and aggregations.
- 🎯 **Interview Ready**: Curated collection of commonly asked Pandas technical interview questions with explained solutions.

---

## 📂 Repository Structure

```text
pandas/
├── 📁 Core Tutorials
│   ├── 01_pandas_basics.ipynb          # Series, DataFrames, and basic inspection
│   ├── 02_dataframe_creation.ipynb     # Creation from dicts, lists, files & schemas
│   ├── 03_indexing_selecting.ipynb     # loc, iloc, boolean masking, and filtering
│   ├── 04_data_cleaning.ipynb          # Handling nulls, duplicates, and type casting
│   └── 05_groupby_merging.ipynb        # Aggregations, GroupBy, Merges, Joins, Concat
│
├── 📁 Real-World EDA Projects
│   ├── blinkit_sales_eda.ipynb         # Blinkit grocery sales, item visibility & outlet analysis
│   ├── 02_patient_hypertension_eda.ipynb # Healthcare patient risk & demographic analysis
│   └── 03_nyc_taxi_eda.ipynb           # NYC taxi trips, fare metrics, and mobility trends
│
├── 📁 Interview Preparation
│   └── 04_pandas_interview_qna.ipynb   # Top Pandas interview questions & answers
│
├── 📁 Datasets
│   ├── blinkit_data.csv                # Grocery sales & store attributes
│   ├── patient_data.csv                # Patient health metrics & hypertension records
│   └── yellow_tripdata_sample_2020-01.csv # Sample NYC yellow taxi trip records
│
├── LICENSE                             # MIT License
└── README.md                           # Repository Documentation
```

---

## 📚 Curriculum & Notebooks

### 1️⃣ Core Pandas Tutorials

| Notebook | Focus Areas | Key Functions / Methods |
| :--- | :--- | :--- |
| [01_pandas_basics.ipynb](./01_pandas_basics.ipynb) | Series & DataFrame architecture, basic attributes, data inspection | `pd.Series()`, `pd.DataFrame()`, `.head()`, `.info()`, `.describe()`, `.shape` |
| [02_dataframe_creation.ipynb](./02_dataframe_creation.ipynb) | Creating DataFrames from dictionaries, lists, JSON, CSVs, setting indices | `pd.read_csv()`, `pd.DataFrame.from_dict()`, `.set_index()`, `.reset_index()` |
| [03_indexing_selecting.ipynb](./03_indexing_selecting.ipynb) | Slicing, label vs positional indexing, multi-condition filtering | `.loc[]`, `.iloc[]`, `.query()`, `isin()`, boolean masks |
| [04_data_cleaning.ipynb](./04_data_cleaning.ipynb) | Missing value imputation, drop strategies, duplicate handling, type casting | `.isna()`, `.fillna()`, `.dropna()`, `.drop_duplicates()`, `.astype()`, `.str` |
| [05_groupby_merging.ipynb](./05_groupby_merging.ipynb) | Split-Apply-Combine, Multi-level aggregations, Joins & Merges | `.groupby()`, `.agg()`, `pd.merge()`, `pd.concat()`, `pd.pivot_table()` |

---

### 2️⃣ Real-World EDA Projects

#### 🛒 1. Blinkit Grocery Sales Analysis
- **Notebook**: [blinkit_sales_eda.ipynb](./blinkit_sales_eda.ipynb)
- **Dataset**: `blinkit_data.csv`
- **Key Highlights**:
  - Item visibility impact on sales performance.
  - Fat content distribution across product categories.
  - Outlet tier analysis, establishment year trends, and outlet size correlation with revenue.

#### 🏥 2. Patient Hypertension & Health Risk Analysis
- **Notebook**: [02_patient_hypertension_eda.ipynb](./02_patient_hypertension_eda.ipynb)
- **Dataset**: `patient_data.csv`
- **Key Highlights**:
  - Demographic distribution and hypertension risk factor correlation.
  - Blood pressure distribution, BMI categories, and risk stratification.

#### 🚖 3. NYC Yellow Taxi Trip Patterns
- **Notebook**: [03_nyc_taxi_eda.ipynb](./03_nyc_taxi_eda.ipynb)
- **Dataset**: `yellow_tripdata_sample_2020-01.csv`
- **Key Highlights**:
  - Trip duration, distance vs fare amount analysis.
  - Passenger count distributions, peak hour mobility trends, and tip percentage behaviors.

---

### 3️⃣ Technical Interview Preparation

- **Notebook**: [04_pandas_interview_qna.ipynb](./04_pandas_interview_qna.ipynb)
- Covers:
  - Difference between `.loc` vs `.iloc`
  - Memory optimization techniques with `category` dtypes and downcasting
  - Vectorization vs `.apply()` vs `.itertuples()` performance comparisons
  - Handling window functions (`.rolling()`, `.expanding()`, `.rank()`)
  - Common pitfalls and tricky edge cases

---

## 💾 Datasets

| Dataset File | Records / Size | Description |
| :--- | :--- | :--- |
| `blinkit_data.csv` | ~8.5k rows | Item attributes, sales figures, and outlet metrics for quick commerce |
| `patient_data.csv` | Healthcare sample | Patient demographics, vitals, cholesterol, and hypertension indicators |
| `yellow_tripdata_sample_2020-01.csv` | Mobility sample | Pick-up/drop-off timestamps, trip distances, fares, and payment types |

---

## 🚀 Getting Started

### Prerequisites

Ensure you have Python 3.8+ installed on your machine.

### Installation

1. **Clone the repository**:
   ```bash
   git clone https://github.com/preetamvr1595/pandas.git
   cd pandas
   ```

2. **Create and activate a virtual environment (optional but recommended)**:
   ```bash
   # Windows (PowerShell)
   python -m venv venv
   .\venv\Scripts\Activate.ps1

   # macOS / Linux
   python3 -m venv venv
   source venv/bin/activate
   ```

3. **Install required dependencies**:
   ```bash
   pip install pandas numpy matplotlib seaborn jupyterlab
   ```

4. **Launch Jupyter Lab / Notebook**:
   ```bash
   jupyter lab
   # or
   jupyter notebook
   ```

---

## 🛠️ Tech Stack & Tools

- **Core Library**: [Pandas](https://pandas.pydata.org/)
- **Numerical Computing**: [NumPy](https://numpy.org/)
- **Visualization**: [Matplotlib](https://matplotlib.org/) & [Seaborn](https://seaborn.pydata.org/)
- **Environment**: [Jupyter Notebooks](https://jupyter.org/) / JupyterLab

---

## 🤝 Contributing

Contributions, issues, and feature requests are welcome!
Feel free to check the [issues page](https://github.com/preetamvr1595/pandas/issues) or submit a pull request.

1. Fork the Project
2. Create your Feature Branch (`git checkout -b feature/AmazingFeature`)
3. Commit your Changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the Branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 📄 License

Distributed under the MIT License. See [LICENSE](./LICENSE) for more information.

---

<div align="center">
  ⭐ If you found this repository helpful, please consider giving it a star! ⭐
</div>
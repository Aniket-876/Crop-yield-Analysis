# 🌾 Crop Yield Analysis | Exploratory Data Analysis

<p align="center">
  <strong>Understanding agricultural productivity through data cleaning, statistical analysis, and visualization</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Pandas-Data%20Analysis-150458?style=for-the-badge&logo=pandas&logoColor=white" alt="Pandas">
  <img src="https://img.shields.io/badge/NumPy-Numerical%20Computing-013243?style=for-the-badge&logo=numpy&logoColor=white" alt="NumPy">
  <img src="https://img.shields.io/badge/Matplotlib-Visualization-11557C?style=for-the-badge" alt="Matplotlib">
  <img src="https://img.shields.io/badge/Seaborn-Statistical%20Plots-4C72B0?style=for-the-badge" alt="Seaborn">
  <img src="https://img.shields.io/badge/Jupyter-Notebook-F37626?style=for-the-badge&logo=jupyter&logoColor=white" alt="Jupyter">
</p>

<p align="center">
  <a href="https://github.com/Aniket-876/Crop-predication-Analysis">Repository</a> ·
  <a href="https://github.com/Aniket-876/Crop-predication-Analysis/blob/main/EDA%20FINAL%20CROP%20PREDICTION%20ANALYSIS.ipynb">Open the Jupyter Notebook</a>
</p>

---

## 📌 Project Overview

Agricultural productivity is influenced by several interconnected factors, including crop type, geographical region, season, rainfall, cultivated area, fertilizer usage, and pesticide usage. Understanding how these factors relate to crop production and yield can help frame better questions for agricultural planning and decision-making.

This project applies **Exploratory Data Analysis (EDA)** to an agricultural crop-yield dataset. It follows a structured analytics workflow—from understanding and cleaning the data to investigating distributions, relationships, regional patterns, and seasonal variations through visualizations and pivot tables.

> **Project scope:** This repository is an EDA and agricultural data analysis project. It does not currently claim to contain a trained or deployed crop-yield prediction model. Building and evaluating such a model is listed under Future Enhancements.

## 🎯 Business Objectives

- Understand the structure and quality of the agricultural dataset.
- Study crop production and yield patterns across crops, states, and seasons.
- Examine how rainfall, cultivated area, fertilizer, and pesticide usage relate to agricultural outcomes.
- Detect missing values, duplicate records, invalid values, and potential outliers.
- Use statistical summaries, visualizations, and pivot tables to communicate useful findings.
- Prepare a cleaner analytical dataset that can support future agricultural analytics or machine-learning work.

## 🗂️ Dataset Overview

The dataset contains categorical and numerical information about agricultural production. The notebook and project documentation refer to the following fields:

| Feature | Description | Type |
|---|---|---|
| `Crop` | Crop name | Categorical |
| `Crop Year` | Year of cultivation/record | Numerical / time-related |
| `Season` | Agricultural season | Categorical |
| `State` | State associated with the record | Categorical |
| `Area` | Cultivated area | Numerical |
| `Production` | Crop production quantity | Numerical |
| `Annual Rainfall` | Annual rainfall measure | Numerical |
| `Fertilizer` | Fertilizer usage | Numerical |
| `Pesticide` | Pesticide usage | Numerical |
| `Yield` | Crop yield measure | Numerical |

**Data availability note:** The repository currently contains the analysis notebook and documentation files, but does not include a clearly identified raw dataset file. To make the project fully reproducible, add the dataset's source, access instructions, licence, and expected file path. Do not upload restricted or sensitive data.

## 🧰 Technology Stack

| Tool / Library | Purpose |
|---|---|
| Python | Main programming language |
| Pandas | Data loading, inspection, cleaning, grouping, and pivot tables |
| NumPy | Numerical operations |
| Matplotlib | Charts and statistical visualizations |
| Seaborn | Distribution plots, comparisons, and correlation heatmaps |
| Jupyter Notebook | Step-by-step analysis and documentation |

## 🔄 End-to-End Project Workflow

```mermaid
flowchart TD
    A[Define agricultural questions] --> B[Load crop-yield dataset]
    B --> C[Inspect rows, columns, data types and summary statistics]
    C --> D[Clean column names and categorical values]
    D --> E[Handle missing values and duplicates]
    E --> F[Check invalid values and treat outliers]
    F --> G[Univariate analysis]
    G --> H[Bivariate analysis]
    H --> I[Multivariate analysis]
    I --> J[Pivot-table analysis]
    J --> K[Summarize findings and limitations]
    K --> L[Identify future prediction opportunities]
```

## 🧹 Data Preparation & Cleaning

The documented workflow includes the following preparation steps:

1. **Initial inspection:** Review dataset shape, columns, data types, descriptive statistics, unique values, and missing-value counts.
2. **Column and text standardization:** Standardize column names and clean categorical text values for consistent analysis.
3. **Missing-value treatment:** Use median-based treatment for numerical fields and mode-based treatment for categorical fields, as described in the project documentation.
4. **Duplicate handling:** Identify and remove duplicate records to reduce repeated observations.
5. **Invalid-value checks:** Inspect logically invalid negative values in fields such as area, production, rainfall, fertilizer, pesticide, and yield.
6. **Outlier analysis:** Use boxplots and the Interquartile Range (IQR) method to identify extreme observations. The documented approach uses capping rather than automatically deleting such records.

The cleaning choices should be reviewed against the dataset's units and domain context. Extreme agricultural values may be genuine differences between crops or regions, so outlier treatment should not be applied blindly.

## 📊 Exploratory Analysis

### 1. Univariate Analysis

Understand individual variables and their distributions:

- Crop-wise record distribution.
- Season-wise and state-wise record distribution.
- Production distribution.
- Annual rainfall distribution.
- Yield distribution.

### 2. Bivariate Analysis

Explore relationships between two variables:

- Annual rainfall vs. yield.
- Cultivated area vs. production.
- Season vs. yield.
- Crop vs. yield.
- State vs. yield.
- Fertilizer usage vs. yield.

### 3. Multivariate Analysis

Study multiple dimensions together:

- Correlation heatmap for numerical variables.
- State, season, and yield comparisons.
- State-by-season average-yield heatmap.

### 4. Pivot-Table Analysis

Summarize agricultural performance by groups:

- State-wise average yield.
- Crop-wise average yield.
- Season-wise average yield.
- State vs. season average yield.

## 💡 Key Observations

The project documentation highlights these broad patterns from the exploratory analysis:

- Agricultural yield varies across crops, states, and seasons; a single overall average can hide important regional differences.
- Cultivated area and production should be analysed together, because a larger cultivated area can contribute to higher total production without necessarily implying higher yield per unit area.
- Rainfall is one relevant factor, but it does not explain crop productivity on its own.
- Fertilizer and pesticide relationships need to be interpreted alongside crop type, region, season, and other farming conditions.
- Pivot tables and comparative visualizations help identify where agricultural performance differs across regions and seasons.

These are exploratory observations, not evidence that any one factor causes a change in yield. Quantified findings should be added only when they can be reproduced from the notebook and the source dataset.

## ▶️ Run the Project Locally

### Prerequisites

- Python 3.x
- Jupyter Notebook
- The agricultural dataset used by the notebook

### 1. Clone the repository

```bash
git clone https://github.com/Aniket-876/Crop-predication-Analysis.git
cd Crop-predication-Analysis
```

### 2. Create and activate a virtual environment (recommended)

**Windows**

```bash
python -m venv .venv
.venv\Scripts\activate
```

**macOS / Linux**

```bash
python -m venv .venv
source .venv/bin/activate
```

### 3. Install the required libraries

```bash
python -m pip install --upgrade pip
pip install pandas numpy matplotlib seaborn jupyter
```

### 4. Add the dataset

Obtain the dataset from its original source, review its licence, and place it in your local project directory. Update the file path in the notebook's data-loading cell to match your local file location.

### 5. Launch Jupyter Notebook

```bash
jupyter notebook
```

Open **`EDA FINAL CROP PREDICTION ANALYSIS.ipynb`** and run the cells in order.

## 📁 Repository Structure

```text
Crop-predication-Analysis/
│
├── EDA FINAL CROP PREDICTION ANALYSIS.ipynb
├── README.md
└── README_Crop_Prediction_Analysis.md
```

The dataset is not currently listed among the repository files. Add a `data/` folder only when the data source and redistribution permissions are clear.

## ⚠️ Scope & Limitations

- This project focuses on descriptive and exploratory analysis.
- Relationships and correlations found during EDA do not establish causation.
- Results depend on dataset coverage, data quality, units, and the representativeness of the records.
- The dataset source and licence should be documented for reproducibility.
- A trained crop-yield prediction model, model evaluation, and deployment are not presented as completed outputs in this repository.

## 🚀 Future Enhancements

- Build regression models to estimate crop yield after validating the target definition and feature quality.
- Establish a reproducible train/test split and cross-validation strategy.
- Compare baseline and advanced models using MAE, RMSE, and R².
- Analyse feature importance and prediction errors across crops, states, and seasons.
- Add relevant soil, temperature, humidity, and irrigation variables where reliable data is available.
- Develop a Power BI dashboard or Streamlit application for interactive agricultural insights.
- Document the dataset source, data dictionary, and analysis results for reproducibility.

## 👨‍💻 Author

**Aniket Chaudhari**  
B.Tech – Computer Science and Engineering  

- GitHub: [Aniket-876](https://github.com/Aniket-876)
- Project: [Crop-predication-Analysis](https://github.com/Aniket-876/Crop-predication-Analysis)

---

<p align="center">
  <strong>Turning agricultural data into clearer insights through Python and exploratory analysis.</strong>
</p>

<p align="center">If you find this project useful, feel free to ⭐ the repository.</p>

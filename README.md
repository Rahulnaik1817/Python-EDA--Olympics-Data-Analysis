# Python-EDA--Olympics-Data-Analysis
# 🏅 Olympics Data Analysis

An exploratory data analysis (EDA) project on historical Olympic Games data — covering athletes, countries, sports, and medals from the modern Olympics.

## 📌 Overview

This project analyzes the `dataset_olympics.csv` dataset to uncover insights about athlete demographics, medal distribution, and trends across countries and sports. The workflow includes data cleaning, KPI extraction, and univariate, bivariate, and multivariate analysis.

## 🗂️ Dataset

The dataset (`dataset_olympics.csv`) contains **~70,000 rows** and **15 columns**, including:

- `ID`, `Name`, `Sex`, `Age`, `Height`, `Weight`
- `Team`, `NOC` (National Olympic Committee code)
- `Games`, `Year`, `Season`, `City`
- `Sport`, `Event`, `Medal`

> Note: The dataset file is not included in this repo due to size — add your own copy of `dataset_olympics.csv` to the project root before running the notebook. It's available on [Kaggle](https://www.kaggle.com/datasets/heesoo37/120-years-of-olympic-history-athletes-and-results).

## 🧹 Data Cleaning

- Filled missing `Medal` values with `'No Medal'`
- Filled missing `Age`, `Height`, `Weight` with their respective column medians
- Removed 383 duplicate rows
- Checked and reviewed data types
- Detected outliers in `Age`, `Height`, and `Weight` using boxplots

## 📊 Key Performance Indicators (KPIs)

- Total Athletes
- Total Countries
- Total Sports
- Total Events
- Total Gold / Silver / Bronze Medals
- Overall Medal Count

## 📈 Exploratory Data Analysis

### Univariate Analysis

**Age Distribution**

![Age Distribution](images/age_distribution.png)

**Gender Distribution**

![Gender Distribution](images/gender_distribution.png)

**Medal Distribution**

![Medal Distribution](images/medal_distribution.png)

### Outlier Detection

| Age | Height | Weight |
|---|---|---|
| ![Age Boxplot](images/age_boxplot.png) | ![Height Boxplot](images/height_boxplot.png) | ![Weight Boxplot](images/weight_boxplot.png) |

### Bivariate Analysis

**Country vs Medals (Top 50)**

![Country vs Medals](images/country_vs_medals.png)

**Gender vs Medals**

![Gender vs Medals](images/gender_vs_medals.png)

**Sports vs Medals (Top 20)**

![Sports vs Medals](images/sports_vs_medals.png)

### Multivariate Analysis

**Pairplot — Age, Height, Weight by Gender**

![Pairplot](images/pairplot.png)

**Correlation Heatmap**

![Correlation Heatmap](images/correlation_heatmap.png)

## 🔍 Key Observations

- The dataset originally had significant missing values in `Medal` (~60k), `Weight` (~17k), `Height` (~16k), and `Age` (~2.7k).
- `Age` and `Height` show low-end outliers; `Weight` shows high-end outliers.
- Medal distribution is fairly even across Gold, Silver, and Bronze.
- A small group of countries account for a disproportionately large share of total medals.
- Certain sports (e.g., Athletics, Swimming) contribute the most medals overall.

## 🛠️ Tech Stack

- **Python 3**
- **Pandas** & **NumPy** — data manipulation
- **Matplotlib** & **Seaborn** — static visualizations
- **Plotly** — interactive visualizations
- **Jupyter Notebook**

## 🚀 Getting Started

1. Clone the repository
   ```bash
   git clone https://github.com/<your-username>/olympics-data-analysis.git
   cd olympics-data-analysis
   ```

2. Create a virtual environment (optional but recommended)
   ```bash
   python -m venv venv
   source venv/bin/activate   # On Windows: venv\Scripts\activate
   ```

3. Install dependencies
   ```bash
   pip install -r requirements.txt
   ```

4. Add the dataset (`dataset_olympics.csv`) to the project root

5. Launch the notebook
   ```bash
   jupyter notebook Olympics_Data_Analysis.ipynb
   ```

## 📁 Project Structure

```
olympics-data-analysis/
├── Olympics_Data_Analysis.ipynb
├── dataset_olympics.csv
├── images/
│   ├── age_distribution.png
│   ├── gender_distribution.png
│   ├── medal_distribution.png
│   ├── age_boxplot.png
│   ├── height_boxplot.png
│   ├── weight_boxplot.png
│   ├── country_vs_medals.png
│   ├── gender_vs_medals.png
│   ├── sports_vs_medals.png
│   ├── pairplot.png
│   └── correlation_heatmap.png
├── requirements.txt
└── README.md
```

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

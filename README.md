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

<img width="868" height="471" alt="Image" src="https://github.com/user-attachments/assets/cfc4b34f-de86-4386-829b-f4f385d5bf39" />

**Gender Distribution**

<img width="558" height="548" alt="Image" src="https://github.com/user-attachments/assets/860ba26e-ee07-45fd-847d-f360e43bfda9" />

**Medal Distribution**

<img width="704" height="471" alt="Image" src="https://github.com/user-attachments/assets/294d00b2-8c84-486f-ac35-faadf4dfd12f" />


### Outlier Detection

| Age | Height | Weight |
|---|---|---|
|<img width="520" height="432" alt="Image" src="https://github.com/user-attachments/assets/1d592019-358a-456c-952d-60eee94a1045" />| <img width="520" height="432" alt="Image" src="https://github.com/user-attachments/assets/b8e9dc75-704a-43f2-b6bb-5cc72217020d" /> | <img width="520" height="432" alt="Image" src="https://github.com/user-attachments/assets/7d5fd674-839f-445e-a4e7-6599f1c84213" /> |

### Bivariate Analysis

**Country vs Medals (Top 50)**

<img width="2490" height="1489" alt="Image" src="https://github.com/user-attachments/assets/9b6c84f3-5265-4b12-8fbc-8ff2acc4ad46" />

**Gender vs Medals**

<img width="2490" height="1489" alt="Image" src="https://github.com/user-attachments/assets/002a52b6-a313-441a-b0c4-5aae24ab2f27" />

**Sports vs Medals (Top 20)**

<img width="2490" height="1489" alt="Image" src="https://github.com/user-attachments/assets/9b6c84f3-5265-4b12-8fbc-8ff2acc4ad46" />

### Multivariate Analysis

**Pairplot — Age, Height, Weight by Gender**

<img width="809" height="770" alt="Image" src="https://github.com/user-attachments/assets/ad10113a-adb3-4219-9b1e-71d8571d0831" />

**Correlation Heatmap**

<img width="625" height="537" alt="Image" src="https://github.com/user-attachments/assets/7e1c82f7-fd1b-40e5-9fca-807f7dcba972" />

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

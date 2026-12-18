# weather-data-eda
Exploratory data analysis of daily weather and air quality readings (ozone, solar radiation, wind, temperature) using Python, Pandas, and Seaborn. Covers data cleaning, missing value handling, outlier detection, and visualization.

![Python](https://img.shields.io/badge/Python-3.9%2B-blue)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)

## Project Overview

This project performs Exploratory Data Analysis (EDA) on a daily weather dataset covering May to September. It includes data cleaning, handling missing values, duplicate removal, outlier detection, statistical analysis, and data visualization.

## Objectives

- Understand the structure and quality of the dataset.
- Clean missing and duplicate values.
- Detect outliers using the IQR method.
- Analyse distributions using statistical methods.
- Visualize weather patterns and monthly records.

## Dataset

| Property | Details |
|---|---|
| File | weather_data.csv |
| Records | 161 rows (158 after duplicate removal) |
| Columns | 10 raw columns |
| Period | May to September 2025 |
| Variables | Ozone, Solar, Wind, Temp, Month, Day, Year, Weather |

## Project Workflow

1. **Data Loading:** Imported libraries and loaded the CSV dataset.
2. **Data Understanding:** Checked shape, data types, missing values, and descriptive statistics.
3. **Data Cleaning:**
   - Removed 3 duplicate rows.
   - Dropped unnecessary columns.
   - Renamed Solar.R to Solar.
   - Handled missing Solar values using mean imputation.
   - Corrected inconsistent month values.
   - Created a Date column using `pd.to_datetime()`.
4. **Outlier Detection:** Used the IQR method to identify outliers in Wind.
5. **Data Analysis:** Performed frequency analysis, variance, skewness, and statistical analysis.
6. **Visualization:** Created charts using Matplotlib and Seaborn.

## Key Findings

- Ozone is strongly right-skewed, with skewness approximately 1.26.
- Ozone contains the highest number of missing values (38).
- Three high-wind observations were identified and retained.
- Weather categories:
  - S: 59 records
  - C: 52 records
  - PS: 47 records
- Solar radiation is nearly symmetric, with skewness approximately -0.43.
- The Year column contains constant values.

## Tech Stack

- **Language:** Python
- **Libraries:** Pandas, NumPy, Matplotlib, Seaborn
- **Environment:** Jupyter Notebook

## Repository Structure

```text
weather-data-eda/
│
├── data/
│   └── weather_data.csv
├── images/
├── Weather_data_analysis.ipynb
├── requirements.txt
├── .gitignore
└── README.md
```

## How to Run

1. Clone the repository:

```bash
git clone https://github.com/YOUR-USERNAME/weather-data-eda.git
```

2. Navigate to the project folder:

```bash
cd weather-data-eda
```

3. Install dependencies:

```bash
pip install -r requirements.txt
```

4. Launch Jupyter Notebook:

```bash
jupyter notebook
```

5. Open `Weather_data_analysis.ipynb` and run all cells.

## Requirements

```text
pandas
numpy
matplotlib
seaborn
jupyter
```

## Limitations

- Small dataset with limited records.
- High percentage of missing Ozone values.
- Mean imputation may affect data distribution.
- Analysis is descriptive and does not establish causation.

## Future Improvements

- Perform correlation and multivariate analysis.
- Improve missing-value imputation.
- Analyse weather trends over time.
- Develop a predictive machine learning model.
- Create an interactive dashboard.

## Author

**Nikhil Pore**

- GitHub: [NIKHIL-6031](https://github.com/NIKHIL-6031)

---

If you found this project useful, feel free to give it a star!

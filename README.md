# World Bank Country Indicators – Exploratory Data Analysis (EDA)

## Project Overview
This project explores country-level economic, demographic, health, environmental, and technology indicators sourced from the World Bank. The notebook retrieves indicator data for a selected period, prepares a country-focused dataset, assesses missing values, and uses tables, charts, a choropleth map, and correlation analysis to investigate global development patterns.

## Objectives
- Retrieve selected indicators from the World Bank API for 2000–2024.
- Inspect the original country/year dataset and its data quality.
- Exclude regional and income-group aggregates to focus on countries.
- Assess missing values and apply the notebook's country-wise mean imputation approach where possible.
- Compare countries and explore changes over time.
- Visualize geographic differences in GDP per capita.
- Examine relationships among economic and social indicators.

## Project Files
| File | Description |
|---|---|
| `WorldBank.ipynb` | Notebook containing data retrieval, cleaning, analysis, and visualizations. |
| `world_bank_all_countries.csv` | Original downloaded dataset containing countries/entities and indicator observations. |
| `world_bank_countries_clean.csv` | Country-focused cleaned dataset included in this project archive. |

The notebook also writes a further cleaned output named `clean_Country_data.csv` during its workflow.

## Technologies and Libraries
- Python
- Jupyter Notebook
- Requests – World Bank API requests
- Pandas and NumPy – data preparation and analysis
- Matplotlib and Seaborn – static charts
- Plotly Express – interactive choropleth map
- World Bank Indicators API – data source

## Indicators Covered
The notebook's indicator selection includes measures such as:
- GDP and GDP per capita
- Population and population growth
- Poverty and unemployment
- Inflation
- Life expectancy
- Literacy and school enrollment
- Health expenditure
- Agriculture and forest area
- Electricity access and Internet use
- Imports and exports

Some indicators are removed from the later analysis workflow because of their coverage or suitability in the notebook; refer to the notebook's cleaning section for the exact treatment.

## Analysis Workflow
1. Retrieve World Bank indicator observations for the configured year range (2000–2024).
2. Load and inspect the original CSV, including dimensions, columns, data types, descriptive statistics, duplicates, and country/entity coverage.
3. Remove listed regional, income-group, and other aggregate entities to create a country-focused dataset.
4. Assess missing-value counts and percentages.
5. Exclude selected indicators (`Literacy`, `Poverty`, and `School_enrollment`) from the subsequent analysis.
6. Apply country-wise mean imputation to numeric indicators where historical observations are available, while excluding the country code from imputation.
7. Visualize missingness and explore GDP per capita, GDP trends, life expectancy, population, Internet use, trade, inflation, health expenditure, electricity access in India, and unemployment.
8. Review a correlation heatmap and interpret the findings with attention to data coverage and limitations.

## How to Run
1. Install Python 3 and Jupyter Notebook (or use JupyterLab/VS Code).
2. Open a terminal in this folder.
3. Install dependencies:
   ```bash
   pip install pandas numpy requests matplotlib seaborn plotly jupyter
   ```
4. Open `WorldBank.ipynb` and run the cells in order.
5. The notebook can retrieve data from the World Bank API. If using the included CSV files instead, ensure the filenames in the notebook match the files in this folder.

## Important File-Name Note
The notebook's country-only loading cell currently refers to `Modify_countries_only.csv`, but that exact filename is not present in the supplied archive. The archive includes `world_bank_countries_clean.csv` instead. Before running the notebook from the beginning, either change that CSV path in the notebook to `world_bank_countries_clean.csv` or regenerate the country-only file using the preceding cleaning cells. The notebook later saves `clean_Country_data.csv`.

## Interpretation and Limitations
- Different indicators have different country/year coverage, so charts may use different subsets of countries.
- Country-wise mean imputation can smooth historical variation and should be considered when interpreting results.
- GDP per capita is not the same as household income or a direct measure of living standards.
- Correlation does not establish causation.
- Rankings based on the latest available year may compare countries with different reporting coverage; check the year and units before drawing conclusions.

# PRCE-002: Snack Analysis
## Starbucks vs McDonald's Nutritional Analysis using PySpark

A data analysis project comparing the nutritional information of Starbucks and McDonald's food and beverages using Python, Pandas, PySpark and Matplotlib.

## Project Objective

The objective is to inspect, clean and analyze the supplied menu datasets, compare average nutritional values for food and beverages, identify low- and high-calorie menu items, and communicate the findings through charts and a written report.

> **Important:** The results describe the supplied datasets and the selected menu records. They do not establish that every item from one brand is healthier than every item from the other brand.

## Tools and Technologies

- Python 3.11
- PySpark 3.5.6
- Apache Spark (local execution)
- Pandas
- openpyxl (Excel input)
- Jupyter Notebook
- Matplotlib
- Java 17

## Repository Structure

```text
PRCE-002-Snack-Analysis/
├── README.md
├── requirements.txt
├── data/
│   ├── archive/                 # Original supplied Excel workbooks
│   │   ├── menu.xlsx
│   │   ├── starbucks-menu-nutrition-drinks.xlsx
│   │   ├── starbucks-menu-nutrition-food.xlsx
│   │   └── starbucks_drinkMenu_expanded.xlsx
│   ├── processed/               # CSV versions used by the Spark workflow
│   │   ├── mcdonalds.csv
│   │   ├── starbucks_drinks.csv
│   │   ├── starbucks_food.csv
│   │   └── starbucks_expanded.csv
│   ├── Notebook/
│   │   └── Snack_Analysis.ipynb
│   └── Reports/
│       ├── Snack_Analysis_Report.docx
│       ├── Snack_Analysis_Report.pdf
│       ├── Challenges_Faced_Report.docx
│       └── Challenges_Faced_Report.pdf
└── Output/
    ├── average_calorie_comparison.png
    ├── average_fat_comparison.png
    ├── average_fiber_comparison.png
    ├── average_protein_comparison.png
    ├── average_sodium_comparison.png
    └── average_sugar_comparison.png
```

## Datasets

The project contains four original Excel datasets and corresponding processed CSV files.

| Dataset | Records | Columns | Purpose |
|---|---:|---:|---|
| McDonald's menu (`menu.xlsx`) | 260 | 24 | Food and beverage records; beverage categories selected for comparison |
| Starbucks nutrition drinks | 177 | 7 | Additional drink inspection and data-quality review |
| Starbucks nutrition food | 113 | 6 | Starbucks food comparison |
| Starbucks expanded drinks | 242 | 18 | Main Starbucks beverage comparison, including preparation and detailed nutrition fields |

The supplied Excel files were originally expected through an assignment Google Drive link. Access was unavailable, so the datasets were requested from the trainer and received as ZIP files. The analysis uses those supplied files.

## Workflow and Methodology

1. **Read source workbooks:** Pandas and `openpyxl` read the Excel files.
2. **Prepare CSV data:** The notebook exports the workbooks as CSV files for Spark ingestion.
3. **Create Spark DataFrames:** PySpark loads the processed CSV files and inspects row counts, columns and schemas.
4. **Clean data:** Hyphen placeholders and blank nutritional values are converted to null values where applicable. Relevant nutritional columns are cast to numeric types.
5. **Analyze food:** Starbucks food records are compared with McDonald's non-beverage menu categories.
6. **Analyze beverages:** Starbucks expanded beverage records are compared with McDonald's records in the `Beverages`, `Coffee & Tea`, and `Smoothies & Shakes` categories.
7. **Compare nutrition metrics:** Average calories, fat, carbohydrates, fiber, protein, sugar and sodium are examined where available.
8. **Inspect individual items:** The notebook identifies low- and high-calorie menu entries.
9. **Visualize results:** Matplotlib creates six PNG comparison charts.
10. **Document findings:** The project includes a nutritional analysis report and a challenges-faced report in DOCX and PDF formats.

## Key Results

### Food comparison

| Nutritional metric | Starbucks average | McDonald's average |
|---|---:|---:|
| Calories (kcal) | 356.64 | 462.09 |
| Total fat (g) | 16.35 | 22.94 |
| Carbohydrates (g) | 41.49 | 43.36 |
| Dietary fiber (g) | 2.85 | 2.80 |
| Protein (g) | 11.47 | 20.78 |

**Food observations**
- Starbucks has lower average calories and total fat in the supplied food records.
- Starbucks has a slightly higher average dietary fiber value.
- McDonald's has a higher average protein value.
- Average carbohydrates are relatively close.

### Beverage comparison

| Nutritional metric | Starbucks average | McDonald's average |
|---|---:|---:|
| Calories (kcal) | 193.87 | 299.47 |
| Total fat (g) | 2.90 | 7.73 |
| Sugar (g) | 32.96 | 44.64 |
| Sodium (mg) | 6.36 | 128.43 |
| Protein (g) | 6.98 | 7.88 |

The notebook's McDonald's beverage comparison uses 150 records from the `Beverages`, `Coffee & Tea`, and `Smoothies & Shakes` categories. Starbucks uses 242 records from the expanded beverage dataset.

**Beverage observations**
- Starbucks has lower average calories, total fat, sugar and sodium in the supplied beverage records.
- McDonald's has a slightly higher average protein value.
- The sodium comparison should be interpreted cautiously because source coverage, serving sizes and nutritional conventions may differ.

## Visualizations

Six comparison charts are included in the `Output/` directory:

1. Average calorie comparison
2. Average total fat comparison
3. Average sugar comparison
4. Average protein comparison
5. Average dietary fiber comparison
6. Average sodium comparison

## Conclusion

Based on the selected nutritional indicators and averages recorded in this project, Starbucks has lower average calories and total fat in both food and beverage comparisons. Starbucks beverages also have lower average sugar and sodium in the supplied records. McDonald's has higher average protein in the food comparison and slightly higher average protein in the beverage comparison.

This is a dataset-level observation, not a universal health ranking of either brand. Product coverage, serving sizes, preparation options, missing values and individual dietary needs should be considered before drawing broader conclusions.

## Challenges and Solutions

| Challenge | Approach recorded in the project |
|---|---|
| Assignment Google Drive link did not provide access | Requested the datasets from the trainer and used the supplied ZIP files |
| Windows Python, Java and PySpark setup | Installed and tested Python, Java and PySpark in a dedicated environment |
| Limited C drive storage | Kept project tools and data on another drive |
| Excel input to Spark | Used Pandas and openpyxl to export CSV files, then loaded them into Spark |
| Missing or placeholder nutritional values | Converted hyphens and blanks to null rather than treating them as zero |
| Special characters in Spark column names | Used escaped/backtick column references where needed |
| Intermittent Spark display/worker connection errors | Used Pandas to display some small summary tables |
| Matplotlib unavailable initially | Installed Matplotlib in the project environment |
| Chart output verification | Saved and checked the six PNG chart files |

## Project Limitations

- The brands' datasets contain different numbers and selections of products.
- Serving sizes and preparation options are not fully standardized.
- Some nutritional values are missing in the supplied source data.
- Averages can hide differences between individual menu items.
- The sodium values are compared as represented in the supplied datasets and may use different coverage or source conventions.
- The findings apply only to the supplied records and selected nutritional indicators.

## Future Improvements

- Compare products using standardized serving sizes.
- Add more menu items and updated nutritional datasets.
- Include additional nutritional indicators where consistent data is available.
- Add interactive dashboards and product-level filters.
- Automate data validation and produce a reproducible end-to-end pipeline.

## How to Run the Project

### 1. Prerequisites

Install:
- Python 3.11
- Java 17
- Git (optional, for cloning)
- Jupyter Notebook

Java must be installed and configured so that Spark can find the Java runtime. On Windows, configure `JAVA_HOME` and add the Java `bin` directory to `PATH` if required.

### 2. Clone the repository

```bash
git clone https://github.com/<your-organization>/PRCE-002-Snack-Analysis.git
cd PRCE-002-Snack-Analysis
```

Replace `<your-organization>` with your GitHub organization or username.

### 3. Create and activate a virtual environment

Windows:

```bash
python -m venv .venv
.venv\Scripts\activate
```

macOS/Linux:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 4. Install dependencies

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### 5. Launch Jupyter from the repository root

```bash
jupyter notebook
```

Open:

```text
data/Notebook/Snack_Analysis.ipynb
```

Run the notebook cells from top to bottom. The notebook uses repository-relative paths such as `data/archive`, `data/processed`, and `Output`, so launch Jupyter with the repository root as the working directory.

The notebook creates/refreshes the processed CSV files from the original Excel workbooks and writes the charts to `Output/`.

### 6. Verify generated outputs

After successful execution, check the `Output/` folder for the six PNG charts.

## Reports

- `data/Reports/Snack_Analysis_Report.pdf` – project methodology, comparisons, interpretation and conclusion.
- `data/Reports/Challenges_Faced_Report.pdf` – practical challenges and solutions.
- DOCX versions are also included for editing.

## Author

**Project:** PRCE-002 – Snack Analysis  
**Focus:** Nutritional data analysis of Starbucks and McDonald's menus  
**Technologies:** Python, Pandas, PySpark, Jupyter Notebook, Matplotlib

---

*This repository contains the project files and results as supplied/prepared for portfolio documentation. Nutritional comparisons are descriptive and should not be interpreted as medical or dietary advice.*

# EDA on Retail Sales Data

**Internship:** Oasis Infobyte — Data Analytics  
**Task:** Level 1, Task 1 — EDA on Retail Sales Data

## Objective
Explore retail sales patterns, customer demographics and product performance using Python, pandas, Matplotlib and Seaborn.

## Data sources
This notebook uses two public datasets for separate analyses:

1. **Retail Sales Dataset** — `retail_sales_dataset.csv`; used for transaction dates, customer age, gender, product category and total amount.
   - Source: https://raw.githubusercontent.com/Naseerahmadtaraki/RetailSotreDataset/main/retail_sales_dataset.csv
2. **Sample Superstore Dataset** — `Sample - Superstore.csv`; used for product names, units sold, product revenue and category revenue.
   - Source: https://github.com/sumit0072/Superstore-Data-Analysis/blob/main/Sample%20-%20Superstore.csv
   - The notebook downloads the raw CSV automatically on first run.

**Important methodology note:** These datasets are analysed separately and are not joined. They do not share a common transaction/customer key. Demographic findings refer to the Retail Sales Dataset; top-product and category-revenue findings refer to the Sample Superstore dataset.

## Files
- `EDA_Retail_Sales.ipynb` — complete analysis notebook.
- `requirements.txt` — Python dependencies.
- `data/` — CSV datasets are downloaded here on first run.
- `retail_sales_analysis_ready.csv` — exported by the notebook.

## How to run (Windows)
1. Install Python 3 from https://www.python.org/downloads/ and tick **Add Python to PATH**.
2. Open Command Prompt in this project folder.
3. Run:
   ```bash
   py -m pip install -r requirements.txt
   py -m jupyter notebook
   ```
4. Open `EDA_Retail_Sales.ipynb`.
5. Select **Kernel → Restart & Run All**.
6. Check that all cells complete successfully and that both datasets download.
7. Review each chart and complete the observations section using actual results.
8. Save the notebook with outputs.

## Analysis included
- Dataset shape, data types, missing values and duplicate checks
- Mean, median, mode and standard deviation
- Monthly and quarterly sales trends
- Age-group and gender transaction distributions
- Top 10 products by units sold
- Revenue by product category
- Numerical correlation heatmap
- Additional average transaction value by age-group visualisation
- Business recommendations and limitations

## Important before submission
- Add your own name/required internship details if appropriate.
- Review the notebook and complete chart observations in your own words.
- Verify the outputs and screenshots.
- Do not claim that the two datasets are a single combined dataset.

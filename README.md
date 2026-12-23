# 🛒 Dublin Grocery Sales Data Analysis

An exploratory retail data analysis notebook examining Dublin grocery store transactions to identify top revenue drivers, category profit margins, and item-level performance.

## Project Overview
* **Data Ingestion & Cleaning:** Loads and cleans structured retail transactions from `Dublin_Grocery_Sales_Complete.xlsx` across core product categories.
* **Exploratory Data Analysis (Python):** Uses Pandas, Matplotlib, and Seaborn to compute category revenue, cost, and net profit margins.
* **Key Finding:** **Halal Chicken Fillet (1kg)** emerged as the leading net profit driver (€300.00 Net Profit) in the sample dataset.

## Tech Stack
* **Language:** Python 3.10+ (Pandas, NumPy, Matplotlib, Seaborn, OpenPyXL)
* **Tools:** JupyterLab, Git, GitHub

## Repository Structure
```text
.
├── 01_Dublin_Grocery_Analysis.ipynb    # Main Jupyter Notebook
├── Dublin_Grocery_Sales_Complete.xlsx  # Grocery Sales Dataset
├── requirements.txt
└── README.md
```

## How to Run Locally
```bash
git clone https://github.com/sudo-khan/dublin-grocery-sales-analysis.git
cd dublin-grocery-sales-analysis
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
jupyter lab
```

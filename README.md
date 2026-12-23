---

# Online Retail Data Analysis

This repository contains an **exploratory data analysis project** focused on the *Online Retail* transactional dataset. The dataset comes from a retail business and includes detailed transaction records for sales over a specified period.

The analysis is implemented in a **Jupyter Notebook** (`online-retail-analysis.ipynb`) and can be used for insights into sales trends, customer behavior, and retail performance.

---

## Project Overview

This project aims to explore and analyze online retail transaction data to extract meaningful insights on:

* Customer purchasing behaviors
* Sales trends over time
* Product performance
* Market segmentation and geography-based patterns

The core data analysis tasks include **data cleaning, visualization, and exploratory analysis**.

---

## Key Results

* **397,924 clean rows** kept out of 541,909 after removing rows without a customer and cancellations.
* A Random Forest predicts which customers will be high value over the next 3 months with **68% accuracy** (baseline 50%) and a ROC AUC of **0.76**.
* On French invoices, customers who buy red spotty paper plates also buy the matching cups in **96% of cases** (lift 6.7).

![Feature importance](images/feature_importance.png)

![Association rules](images/association_rules.png)

---

## Dataset Description

The dataset analyzed in this project is based on the **Online Retail dataset**, which is a common dataset used in retail analytics and machine learning projects. It contains transactional data for a UK-based online retail business and includes the following columns:

| Field                                                                                                                       | Description                       |
| --------------------------------------------------------------------------------------------------------------------------- | --------------------------------- |
| `InvoiceNo`                                                                                                                 | Unique transaction invoice number |
| `StockCode`                                                                                                                 | Product identifier                |
| `Description`                                                                                                               | Product description               |
| `Quantity`                                                                                                                  | Quantity of products ordered      |
| `InvoiceDate`                                                                                                               | Date and time of transaction      |
| `UnitPrice`                                                                                                                 | Price per unit                    |
| `CustomerID`                                                                                                                | Customer identifier               |
| `Country`                                                                                                                   | Customer’s country                |
| *(Dataset information available from the UCI Machine Learning Repository and similar projects.)* ([melodyyip.github.io][1]) |                                   |

This dataset covers transactions occurring between December 1, 2010, and December 9, 2011. ([melodyyip.github.io][1])

---

## Objectives

This analysis project focuses on:

* Cleaning and preparing the raw retail data
* Exploring major patterns in sales and customer data
* Visualizing trends and distributions
* Understanding product performance
* Laying the groundwork for more advanced analytical tasks such as customer segmentation or predictive modeling

---

## Notebook Contents

The primary analysis is contained in:

* **`online-retail-analysis.ipynb`**

The notebook contains:

1. **Loading and cleaning**: removal of rows without `CustomerID` and of cancellations (negative quantities), `TotalCost` feature.
2. **RFM features**: Recency, Frequency and Monetary value for each customer.
3. **Classification**: a Random Forest predicts whether a customer will be high value over the **next 3 months**.
4. **Market basket analysis**: association rules with Apriori (support, confidence, lift) on French invoices, after removing non-product lines (postage, carriage, fees, discounts). Example: customers who buy red spotty paper plates also buy the matching cups in 96% of cases (lift 6.7).

### Data leakage fix (December 2026)

The first version labelled a customer as high value when their total spend (`Monetary`) was above the median, and then used `Monetary` as an input feature. The model could read the answer, so its 100% accuracy was meaningless.

The model now uses a **time-based split**: features come only from purchases made before a cutoff date (3 months before the end of the data), and the target is the spend over the following 3 months. Results on the test set:

| Metric | Value |
|---|---|
| Accuracy | 0.68 (baseline: always predicting the majority class = 0.50) |
| ROC AUC | 0.76 |

---

## Key Features

This project demonstrates:

* Data preprocessing for real-world datasets
* Handling missing or inconsistent data
* Sales trend analysis over time
* Customer and product-level insights
* Visual exploration using plots and charts

---

## Repository Structure

```
online-retail/
├── images/
├── online-retail-analysis.ipynb
└── README.md
```

---

## How to Run This Analysis

### 1. Clone the repository

```bash
git clone https://github.com/mbedjoko/online-retail.git
cd online-retail
```

### 2. Open the notebook

* Launch **Jupyter Notebook** or **JupyterLab**
* Open `online-retail-analysis.ipynb`

### 3. Install Dependencies

```bash
pip install pandas numpy matplotlib seaborn scikit-learn mlxtend openpyxl tabulate
```

The notebook reads the data from Kaggle (`/kaggle/input/online-retail/`) or, locally, from `Online Retail.xlsx` placed next to the notebook (UCI Machine Learning Repository, Online Retail dataset).

### 4. Run All Cells

Execute the notebook cells sequentially to reproduce the analysis.

---

## Author

**Mike Bedjoko**
GitHub: [https://github.com/mbedjoko](https://github.com/mbedjoko)

---

## Notes

This project is suitable as a **portfolio piece** for data science, business analytics, or retail analytics roles.
Possible future improvements include:

* Adding a `requirements.txt` file for reproducibility
* Documenting findings explicitly in a summary output section
* Building dashboards or interactive visualizations

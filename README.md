---

# 🛍️ Online Retail Data Analysis

This repository contains an **exploratory data analysis project** focused on the *Online Retail* transactional dataset. The dataset comes from a retail business and includes detailed transaction records for sales over a specified period.

The analysis is implemented in a **Jupyter Notebook** (`online-retail-analysis.ipynb`) and can be used for insights into sales trends, customer behavior, and retail performance.

---

## 📌 Project Overview

This project aims to explore and analyze online retail transaction data to extract meaningful insights on:

* Customer purchasing behaviors
* Sales trends over time
* Product performance
* Market segmentation and geography-based patterns

The core data analysis tasks include **data cleaning, visualization, and exploratory analysis**.

---

## 📊 Dataset Description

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

## 🧠 Objectives

This analysis project focuses on:

* Cleaning and preparing the raw retail data
* Exploring major patterns in sales and customer data
* Visualizing trends and distributions
* Understanding product performance
* Laying the groundwork for more advanced analytical tasks such as customer segmentation or predictive modeling

---

## 📓 Notebook Contents

Everything is in **[`online-retail-analysis.ipynb`](online-retail-analysis.ipynb)**:

1. **Loading and cleaning**: drop rows without `CustomerID`, keep positive quantities, compute `TotalCost`
2. **RFM features**: per customer, **R**ecency (days since last purchase), **F**requency (distinct invoices) and **M**onetary (total spend)
3. **Customer-value classification**: a Random Forest predicts whether a customer is *high value* (spend above the median) from **Recency and Frequency**. Monetary is left out on purpose, because the label is defined from it.
4. **Market-basket analysis**: Apriori (`mlxtend`) on French invoices finds products bought together, with support, confidence and lift. The `POSTAGE` shipping line is excluded.
5. **Visualizations**: feature importance, confusion matrix and top product bundles

---

## 🛠️ Key Features

* Data cleaning on a real transactional dataset (about 540k rows)
* RFM customer feature engineering
* Supervised classification with scikit-learn, evaluated with accuracy, a classification report and a confusion matrix
* Association-rule mining with Apriori
* Charts with Matplotlib and Seaborn

> **Note on leakage:** an earlier version included `Monetary` as a feature and reported 100% accuracy. That came from target leakage, not real performance, and it has been fixed.

---

## 📁 Repository Structure

```
online-retail/
├── online-retail-analysis.ipynb
├── requirements.txt
└── README.md
```

---

## 🚀 How to Run This Analysis

**On Kaggle:** add the [Online Retail dataset](https://www.kaggle.com/datasets/vijayuv/onlineretail) (or the UCI original) to a notebook, upload `online-retail-analysis.ipynb`, and **Run All**. The notebook reads `/kaggle/input/online-retail/Online Retail.xlsx`.

**Locally:**

```bash
git clone https://github.com/mbedjoko/online-retail.git
cd online-retail
pip install -r requirements.txt
jupyter notebook online-retail-analysis.ipynb
```

Download `Online Retail.xlsx` from the [UCI repository](https://archive.ics.uci.edu/dataset/352/online+retail) and update the file path in the loading cell.

---

## 👤 Author

**Mike Bedjoko**
GitHub: [https://github.com/mbedjoko](https://github.com/mbedjoko)

---

## 📌 Notes

This project is suitable as a **portfolio piece** for data science, business analytics, or retail analytics roles.
Possible future improvements include:

* Adding a `requirements.txt` file for reproducibility
* Documenting findings explicitly in a summary output section
* Building dashboards or interactive visualizations

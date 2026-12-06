# Predicting and Prioritizing Dissatisfied Customers in Retail Transactions: A Dashboard and Gradient-Boosting Approach

> **Academic learning activity.** This group project was completed for Foundations of Business Analytics at Jose Rizal University. The team sourced the retail dataset from **Opendatabay**, an online data platform, to practice data preparation, exploratory analysis, predictive modeling, and dashboard design.

## Project snapshot

| | |
|---|---|
| **Task** | Predict whether a retail transaction will receive a low rating and rank orders for customer-service outreach. |
| **Algorithms** | Majority-class baseline, logistic regression, random forest, and histogram-based gradient boosting. |
| **Data** | Retail Customer Transaction Data and Sales Dataset. The raw CSV has 302,010 rows and 30 columns across five countries, from March 2023 through February 2024. The paper reports 299,725 modeling rows. |
| **Target** | Binary label derived from `ratings`. Ratings of 1–2 indicate dissatisfaction and ratings of 3–5 indicate the comparison class. |
| **Workflow** | Clean the transaction data, explore patterns in low ratings, evaluate models on later months, and estimate outreach coverage with a dashboard. |
| **Reported results** | Gradient boosting achieved 0.693 test ROC AUC, 0.739 recall, and 0.578 F1. The highest-risk 30% of orders captured 42.9% of dissatisfied orders. |
| **Tools** | Python, Google Colab, pandas, NumPy, SciPy, Matplotlib, seaborn, and scikit-learn. The paper describes a Streamlit and Plotly dashboard. |
| **Scope** | Course activity on transaction analysis, time-based evaluation, and using classification scores to prioritize outreach. |

**View the activity paper** [Open the PDF](./Group%207.1_IEEE_Billones_Cordova.pdf)

## Abstract

The team explored whether customer, product, and order attributes could identify retail transactions likely to receive a rating of 1 or 2. The analysis used public transaction data from Opendatabay and compared four models on a January–February 2024 holdout. The paper selected histogram-based gradient boosting, which achieved a test ROC AUC of 0.693. The dashboard combines summary charts, a model comparison, and a scenario planner for outreach. The reported scores are course results from one evaluation period.

## 1. Introduction

A customer experience team with limited outreach capacity needs to decide which orders to review first. This project uses an order’s rating to define dissatisfaction, explores how it varies across customer and order groups, and evaluates how much of it a fixed outreach budget could reach. The activity connects exploratory analysis, classification, and decision support.

## Materials and attribution

The group sourced `new_retail_data.csv` from the [Opendatabay dataset listing](https://www.opendatabay.com/data/enterprise-company/327c5b3c-9f40-45bb-a79b-d5e2c9abc68a). The revised notebook reads that file with `pandas.read_csv` after a Colab upload. The raw CSV is available from Opendatabay. The 301,331-row cleaned export, `retail_cleaned.csv`, is outside this repository.

## 2. Methods

### Data and features

The data covers retail transactions in Australia, Canada, Germany, the United Kingdom, and the United States. The paper reports that 35.1% of the analyzed transactions received a rating of 1 or 2.

| Data role | Fields / details |
|---|---|
| Predictors (`X`) | Age, amount, purchase count, calendar month, country, customer segment, income band, gender, product category, shipping method, payment method, and order status. |
| Target (`y`) | `1` for ratings of 1–2 and `0` for ratings of 3–5, derived from `ratings`. |
| Source | `new_retail_data.csv` from the Opendatabay online platform. |

### Preparation and modeling workflow

1. Load the raw CSV and inspect its columns, data types, missing values, and duplicates.
2. Remove direct identifiers and duplicate rows, standardize dates and categories, and recover missing values from related fields where possible. Use medians and an `unknown` category for remaining gaps as appropriate.
3. Explore spend and rating patterns. Exclude `feedback` from the paper’s model features because it encodes the rating and would leak the target.
4. For the paper’s evaluation, train on March–December 2023 and test on January–February 2024. Fit numeric scaling and one-hot encoding on the training data.
5. Compare the baseline with class-weighted logistic regression, a class-weighted random forest (200 trees, minimum leaf size 50), and histogram-based gradient boosting (depth 4, learning rate 0.05, 200 iterations). The paper reports a fixed seed of 42 and a 0.35 decision threshold for gradient boosting.
6. Compare held-out ROC AUC, accuracy, precision, recall, and F1. Use the order ranking to estimate how many dissatisfied orders different outreach budgets could reach.

### Technologies

- **Python, pandas, NumPy, and SciPy** for data preparation and statistical summaries.
- **Google Colab and Jupyter Notebook** for the exploratory workflow.
- **scikit-learn** for the resampling demo in the notebook and the model evaluation described in the paper.
- **Matplotlib and seaborn** for exploratory plots. The paper describes **Streamlit and Plotly** for the dashboard.

## 3. Results

Table IV of the paper reports the following scores for the January–February 2024 holdout.

| Model | Test ROC AUC | Accuracy | Precision | Recall | F1 |
|---|---:|---:|---:|---:|---:|
| Majority-class baseline | 0.500 | 0.648 | 0.000 | 0.000 | 0.000 |
| Logistic regression | 0.621 | 0.588 | 0.438 | 0.602 | 0.507 |
| Random forest | 0.687 | 0.626 | 0.478 | 0.678 | 0.561 |
| Histogram-based gradient boosting | **0.693** | 0.620 | 0.474 | **0.739** | **0.578** |

Gradient boosting achieved the highest test ROC AUC, recall, and F1. Age had the highest permutation importance. In the exploratory analysis, 47% of transactions for customers aged 18–25 received low ratings, compared with 22% for ages 46–55. Targeting the highest-risk 30% of orders captured 42.9% of dissatisfied orders, or **1.43×** the coverage expected from random selection at the same outreach volume.

### Reproducibility note

The shared notebook covers data cleaning and exploratory analysis, including an 80/20 stratified resampling demo on `customer_segment`. The final dissatisfaction classifier, its fitted models, and the original train/test partitions are unavailable here. The paper cites 299,725 modeling rows and lists split counts that sum to 300,557. Its confusion-matrix counts sum to 49,461, and it reports a test set of 49,583. The final training code and exact evaluation subset are needed to reconcile these counts and reproduce the scores.

## 4. Discussion and limitations

The activity illustrates how a model can rank outreach candidates even when many alerts are false positives. The reported performance comes from one two-month holdout, and the paper notes that the dataset appears synthetic. The outreach planner estimates recoveries from assumed response rates. Validation with operational data and measured outreach outcomes would be needed to confirm real-world performance.

## Reproduction

1. Open the [revised notebook](./G7_1_Retail_Customer_Transaction_Notebook_Revised.ipynb) in Google Colab or Jupyter. Download `new_retail_data.csv` from [Opendatabay](https://www.opendatabay.com/data/enterprise-company/327c5b3c-9f40-45bb-a79b-d5e2c9abc68a).
2. In Colab, upload the CSV when prompted. For local Jupyter, put the CSV next to the notebook and remove the Colab-only `from google.colab import files` and `uploaded = files.upload()` lines from your working copy. Keep the `pd.read_csv` step.
3. Install the notebook dependencies if needed, then run the cells in order to reproduce the exploratory workflow.

```bash
python -m pip install notebook "pandas>=2.2,<3" numpy matplotlib "seaborn>=0.13" scipy scikit-learn
```

Download the [dashboard HTML export](./Customer%20Satisfaction%20Risk%20Dashboard.html) and open it in a browser to explore the filters, reported results, and what-if planner.

## Repository files

| File | Purpose or availability |
|---|---|
| [`G7_1_Retail_Customer_Transaction_Notebook_Revised.ipynb`](./G7_1_Retail_Customer_Transaction_Notebook_Revised.ipynb) | Colab notebook for data inspection, cleaning, and exploratory analysis. Saved previews containing customer names or contact fields were cleared from this copy. |
| [`Group 7.1_IEEE_Billones_Cordova.pdf`](./Group%207.1_IEEE_Billones_Cordova.pdf) | Course paper covering the final dashboard, modeling methods, and reported results. |
| [`G7.1_Project_Plan.pdf`](./G7.1_Project_Plan.pdf) | Project objectives, dashboard audience, and planned analysis. |
| [`Customer Satisfaction Risk Dashboard.html`](./Customer%20Satisfaction%20Risk%20Dashboard.html) | Standalone interactive dashboard export. |
| [`new_retail_data.csv` on Opendatabay](https://www.opendatabay.com/data/enterprise-company/327c5b3c-9f40-45bb-a79b-d5e2c9abc68a) | Raw notebook input, available from the online source. |
| `retail_cleaned.csv` | Intermediate cleaned export. Unavailable in this repository. |
| Final modeling workflow, fitted models, and Streamlit source | Unavailable in this repository. |
| `README.md` | Project overview, results, attribution, and reproduction instructions. |

## Citation and academic integrity

Cite Group 7.1 (Billones and Cordova), *Predicting and Prioritizing Dissatisfied Customers in Retail Transactions: A Dashboard and Gradient-Boosting Approach*, Foundations of Business Analytics, Jose Rizal University. Credit Opendatabay for the source dataset and retain any applicable course-material attribution.

## License

Opendatabay lists the source dataset under **CC0 (Public Domain)**. No separate license is specified for the notebook, paper, project plan, or dashboard.

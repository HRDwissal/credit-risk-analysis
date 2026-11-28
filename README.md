# Credit Risk Analysis

## 1. Project Overview

Credit risk analysis is an important process in the financial sector. It helps understand the factors that may influence a borrower's ability to repay a loan.

This project focuses on exploring historical credit data to identify characteristics associated with good and bad borrowers.

Using Python and data analysis libraries, the project examines borrower profiles, credit amounts, loan duration, and financial characteristics.

## 2. Project Objectives

The main objectives are:

- Analyze the profiles of good and bad borrowers.
- Study the relationship between credit duration and default risk.
- Examine credit amounts according to borrower risk.
- Identify variables associated with payment default.
- Visualize the results using statistical charts.
- Provide recommendations based on the analysis.

## 3. Dataset Description

The project uses the `german_credit_risk.csv` dataset.

**Dataset information:**
- Number of records: 1,000
- Number of relevant columns: 10
- Target variable: `Risk`
- Categories: `good` and `bad`

**Main variables:**

| Variable | Description |
|---|---|
| Age | Borrower's age |
| Sex | Borrower's gender |
| Job | Employment category |
| Housing | Housing situation |
| Saving accounts | Savings account status |
| Checking account | Checking account status |
| Credit amount | Requested credit amount |
| Duration | Credit duration in months |
| Purpose | Purpose of the credit |
| Risk | Credit risk category |

The dataset contains missing values in the savings and checking account variables. These values are handled during data preparation by replacing them with `Unknown`.

## 4. Technologies and Tools

| Technology | Usage |
|---|---|
| Python | Main programming language |
| Jupyter Notebook | Interactive development and analysis |
| Pandas | Data manipulation and analysis |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |

## 5. Project Structure

```text
credit-risk-analysis/
│
├── data/
│   └── german_credit_risk.csv
│
├── notebooks/
│   └── analyse_credit.ipynb
│
├── outputs/
│   └── figures/
│
├── README.md
├── requirements.txt
└── .gitignore
```

## 6. Installation and Setup

### Clone the repository

```bash
git clone https://github.com/HRDwissal/credit-risk-analysis.git
```

### Navigate to the project directory

```bash
cd credit-risk-analysis
```

### Install the required dependencies

```bash
pip install -r requirements.txt
```

### Launch Jupyter Notebook

```bash
jupyter notebook
```

Open `notebooks/analyse_credit.ipynb` and execute the cells.

## 7. Analysis Performed

The analysis is organized into four main parts:

### 7.1. Borrower Profile Analysis
- Number of bad borrowers.
- Average age.
- Average credit amount.
- Employment distribution.

### 7.2. Credit Duration and Default Risk
- Comparison of average credit duration.
- Classification of credit durations.
- Calculation of default rates for each duration category.

### 7.3. Variables Associated with Credit Risk
- Age.
- Employment.
- Credit amount.
- Credit duration.
- Credit purpose.
- Housing.
- Savings accounts.
- Checking accounts.

The analysis compares default rates across categories and identifies the variables showing the largest differences.

### 7.4. Recommendations
Presentation of recommendations based on the observed relationships between borrower characteristics and credit risk.

## 8. Visualizations

The project generates four visualizations:

- Age distribution of bad borrowers.
- Credit amount comparison between good and bad borrowers.
- Default rate according to credit duration.
- Variation in default rates across different variables.

## 9. Authors

- **Elkadiri Malak**
- **Dehmej Mimouna**
- **Elherradi Wissal**

## 10. Academic Context

Academic project developed at École Supérieure de Technologie d'Oujda (ESTO).

---

*This project is intended for educational and exploratory data analysis purposes. The observed relationships do not necessarily imply causation or constitute an automated credit approval system.*
# 📊 Customer Retention & Churn Analysis
### Future Interns — Data Science & Analytics Internship | Task 2 (2026)

---

## 🔍 Project Overview

This project analyzes **customer churn and retention patterns** for a telecom subscription business using real-world data. The goal is to identify *why customers leave*, *which segments are most at risk*, and *what actions can reduce churn* — exactly the kind of analysis done by data analysts in product, growth, and retention teams.

> **Business Question:** What drives customer churn, and how can we improve retention?

---

## 📁 Repository Structure

```
📦 customer-churn-analysis/
├── 📓 churn_analysis.ipynb       # Main analysis notebook (all steps)
├── 📄 telco_churn_cleaned.csv    # Cleaned dataset used for analysis
├── 📸 screenshots/               # Dashboard & chart screenshots
│   ├── churn_rate_overview.png
│   ├── churn_by_contract.png
│   ├── cohort_analysis.png
│   └── churn_drivers.png
└── 📄 README.md                  # This file
```

---

## 📦 Dataset

**Source:** [Telco Customer Churn Dataset — Kaggle](https://www.kaggle.com/datasets/blastchar/telco-customer-churn)

| Feature | Description |
|---|---|
| `customerID` | Unique customer identifier |
| `tenure` | Number of months the customer has stayed |
| `MonthlyCharges` | Monthly billing amount |
| `TotalCharges` | Total amount charged |
| `Contract` | Contract type (Month-to-month, One year, Two year) |
| `Churn` | Whether the customer churned (Yes/No) |
| + 15 more features | Demographics, services, payment details |

---

## 🛠️ Tools & Libraries Used

| Tool | Purpose |
|---|---|
| Python 3 | Core analysis |
| Pandas | Data cleaning & manipulation |
| Matplotlib / Seaborn | Data visualization |
| Kaggle Hub | Dataset download |
| Power BI *(optional)* | Interactive dashboard |
| Jupyter Notebook | Development environment |

---

## 🔬 Analysis Performed

### 1. Data Cleaning
- Fixed `TotalCharges` column (converted from text to numeric)
- Removed 11 rows with missing values
- Created binary `Churn_Binary` column for calculations

### 2. Overall Churn Rate
- Calculated total churn percentage across all customers

### 3. Cohort Analysis (Tenure Groups)
- Grouped customers into 6 tenure buckets (0–72 months)
- Identified which tenure group has the highest churn

### 4. Churn by Key Segments
- Contract Type (Month-to-month vs Annual vs 2-Year)
- Internet Service type
- Payment Method
- Tech Support availability
- Senior Citizen status

### 5. Customer Lifetime Value (CLV)
- Estimated average revenue from retained customers

---

## 📈 Key Findings

| Insight | Finding |
|---|---|
| 🔴 Overall Churn Rate | ~26.5% of customers churned |
| ⚠️ Highest Risk Group | Month-to-month contract customers (~43% churn) |
| 📉 Safest Group | Two-year contract customers (~3% churn) |
| 🕐 Danger Window | First 12 months — highest churn phase |
| 🌐 Internet Risk | Fiber Optic users churn more than DSL users |
| 🛠️ Support Impact | Customers without Tech Support churn more |

---

## 💡 Business Recommendations

1. **Promote Annual/2-Year Contracts** — Month-to-month customers churn ~14x more than 2-year customers. Offer discounts to lock in longer commitments.

2. **Strengthen New Customer Onboarding (0–12 months)** — Churn is highest in the first year. Implement check-in calls, tutorials, and welcome offers.

3. **Bundle Tech Support for Free** — Offer tech support free for the first 3 months to reduce early churn.

4. **Investigate Fiber Optic Service Quality** — High-paying Fiber Optic users are churning at higher rates. Survey them to find pain points.

5. **Introduce Loyalty Rewards** — Reward customers who reach the 12-month and 24-month milestones with discounts or perks.

---

## 🚀 How to Run This Project

```bash
# 1. Clone the repository
git clone https://github.com/satwikakalivarapu005/customer-churn-analysis.git
cd customer-churn-analysis

# 2. Install required libraries
pip install pandas matplotlib seaborn kagglehub

# 3. Open the notebook
jupyter notebook churn_analysis.ipynb

# 4. Run all cells from top to bottom
```

> ⚠️ You need a Kaggle account and API key configured for `kagglehub` to download the dataset automatically.


---

## 🎓 About This Project

This project was completed as part of the **Future Interns Data Science & Analytics Internship (2026) — Task 2**.

- **Intern:** K.Satwika
- **LinkedIn:** https://www.linkedin.com/in/satwika-kalivarapu-2680142ba?utm_source=share&utm_campaign=share_via&utm_content=profile&utm_medium=android_app
- **Internship Program:** [Future Interns](https://futureinterns.com)

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

---

*If you found this project helpful, please ⭐ star the repository!*

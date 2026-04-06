# 🏦 Bank Loan Report — Tableau Dashboard
Financel Domain Tableau project

An interactive Tableau dashboard project for monitoring and analysing bank lending performance. The report covers KPI tracking, loan quality segmentation (Good vs. Bad loans), regional breakdowns, and borrower profile analysis — all built on real-world-style financial loan data.

---

## 📌 Project Overview

Banks generate vast amounts of lending data, yet extracting actionable insights requires structured visualisation. This project delivers a **three-dashboard Tableau workbook** that empowers lending teams to:

- Monitor portfolio health through key lending KPIs
- Distinguish Good Loans (Fully Paid / Current) from Bad Loans (Charged Off)
- Uncover trends by region, loan purpose, employment length, and home ownership

---

## 📊 Dashboards

### Dashboard 1 — Summary
Provides a high-level snapshot of lending performance via core KPIs:

| KPI | Description |
|-----|-------------|
| Total Loan Applications | Count of all applications, with MTD and MoM tracking |
| Total Funded Amount | Principal disbursed, with MTD and MoM changes |
| Total Amount Received | Repayments collected, with MTD and MoM analysis |
| Average Interest Rate | Portfolio-wide average, tracked over time |
| Average DTI | Debt-to-Income ratio across all borrowers |

Also includes a **Good Loan vs. Bad Loan** segmentation panel and a **Loan Status Grid View** for granular breakdowns by loan state.

---

### Dashboard 2 — Overview
Six chart panels providing visual insight into lending patterns:

| Chart | Type | Insight |
|-------|------|---------|
| Monthly Trends by Issue Date | Line Chart | Seasonality and volume trends over 2021 |
| Regional Analysis by State | Filled Map | Geographic lending concentration across 50 states |
| Loan Term Analysis | Donut Chart | Distribution across 36-month vs. 60-month terms |
| Employee Length Analysis | Bar Chart | Loan activity by borrower employment tenure |
| Loan Purpose Breakdown | Bar Chart | Leading loan purposes (e.g. debt consolidation, car) |
| Home Ownership Analysis | Tree Map | Lending metrics split by Rent / Own / Mortgage |

---

### Dashboard 3 — Details
A consolidated detail view providing a full snapshot of individual loan records — borrower profiles, loan metrics, and repayment performance in one place.

---

## 🗂️ Repository Structure

```
bank-loan-tableau/
│
├── bank_loan.twb                        # Tableau workbook file
├── financial_loan_data_excel.xlsx       # Source dataset (38,576 loan records)
├── Bank_Loan_Terminology_Report.docx    # Data dictionary & field definitions
├── Problem_Statement.docx               # Project requirements & dashboard specs
└── README.md                            # Project documentation (this file)
```

---

## 📁 Dataset

**File:** `financial_loan_data_excel.xlsx`  
**Sheet:** `financial_loan`  
**Records:** 38,576 loan entries  
**Period:** January 2021 – December 2021  
**Coverage:** 50 US states

### Key Fields

| Field | Description |
|-------|-------------|
| `id` | Unique loan identifier |
| `address_state` | Borrower's state (50 states) |
| `loan_status` | Fully Paid / Current / Charged Off |
| `loan_amount` | Principal borrowed |
| `int_rate` | Annual interest rate |
| `dti` | Debt-to-Income ratio |
| `installment` | Fixed monthly payment |
| `total_payment` | Total amount repaid |
| `term` | 36 or 60 months |
| `grade` / `sub_grade` | Risk classification (A–G) |
| `emp_length` | Employment duration |
| `home_ownership` | RENT / OWN / MORTGAGE |
| `purpose` | Loan purpose (car, debt consolidation, etc.) |
| `issue_date` | Loan origination date |
| `annual_income` | Borrower's yearly income |
| `verification_status` | Income verification status |

> For full field definitions, refer to `Bank_Loan_Terminology_Report.docx`.

---

## 📈 Key Findings (2021 Dataset)

- **38,576** total loan applications processed across the year
- **83.3%** Good Loan rate — loans classified as Fully Paid or Current
- **13.8%** Bad Loan rate — loans with Charged Off status
- **50 states** covered, enabling full US regional analysis
- Top loan purposes include **car financing** and **debt consolidation**

---

## 🛠️ Tools & Technologies

| Tool | Purpose |
|------|---------|
| **Tableau Desktop** | Dashboard development & visualisation |
| **Microsoft Excel** | Source data (`.xlsx` format) |
| **Microsoft Word** | Project documentation |

---

## 🚀 Getting Started

1. **Clone or download** this repository
2. Open **Tableau Desktop** (version 2021.1 or later recommended)
3. Open `bank_loan.twb`
4. If prompted, re-point the data source to `financial_loan_data_excel.xlsx` in your local directory
5. Navigate between the three dashboards using the tabs at the bottom

---

## 📄 Documentation

- **`Problem_Statement.docx`** — Full dashboard requirements and KPI specifications
- **`Bank_Loan_Terminology_Report.docx`** — Definitions for every field used in the dataset

---

## 👤 Author

**Vaisak**  
Data Analyst | MSc Data Science  
*Skills: Tableau, Power BI, SQL, Python, Streamlit*

---

## 📝 License

This project is intended for portfolio and educational purposes.

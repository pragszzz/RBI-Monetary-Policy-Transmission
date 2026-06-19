# RBI Monetary Policy Transmission — EDA

> Does the RBI's repo rate actually reach your bank account?

A 14-year data investigation into how India's central bank rate decisions flow through to real borrowers and savers — using official RBI data.

---

## Data Sources
All three datasets pulled directly from **RBI DBIE** ([data.rbi.org.in](https://data.rbi.org.in)):
- **MPC Voting Pattern** — every rate decision since 2016 with vote splits
- **Major Policy Rates** — daily repo, reverse repo, CRR, SLR history
- **Structure of Interest Rates** — annual MCLR, WALR, deposit & savings rates

---

## What's Investigated

| Pattern | Question |
|--------|----------|
| Transmission Speed | Do banks pass hikes faster than cuts? |
| Transmission Chain | How much of each repo change reaches borrowers? |
| Saver Squeeze | Are deposit rates cut faster than lending rates? |

---

## Key Finding

Banks transmitted **less than 40%** of RBI rate cuts to borrowers during easing cycles — while passing hikes at ~85–90% fidelity. Savers absorbed more of each cut than borrowers gained.

---

## Stack
Python · pandas · NumPy · Plotly · Jupyter

## Run
```bash
pip install pandas numpy plotly openpyxl jupyter
jupyter notebook RBI_Monetary_Policy_Transmission.ipynb
```

> Data files: download from [data.rbi.org.in](https://data.rbi.org.in) and place in project root.

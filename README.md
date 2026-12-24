# MTS Fintech Product Analytics (KT2)

- Source Task: [Hexlet ru-test-assignments](https://github.com/Hexlet/ru-test-assignments/blob/main/analytics/mts-produktovyj-analitik/README.md)
- Role: Data Analyst (QA review scope in KT2)

## What is done / not done
- Done: Task 1 (A/B test CTR, Z-test, p-value, 95% CI, plot), Task 2 (SQL queries for 30-day spend and top-100 monthly spend with SQLite check), Task 3 (questions for PM + base retention SQL).
- Not done: full Rolling Retention Python pipeline and Power BI dashboard (timebox limit).

## Structure
- `mts_analytics_solution.py`
- `queries.sql`
- `requirements.txt`
- `README.md`

## How to run
```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python3 mts_analytics_solution.py
sqlite3 mts_transact.db < queries.sql

# ACH & Account Takeover Risk Intelligence Dashboard

A Python and SQL-based risk analytics platform that models ACH fraud detection, account takeover (ATO) risk signals, synthetic identity indicators, and suspicious activity investigation workflows. Built to replicate the monitoring and investigation layer used in fraud operations teams at financial institutions and fintechs.

---

## Project Overview

ACH fraud and account takeover are two of the highest-volume, highest-loss fraud vectors in US retail banking. They share overlapping risk signals — credential abuse, unusual payment behavior, identity inconsistencies — but require distinct detection logic and investigation workflows.

This dashboard ingests synthetic ACH transaction and account activity data, applies rule-based and anomaly detection controls, surfaces risk-tiered investigation queues, and tracks portfolio-level ATO and ACH fraud exposure through an interactive monitoring interface.

---

## Key Features

- **ACH Fraud Detection Engine** — Monitors ACH origination and return activity for reversal abuse, unauthorized debit patterns, same-day ACH risk, and return rate anomalies
- **ATO Risk Signal Tracker** — Detects account takeover indicators including credential stuffing patterns, device change events, unusual login behavior, password reset spikes, and rapid profile modification
- **Synthetic Identity Indicator Flagging** — Identifies synthetic identity-linked account behavior through SSN velocity, thin-file indicators, address inconsistency patterns, and unusual account age vs. activity ratios
- **Suspicious Activity Investigation Queue** — Risk-tiers flagged accounts into priority investigation queues with case detail views, signal summaries, and disposition tracking
- **ACH Return Rate Monitor** — Tracks return codes (R02, R07, R10, R29) by originator, product, and time window to surface unauthorized return spikes and potential fraud campaigns
- **Portfolio Exposure Dashboard** — Aggregates ACH fraud loss exposure, ATO incident volume, open investigation queue depth, and resolution rate trends for leadership reporting
- **SQL-Driven Alert Logic** — All detection rules implemented in SQL for transparency, auditability, and easy modification without model retraining

---

## Fraud Vectors Modeled

| Vector | Signals Modeled |
|---|---|
| ACH Unauthorized Debits | R10/R07 return spikes, originator velocity, amount clustering |
| ACH Reversal Abuse | Rapid reversal requests, reversal-to-origination ratio, timing anomalies |
| Account Takeover | Device change + high-value ACH, login anomaly + profile edit, credential stuffing patterns |
| Synthetic Identity | SSN velocity, thin credit file, address mismatch, age-of-account vs. activity ratio |
| Distributed Attacks | Multi-account velocity from shared device/IP, BIN-linked ATO clusters |

---

## Tech Stack

| Layer | Tools |
|---|---|
| Data Simulation | Python, Faker, NumPy |
| Detection Logic | SQL (SQLite), Python, Pandas |
| Anomaly Detection | Scikit-learn (Isolation Forest, Random Forest) |
| Dashboard | Streamlit, Plotly |
| Data Storage | SQLite |
| Version Control | Git, GitHub |

---

## Project Structure

```
ach-ato-risk-dashboard/
│
├── data/
│   ├── synthetic_ach_transactions.csv       # ACH origination and return records
│   ├── synthetic_account_activity.csv       # Login, profile change, device events
│   └── synthetic_identity_signals.csv       # SSN, address, credit file indicators
│
├── detection/
│   ├── ach_fraud_rules.sql                  # SQL rules for ACH return and reversal fraud
│   ├── ato_signal_rules.sql                 # SQL rules for ATO indicator detection
│   ├── synthetic_identity_flags.py          # Synthetic identity pattern detection
│   └── anomaly_detector.py                  # Isolation Forest for unsupervised detection
│
├── investigation/
│   ├── queue_builder.py                     # Risk-tiers flagged cases into queues
│   ├── case_detail_view.py                  # Individual case signal summary
│   └── disposition_tracker.py               # Case outcome and resolution tracking
│
├── dashboard/
│   └── app.py                               # Streamlit monitoring dashboard
│
├── notebooks/
│   └── ach_ato_analysis.ipynb               # Exploratory signal analysis
│
├── requirements.txt
└── README.md
```

---

## How It Works

**Step 1 — Simulate Account & Transaction Activity**
Generators produce synthetic ACH transaction streams and account event logs with embedded fraud patterns: unauthorized debits, reversal abuse, ATO sequences, and synthetic identity-linked account behavior.

**Step 2 — Apply SQL Detection Rules**
ACH fraud rules and ATO signal rules are implemented directly in SQL. Rules target return code patterns, velocity thresholds, reversal ratios, device change sequences, and profile modification timing. All rules are transparent and auditable.

**Step 3 — Run Anomaly Detection**
An Isolation Forest model scans account-level behavioral features to surface unusual patterns not caught by rule-based controls. Flagged accounts from both the rule layer and model layer feed into the investigation queue.

**Step 4 — Build Investigation Queue**
Flagged cases are risk-tiered by signal count, estimated exposure, and fraud vector type. The queue builder prioritizes cases for analyst review and surfaces the top signals driving each alert.

**Step 5 — Monitor Portfolio Exposure**
The dashboard tracks open queue depth, ACH return rate trends, ATO incident volume, resolution rate, and estimated fraud loss exposure in real time.

---

## Key Metrics Tracked

- **ACH Return Rate by Code** — R02, R07, R10, R29 return rates by originator and time window
- **ATO Incident Volume** — Number of accounts flagged for ATO signals per day/week
- **Synthetic Identity Flag Rate** — % of new accounts flagged for synthetic identity indicators
- **Investigation Queue Depth** — Open cases by priority tier and fraud vector
- **Mean Time to Disposition** — Average time from alert to case resolution
- **Estimated Fraud Loss Exposure** — Dollar exposure across open and resolved cases

---

## Sample SQL Detection Rule

```sql
-- ACH Unauthorized Return Spike: R10 returns exceeding threshold within 7-day window
SELECT
    originator_id,
    COUNT(*) AS r10_return_count,
    SUM(transaction_amount) AS total_exposure,
    MIN(transaction_date) AS window_start,
    MAX(transaction_date) AS window_end
FROM ach_returns
WHERE return_code = 'R10'
  AND transaction_date >= CURRENT_DATE - INTERVAL '7 days'
GROUP BY originator_id
HAVING COUNT(*) >= 5
ORDER BY total_exposure DESC;
```

---

## Sample Output

```
Portfolio Risk Summary — Weekly Snapshot
─────────────────────────────────────────────────────────
ACH Transactions Monitored:       120,000
ACH Return Rate (R10/R07):        3.2%  ▲ +0.8% vs prior week
ATO Alerts Fired:                 847
Synthetic Identity Flags:         214
Open Investigation Queue:         1,203 cases
High Priority (Tier 1):           189 cases
Estimated Exposure (Open):        $2.1M
Mean Time to Disposition:         4.2 hours
─────────────────────────────────────────────────────────
```

---

## Setup & Usage

```bash
# Clone the repository
git clone https://github.com/Manasaramaka/ach-ato-risk-dashboard.git
cd ach-ato-risk-dashboard

# Install dependencies
pip install -r requirements.txt

# Generate synthetic data
python data/generate_data.py

# Run detection rules
python detection/anomaly_detector.py

# Launch dashboard
streamlit run dashboard/app.py
```

---

## Relevance to Production Fraud Operations

ACH return rate monitoring, ATO signal detection, and synthetic identity flagging are core workflows in fraud operations teams at banks, credit unions, fintechs, and payment processors. The investigation queue model in this project mirrors the case management logic used in platforms like Verafin and DataVisor. The SQL-first detection approach reflects how most production fraud alert systems are actually built and maintained.

---

## Author

**Manasa Ramaka**
[LinkedIn](https://linkedin.com/in/manasaramaka) | [Portfolio](https://manasaramaka.github.io)

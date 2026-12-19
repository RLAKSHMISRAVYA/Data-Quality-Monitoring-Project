# Automated Data Quality Monitoring System

An automated Python + GitHub Actions pipeline that validates incoming CSV datasets against declarative JSON rules, quarantines bad records, generates Markdown/JSON audit reports, and sends Slack webhook alerts on failures.

## Features
- **Schema Integrity:** Verifies all required columns exist.
- **Uniqueness:** Detects duplicate records on configured primary keys.
- **Completeness:** Tracks null/blank rates against configurable thresholds.
- **Validity:** Enforces numeric min/max ranges and allowed categorical values.
- **Freshness:** Flags stale or unparseable timestamps.
- **Quarantine & Audit:** Exports offending rows to `reports/quarantine/` and writes `reports/latest_report.md` and `reports/latest_report.json`.
- **Automation:** Runs hourly via GitHub Actions (`.github/workflows/dq_monitor.yml`) and uploads reports as artifacts.

## Quick Start
```bash
pip install -r requirements.txt
python src/monitor.py --data data/sample_orders.csv --rules config/rules.json --out-dir reports
pytest
```

## Alerts (Optional)
Add `SLACK_WEBHOOK_URL` under **Settings -> Secrets and variables -> Actions** in GitHub to receive automated Slack notifications whenever a check fails.

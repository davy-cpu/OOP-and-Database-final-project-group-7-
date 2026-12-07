# Precision Agriculture Crop Yield Monitoring System (OOP + PostgreSQL)

A telemetry and yield-monitoring system for combine harvesters (Maize and Soybean) that combines a decoupled Python backend and dual GUIs (`tkinter` and `PyQt6`) with a normalized PostgreSQL relational database.

## Main Features
- Moisture-Normalized Yield Calculation (`YieldCalculator` & `YieldClassifier`):** Normalizes grain mass flow to crop moisture targets and categorizes yield zones (`LOW`, `MEDIUM`, `HIGH`) with map hex colors.
- Sensor Fault Quarantine (`SensorDiagnostics`):** Detects and flags implausible readings (`FLAGGED_OUTLIER` with `flag_reason`, such as flow while stopped, inactive header flow, moisture out of range, or sudden flow spikes) so faulty data does not distort valid yield averages.
- Post-Harvest Drying Risk (`SpoilageRiskEvaluator`):** Flags grain batches as `LOW_RISK`, `MODERATE_RISK`, or `HIGH_RISK` based on moisture above target to guide drying and prevent spoilage.
- PostgreSQL Persistence & Automation (`PgYieldRepository`):** Uses `psycopg` (v3) with `dict_row`, parameterized queries, indexes, a reporting view (`v_field_telemetry_summary`), a stored procedure (`sp_record_telemetry_batch`), and a `BEFORE INSERT OR UPDATE` trigger (`trg_evaluate_yield_reading`).
- GUI Support: Works with `PyQt6` frontends backed by the same domain and repository layer.

## Repository Structure
- `pg_yield_monitor.py` — Backend data models, domain evaluators, and `PgYieldRepository`.
- `physical_data_model.drawio` — Physical Entity-Relationship Diagram (ERD).
- `01_schema.sql` — Tables, foreign keys, `CHECK` constraints, and composite indexes.
- `02_migrate_diagnostics_risk.sql` — Non-destructive migration script for diagnostic and drying-risk columns.
- `03_seed_data.sql` — Sample fields, calibration profiles, and telemetry readings.
- `04_queries.sql` / `04_reports_and_views.sql` — Application SQL queries, analytical queries, and `v_field_telemetry_summary` view.
- `05_telemetry_trigger.sql` — Trigger function and trigger for automatic outlier quarantine and drying-risk evaluation.
- `06_stored_procedure.sql` — Stored procedure `sp_record_telemetry_batch`.
- `TESTING_RESULTS.md` — Database test cases and verification outcomes.

## Setup Instructions
1. Create and activate a virtual environment:
   ```bash
   python -m venv .venv
   # Windows (Git Bash / UCRT64):
   source .venv/Scripts/activate
   pip install "psycopg[binary]" PyQt6

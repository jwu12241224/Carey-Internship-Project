# 🏢 W. P. Carey — Data Governance & IT Compliance Automation

A hands-on data engineering and governance project focused on automating ServiceNow cleanup, CRM data hygiene, address normalization, and compliance reporting.  
This notebook simulates the daily work of an **IT Governance / Data Engineering intern** ensuring clean, compliant, and auditable enterprise data across Microsoft 365 and CRM systems.

---

## 🚀 Executive Summary

This project automates several compliance and data-quality workflows across ServiceNow, Microsoft 365, and CRM systems.

**Core goals:**
- Streamline data retention and migration efforts.  
- Improve visibility into compliance metrics.  
- Reduce manual QA work through automation and lightweight modeling.  

---

## 🎯 Project Objectives

- Automate **ServiceNow service catalog cleanup** and QA checks.  
- Build a baseline **CRM classification model** for account cleanup.  
- Standardize address data via **rules-based normalization**.  
- Simulate **M365 compliance reporting** for Power BI integration.  
- Document workflows clearly for audit readiness.

---

## ⚙️ Approach & Components

1. **ServiceNow Catalog Cleanup**
   - Maps legacy categories to new taxonomy.  
   - Flags services for retirement or missing owners.  
   - Exports CSV QA report for sign-off.

2. **CRM Data Hygiene & Classification**
   - Trains a simple logistic regression model to classify account types (Investor, Tenant, Vendor).  
   - Adds human-in-the-loop flag for low-confidence predictions.  

3. **Address Normalization**
   - Cleans inconsistent address formatting (case, spacing, abbreviations).  
   - Outputs before/after comparisons for audit trails.

4. **M365 Compliance Signals**
   - Generates simulated DLP, eDiscovery, and label-change data.  
   - Produces trend CSV + PNG chart for Power BI dashboards.

---

## 📊 Key Results (Simulated)

- **ServiceNow QA:** ~18% of services flagged for review (missing owner / retire mismatch).  
- **CRM Model Accuracy:** ~85% baseline accuracy; ~30% of records flagged for manual review.  
- **Address Normalization:** ~70% of addresses updated from raw to standardized form.  
- **Compliance Reporting:** Average 6 DLP incidents/day; stable 30-day trend.  

These outputs demonstrate measurable governance improvement and establish a foundation for scalable compliance monitoring.

---

## 🧩 How to Run

1. Open `WPC_Data_Governance_Automation.ipynb` in Jupyter or VS Code.  
2. Run all cells top-to-bottom (no external APIs required).  
3. Outputs are saved to the `outputs/` directory.

---

## 📂 Outputs

- `servicenow_cleanup_report.csv` — QA issues and retire flags.  
- `crm_predictions.csv` — Predicted vs. true account types with confidence.  
- `address_normalization_diff.csv` — Before/after comparison of addresses.  
- `compliance_signals.csv` — Simulated daily incident metrics.  
- `compliance_trend.png` — Trend visualization for Power BI dashboard.

---

## 🛠️ Tech Stack

- **Python 3.10+**, `pandas`, `numpy`, `scikit-learn`, `matplotlib`  
- Reproducible seeds for audit consistency.  
- Human-readable logs and CSV exports.  
- No external API dependencies.

---

## ✅ Summary

This project demonstrates how a data engineering intern can:  
- Improve enterprise data reliability through automation.  
- Build transparency via reproducible QA and reporting.  
- Create compliance-ready artifacts (reports, dashboards, logs).  

It reflects W. P. Carey's emphasis on **integrity, documentation, and data-driven governance**.

---

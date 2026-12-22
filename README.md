# Splunk SOC Analyst Practical Labs 🛡️

A structured hands-on repository documenting security analysis, telemetry baseline profiling, and Search Processing Language (SPL) practicals executed on local Splunk Enterprise.

---

## 📂 Repository Navigation 

| Practical | Name | Focus Area | Status | Link |
| :--- | :--- | :--- | :---: | :--- |
| **Splunk Prac-1** | **Baseline Data Inventory** | Telemetry Discovery & Sourcetype Profiling | ✅ Completed | [View Notes](./Splunk%20Prac-1) |
| **Splunk Prac-2** | **Raw Events & Fields Exploration** | Windows Security Logs, Field Extraction & EventCode Profiling | ✅ Completed | [View Notes](./Splunk%20Prac-2) |
| **Splunk Prac-3** | **Windows EventCode Distribution** | Frequency Distribution, Bar Chart Visualization & Triage | ✅ Completed | [View Notes](./Splunk%20Prac-3) |
| **Splunk Prac-4** | **Successful vs Failed Logons (B4)** | Authentication Baseline, `4624` vs `4625` Comparison & Brute-Force Detection | ✅ Completed | [View Notes](./Splunk%20Prac-4) |
| **Splunk Prac-5** | **Multi-Value Field Extraction & User Filtering (M1)** | Target User Extraction (`eval`, `mvindex`), Service Noise Filtering (`where`) & Clean Logon Triage | ✅ Completed | [View Notes](./Splunk%20Prac-5) |
| **Splunk Prac-6** | **Frequency & Rarity Analysis (B6)** | Common vs. Unusual EventCode Profiling (`top`, `rare`) & Anomaly Triage | ✅ Completed | [View Notes](./Splunk%20Prac-6) |
| **Splunk Prac-7** | **Timechart & Spike Analysis (B7)** | Time-Series Trend Analysis (`timechart`, `span`), Spike Detection & Narrow Window Zoom-In | ✅ Completed | [View Notes](./Splunk%20Prac-7) |

---

## 🛠️ Environment Specs
- **SIEM Platform:** Splunk Enterprise (Windows Local Instance)
- **Log Indexes:**
  - `_internal` (System Diagnostic & Access Telemetry) - Prac-1
  - `main` (Local Windows Security Event Logs, host: Himanshu) - Prac-2, Prac-3, Prac-4, Prac-5, Prac-6, Prac-7
- **Analysis Approach:** Zero-download local ingestion, real-time daemon parsing, and SPL pipeline aggregation

---

## 🚀 Quick Execution Index

### [Splunk Prac-1: Baseline Data Inventory](./Splunk%20Prac-1)
- **Goal:** Ingest telemetry baseline and map high-volume event producers.
- **Primary SPL:**
  ```spl
  index=_internal earliest=-7d
  | stats count by sourcetype
  | sort - count
